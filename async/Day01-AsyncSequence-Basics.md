# Day 1: AsyncSequence 기초 개념
**학습 목표**: AsyncSequence의 기본 개념과 for-await-in 루프 이해

---

## 📚 오늘의 학습 내용

### 1. AsyncSequence란 무엇인가?

AsyncSequence는 시간에 따라 비동기적으로 값들을 생성하는 시퀀스입니다. 일반적인 Sequence와 달리, 각 요소가 비동기적으로 생성되어 네트워크 요청, 파일 스트림, 실시간 데이터 등을 처리하기에 적합합니다.

### 2. 기본 사용법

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

### 3. for-await-in 루프의 특징

- **비동기 순회**: 각 요소를 기다리면서 순차적으로 처리
- **자동 대기**: 다음 요소가 준비될 때까지 자동으로 대기
- **협조적 취소**: Task 취소 시 자동으로 루프 종료

### 4. 실습 예제: 비동기 타이머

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

### 5. AsyncSequence vs Sequence 비교

| 구분 | Sequence | AsyncSequence |
|------|----------|---------------|
| 요소 접근 | 동기적 | 비동기적 |
| 순회 방법 | for-in | for-await-in |
| 지연 시간 | 없음 | 있을 수 있음 |
| 취소 지원 | 없음 | Task 취소 지원 |
| 사용 사례 | 컬렉션 순회 | 스트림, 네트워크 등 |

---

## 🤔 퀴즈

1. **AsyncSequence와 일반 Sequence의 주요 차이점은 무엇인가요?**
   - A) 요소의 타입이 다름
   - B) 요소에 비동기적으로 접근함
   - C) 메모리 사용량이 다름
   - D) 성능이 다름

2. **for-await-in 루프가 일반 for-in 루프와 다른 점은?**
   - A) 문법이 완전히 다름
   - B) 각 요소를 비동기적으로 기다림
   - C) 더 빠른 실행 속도
   - D) 에러 처리 방식

3. **AsyncSequence를 구현하기 위해 필수적으로 구현해야 하는 메서드는?**
   - A) next()
   - B) makeAsyncIterator()
   - C) forEach()
   - D) map()

<details>
<summary>정답 보기</summary>

1. B) 요소에 비동기적으로 접근함
2. B) 각 요소를 비동기적으로 기다림  
3. B) makeAsyncIterator()

</details>

---

## 💡 연습문제

**문제**: 1-10까지의 숫자를 2초 간격으로 출력하는 AsyncSequence를 구현해보세요.

<details>
<summary>해답 보기</summary>

```swift
struct NumberSequence: AsyncSequence {
    typealias Element = Int
    
    let start: Int
    let end: Int
    let interval: TimeInterval
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(start: start, end: end, interval: interval)
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        let start: Int
        let end: Int
        let interval: TimeInterval
        private var current: Int
        
        init(start: Int, end: Int, interval: TimeInterval) {
            self.start = start
            self.end = end
            self.interval = interval
            self.current = start
        }
        
        mutating func next() async -> Int? {
            guard current <= end else { return nil }
            
            if current > start {
                try? await Task.sleep(nanoseconds: UInt64(interval * 1_000_000_000))
            }
            
            let result = current
            current += 1
            return result
        }
    }
}

// 사용
Task {
    let numbers = NumberSequence(start: 1, end: 10, interval: 2.0)
    for await number in numbers {
        print("숫자: \(number)")
    }
}
```

</details>

---

## 🎯 오늘의 핵심 포인트

1. **AsyncSequence**는 비동기적으로 요소를 생성하는 시퀀스
2. **for-await-in** 루프로 비동기 순회 가능
3. **makeAsyncIterator()** 메서드 구현이 핵심
4. **Task.sleep()**을 활용한 비동기 지연 처리

---

## 📝 다음 학습 미리보기

**Day 2**: AsyncStream 기초 - continuation을 활용한 간단한 스트림 생성 방법을 학습합니다.

**준비사항**: 오늘 학습한 AsyncSequence 개념을 충분히 이해하고, 실습 예제를 직접 실행해보세요.