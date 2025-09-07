# Day 12: 테스팅과 디버깅
**학습 목표**: AsyncSequence의 테스트 작성과 디버깅 기법

---

## 📚 오늘의 학습 내용

### 1. AsyncSequence 테스팅 기본

```swift
import XCTest
import Foundation

// 테스트 헬퍼 유틸리티
class AsyncSequenceTestHelper {
    // AsyncSequence를 배열로 수집
    static func collect<S: AsyncSequence>(
        _ sequence: S,
        timeout: TimeInterval = 5.0
    ) async throws -> [S.Element] {
        return try await withThrowingTimeout(timeout) {
            var result: [S.Element] = []
            for try await element in sequence {
                result.append(element)
            }
            return result
        }
    }
    
    // 특정 개수만큼 수집
    static func collect<S: AsyncSequence>(
        _ sequence: S,
        count: Int,
        timeout: TimeInterval = 5.0
    ) async throws -> [S.Element] {
        return try await withThrowingTimeout(timeout) {
            var result: [S.Element] = []
            for try await element in sequence {
                result.append(element)
                if result.count >= count {
                    break
                }
            }
            return result
        }
    }
    
    // 첫 번째 요소만 가져오기
    static func first<S: AsyncSequence>(
        from sequence: S,
        timeout: TimeInterval = 5.0
    ) async throws -> S.Element? {
        return try await withThrowingTimeout(timeout) {
            var iterator = sequence.makeAsyncIterator()
            return try await iterator.next()
        }
    }
    
    // 마지막 요소 가져오기
    static func last<S: AsyncSequence>(
        from sequence: S,
        timeout: TimeInterval = 5.0
    ) async throws -> S.Element? {
        return try await withThrowingTimeout(timeout) {
            var lastElement: S.Element?
            for try await element in sequence {
                lastElement = element
            }
            return lastElement
        }
    }
}

// 타임아웃 헬퍼
func withThrowingTimeout<T>(
    _ timeout: TimeInterval,
    operation: @escaping () async throws -> T
) async throws -> T {
    try await withThrowingTaskGroup(of: T.self) { group in
        group.addTask {
            try await operation()
        }
        
        group.addTask {
            try await Task.sleep(nanoseconds: UInt64(timeout * 1_000_000_000))
            throw TimeoutError()
        }
        
        guard let result = try await group.next() else {
            throw TimeoutError()
        }
        
        group.cancelAll()
        return result
    }
}

struct TimeoutError: Error, LocalizedError {
    var errorDescription: String? { "작업이 시간 초과되었습니다" }
}
```

### 2. 기본 테스트 케이스

```swift
class AsyncSequenceTests: XCTestCase {
    
    func testBasicAsyncStream() async throws {
        // Given
        let expectedValues = [1, 2, 3, 4, 5]
        let stream = AsyncStream<Int> { continuation in
            Task {
                for value in expectedValues {
                    continuation.yield(value)
                    try? await Task.sleep(nanoseconds: 10_000_000) // 0.01초
                }
                continuation.finish()
            }
        }
        
        // When
        let actualValues = try await AsyncSequenceTestHelper.collect(stream)
        
        // Then
        XCTAssertEqual(actualValues, expectedValues)
    }
    
    func testAsyncSequenceTransformation() async throws {
        // Given
        let stream = AsyncStream<Int> { continuation in
            Task {
                for i in 1...5 {
                    continuation.yield(i)
                }
                continuation.finish()
            }
        }
        
        // When
        let transformedStream = stream.map { $0 * 2 }
        let actualValues = try await AsyncSequenceTestHelper.collect(transformedStream)
        
        // Then
        XCTAssertEqual(actualValues, [2, 4, 6, 8, 10])
    }
    
    func testAsyncThrowingStream() async throws {
        // Given
        enum TestError: Error, Equatable {
            case testFailure
        }
        
        let stream = AsyncThrowingStream<Int, Error> { continuation in
            Task {
                continuation.yield(1)
                continuation.yield(2)
                continuation.finish(throwing: TestError.testFailure)
            }
        }
        
        // When & Then
        do {
            let _ = try await AsyncSequenceTestHelper.collect(stream)
            XCTFail("에러가 발생해야 함")
        } catch TestError.testFailure {
            // 예상된 에러
        } catch {
            XCTFail("예상치 못한 에러: \(error)")
        }
    }
    
    func testAsyncSequenceCancellation() async throws {
        // Given
        let stream = AsyncStream<Int> { continuation in
            Task {
                for i in 1...1000 {
                    if Task.isCancelled {
                        continuation.finish()
                        return
                    }
                    continuation.yield(i)
                    try? await Task.sleep(nanoseconds: 10_000_000)
                }
                continuation.finish()
            }
        }
        
        // When
        let task = Task {
            try await AsyncSequenceTestHelper.collect(stream, count: 3)
        }
        
        let values = try await task.value
        
        // Then
        XCTAssertEqual(values.count, 3)
        XCTAssertEqual(values, [1, 2, 3])
    }
    
    func testAsyncSequenceTiming() async throws {
        // Given
        let expectedDelay: TimeInterval = 0.1
        let tolerance: TimeInterval = 0.05
        
        let stream = AsyncStream<Date> { continuation in
            Task {
                for _ in 0..<3 {
                    continuation.yield(Date())
                    try await Task.sleep(nanoseconds: UInt64(expectedDelay * 1_000_000_000))
                }
                continuation.finish()
            }
        }
        
        // When
        let startTime = Date()
        let dates = try await AsyncSequenceTestHelper.collect(stream)
        let totalTime = Date().timeIntervalSince(startTime)
        
        // Then
        XCTAssertEqual(dates.count, 3)
        XCTAssertEqual(totalTime, expectedDelay * 2, accuracy: tolerance)
    }
}
```

### 3. Mock과 Stub 구현

```swift
// AsyncSequence를 위한 Mock 클래스
class MockAsyncSequence<Element>: AsyncSequence {
    private let elements: [Element]
    private let shouldThrow: Bool
    private let delay: TimeInterval
    private let throwAfterCount: Int?
    
    init(elements: [Element], shouldThrow: Bool = false, delay: TimeInterval = 0, throwAfterCount: Int? = nil) {
        self.elements = elements
        self.shouldThrow = shouldThrow
        self.delay = delay
        self.throwAfterCount = throwAfterCount
    }
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(
            elements: elements,
            shouldThrow: shouldThrow,
            delay: delay,
            throwAfterCount: throwAfterCount
        )
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        private let elements: [Element]
        private let shouldThrow: Bool
        private let delay: TimeInterval
        private let throwAfterCount: Int?
        private var index = 0
        
        init(elements: [Element], shouldThrow: Bool, delay: TimeInterval, throwAfterCount: Int?) {
            self.elements = elements
            self.shouldThrow = shouldThrow
            self.delay = delay
            self.throwAfterCount = throwAfterCount
        }
        
        mutating func next() async throws -> Element? {
            if delay > 0 {
                try await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
            }
            
            if let throwAfter = throwAfterCount, index == throwAfter {
                throw MockError.testError
            }
            
            if shouldThrow && index == elements.count / 2 {
                throw MockError.testError
            }
            
            guard index < elements.count else {
                return nil
            }
            
            let element = elements[index]
            index += 1
            return element
        }
    }
}

enum MockError: Error, Equatable {
    case testError
    case networkError
    case parseError
}

// Repository Mock
protocol DataRepositoryProtocol {
    associatedtype Element
    func stream() -> AsyncThrowingStream<Element, Error>
    func query(filter: String) -> AsyncThrowingStream<Element, Error>
}

class MockDataRepository<T>: DataRepositoryProtocol {
    typealias Element = T
    
    private let mockData: [T]
    private let shouldFail: Bool
    private let delay: TimeInterval
    
    init(mockData: [T], shouldFail: Bool = false, delay: TimeInterval = 0) {
        self.mockData = mockData
        self.shouldFail = shouldFail
        self.delay = delay
    }
    
    func stream() -> AsyncThrowingStream<T, Error> {
        AsyncThrowingStream { continuation in
            Task {
                if shouldFail {
                    try? await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
                    continuation.finish(throwing: MockError.testError)
                    return
                }
                
                for item in mockData {
                    if delay > 0 {
                        try? await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
                    }
                    continuation.yield(item)
                }
                continuation.finish()
            }
        }
    }
    
    func query(filter: String) -> AsyncThrowingStream<T, Error> {
        AsyncThrowingStream { continuation in
            Task {
                let filteredData = mockData // 간단화를 위해 필터링 생략
                
                for item in filteredData {
                    continuation.yield(item)
                }
                continuation.finish()
            }
        }
    }
}
```

### 4. 실제 서비스 테스트

```swift
// 실제 서비스 클래스
class WeatherService {
    private let repository: DataRepositoryProtocol
    
    init(repository: some DataRepositoryProtocol<WeatherData>) {
        self.repository = repository
    }
    
    func getWeatherUpdates() -> AsyncThrowingStream<WeatherData, Error> {
        repository.stream()
    }
    
    func processWeatherData() -> AsyncThrowingStream<ProcessedWeatherData, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    let weatherStream = repository.stream()
                    
                    for try await weather in weatherStream {
                        let processed = ProcessedWeatherData(
                            temperature: weather.temperature,
                            temperatureF: weather.temperature * 9/5 + 32,
                            humidity: weather.humidity,
                            isComfortable: weather.temperature >= 20 && weather.temperature <= 25 && weather.humidity <= 60,
                            timestamp: weather.timestamp
                        )
                        
                        continuation.yield(processed)
                    }
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
}

struct WeatherData: Equatable {
    let temperature: Double
    let humidity: Double
    let timestamp: Date
}

struct ProcessedWeatherData: Equatable {
    let temperature: Double
    let temperatureF: Double
    let humidity: Double
    let isComfortable: Bool
    let timestamp: Date
}

// 서비스 테스트
class WeatherServiceTests: XCTestCase {
    
    func testWeatherServiceSuccess() async throws {
        // Given
        let mockWeatherData = [
            WeatherData(temperature: 22.0, humidity: 50.0, timestamp: Date()),
            WeatherData(temperature: 18.0, humidity: 70.0, timestamp: Date()),
            WeatherData(temperature: 25.0, humidity: 55.0, timestamp: Date())
        ]
        
        let mockRepository = MockDataRepository(mockData: mockWeatherData)
        let weatherService = WeatherService(repository: mockRepository)
        
        // When
        let weatherUpdates = try await AsyncSequenceTestHelper.collect(
            weatherService.getWeatherUpdates(),
            timeout: 2.0
        )
        
        // Then
        XCTAssertEqual(weatherUpdates, mockWeatherData)
    }
    
    func testWeatherServiceFailure() async throws {
        // Given
        let mockRepository = MockDataRepository<WeatherData>(mockData: [], shouldFail: true)
        let weatherService = WeatherService(repository: mockRepository)
        
        // When & Then
        do {
            let _ = try await AsyncSequenceTestHelper.collect(
                weatherService.getWeatherUpdates(),
                timeout: 1.0
            )
            XCTFail("에러가 발생해야 함")
        } catch MockError.testError {
            // 예상된 에러
        } catch {
            XCTFail("예상치 못한 에러: \(error)")
        }
    }
    
    func testWeatherProcessing() async throws {
        // Given
        let mockWeatherData = [
            WeatherData(temperature: 22.0, humidity: 50.0, timestamp: Date())
        ]
        
        let mockRepository = MockDataRepository(mockData: mockWeatherData)
        let weatherService = WeatherService(repository: mockRepository)
        
        // When
        let processedData = try await AsyncSequenceTestHelper.collect(
            weatherService.processWeatherData(),
            timeout: 2.0
        )
        
        // Then
        XCTAssertEqual(processedData.count, 1)
        let processed = processedData[0]
        XCTAssertEqual(processed.temperature, 22.0)
        XCTAssertEqual(processed.temperatureF, 71.6, accuracy: 0.1)
        XCTAssertTrue(processed.isComfortable)
    }
}
```

### 5. 성능 테스트

```swift
class AsyncSequencePerformanceTests: XCTestCase {
    
    func testThroughputPerformance() async throws {
        // Given
        let elementCount = 10_000
        let stream = AsyncStream<Int> { continuation in
            Task {
                for i in 0..<elementCount {
                    continuation.yield(i)
                }
                continuation.finish()
            }
        }
        
        // When
        let startTime = Date()
        let results = try await AsyncSequenceTestHelper.collect(stream, timeout: 10.0)
        let endTime = Date()
        
        // Then
        let duration = endTime.timeIntervalSince(startTime)
        let throughput = Double(elementCount) / duration
        
        XCTAssertEqual(results.count, elementCount)
        XCTAssertGreaterThan(throughput, 1000) // 최소 1000 요소/초
        
        print("처리율: \(String(format: "%.0f", throughput)) 요소/초")
    }
    
    func testMemoryUsage() async throws {
        // Given
        let largeDataStream = AsyncStream<Data> { continuation in
            Task {
                for i in 0..<1000 {
                    let data = Data(repeating: UInt8(i % 256), count: 1024) // 1KB씩
                    continuation.yield(data)
                    try? await Task.sleep(nanoseconds: 1_000_000) // 1ms
                }
                continuation.finish()
            }
        }
        
        // When
        var processedCount = 0
        var maxMemoryUsage = 0
        
        for try await data in largeDataStream {
            processedCount += 1
            
            // 메모리 사용량 시뮬레이션
            let currentMemory = processedCount * data.count
            maxMemoryUsage = max(maxMemoryUsage, currentMemory)
        }
        
        // Then
        XCTAssertEqual(processedCount, 1000)
        XCTAssertLessThan(maxMemoryUsage, 10_000_000) // 10MB 미만
        
        print("최대 메모리 사용량: \(maxMemoryUsage) bytes")
    }
    
    func testConcurrentProcessing() async throws {
        // Given
        let stream = AsyncStream<Int> { continuation in
            Task {
                for i in 1...100 {
                    continuation.yield(i)
                }
                continuation.finish()
            }
        }
        
        // When
        let startTime = Date()
        
        let processedResults = try await withThrowingTaskGroup(of: [Int].self) { group in
            let concurrency = 4
            let chunkedStream = stream.chunked(size: 25)
            
            for try await chunk in chunkedStream {
                group.addTask {
                    // 각 청크를 병렬로 처리
                    var results: [Int] = []
                    for item in chunk {
                        // 시뮬레이션된 처리 시간
                        try? await Task.sleep(nanoseconds: 1_000_000) // 1ms
                        results.append(item * 2)
                    }
                    return results
                }
            }
            
            var allResults: [Int] = []
            for try await chunkResult in group {
                allResults.append(contentsOf: chunkResult)
            }
            return allResults
        }
        
        let endTime = Date()
        let duration = endTime.timeIntervalSince(startTime)
        
        // Then
        XCTAssertEqual(processedResults.count, 100)
        XCTAssertLessThan(duration, 0.5) // 0.5초 미만
        
        print("병렬 처리 시간: \(String(format: "%.3f", duration))초")
    }
}

// 청크 처리 확장 (테스트용)
extension AsyncSequence {
    func chunked(size: Int) -> AsyncChunkedSequence<Self> {
        AsyncChunkedSequence(base: self, chunkSize: size)
    }
}

struct AsyncChunkedSequence<Base: AsyncSequence>: AsyncSequence {
    typealias Element = [Base.Element]
    
    let base: Base
    let chunkSize: Int
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(base: base.makeAsyncIterator(), chunkSize: chunkSize)
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        var baseIterator: Base.AsyncIterator
        let chunkSize: Int
        
        mutating func next() async throws -> [Base.Element]? {
            var chunk: [Base.Element] = []
            
            while chunk.count < chunkSize {
                if let element = try await baseIterator.next() {
                    chunk.append(element)
                } else {
                    break
                }
            }
            
            return chunk.isEmpty ? nil : chunk
        }
    }
}
```

### 6. 디버깅 도구

```swift
// AsyncSequence 디버깅 확장
extension AsyncSequence {
    func debug(_ prefix: String = "Debug") -> AsyncDebugSequence<Self> {
        AsyncDebugSequence(base: self, prefix: prefix)
    }
    
    func log(_ logger: @escaping (Element) -> Void) -> AsyncLogSequence<Self> {
        AsyncLogSequence(base: self, logger: logger)
    }
    
    func measure() -> AsyncMeasuredSequence<Self> {
        AsyncMeasuredSequence(base: self)
    }
}

struct AsyncDebugSequence<Base: AsyncSequence>: AsyncSequence {
    typealias Element = Base.Element
    
    let base: Base
    let prefix: String
    
    func makeAsyncIterator() -> AsyncIterator {
        print("[\(prefix)] Iterator 생성됨")
        return AsyncIterator(base: base.makeAsyncIterator(), prefix: prefix)
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        var baseIterator: Base.AsyncIterator
        let prefix: String
        private var count = 0
        
        mutating func next() async throws -> Element? {
            let startTime = Date()
            let element = try await baseIterator.next()
            let duration = Date().timeIntervalSince(startTime)
            
            if let element = element {
                count += 1
                print("[\(prefix)] Element \(count): \(element) (소요시간: \(String(format: "%.3f", duration))초)")
            } else {
                print("[\(prefix)] 시퀀스 완료 (총 \(count)개 요소)")
            }
            
            return element
        }
    }
}

struct AsyncLogSequence<Base: AsyncSequence>: AsyncSequence {
    typealias Element = Base.Element
    
    let base: Base
    let logger: (Element) -> Void
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(base: base.makeAsyncIterator(), logger: logger)
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        var baseIterator: Base.AsyncIterator
        let logger: (Element) -> Void
        
        mutating func next() async throws -> Element? {
            let element = try await baseIterator.next()
            if let element = element {
                logger(element)
            }
            return element
        }
    }
}

struct AsyncMeasuredSequence<Base: AsyncSequence>: AsyncSequence {
    typealias Element = (element: Base.Element, timing: TimingInfo)
    
    let base: Base
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(base: base.makeAsyncIterator())
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        var baseIterator: Base.AsyncIterator
        private var totalTime: TimeInterval = 0
        private var count = 0
        
        mutating func next() async throws -> Element? {
            let startTime = Date()
            
            guard let element = try await baseIterator.next() else {
                return nil
            }
            
            let processingTime = Date().timeIntervalSince(startTime)
            totalTime += processingTime
            count += 1
            
            let timing = TimingInfo(
                processingTime: processingTime,
                averageTime: totalTime / Double(count),
                totalTime: totalTime,
                count: count
            )
            
            return (element: element, timing: timing)
        }
    }
}

struct TimingInfo {
    let processingTime: TimeInterval
    let averageTime: TimeInterval
    let totalTime: TimeInterval
    let count: Int
}
```

### 7. 통합 테스트 예제

```swift
// 실제 시스템의 통합 테스트
class RealTimeDataSystemTests: XCTestCase {
    
    func testEndToEndDataFlow() async throws {
        // Given
        let mockWeatherData = [
            WeatherData(temperature: 20.0, humidity: 60.0, timestamp: Date()),
            WeatherData(temperature: 25.0, humidity: 50.0, timestamp: Date()),
            WeatherData(temperature: 30.0, humidity: 80.0, timestamp: Date())
        ]
        
        let repository = MockDataRepository(mockData: mockWeatherData, delay: 0.1)
        let service = WeatherService(repository: repository)
        
        // When & Then - 디버깅과 측정을 포함한 전체 파이프라인 테스트
        var processedItems: [(ProcessedWeatherData, TimingInfo)] = []
        var loggedTemperatures: [Double] = []
        
        let pipeline = service.processWeatherData()
            .debug("WeatherPipeline")
            .log { data in
                loggedTemperatures.append(data.temperature)
            }
            .measure()
        
        for try await (processed, timing) in pipeline {
            processedItems.append((processed, timing))
            print("처리 시간: \(String(format: "%.3f", timing.processingTime))초")
            print("평균 시간: \(String(format: "%.3f", timing.averageTime))초")
        }
        
        // Then
        XCTAssertEqual(processedItems.count, 3)
        XCTAssertEqual(loggedTemperatures, [20.0, 25.0, 30.0])
        
        // 첫 번째 아이템 검증
        let firstItem = processedItems[0].0
        XCTAssertEqual(firstItem.temperature, 20.0)
        XCTAssertEqual(firstItem.temperatureF, 68.0)
        XCTAssertTrue(firstItem.isComfortable)
        
        // 마지막 아이템 검증
        let lastItem = processedItems[2].0
        XCTAssertEqual(lastItem.temperature, 30.0)
        XCTAssertFalse(lastItem.isComfortable) // 온도가 높고 습도도 높음
    }
    
    func testErrorRecovery() async throws {
        // Given
        let repository = MockDataRepository<WeatherData>(
            mockData: [
                WeatherData(temperature: 20.0, humidity: 60.0, timestamp: Date()),
                WeatherData(temperature: 25.0, humidity: 50.0, timestamp: Date())
            ],
            shouldFail: false,
            delay: 0.05
        )
        
        // 두 번째 요소 이후 에러 발생하도록 설정된 Mock
        let failingRepository = MockAsyncSequence(
            elements: [
                WeatherData(temperature: 20.0, humidity: 60.0, timestamp: Date()),
                WeatherData(temperature: 25.0, humidity: 50.0, timestamp: Date()),
                WeatherData(temperature: 30.0, humidity: 80.0, timestamp: Date())
            ],
            throwAfterCount: 2
        )
        
        // When
        var successCount = 0
        var errorOccurred = false
        
        do {
            for try await weather in failingRepository {
                successCount += 1
                print("성공적으로 처리됨: \(weather.temperature)°C")
            }
        } catch {
            errorOccurred = true
            print("에러 발생: \(error)")
        }
        
        // Then
        XCTAssertEqual(successCount, 2) // 첫 2개는 성공
        XCTAssertTrue(errorOccurred) // 그 다음 에러 발생
    }
}

// 테스트 실행 및 리포트 생성
class TestReportGenerator {
    static func generateReport(testResults: [TestResult]) {
        print("\n" + "=" * 60)
        print("📊 AsyncSequence 테스트 리포트")
        print("=" * 60)
        
        let totalTests = testResults.count
        let passedTests = testResults.filter { $0.passed }.count
        let failedTests = totalTests - passedTests
        
        print("총 테스트 수: \(totalTests)")
        print("통과: \(passedTests)")
        print("실패: \(failedTests)")
        print("통과율: \(String(format: "%.1f", Double(passedTests) / Double(totalTests) * 100))%")
        
        if failedTests > 0 {
            print("\n❌ 실패한 테스트:")
            for result in testResults.filter({ !$0.passed }) {
                print("  • \(result.name): \(result.error?.localizedDescription ?? "알 수 없는 오류")")
            }
        }
        
        let averageExecutionTime = testResults.map { $0.executionTime }.reduce(0, +) / Double(totalTests)
        print("\n⏱️ 평균 실행 시간: \(String(format: "%.3f", averageExecutionTime))초")
        
        print("=" * 60)
    }
}

struct TestResult {
    let name: String
    let passed: Bool
    let executionTime: TimeInterval
    let error: Error?
}
```

### 8. 실제 테스트 실행

```swift
// 실제 테스트 실행 예제
Task {
    print("🧪 AsyncSequence 테스트 스위트 실행")
    
    var testResults: [TestResult] = []
    
    // 기본 기능 테스트
    do {
        let startTime = Date()
        
        let stream = AsyncStream<Int> { continuation in
            Task {
                for i in 1...5 {
                    continuation.yield(i)
                    try? await Task.sleep(nanoseconds: 10_000_000)
                }
                continuation.finish()
            }
        }
        
        let results = try await AsyncSequenceTestHelper.collect(
            stream.debug("BasicTest").measure()
        )
        
        let executionTime = Date().timeIntervalSince(startTime)
        let passed = results.count == 5
        
        testResults.append(TestResult(
            name: "Basic Stream Test",
            passed: passed,
            executionTime: executionTime,
            error: nil
        ))
        
    } catch {
        testResults.append(TestResult(
            name: "Basic Stream Test",
            passed: false,
            executionTime: 0,
            error: error
        ))
    }
    
    // 에러 처리 테스트
    do {
        let startTime = Date()
        
        let failingStream = MockAsyncSequence(
            elements: [1, 2, 3, 4, 5],
            shouldThrow: true
        )
        
        do {
            let _ = try await AsyncSequenceTestHelper.collect(failingStream)
            // 에러가 발생해야 하므로 실패
            testResults.append(TestResult(
                name: "Error Handling Test",
                passed: false,
                executionTime: Date().timeIntervalSince(startTime),
                error: TestError.unexpectedSuccess
            ))
        } catch MockError.testError {
            // 예상된 에러이므로 성공
            testResults.append(TestResult(
                name: "Error Handling Test",
                passed: true,
                executionTime: Date().timeIntervalSince(startTime),
                error: nil
            ))
        }
        
    } catch {
        testResults.append(TestResult(
            name: "Error Handling Test",
            passed: false,
            executionTime: 0,
            error: error
        ))
    }
    
    // 성능 테스트
    do {
        let startTime = Date()
        let elementCount = 1000
        
        let performanceStream = AsyncStream<Int> { continuation in
            Task {
                for i in 0..<elementCount {
                    continuation.yield(i)
                }
                continuation.finish()
            }
        }
        
        let results = try await AsyncSequenceTestHelper.collect(performanceStream)
        let executionTime = Date().timeIntervalSince(startTime)
        let throughput = Double(elementCount) / executionTime
        
        let passed = results.count == elementCount && throughput > 10000 // 10K 요소/초
        
        testResults.append(TestResult(
            name: "Performance Test",
            passed: passed,
            executionTime: executionTime,
            error: nil
        ))
        
        print("처리율: \(String(format: "%.0f", throughput)) 요소/초")
        
    } catch {
        testResults.append(TestResult(
            name: "Performance Test",
            passed: false,
            executionTime: 0,
            error: error
        ))
    }
    
    // 리포트 생성
    TestReportGenerator.generateReport(testResults: testResults)
}

enum TestError: Error {
    case unexpectedSuccess
}
```

---

## 🤔 퀴즈

1. **AsyncSequence 테스트에서 가장 중요한 고려사항은?**
   - A) 테스트 실행 속도
   - B) 타임아웃과 비동기 동작의 적절한 검증
   - C) 메모리 사용량만 체크
   - D) 동기 테스트로 충분함

2. **Mock 객체를 만들 때 주의해야 할 점은?**
   - A) 실제 동작과 유사한 타이밍과 에러 시뮬레이션
   - B) 빠른 실행만 고려
   - C) 에러는 시뮬레이션하지 않음
   - D) 동기 방식으로만 구현

3. **디버깅 시 성능에 미치는 영향을 최소화하려면?**
   - A) 디버깅 코드를 항상 포함
   - B) 조건부 디버깅과 프로덕션에서는 제거
   - C) 디버깅은 불필요
   - D) 모든 요소를 로깅

<details>
<summary>정답 보기</summary>

1. B) 타임아웃과 비동기 동작의 적절한 검증
2. A) 실제 동작과 유사한 타이밍과 에러 시뮬레이션
3. B) 조건부 디버깅과 프로덕션에서는 제거

</details>

---

## 💡 연습문제

**문제**: 앞서 구현한 실시간 주식 데이터 스트림의 전체 테스트 슈트를 작성해보세요.

**요구사항**:
- 성공 케이스, 에러 케이스, 취소 케이스를 모두 포함
- Mock 객체를 사용한 단위 테스트
- 성능 테스트 포함
- 디버깅 도구 활용
- 통합 테스트 작성

<details>
<summary>해답 보기</summary>

```swift
import XCTest

// 주식 데이터 모델 (테스트용 간소화)
struct StockPrice: Equatable {
    let symbol: String
    let price: Double
    let timestamp: Date
}

// 주식 서비스 (테스트 대상)
class StockService {
    private let dataProvider: StockDataProvider
    
    init(dataProvider: StockDataProvider) {
        self.dataProvider = dataProvider
    }
    
    func getStockPrices(symbols: [String]) -> AsyncThrowingStream<StockPrice, Error> {
        dataProvider.streamPrices(for: symbols)
    }
    
    func getFilteredPrices(symbols: [String], minPrice: Double) -> AsyncThrowingStream<StockPrice, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    let priceStream = dataProvider.streamPrices(for: symbols)
                    
                    for try await price in priceStream {
                        if price.price >= minPrice {
                            continuation.yield(price)
                        }
                    }
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
}

// 데이터 제공자 프로토콜
protocol StockDataProvider {
    func streamPrices(for symbols: [String]) -> AsyncThrowingStream<StockPrice, Error>
}

// Mock 데이터 제공자
class MockStockDataProvider: StockDataProvider {
    private let mockPrices: [StockPrice]
    private let shouldFail: Bool
    private let delay: TimeInterval
    private let failAfterCount: Int?
    
    init(mockPrices: [StockPrice], shouldFail: Bool = false, delay: TimeInterval = 0, failAfterCount: Int? = nil) {
        self.mockPrices = mockPrices
        self.shouldFail = shouldFail
        self.delay = delay
        self.failAfterCount = failAfterCount
    }
    
    func streamPrices(for symbols: [String]) -> AsyncThrowingStream<StockPrice, Error> {
        AsyncThrowingStream { continuation in
            Task {
                if shouldFail && failAfterCount == nil {
                    continuation.finish(throwing: StockError.networkError)
                    return
                }
                
                for (index, price) in mockPrices.enumerated() {
                    if symbols.contains(price.symbol) {
                        if let failAfter = failAfterCount, index == failAfter {
                            continuation.finish(throwing: StockError.networkError)
                            return
                        }
                        
                        if delay > 0 {
                            try await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
                        }
                        
                        continuation.yield(price)
                    }
                }
                
                continuation.finish()
            }
        }
    }
}

enum StockError: Error, Equatable {
    case networkError
    case invalidSymbol
    case rateLimitExceeded
}

// 테스트 클래스
class StockServiceTests: XCTestCase {
    
    var mockDataProvider: MockStockDataProvider!
    var stockService: StockService!
    
    override func setUp() {
        super.setUp()
        // 각 테스트마다 새로운 인스턴스 생성
    }
    
    override func tearDown() {
        mockDataProvider = nil
        stockService = nil
        super.tearDown()
    }
    
    // MARK: - 성공 케이스 테스트
    
    func testGetStockPricesSuccess() async throws {
        // Given
        let mockPrices = [
            StockPrice(symbol: "AAPL", price: 150.0, timestamp: Date()),
            StockPrice(symbol: "GOOGL", price: 2500.0, timestamp: Date()),
            StockPrice(symbol: "MSFT", price: 300.0, timestamp: Date())
        ]
        
        mockDataProvider = MockStockDataProvider(mockPrices: mockPrices, delay: 0.01)
        stockService = StockService(dataProvider: mockDataProvider)
        
        // When
        let prices = try await AsyncSequenceTestHelper.collect(
            stockService.getStockPrices(symbols: ["AAPL", "GOOGL", "MSFT"]),
            timeout: 5.0
        )
        
        // Then
        XCTAssertEqual(prices.count, 3)
        XCTAssertEqual(prices[0].symbol, "AAPL")
        XCTAssertEqual(prices[0].price, 150.0)
    }
    
    func testFilteredPricesSuccess() async throws {
        // Given
        let mockPrices = [
            StockPrice(symbol: "AAPL", price: 150.0, timestamp: Date()),
            StockPrice(symbol: "GOOGL", price: 2500.0, timestamp: Date()),
            StockPrice(symbol: "PENNY", price: 1.0, timestamp: Date())
        ]
        
        mockDataProvider = MockStockDataProvider(mockPrices: mockPrices)
        stockService = StockService(dataProvider: mockDataProvider)
        
        // When
        let filteredPrices = try await AsyncSequenceTestHelper.collect(
            stockService.getFilteredPrices(symbols: ["AAPL", "GOOGL", "PENNY"], minPrice: 100.0)
        )
        
        // Then
        XCTAssertEqual(filteredPrices.count, 2) // PENNY 제외
        XCTAssertTrue(filteredPrices.allSatisfy { $0.price >= 100.0 })
    }
    
    // MARK: - 에러 케이스 테스트
    
    func testGetStockPricesNetworkError() async throws {
        // Given
        mockDataProvider = MockStockDataProvider(mockPrices: [], shouldFail: true)
        stockService = StockService(dataProvider: mockDataProvider)
        
        // When & Then
        do {
            let _ = try await AsyncSequenceTestHelper.collect(
                stockService.getStockPrices(symbols: ["AAPL"]),
                timeout: 2.0
            )
            XCTFail("네트워크 에러가 발생해야 함")
        } catch StockError.networkError {
            // 예상된 에러
        } catch {
            XCTFail("예상치 못한 에러: \(error)")
        }
    }
    
    func testPartialFailure() async throws {
        // Given
        let mockPrices = [
            StockPrice(symbol: "AAPL", price: 150.0, timestamp: Date()),
            StockPrice(symbol: "GOOGL", price: 2500.0, timestamp: Date()),
            StockPrice(symbol: "MSFT", price: 300.0, timestamp: Date())
        ]
        
        mockDataProvider = MockStockDataProvider(
            mockPrices: mockPrices,
            failAfterCount: 2 // 2개 처리 후 실패
        )
        stockService = StockService(dataProvider: mockDataProvider)
        
        // When
        var receivedPrices: [StockPrice] = []
        var errorOccurred = false
        
        do {
            for try await price in stockService.getStockPrices(symbols: ["AAPL", "GOOGL", "MSFT"]) {
                receivedPrices.append(price)
            }
        } catch StockError.networkError {
            errorOccurred = true
        } catch {
            XCTFail("예상치 못한 에러: \(error)")
        }
        
        // Then
        XCTAssertEqual(receivedPrices.count, 2) // 2개만 받고 에러
        XCTAssertTrue(errorOccurred)
    }
    
    // MARK: - 성능 테스트
    
    func testThroughputPerformance() async throws {
        // Given
        let largeDataSet = (0..<10_000).map { index in
            StockPrice(
                symbol: "STOCK\(index % 100)",
                price: Double.random(in: 1...1000),
                timestamp: Date()
            )
        }
        
        mockDataProvider = MockStockDataProvider(mockPrices: largeDataSet)
        stockService = StockService(dataProvider: mockDataProvider)
        
        // When
        let startTime = Date()
        let prices = try await AsyncSequenceTestHelper.collect(
            stockService.getStockPrices(symbols: Array(0..<100).map { "STOCK\($0)" }),
            timeout: 10.0
        )
        let endTime = Date()
        
        // Then
        let duration = endTime.timeIntervalSince(startTime)
        let throughput = Double(prices.count) / duration
        
        XCTAssertEqual(prices.count, 10_000)
        XCTAssertGreaterThan(throughput, 1000) // 최소 1000 항목/초
        
        print("주식 데이터 처리율: \(String(format: "%.0f", throughput)) 항목/초")
    }
    
    // MARK: - 취소 테스트
    
    func testCancellation() async throws {
        // Given
        let largeMockPrices = (0..<1000).map { index in
            StockPrice(
                symbol: "AAPL",
                price: Double(index),
                timestamp: Date()
            )
        }
        
        mockDataProvider = MockStockDataProvider(mockPrices: largeMockPrices, delay: 0.01)
        stockService = StockService(dataProvider: mockDataProvider)
        
        // When
        let task = Task {
            try await AsyncSequenceTestHelper.collect(
                stockService.getStockPrices(symbols: ["AAPL"]),
                count: 10
            )
        }
        
        let prices = try await task.value
        
        // Then
        XCTAssertEqual(prices.count, 10)
        XCTAssertTrue(task.isCancelled == false) // 정상 완료
    }
    
    // MARK: - 통합 테스트
    
    func testEndToEndStockProcessing() async throws {
        // Given
        let mockPrices = [
            StockPrice(symbol: "AAPL", price: 150.0, timestamp: Date()),
            StockPrice(symbol: "GOOGL", price: 2500.0, timestamp: Date()),
            StockPrice(symbol: "TSLA", price: 800.0, timestamp: Date()),
            StockPrice(symbol: "PENNY", price: 5.0, timestamp: Date())
        ]
        
        mockDataProvider = MockStockDataProvider(mockPrices: mockPrices, delay: 0.05)
        stockService = StockService(dataProvider: mockDataProvider)
        
        // When - 디버깅과 측정을 포함한 전체 파이프라인
        var processedPrices: [(StockPrice, TimingInfo)] = []
        var loggedSymbols: [String] = []
        
        let pipeline = stockService.getFilteredPrices(
            symbols: ["AAPL", "GOOGL", "TSLA", "PENNY"],
            minPrice: 100.0
        )
        .debug("StockPipeline")
        .log { price in
            loggedSymbols.append(price.symbol)
        }
        .measure()
        
        for try await (price, timing) in pipeline {
            processedPrices.append((price, timing))
        }
        
        // Then
        XCTAssertEqual(processedPrices.count, 3) // PENNY 제외
        XCTAssertEqual(loggedSymbols, ["AAPL", "GOOGL", "TSLA"])
        
        // 타이밍 검증
        let averageTime = processedPrices.map { $0.1.processingTime }.reduce(0, +) / 3.0
        XCTAssertLessThan(averageTime, 0.1) // 평균 0.1초 미만
        
        // 가격 검증
        XCTAssertTrue(processedPrices.allSatisfy { $0.0.price >= 100.0 })
    }
}

// 테스트 실행기
class StockServiceTestRunner {
    static func runAllTests() async {
        let testSuite = StockServiceTests()
        var results: [TestResult] = []
        
        // 각 테스트 실행
        let tests: [(String, () async throws -> Void)] = [
            ("Stock Prices Success", testSuite.testGetStockPricesSuccess),
            ("Filtered Prices Success", testSuite.testFilteredPricesSuccess),
            ("Network Error Handling", testSuite.testGetStockPricesNetworkError),
            ("Partial Failure Handling", testSuite.testPartialFailure),
            ("Throughput Performance", testSuite.testThroughputPerformance),
            ("Cancellation Test", testSuite.testCancellation),
            ("End-to-End Integration", testSuite.testEndToEndStockProcessing)
        ]
        
        for (testName, testMethod) in tests {
            let startTime = Date()
            var passed = false
            var error: Error?
            
            do {
                testSuite.setUp()
                try await testMethod()
                passed = true
            } catch let testError {
                error = testError
            }
            
            testSuite.tearDown()
            
            results.append(TestResult(
                name: testName,
                passed: passed,
                executionTime: Date().timeIntervalSince(startTime),
                error: error
            ))
        }
        
        // 결과 리포트
        TestReportGenerator.generateReport(testResults: results)
    }
}

// 실행
Task {
    await StockServiceTestRunner.runAllTests()
}
```

</details>

---

## 🎯 오늘의 핵심 포인트

1. **테스트 헬퍼**: AsyncSequence의 비동기 특성을 고려한 테스트 유틸리티
2. **Mock과 Stub**: 실제 동작을 시뮬레이션하는 테스트 객체
3. **성능 테스트**: 처리량과 메모리 사용량 검증
4. **디버깅 도구**: 개발 시 문제 해결을 위한 도구들
5. **통합 테스트**: 전체 시스템의 동작 검증

---

## 📝 다음 학습 미리보기

**Day 13**: 실제 프로덕션 사례 구현 - 실제 앱에서 사용할 수 있는 완전한 시스템을 구현합니다.

**준비사항**: 오늘의 테스팅 기법을 충분히 실습하고, 지금까지 학습한 모든 내용을 종합적으로 복습하세요.