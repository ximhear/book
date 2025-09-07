# Day 5: 커스텀 AsyncIteratorProtocol 구현
**학습 목표**: 자신만의 AsyncIterator 구현 방법

---

## 📚 오늘의 학습 내용

### 1. AsyncIteratorProtocol 이해하기

AsyncIteratorProtocol은 AsyncSequence의 핵심입니다. `next()` 메서드 하나만 구현하면 되지만, 그 안에서 복잡한 비동기 로직을 처리할 수 있습니다.

```swift
protocol AsyncIteratorProtocol {
    associatedtype Element
    mutating func next() async throws -> Element?
}
```

### 2. 기본 구현: 피보나치 수열

```swift
import Foundation

// 피보나치 수열 AsyncSequence
struct FibonacciAsyncSequence: AsyncSequence {
    typealias Element = Int
    
    let count: Int
    let delay: TimeInterval
    
    func makeAsyncIterator() -> FibonacciAsyncIterator {
        FibonacciAsyncIterator(count: count, delay: delay)
    }
}

struct FibonacciAsyncIterator: AsyncIteratorProtocol {
    typealias Element = Int
    
    let maxCount: Int
    let delay: TimeInterval
    private var current = 0
    private var next = 1
    private var index = 0
    
    init(count: Int, delay: TimeInterval = 0.5) {
        self.maxCount = count
        self.delay = delay
    }
    
    mutating func next() async -> Int? {
        guard index < maxCount else { return nil }
        
        // 비동기 지연 처리
        if delay > 0 {
            try? await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
        }
        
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
    let fibonacci = FibonacciAsyncSequence(count: 10, delay: 0.5)
    
    print("📐 피보나치 수열 생성 (10개, 0.5초 간격)")
    print("=" * 40)
    
    for await number in fibonacci {
        print("피보나치: \(number)")
    }
    
    print("=" * 40)
    print("피보나치 수열 완료!")
}
```

### 3. 고급 구현: 백프레셔 처리

백프레셔(backpressure)는 데이터 생성 속도가 소비 속도보다 빠를 때 발생하는 문제입니다:

```swift
// 백프레셔를 고려한 AsyncSequence
actor BackpressureAsyncSequence<Element>: AsyncSequence {
    private var buffer: [Element] = []
    private var continuation: AsyncStream<Element>.Continuation?
    private let maxBufferSize: Int
    private var isFinished = false
    private var waitingProducers: [CheckedContinuation<Bool, Never>] = []
    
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
    
    // 백프레셔를 고려한 yield 메서드
    func yield(_ element: Element) async -> Bool {
        if buffer.count >= maxBufferSize {
            // 백프레셔 발생 - 대기
            print("⚠️ 버퍼 가득참, 대기 중...")
            return await withCheckedContinuation { continuation in
                waitingProducers.append(continuation)
            }
        }
        
        if let continuation = continuation {
            continuation.yield(element)
            
            // 대기 중인 프로듀서가 있다면 깨우기
            if !waitingProducers.isEmpty {
                let waiting = waitingProducers.removeFirst()
                waiting.resume(returning: true)
            }
        } else {
            buffer.append(element)
        }
        return true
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

// 백프레셔 테스트
Task {
    let backpressureSequence = BackpressureAsyncSequence<String>(maxBufferSize: 3)
    
    // 빠른 생산자
    Task {
        for i in 1...10 {
            let success = await backpressureSequence.yield("메시지-\(i)")
            if success {
                print("📤 메시지-\(i) 전송 완료")
            } else {
                print("❌ 메시지-\(i) 전송 실패")
                break
            }
            try? await Task.sleep(nanoseconds: 100_000_000) // 0.1초
        }
        await backpressureSequence.finish()
    }
    
    // 느린 소비자
    Task {
        try? await Task.sleep(nanoseconds: 1_000_000_000) // 1초 후 시작
        
        for await message in backpressureSequence {
            print("📥 수신: \(message)")
            try? await Task.sleep(nanoseconds: 800_000_000) // 0.8초 대기
        }
        
        print("소비자 완료")
    }
}
```

### 4. 네트워크 기반 Iterator 구현

```swift
// HTTP 스트리밍을 위한 커스텀 Iterator
struct HTTPStreamIterator: AsyncIteratorProtocol {
    typealias Element = Data
    
    private let url: URL
    private var urlSessionTask: URLSessionDataTask?
    private var dataStream: AsyncThrowingStream<Data, Error>?
    private var iterator: AsyncThrowingStream<Data, Error>.AsyncIterator?
    
    init(url: URL) {
        self.url = url
        setupStream()
    }
    
    private mutating func setupStream() {
        dataStream = AsyncThrowingStream<Data, Error> { continuation in
            let session = URLSession.shared
            
            urlSessionTask = session.dataTask(with: url) { data, response, error in
                if let error = error {
                    continuation.finish(throwing: error)
                    return
                }
                
                if let data = data {
                    // 데이터를 청크로 나누어 전송
                    let chunkSize = 1024
                    for i in stride(from: 0, to: data.count, by: chunkSize) {
                        let endIndex = min(i + chunkSize, data.count)
                        let chunk = data.subdata(in: i..<endIndex)
                        continuation.yield(chunk)
                    }
                }
                
                continuation.finish()
            }
            
            urlSessionTask?.resume()
        }
        
        iterator = dataStream?.makeAsyncIterator()
    }
    
    mutating func next() async throws -> Data? {
        try await iterator?.next()
    }
}

struct HTTPAsyncSequence: AsyncSequence {
    typealias Element = Data
    
    let url: URL
    
    func makeAsyncIterator() -> HTTPStreamIterator {
        HTTPStreamIterator(url: url)
    }
}

// 사용 예제 (시뮬레이션)
// 실제 사용 시에는 유효한 URL을 사용하세요
/*
Task {
    let httpStream = HTTPAsyncSequence(url: URL(string: "https://httpbin.org/bytes/5000")!)
    
    var totalBytes = 0
    
    do {
        for try await chunk in httpStream {
            totalBytes += chunk.count
            print("📦 청크 수신: \(chunk.count) bytes (총 \(totalBytes) bytes)")
        }
        print("✅ HTTP 스트림 완료: 총 \(totalBytes) bytes")
    } catch {
        print("❌ HTTP 스트림 에러: \(error)")
    }
}
*/
```

### 5. 파일 라인 리더 구현

```swift
// 대용량 파일을 라인별로 읽는 AsyncSequence
struct FileLineAsyncSequence: AsyncSequence {
    typealias Element = String
    
    let fileURL: URL
    let encoding: String.Encoding
    
    init(fileURL: URL, encoding: String.Encoding = .utf8) {
        self.fileURL = fileURL
        self.encoding = encoding
    }
    
    func makeAsyncIterator() -> FileLineAsyncIterator {
        FileLineAsyncIterator(fileURL: fileURL, encoding: encoding)
    }
}

struct FileLineAsyncIterator: AsyncIteratorProtocol {
    typealias Element = String
    
    private let fileURL: URL
    private let encoding: String.Encoding
    private var fileHandle: FileHandle?
    private var buffer = Data()
    private let chunkSize = 1024 * 8 // 8KB 청크
    private var isFinished = false
    
    init(fileURL: URL, encoding: String.Encoding) {
        self.fileURL = fileURL
        self.encoding = encoding
        openFile()
    }
    
    private mutating func openFile() {
        do {
            fileHandle = try FileHandle(forReadingFrom: fileURL)
        } catch {
            print("파일 열기 실패: \(error)")
            isFinished = true
        }
    }
    
    mutating func next() async -> String? {
        if isFinished {
            return nil
        }
        
        while true {
            // 버퍼에서 라인 찾기
            if let lineData = extractLine() {
                return String(data: lineData, encoding: encoding)
            }
            
            // 더 많은 데이터 읽기
            guard let handle = fileHandle else {
                isFinished = true
                return nil
            }
            
            // 비동기적으로 파일 읽기 (시뮬레이션)
            try? await Task.sleep(nanoseconds: 10_000_000) // 0.01초
            
            let chunk = handle.readData(ofLength: chunkSize)
            if chunk.isEmpty {
                // 파일 끝
                handle.closeFile()
                fileHandle = nil
                isFinished = true
                
                // 버퍼에 남은 데이터가 있으면 반환
                if !buffer.isEmpty {
                    let remainingData = buffer
                    buffer = Data()
                    return String(data: remainingData, encoding: encoding)
                }
                
                return nil
            }
            
            buffer.append(chunk)
        }
    }
    
    private mutating func extractLine() -> Data? {
        guard let newlineIndex = buffer.firstIndex(of: 10) else { // '\n' = 10
            return nil
        }
        
        let lineData = buffer.prefix(upTo: newlineIndex)
        buffer = buffer.suffix(from: buffer.index(after: newlineIndex))
        
        return Data(lineData)
    }
}

// 사용 예제 (테스트 파일 생성 및 읽기)
Task {
    // 테스트 파일 생성
    let testFileURL = FileManager.default.temporaryDirectory
        .appendingPathComponent("test_lines.txt")
    
    let testContent = """
    첫 번째 라인입니다
    두 번째 라인입니다
    세 번째 라인입니다
    네 번째 라인입니다
    다섯 번째 라인입니다
    """
    
    try? testContent.write(to: testFileURL, atomically: true, encoding: .utf8)
    
    // 파일 라인별 읽기
    let fileLines = FileLineAsyncSequence(fileURL: testFileURL)
    
    print("📖 파일 라인별 읽기 시작")
    print("=" * 30)
    
    var lineNumber = 1
    for await line in fileLines {
        print("\(lineNumber): \(line)")
        lineNumber += 1
    }
    
    print("=" * 30)
    print("파일 읽기 완료!")
    
    // 테스트 파일 삭제
    try? FileManager.default.removeItem(at: testFileURL)
}
```

### 6. 상태 기반 Iterator

```swift
// 상태 머신을 가진 AsyncIterator
enum ConnectionState {
    case disconnected
    case connecting
    case connected
    case error(Error)
}

struct ConnectionStatusSequence: AsyncSequence {
    typealias Element = ConnectionState
    
    let reconnectInterval: TimeInterval
    let maxRetries: Int
    
    func makeAsyncIterator() -> ConnectionStatusIterator {
        ConnectionStatusIterator(
            reconnectInterval: reconnectInterval,
            maxRetries: maxRetries
        )
    }
}

struct ConnectionStatusIterator: AsyncIteratorProtocol {
    typealias Element = ConnectionState
    
    private let reconnectInterval: TimeInterval
    private let maxRetries: Int
    private var currentState: ConnectionState = .disconnected
    private var retryCount = 0
    private var isFinished = false
    
    init(reconnectInterval: TimeInterval, maxRetries: Int) {
        self.reconnectInterval = reconnectInterval
        self.maxRetries = maxRetries
    }
    
    mutating func next() async -> ConnectionState? {
        if isFinished {
            return nil
        }
        
        switch currentState {
        case .disconnected:
            currentState = .connecting
            return .connecting
            
        case .connecting:
            // 연결 시도 시뮬레이션
            try? await Task.sleep(nanoseconds: UInt64(reconnectInterval * 1_000_000_000))
            
            // 랜덤하게 성공/실패 결정
            if Bool.random() {
                currentState = .connected
                return .connected
            } else {
                retryCount += 1
                if retryCount >= maxRetries {
                    let error = NSError(domain: "Connection", code: -1, userInfo: [NSLocalizedDescriptionKey: "최대 재시도 횟수 초과"])
                    currentState = .error(error)
                    isFinished = true
                    return .error(error)
                } else {
                    currentState = .disconnected
                    return .disconnected
                }
            }
            
        case .connected:
            // 연결 유지 시뮬레이션
            try? await Task.sleep(nanoseconds: UInt64(reconnectInterval * 2 * 1_000_000_000))
            
            // 랜덤하게 연결 끊김
            if Bool.random() && retryCount < maxRetries {
                currentState = .disconnected
                return .disconnected
            } else {
                isFinished = true
                return nil
            }
            
        case .error(_):
            isFinished = true
            return nil
        }
    }
}

// 사용 예제
Task {
    let connectionMonitor = ConnectionStatusSequence(reconnectInterval: 1.0, maxRetries: 3)
    
    print("🔌 연결 상태 모니터링 시작")
    print("=" * 30)
    
    for await status in connectionMonitor {
        switch status {
        case .disconnected:
            print("❌ 연결 끊김")
        case .connecting:
            print("🔄 연결 시도 중...")
        case .connected:
            print("✅ 연결됨")
        case .error(let error):
            print("💥 에러 발생: \(error.localizedDescription)")
        }
    }
    
    print("=" * 30)
    print("연결 모니터링 종료")
}
```

---

## 🤔 퀴즈

1. **AsyncIteratorProtocol을 구현할 때 반드시 구현해야 하는 메서드는?**
   - A) makeAsyncIterator()
   - B) next() 
   - C) forEach()
   - D) map()

2. **백프레셔(backpressure)란 무엇이고 왜 중요한가요?**
   - A) 네트워크 지연 문제
   - B) 데이터 생성 속도가 소비 속도보다 빠를 때 발생하는 문제
   - C) 메모리 부족 문제
   - D) CPU 성능 문제

3. **Actor를 사용하여 AsyncSequence를 구현하는 이유는?**
   - A) 성능 향상을 위해
   - B) 스레드 안전성을 보장하기 위해  
   - C) 메모리를 절약하기 위해
   - D) 코드를 간단하게 하기 위해

<details>
<summary>정답 보기</summary>

1. B) next()
2. B) 데이터 생성 속도가 소비 속도보다 빠를 때 발생하는 문제
3. B) 스레드 안전성을 보장하기 위해

</details>

---

## 💡 연습문제

**문제**: 1부터 시작하여 각 숫자의 제곱근을 계산하는 AsyncSequence를 구현하세요. (소수점 둘째 자리까지 반올림)

**요구사항**:
- 1부터 20까지의 숫자 처리
- 각 제곱근 계산 후 0.3초 지연
- 소수점 둘째 자리까지 반올림
- 제곱근이 정수인 경우 "완전제곱수" 표시

<details>
<summary>해답 보기</summary>

```swift
import Foundation

struct SquareRootSequence: AsyncSequence {
    typealias Element = (number: Int, squareRoot: Double, isPerfectSquare: Bool)
    
    let maxNumber: Int
    let delay: TimeInterval
    
    func makeAsyncIterator() -> SquareRootIterator {
        SquareRootIterator(maxNumber: maxNumber, delay: delay)
    }
}

struct SquareRootIterator: AsyncIteratorProtocol {
    typealias Element = (number: Int, squareRoot: Double, isPerfectSquare: Bool)
    
    private let maxNumber: Int
    private let delay: TimeInterval
    private var currentNumber = 1
    
    init(maxNumber: Int, delay: TimeInterval) {
        self.maxNumber = maxNumber
        self.delay = delay
    }
    
    mutating func next() async -> Element? {
        guard currentNumber <= maxNumber else { return nil }
        
        // 비동기 지연
        if delay > 0 {
            try? await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
        }
        
        let number = currentNumber
        let squareRoot = sqrt(Double(number))
        let roundedSquareRoot = round(squareRoot * 100) / 100 // 소수점 둘째 자리까지
        let isPerfectSquare = floor(squareRoot) == squareRoot
        
        currentNumber += 1
        
        return (number: number, squareRoot: roundedSquareRoot, isPerfectSquare: isPerfectSquare)
    }
}

// 사용 예제
Task {
    let squareRootSequence = SquareRootSequence(maxNumber: 20, delay: 0.3)
    
    print("🔢 제곱근 계산기 (1~20)")
    print("=" * 40)
    
    for await result in squareRootSequence {
        let perfectSquareIndicator = result.isPerfectSquare ? " ✨ (완전제곱수)" : ""
        print("\(result.number)의 제곱근: \(String(format: "%.2f", result.squareRoot))\(perfectSquareIndicator)")
    }
    
    print("=" * 40)
    print("제곱근 계산 완료!")
}
```

</details>

---

## 🎯 오늘의 핵심 포인트

1. **AsyncIteratorProtocol**: `next()` 메서드만 구현하면 됨
2. **백프레셔 처리**: 생산자와 소비자 속도 차이 해결
3. **Actor 활용**: 스레드 안전한 상태 관리
4. **상태 머신**: 복잡한 로직을 상태로 관리
5. **리소스 관리**: 파일, 네트워크 등 외부 리소스 적절한 해제

---

## 📝 다음 학습 미리보기

**Day 6**: 에러 핸들링과 취소 - AsyncSequence에서의 에러 처리와 취소 메커니즘을 학습합니다.

**준비사항**: 오늘의 커스텀 Iterator 구현을 충분히 실습하고, 백프레셔와 상태 관리 개념을 정리하세요.