# Day 7: 1주차 총정리 및 실전 프로젝트
**학습 목표**: 지금까지 학습한 내용을 활용한 실전 프로젝트 구현

---

## 📚 1주차 학습 내용 복습

### 지금까지 배운 핵심 개념들

1. **Day 1**: AsyncSequence 기본 개념과 for-await-in 루프
2. **Day 2**: AsyncStream과 continuation 활용법
3. **Day 3**: map, filter, reduce 등의 변환 연산자
4. **Day 4**: 여러 AsyncSequence 병합과 결합
5. **Day 5**: 커스텀 AsyncIteratorProtocol 구현
6. **Day 6**: 에러 핸들링과 취소 메커니즘

---

## 🚀 실전 프로젝트: 실시간 주식 데이터 스트림 시뮬레이터

이제 배운 모든 기술을 활용하여 실제 금융 시스템에서 사용할 수 있는 수준의 실시간 주식 데이터 처리 시스템을 구현해보겠습니다.

### 프로젝트 요구사항

- 다양한 주식 종목의 실시간 가격 데이터 생성
- 가격 변동 알림 시스템
- 기술적 지표 계산 (이동평균, 변동성 등)
- 포트폴리오 가치 실시간 추적
- 에러 처리 및 회복 메커니즘
- 성능 모니터링 및 통계

### 1. 데이터 모델 정의

```swift
import Foundation

// 주식 가격 데이터
struct StockPrice {
    let symbol: String
    let price: Double
    let volume: Int
    let timestamp: Date
    let change: Double
    let changePercent: Double
    
    init(symbol: String, price: Double, volume: Int, previousPrice: Double? = nil) {
        self.symbol = symbol
        self.price = price
        self.volume = volume
        self.timestamp = Date()
        
        if let previousPrice = previousPrice {
            self.change = price - previousPrice
            self.changePercent = (change / previousPrice) * 100
        } else {
            self.change = 0
            self.changePercent = 0
        }
    }
}

// 기술적 지표
struct TechnicalIndicators {
    let symbol: String
    let sma5: Double?    // 5일 단순이동평균
    let sma20: Double?   // 20일 단순이동평균
    let volatility: Double
    let rsi: Double?     // Relative Strength Index
    let timestamp: Date
}

// 포트폴리오 항목
struct PortfolioItem {
    let symbol: String
    let shares: Int
    let averageCost: Double
    
    func currentValue(at price: Double) -> Double {
        return Double(shares) * price
    }
    
    func profit(at price: Double) -> Double {
        return currentValue(at: price) - (Double(shares) * averageCost)
    }
    
    func profitPercent(at price: Double) -> Double {
        let cost = Double(shares) * averageCost
        return ((currentValue(at: price) - cost) / cost) * 100
    }
}

// 알림 타입
enum AlertType {
    case priceTarget(target: Double, direction: AlertDirection)
    case volatilityHigh(threshold: Double)
    case volumeSpike(multiplier: Double)
    case profitLoss(percent: Double, direction: AlertDirection)
    
    enum AlertDirection {
        case above, below
    }
}

struct PriceAlert {
    let type: AlertType
    let symbol: String
    let currentPrice: Double
    let message: String
    let timestamp: Date
}
```

### 2. 주식 데이터 생성기

```swift
// 주식 데이터 생성기
class StockDataGenerator {
    private let symbols = ["AAPL", "GOOGL", "MSFT", "TSLA", "AMZN", "NFLX", "META", "NVDA"]
    private var currentPrices: [String: Double] = [:]
    private var priceHistory: [String: [Double]] = [:]
    private let maxHistorySize = 100
    
    init() {
        // 초기 가격 설정
        currentPrices = [
            "AAPL": 150.0,
            "GOOGL": 2500.0,
            "MSFT": 300.0,
            "TSLA": 800.0,
            "AMZN": 3200.0,
            "NFLX": 400.0,
            "META": 200.0,
            "NVDA": 500.0
        ]
        
        // 가격 히스토리 초기화
        for symbol in symbols {
            priceHistory[symbol] = [currentPrices[symbol]!]
        }
    }
    
    func createStockPriceStream() -> AsyncThrowingStream<StockPrice, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    while !Task.isCancelled {
                        let symbol = symbols.randomElement()!
                        let currentPrice = currentPrices[symbol]!
                        
                        // 가격 변동 시뮬레이션 (-3% ~ +3%)
                        let changePercent = Double.random(in: -0.03...0.03)
                        let change = currentPrice * changePercent
                        let newPrice = max(1.0, currentPrice + change)
                        
                        // 거래량 시뮬레이션
                        let volume = Int.random(in: 1000...100000)
                        
                        // 가격 업데이트
                        currentPrices[symbol] = newPrice
                        priceHistory[symbol]?.append(newPrice)
                        
                        // 히스토리 크기 제한
                        if priceHistory[symbol]!.count > maxHistorySize {
                            priceHistory[symbol]?.removeFirst()
                        }
                        
                        let stockPrice = StockPrice(
                            symbol: symbol,
                            price: newPrice,
                            volume: volume,
                            previousPrice: currentPrice
                        )
                        
                        continuation.yield(stockPrice)
                        
                        // 5% 확률로 네트워크 오류 시뮬레이션
                        if Double.random(in: 0...1) < 0.05 {
                            throw NetworkError.connectionFailed
                        }
                        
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
    
    func getPriceHistory(for symbol: String) -> [Double] {
        return priceHistory[symbol] ?? []
    }
}

enum NetworkError: Error, LocalizedError {
    case connectionFailed
    case dataCorrupted
    case timeout
    
    var errorDescription: String? {
        switch self {
        case .connectionFailed:
            return "네트워크 연결 실패"
        case .dataCorrupted:
            return "데이터 손상"
        case .timeout:
            return "연결 시간 초과"
        }
    }
}
```

### 3. 기술적 지표 계산기

```swift
// 기술적 지표 계산기
class TechnicalIndicatorCalculator {
    private let dataGenerator: StockDataGenerator
    
    init(dataGenerator: StockDataGenerator) {
        self.dataGenerator = dataGenerator
    }
    
    func createIndicatorStream(for symbol: String) -> AsyncStream<TechnicalIndicators> {
        AsyncStream { continuation in
            Task {
                while !Task.isCancelled {
                    let history = dataGenerator.getPriceHistory(for: symbol)
                    
                    if history.count >= 5 {
                        let indicators = TechnicalIndicators(
                            symbol: symbol,
                            sma5: calculateSMA(prices: history, period: 5),
                            sma20: calculateSMA(prices: history, period: 20),
                            volatility: calculateVolatility(prices: history),
                            rsi: calculateRSI(prices: history),
                            timestamp: Date()
                        )
                        
                        continuation.yield(indicators)
                    }
                    
                    try? await Task.sleep(nanoseconds: 5_000_000_000) // 5초마다
                }
                
                continuation.finish()
            }
        }
    }
    
    private func calculateSMA(prices: [Double], period: Int) -> Double? {
        guard prices.count >= period else { return nil }
        
        let recentPrices = Array(prices.suffix(period))
        return recentPrices.reduce(0, +) / Double(period)
    }
    
    private func calculateVolatility(prices: [Double]) -> Double {
        guard prices.count >= 2 else { return 0 }
        
        let returns = zip(prices, prices.dropFirst()).map { current, previous in
            (current - previous) / previous
        }
        
        let meanReturn = returns.reduce(0, +) / Double(returns.count)
        let variance = returns.map { pow($0 - meanReturn, 2) }.reduce(0, +) / Double(returns.count)
        
        return sqrt(variance) * 100 // 백분율로 표시
    }
    
    private func calculateRSI(prices: [Double]) -> Double? {
        guard prices.count >= 14 else { return nil }
        
        let recentPrices = Array(prices.suffix(14))
        var gains = [Double]()
        var losses = [Double]()
        
        for i in 1..<recentPrices.count {
            let change = recentPrices[i] - recentPrices[i-1]
            if change > 0 {
                gains.append(change)
                losses.append(0)
            } else {
                gains.append(0)
                losses.append(-change)
            }
        }
        
        let avgGain = gains.reduce(0, +) / Double(gains.count)
        let avgLoss = losses.reduce(0, +) / Double(losses.count)
        
        guard avgLoss > 0 else { return 100 }
        
        let rs = avgGain / avgLoss
        return 100 - (100 / (1 + rs))
    }
}
```

### 4. 알림 시스템

```swift
// 알림 시스템
class AlertSystem {
    private var alerts: [String: [AlertType]] = [:]
    private var portfolioItems: [String: PortfolioItem] = [:]
    
    func setAlert(for symbol: String, alert: AlertType) {
        if alerts[symbol] == nil {
            alerts[symbol] = []
        }
        alerts[symbol]?.append(alert)
        print("🔔 \(symbol) 알림 설정: \(describeAlert(alert))")
    }
    
    func setPortfolio(items: [PortfolioItem]) {
        for item in items {
            portfolioItems[item.symbol] = item
        }
        print("💼 포트폴리오 설정 완료: \(items.count)개 종목")
    }
    
    func createAlertStream(from priceStream: AsyncThrowingStream<StockPrice, Error>) 
    -> AsyncStream<PriceAlert> {
        AsyncStream { continuation in
            Task {
                do {
                    for try await stockPrice in priceStream {
                        let triggeredAlerts = checkAlerts(for: stockPrice)
                        
                        for alert in triggeredAlerts {
                            continuation.yield(alert)
                        }
                    }
                    continuation.finish()
                } catch {
                    print("❌ 알림 시스템 에러: \(error)")
                    continuation.finish()
                }
            }
        }
    }
    
    private func checkAlerts(for stockPrice: StockPrice) -> [PriceAlert] {
        var triggeredAlerts: [PriceAlert] = []
        
        guard let symbolAlerts = alerts[stockPrice.symbol] else { return [] }
        
        for alertType in symbolAlerts {
            if let alert = checkAlert(type: alertType, stockPrice: stockPrice) {
                triggeredAlerts.append(alert)
            }
        }
        
        // 포트폴리오 손익 알림
        if let portfolioItem = portfolioItems[stockPrice.symbol] {
            let profitPercent = portfolioItem.profitPercent(at: stockPrice.price)
            
            if abs(profitPercent) >= 5.0 { // 5% 이상 손익
                let message = "💰 \(stockPrice.symbol) 포트폴리오 \(profitPercent > 0 ? "수익" : "손실"): \(String(format: "%.2f", abs(profitPercent)))%"
                
                let alert = PriceAlert(
                    type: .profitLoss(percent: abs(profitPercent), direction: profitPercent > 0 ? .above : .below),
                    symbol: stockPrice.symbol,
                    currentPrice: stockPrice.price,
                    message: message,
                    timestamp: Date()
                )
                
                triggeredAlerts.append(alert)
            }
        }
        
        return triggeredAlerts
    }
    
    private func checkAlert(type: AlertType, stockPrice: StockPrice) -> PriceAlert? {
        switch type {
        case .priceTarget(let target, let direction):
            let condition = direction == .above ? stockPrice.price >= target : stockPrice.price <= target
            if condition {
                let message = "🎯 \(stockPrice.symbol) 목표가 \(direction == .above ? "돌파" : "하회"): $\(String(format: "%.2f", stockPrice.price))"
                return PriceAlert(type: type, symbol: stockPrice.symbol, currentPrice: stockPrice.price, message: message, timestamp: Date())
            }
            
        case .volatilityHigh(let threshold):
            if abs(stockPrice.changePercent) >= threshold {
                let message = "📊 \(stockPrice.symbol) 높은 변동성: \(stockPrice.changePercent > 0 ? "+" : "")\(String(format: "%.2f", stockPrice.changePercent))%"
                return PriceAlert(type: type, symbol: stockPrice.symbol, currentPrice: stockPrice.price, message: message, timestamp: Date())
            }
            
        case .volumeSpike(let multiplier):
            let avgVolume = 50000 // 시뮬레이션된 평균 거래량
            if Double(stockPrice.volume) >= Double(avgVolume) * multiplier {
                let message = "📈 \(stockPrice.symbol) 거래량 급증: \(stockPrice.volume) (평균 대비 \(String(format: "%.1f", Double(stockPrice.volume)/Double(avgVolume)))배)"
                return PriceAlert(type: type, symbol: stockPrice.symbol, currentPrice: stockPrice.price, message: message, timestamp: Date())
            }
            
        default:
            break
        }
        
        return nil
    }
    
    private func describeAlert(_ alert: AlertType) -> String {
        switch alert {
        case .priceTarget(let target, let direction):
            return "목표가 \(direction == .above ? "돌파" : "하회") $\(target)"
        case .volatilityHigh(let threshold):
            return "변동성 \(threshold)% 이상"
        case .volumeSpike(let multiplier):
            return "거래량 \(multiplier)배 이상"
        case .profitLoss(let percent, let direction):
            return "\(direction == .above ? "수익" : "손실") \(percent)% 이상"
        }
    }
}
```

### 5. 포트폴리오 관리자

```swift
// 포트폴리오 관리자
class PortfolioManager {
    private var portfolio: [String: PortfolioItem] = [:]
    private var totalValue: Double = 0
    private var totalCost: Double = 0
    
    init(items: [PortfolioItem]) {
        for item in items {
            portfolio[item.symbol] = item
            totalCost += Double(item.shares) * item.averageCost
        }
    }
    
    func createPortfolioValueStream(from priceStream: AsyncThrowingStream<StockPrice, Error>) 
    -> AsyncStream<PortfolioSummary> {
        AsyncStream { continuation in
            Task {
                var currentPrices: [String: Double] = [:]
                
                do {
                    for try await stockPrice in priceStream {
                        currentPrices[stockPrice.symbol] = stockPrice.price
                        
                        // 포트폴리오 전체 가치 계산
                        let summary = calculatePortfolioSummary(currentPrices: currentPrices)
                        continuation.yield(summary)
                    }
                    continuation.finish()
                } catch {
                    print("❌ 포트폴리오 관리자 에러: \(error)")
                    continuation.finish()
                }
            }
        }
    }
    
    private func calculatePortfolioSummary(currentPrices: [String: Double]) -> PortfolioSummary {
        var totalCurrentValue: Double = 0
        var itemSummaries: [PortfolioItemSummary] = []
        
        for (symbol, item) in portfolio {
            if let currentPrice = currentPrices[symbol] {
                let currentValue = item.currentValue(at: currentPrice)
                let profit = item.profit(at: currentPrice)
                let profitPercent = item.profitPercent(at: currentPrice)
                
                totalCurrentValue += currentValue
                
                let itemSummary = PortfolioItemSummary(
                    symbol: symbol,
                    shares: item.shares,
                    currentPrice: currentPrice,
                    currentValue: currentValue,
                    profit: profit,
                    profitPercent: profitPercent
                )
                
                itemSummaries.append(itemSummary)
            }
        }
        
        let totalProfit = totalCurrentValue - totalCost
        let totalProfitPercent = (totalProfit / totalCost) * 100
        
        return PortfolioSummary(
            totalValue: totalCurrentValue,
            totalCost: totalCost,
            totalProfit: totalProfit,
            totalProfitPercent: totalProfitPercent,
            items: itemSummaries,
            timestamp: Date()
        )
    }
}

struct PortfolioSummary {
    let totalValue: Double
    let totalCost: Double
    let totalProfit: Double
    let totalProfitPercent: Double
    let items: [PortfolioItemSummary]
    let timestamp: Date
}

struct PortfolioItemSummary {
    let symbol: String
    let shares: Int
    let currentPrice: Double
    let currentValue: Double
    let profit: Double
    let profitPercent: Double
}
```

### 6. 메인 시스템 통합

```swift
// 메인 시스템
class StockTradingSystem {
    private let dataGenerator = StockDataGenerator()
    private let alertSystem = AlertSystem()
    private var portfolioManager: PortfolioManager?
    private var indicatorCalculator: TechnicalIndicatorCalculator?
    
    private var monitoringTask: Task<Void, Never>?
    private var statistics = TradingStatistics()
    
    init() {
        indicatorCalculator = TechnicalIndicatorCalculator(dataGenerator: dataGenerator)
    }
    
    func setupPortfolio() {
        let portfolioItems = [
            PortfolioItem(symbol: "AAPL", shares: 100, averageCost: 145.0),
            PortfolioItem(symbol: "GOOGL", shares: 10, averageCost: 2400.0),
            PortfolioItem(symbol: "TSLA", shares: 50, averageCost: 750.0),
            PortfolioItem(symbol: "MSFT", shares: 80, averageCost: 290.0)
        ]
        
        portfolioManager = PortfolioManager(items: portfolioItems)
        alertSystem.setPortfolio(items: portfolioItems)
    }
    
    func setupAlerts() {
        // 가격 목표 알림
        alertSystem.setAlert(for: "AAPL", alert: .priceTarget(target: 160.0, direction: .above))
        alertSystem.setAlert(for: "TSLA", alert: .priceTarget(target: 750.0, direction: .below))
        
        // 변동성 알림
        alertSystem.setAlert(for: "AAPL", alert: .volatilityHigh(threshold: 2.0))
        alertSystem.setAlert(for: "GOOGL", alert: .volatilityHigh(threshold: 1.5))
        
        // 거래량 알림
        alertSystem.setAlert(for: "NVDA", alert: .volumeSpike(multiplier: 3.0))
    }
    
    func startMonitoring() {
        monitoringTask = Task {
            await withTaskGroup(of: Void.self) { group in
                
                // 주가 모니터링
                group.addTask { [weak self] in
                    await self?.monitorStockPrices()
                }
                
                // 알림 시스템 모니터링
                group.addTask { [weak self] in
                    await self?.monitorAlerts()
                }
                
                // 포트폴리오 모니터링
                group.addTask { [weak self] in
                    await self?.monitorPortfolio()
                }
                
                // 기술적 지표 모니터링
                group.addTask { [weak self] in
                    await self?.monitorTechnicalIndicators()
                }
                
                // 통계 출력
                group.addTask { [weak self] in
                    await self?.printPeriodicStatistics()
                }
            }
        }
    }
    
    func stopMonitoring() {
        monitoringTask?.cancel()
        monitoringTask = nil
        print("\n📊 최종 통계:")
        statistics.printFinalReport()
    }
    
    private func monitorStockPrices() async {
        var retryCount = 0
        let maxRetries = 3
        
        while retryCount < maxRetries {
            do {
                let priceStream = dataGenerator.createStockPriceStream()
                
                for try await stockPrice in priceStream {
                    statistics.recordPrice(stockPrice)
                    
                    let changeDirection = stockPrice.change >= 0 ? "📈" : "📉"
                    let changeColor = stockPrice.change >= 0 ? "" : ""
                    
                    print("\(changeDirection) \(stockPrice.symbol): $\(String(format: "%.2f", stockPrice.price)) (\(stockPrice.change >= 0 ? "+" : "")\(String(format: "%.2f", stockPrice.changePercent))%) Vol: \(stockPrice.volume)")
                }
                
                break // 정상 완료 시 루프 탈출
                
            } catch {
                retryCount += 1
                statistics.recordError(error)
                
                print("❌ 주가 스트림 에러 (\(retryCount)/\(maxRetries)): \(error.localizedDescription)")
                
                if retryCount < maxRetries {
                    print("🔄 \(retryCount + 1)초 후 재연결...")
                    try? await Task.sleep(nanoseconds: UInt64(retryCount) * 1_000_000_000)
                }
            }
        }
    }
    
    private func monitorAlerts() async {
        let priceStream = dataGenerator.createStockPriceStream()
        let alertStream = alertSystem.createAlertStream(from: priceStream)
        
        for await alert in alertStream {
            statistics.recordAlert()
            print("🚨 알림: \(alert.message)")
        }
    }
    
    private func monitorPortfolio() async {
        guard let portfolioManager = portfolioManager else { return }
        
        let priceStream = dataGenerator.createStockPriceStream()
        let portfolioStream = portfolioManager.createPortfolioValueStream(from: priceStream)
        
        for await summary in portfolioStream {
            statistics.recordPortfolioValue(summary.totalValue)
            
            if statistics.getProcessedCount() % 50 == 0 { // 50개 가격 업데이트마다
                print("\n💼 포트폴리오 현황:")
                print("   총 가치: $\(String(format: "%.2f", summary.totalValue))")
                print("   손익: $\(String(format: "%.2f", summary.totalProfit)) (\(summary.totalProfit >= 0 ? "+" : "")\(String(format: "%.2f", summary.totalProfitPercent))%)")
                print("---")
            }
        }
    }
    
    private func monitorTechnicalIndicators() async {
        guard let calculator = indicatorCalculator else { return }
        
        let symbols = ["AAPL", "GOOGL", "TSLA"]
        
        await withTaskGroup(of: Void.self) { group in
            for symbol in symbols {
                group.addTask {
                    let indicatorStream = calculator.createIndicatorStream(for: symbol)
                    
                    for await indicators in indicatorStream {
                        if let sma5 = indicators.sma5, let sma20 = indicators.sma20 {
                            let trend = sma5 > sma20 ? "상승" : "하락"
                            let trendEmoji = sma5 > sma20 ? "⬆️" : "⬇️"
                            
                            print("📊 \(indicators.symbol) 기술적 지표:")
                            print("   SMA5: $\(String(format: "%.2f", sma5)), SMA20: $\(String(format: "%.2f", sma20))")
                            print("   추세: \(trendEmoji) \(trend), 변동성: \(String(format: "%.2f", indicators.volatility))%")
                            
                            if let rsi = indicators.rsi {
                                let rsiStatus = rsi > 70 ? "과매수" : rsi < 30 ? "과매도" : "중립"
                                print("   RSI: \(String(format: "%.1f", rsi)) (\(rsiStatus))")
                            }
                            print("---")
                        }
                    }
                }
            }
        }
    }
    
    private func printPeriodicStatistics() async {
        while !Task.isCancelled {
            try? await Task.sleep(nanoseconds: 30_000_000_000) // 30초마다
            
            print("\n" + "=" * 50)
            statistics.printCurrentStatistics()
            print("=" * 50 + "\n")
        }
    }
}

// 통계 클래스
class TradingStatistics {
    private var processedPrices = 0
    private var alertsTriggered = 0
    private var errorsEncountered = 0
    private var portfolioValues: [Double] = []
    private let startTime = Date()
    
    func recordPrice(_ stockPrice: StockPrice) {
        processedPrices += 1
    }
    
    func recordAlert() {
        alertsTriggered += 1
    }
    
    func recordError(_ error: Error) {
        errorsEncountered += 1
    }
    
    func recordPortfolioValue(_ value: Double) {
        portfolioValues.append(value)
    }
    
    func getProcessedCount() -> Int {
        return processedPrices
    }
    
    func printCurrentStatistics() {
        let runtime = Date().timeIntervalSince(startTime)
        let pricesPerSecond = Double(processedPrices) / runtime
        
        print("📈 실시간 통계 (실행 시간: \(String(format: "%.0f", runtime))초)")
        print("처리된 가격 데이터: \(processedPrices)개 (\(String(format: "%.1f", pricesPerSecond))개/초)")
        print("발생한 알림: \(alertsTriggered)개")
        print("에러 발생: \(errorsEncountered)회")
        
        if let latestValue = portfolioValues.last, let firstValue = portfolioValues.first {
            let valueChange = latestValue - firstValue
            let valueChangePercent = (valueChange / firstValue) * 100
            print("포트폴리오 변화: $\(String(format: "%.2f", valueChange)) (\(valueChange >= 0 ? "+" : "")\(String(format: "%.2f", valueChangePercent))%)")
        }
    }
    
    func printFinalReport() {
        let runtime = Date().timeIntervalSince(startTime)
        
        print("=" * 60)
        print("🏁 최종 리포트")
        print("=" * 60)
        print("총 실행 시간: \(String(format: "%.2f", runtime))초")
        print("처리된 가격 데이터: \(processedPrices)개")
        print("발생한 알림: \(alertsTriggered)개") 
        print("에러 발생: \(errorsEncountered)회")
        
        if portfolioValues.count >= 2 {
            let firstValue = portfolioValues.first!
            let lastValue = portfolioValues.last!
            let maxValue = portfolioValues.max()!
            let minValue = portfolioValues.min()!
            
            print("\n💼 포트폴리오 분석:")
            print("시작 가치: $\(String(format: "%.2f", firstValue))")
            print("최종 가치: $\(String(format: "%.2f", lastValue))")
            print("최고 가치: $\(String(format: "%.2f", maxValue))")
            print("최저 가치: $\(String(format: "%.2f", minValue))")
            
            let totalReturn = ((lastValue - firstValue) / firstValue) * 100
            print("총 수익률: \(totalReturn >= 0 ? "+" : "")\(String(format: "%.2f", totalReturn))%")
        }
        
        print("=" * 60)
    }
}
```

### 7. 시스템 실행

```swift
// 시스템 실행 코드
Task {
    let tradingSystem = StockTradingSystem()
    
    print("🚀 실시간 주식 거래 시스템 시작")
    print("=" * 50)
    
    // 포트폴리오 설정
    tradingSystem.setupPortfolio()
    
    // 알림 설정
    tradingSystem.setupAlerts()
    
    // 모니터링 시작
    tradingSystem.startMonitoring()
    
    // 60초간 실행
    try? await Task.sleep(nanoseconds: 60_000_000_000)
    
    print("\n🛑 시스템 종료 중...")
    tradingSystem.stopMonitoring()
}
```

---

## 🤔 1주차 총정리 퀴즈

1. **이번 주에 학습한 AsyncSequence의 핵심 개념 5가지는?**
   
2. **AsyncStream과 Custom AsyncSequence 구현의 장단점은?**

3. **에러 핸들링에서 가장 중요한 패턴은?**

4. **백프레셔(backpressure) 문제를 해결하는 방법은?**

5. **여러 AsyncSequence를 병합할 때 주의해야 할 점은?**

<details>
<summary>정답 보기</summary>

1. **AsyncSequence 핵심 개념**:
   - for-await-in 비동기 순회
   - AsyncStream의 continuation 활용
   - map, filter 등 변환 연산자
   - 에러 처리와 취소 메커니즘
   - 여러 스트림 병합과 결합

2. **AsyncStream vs Custom AsyncSequence**:
   - AsyncStream: 구현이 간단, 빠른 프로토타이핑에 적합
   - Custom AsyncSequence: 세밀한 제어 가능, 복잡한 로직에 적합

3. **에러 핸들링 패턴**:
   - 에러 심각도별 분류와 대응 전략
   - 재시도 로직과 백오프
   - Task.checkCancellation()을 통한 협조적 취소

4. **백프레셔 해결**:
   - 버퍼 크기 제한
   - 생산자 속도 조절
   - Actor를 활용한 스레드 안전한 상태 관리

5. **스트림 병합 주의사항**:
   - Element 타입 일치 필요
   - TaskGroup 활용한 동시 대기
   - 각 스트림의 종료 처리

</details>

---

## 🎯 1주차 핵심 성취

✅ AsyncSequence 기본 개념 완전 이해  
✅ AsyncStream 활용한 실시간 데이터 처리  
✅ 변환 연산자로 데이터 가공  
✅ 여러 스트림 병합과 결합  
✅ 커스텀 AsyncIterator 구현  
✅ 견고한 에러 처리와 취소 메커니즘  
✅ 실전 프로젝트로 통합 활용 능력 습득  

---

## 📝 2주차 미리보기

**2주차 학습 내용**:
- **Day 8**: SwiftUI와 AsyncSequence 통합
- **Day 9**: 네트워킹과 AsyncSequence
- **Day 10**: 병렬 처리와 성능 최적화
- **Day 11**: 고급 패턴과 아키텍처
- **Day 12**: 테스팅과 디버깅
- **Day 13**: 실제 프로덕션 사례 구현
- **Day 14**: 최종 프로젝트와 마스터 완성

**준비사항**: 
- 1주차 내용을 충분히 복습하고 실전 프로젝트를 완주하세요
- SwiftUI 기본 개념을 미리 학습하면 도움됩니다
- 네트워킹 기초 (URLSession) 개념을 정리하세요

**축하합니다! 🎉** 1주차를 성공적으로 완료했습니다. 이제 AsyncSequence의 기초를 탄탄히 다졌으니, 2주차에서는 더욱 고급 기능과 실전 활용을 학습해보겠습니다!