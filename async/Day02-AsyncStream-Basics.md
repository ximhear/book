# Day 2: AsyncStream 기초
**학습 목표**: AsyncStream의 기본 사용법과 continuation 이해

---

## 📚 오늘의 학습 내용

### 1. AsyncStream이란?

AsyncStream은 값들을 비동기적으로 생성하는 가장 간단한 방법입니다. AsyncSequence 프로토콜을 구현할 필요 없이 클로저를 통해 쉽게 비동기 스트림을 만들 수 있습니다.

### 2. 기본 사용법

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

### 3. Continuation의 역할

Continuation은 AsyncStream과 데이터 생산자 사이의 다리 역할을 합니다:

- **yield(_:)**: 새로운 값을 스트림에 전달
- **finish()**: 스트림을 정상 종료
- **finish(throwing:)**: 에러와 함께 스트림 종료

### 4. AsyncThrowingStream

에러를 던질 수 있는 AsyncStream 버전입니다:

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

### 5. 실시간 데이터 스트림 예제

```swift
// 센서 데이터 시뮬레이터
struct SensorReading {
    let temperature: Double
    let humidity: Double
    let timestamp: Date
}

func createSensorDataStream() -> AsyncStream<SensorReading> {
    AsyncStream { continuation in
        Task {
            while !Task.isCancelled {
                let reading = SensorReading(
                    temperature: Double.random(in: 18.0...25.0),
                    humidity: Double.random(in: 40.0...80.0),
                    timestamp: Date()
                )
                
                continuation.yield(reading)
                
                try? await Task.sleep(nanoseconds: 2_000_000_000) // 2초마다
            }
            continuation.finish()
        }
    }
}

// 사용
Task {
    let sensorStream = createSensorDataStream()
    
    for await reading in sensorStream {
        print("온도: \(String(format: "%.1f", reading.temperature))°C, 습도: \(String(format: "%.1f", reading.humidity))%")
        
        // 특정 조건에서 중단
        if reading.temperature > 24.0 {
            break
        }
    }
}
```

### 6. 외부 이벤트와 연결

```swift
// 사용자 입력 스트림
func createUserInputStream() -> AsyncStream<String> {
    AsyncStream { continuation in
        // 실제로는 UI 이벤트, 네트워크 콜백 등과 연결
        Task {
            let inputs = ["hello", "world", "swift", "asyncstream"]
            
            for input in inputs {
                await Task.sleep(3 * 1_000_000_000) // 3초 간격
                continuation.yield(input)
            }
            
            continuation.finish()
        }
    }
}
```

---

## 🤔 퀴즈

1. **AsyncStream과 AsyncThrowingStream의 차이점은?**
   - A) 성능의 차이
   - B) AsyncThrowingStream은 에러를 던질 수 있음
   - C) 문법이 완전히 다름
   - D) 메모리 사용량의 차이

2. **continuation.yield()와 continuation.finish()의 역할은?**
   - A) yield는 값 전달, finish는 스트림 종료
   - B) yield는 스트림 시작, finish는 값 전달
   - C) 둘 다 값을 전달하는 역할
   - D) 둘 다 스트림을 종료하는 역할

3. **AsyncStream에서 에러를 처리하는 방법은?**
   - A) AsyncStream은 에러를 처리할 수 없음
   - B) AsyncThrowingStream을 사용해야 함
   - C) try-catch 블록만 사용
   - D) 옵셔널 값으로 처리

<details>
<summary>정답 보기</summary>

1. B) AsyncThrowingStream은 에러를 던질 수 있음
2. A) yield는 값 전달, finish는 스트림 종료
3. B) AsyncThrowingStream을 사용해야 함

</details>

---

## 💡 연습문제

**문제**: 사용자 입력을 받아서 AsyncStream으로 전달하는 간단한 채팅 시뮬레이터를 만들어보세요.

**요구사항**:
- 미리 정의된 메시지 배열에서 랜덤하게 선택
- 1-3초 사이의 랜덤한 간격으로 메시지 전송
- 총 10개의 메시지 전송 후 종료

<details>
<summary>해답 보기</summary>

```swift
struct ChatMessage {
    let username: String
    let content: String
    let timestamp: Date
}

func createChatSimulator() -> AsyncStream<ChatMessage> {
    AsyncStream { continuation in
        Task {
            let users = ["Alice", "Bob", "Charlie", "Diana"]
            let messages = [
                "안녕하세요!",
                "오늘 날씨가 좋네요",
                "Swift 공부하고 있어요",
                "AsyncStream이 신기해요",
                "실시간 채팅 구현 중이에요",
                "좋은 하루 되세요!",
                "코딩하는 중...",
                "커피 한 잔 하실래요?",
                "내일 뭐 하세요?",
                "즐거운 하루였어요!"
            ]
            
            for i in 0..<10 {
                let user = users.randomElement() ?? "Unknown"
                let content = messages[i]
                
                let message = ChatMessage(
                    username: user,
                    content: content,
                    timestamp: Date()
                )
                
                continuation.yield(message)
                
                // 1-3초 랜덤 대기
                let delay = UInt64.random(in: 1_000_000_000...3_000_000_000)
                try? await Task.sleep(nanoseconds: delay)
            }
            
            continuation.finish()
        }
    }
}

// 사용
Task {
    let chatStream = createChatSimulator()
    
    for await message in chatStream {
        let timeFormatter = DateFormatter()
        timeFormatter.timeStyle = .medium
        
        print("[\(timeFormatter.string(from: message.timestamp))] \(message.username): \(message.content)")
    }
    
    print("채팅 시뮬레이션 종료")
}
```

</details>

---

## 🎯 오늘의 핵심 포인트

1. **AsyncStream**은 클로저 기반의 간단한 비동기 스트림
2. **Continuation**을 통해 외부에서 값을 주입
3. **AsyncThrowingStream**으로 에러 처리 가능
4. **yield/finish** 메서드로 스트림 제어

---

## 📝 다음 학습 미리보기

**Day 3**: AsyncSequence 변환과 조작 - map, filter, reduce 등의 연산자를 활용한 데이터 변환 방법을 학습합니다.

**준비사항**: 오늘의 AsyncStream 개념을 실습해보고, continuation의 역할을 명확히 이해하세요.