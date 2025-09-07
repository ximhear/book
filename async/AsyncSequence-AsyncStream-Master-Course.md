# AsyncSequence & AsyncStream 마스터 코스
## 2주 완성 전문가 과정

---

## 📚 과정 개요

이 과정은 Swift의 AsyncSequence와 AsyncStream을 기초부터 전문가 수준까지 학습하는 2주 집중 코스입니다. Apple의 최신 비동기 프로그래밍 패러다임을 완전히 마스터하여 실제 프로젝트에서 효과적으로 활용할 수 있게 됩니다.

### 🎯 학습 목표
- AsyncSequence의 핵심 개념과 동작 원리 이해
- AsyncStream을 활용한 데이터 스트림 구현
- Custom AsyncSequence 생성 및 최적화
- 실제 앱에서의 고급 활용 패턴 습득
- 성능 최적화와 에러 핸들링 전문 기술

### 📋 선수 조건
- Swift 기본 문법 이해
- iOS 개발 경험 (기초 수준)
- Swift Concurrency 기본 개념 (async/await)

---

## 📅 일별 강의 목차

### 1주차: 기초부터 중급까지
- **[Day 1: AsyncSequence 기초 개념](Day01-AsyncSequence-Basics.md)**
- **[Day 2: AsyncStream 기본 사용법](Day02-AsyncStream-Basics.md)**
- **[Day 3: 변환과 필터링](Day03-Transformations.md)**
- **[Day 4: 병합과 결합](Day04-Merging-and-Combining.md)**
- **[Day 5: 사용자 정의 AsyncIterator](Day05-Custom-AsyncIterator.md)**
- **[Day 6: 에러 처리와 취소](Day06-Error-Handling-and-Cancellation.md)**
- **[Day 7: 1주차 프로젝트](Day07-Week1-Project.md)**

### 2주차: 고급 활용과 실무
- **[Day 8: SwiftUI와의 통합](Day08-SwiftUI-Integration.md)**
- **[Day 9: 네트워킹과 AsyncSequence](Day09-Networking-AsyncSequence.md)**
- **[Day 10: 성능 최적화](Day10-Performance-Optimization.md)**
- **[Day 11: 고급 패턴과 아키텍처](Day11-Advanced-Patterns.md)**
- **[Day 12: 테스팅과 디버깅](Day12-Testing-and-Debugging.md)**
- **[Day 13: 프로덕션 구현](Day13-Production-Implementation.md)**
- **[Day 14: 최종 프로젝트](Day14-Final-Project.md)**

---

## 📅 1주차: 기초부터 중급까지

### Day 1: AsyncSequence 기초 개념
**학습 목표**: AsyncSequence의 기본 개념과 for-await-in 루프 이해

#### 이론
AsyncSequence는 시간에 따라 비동기적으로 값들을 생성하는 시퀀스입니다.

```swift
import Foundation

// 기본 AsyncSequence 사용법
func basicAsyncSequenceDemo() async {
    let numbers = AsyncStream<Int> { continuation in
        Task {
            for i in 1...5 {
                try? await Task.sleep(nanoseconds: 1_000_000_000) // 1초 대기
                continuation.yield(i)
            }
            continuation.finish()
        }
    }
    
    for await number in numbers {
        print("받은 숫자: \(number)")
    }
}
```

#### 실습 예제
```swift
// 타이머 구현
struct AsyncTimer: AsyncSequence {
    typealias Element = Date
    
    let interval: TimeInterval
    let maxCount: Int?
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(interval: interval, maxCount: maxCount)
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        let interval: TimeInterval
        let maxCount: Int?
        private var count = 0
        
        mutating func next() async -> Date? {
            if let maxCount = maxCount, count >= maxCount {
                return nil
            }
            
            try? await Task.sleep(nanoseconds: UInt64(interval * 1_000_000_000))
            count += 1
            return Date()
        }
    }
}

// 사용 예
Task {
    let timer = AsyncTimer(interval: 2.0, maxCount: 3)
    for await time in timer {
        print("현재 시간: \(time)")
    }
}
```

#### 퀴즈 1
1. AsyncSequence와 일반 Sequence의 주요 차이점은 무엇인가요?
2. for-await-in 루프가 일반 for-in 루프와 다른 점은?
3. AsyncSequence를 구현하기 위해 필수적으로 구현해야 하는 메서드는?

#### 연습문제 1
1-10까지의 숫자를 2초 간격으로 출력하는 AsyncSequence를 구현해보세요.

---

### Day 2: AsyncStream 기초
**학습 목표**: AsyncStream의 기본 사용법과 continuation 이해

#### 이론
AsyncStream은 값들을 비동기적으로 생성하는 가장 간단한 방법입니다.

```swift
import Foundation

// AsyncStream 기본 사용법
let numberStream = AsyncStream<String> { continuation in
    Task {
        for i in 1...10 {
            await Task.sleep(1 * 1_000_000_000) // 1초 대기
            continuation.yield("숫자: \(i)")
        }
        continuation.finish()
    }
}

// 소비
Task {
    for await message in numberStream {
        print(message)
    }
    print("스트림 완료")
}
```

#### AsyncThrowingStream
```swift
enum NetworkError: Error {
    case connectionFailed
    case timeout
}

let dataStream = AsyncThrowingStream<Data, Error> { continuation in
    Task {
        do {
            // 시뮬레이션된 네트워크 요청
            for i in 1...5 {
                if i == 3 {
                    throw NetworkError.connectionFailed
                }
                let data = "Data chunk \(i)".data(using: .utf8)!
                continuation.yield(data)
                try await Task.sleep(nanoseconds: 500_000_000)
            }
            continuation.finish()
        } catch {
            continuation.finish(throwing: error)
        }
    }
}

// 에러 핸들링과 함께 사용
Task {
    do {
        for try await data in dataStream {
            print("받은 데이터: \(String(data: data, encoding: .utf8) ?? "")")
        }
    } catch {
        print("에러 발생: \(error)")
    }
}
```

#### 퀴즈 2
1. AsyncStream과 AsyncThrowingStream의 차이점은?
2. continuation.yield()와 continuation.finish()의 역할은?
3. AsyncStream에서 에러를 처리하는 방법은?

#### 연습문제 2
사용자 입력을 받아서 AsyncStream으로 전달하는 간단한 채팅 시뮬레이터를 만들어보세요.

---

### Day 3: AsyncSequence 변환과 조작
**학습 목표**: map, filter, reduce 등의 변환 연산자 활용

#### 이론
AsyncSequence는 다양한 변환 연산자를 지원합니다.

```swift
import Foundation

// map 연산자
let numbers = AsyncStream<Int> { continuation in
    Task {
        for i in 1...5 {
            continuation.yield(i)
            try? await Task.sleep(nanoseconds: 500_000_000)
        }
        continuation.finish()
    }
}

Task {
    // 숫자를 제곱으로 변환
    for await squared in numbers.map({ $0 * $0 }) {
        print("제곱: \(squared)")
    }
}
```

#### 고급 변환 예제
```swift
struct WeatherData {
    let temperature: Double
    let humidity: Double
    let timestamp: Date
}

let weatherStream = AsyncStream<WeatherData> { continuation in
    Task {
        for _ in 1...10 {
            let data = WeatherData(
                temperature: Double.random(in: 15...35),
                humidity: Double.random(in: 30...80),
                timestamp: Date()
            )
            continuation.yield(data)
            try? await Task.sleep(nanoseconds: 1_000_000_000)
        }
        continuation.finish()
    }
}

Task {
    // 필터링과 맵핑 조합
    for await temp in weatherStream
        .filter { $0.temperature > 25 } // 25도 이상만
        .map { $0.temperature } { // 온도만 추출
        print("높은 온도: \(temp)°C")
    }
}
```

#### 퀴즈 3
1. AsyncSequence에서 사용할 수 있는 주요 변환 연산자들은?
2. map과 compactMap의 차이점은?
3. filter 연산자의 동작 원리는?

#### 연습문제 3
랜덤한 숫자 스트림에서 짝수만 필터링하고 10을 곱한 결과를 출력하는 코드를 작성하세요.

---

### Day 4: 병합과 결합 연산
**학습 목표**: 여러 AsyncSequence를 결합하는 방법 학습

#### 이론
```swift
// merge 연산자 구현
extension AsyncSequence {
    static func merge<S1: AsyncSequence, S2: AsyncSequence>(
        _ sequence1: S1,
        _ sequence2: S2
    ) -> AsyncMergeSequence<S1, S2> where S1.Element == S2.Element, S1.Element == Element {
        AsyncMergeSequence(sequence1, sequence2)
    }
}

struct AsyncMergeSequence<S1: AsyncSequence, S2: AsyncSequence>: AsyncSequence 
where S1.Element == S2.Element {
    typealias Element = S1.Element
    
    let sequence1: S1
    let sequence2: S2
    
    init(_ sequence1: S1, _ sequence2: S2) {
        self.sequence1 = sequence1
        self.sequence2 = sequence2
    }
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(
            iterator1: sequence1.makeAsyncIterator(),
            iterator2: sequence2.makeAsyncIterator()
        )
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        var iterator1: S1.AsyncIterator
        var iterator2: S2.AsyncIterator
        var sequence1Finished = false
        var sequence2Finished = false
        
        mutating func next() async -> Element? {
            if sequence1Finished && sequence2Finished {
                return nil
            }
            
            // Task 그룹을 사용하여 동시에 대기
            return await withTaskGroup(of: Element?.self) { group in
                if !sequence1Finished {
                    group.addTask {
                        await iterator1.next()
                    }
                }
                
                if !sequence2Finished {
                    group.addTask {
                        await iterator2.next()
                    }
                }
                
                guard let result = await group.next() else {
                    return nil
                }
                
                return result
            }
        }
    }
}
```

#### 실제 활용 예제
```swift
// 여러 데이터 소스 병합
let userActivityStream = AsyncStream<String> { continuation in
    Task {
        let activities = ["login", "view_profile", "edit_profile", "logout"]
        for activity in activities {
            continuation.yield("사용자 활동: \(activity)")
            try? await Task.sleep(nanoseconds: 2_000_000_000)
        }
        continuation.finish()
    }
}

let systemEventStream = AsyncStream<String> { continuation in
    Task {
        let events = ["cpu_high", "memory_warning", "disk_full"]
        for event in events {
            continuation.yield("시스템 이벤트: \(event)")
            try? await Task.sleep(nanoseconds: 1_500_000_000)
        }
        continuation.finish()
    }
}

Task {
    let mergedStream = AsyncStream.merge(userActivityStream, systemEventStream)
    for await event in mergedStream {
        print("통합 로그: \(event)")
    }
}
```

#### 퀴즈 4
1. 두 AsyncSequence를 병합할 때 주의해야 할 점은?
2. TaskGroup을 사용하는 이유는?
3. 병합된 스트림에서 에러 처리는 어떻게 해야 하나요?

#### 연습문제 4
서로 다른 간격으로 데이터를 생성하는 3개의 AsyncStream을 만들고 이들을 병합하여 하나의 스트림으로 처리하는 코드를 작성하세요.

---

### Day 5: 커스텀 AsyncIteratorProtocol 구현
**학습 목표**: 자신만의 AsyncIterator 구현 방법

#### 이론
```swift
// 피보나치 수열 AsyncSequence
struct FibonacciAsyncSequence: AsyncSequence {
    typealias Element = Int
    
    let count: Int
    
    func makeAsyncIterator() -> FibonacciAsyncIterator {
        FibonacciAsyncIterator(count: count)
    }
}

struct FibonacciAsyncIterator: AsyncIteratorProtocol {
    typealias Element = Int
    
    let maxCount: Int
    private var current = 0
    private var next = 1
    private var index = 0
    
    init(count: Int) {
        self.maxCount = count
    }
    
    mutating func next() async -> Int? {
        guard index < maxCount else { return nil }
        
        // 비동기 지연 시뮬레이션
        try? await Task.sleep(nanoseconds: 100_000_000) // 0.1초
        
        let result = current
        let temp = current + next
        current = next
        next = temp
        index += 1
        
        return result
    }
}

// 사용 예
Task {
    let fibonacci = FibonacciAsyncSequence(count: 10)
    for await number in fibonacci {
        print("피보나치: \(number)")
    }
}
```

#### 고급 구현 - 백프레셰어 처리
```swift
actor BackpressureAsyncSequence<Element>: AsyncSequence {
    private var buffer: [Element] = []
    private var continuation: AsyncStream<Element>.Continuation?
    private let maxBufferSize: Int
    private var isFinished = false
    
    init(maxBufferSize: Int = 10) {
        self.maxBufferSize = maxBufferSize
    }
    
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
        
        // 버퍼에 있는 요소들 전송
        for element in buffer {
            continuation.yield(element)
        }
        buffer.removeAll()
        
        if isFinished {
            continuation.finish()
        }
    }
    
    func yield(_ element: Element) async -> Bool {
        if buffer.count >= maxBufferSize {
            return false // 백프레셔 발생
        }
        
        if let continuation = continuation {
            continuation.yield(element)
        } else {
            buffer.append(element)
        }
        return true
    }
    
    func finish() {
        isFinished = true
        continuation?.finish()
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

#### 퀴즈 5
1. AsyncIteratorProtocol을 구현할 때 반드시 구현해야 하는 메서드는?
2. 백프레셔(backpressure)란 무엇이고 왜 중요한가요?
3. Actor를 사용하여 AsyncSequence를 구현하는 이유는?

#### 연습문제 5
1부터 시작하여 각 숫자의 제곱근을 계산하는 AsyncSequence를 구현하세요. (소수점 둘째 자리까지 반올림)

---

### Day 6: 에러 핸들링과 취소
**학습 목표**: AsyncSequence에서의 에러 처리와 취소 메커니즘

#### 이론
```swift
enum DataProcessingError: Error {
    case invalidData
    case processingFailed
    case networkTimeout
}

// 에러가 발생할 수 있는 AsyncSequence
struct DataProcessingSequence: AsyncSequence {
    typealias Element = String
    
    let data: [String]
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(data: data)
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        let data: [String]
        private var index = 0
        
        mutating func next() async throws -> String? {
            guard index < data.count else { return nil }
            
            let item = data[index]
            index += 1
            
            // 시뮬레이션된 처리 시간
            try await Task.sleep(nanoseconds: 500_000_000)
            
            // 특정 조건에서 에러 발생
            if item == "error" {
                throw DataProcessingError.processingFailed
            }
            
            if item.isEmpty {
                throw DataProcessingError.invalidData
            }
            
            // 취소 확인
            try Task.checkCancellation()
            
            return "처리됨: \(item)"
        }
    }
}

// 에러 핸들링 예제
Task {
    let processor = DataProcessingSequence(data: ["a", "b", "error", "c", "d"])
    
    do {
        for try await result in processor {
            print(result)
        }
    } catch DataProcessingError.processingFailed {
        print("처리 실패!")
    } catch DataProcessingError.invalidData {
        print("잘못된 데이터!")
    } catch is CancellationError {
        print("작업이 취소되었습니다.")
    } catch {
        print("예상치 못한 에러: \(error)")
    }
}
```

#### 취소 처리
```swift
// 취소 가능한 장시간 실행 AsyncSequence
struct LongRunningSequence: AsyncSequence {
    typealias Element = Int
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator()
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        private var count = 0
        
        mutating func next() async throws -> Int? {
            while !Task.isCancelled {
                try await Task.sleep(nanoseconds: 1_000_000_000) // 1초
                try Task.checkCancellation()
                
                count += 1
                return count
            }
            return nil
        }
    }
}

// 취소와 함께 사용
let task = Task {
    let sequence = LongRunningSequence()
    do {
        for try await number in sequence {
            print("숫자: \(number)")
            if number >= 5 {
                break
            }
        }
    } catch {
        print("작업 취소됨 또는 에러: \(error)")
    }
}

// 3초 후 취소
Task {
    try await Task.sleep(nanoseconds: 3_000_000_000)
    task.cancel()
    print("작업 취소 요청됨")
}
```

#### 퀴즈 6
1. AsyncSequence에서 에러를 던지려면 어떤 프로토콜을 구현해야 하나요?
2. Task.checkCancellation()의 역할은?
3. AsyncThrowingStream과 일반 AsyncStream의 에러 처리 차이점은?

#### 연습문제 6
네트워크 요청을 시뮬레이션하는 AsyncThrowingStream을 만들고, 타임아웃과 네트워크 에러를 처리하는 코드를 작성하세요.

---

### Day 7: 1주차 총정리 및 실전 프로젝트
**학습 목표**: 지금까지 학습한 내용을 활용한 실전 프로젝트

#### 실전 프로젝트: 실시간 주식 데이터 스트림 시뮬레이터

```swift
import Foundation

// 주식 데이터 모델
struct StockPrice {
    let symbol: String
    let price: Double
    let timestamp: Date
    let change: Double
}

// 주식 데이터 생성기
class StockDataGenerator {
    private let symbols = ["AAPL", "GOOGL", "MSFT", "TSLA", "AMZN"]
    private var currentPrices: [String: Double] = [:]
    
    init() {
        // 초기 가격 설정
        currentPrices = [
            "AAPL": 150.0,
            "GOOGL": 2500.0,
            "MSFT": 300.0,
            "TSLA": 800.0,
            "AMZN": 3200.0
        ]
    }
    
    func createStockStream() -> AsyncThrowingStream<StockPrice, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    while !Task.isCancelled {
                        let symbol = symbols.randomElement()!
                        let currentPrice = currentPrices[symbol]!
                        
                        // 가격 변동 시뮬레이션 (-5% ~ +5%)
                        let changePercent = Double.random(in: -0.05...0.05)
                        let change = currentPrice * changePercent
                        let newPrice = max(0, currentPrice + change)
                        
                        currentPrices[symbol] = newPrice
                        
                        let stockPrice = StockPrice(
                            symbol: symbol,
                            price: newPrice,
                            timestamp: Date(),
                            change: change
                        )
                        
                        continuation.yield(stockPrice)
                        
                        // 랜덤한 간격 (0.1초 ~ 2초)
                        let delay = UInt64.random(in: 100_000_000...2_000_000_000)
                        try await Task.sleep(nanoseconds: delay)
                        
                        try Task.checkCancellation()
                    }
                    
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
}

// 주식 모니터링 시스템
class StockMonitor {
    private let generator = StockDataGenerator()
    private var alertThresholds: [String: (min: Double, max: Double)] = [:]
    
    func setAlert(for symbol: String, min: Double, max: Double) {
        alertThresholds[symbol] = (min: min, max: max)
    }
    
    func startMonitoring() -> AsyncStream<String> {
        AsyncStream { continuation in
            Task {
                do {
                    let stockStream = generator.createStockStream()
                    
                    for try await stock in stockStream
                        .filter({ $0.change.magnitude > 10.0 }) // 큰 변동만
                        .map({ stock -> StockPrice in
                            // 가격 포맷팅
                            return stock
                        }) {
                        
                        var message = "🔥 \(stock.symbol): $\(String(format: "%.2f", stock.price))"
                        
                        if stock.change > 0 {
                            message += " ↗️ +\(String(format: "%.2f", stock.change))"
                        } else {
                            message += " ↘️ \(String(format: "%.2f", stock.change))"
                        }
                        
                        // 알림 임계값 확인
                        if let threshold = alertThresholds[stock.symbol] {
                            if stock.price < threshold.min || stock.price > threshold.max {
                                message += " 🚨 ALERT!"
                            }
                        }
                        
                        continuation.yield(message)
                    }
                } catch {
                    continuation.yield("❌ 모니터링 오류: \(error)")
                    continuation.finish()
                }
            }
        }
    }
}

// 사용 예제
Task {
    let monitor = StockMonitor()
    monitor.setAlert(for: "AAPL", min: 140.0, max: 160.0)
    monitor.setAlert(for: "TSLA", min: 700.0, max: 900.0)
    
    let alertStream = monitor.startMonitoring()
    
    for await alert in alertStream {
        print(alert)
    }
}
```

#### 주간 퀴즈
1. 이번 주에 학습한 AsyncSequence의 핵심 개념 5가지는?
2. AsyncStream과 Custom AsyncSequence 구현의 장단점은?
3. 에러 핸들링에서 가장 중요한 패턴은?

#### 주간 프로젝트 과제
실시간 채팅 시스템의 메시지 스트림을 구현하세요:
- 메시지 타입 (일반, 시스템, 에러)
- 사용자별 필터링
- 메시지 검열 기능
- 연결 끊김 시 자동 재연결

---

## 📅 2주차: 고급 활용과 실전 응용

### Day 8: SwiftUI와 AsyncSequence 통합
**학습 목표**: SwiftUI에서 AsyncSequence를 활용한 반응형 UI 구현

#### 이론
SwiftUI에서 AsyncSequence를 사용하여 실시간 데이터를 UI에 반영하는 방법을 학습합니다.

```swift
import SwiftUI

// ViewModel에서 AsyncSequence 활용
@MainActor
class WeatherViewModel: ObservableObject {
    @Published var currentWeather: WeatherData?
    @Published var weatherHistory: [WeatherData] = []
    @Published var isLoading = false
    @Published var errorMessage: String?
    
    private var weatherTask: Task<Void, Never>?
    
    func startWeatherUpdates() {
        weatherTask = Task {
            isLoading = true
            
            do {
                let weatherStream = createWeatherStream()
                
                for try await weather in weatherStream {
                    currentWeather = weather
                    weatherHistory.append(weather)
                    
                    // 최대 50개까지만 보관
                    if weatherHistory.count > 50 {
                        weatherHistory.removeFirst()
                    }
                }
            } catch {
                errorMessage = error.localizedDescription
            }
            
            isLoading = false
        }
    }
    
    func stopWeatherUpdates() {
        weatherTask?.cancel()
        weatherTask = nil
        isLoading = false
    }
    
    private func createWeatherStream() -> AsyncThrowingStream<WeatherData, Error> {
        AsyncThrowingStream { continuation in
            Task {
                while !Task.isCancelled {
                    do {
                        // 실제로는 네트워크 API 호출
                        let weather = WeatherData(
                            temperature: Double.random(in: -10...40),
                            humidity: Double.random(in: 0...100),
                            timestamp: Date()
                        )
                        
                        continuation.yield(weather)
                        try await Task.sleep(nanoseconds: 2_000_000_000) // 2초마다
                        
                    } catch {
                        continuation.finish(throwing: error)
                        return
                    }
                }
                continuation.finish()
            }
        }
    }
}

// SwiftUI View
struct WeatherView: View {
    @StateObject private var viewModel = WeatherViewModel()
    
    var body: some View {
        NavigationView {
            VStack(spacing: 20) {
                if viewModel.isLoading {
                    ProgressView("날씨 데이터 로딩 중...")
                }
                
                if let weather = viewModel.currentWeather {
                    VStack {
                        Text("현재 온도")
                            .font(.headline)
                        Text("\(weather.temperature, specifier: "%.1f")°C")
                            .font(.largeTitle)
                            .fontWeight(.bold)
                        
                        Text("습도: \(weather.humidity, specifier: "%.0f")%")
                            .font(.subheadline)
                    }
                    .padding()
                    .background(Color.blue.opacity(0.1))
                    .cornerRadius(10)
                }
                
                if let error = viewModel.errorMessage {
                    Text("오류: \(error)")
                        .foregroundColor(.red)
                }
                
                List(viewModel.weatherHistory, id: \.timestamp) { weather in
                    HStack {
                        VStack(alignment: .leading) {
                            Text("\(weather.temperature, specifier: "%.1f")°C")
                                .fontWeight(.semibold)
                            Text(weather.timestamp, style: .time)
                                .font(.caption)
                        }
                        
                        Spacer()
                        
                        Text("\(weather.humidity, specifier: "%.0f")%")
                            .font(.caption)
                    }
                }
                
                HStack {
                    Button("시작") {
                        viewModel.startWeatherUpdates()
                    }
                    .disabled(viewModel.isLoading)
                    
                    Button("중지") {
                        viewModel.stopWeatherUpdates()
                    }
                    .disabled(!viewModel.isLoading)
                }
                .buttonStyle(.bordered)
            }
            .padding()
            .navigationTitle("실시간 날씨")
        }
        .onDisappear {
            viewModel.stopWeatherUpdates()
        }
    }
}
```

#### 고급 패턴: AsyncSequence + Combine
```swift
import Combine
import SwiftUI

extension AsyncSequence {
    func publisher<Failure: Error>() -> AnyPublisher<Element, Failure> {
        let subject = PassthroughSubject<Element, Failure>()
        
        Task {
            do {
                for try await element in self {
                    subject.send(element)
                }
                subject.send(completion: .finished)
            } catch {
                if let failure = error as? Failure {
                    subject.send(completion: .failure(failure))
                }
            }
        }
        
        return subject.eraseToAnyPublisher()
    }
}

// 사용 예제
@MainActor
class CombinedViewModel: ObservableObject {
    @Published var messages: [String] = []
    private var cancellables = Set<AnyCancellable>()
    
    func startListening() {
        let messageStream = AsyncStream<String> { continuation in
            Task {
                for i in 1...10 {
                    continuation.yield("메시지 \(i)")
                    try? await Task.sleep(nanoseconds: 1_000_000_000)
                }
                continuation.finish()
            }
        }
        
        messageStream.publisher()
            .receive(on: DispatchQueue.main)
            .sink { completion in
                print("완료: \(completion)")
            } receiveValue: { [weak self] message in
                self?.messages.append(message)
            }
            .store(in: &cancellables)
    }
}
```

#### 퀴즈 8
1. SwiftUI에서 AsyncSequence를 사용할 때 주의해야 할 스레딩 이슈는?
2. @MainActor가 필요한 이유는?
3. AsyncSequence를 Publisher로 변환하는 이유는?

#### 연습문제 8
실시간 뉴스 피드를 보여주는 SwiftUI 앱을 만들어보세요. 뉴스 아이템을 추가/삭제할 수 있어야 하며, 검색 기능도 포함해야 합니다.

---

### Day 9: 네트워킹과 AsyncSequence
**학습 목표**: 네트워크 통신에서 AsyncSequence 활용

#### 이론
실제 네트워크 API와 AsyncSequence를 결합하는 방법을 학습합니다.

```swift
import Foundation

// HTTP 스트리밍 구현
class HTTPStreamClient {
    private let session = URLSession.shared
    
    // Server-Sent Events (SSE) 스트림
    func streamServerSentEvents(from url: URL) -> AsyncThrowingStream<String, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    let (asyncBytes, _) = try await session.bytes(from: url)
                    
                    var buffer = ""
                    
                    for try await byte in asyncBytes {
                        let character = Character(UnicodeScalar(byte)!)
                        buffer.append(character)
                        
                        // 라인 구분자 확인
                        if character == "\n" {
                            let line = buffer.trimmingCharacters(in: .whitespacesAndNewlines)
                            
                            if line.hasPrefix("data: ") {
                                let data = String(line.dropFirst(6))
                                continuation.yield(data)
                            }
                            
                            buffer = ""
                        }
                        
                        try Task.checkCancellation()
                    }
                    
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
    
    // JSON 스트림 파싱
    func streamJSON<T: Codable>(
        from url: URL,
        type: T.Type
    ) -> AsyncThrowingStream<T, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    let stream = streamServerSentEvents(from: url)
                    
                    for try await jsonString in stream {
                        do {
                            let data = jsonString.data(using: .utf8) ?? Data()
                            let object = try JSONDecoder().decode(T.self, from: data)
                            continuation.yield(object)
                        } catch {
                            // JSON 파싱 에러는 로그만 출력하고 계속 진행
                            print("JSON 파싱 에러: \(error)")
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

// WebSocket 구현
import Network

class WebSocketStream {
    private let connection: NWConnection
    private let queue = DispatchQueue(label: "websocket")
    
    init(url: URL) {
        let parameters = NWParameters.tcp
        parameters.defaultProtocolStack.applicationProtocols.insert(
            NWProtocolWebSocket.Options(), at: 0
        )
        
        connection = NWConnection(to: .url(url), using: parameters)
    }
    
    func connect() -> AsyncThrowingStream<String, Error> {
        AsyncThrowingStream { continuation in
            connection.stateUpdateHandler = { state in
                switch state {
                case .ready:
                    print("WebSocket 연결됨")
                case .failed(let error):
                    continuation.finish(throwing: error)
                case .cancelled:
                    continuation.finish()
                default:
                    break
                }
            }
            
            // 메시지 수신 핸들러
            func receiveMessage() {
                connection.receiveMessage { content, context, isComplete, error in
                    if let error = error {
                        continuation.finish(throwing: error)
                        return
                    }
                    
                    if let data = content,
                       let message = String(data: data, encoding: .utf8) {
                        continuation.yield(message)
                    }
                    
                    if !isComplete {
                        receiveMessage()
                    }
                }
            }
            
            connection.start(queue: queue)
            receiveMessage()
        }
    }
    
    func send(message: String) {
        let data = message.data(using: .utf8)!
        let context = NWConnection.ContentContext(identifier: "message", metadata: [
            NWProtocolWebSocket.Metadata(opcode: .text)
        ])
        
        connection.send(content: data, contentContext: context, completion: .idempotent)
    }
    
    func disconnect() {
        connection.cancel()
    }
}
```

#### 실전 예제: 암호화폐 가격 스트림
```swift
struct CryptoPriceData: Codable {
    let symbol: String
    let price: String
    let timestamp: Int64
    
    private enum CodingKeys: String, CodingKey {
        case symbol = "s"
        case price = "p"
        case timestamp = "T"
    }
}

class CryptoStreamService {
    private let client = HTTPStreamClient()
    private let baseURL = URL(string: "https://stream.binance.com:9443/ws")!
    
    func subscribeToPriceUpdates(symbols: [String]) -> AsyncThrowingStream<CryptoPriceData, Error> {
        // WebSocket 구독 메시지 생성
        let streams = symbols.map { "\($0.lowercased())@ticker" }.joined(separator: "/")
        let wsURL = baseURL.appendingPathComponent(streams)
        
        return client.streamJSON(from: wsURL, type: CryptoPriceData.self)
    }
    
    func getTopMovers() -> AsyncThrowingStream<[CryptoPriceData], Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    let priceStream = subscribeToPriceUpdates(symbols: ["BTCUSDT", "ETHUSDT", "ADAUSDT"])
                    var priceBuffer: [String: CryptoPriceData] = [:]
                    var lastUpdate = Date()
                    
                    for try await price in priceStream {
                        priceBuffer[price.symbol] = price
                        
                        // 5초마다 상위 종목 전송
                        if Date().timeIntervalSince(lastUpdate) >= 5.0 {
                            let sortedPrices = priceBuffer.values.sorted { lhs, rhs in
                                Double(lhs.price) ?? 0 > Double(rhs.price) ?? 0
                            }
                            
                            continuation.yield(Array(sortedPrices))
                            lastUpdate = Date()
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
```

#### 퀴즈 9
1. Server-Sent Events와 WebSocket의 차이점은?
2. AsyncSequence에서 네트워크 에러를 어떻게 처리해야 하나요?
3. 대용량 스트림 데이터를 처리할 때 주의사항은?

#### 연습문제 9
GitHub API를 사용하여 특정 레포지토리의 실시간 이벤트를 스트리밍하는 서비스를 구현해보세요.

---

### Day 10: 병렬 처리와 성능 최적화
**학습 목표**: AsyncSequence의 성능 최적화 기법

#### 이론
```swift
import Foundation

// 병렬 처리를 위한 AsyncSequence 확장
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

#### 메모리 최적화
```swift
// 백프레셔와 메모리 관리
actor BufferedAsyncSequence<Element>: AsyncSequence {
    private var buffer: CircularBuffer<Element>
    private var continuation: AsyncStream<Element>.Continuation?
    private var isFinished = false
    
    init(bufferSize: Int = 1000) {
        self.buffer = CircularBuffer(capacity: bufferSize)
    }
    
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
        while !buffer.isEmpty {
            continuation.yield(buffer.removeFirst())
        }
        
        if isFinished {
            continuation.finish()
        }
    }
    
    func yield(_ element: Element) async -> Bool {
        if buffer.isFull {
            return false // 백프레셔
        }
        
        if let continuation = continuation {
            continuation.yield(element)
        } else {
            buffer.append(element)
        }
        return true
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

// 원형 버퍼 구현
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
    
    mutating func append(_ element: Element) {
        guard !isFull else { return }
        
        storage[tail] = element
        tail = (tail + 1) % capacity
        count += 1
    }
    
    mutating func removeFirst() -> Element {
        guard !isEmpty else { fatalError("Buffer is empty") }
        
        let element = storage[head]!
        storage[head] = nil
        head = (head + 1) % capacity
        count -= 1
        
        return element
    }
}
```

#### 성능 측정 및 모니터링
```swift
// 성능 모니터링
class AsyncSequencePerformanceMonitor {
    private var startTime: Date?
    private var elementCount = 0
    private var totalProcessingTime: TimeInterval = 0
    
    func startMonitoring() {
        startTime = Date()
        elementCount = 0
        totalProcessingTime = 0
    }
    
    func recordElement(processingTime: TimeInterval) {
        elementCount += 1
        totalProcessingTime += processingTime
    }
    
    func getStats() -> PerformanceStats {
        let elapsed = Date().timeIntervalSince(startTime ?? Date())
        let throughput = Double(elementCount) / elapsed
        let avgProcessingTime = totalProcessingTime / Double(elementCount)
        
        return PerformanceStats(
            elementsProcessed: elementCount,
            totalTime: elapsed,
            throughput: throughput,
            averageProcessingTime: avgProcessingTime
        )
    }
}

struct PerformanceStats {
    let elementsProcessed: Int
    let totalTime: TimeInterval
    let throughput: Double // elements per second
    let averageProcessingTime: TimeInterval
}

// 성능 측정이 가능한 AsyncSequence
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

#### 퀴즈 10
1. AsyncSequence에서 병렬 처리 시 순서를 보장하려면?
2. 백프레셔(backpressure) 처리가 중요한 이유는?
3. 메모리 사용량을 최적화하는 방법은?

#### 연습문제 10
대용량 로그 파일을 처리하는 AsyncSequence를 구현하고 성능을 측정해보세요. 병렬 처리와 청크 처리를 적용해보세요.

---

### Day 11: 고급 패턴과 아키텍처
**학습 목표**: 복잡한 시스템에서 AsyncSequence 활용 패턴

#### 이론: Repository 패턴
```swift
// 데이터 소스 추상화
protocol DataRepository {
    associatedtype Element
    func stream() -> AsyncThrowingStream<Element, Error>
}

// 실시간 데이터 저장소
class RealtimeDataRepository<T: Codable>: DataRepository {
    typealias Element = T
    
    private let networkService: NetworkService
    private let cacheService: CacheService
    private let syncService: SyncService
    
    init(
        networkService: NetworkService,
        cacheService: CacheService,
        syncService: SyncService
    ) {
        self.networkService = networkService
        self.cacheService = cacheService
        self.syncService = syncService
    }
    
    func stream() -> AsyncThrowingStream<T, Error> {
        AsyncThrowingStream { continuation in
            Task {
                // 캐시된 데이터부터 시작
                if let cachedData = await cacheService.getCachedData(for: T.self) {
                    for item in cachedData {
                        continuation.yield(item)
                    }
                }
                
                // 네트워크 스트림 시작
                let networkStream = networkService.stream(for: T.self)
                let syncedStream = syncService.sync(networkStream)
                
                do {
                    for try await item in syncedStream {
                        // 캐시 업데이트
                        await cacheService.cache(item)
                        continuation.yield(item)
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

#### MVVM 패턴과 AsyncSequence
```swift
// ViewModel
@MainActor
class DataStreamViewModel: ObservableObject {
    @Published var items: [DataItem] = []
    @Published var isLoading = false
    @Published var error: Error?
    
    private let repository: RealtimeDataRepository<DataItem>
    private var streamTask: Task<Void, Never>?
    private let itemProcessor = ItemProcessor()
    
    init(repository: RealtimeDataRepository<DataItem>) {
        self.repository = repository
    }
    
    func startStreaming() {
        streamTask = Task { [weak self] in
            guard let self = self else { return }
            
            await MainActor.run {
                self.isLoading = true
                self.error = nil
            }
            
            do {
                let stream = repository.stream()
                let processedStream = stream
                    .filter { $0.isValid }
                    .map { await self.itemProcessor.process($0) }
                    .chunked(size: 10)
                
                for try await chunk in processedStream {
                    await MainActor.run {
                        self.items.append(contentsOf: chunk)
                        
                        // 메모리 관리: 최대 1000개까지만 보관
                        if self.items.count > 1000 {
                            self.items.removeFirst(self.items.count - 1000)
                        }
                    }
                }
            } catch {
                await MainActor.run {
                    self.error = error
                }
            }
            
            await MainActor.run {
                self.isLoading = false
            }
        }
    }
    
    func stopStreaming() {
        streamTask?.cancel()
        streamTask = nil
        isLoading = false
    }
}

struct DataItem: Codable, Identifiable {
    let id: String
    let value: String
    let timestamp: Date
    
    var isValid: Bool {
        !value.isEmpty && timestamp > Date().addingTimeInterval(-86400)
    }
}

actor ItemProcessor {
    private let cache: [String: ProcessedItem] = [:]
    
    func process(_ item: DataItem) async -> ProcessedItem {
        // 복잡한 처리 로직
        try? await Task.sleep(nanoseconds: 10_000_000) // 0.01초
        
        return ProcessedItem(
            id: item.id,
            processedValue: item.value.uppercased(),
            processingTime: Date(),
            originalTimestamp: item.timestamp
        )
    }
}

struct ProcessedItem: Identifiable {
    let id: String
    let processedValue: String
    let processingTime: Date
    let originalTimestamp: Date
}
```

#### Event Sourcing 패턴
```swift
// 이벤트 기반 아키텍처
protocol Event: Codable {
    var eventId: String { get }
    var timestamp: Date { get }
    var eventType: String { get }
}

struct UserEvent: Event {
    let eventId: String
    let timestamp: Date
    let eventType: String
    let userId: String
    let action: String
    let metadata: [String: String]
}

class EventStore {
    private let events: AsyncStream<Event>
    
    init() {
        self.events = AsyncStream { continuation in
            // 실제로는 데이터베이스나 메시지 큐에서 이벤트를 읽어옴
            Task {
                // 시뮬레이션
                for i in 1...100 {
                    let event = UserEvent(
                        eventId: UUID().uuidString,
                        timestamp: Date(),
                        eventType: "user_action",
                        userId: "user_\(i)",
                        action: "login",
                        metadata: [:]
                    )
                    continuation.yield(event)
                    try? await Task.sleep(nanoseconds: 100_000_000)
                }
                continuation.finish()
            }
        }
    }
    
    func eventStream() -> AsyncStream<Event> {
        events
    }
    
    func eventStream(forUser userId: String) -> AsyncStream<Event> {
        AsyncStream { continuation in
            Task {
                for await event in events {
                    if let userEvent = event as? UserEvent,
                       userEvent.userId == userId {
                        continuation.yield(event)
                    }
                }
                continuation.finish()
            }
        }
    }
}

// 이벤트 프로세서
class EventProcessor {
    private let eventStore: EventStore
    private let handlers: [String: (Event) async -> Void] = [:]
    
    init(eventStore: EventStore) {
        self.eventStore = eventStore
    }
    
    func startProcessing() -> AsyncStream<ProcessingResult> {
        AsyncStream { continuation in
            Task {
                let events = eventStore.eventStream()
                
                await withTaskGroup(of: Void.self) { group in
                    for await event in events {
                        group.addTask {
                            await self.processEvent(event, continuation: continuation)
                        }
                    }
                }
                
                continuation.finish()
            }
        }
    }
    
    private func processEvent(
        _ event: Event,
        continuation: AsyncStream<ProcessingResult>.Continuation
    ) async {
        let startTime = Date()
        
        do {
            // 이벤트 처리 로직
            try await Task.sleep(nanoseconds: 50_000_000) // 0.05초 시뮬레이션
            
            let result = ProcessingResult(
                eventId: event.eventId,
                processingTime: Date().timeIntervalSince(startTime),
                success: true,
                error: nil
            )
            
            continuation.yield(result)
        } catch {
            let result = ProcessingResult(
                eventId: event.eventId,
                processingTime: Date().timeIntervalSince(startTime),
                success: false,
                error: error
            )
            
            continuation.yield(result)
        }
    }
}

struct ProcessingResult {
    let eventId: String
    let processingTime: TimeInterval
    let success: Bool
    let error: Error?
}
```

#### 퀴즈 11
1. Repository 패턴에서 AsyncSequence를 사용하는 장점은?
2. MVVM에서 AsyncSequence 스트림을 관리할 때 주의사항은?
3. Event Sourcing에서 AsyncSequence가 적합한 이유는?

#### 연습문제 11
실시간 주문 처리 시스템을 설계해보세요. 주문 이벤트를 받아서 검증, 처리, 알림을 순차적으로 처리하는 파이프라인을 구현하세요.

---

### Day 12: 테스팅과 디버깅
**학습 목표**: AsyncSequence의 테스트 작성과 디버깅 기법

#### 이론: AsyncSequence 테스팅
```swift
import XCTest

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

struct TimeoutError: Error {}
```

#### 테스트 예제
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
}
```

#### 모킹과 스텁
```swift
// AsyncSequence를 위한 Mock 클래스
class MockAsyncSequence<Element>: AsyncSequence {
    private let elements: [Element]
    private let shouldThrow: Bool
    private let delay: TimeInterval
    
    init(elements: [Element], shouldThrow: Bool = false, delay: TimeInterval = 0) {
        self.elements = elements
        self.shouldThrow = shouldThrow
        self.delay = delay
    }
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(
            elements: elements,
            shouldThrow: shouldThrow,
            delay: delay
        )
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        private let elements: [Element]
        private let shouldThrow: Bool
        private let delay: TimeInterval
        private var index = 0
        
        init(elements: [Element], shouldThrow: Bool, delay: TimeInterval) {
            self.elements = elements
            self.shouldThrow = shouldThrow
            self.delay = delay
        }
        
        mutating func next() async throws -> Element? {
            if delay > 0 {
                try await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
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

enum MockError: Error {
    case testError
}

// Repository Mock
class MockDataRepository: DataRepository {
    typealias Element = String
    
    private let mockData: [String]
    private let shouldFail: Bool
    
    init(mockData: [String], shouldFail: Bool = false) {
        self.mockData = mockData
        self.shouldFail = shouldFail
    }
    
    func stream() -> AsyncThrowingStream<String, Error> {
        AsyncThrowingStream { continuation in
            Task {
                if shouldFail {
                    continuation.finish(throwing: MockError.testError)
                    return
                }
                
                for item in mockData {
                    continuation.yield(item)
                    try? await Task.sleep(nanoseconds: 10_000_000)
                }
                continuation.finish()
            }
        }
    }
}
```

#### 디버깅 도구
```swift
// AsyncSequence 디버깅 확장
extension AsyncSequence {
    func debug(_ prefix: String = "Debug") -> AsyncDebugSequence<Self> {
        AsyncDebugSequence(base: self, prefix: prefix)
    }
    
    func log(_ logger: @escaping (Element) -> Void) -> AsyncLogSequence<Self> {
        AsyncLogSequence(base: self, logger: logger)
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

// 사용 예제
Task {
    let stream = AsyncStream<Int> { continuation in
        Task {
            for i in 1...5 {
                continuation.yield(i)
                try? await Task.sleep(nanoseconds: 500_000_000)
            }
            continuation.finish()
        }
    }
    
    for await value in stream
        .debug("NumberStream")
        .map { $0 * 2 }
        .log { print("처리된 값: \($0)") } {
        print("최종 값: \(value)")
    }
}
```

#### 퀴즈 12
1. AsyncSequence 테스트에서 가장 중요한 고려사항은?
2. Mock 객체를 만들 때 주의해야 할 점은?
3. 디버깅 시 성능에 미치는 영향을 최소화하려면?

#### 연습문제 12
앞서 구현한 실시간 주식 데이터 스트림의 전체 테스트 슈트를 작성해보세요. 성공 케이스, 에러 케이스, 취소 케이스를 모두 포함해야 합니다.

---

### Day 13: 실제 프로덕션 사례 구현
**학습 목표**: 실제 앱에서 사용할 수 있는 완전한 시스템 구현

#### 실전 프로젝트: 실시간 채팅 애플리케이션

```swift
import SwiftUI
import Foundation

// 메시지 모델
struct ChatMessage: Identifiable, Codable {
    let id: String
    let userId: String
    let content: String
    let timestamp: Date
    let messageType: MessageType
    
    enum MessageType: String, Codable, CaseIterable {
        case text = "text"
        case image = "image"
        case system = "system"
    }
}

// 채팅방 모델
struct ChatRoom: Identifiable, Codable {
    let id: String
    let name: String
    let participants: [String]
    let createdAt: Date
}

// 웹소켓 채팅 서비스
class WebSocketChatService: ObservableObject {
    private var webSocket: URLSessionWebSocketTask?
    private let session = URLSession.shared
    
    @Published var connectionStatus: ConnectionStatus = .disconnected
    @Published var messages: [ChatMessage] = []
    
    enum ConnectionStatus {
        case connected
        case connecting
        case disconnected
        case error(Error)
    }
    
    private let messageSubject = AsyncSubject<ChatMessage>()
    
    func connect(to roomId: String) -> AsyncThrowingStream<ChatMessage, Error> {
        guard let url = URL(string: "wss://chat.example.com/rooms/\(roomId)") else {
            return AsyncThrowingStream { $0.finish(throwing: URLError(.badURL)) }
        }
        
        connectionStatus = .connecting
        webSocket = session.webSocketTask(with: url)
        
        return AsyncThrowingStream { [weak self] continuation in
            self?.webSocket?.receive { [weak self] result in
                switch result {
                case .success(let message):
                    self?.handleWebSocketMessage(message, continuation: continuation)
                case .failure(let error):
                    self?.connectionStatus = .error(error)
                    continuation.finish(throwing: error)
                }
            }
            
            self?.webSocket?.resume()
            self?.connectionStatus = .connected
        }
    }
    
    private func handleWebSocketMessage(
        _ message: URLSessionWebSocketTask.Message,
        continuation: AsyncThrowingStream<ChatMessage, Error>.Continuation
    ) {
        switch message {
        case .string(let text):
            do {
                let data = text.data(using: .utf8) ?? Data()
                let chatMessage = try JSONDecoder().decode(ChatMessage.self, from: data)
                continuation.yield(chatMessage)
                
                // 다음 메시지 대기
                webSocket?.receive { [weak self] result in
                    switch result {
                    case .success(let nextMessage):
                        self?.handleWebSocketMessage(nextMessage, continuation: continuation)
                    case .failure(let error):
                        continuation.finish(throwing: error)
                    }
                }
            } catch {
                continuation.finish(throwing: error)
            }
            
        case .data(let data):
            // 바이너리 데이터 처리 (이미지 등)
            break
            
        @unknown default:
            break
        }
    }
    
    func sendMessage(_ message: ChatMessage) async throws {
        let encoder = JSONEncoder()
        let data = try encoder.encode(message)
        let jsonString = String(data: data, encoding: .utf8) ?? ""
        
        try await webSocket?.send(.string(jsonString))
    }
    
    func disconnect() {
        webSocket?.cancel()
        webSocket = nil
        connectionStatus = .disconnected
    }
}

// AsyncSubject 구현
class AsyncSubject<Element> {
    private var continuations: [AsyncThrowingStream<Element, Error>.Continuation] = []
    private var isFinished = false
    private var error: Error?
    
    func send(_ element: Element) {
        guard !isFinished else { return }
        
        for continuation in continuations {
            continuation.yield(element)
        }
    }
    
    func finish(throwing error: Error? = nil) {
        guard !isFinished else { return }
        
        isFinished = true
        self.error = error
        
        for continuation in continuations {
            if let error = error {
                continuation.finish(throwing: error)
            } else {
                continuation.finish()
            }
        }
        
        continuations.removeAll()
    }
    
    func stream() -> AsyncThrowingStream<Element, Error> {
        AsyncThrowingStream { continuation in
            if isFinished {
                if let error = error {
                    continuation.finish(throwing: error)
                } else {
                    continuation.finish()
                }
                return
            }
            
            continuations.append(continuation)
        }
    }
}

// 메시지 필터링 및 처리 서비스
class MessageProcessingService {
    private let bannedWords = ["spam", "bad", "inappropriate"]
    
    func processMessageStream(_ stream: AsyncThrowingStream<ChatMessage, Error>) 
    -> AsyncThrowingStream<ChatMessage, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    for try await message in stream {
                        let processedMessage = await processMessage(message)
                        if let processedMessage = processedMessage {
                            continuation.yield(processedMessage)
                        }
                    }
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
    
    private func processMessage(_ message: ChatMessage) async -> ChatMessage? {
        // 스팸 필터링
        if bannedWords.contains(where: { message.content.lowercased().contains($0) }) {
            return nil
        }
        
        // 메시지 변환 (예: 링크 처리, 이모지 변환 등)
        let processedContent = await processContent(message.content)
        
        return ChatMessage(
            id: message.id,
            userId: message.userId,
            content: processedContent,
            timestamp: message.timestamp,
            messageType: message.messageType
        )
    }
    
    private func processContent(_ content: String) async -> String {
        // 시뮬레이션된 처리 시간
        try? await Task.sleep(nanoseconds: 10_000_000) // 0.01초
        
        // URL 링크 변환
        var processedContent = content
        
        let urlPattern = #"https?://[^\s]+"#
        let regex = try? NSRegularExpression(pattern: urlPattern)
        let range = NSRange(location: 0, length: content.utf16.count)
        
        if let matches = regex?.matches(in: content, range: range) {
            for match in matches.reversed() {
                let urlRange = Range(match.range, in: content)!
                let url = String(content[urlRange])
                processedContent = processedContent.replacingOccurrences(
                    of: url,
                    with: "🔗 \(url)"
                )
            }
        }
        
        return processedContent
    }
}

// ChatViewModel
@MainActor
class ChatViewModel: ObservableObject {
    @Published var messages: [ChatMessage] = []
    @Published var isConnected = false
    @Published var isTyping = false
    @Published var errorMessage: String?
    
    private let chatService = WebSocketChatService()
    private let messageProcessor = MessageProcessingService()
    private var messageTask: Task<Void, Never>?
    private let roomId: String
    private let userId: String
    
    init(roomId: String, userId: String) {
        self.roomId = roomId
        self.userId = userId
    }
    
    func connect() {
        messageTask = Task { [weak self] in
            guard let self = self else { return }
            
            do {
                let messageStream = chatService.connect(to: roomId)
                let processedStream = messageProcessor.processMessageStream(messageStream)
                
                await MainActor.run {
                    self.isConnected = true
                    self.errorMessage = nil
                }
                
                for try await message in processedStream {
                    await MainActor.run {
                        self.messages.append(message)
                        
                        // 메시지 개수 제한 (메모리 관리)
                        if self.messages.count > 1000 {
                            self.messages.removeFirst(100)
                        }
                    }
                }
            } catch {
                await MainActor.run {
                    self.isConnected = false
                    self.errorMessage = error.localizedDescription
                }
            }
        }
    }
    
    func disconnect() {
        messageTask?.cancel()
        messageTask = nil
        chatService.disconnect()
        isConnected = false
    }
    
    func sendMessage(_ text: String) {
        let message = ChatMessage(
            id: UUID().uuidString,
            userId: userId,
            content: text,
            timestamp: Date(),
            messageType: .text
        )
        
        Task {
            do {
                try await chatService.sendMessage(message)
            } catch {
                await MainActor.run {
                    self.errorMessage = "메시지 전송 실패: \(error.localizedDescription)"
                }
            }
        }
    }
}

// SwiftUI Chat View
struct ChatView: View {
    @StateObject private var viewModel: ChatViewModel
    @State private var messageText = ""
    
    init(roomId: String, userId: String) {
        _viewModel = StateObject(wrappedValue: ChatViewModel(roomId: roomId, userId: userId))
    }
    
    var body: some View {
        VStack {
            // 연결 상태
            HStack {
                Circle()
                    .fill(viewModel.isConnected ? .green : .red)
                    .frame(width: 10, height: 10)
                Text(viewModel.isConnected ? "연결됨" : "연결 끊김")
                    .font(.caption)
                Spacer()
            }
            .padding(.horizontal)
            
            // 에러 메시지
            if let errorMessage = viewModel.errorMessage {
                Text(errorMessage)
                    .foregroundColor(.red)
                    .font(.caption)
                    .padding()
            }
            
            // 메시지 목록
            ScrollViewReader { proxy in
                ScrollView {
                    LazyVStack(alignment: .leading, spacing: 8) {
                        ForEach(viewModel.messages) { message in
                            MessageBubble(message: message, isOwnMessage: message.userId == viewModel.userId)
                                .id(message.id)
                        }
                    }
                    .padding()
                }
                .onChange(of: viewModel.messages.count) { _ in
                    if let lastMessage = viewModel.messages.last {
                        withAnimation {
                            proxy.scrollTo(lastMessage.id, anchor: .bottom)
                        }
                    }
                }
            }
            
            // 메시지 입력
            HStack {
                TextField("메시지 입력...", text: $messageText)
                    .textFieldStyle(RoundedBorderTextFieldStyle())
                    .disabled(!viewModel.isConnected)
                
                Button("전송") {
                    if !messageText.isEmpty {
                        viewModel.sendMessage(messageText)
                        messageText = ""
                    }
                }
                .disabled(messageText.isEmpty || !viewModel.isConnected)
            }
            .padding()
        }
        .navigationTitle("채팅방")
        .onAppear {
            viewModel.connect()
        }
        .onDisappear {
            viewModel.disconnect()
        }
    }
}

struct MessageBubble: View {
    let message: ChatMessage
    let isOwnMessage: Bool
    
    var body: some View {
        HStack {
            if isOwnMessage {
                Spacer()
            }
            
            VStack(alignment: isOwnMessage ? .trailing : .leading) {
                Text(message.content)
                    .padding()
                    .background(isOwnMessage ? .blue : .gray.opacity(0.3))
                    .foregroundColor(isOwnMessage ? .white : .primary)
                    .cornerRadius(16)
                
                Text(message.timestamp, style: .time)
                    .font(.caption2)
                    .foregroundColor(.secondary)
            }
            
            if !isOwnMessage {
                Spacer()
            }
        }
    }
}
```

#### 퀴즈 13
1. 실시간 채팅에서 메시지 순서가 중요한 이유는?
2. 메모리 관리를 위해 어떤 전략을 사용했나요?
3. 에러 처리에서 가장 중요한 부분은?

#### 연습문제 13
채팅 앱에 다음 기능을 추가해보세요:
- 읽지 않은 메시지 카운트
- 타이핑 상태 표시
- 이미지 메시지 지원
- 오프라인 메시지 큐잉

---

### Day 14: 최종 프로젝트와 총정리
**학습 목표**: 전체 과정 통합 및 마스터 수준 달성

#### 최종 프로젝트: 멀티미디어 스트리밍 플랫폼

```swift
import SwiftUI
import AVFoundation
import Combine

// 스트리밍 데이터 모델
struct StreamingContent: Identifiable, Codable {
    let id: String
    let title: String
    let description: String
    let streamURL: URL
    let thumbnailURL: URL
    let duration: TimeInterval
    let category: Category
    let quality: [Quality]
    
    enum Category: String, Codable, CaseIterable {
        case live = "live"
        case video = "video"
        case podcast = "podcast"
    }
    
    struct Quality: Codable {
        let resolution: String
        let bitrate: Int
        let url: URL
    }
}

// 스트리밍 메트릭스
struct StreamingMetrics {
    let bufferedSeconds: TimeInterval
    let downloadSpeed: Double // bytes per second
    let uploadSpeed: Double
    let latency: TimeInterval
    let droppedFrames: Int
    let timestamp: Date
}

// 스트리밍 서비스 인터페이스
protocol StreamingServiceProtocol {
    func getContentList() -> AsyncThrowingStream<[StreamingContent], Error>
    func getStreamingMetrics() -> AsyncStream<StreamingMetrics>
    func getLiveComments(contentId: String) -> AsyncThrowingStream<Comment, Error>
}

// 실시간 댓글 모델
struct Comment: Identifiable, Codable {
    let id: String
    let userId: String
    let username: String
    let content: String
    let timestamp: Date
    let likes: Int
}

// 스트리밍 서비스 구현
class StreamingService: StreamingServiceProtocol, ObservableObject {
    private let networkClient = NetworkClient()
    private let metricsCollector = MetricsCollector()
    
    func getContentList() -> AsyncThrowingStream<[StreamingContent], Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    // 초기 콘텐츠 로드
                    let initialContent = try await networkClient.fetchContentList()
                    continuation.yield(initialContent)
                    
                    // 실시간 업데이트 구독
                    let updateStream = try await networkClient.subscribeToContentUpdates()
                    
                    for try await update in updateStream {
                        let updatedContent = try await networkClient.fetchContentList()
                        continuation.yield(updatedContent)
                    }
                    
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
    
    func getStreamingMetrics() -> AsyncStream<StreamingMetrics> {
        AsyncStream { continuation in
            Task {
                while !Task.isCancelled {
                    let metrics = await metricsCollector.collectMetrics()
                    continuation.yield(metrics)
                    
                    try? await Task.sleep(nanoseconds: 1_000_000_000) // 1초마다
                }
                continuation.finish()
            }
        }
    }
    
    func getLiveComments(contentId: String) -> AsyncThrowingStream<Comment, Error> {
        networkClient.streamLiveComments(contentId: contentId)
    }
}

// 네트워크 클라이언트
class NetworkClient {
    private let session = URLSession.shared
    
    func fetchContentList() async throws -> [StreamingContent] {
        // 시뮬레이션된 네트워크 호출
        try await Task.sleep(nanoseconds: 500_000_000) // 0.5초
        
        return [
            StreamingContent(
                id: "1",
                title: "라이브 스트리밍",
                description: "실시간 방송",
                streamURL: URL(string: "https://stream.example.com/live/1")!,
                thumbnailURL: URL(string: "https://img.example.com/1.jpg")!,
                duration: 0,
                category: .live,
                quality: [
                    StreamingContent.Quality(resolution: "1080p", bitrate: 5000, url: URL(string: "https://stream.example.com/live/1/1080p")!),
                    StreamingContent.Quality(resolution: "720p", bitrate: 3000, url: URL(string: "https://stream.example.com/live/1/720p")!)
                ]
            )
        ]
    }
    
    func subscribeToContentUpdates() async throws -> AsyncThrowingStream<String, Error> {
        AsyncThrowingStream { continuation in
            Task {
                // 웹소켓 또는 Server-Sent Events 시뮬레이션
                for i in 1...10 {
                    try? await Task.sleep(nanoseconds: 5_000_000_000) // 5초마다
                    continuation.yield("update_\(i)")
                }
                continuation.finish()
            }
        }
    }
    
    func streamLiveComments(contentId: String) -> AsyncThrowingStream<Comment, Error> {
        AsyncThrowingStream { continuation in
            Task {
                let users = ["Alice", "Bob", "Charlie", "Diana", "Eva"]
                var commentId = 1
                
                while !Task.isCancelled {
                    let comment = Comment(
                        id: "\(commentId)",
                        userId: "user_\(Int.random(in: 1...5))",
                        username: users.randomElement() ?? "Anonymous",
                        content: generateRandomComment(),
                        timestamp: Date(),
                        likes: Int.random(in: 0...50)
                    )
                    
                    continuation.yield(comment)
                    commentId += 1
                    
                    // 랜덤한 간격 (1~5초)
                    let delay = UInt64.random(in: 1_000_000_000...5_000_000_000)
                    try? await Task.sleep(nanoseconds: delay)
                }
                
                continuation.finish()
            }
        }
    }
    
    private func generateRandomComment() -> String {
        let comments = [
            "정말 재미있네요!",
            "화질이 좋네요",
            "다음에 또 시청할게요",
            "실시간으로 보니까 더 재밌어요",
            "좋은 콘텐츠 감사합니다",
            "이런 방송 더 많이 해주세요"
        ]
        return comments.randomElement() ?? "좋은 방송이에요!"
    }
}

// 메트릭스 수집기
actor MetricsCollector {
    private var bufferLevel: TimeInterval = 0
    private var downloadSpeed: Double = 0
    private var latency: TimeInterval = 0
    
    func collectMetrics() -> StreamingMetrics {
        // 실제로는 AVPlayer, 네트워크 상태 등에서 데이터 수집
        bufferLevel = TimeInterval.random(in: 1...10)
        downloadSpeed = Double.random(in: 1_000_000...10_000_000) // 1-10 Mbps
        latency = TimeInterval.random(in: 0.01...0.1) // 10-100ms
        
        return StreamingMetrics(
            bufferedSeconds: bufferLevel,
            downloadSpeed: downloadSpeed,
            uploadSpeed: 0,
            latency: latency,
            droppedFrames: Int.random(in: 0...5),
            timestamp: Date()
        )
    }
}

// 메인 ViewModel
@MainActor
class StreamingViewModel: ObservableObject {
    @Published var contentList: [StreamingContent] = []
    @Published var currentMetrics: StreamingMetrics?
    @Published var liveComments: [Comment] = []
    @Published var isLoading = false
    @Published var errorMessage: String?
    
    private let streamingService = StreamingService()
    private var contentTask: Task<Void, Never>?
    private var metricsTask: Task<Void, Never>?
    private var commentsTask: Task<Void, Never>?
    
    func startStreaming(contentId: String) {
        stopAllTasks()
        
        // 콘텐츠 목록 스트리밍
        contentTask = Task { [weak self] in
            guard let self = self else { return }
            
            do {
                let contentStream = streamingService.getContentList()
                
                for try await content in contentStream {
                    await MainActor.run {
                        self.contentList = content
                    }
                }
            } catch {
                await MainActor.run {
                    self.errorMessage = "콘텐츠 로드 실패: \(error.localizedDescription)"
                }
            }
        }
        
        // 메트릭스 모니터링
        metricsTask = Task { [weak self] in
            guard let self = self else { return }
            
            let metricsStream = streamingService.getStreamingMetrics()
            
            for await metrics in metricsStream {
                await MainActor.run {
                    self.currentMetrics = metrics
                }
            }
        }
        
        // 실시간 댓글
        commentsTask = Task { [weak self] in
            guard let self = self else { return }
            
            do {
                let commentsStream = streamingService.getLiveComments(contentId: contentId)
                
                for try await comment in commentsStream {
                    await MainActor.run {
                        self.liveComments.append(comment)
                        
                        // 최대 50개 댓글만 보관
                        if self.liveComments.count > 50 {
                            self.liveComments.removeFirst()
                        }
                    }
                }
            } catch {
                await MainActor.run {
                    self.errorMessage = "댓글 스트림 오류: \(error.localizedDescription)"
                }
            }
        }
    }
    
    func stopStreaming() {
        stopAllTasks()
    }
    
    private func stopAllTasks() {
        contentTask?.cancel()
        metricsTask?.cancel()
        commentsTask?.cancel()
        
        contentTask = nil
        metricsTask = nil
        commentsTask = nil
    }
}

// SwiftUI 메인 뷰
struct StreamingAppView: View {
    @StateObject private var viewModel = StreamingViewModel()
    
    var body: some View {
        NavigationView {
            VStack {
                // 스트리밍 메트릭스 대시보드
                if let metrics = viewModel.currentMetrics {
                    MetricsDashboardView(metrics: metrics)
                }
                
                HStack {
                    // 콘텐츠 목록
                    VStack {
                        Text("스트리밍 콘텐츠")
                            .font(.headline)
                        
                        List(viewModel.contentList) { content in
                            ContentRowView(content: content) {
                                viewModel.startStreaming(contentId: content.id)
                            }
                        }
                    }
                    .frame(maxWidth: .infinity)
                    
                    // 실시간 댓글
                    VStack {
                        Text("실시간 댓글")
                            .font(.headline)
                        
                        ScrollViewReader { proxy in
                            List(viewModel.liveComments) { comment in
                                CommentRowView(comment: comment)
                            }
                            .onChange(of: viewModel.liveComments.count) { _ in
                                if let lastComment = viewModel.liveComments.last {
                                    withAnimation {
                                        proxy.scrollTo(lastComment.id, anchor: .bottom)
                                    }
                                }
                            }
                        }
                    }
                    .frame(maxWidth: .infinity)
                }
                
                if let error = viewModel.errorMessage {
                    Text(error)
                        .foregroundColor(.red)
                        .padding()
                }
            }
            .navigationTitle("스트리밍 플랫폼")
            .onDisappear {
                viewModel.stopStreaming()
            }
        }
    }
}

struct MetricsDashboardView: View {
    let metrics: StreamingMetrics
    
    var body: some View {
        HStack(spacing: 20) {
            MetricCard(
                title: "버퍼",
                value: String(format: "%.1fs", metrics.bufferedSeconds),
                color: metrics.bufferedSeconds > 3 ? .green : .orange
            )
            
            MetricCard(
                title: "속도",
                value: String(format: "%.1f Mbps", metrics.downloadSpeed / 1_000_000),
                color: metrics.downloadSpeed > 5_000_000 ? .green : .orange
            )
            
            MetricCard(
                title: "지연시간",
                value: String(format: "%.0fms", metrics.latency * 1000),
                color: metrics.latency < 0.05 ? .green : .red
            )
            
            MetricCard(
                title: "드롭 프레임",
                value: "\(metrics.droppedFrames)",
                color: metrics.droppedFrames == 0 ? .green : .red
            )
        }
        .padding()
    }
}

struct MetricCard: View {
    let title: String
    let value: String
    let color: Color
    
    var body: some View {
        VStack {
            Text(title)
                .font(.caption)
                .foregroundColor(.secondary)
            Text(value)
                .font(.title2)
                .fontWeight(.bold)
                .foregroundColor(color)
        }
        .padding()
        .background(Color.gray.opacity(0.1))
        .cornerRadius(8)
    }
}

struct ContentRowView: View {
    let content: StreamingContent
    let onTap: () -> Void
    
    var body: some View {
        HStack {
            VStack(alignment: .leading) {
                Text(content.title)
                    .font(.headline)
                Text(content.description)
                    .font(.caption)
                    .foregroundColor(.secondary)
            }
            
            Spacer()
            
            Button("시청") {
                onTap()
            }
        }
        .padding(.vertical, 4)
    }
}

struct CommentRowView: View {
    let comment: Comment
    
    var body: some View {
        VStack(alignment: .leading, spacing: 4) {
            HStack {
                Text(comment.username)
                    .font(.caption)
                    .fontWeight(.bold)
                Spacer()
                Text(comment.timestamp, style: .time)
                    .font(.caption2)
                    .foregroundColor(.secondary)
            }
            
            Text(comment.content)
                .font(.body)
            
            HStack {
                Image(systemName: "heart")
                    .font(.caption)
                Text("\(comment.likes)")
                    .font(.caption)
                Spacer()
            }
            .foregroundColor(.secondary)
        }
        .padding(.vertical, 2)
    }
}
```

#### 최종 도전 과제
다음 고급 기능들을 추가로 구현해보세요:

1. **적응형 스트리밍**: 네트워크 상태에 따라 자동으로 화질 조정
2. **오프라인 캐싱**: 중요한 콘텐츠를 미리 다운로드
3. **실시간 분석**: 시청자 행동 패턴 분석 및 시각화
4. **소셜 기능**: 친구와 함께 시청, 반응 공유
5. **AI 추천**: 시청 패턴 기반 개인화된 콘텐츠 추천

#### 전체 과정 정리

#### AsyncSequence & AsyncStream 핵심 개념
1. **기본 개념**: 시간에 따라 비동기적으로 값을 생성하는 시퀀스
2. **핵심 프로토콜**: AsyncSequence, AsyncIteratorProtocol
3. **주요 구현체**: AsyncStream, AsyncThrowingStream, AsyncMapSequence
4. **변환 연산자**: map, filter, reduce, compactMap, flatMap
5. **에러 처리**: try-catch 패턴, AsyncThrowingStream 활용

#### 고급 패턴
1. **병렬 처리**: TaskGroup과 concurrentMap 활용
2. **백프레셔 관리**: 버퍼링과 flow control
3. **메모리 최적화**: 청크 처리와 순환 버퍼
4. **취소 처리**: Task.checkCancellation()과 협조적 취소

#### 실전 응용
1. **SwiftUI 통합**: @StateObject와 @Published 활용
2. **네트워킹**: URLSession, WebSocket과 결합
3. **아키텍처 패턴**: MVVM, Repository, Event Sourcing
4. **테스팅**: Mock 객체와 비동기 테스트 헬퍼

#### 성능 최적화
1. **병렬 처리**: 적절한 동시성 레벨 설정
2. **메모리 관리**: 버퍼 크기 제한과 요소 제거
3. **네트워크 최적화**: 연결 풀링과 요청 배칭
4. **모니터링**: 성능 메트릭스 수집과 분석

---

## 🎯 최종 마스터 체크리스트

### 기초 레벨 ✅
- [ ] AsyncSequence와 AsyncStream의 차이점 설명
- [ ] for-await-in 루프 사용법
- [ ] 기본적인 변환 연산자 활용
- [ ] 에러 핸들링 기본 패턴

### 중급 레벨 ✅
- [ ] Custom AsyncIteratorProtocol 구현
- [ ] AsyncThrowingStream으로 에러 처리
- [ ] SwiftUI와 통합
- [ ] 네트워킹 응용

### 고급 레벨 ✅
- [ ] 병렬 처리와 성능 최적화
- [ ] 복잡한 아키텍처 패턴 적용
- [ ] 테스트 작성과 디버깅
- [ ] 프로덕션 레벨 시스템 구현

### 전문가 레벨 🏆
- [ ] 대규모 시스템에서 AsyncSequence 활용
- [ ] 성능 병목점 식별과 해결
- [ ] 커스텀 연산자 구현
- [ ] 팀에 기술 전파 및 코드 리뷰

---

## 📖 참고 자료

### Apple 공식 문서
- [AsyncSequence Documentation](https://developer.apple.com/documentation/swift/asyncsequence)
- [Swift Concurrency](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)
- [WWDC 2021: Meet AsyncSequence](https://developer.apple.com/videos/play/wwdc2021/10058/)

### 추가 학습 자료
- Swift Evolution 제안서 SE-0298
- Combine 프레임워크와 비교 학습
- ReactiveX 패턴과의 차이점 분석

---

**축하합니다! 🎉** 
이제 당신은 AsyncSequence와 AsyncStream의 전문가입니다. 실제 프로젝트에서 이 지식을 활용하여 더욱 효율적이고 반응성 있는 iOS 애플리케이션을 개발할 수 있습니다.

계속해서 새로운 도전에 맞서고, 배운 지식을 실제 프로젝트에 적용하며 더욱 발전시켜 나가시기 바랍니다!