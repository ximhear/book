# Day 3: AsyncSequence 변환과 조작
**학습 목표**: map, filter, reduce 등의 변환 연산자 활용

---

## 📚 오늘의 학습 내용

### 1. AsyncSequence 변환 연산자 개요

AsyncSequence는 일반 Sequence와 유사한 변환 연산자들을 제공합니다. 이들을 활용하면 스트림 데이터를 효율적으로 가공하고 처리할 수 있습니다.

### 2. map 연산자

각 요소를 다른 타입이나 값으로 변환합니다:

```swift
import Foundation

// 기본 map 사용법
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

### 3. filter 연산자

조건에 맞는 요소만 통과시킵니다:

```swift
// 짝수만 필터링
Task {
    let allNumbers = AsyncStream<Int> { continuation in
        Task {
            for i in 1...10 {
                continuation.yield(i)
                try? await Task.sleep(nanoseconds: 200_000_000)
            }
            continuation.finish()
        }
    }
    
    for await evenNumber in allNumbers.filter({ $0 % 2 == 0 }) {
        print("짝수: \(evenNumber)")
    }
}
```

### 4. compactMap 연산자

nil이 아닌 값들만 추출합니다:

```swift
// 문자열을 숫자로 변환 (실패 시 nil)
let stringNumbers = AsyncStream<String> { continuation in
    Task {
        let strings = ["1", "2", "abc", "4", "def", "6"]
        for str in strings {
            continuation.yield(str)
            try? await Task.sleep(nanoseconds: 300_000_000)
        }
        continuation.finish()
    }
}

Task {
    for await number in stringNumbers.compactMap({ Int($0) }) {
        print("변환된 숫자: \(number)")
    }
}
```

### 5. 고급 변환 예제: 날씨 데이터 처리

```swift
struct WeatherData {
    let temperature: Double
    let humidity: Double
    let location: String
    let timestamp: Date
}

struct ProcessedWeather {
    let temperatureF: Double
    let humidityLevel: String
    let location: String
    let isComfortable: Bool
}

let weatherStream = AsyncStream<WeatherData> { continuation in
    Task {
        let locations = ["서울", "부산", "대구", "인천", "광주"]
        
        for location in locations {
            let data = WeatherData(
                temperature: Double.random(in: 15...35),
                humidity: Double.random(in: 30...80),
                location: location,
                timestamp: Date()
            )
            continuation.yield(data)
            try? await Task.sleep(nanoseconds: 1_000_000_000)
        }
        continuation.finish()
    }
}

Task {
    // 복잡한 변환 파이프라인
    for await processedWeather in weatherStream
        .filter { $0.temperature > 20 } // 20도 이상만
        .map { weather -> ProcessedWeather in
            let tempF = weather.temperature * 9/5 + 32
            let humidityLevel = weather.humidity > 60 ? "높음" : "보통"
            let isComfortable = weather.temperature >= 22 && weather.temperature <= 26 && weather.humidity <= 65
            
            return ProcessedWeather(
                temperatureF: tempF,
                humidityLevel: humidityLevel,
                location: weather.location,
                isComfortable: isComfortable
            )
        } {
        
        print("📍 \(processedWeather.location)")
        print("   온도: \(String(format: "%.1f", processedWeather.temperatureF))°F")
        print("   습도: \(processedWeather.humidityLevel)")
        print("   쾌적도: \(processedWeather.isComfortable ? "쾌적" : "불쾌적")")
        print("---")
    }
}
```

### 6. reduce 연산자

모든 요소를 하나의 값으로 축약합니다:

```swift
// 합계 계산
Task {
    let numbers = AsyncStream<Int> { continuation in
        Task {
            for i in 1...10 {
                continuation.yield(i)
                try? await Task.sleep(nanoseconds: 100_000_000)
            }
            continuation.finish()
        }
    }
    
    let sum = await numbers.reduce(0) { partialResult, element in
        partialResult + element
    }
    
    print("총합: \(sum)")
}
```

### 7. 체이닝 연산자

여러 연산자를 연결하여 복잡한 변환을 수행합니다:

```swift
struct LogEntry {
    let level: String
    let message: String
    let timestamp: Date
}

let logStream = AsyncStream<LogEntry> { continuation in
    Task {
        let logs = [
            LogEntry(level: "INFO", message: "앱 시작됨", timestamp: Date()),
            LogEntry(level: "ERROR", message: "네트워크 연결 실패", timestamp: Date()),
            LogEntry(level: "DEBUG", message: "캐시 업데이트", timestamp: Date()),
            LogEntry(level: "ERROR", message: "데이터 파싱 오류", timestamp: Date()),
            LogEntry(level: "INFO", message: "사용자 로그인", timestamp: Date())
        ]
        
        for log in logs {
            continuation.yield(log)
            try? await Task.sleep(nanoseconds: 800_000_000)
        }
        continuation.finish()
    }
}

Task {
    // 에러 로그만 필터링하고 포맷팅
    for await errorMessage in logStream
        .filter { $0.level == "ERROR" }
        .map { log in
            let formatter = DateFormatter()
            formatter.timeStyle = .medium
            return "🚨 [\(formatter.string(from: log.timestamp))] \(log.message)"
        } {
        print(errorMessage)
    }
}
```

---

## 🤔 퀴즈

1. **AsyncSequence에서 사용할 수 있는 주요 변환 연산자들은?**
   - A) map, filter, reduce만 가능
   - B) map, filter, reduce, compactMap 등
   - C) 일반 Sequence와 완전히 다름
   - D) 변환 연산자를 지원하지 않음

2. **map과 compactMap의 차이점은?**
   - A) 완전히 다른 기능
   - B) compactMap은 nil 값을 제거함
   - C) map이 더 빠름
   - D) 차이가 없음

3. **filter 연산자의 동작 원리는?**
   - A) 모든 요소를 변환함
   - B) 조건에 맞는 요소만 통과시킴
   - C) 요소의 순서를 변경함
   - D) 요소의 개수를 늘림

<details>
<summary>정답 보기</summary>

1. B) map, filter, reduce, compactMap 등
2. B) compactMap은 nil 값을 제거함
3. B) 조건에 맞는 요소만 통과시킴

</details>

---

## 💡 연습문제

**문제**: 랜덤한 숫자 스트림에서 짝수만 필터링하고 10을 곱한 결과를 출력하는 코드를 작성하세요.

**요구사항**:
- 1부터 20까지의 랜덤한 숫자 10개 생성
- 짝수만 선택
- 선택된 숫자에 10을 곱함
- 0.5초 간격으로 출력

<details>
<summary>해답 보기</summary>

```swift
func createRandomNumberStream() -> AsyncStream<Int> {
    AsyncStream { continuation in
        Task {
            for _ in 1...10 {
                let randomNumber = Int.random(in: 1...20)
                continuation.yield(randomNumber)
                try? await Task.sleep(nanoseconds: 500_000_000)
            }
            continuation.finish()
        }
    }
}

Task {
    let randomStream = createRandomNumberStream()
    
    print("랜덤 숫자 스트림 처리 시작...")
    print("조건: 짝수만 선택하고 10을 곱함")
    print("---")
    
    for await result in randomStream
        .filter { number in
            let isEven = number % 2 == 0
            print("숫자 \(number): \(isEven ? "짝수 ✓" : "홀수 ✗")")
            return isEven
        }
        .map { $0 * 10 } {
        print("결과: \(result)")
        print("---")
    }
    
    print("스트림 처리 완료!")
}

// 실행 결과 예시:
// 랜덤 숫자 스트림 처리 시작...
// 조건: 짝수만 선택하고 10을 곱함
// ---
// 숫자 15: 홀수 ✗
// 숫자 8: 짝수 ✓
// 결과: 80
// ---
// 숫자 3: 홀수 ✗
// 숫자 12: 짝수 ✓
// 결과: 120
// ---
```

</details>

---

## 🔧 추가 실습: 실시간 주식 데이터 필터링

```swift
struct StockPrice {
    let symbol: String
    let price: Double
    let change: Double
    let volume: Int
}

func createStockPriceStream() -> AsyncStream<StockPrice> {
    AsyncStream { continuation in
        Task {
            let symbols = ["AAPL", "GOOGL", "MSFT", "TSLA", "AMZN"]
            
            for _ in 1...15 {
                let symbol = symbols.randomElement()!
                let basePrice = Double.random(in: 100...300)
                let change = Double.random(in: -10...10)
                let volume = Int.random(in: 1000...10000)
                
                let stock = StockPrice(
                    symbol: symbol,
                    price: basePrice,
                    change: change,
                    volume: volume
                )
                
                continuation.yield(stock)
                try? await Task.sleep(nanoseconds: 1_000_000_000)
            }
            continuation.finish()
        }
    }
}

// 사용 예제
Task {
    let stockStream = createStockPriceStream()
    
    print("📈 주식 알림 시스템 (상승률 5% 이상, 거래량 5000 이상)")
    print("=" * 50)
    
    for await alert in stockStream
        .filter { stock in
            let changePercent = (stock.change / stock.price) * 100
            return changePercent >= 5.0 && stock.volume >= 5000
        }
        .map { stock -> String in
            let changePercent = (stock.change / stock.price) * 100
            return "🚨 \(stock.symbol): $\(String(format: "%.2f", stock.price)) (+\(String(format: "%.2f", changePercent))%) 거래량: \(stock.volume)"
        } {
        print(alert)
    }
    
    print("=" * 50)
    print("모니터링 종료")
}
```

---

## 🎯 오늘의 핵심 포인트

1. **map**: 각 요소를 다른 값으로 변환
2. **filter**: 조건에 맞는 요소만 선택
3. **compactMap**: nil을 제거하며 변환
4. **reduce**: 모든 요소를 하나의 값으로 축약
5. **체이닝**: 여러 연산자를 연결하여 복잡한 변환 가능

---

## 📝 다음 학습 미리보기

**Day 4**: 병합과 결합 연산 - 여러 AsyncSequence를 결합하고 병합하는 고급 기법을 학습합니다.

**준비사항**: 오늘의 변환 연산자들을 충분히 실습하고, 체이닝 패턴에 익숙해지세요.