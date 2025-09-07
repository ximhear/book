# Day 4: 병합과 결합 연산
**학습 목표**: 여러 AsyncSequence를 결합하는 방법 학습

---

## 📚 오늘의 학습 내용

### 1. 병합(Merge) 연산이란?

여러 AsyncSequence를 하나로 합쳐서 동시에 처리하는 방법입니다. 각 스트림의 요소들이 생성되는 대로 순서에 관계없이 결과 스트림에 전달됩니다.

### 2. 기본 Merge 구현

```swift
import Foundation

// AsyncSequence 확장으로 merge 기능 추가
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
            
            // TaskGroup을 사용하여 동시에 대기
            return await withTaskGroup(of: (Int, Element?).self) { group in
                if !sequence1Finished {
                    group.addTask {
                        let element = await iterator1.next()
                        return (1, element)
                    }
                }
                
                if !sequence2Finished {
                    group.addTask {
                        let element = await iterator2.next()
                        return (2, element)
                    }
                }
                
                guard let (source, element) = await group.next() else {
                    return nil
                }
                
                group.cancelAll()
                
                if let element = element {
                    return element
                } else {
                    // 한 스트림이 끝남
                    if source == 1 {
                        sequence1Finished = true
                    } else {
                        sequence2Finished = true
                    }
                    
                    // 재귀 호출로 다른 스트림 계속 처리
                    return await self.next()
                }
            }
        }
    }
}
```

### 3. 실제 활용 예제: 멀티 소스 로그 병합

```swift
// 여러 로그 소스 병합
func createUserActivityStream() -> AsyncStream<String> {
    AsyncStream { continuation in
        Task {
            let activities = ["login", "view_profile", "edit_profile", "logout"]
            for (index, activity) in activities.enumerated() {
                continuation.yield("👤 사용자 활동: \(activity)")
                try? await Task.sleep(nanoseconds: UInt64((index + 1) * 2_000_000_000))
            }
            continuation.finish()
        }
    }
}

func createSystemEventStream() -> AsyncStream<String> {
    AsyncStream { continuation in
        Task {
            let events = ["cpu_high", "memory_warning", "disk_full", "network_slow"]
            for (index, event) in events.enumerated() {
                continuation.yield("⚠️ 시스템 이벤트: \(event)")
                try? await Task.sleep(nanoseconds: UInt64((index + 1) * 1_500_000_000))
            }
            continuation.finish()
        }
    }
}

// 사용 예제
Task {
    let userStream = createUserActivityStream()
    let systemStream = createSystemEventStream()
    
    let mergedStream = AsyncSequence.merge(userStream, systemStream)
    
    print("📊 통합 로그 모니터링 시작")
    print("=" * 40)
    
    for await event in mergedStream {
        let timestamp = DateFormatter().string(from: Date())
        print("[\(timestamp)] \(event)")
    }
    
    print("=" * 40)
    print("모니터링 완료")
}
```

### 4. 3개 이상의 스트림 병합

```swift
// 여러 AsyncSequence를 병합하는 확장
extension AsyncSequence {
    static func mergeMany<S: AsyncSequence>(_ sequences: S...) -> AsyncMergedManySequence<S> 
    where S.Element == Element {
        AsyncMergedManySequence(sequences: Array(sequences))
    }
}

struct AsyncMergedManySequence<S: AsyncSequence>: AsyncSequence {
    typealias Element = S.Element
    
    let sequences: [S]
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(iterators: sequences.map { $0.makeAsyncIterator() })
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        var iterators: [S.AsyncIterator]
        var finishedIndices: Set<Int> = []
        
        mutating func next() async -> Element? {
            if finishedIndices.count == iterators.count {
                return nil
            }
            
            return await withTaskGroup(of: (Int, Element?).self) { group in
                for (index, _) in iterators.enumerated() {
                    if !finishedIndices.contains(index) {
                        group.addTask {
                            let element = await self.iterators[index].next()
                            return (index, element)
                        }
                    }
                }
                
                guard let (index, element) = await group.next() else {
                    return nil
                }
                
                group.cancelAll()
                
                if let element = element {
                    return element
                } else {
                    finishedIndices.insert(index)
                    return await self.next()
                }
            }
        }
    }
}
```

### 5. 실시간 데이터 소스 통합 예제

```swift
struct SensorData {
    let type: SensorType
    let value: Double
    let timestamp: Date
    
    enum SensorType: String, CaseIterable {
        case temperature = "온도"
        case humidity = "습도"
        case pressure = "기압"
    }
}

// 각 센서별 스트림 생성
func createTemperatureStream() -> AsyncStream<SensorData> {
    AsyncStream { continuation in
        Task {
            for _ in 1...5 {
                let data = SensorData(
                    type: .temperature,
                    value: Double.random(in: 18.0...28.0),
                    timestamp: Date()
                )
                continuation.yield(data)
                try? await Task.sleep(nanoseconds: 3_000_000_000) // 3초
            }
            continuation.finish()
        }
    }
}

func createHumidityStream() -> AsyncStream<SensorData> {
    AsyncStream { continuation in
        Task {
            for _ in 1...7 {
                let data = SensorData(
                    type: .humidity,
                    value: Double.random(in: 40.0...80.0),
                    timestamp: Date()
                )
                continuation.yield(data)
                try? await Task.sleep(nanoseconds: 2_000_000_000) // 2초
            }
            continuation.finish()
        }
    }
}

func createPressureStream() -> AsyncStream<SensorData> {
    AsyncStream { continuation in
        Task {
            for _ in 1...4 {
                let data = SensorData(
                    type: .pressure,
                    value: Double.random(in: 1010.0...1030.0),
                    timestamp: Date()
                )
                continuation.yield(data)
                try? await Task.sleep(nanoseconds: 4_000_000_000) // 4초
            }
            continuation.finish()
        }
    }
}

// 센서 데이터 통합 모니터링
Task {
    let temperatureStream = createTemperatureStream()
    let humidityStream = createHumidityStream()
    let pressureStream = createPressureStream()
    
    let combinedSensorStream = AsyncSequence.mergeMany(
        temperatureStream, 
        humidityStream, 
        pressureStream
    )
    
    print("🌡️ 통합 센서 모니터링 시작")
    print("=" * 50)
    
    for await sensorData in combinedSensorStream {
        let formatter = DateFormatter()
        formatter.timeStyle = .medium
        
        print("[\(formatter.string(from: sensorData.timestamp))] \(sensorData.type.rawValue): \(String(format: "%.2f", sensorData.value))")
    }
    
    print("=" * 50)
    print("센서 모니터링 완료")
}
```

### 6. 우선순위 기반 병합

```swift
struct PriorityMessage {
    let content: String
    let priority: Priority
    let timestamp: Date
    
    enum Priority: Int, CaseIterable, Comparable {
        case low = 1
        case normal = 2
        case high = 3
        case critical = 4
        
        static func < (lhs: Priority, rhs: Priority) -> Bool {
            lhs.rawValue < rhs.rawValue
        }
        
        var emoji: String {
            switch self {
            case .low: return "💙"
            case .normal: return "💚"
            case .high: return "🧡"
            case .critical: return "❤️"
            }
        }
    }
}

func createPriorityMessageStream() -> AsyncStream<PriorityMessage> {
    AsyncStream { continuation in
        Task {
            let messages = [
                PriorityMessage(content: "일반 알림", priority: .normal, timestamp: Date()),
                PriorityMessage(content: "긴급! 서버 다운", priority: .critical, timestamp: Date()),
                PriorityMessage(content: "낮은 우선순위 작업", priority: .low, timestamp: Date()),
                PriorityMessage(content: "중요한 업데이트", priority: .high, timestamp: Date()),
                PriorityMessage(content: "시스템 유지보수", priority: .normal, timestamp: Date())
            ]
            
            for message in messages.shuffled() {
                continuation.yield(message)
                try? await Task.sleep(nanoseconds: UInt64.random(in: 500_000_000...2_000_000_000))
            }
            continuation.finish()
        }
    }
}

// 우선순위별 처리
Task {
    let messageStream = createPriorityMessageStream()
    
    // 우선순위별로 그룹화하여 처리
    var messageBuffer: [PriorityMessage.Priority: [PriorityMessage]] = [:]
    
    for await message in messageStream {
        if messageBuffer[message.priority] == nil {
            messageBuffer[message.priority] = []
        }
        messageBuffer[message.priority]?.append(message)
        
        print("수신: \(message.priority.emoji) \(message.content)")
    }
    
    print("\n📋 우선순위별 정리:")
    print("=" * 30)
    
    // 우선순위 순으로 정렬하여 출력
    for priority in PriorityMessage.Priority.allCases.sorted(by: >) {
        if let messages = messageBuffer[priority] {
            print("\n\(priority.emoji) \(priority) 우선순위:")
            for message in messages {
                print("  • \(message.content)")
            }
        }
    }
}
```

---

## 🤔 퀴즈

1. **두 AsyncSequence를 병합할 때 주의해야 할 점은?**
   - A) 요소의 타입이 같아야 함
   - B) 같은 속도로 데이터가 생성되어야 함
   - C) 순서가 보장되어야 함
   - D) 에러 처리가 불필요함

2. **TaskGroup을 사용하는 이유는?**
   - A) 메모리를 절약하기 위해
   - B) 여러 스트림을 동시에 모니터링하기 위해
   - C) 순서를 보장하기 위해
   - D) 에러를 방지하기 위해

3. **병합된 스트림에서 에러 처리는 어떻게 해야 하나요?**
   - A) 각 원본 스트림에서 개별적으로 처리
   - B) 병합 후에만 처리 가능
   - C) 에러 처리가 불가능
   - D) 자동으로 처리됨

<details>
<summary>정답 보기</summary>

1. A) 요소의 타입이 같아야 함
2. B) 여러 스트림을 동시에 모니터링하기 위해
3. A) 각 원본 스트림에서 개별적으로 처리

</details>

---

## 💡 연습문제

**문제**: 서로 다른 간격으로 데이터를 생성하는 3개의 AsyncStream을 만들고 이들을 병합하여 하나의 스트림으로 처리하는 코드를 작성하세요.

**요구사항**:
- Stream A: 1초 간격으로 "Fast-1", "Fast-2", ... (5개)
- Stream B: 2초 간격으로 "Medium-1", "Medium-2", ... (3개)  
- Stream C: 3초 간격으로 "Slow-1", "Slow-2" (2개)
- 모든 데이터를 병합하여 받은 순서대로 출력
- 각 메시지에 수신 시간 표시

<details>
<summary>해답 보기</summary>

```swift
// 빠른 스트림 (1초 간격)
func createFastStream() -> AsyncStream<String> {
    AsyncStream { continuation in
        Task {
            for i in 1...5 {
                continuation.yield("Fast-\(i)")
                try? await Task.sleep(nanoseconds: 1_000_000_000)
            }
            continuation.finish()
        }
    }
}

// 중간 속도 스트림 (2초 간격)
func createMediumStream() -> AsyncStream<String> {
    AsyncStream { continuation in
        Task {
            for i in 1...3 {
                continuation.yield("Medium-\(i)")
                try? await Task.sleep(nanoseconds: 2_000_000_000)
            }
            continuation.finish()
        }
    }
}

// 느린 스트림 (3초 간격)
func createSlowStream() -> AsyncStream<String> {
    AsyncStream { continuation in
        Task {
            for i in 1...2 {
                continuation.yield("Slow-\(i)")
                try? await Task.sleep(nanoseconds: 3_000_000_000)
            }
            continuation.finish()
        }
    }
}

// 실행
Task {
    let fastStream = createFastStream()
    let mediumStream = createMediumStream()
    let slowStream = createSlowStream()
    
    let mergedStream = AsyncSequence.mergeMany(fastStream, mediumStream, slowStream)
    
    let formatter = DateFormatter()
    formatter.timeStyle = .medium
    formatter.dateStyle = .none
    
    print("🚀 다중 스트림 병합 테스트 시작")
    print("=" * 40)
    print("Fast: 1초 간격, Medium: 2초 간격, Slow: 3초 간격")
    print("=" * 40)
    
    let startTime = Date()
    
    for await message in mergedStream {
        let currentTime = Date()
        let elapsed = String(format: "%.1f", currentTime.timeIntervalSince(startTime))
        
        print("[\(elapsed)s] \(message)")
    }
    
    print("=" * 40)
    print("모든 스트림 완료!")
    
    // 예상 출력:
    // [1.0s] Fast-1
    // [2.0s] Fast-2, Medium-1
    // [3.0s] Fast-3, Slow-1
    // [4.0s] Fast-4, Medium-2
    // [5.0s] Fast-5
    // [6.0s] Medium-3, Slow-2
}
```

</details>

---

## 🎯 오늘의 핵심 포인트

1. **Merge 연산**: 여러 AsyncSequence를 동시에 처리
2. **TaskGroup 활용**: 동시 대기로 성능 최적화
3. **타입 호환성**: 병합할 스트림들의 Element 타입 일치 필요
4. **비동기 병행성**: 각 스트림이 독립적으로 동작
5. **종료 처리**: 모든 스트림이 완료되어야 병합 스트림 종료

---

## 📝 다음 학습 미리보기

**Day 5**: 커스텀 AsyncIteratorProtocol 구현 - 자신만의 AsyncIterator를 직접 구현하는 고급 기법을 학습합니다.

**준비사항**: 오늘의 병합 개념을 확실히 이해하고, TaskGroup의 동작 원리를 복습하세요.