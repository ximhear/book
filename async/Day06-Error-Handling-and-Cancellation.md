# Day 6: 에러 핸들링과 취소
**학습 목표**: AsyncSequence에서의 에러 처리와 취소 메커니즘

---

## 📚 오늘의 학습 내용

### 1. AsyncSequence 에러 처리 개요

AsyncSequence에서 에러를 처리하는 방법은 두 가지입니다:
- **AsyncThrowingStream**: 에러를 던질 수 있는 스트림
- **Custom AsyncSequence**: `throws` 키워드가 있는 `next()` 메서드

### 2. 기본 에러 처리 패턴

```swift
import Foundation

enum DataProcessingError: Error, LocalizedError {
    case invalidData
    case processingFailed
    case networkTimeout
    case resourceUnavailable
    
    var errorDescription: String? {
        switch self {
        case .invalidData:
            return "잘못된 데이터 형식입니다"
        case .processingFailed:
            return "데이터 처리에 실패했습니다"
        case .networkTimeout:
            return "네트워크 연결 시간이 초과되었습니다"
        case .resourceUnavailable:
            return "리소스를 사용할 수 없습니다"
        }
    }
}

// 에러가 발생할 수 있는 AsyncSequence
struct DataProcessingSequence: AsyncSequence {
    typealias Element = String
    
    let data: [String]
    let errorProbability: Double
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(data: data, errorProbability: errorProbability)
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        let data: [String]
        let errorProbability: Double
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
            
            // 랜덤 에러 발생
            if Double.random(in: 0...1) < errorProbability {
                throw DataProcessingError.networkTimeout
            }
            
            // 취소 확인
            try Task.checkCancellation()
            
            return "처리됨: \(item)"
        }
    }
}

// 에러 핸들링 예제
Task {
    let processor = DataProcessingSequence(
        data: ["a", "b", "error", "c", "", "d"],
        errorProbability: 0.1
    )
    
    print("🔧 데이터 처리 시작 (에러 발생 가능)")
    print("=" * 40)
    
    do {
        for try await result in processor {
            print("✅ \(result)")
        }
        print("모든 데이터 처리 완료!")
    } catch DataProcessingError.processingFailed {
        print("❌ 처리 실패!")
    } catch DataProcessingError.invalidData {
        print("❌ 잘못된 데이터!")
    } catch DataProcessingError.networkTimeout {
        print("❌ 네트워크 타임아웃!")
    } catch is CancellationError {
        print("⚠️ 작업이 취소되었습니다.")
    } catch {
        print("❌ 예상치 못한 에러: \(error.localizedDescription)")
    }
    
    print("=" * 40)
}
```

### 3. AsyncThrowingStream 활용

```swift
// 네트워크 요청 시뮬레이터
func createNetworkRequestStream() -> AsyncThrowingStream<Data, Error> {
    AsyncThrowingStream { continuation in
        Task {
            let requests = Array(1...10)
            
            for requestId in requests {
                do {
                    // 네트워크 요청 시뮬레이션
                    try await Task.sleep(nanoseconds: UInt64.random(in: 500_000_000...2_000_000_000))
                    
                    // 30% 확률로 실패
                    if Double.random(in: 0...1) < 0.3 {
                        throw DataProcessingError.networkTimeout
                    }
                    
                    let responseData = "응답 데이터 #\(requestId)".data(using: .utf8)!
                    continuation.yield(responseData)
                    
                } catch {
                    continuation.finish(throwing: error)
                    return
                }
            }
            
            continuation.finish()
        }
    }
}

// 에러 복구 로직이 있는 처리
Task {
    let networkStream = createNetworkRequestStream()
    var retryCount = 0
    let maxRetries = 3
    
    print("🌐 네트워크 요청 스트림 (최대 \(maxRetries)회 재시도)")
    print("=" * 50)
    
    while retryCount < maxRetries {
        do {
            for try await data in networkStream {
                let content = String(data: data, encoding: .utf8) ?? "알 수 없는 데이터"
                print("📦 수신: \(content)")
            }
            print("✅ 모든 네트워크 요청 완료!")
            break
            
        } catch {
            retryCount += 1
            print("❌ 에러 발생 (\(retryCount)/\(maxRetries)): \(error.localizedDescription)")
            
            if retryCount < maxRetries {
                print("🔄 \(retryCount + 1)회 재시도 중...")
                try? await Task.sleep(nanoseconds: 1_000_000_000) // 1초 대기
            } else {
                print("💥 최대 재시도 횟수 초과!")
            }
        }
    }
    
    print("=" * 50)
}
```

### 4. 취소 처리

```swift
// 취소 가능한 장시간 실행 AsyncSequence
struct LongRunningSequence: AsyncSequence {
    typealias Element = Int
    
    let totalCount: Int
    let processingTime: TimeInterval
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(totalCount: totalCount, processingTime: processingTime)
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        let totalCount: Int
        let processingTime: TimeInterval
        private var count = 0
        
        mutating func next() async throws -> Int? {
            guard count < totalCount else { return nil }
            
            // 취소 확인
            try Task.checkCancellation()
            
            // 시뮬레이션된 작업
            try await Task.sleep(nanoseconds: UInt64(processingTime * 1_000_000_000))
            
            // 작업 도중에도 취소 확인
            try Task.checkCancellation()
            
            count += 1
            return count
        }
    }
}

// 취소 테스트
let longTask = Task {
    let sequence = LongRunningSequence(totalCount: 10, processingTime: 1.0)
    
    print("⏳ 장시간 작업 시작 (10초 예상)")
    print("=" * 30)
    
    do {
        for try await number in sequence {
            print("🔢 진행률: \(number)/10")
        }
        print("✅ 모든 작업 완료!")
    } catch is CancellationError {
        print("⚠️ 작업이 취소되었습니다.")
    } catch {
        print("❌ 에러: \(error)")
    }
    
    print("=" * 30)
}

// 3초 후 취소
Task {
    try await Task.sleep(nanoseconds: 3_000_000_000)
    print("🛑 3초 후 작업 취소 요청")
    longTask.cancel()
}
```

### 5. 회복 가능한 에러 처리

```swift
// 회복 가능한 데이터 소스
struct ResilientDataSequence: AsyncSequence {
    typealias Element = String
    
    let dataSource: [String]
    let maxRetries: Int
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(dataSource: dataSource, maxRetries: maxRetries)
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        let dataSource: [String]
        let maxRetries: Int
        private var index = 0
        private var retryCount = 0
        
        mutating func next() async throws -> String? {
            while index < dataSource.count {
                let item = dataSource[index]
                
                do {
                    // 데이터 처리 시뮬레이션
                    try await processItem(item)
                    
                    index += 1
                    retryCount = 0 // 성공 시 재시도 카운트 리셋
                    
                    return "성공: \(item)"
                    
                } catch {
                    retryCount += 1
                    
                    if retryCount <= maxRetries {
                        print("⚠️ \(item) 처리 실패 (재시도 \(retryCount)/\(maxRetries)): \(error.localizedDescription)")
                        try await Task.sleep(nanoseconds: 500_000_000) // 0.5초 대기 후 재시도
                        continue
                    } else {
                        print("💥 \(item) 처리 포기 (최대 재시도 초과)")
                        index += 1
                        retryCount = 0
                        // 다음 아이템으로 넘어감 (에러를 던지지 않음)
                        continue
                    }
                }
            }
            
            return nil
        }
        
        private func processItem(_ item: String) async throws {
            // 처리 시간 시뮬레이션
            try await Task.sleep(nanoseconds: 200_000_000)
            
            // 특정 아이템에서 실패
            if item.contains("fail") {
                throw DataProcessingError.processingFailed
            }
            
            // 랜덤 실패
            if Double.random(in: 0...1) < 0.3 {
                throw DataProcessingError.networkTimeout
            }
        }
    }
}

// 회복 가능한 처리 테스트
Task {
    let resilientSequence = ResilientDataSequence(
        dataSource: ["item1", "fail_item", "item2", "network_fail", "item3"],
        maxRetries: 2
    )
    
    print("🔧 회복 가능한 데이터 처리 시작")
    print("=" * 40)
    
    do {
        for try await result in resilientSequence {
            print("✅ \(result)")
        }
        print("모든 처리 완료!")
    } catch {
        print("❌ 복구 불가능한 에러: \(error)")
    }
    
    print("=" * 40)
}
```

### 6. 에러 분류 및 처리 전략

```swift
// 에러 심각도별 분류
enum ErrorSeverity {
    case low      // 무시 가능
    case medium   // 재시도 가능
    case high     // 즉시 중단
}

extension Error {
    var severity: ErrorSeverity {
        if self is CancellationError {
            return .high
        }
        
        if let dataError = self as? DataProcessingError {
            switch dataError {
            case .invalidData:
                return .low
            case .networkTimeout:
                return .medium
            case .processingFailed:
                return .medium
            case .resourceUnavailable:
                return .high
            }
        }
        
        return .medium
    }
}

// 에러 심각도에 따른 처리 전략
struct SmartErrorHandlingSequence: AsyncSequence {
    typealias Element = String
    
    let dataSource: [String]
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(dataSource: dataSource)
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        let dataSource: [String]
        private var index = 0
        private var errorCounts: [String: Int] = [:]
        
        mutating func next() async throws -> String? {
            while index < dataSource.count {
                let item = dataSource[index]
                
                do {
                    try await processWithRandomError(item)
                    index += 1
                    return "처리완료: \(item)"
                    
                } catch {
                    let errorKey = String(describing: type(of: error))
                    errorCounts[errorKey, default: 0] += 1
                    
                    switch error.severity {
                    case .low:
                        print("🟡 낮은 심각도 에러 무시: \(item) - \(error.localizedDescription)")
                        index += 1
                        continue
                        
                    case .medium:
                        if errorCounts[errorKey, default: 0] < 3 {
                            print("🟠 중간 심각도 에러 재시도: \(item) - \(error.localizedDescription)")
                            try await Task.sleep(nanoseconds: 500_000_000)
                            continue
                        } else {
                            print("🔴 재시도 한계 초과: \(item)")
                            index += 1
                            continue
                        }
                        
                    case .high:
                        print("💥 심각한 에러 발생, 즉시 중단: \(error.localizedDescription)")
                        throw error
                    }
                }
            }
            
            return nil
        }
        
        private func processWithRandomError(_ item: String) async throws {
            try await Task.sleep(nanoseconds: 100_000_000)
            
            let random = Double.random(in: 0...1)
            
            if random < 0.1 {
                throw DataProcessingError.resourceUnavailable
            } else if random < 0.3 {
                throw DataProcessingError.networkTimeout
            } else if random < 0.4 {
                throw DataProcessingError.invalidData
            }
            // 60% 확률로 성공
        }
    }
}

// 스마트 에러 처리 테스트
Task {
    let smartSequence = SmartErrorHandlingSequence(
        dataSource: Array(1...10).map { "item\($0)" }
    )
    
    print("🧠 스마트 에러 처리 시작")
    print("=" * 40)
    
    do {
        for try await result in smartSequence {
            print("✅ \(result)")
        }
        print("스마트 처리 완료!")
    } catch {
        print("❌ 복구 불가능한 에러로 인한 중단: \(error)")
    }
    
    print("=" * 40)
}
```

### 7. 에러 로깅 및 모니터링

```swift
// 에러 통계를 수집하는 AsyncSequence 래퍼
struct MonitoredAsyncSequence<Base: AsyncSequence>: AsyncSequence {
    typealias Element = Base.Element
    
    let base: Base
    
    func makeAsyncIterator() -> MonitoredAsyncIterator<Base> {
        MonitoredAsyncIterator(base: base.makeAsyncIterator())
    }
}

class ErrorMonitor {
    static let shared = ErrorMonitor()
    private var errorStats: [String: Int] = [:]
    private var totalProcessed = 0
    private let startTime = Date()
    
    func logError(_ error: Error) {
        let errorType = String(describing: type(of: error))
        errorStats[errorType, default: 0] += 1
        print("📊 에러 기록: \(errorType) (총 \(errorStats[errorType]!)회)")
    }
    
    func logSuccess() {
        totalProcessed += 1
    }
    
    func printStats() {
        let runtime = Date().timeIntervalSince(startTime)
        
        print("\n📈 처리 통계 (실행 시간: \(String(format: "%.2f", runtime))초)")
        print("총 처리 완료: \(totalProcessed)개")
        print("에러 통계:")
        
        for (errorType, count) in errorStats.sorted(by: { $0.value > $1.value }) {
            print("  • \(errorType): \(count)회")
        }
        
        let errorRate = Double(errorStats.values.reduce(0, +)) / Double(totalProcessed + errorStats.values.reduce(0, +)) * 100
        print("전체 에러율: \(String(format: "%.2f", errorRate))%")
    }
}

struct MonitoredAsyncIterator<Base: AsyncSequence>: AsyncIteratorProtocol {
    typealias Element = Base.Element
    
    var baseIterator: Base.AsyncIterator
    
    init(base: Base.AsyncIterator) {
        self.baseIterator = base
    }
    
    mutating func next() async throws -> Base.Element? {
        do {
            let result = try await baseIterator.next()
            if result != nil {
                ErrorMonitor.shared.logSuccess()
            }
            return result
        } catch {
            ErrorMonitor.shared.logError(error)
            throw error
        }
    }
}

// 모니터링 확장
extension AsyncSequence {
    func monitored() -> MonitoredAsyncSequence<Self> {
        MonitoredAsyncSequence(base: self)
    }
}

// 모니터링 테스트
Task {
    let sequence = DataProcessingSequence(
        data: Array(1...20).map { "data\($0)" } + ["error", "", "fail"],
        errorProbability: 0.2
    ).monitored()
    
    print("📊 모니터링 기능이 있는 처리 시작")
    print("=" * 40)
    
    do {
        for try await result in sequence {
            print("✅ \(result)")
        }
    } catch {
        print("❌ 최종 에러: \(error)")
    }
    
    ErrorMonitor.shared.printStats()
    print("=" * 40)
}
```

---

## 🤔 퀴즈

1. **AsyncSequence에서 에러를 던지려면 어떤 프로토콜을 구현해야 하나요?**
   - A) AsyncSequence만 구현
   - B) AsyncIteratorProtocol의 next()에 throws 추가
   - C) ErrorProtocol 구현 필요
   - D) 에러를 던질 수 없음

2. **Task.checkCancellation()의 역할은?**
   - A) 에러를 자동으로 처리
   - B) 작업이 취소되었는지 확인하고 CancellationError 던짐
   - C) 네트워크 연결 상태 확인
   - D) 메모리 사용량 체크

3. **AsyncThrowingStream과 일반 AsyncStream의 에러 처리 차이점은?**
   - A) 성능의 차이만 있음
   - B) AsyncThrowingStream은 continuation.finish(throwing:) 사용 가능
   - C) 문법이 완전히 다름
   - D) 차이가 없음

<details>
<summary>정답 보기</summary>

1. B) AsyncIteratorProtocol의 next()에 throws 추가
2. B) 작업이 취소되었는지 확인하고 CancellationError 던짐
3. B) AsyncThrowingStream은 continuation.finish(throwing:) 사용 가능

</details>

---

## 💡 연습문제

**문제**: 네트워크 요청을 시뮬레이션하는 AsyncThrowingStream을 만들고, 타임아웃과 네트워크 에러를 처리하는 코드를 작성하세요.

**요구사항**:
- 10개의 API 요청 시뮬레이션
- 각 요청은 0.5~3초의 랜덤한 지연 시간
- 20% 확률로 타임아웃 에러
- 15% 확률로 네트워크 에러
- 실패한 요청은 최대 2회까지 재시도
- 성공률 통계 출력

<details>
<summary>해답 보기</summary>

```swift
import Foundation

enum NetworkError: Error, LocalizedError {
    case timeout
    case connectionFailed
    case serverError
    
    var errorDescription: String? {
        switch self {
        case .timeout:
            return "요청 시간이 초과되었습니다"
        case .connectionFailed:
            return "네트워크 연결에 실패했습니다"
        case .serverError:
            return "서버 오류가 발생했습니다"
        }
    }
}

struct APIResponse {
    let id: Int
    let data: String
    let responseTime: TimeInterval
}

func createNetworkRequestStream() -> AsyncThrowingStream<APIResponse, Error> {
    AsyncThrowingStream { continuation in
        Task {
            for requestId in 1...10 {
                do {
                    let startTime = Date()
                    
                    // 랜덤 지연 시간 (0.5~3초)
                    let delay = TimeInterval.random(in: 0.5...3.0)
                    try await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
                    
                    // 에러 시뮬레이션
                    let random = Double.random(in: 0...1)
                    
                    if random < 0.20 {
                        throw NetworkError.timeout
                    } else if random < 0.35 {
                        throw NetworkError.connectionFailed
                    }
                    
                    let responseTime = Date().timeIntervalSince(startTime)
                    let response = APIResponse(
                        id: requestId,
                        data: "API 응답 데이터 #\(requestId)",
                        responseTime: responseTime
                    )
                    
                    continuation.yield(response)
                    
                } catch {
                    continuation.finish(throwing: error)
                    return
                }
            }
            
            continuation.finish()
        }
    }
}

// 재시도 로직이 포함된 네트워크 클라이언트
class NetworkClient {
    private let maxRetries = 2
    private var successCount = 0
    private var failureCount = 0
    private var retryCount = 0
    
    func executeRequestsWithRetry() async {
        print("🌐 네트워크 요청 시작 (최대 \(maxRetries)회 재시도)")
        print("=" * 50)
        
        var currentRetry = 0
        
        while currentRetry <= maxRetries {
            do {
                let stream = createNetworkRequestStream()
                var requestCount = 0
                
                for try await response in stream {
                    successCount += 1
                    requestCount += 1
                    print("✅ 요청 #\(response.id) 성공 (응답시간: \(String(format: "%.2f", response.responseTime))초)")
                    print("   데이터: \(response.data)")
                }
                
                if requestCount > 0 {
                    print("✅ 모든 요청 완료! (\(requestCount)개 성공)")
                    break
                }
                
            } catch {
                currentRetry += 1
                failureCount += 1
                retryCount += 1
                
                print("❌ 에러 발생: \(error.localizedDescription)")
                
                if currentRetry <= maxRetries {
                    print("🔄 재시도 \(currentRetry)/\(maxRetries) 시작...")
                    try? await Task.sleep(nanoseconds: 1_000_000_000) // 1초 대기
                } else {
                    print("💥 최대 재시도 횟수 초과!")
                }
            }
        }
        
        printStatistics()
    }
    
    private func printStatistics() {
        print("\n📊 네트워크 요청 통계")
        print("=" * 30)
        print("성공한 요청: \(successCount)개")
        print("실패한 시도: \(failureCount)회")
        print("총 재시도: \(retryCount)회")
        
        let totalAttempts = successCount + failureCount
        if totalAttempts > 0 {
            let successRate = Double(successCount) / Double(totalAttempts) * 100
            print("성공률: \(String(format: "%.1f", successRate))%")
        }
        
        print("=" * 30)
    }
}

// 실행
Task {
    let client = NetworkClient()
    await client.executeRequestsWithRetry()
}
```

</details>

---

## 🎯 오늘의 핵심 포인트

1. **에러 처리**: AsyncThrowingStream과 throws 키워드 활용
2. **취소 처리**: Task.checkCancellation()으로 협조적 취소
3. **재시도 로직**: 심각도별 에러 분류와 적절한 재시도 전략
4. **모니터링**: 에러 통계 수집과 분석
5. **회복력**: 부분 실패를 허용하는 견고한 시스템 설계

---

## 📝 다음 학습 미리보기

**Day 7**: 1주차 총정리 및 실전 프로젝트 - 실시간 주식 데이터 스트림 시뮬레이터를 구현하여 지금까지 학습한 모든 내용을 통합 활용합니다.

**준비사항**: 이번 주 학습한 모든 내용을 복습하고, 특히 에러 처리와 취소 메커니즘을 충분히 이해하세요.