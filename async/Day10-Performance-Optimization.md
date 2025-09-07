# Day 10: 병렬 처리와 성능 최적화
**학습 목표**: AsyncSequence의 성능 최적화 기법

---

## 📚 오늘의 학습 내용

### 1. 성능 최적화 개요

AsyncSequence의 성능을 최적화하기 위해서는 병렬 처리, 메모리 관리, 백프레셔 처리, 그리고 적절한 버퍼링 전략이 필요합니다.

### 2. 병렬 처리 구현

```swift
import Foundation

// AsyncSequence를 위한 병렬 처리 확장
extension AsyncSequence {
    // 병렬 맵핑
    func concurrentMap<T>(
        maxConcurrency: Int = ProcessInfo.processInfo.processorCount,
        _ transform: @escaping @Sendable (Element) async throws -> T
    ) -> AsyncThrowingStream<T, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    await withThrowingTaskGroup(of: (Int, T).self, returning: Void.self) { group in
                        var index = 0
                        var results: [Int: T] = [:]
                        var nextOutputIndex = 0
                        var activeTasks = 0
                        var iterator = makeAsyncIterator()
                        var finished = false
                        
                        // 초기 작업들 시작
                        while activeTasks < maxConcurrency && !finished {
                            if let element = try await iterator.next() {
                                let currentIndex = index
                                index += 1
                                activeTasks += 1
                                
                                group.addTask {
                                    let result = try await transform(element)
                                    return (currentIndex, result)
                                }
                            } else {
                                finished = true
                            }
                        }
                        
                        // 결과 처리
                        do {
                            for try await (resultIndex, result) in group {
                                results[resultIndex] = result
                                activeTasks -= 1
                                
                                // 순서대로 결과 출력
                                while let result = results.removeValue(forKey: nextOutputIndex) {
                                    continuation.yield(result)
                                    nextOutputIndex += 1
                                }
                                
                                // 새 작업 시작
                                if !finished && activeTasks < maxConcurrency {
                                    if let element = try await iterator.next() {
                                        let currentIndex = index
                                        index += 1
                                        activeTasks += 1
                                        
                                        group.addTask {
                                            let result = try await transform(element)
                                            return (currentIndex, result)
                                        }
                                    } else {
                                        finished = true
                                    }
                                }
                                
                                if finished && activeTasks == 0 {
                                    break
                                }
                            }
                        } catch {
                            throw error
                        }
                        
                        continuation.finish()
                    }
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
    
    // 청크 단위로 처리
    func chunked(size: Int) -> AsyncChunkedSequence<Self> {
        AsyncChunkedSequence(base: self, chunkSize: size)
    }
    
    // 병렬 필터링
    func concurrentFilter(
        maxConcurrency: Int = ProcessInfo.processInfo.processorCount,
        _ predicate: @escaping @Sendable (Element) async throws -> Bool
    ) -> AsyncThrowingStream<Element, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    await withThrowingTaskGroup(of: (Int, Element?).self) { group in
                        var index = 0
                        var results: [Int: Element?] = [:]
                        var nextOutputIndex = 0
                        var activeTasks = 0
                        var iterator = makeAsyncIterator()
                        var finished = false
                        
                        while !finished || activeTasks > 0 {
                            // 새 작업 시작
                            while activeTasks < maxConcurrency && !finished {
                                if let element = try await iterator.next() {
                                    let currentIndex = index
                                    index += 1
                                    activeTasks += 1
                                    
                                    group.addTask {
                                        let passes = try await predicate(element)
                                        return (currentIndex, passes ? element : nil)
                                    }
                                } else {
                                    finished = true
                                }
                            }
                            
                            // 결과 처리
                            if let (resultIndex, result) = try await group.next() {
                                results[resultIndex] = result
                                activeTasks -= 1
                                
                                // 순서대로 출력
                                while results.keys.contains(nextOutputIndex) {
                                    if let result = results.removeValue(forKey: nextOutputIndex), let element = result {
                                        continuation.yield(element)
                                    }
                                    nextOutputIndex += 1
                                }
                            }
                        }
                        
                        continuation.finish()
                    }
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
}

// 청크 처리를 위한 AsyncSequence 구현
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

### 3. 메모리 최적화

```swift
// 원형 버퍼를 사용한 메모리 효율적인 AsyncSequence
struct CircularBuffer<Element> {
    private var storage: [Element?]
    private var head = 0
    private var tail = 0
    private var count = 0
    
    let capacity: Int
    
    init(capacity: Int) {
        self.capacity = capacity
        self.storage = Array(repeating: nil, count: capacity)
    }
    
    var isEmpty: Bool { count == 0 }
    var isFull: Bool { count == capacity }
    
    mutating func append(_ element: Element) -> Bool {
        guard !isFull else { return false }
        
        storage[tail] = element
        tail = (tail + 1) % capacity
        count += 1
        return true
    }
    
    mutating func removeFirst() -> Element? {
        guard !isEmpty else { return nil }
        
        let element = storage[head]
        storage[head] = nil
        head = (head + 1) % capacity
        count -= 1
        
        return element
    }
}

// 메모리 효율적인 버퍼드 AsyncSequence
actor BufferedAsyncSequence<Element>: AsyncSequence {
    private var buffer = CircularBuffer<Element>(capacity: 1000)
    private var continuation: AsyncStream<Element>.Continuation?
    private var isFinished = false
    private var waitingProducers: [CheckedContinuation<Bool, Never>] = []
    
    func makeAsyncIterator() -> AsyncIterator {
        let stream = AsyncStream<Element> { continuation in
            Task {
                await self.setContinuation(continuation)
            }
        }
        return AsyncIterator(stream: stream)
    }
    
    private func setContinuation(_ continuation: AsyncStream<Element>.Continuation) {
        self.continuation = continuation
        
        // 버퍼의 기존 요소들 전송
        while let element = buffer.removeFirst() {
            continuation.yield(element)
        }
        
        if isFinished {
            continuation.finish()
        }
    }
    
    func yield(_ element: Element) async -> Bool {
        if let continuation = continuation {
            continuation.yield(element)
            
            // 대기 중인 프로듀서가 있다면 깨우기
            if !waitingProducers.isEmpty {
                let waiting = waitingProducers.removeFirst()
                waiting.resume(returning: true)
            }
            
            return true
        } else {
            // 버퍼에 공간이 있는지 확인
            if buffer.append(element) {
                return true
            } else {
                // 백프레셔 - 대기
                return await withCheckedContinuation { continuation in
                    waitingProducers.append(continuation)
                }
            }
        }
    }
    
    func finish() {
        isFinished = true
        continuation?.finish()
        
        // 모든 대기 중인 프로듀서에게 완료 신호
        for waiting in waitingProducers {
            waiting.resume(returning: false)
        }
        waitingProducers.removeAll()
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        private var iterator: AsyncStream<Element>.AsyncIterator
        
        init(stream: AsyncStream<Element>) {
            self.iterator = stream.makeAsyncIterator()
        }
        
        mutating func next() async -> Element? {
            await iterator.next()
        }
    }
}
```

### 4. 성능 측정 및 모니터링

```swift
// 성능 모니터링 도구
class AsyncSequencePerformanceMonitor {
    private var startTime: Date?
    private var elementCount = 0
    private var totalProcessingTime: TimeInterval = 0
    private var memoryUsage: [Int] = []
    
    func startMonitoring() {
        startTime = Date()
        elementCount = 0
        totalProcessingTime = 0
        memoryUsage.removeAll()
    }
    
    func recordElement(processingTime: TimeInterval) {
        elementCount += 1
        totalProcessingTime += processingTime
        
        // 메모리 사용량 기록 (시뮬레이션)
        let currentMemory = elementCount * 100 // 예시 값
        memoryUsage.append(currentMemory)
    }
    
    func getStats() -> PerformanceStats {
        let elapsed = Date().timeIntervalSince(startTime ?? Date())
        let throughput = Double(elementCount) / elapsed
        let avgProcessingTime = totalProcessingTime / Double(elementCount)
        let peakMemory = memoryUsage.max() ?? 0
        
        return PerformanceStats(
            elementsProcessed: elementCount,
            totalTime: elapsed,
            throughput: throughput,
            averageProcessingTime: avgProcessingTime,
            peakMemoryUsage: peakMemory
        )
    }
}

struct PerformanceStats {
    let elementsProcessed: Int
    let totalTime: TimeInterval
    let throughput: Double // elements per second
    let averageProcessingTime: TimeInterval
    let peakMemoryUsage: Int
    
    func printReport() {
        print("📊 성능 통계:")
        print("  처리된 요소: \(elementsProcessed)개")
        print("  총 시간: \(String(format: "%.2f", totalTime))초")
        print("  처리율: \(String(format: "%.1f", throughput)) 요소/초")
        print("  평균 처리 시간: \(String(format: "%.4f", averageProcessingTime))초")
        print("  최대 메모리 사용량: \(peakMemoryUsage) bytes")
    }
}

// 성능 측정이 가능한 AsyncSequence 확장
extension AsyncSequence {
    func measurePerformance() -> AsyncMeasuredSequence<Self> {
        AsyncMeasuredSequence(base: self)
    }
}

struct AsyncMeasuredSequence<Base: AsyncSequence>: AsyncSequence {
    typealias Element = (element: Base.Element, processingTime: TimeInterval)
    
    let base: Base
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(base: base.makeAsyncIterator())
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        var baseIterator: Base.AsyncIterator
        
        mutating func next() async throws -> Element? {
            let startTime = Date()
            
            guard let element = try await baseIterator.next() else {
                return nil
            }
            
            let processingTime = Date().timeIntervalSince(startTime)
            return (element: element, processingTime: processingTime)
        }
    }
}
```

### 5. 고성능 데이터 처리 파이프라인

```swift
// 고성능 데이터 처리 파이프라인 
class HighPerformanceDataPipeline<Input, Output> {
    private let concurrencyLevel: Int
    private let bufferSize: Int
    private let monitor = AsyncSequencePerformanceMonitor()
    
    init(concurrencyLevel: Int = ProcessInfo.processInfo.processorCount, bufferSize: Int = 1000) {
        self.concurrencyLevel = concurrencyLevel
        self.bufferSize = bufferSize
    }
    
    func process<S: AsyncSequence>(
        _ input: S,
        batchSize: Int = 100,
        transform: @escaping @Sendable ([S.Element]) async throws -> [Output]
    ) -> AsyncThrowingStream<[Output], Error> where S.Element == Input {
        
        AsyncThrowingStream { continuation in
            Task {
                monitor.startMonitoring()
                
                do {
                    // 청크 단위로 처리
                    let chunkedInput = input.chunked(size: batchSize)
                    
                    // 병렬 처리
                    let processedStream = chunkedInput.concurrentMap(
                        maxConcurrency: concurrencyLevel
                    ) { chunk in
                        let startTime = Date()
                        let result = try await transform(chunk)
                        let processingTime = Date().timeIntervalSince(startTime)
                        
                        // 성능 모니터링
                        await MainActor.run {
                            self.monitor.recordElement(processingTime: processingTime)
                        }
                        
                        return result
                    }
                    
                    for try await batch in processedStream {
                        continuation.yield(batch)
                    }
                    
                    continuation.finish()
                    
                    // 성능 통계 출력
                    let stats = monitor.getStats()
                    stats.printReport()
                    
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
    
    // 스트림 파이프라인 체이닝
    func createPipeline<S: AsyncSequence>(
        input: S,
        stages: [(String, @Sendable ([S.Element]) async throws -> [S.Element])]
    ) -> AsyncThrowingStream<[S.Element], Error> {
        
        AsyncThrowingStream { continuation in
            Task {
                do {
                    var currentStream: AsyncThrowingStream<[S.Element], Error> = input.chunked(size: 100).map { [$0] }.eraseToAsyncThrowingStream()
                    
                    for (stageName, transform) in stages {
                        print("🔄 파이프라인 단계 시작: \(stageName)")
                        
                        currentStream = currentStream.concurrentMap(maxConcurrency: concurrencyLevel) { batch in
                            return try await transform(batch.flatMap { $0 })
                        }
                    }
                    
                    for try await result in currentStream {
                        continuation.yield(result)
                    }
                    
                    continuation.finish()
                    
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
}

// AsyncSequence를 AsyncThrowingStream으로 변환하는 확장
extension AsyncSequence {
    func eraseToAsyncThrowingStream() -> AsyncThrowingStream<Element, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    for try await element in self {
                        continuation.yield(element)
                    }
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
}
```

### 6. 실제 성능 최적화 예제

```swift
// 대용량 로그 파일 처리 최적화 예제
struct LogEntry {
    let timestamp: Date
    let level: LogLevel
    let message: String
    let metadata: [String: String]
    
    enum LogLevel: String, CaseIterable {
        case debug = "DEBUG"
        case info = "INFO"
        case warning = "WARNING"
        case error = "ERROR"
    }
}

class OptimizedLogProcessor {
    private let pipeline = HighPerformanceDataPipeline<String, LogEntry>()
    
    func processLogFile(url: URL) -> AsyncThrowingStream<[LogEntry], Error> {
        // 파일을 라인 단위로 읽는 스트림 생성
        let lineStream = createFileLineStream(url: url)
        
        return pipeline.process(
            lineStream,
            batchSize: 1000 // 1000줄씩 배치 처리
        ) { lines in
            // 병렬로 로그 파싱
            return await withTaskGroup(of: LogEntry?.self) { group in
                for line in lines {
                    group.addTask {
                        return self.parseLogEntry(line)
                    }
                }
                
                var results: [LogEntry] = []
                for await entry in group {
                    if let entry = entry {
                        results.append(entry)
                    }
                }
                return results
            }
        }
    }
    
    private func createFileLineStream(url: URL) -> AsyncThrowingStream<String, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    let fileHandle = try FileHandle(forReadingFrom: url)
                    defer { fileHandle.closeFile() }
                    
                    var buffer = Data()
                    let chunkSize = 64 * 1024 // 64KB 청크
                    
                    while true {
                        let chunk = fileHandle.readData(ofLength: chunkSize)
                        if chunk.isEmpty { break }
                        
                        buffer.append(chunk)
                        
                        // 라인 추출
                        while let newlineIndex = buffer.firstIndex(of: 10) { // '\n'
                            let lineData = buffer.prefix(upTo: newlineIndex)
                            buffer = buffer.suffix(from: buffer.index(after: newlineIndex))
                            
                            if let line = String(data: lineData, encoding: .utf8) {
                                continuation.yield(line)
                            }
                        }
                    }
                    
                    // 마지막 라인 처리
                    if !buffer.isEmpty,
                       let line = String(data: buffer, encoding: .utf8) {
                        continuation.yield(line)
                    }
                    
                    continuation.finish()
                    
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
    
    private func parseLogEntry(_ line: String) -> LogEntry? {
        // 간단한 로그 파싱 (실제로는 정규표현식이나 더 정교한 파서 사용)
        let components = line.components(separatedBy: " ")
        guard components.count >= 3 else { return nil }
        
        let timestamp = Date() // 실제로는 타임스탬프 파싱
        let level = LogEntry.LogLevel(rawValue: components[1]) ?? .info
        let message = components[2...].joined(separator: " ")
        
        return LogEntry(
            timestamp: timestamp,
            level: level,
            message: message,
            metadata: [:]
        )
    }
}

// 사용 예제
Task {
    let processor = OptimizedLogProcessor()
    
    // 테스트 로그 파일 생성
    let testLogURL = FileManager.default.temporaryDirectory.appendingPathComponent("test.log")
    let testContent = """
    2024-01-01 INFO 애플리케이션 시작
    2024-01-01 DEBUG 사용자 로그인 시도
    2024-01-01 WARNING 메모리 사용량 높음
    2024-01-01 ERROR 데이터베이스 연결 실패
    2024-01-01 INFO 재시도 성공
    """
    
    try testContent.write(to: testLogURL, atomically: true, encoding: .utf8)
    
    print("📝 로그 파일 처리 시작")
    
    do {
        for try await logBatch in processor.processLogFile(url: testLogURL) {
            print("처리된 로그 배치: \(logBatch.count)개")
            
            // 에러 로그만 출력
            let errors = logBatch.filter { $0.level == .error }
            for error in errors {
                print("❌ \(error.message)")
            }
        }
    } catch {
        print("로그 처리 에러: \(error)")
    }
    
    // 테스트 파일 정리
    try? FileManager.default.removeItem(at: testLogURL)
}
```

### 7. 적응형 성능 최적화

```swift
// 시스템 리소스에 따른 적응형 처리
class AdaptiveProcessor {
    private var currentConcurrency: Int
    private let minConcurrency = 1
    private let maxConcurrency: Int
    private var lastThroughput: Double = 0
    private var performanceHistory: [Double] = []
    
    init() {
        self.maxConcurrency = ProcessInfo.processInfo.processorCount
        self.currentConcurrency = maxConcurrency / 2 // 중간값으로 시작
    }
    
    func processAdaptively<T, U>(
        _ stream: AsyncThrowingStream<T, Error>,
        transform: @escaping @Sendable (T) async throws -> U
    ) -> AsyncThrowingStream<U, Error> {
        
        AsyncThrowingStream { continuation in
            Task {
                var processedCount = 0
                let startTime = Date()
                
                do {
                    // 청크 단위로 처리하면서 성능 모니터링
                    let chunkedStream = stream.chunked(size: currentConcurrency * 10)
                    
                    for try await chunk in chunkedStream {
                        let chunkStartTime = Date()
                        
                        // 현재 동시성 레벨로 처리
                        let results = try await withThrowingTaskGroup(of: U.self) { group in
                            for item in chunk {
                                group.addTask {
                                    try await transform(item)
                                }
                            }
                            
                            var results: [U] = []
                            for try await result in group {
                                results.append(result)
                                continuation.yield(result)
                            }
                            return results
                        }
                        
                        processedCount += results.count
                        
                        // 성능 측정 및 동시성 조정
                        let chunkTime = Date().timeIntervalSince(chunkStartTime)
                        let chunkThroughput = Double(results.count) / chunkTime
                        
                        adjustConcurrency(currentThroughput: chunkThroughput)
                    }
                    
                    // 최종 통계
                    let totalTime = Date().timeIntervalSince(startTime)
                    let finalThroughput = Double(processedCount) / totalTime
                    
                    print("🎯 적응형 처리 완료:")
                    print("  처리된 항목: \(processedCount)개")
                    print("  최종 동시성 레벨: \(currentConcurrency)")
                    print("  최종 처리율: \(String(format: "%.1f", finalThroughput)) 항목/초")
                    
                    continuation.finish()
                    
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
    
    private func adjustConcurrency(currentThroughput: Double) {
        performanceHistory.append(currentThroughput)
        
        // 최근 5개 측정값만 유지
        if performanceHistory.count > 5 {
            performanceHistory.removeFirst()
        }
        
        guard performanceHistory.count >= 2 else { return }
        
        let recentThroughput = performanceHistory.suffix(3).reduce(0, +) / 3.0
        
        // 성능이 향상되었으면 동시성 증가, 감소했으면 동시성 감소
        if recentThroughput > lastThroughput * 1.1 {
            currentConcurrency = min(maxConcurrency, currentConcurrency + 1)
            print("🔼 동시성 증가: \(currentConcurrency)")
        } else if recentThroughput < lastThroughput * 0.9 {
            currentConcurrency = max(minConcurrency, currentConcurrency - 1)
            print("🔽 동시성 감소: \(currentConcurrency)")
        }
        
        lastThroughput = recentThroughput
    }
}
```

---

## 🤔 퀴즈

1. **AsyncSequence에서 병렬 처리 시 순서를 보장하려면?**
   - A) TaskGroup 없이 처리
   - B) 인덱스를 함께 처리하여 결과를 정렬
   - C) 순서 보장이 불가능
   - D) 단일 스레드로만 처리

2. **백프레셔(backpressure) 처리가 중요한 이유는?**
   - A) CPU 성능 향상을 위해
   - B) 메모리 오버플로우 방지와 시스템 안정성
   - C) 네트워크 속도 개선을 위해
   - D) 단순한 코드 작성을 위해

3. **메모리 사용량을 최적화하는 방법은?**
   - A) 모든 데이터를 한 번에 로드
   - B) 원형 버퍼와 청크 처리 활용
   - C) 단일 스레드 처리만 사용
   - D) 동기 방식으로 처리

<details>
<summary>정답 보기</summary>

1. B) 인덱스를 함께 처리하여 결과를 정렬
2. B) 메모리 오버플로우 방지와 시스템 안정성
3. B) 원형 버퍼와 청크 처리 활용

</details>

---

## 💡 연습문제

**문제**: 대용량 로그 파일을 처리하는 AsyncSequence를 구현하고 성능을 측정해보세요.

**요구사항**:
- 1GB 크기의 가상 로그 데이터 생성
- 병렬 처리로 로그 파싱
- 청크 단위 처리로 메모리 효율성 확보
- 성능 통계 수집 및 출력
- 적응형 동시성 레벨 조정

<details>
<summary>해답 보기</summary>

```swift
import Foundation

// 로그 처리 성능 최적화 예제
struct LogData {
    let id: Int
    let timestamp: Date
    let level: LogLevel
    let message: String
    let processingTime: TimeInterval
    
    enum LogLevel: String, CaseIterable {
        case debug = "DEBUG"
        case info = "INFO"
        case warning = "WARNING"
        case error = "ERROR"
        case critical = "CRITICAL"
    }
}

class HighPerformanceLogProcessor {
    private let monitor = AsyncSequencePerformanceMonitor()
    private var adaptiveConcurrency: Int
    private let maxConcurrency: Int
    
    init() {
        self.maxConcurrency = ProcessInfo.processInfo.processorCount
        self.adaptiveConcurrency = maxConcurrency / 2
    }
    
    func processLargeLogFile(recordCount: Int = 1_000_000) -> AsyncThrowingStream<[LogData], Error> {
        AsyncThrowingStream { continuation in
            Task {
                print("📊 대용량 로그 처리 시작 (\(recordCount)개 레코드)")
                self.monitor.startMonitoring()
                
                do {
                    // 가상 로그 스트림 생성
                    let logStream = self.generateVirtualLogStream(count: recordCount)
                    
                    // 청크 단위로 병렬 처리
                    let chunkedStream = logStream.chunked(size: 1000)
                    
                    var batchCount = 0
                    let startTime = Date()
                    
                    for try await chunk in chunkedStream {
                        let batchStartTime = Date()
                        
                        // 병렬 처리
                        let processedBatch = try await self.processLogBatch(chunk)
                        
                        continuation.yield(processedBatch)
                        
                        batchCount += 1
                        let batchTime = Date().timeIntervalSince(batchStartTime)
                        
                        // 성능 모니터링
                        self.monitor.recordElement(processingTime: batchTime)
                        
                        // 진행 상황 출력
                        if batchCount % 100 == 0 {
                            let elapsed = Date().timeIntervalSince(startTime)
                            let throughput = Double(batchCount * 1000) / elapsed
                            print("🔄 진행률: \(batchCount * 1000) / \(recordCount) (\(String(format: "%.1f", throughput)) 레코드/초)")
                        }
                        
                        // 적응형 동시성 조정
                        self.adjustConcurrency(batchTime: batchTime, batchSize: chunk.count)
                    }
                    
                    continuation.finish()
                    
                    // 최종 성능 통계
                    let stats = self.monitor.getStats()
                    self.printFinalReport(stats: stats, totalRecords: recordCount)
                    
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
    
    private func generateVirtualLogStream(count: Int) -> AsyncStream<String> {
        AsyncStream { continuation in
            Task {
                let levels = LogData.LogLevel.allCases
                let messageTemplates = [
                    "사용자 로그인 성공",
                    "데이터베이스 쿼리 실행",
                    "API 요청 처리",
                    "캐시 업데이트",
                    "메모리 사용량 체크",
                    "네트워크 연결 확인",
                    "파일 읽기 작업",
                    "보안 검증 완료"
                ]
                
                for i in 0..<count {
                    let level = levels.randomElement()!
                    let message = messageTemplates.randomElement()!
                    let timestamp = Date().addingTimeInterval(-Double.random(in: 0...86400))
                    
                    let logLine = "\(i) [\(timestamp)] \(level.rawValue) \(message)"
                    continuation.yield(logLine)
                    
                    // CPU 부하 분산을 위한 미세한 지연
                    if i % 10000 == 0 {
                        try? await Task.sleep(nanoseconds: 1_000_000) // 1ms
                    }
                }
                
                continuation.finish()
            }
        }
    }
    
    private func processLogBatch(_ batch: [String]) async throws -> [LogData] {
        return try await withThrowingTaskGroup(of: LogData?.self) { group in
            let concurrency = min(adaptiveConcurrency, batch.count)
            let chunkSize = max(1, batch.count / concurrency)
            
            for i in stride(from: 0, to: batch.count, by: chunkSize) {
                let endIndex = min(i + chunkSize, batch.count)
                let chunk = Array(batch[i..<endIndex])
                
                group.addTask {
                    var results: [LogData] = []
                    
                    for logLine in chunk {
                        if let logData = try await self.parseLogLine(logLine) {
                            results.append(logData)
                        }
                    }
                    
                    return results.first // 간단화를 위해 첫 번째만 반환
                }
            }
            
            var processedLogs: [LogData] = []
            for try await result in group {
                if let logData = result {
                    processedLogs.append(logData)
                }
            }
            
            return processedLogs
        }
    }
    
    private func parseLogLine(_ line: String) async throws -> LogData? {
        let parseStartTime = Date()
        
        // 시뮬레이션된 파싱 작업
        try await Task.sleep(nanoseconds: UInt64.random(in: 1_000...10_000)) // 1-10 마이크로초
        
        let components = line.components(separatedBy: " ")
        guard components.count >= 4,
              let id = Int(components[0]) else {
            return nil
        }
        
        let level = LogData.LogLevel.allCases.randomElement() ?? .info
        let message = components[3...].joined(separator: " ")
        let processingTime = Date().timeIntervalSince(parseStartTime)
        
        return LogData(
            id: id,
            timestamp: Date(),
            level: level,
            message: message,
            processingTime: processingTime
        )
    }
    
    private func adjustConcurrency(batchTime: TimeInterval, batchSize: Int) {
        let throughput = Double(batchSize) / batchTime
        
        // 처리율이 좋으면 동시성 증가, 나쁘면 감소
        if throughput > 5000 && adaptiveConcurrency < maxConcurrency {
            adaptiveConcurrency += 1
            print("⬆️ 동시성 증가: \(adaptiveConcurrency)")
        } else if throughput < 1000 && adaptiveConcurrency > 1 {
            adaptiveConcurrency -= 1
            print("⬇️ 동시성 감소: \(adaptiveConcurrency)")
        }
    }
    
    private func printFinalReport(stats: PerformanceStats, totalRecords: Int) {
        print("\n" + "=" * 60)
        print("🏁 대용량 로그 처리 완료")
        print("=" * 60)
        print("총 레코드 수: \(totalRecords)개")
        print("처리 시간: \(String(format: "%.2f", stats.totalTime))초")
        print("평균 처리율: \(String(format: "%.1f", stats.throughput)) 레코드/초")
        print("최종 동시성 레벨: \(adaptiveConcurrency)")
        print("처리된 배치 수: \(stats.elementsProcessed)개")
        
        let recordsPerSecond = Double(totalRecords) / stats.totalTime
        print("전체 처리율: \(String(format: "%.1f", recordsPerSecond)) 레코드/초")
        
        // 성능 등급 평가
        let performanceGrade: String
        if recordsPerSecond > 100000 {
            performanceGrade = "🚀 우수"
        } else if recordsPerSecond > 50000 {
            performanceGrade = "✅ 양호"
        } else if recordsPerSecond > 10000 {
            performanceGrade = "⚠️ 보통"
        } else {
            performanceGrade = "❌ 개선 필요"
        }
        
        print("성능 등급: \(performanceGrade)")
        print("=" * 60)
    }
}

// 테스트 실행
Task {
    let processor = HighPerformanceLogProcessor()
    
    // 100만개 레코드 처리 테스트
    do {
        var totalProcessed = 0
        var errorCount = 0
        var criticalCount = 0
        
        for try await batch in processor.processLargeLogFile(recordCount: 100_000) {
            totalProcessed += batch.count
            
            // 통계 집계
            errorCount += batch.filter { $0.level == .error || $0.level == .critical }.count
            criticalCount += batch.filter { $0.level == .critical }.count
        }
        
        print("\n📈 처리 결과 요약:")
        print("총 처리된 로그: \(totalProcessed)개")
        print("에러/심각 로그: \(errorCount)개")
        print("심각 로그: \(criticalCount)개")
        
    } catch {
        print("❌ 로그 처리 중 오류 발생: \(error)")
    }
}
```

</details>

---

## 🎯 오늘의 핵심 포인트

1. **병렬 처리**: TaskGroup과 concurrentMap으로 성능 향상
2. **메모리 최적화**: 원형 버퍼와 청크 처리로 메모리 효율성
3. **백프레셔 관리**: 생산자와 소비자 속도 균형 조절
4. **성능 모니터링**: 실시간 성능 측정과 적응형 최적화
5. **적응형 처리**: 시스템 리소스에 따른 동적 조정

---

## 📝 다음 학습 미리보기

**Day 11**: 고급 패턴과 아키텍처 - 복잡한 시스템에서 AsyncSequence를 활용하는 고급 아키텍처 패턴을 학습합니다.

**준비사항**: 오늘의 성능 최적화 기법을 충분히 실습하고, 디자인 패턴과 아키텍처 기본 개념을 복습하세요.