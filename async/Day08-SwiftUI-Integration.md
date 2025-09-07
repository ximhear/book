# Day 8: SwiftUI와 AsyncSequence 통합
**학습 목표**: SwiftUI에서 AsyncSequence를 활용한 반응형 UI 구현

---

## 📚 오늘의 학습 내용

### 1. SwiftUI에서 AsyncSequence 활용 개요

SwiftUI와 AsyncSequence를 결합하면 실시간 데이터를 UI에 자동으로 반영할 수 있는 강력한 반응형 애플리케이션을 만들 수 있습니다.

### 2. 기본 패턴: @StateObject와 ObservableObject

```swift
import SwiftUI
import Foundation

// 실시간 데이터 모델
struct WeatherData {
    let temperature: Double
    let humidity: Double
    let location: String
    let timestamp: Date
    
    static let sample = WeatherData(
        temperature: 23.5,
        humidity: 65.0,
        location: "서울",
        timestamp: Date()
    )
}

// ViewModel에서 AsyncSequence 활용
@MainActor
class WeatherViewModel: ObservableObject {
    @Published var currentWeather: WeatherData?
    @Published var weatherHistory: [WeatherData] = []
    @Published var isLoading = false
    @Published var errorMessage: String?
    
    private var weatherTask: Task<Void, Never>?
    
    func startWeatherUpdates() {
        weatherTask = Task { [weak self] in
            guard let self = self else { return }
            
            self.isLoading = true
            self.errorMessage = nil
            
            do {
                let weatherStream = self.createWeatherStream()
                
                for try await weather in weatherStream {
                    self.currentWeather = weather
                    self.weatherHistory.append(weather)
                    
                    // 최대 50개까지만 보관 (메모리 관리)
                    if self.weatherHistory.count > 50 {
                        self.weatherHistory.removeFirst()
                    }
                }
            } catch {
                self.errorMessage = error.localizedDescription
            }
            
            self.isLoading = false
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
                let locations = ["서울", "부산", "대구", "인천", "광주"]
                
                while !Task.isCancelled {
                    do {
                        // 실제로는 네트워크 API 호출
                        let weather = WeatherData(
                            temperature: Double.random(in: -10...40),
                            humidity: Double.random(in: 0...100),
                            location: locations.randomElement() ?? "서울",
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
                // 로딩 상태
                if viewModel.isLoading {
                    HStack {
                        ProgressView()
                        Text("날씨 데이터 로딩 중...")
                    }
                    .padding()
                }
                
                // 현재 날씨
                if let weather = viewModel.currentWeather {
                    CurrentWeatherCard(weather: weather)
                }
                
                // 에러 메시지
                if let error = viewModel.errorMessage {
                    Text("오류: \(error)")
                        .foregroundColor(.red)
                        .padding()
                }
                
                // 날씨 히스토리
                List(viewModel.weatherHistory, id: \.timestamp) { weather in
                    WeatherHistoryRow(weather: weather)
                }
                
                Spacer()
                
                // 제어 버튼
                HStack(spacing: 20) {
                    Button("시작") {
                        viewModel.startWeatherUpdates()
                    }
                    .disabled(viewModel.isLoading)
                    .buttonStyle(.bordered)
                    
                    Button("중지") {
                        viewModel.stopWeatherUpdates()
                    }
                    .disabled(!viewModel.isLoading)
                    .buttonStyle(.bordered)
                }
                .padding()
            }
            .navigationTitle("실시간 날씨")
        }
        .onDisappear {
            viewModel.stopWeatherUpdates()
        }
    }
}

// 현재 날씨 카드
struct CurrentWeatherCard: View {
    let weather: WeatherData
    
    var body: some View {
        VStack(spacing: 12) {
            Text(weather.location)
                .font(.title2)
                .fontWeight(.semibold)
            
            Text("\(weather.temperature, specifier: "%.1f")°C")
                .font(.largeTitle)
                .fontWeight(.bold)
                .foregroundColor(temperatureColor)
            
            Text("습도: \(weather.humidity, specifier: "%.0f")%")
                .font(.subheadline)
                .foregroundColor(.secondary)
            
            Text(weather.timestamp, style: .time)
                .font(.caption)
                .foregroundColor(.secondary)
        }
        .padding()
        .frame(maxWidth: .infinity)
        .background(
            RoundedRectangle(cornerRadius: 12)
                .fill(Color.blue.opacity(0.1))
        )
        .padding(.horizontal)
    }
    
    private var temperatureColor: Color {
        switch weather.temperature {
        case ..<0:
            return .blue
        case 0..<10:
            return .cyan
        case 10..<25:
            return .green
        case 25..<35:
            return .orange
        default:
            return .red
        }
    }
}

// 날씨 히스토리 행
struct WeatherHistoryRow: View {
    let weather: WeatherData
    
    var body: some View {
        HStack {
            VStack(alignment: .leading, spacing: 4) {
                Text(weather.location)
                    .fontWeight(.medium)
                
                Text(weather.timestamp, style: .time)
                    .font(.caption)
                    .foregroundColor(.secondary)
            }
            
            Spacer()
            
            VStack(alignment: .trailing, spacing: 4) {
                Text("\(weather.temperature, specifier: "%.1f")°C")
                    .fontWeight(.semibold)
                
                Text("\(weather.humidity, specifier: "%.0f")%")
                    .font(.caption)
                    .foregroundColor(.secondary)
            }
        }
        .padding(.vertical, 4)
    }
}
```

### 3. Task와 .task 수정자 활용

```swift
// .task 수정자를 활용한 더 간단한 패턴
struct SimpleWeatherView: View {
    @State private var currentWeather: WeatherData?
    @State private var isLoading = false
    
    var body: some View {
        VStack {
            if let weather = currentWeather {
                Text("\(weather.location): \(weather.temperature, specifier: "%.1f")°C")
                    .font(.title)
            } else if isLoading {
                ProgressView("로딩 중...")
            }
        }
        .task {
            isLoading = true
            
            let weatherStream = createSimpleWeatherStream()
            
            do {
                for try await weather in weatherStream {
                    currentWeather = weather
                }
            } catch {
                print("날씨 데이터 오류: \(error)")
            }
            
            isLoading = false
        }
    }
    
    private func createSimpleWeatherStream() -> AsyncThrowingStream<WeatherData, Error> {
        AsyncThrowingStream { continuation in
            Task {
                for _ in 1...5 {
                    let weather = WeatherData(
                        temperature: Double.random(in: 15...30),
                        humidity: Double.random(in: 40...80),
                        location: "서울",
                        timestamp: Date()
                    )
                    
                    continuation.yield(weather)
                    try await Task.sleep(nanoseconds: 1_000_000_000)
                }
                continuation.finish()
            }
        }
    }
}
```

### 4. 실시간 채팅 애플리케이션

```swift
// 채팅 메시지 모델
struct ChatMessage: Identifiable {
    let id = UUID()
    let username: String
    let content: String
    let timestamp: Date
    let isFromCurrentUser: Bool
}

// 채팅 ViewModel
@MainActor
class ChatViewModel: ObservableObject {
    @Published var messages: [ChatMessage] = []
    @Published var currentMessage: String = ""
    @Published var isConnected = false
    @Published var connectionStatus = "연결 안됨"
    
    private var chatTask: Task<Void, Never>?
    private let currentUsername = "사용자\(Int.random(in: 1...999))"
    
    func connect() {
        chatTask = Task { [weak self] in
            guard let self = self else { return }
            
            self.isConnected = true
            self.connectionStatus = "연결됨"
            
            let messageStream = self.createChatMessageStream()
            
            for await message in messageStream {
                self.messages.append(message)
                
                // 메시지 개수 제한 (성능을 위해)
                if self.messages.count > 100 {
                    self.messages.removeFirst(50)
                }
            }
            
            self.isConnected = false
            self.connectionStatus = "연결 끊어짐"
        }
    }
    
    func disconnect() {
        chatTask?.cancel()
        chatTask = nil
        isConnected = false
        connectionStatus = "연결 안됨"
    }
    
    func sendMessage() {
        guard !currentMessage.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty else { return }
        
        let message = ChatMessage(
            username: currentUsername,
            content: currentMessage,
            timestamp: Date(),
            isFromCurrentUser: true
        )
        
        messages.append(message)
        currentMessage = ""
    }
    
    private func createChatMessageStream() -> AsyncStream<ChatMessage> {
        AsyncStream { continuation in
            Task {
                let botNames = ["Alice", "Bob", "Charlie", "Diana", "Eve"]
                let messageTemplates = [
                    "안녕하세요!",
                    "오늘 날씨가 좋네요",
                    "Swift 공부 중이에요",
                    "AsyncSequence 정말 유용해요",
                    "실시간 채팅이 잘 되네요",
                    "SwiftUI와 잘 연동되네요"
                ]
                
                while !Task.isCancelled {
                    let randomDelay = UInt64.random(in: 2_000_000_000...8_000_000_000) // 2-8초
                    try? await Task.sleep(nanoseconds: randomDelay)
                    
                    let message = ChatMessage(
                        username: botNames.randomElement() ?? "Bot",
                        content: messageTemplates.randomElement() ?? "안녕하세요!",
                        timestamp: Date(),
                        isFromCurrentUser: false
                    )
                    
                    continuation.yield(message)
                }
                
                continuation.finish()
            }
        }
    }
}

// 채팅 View
struct ChatView: View {
    @StateObject private var viewModel = ChatViewModel()
    
    var body: some View {
        VStack {
            // 헤더
            HStack {
                Circle()
                    .fill(viewModel.isConnected ? .green : .red)
                    .frame(width: 12, height: 12)
                
                Text(viewModel.connectionStatus)
                    .font(.caption)
                
                Spacer()
                
                Button(viewModel.isConnected ? "연결 해제" : "연결") {
                    if viewModel.isConnected {
                        viewModel.disconnect()
                    } else {
                        viewModel.connect()
                    }
                }
                .buttonStyle(.bordered)
                .controlSize(.small)
            }
            .padding()
            
            // 메시지 목록
            ScrollViewReader { proxy in
                ScrollView {
                    LazyVStack(spacing: 8) {
                        ForEach(viewModel.messages) { message in
                            ChatBubble(message: message)
                                .id(message.id)
                        }
                    }
                    .padding(.horizontal)
                }
                .onChange(of: viewModel.messages.count) { _ in
                    if let lastMessage = viewModel.messages.last {
                        withAnimation(.easeOut(duration: 0.3)) {
                            proxy.scrollTo(lastMessage.id, anchor: .bottom)
                        }
                    }
                }
            }
            
            // 메시지 입력
            HStack {
                TextField("메시지를 입력하세요...", text: $viewModel.currentMessage)
                    .textFieldStyle(.roundedBorder)
                    .onSubmit {
                        viewModel.sendMessage()
                    }
                
                Button("전송") {
                    viewModel.sendMessage()
                }
                .disabled(viewModel.currentMessage.isEmpty)
                .buttonStyle(.borderedProminent)
            }
            .padding()
        }
        .navigationTitle("실시간 채팅")
        .onDisappear {
            viewModel.disconnect()
        }
    }
}

// 채팅 버블
struct ChatBubble: View {
    let message: ChatMessage
    
    var body: some View {
        HStack {
            if message.isFromCurrentUser {
                Spacer(minLength: 50)
            }
            
            VStack(alignment: message.isFromCurrentUser ? .trailing : .leading, spacing: 4) {
                if !message.isFromCurrentUser {
                    Text(message.username)
                        .font(.caption)
                        .foregroundColor(.secondary)
                }
                
                Text(message.content)
                    .padding(.horizontal, 12)
                    .padding(.vertical, 8)
                    .background(
                        RoundedRectangle(cornerRadius: 16)
                            .fill(message.isFromCurrentUser ? .blue : .gray.opacity(0.3))
                    )
                    .foregroundColor(message.isFromCurrentUser ? .white : .primary)
                
                Text(message.timestamp, style: .time)
                    .font(.caption2)
                    .foregroundColor(.secondary)
            }
            
            if !message.isFromCurrentUser {
                Spacer(minLength: 50)
            }
        }
    }
}
```

### 5. AsyncSequence + Combine 통합

```swift
import Combine

// AsyncSequence를 Publisher로 변환하는 확장
extension AsyncSequence {
    func publisher() -> AnyPublisher<Element, Error> {
        let subject = PassthroughSubject<Element, Error>()
        
        Task {
            do {
                for try await element in self {
                    subject.send(element)
                }
                subject.send(completion: .finished)
            } catch {
                subject.send(completion: .failure(error))
            }
        }
        
        return subject.eraseToAnyPublisher()
    }
}

// Combine과 함께 사용하는 ViewModel
@MainActor
class CombinedViewModel: ObservableObject {
    @Published var processedData: [String] = []
    @Published var errorMessage: String?
    
    private var cancellables = Set<AnyCancellable>()
    
    func startProcessing() {
        let dataStream = createDataStream()
        
        dataStream.publisher()
            .map { "처리됨: \($0)" }
            .debounce(for: .milliseconds(500), scheduler: DispatchQueue.main)
            .receive(on: DispatchQueue.main)
            .sink(
                receiveCompletion: { [weak self] completion in
                    if case .failure(let error) = completion {
                        self?.errorMessage = error.localizedDescription
                    }
                },
                receiveValue: { [weak self] processed in
                    self?.processedData.append(processed)
                }
            )
            .store(in: &cancellables)
    }
    
    private func createDataStream() -> AsyncStream<String> {
        AsyncStream { continuation in
            Task {
                for i in 1...20 {
                    continuation.yield("데이터 \(i)")
                    try? await Task.sleep(nanoseconds: 200_000_000)
                }
                continuation.finish()
            }
        }
    }
}
```

### 6. 실시간 주식 가격 차트

```swift
// 주식 데이터 모델
struct StockData: Identifiable {
    let id = UUID()
    let symbol: String
    let price: Double
    let timestamp: Date
    let change: Double
}

// 차트용 ViewModel
@MainActor
class StockChartViewModel: ObservableObject {
    @Published var stockData: [StockData] = []
    @Published var selectedSymbol = "AAPL"
    @Published var isLive = false
    
    private var stockTask: Task<Void, Never>?
    private let maxDataPoints = 50
    
    let availableSymbols = ["AAPL", "GOOGL", "MSFT", "TSLA"]
    
    func startLiveData() {
        stockTask = Task { [weak self] in
            guard let self = self else { return }
            
            self.isLive = true
            let priceStream = self.createStockPriceStream()
            
            for await data in priceStream {
                if data.symbol == self.selectedSymbol {
                    self.stockData.append(data)
                    
                    // 데이터 포인트 수 제한
                    if self.stockData.count > self.maxDataPoints {
                        self.stockData.removeFirst()
                    }
                }
            }
            
            self.isLive = false
        }
    }
    
    func stopLiveData() {
        stockTask?.cancel()
        stockTask = nil
        isLive = false
    }
    
    func changeSymbol(to symbol: String) {
        selectedSymbol = symbol
        stockData.removeAll() // 새 심볼로 변경 시 데이터 초기화
    }
    
    private func createStockPriceStream() -> AsyncStream<StockData> {
        AsyncStream { continuation in
            Task {
                var prices: [String: Double] = [
                    "AAPL": 150.0,
                    "GOOGL": 2500.0,
                    "MSFT": 300.0,
                    "TSLA": 800.0
                ]
                
                while !Task.isCancelled {
                    for symbol in self.availableSymbols {
                        let currentPrice = prices[symbol]!
                        let change = Double.random(in: -5...5)
                        let newPrice = max(10, currentPrice + change)
                        prices[symbol] = newPrice
                        
                        let data = StockData(
                            symbol: symbol,
                            price: newPrice,
                            timestamp: Date(),
                            change: change
                        )
                        
                        continuation.yield(data)
                    }
                    
                    try? await Task.sleep(nanoseconds: 1_000_000_000)
                }
                
                continuation.finish()
            }
        }
    }
}

// 주식 차트 View
struct StockChartView: View {
    @StateObject private var viewModel = StockChartViewModel()
    
    var body: some View {
        VStack {
            // 컨트롤
            HStack {
                Picker("종목", selection: $viewModel.selectedSymbol) {
                    ForEach(viewModel.availableSymbols, id: \.self) { symbol in
                        Text(symbol).tag(symbol)
                    }
                }
                .pickerStyle(.segmented)
                .onChange(of: viewModel.selectedSymbol) { newSymbol in
                    viewModel.changeSymbol(to: newSymbol)
                }
                
                Spacer()
                
                Button(viewModel.isLive ? "중지" : "시작") {
                    if viewModel.isLive {
                        viewModel.stopLiveData()
                    } else {
                        viewModel.startLiveData()
                    }
                }
                .buttonStyle(.borderedProminent)
            }
            .padding()
            
            // 현재 가격 표시
            if let latestData = viewModel.stockData.last {
                VStack {
                    Text(latestData.symbol)
                        .font(.title)
                        .fontWeight(.bold)
                    
                    Text("$\(latestData.price, specifier: "%.2f")")
                        .font(.largeTitle)
                        .foregroundColor(latestData.change >= 0 ? .green : .red)
                    
                    Text("\(latestData.change >= 0 ? "+" : "")\(latestData.change, specifier: "%.2f")")
                        .font(.headline)
                        .foregroundColor(latestData.change >= 0 ? .green : .red)
                }
                .padding()
            }
            
            // 간단한 라인 차트
            if !viewModel.stockData.isEmpty {
                SimpleLineChart(data: viewModel.stockData)
                    .frame(height: 200)
                    .padding()
            }
            
            Spacer()
        }
        .navigationTitle("실시간 주식 차트")
        .onDisappear {
            viewModel.stopLiveData()
        }
    }
}

// 간단한 라인 차트
struct SimpleLineChart: View {
    let data: [StockData]
    
    var body: some View {
        GeometryReader { geometry in
            let prices = data.map { $0.price }
            let minPrice = prices.min() ?? 0
            let maxPrice = prices.max() ?? 100
            let priceRange = maxPrice - minPrice
            
            Path { path in
                for (index, stockData) in data.enumerated() {
                    let x = geometry.size.width * CGFloat(index) / CGFloat(max(data.count - 1, 1))
                    let y = geometry.size.height * (1 - CGFloat((stockData.price - minPrice) / priceRange))
                    
                    if index == 0 {
                        path.move(to: CGPoint(x: x, y: y))
                    } else {
                        path.addLine(to: CGPoint(x: x, y: y))
                    }
                }
            }
            .stroke(Color.blue, lineWidth: 2)
            
            // 데이터 포인트
            ForEach(Array(data.enumerated()), id: \.element.id) { index, stockData in
                let x = geometry.size.width * CGFloat(index) / CGFloat(max(data.count - 1, 1))
                let y = geometry.size.height * (1 - CGFloat((stockData.price - minPrice) / priceRange))
                
                Circle()
                    .fill(Color.blue)
                    .frame(width: 6, height: 6)
                    .position(x: x, y: y)
            }
        }
    }
}
```

---

## 🤔 퀴즈

1. **SwiftUI에서 AsyncSequence를 사용할 때 주의해야 할 스레딩 이슈는?**
   - A) UI 업데이트는 Main 스레드에서 해야 함
   - B) AsyncSequence는 백그라운드 스레드만 사용 가능
   - C) 스레딩 고려 불필요
   - D) 모든 작업을 백그라운드에서 처리

2. **@MainActor가 필요한 이유는?**
   - A) 성능 향상
   - B) UI 업데이트의 스레드 안전성 보장
   - C) 메모리 절약
   - D) 네트워크 성능 향상

3. **AsyncSequence를 Publisher로 변환하는 이유는?**
   - A) Combine과 연동하기 위해
   - B) 성능이 더 좋아짐
   - C) 문법이 더 간단함
   - D) 메모리 사용량이 적음

<details>
<summary>정답 보기</summary>

1. A) UI 업데이트는 Main 스레드에서 해야 함
2. B) UI 업데이트의 스레드 안전성 보장
3. A) Combine과 연동하기 위해

</details>

---

## 💡 연습문제

**문제**: 실시간 뉴스 피드를 보여주는 SwiftUI 앱을 만들어보세요.

**요구사항**:
- 뉴스 아이템을 추가/삭제할 수 있어야 함
- 검색 기능 포함
- 카테고리별 필터링 가능
- 읽은 기사와 안 읽은 기사 구분
- Pull-to-refresh 기능

<details>
<summary>해답 보기</summary>

```swift
import SwiftUI

// 뉴스 모델
struct NewsItem: Identifiable {
    let id = UUID()
    let title: String
    let content: String
    let category: NewsCategory
    let timestamp: Date
    var isRead: Bool = false
    
    enum NewsCategory: String, CaseIterable {
        case technology = "기술"
        case business = "비즈니스"
        case sports = "스포츠"
        case entertainment = "연예"
        
        var color: Color {
            switch self {
            case .technology: return .blue
            case .business: return .green
            case .sports: return .orange
            case .entertainment: return .purple
            }
        }
    }
}

// 뉴스 ViewModel
@MainActor
class NewsViewModel: ObservableObject {
    @Published var newsItems: [NewsItem] = []
    @Published var searchText = ""
    @Published var selectedCategory: NewsItem.NewsCategory?
    @Published var isLoading = false
    
    private var newsTask: Task<Void, Never>?
    
    var filteredNews: [NewsItem] {
        var filtered = newsItems
        
        // 카테고리 필터
        if let category = selectedCategory {
            filtered = filtered.filter { $0.category == category }
        }
        
        // 검색 필터
        if !searchText.isEmpty {
            filtered = filtered.filter {
                $0.title.localizedCaseInsensitiveContains(searchText) ||
                $0.content.localizedCaseInsensitiveContains(searchText)
            }
        }
        
        return filtered.sorted { $0.timestamp > $1.timestamp }
    }
    
    func startNewsFeed() {
        newsTask = Task { [weak self] in
            guard let self = self else { return }
            
            self.isLoading = true
            let newsStream = self.createNewsStream()
            
            for await newsItem in newsStream {
                self.newsItems.append(newsItem)
                
                // 최대 100개 기사까지만 보관
                if self.newsItems.count > 100 {
                    self.newsItems.removeFirst(50)
                }
            }
            
            self.isLoading = false
        }
    }
    
    func stopNewsFeed() {
        newsTask?.cancel()
        newsTask = nil
        isLoading = false
    }
    
    func refreshNews() async {
        stopNewsFeed()
        newsItems.removeAll()
        startNewsFeed()
    }
    
    func markAsRead(_ item: NewsItem) {
        if let index = newsItems.firstIndex(where: { $0.id == item.id }) {
            newsItems[index].isRead = true
        }
    }
    
    func deleteNewsItem(_ item: NewsItem) {
        newsItems.removeAll { $0.id == item.id }
    }
    
    private func createNewsStream() -> AsyncStream<NewsItem> {
        AsyncStream { continuation in
            Task {
                let titles = [
                    ("Swift 6.0 정식 출시", "기술"),
                    ("애플 주가 사상 최고치 경신", "비즈니스"),
                    ("프리미어리그 우승팀 결정", "스포츠"),
                    ("새로운 블록버스터 영화 공개", "연예"),
                    ("인공지능 기술의 새로운 돌파구", "기술"),
                    ("전기차 시장 급성장", "비즈니스"),
                    ("올림픽 새 기록 수립", "스포츠"),
                    ("K-POP 글로벌 차트 1위", "연예")
                ]
                
                while !Task.isCancelled {
                    let (title, categoryStr) = titles.randomElement()!
                    let category = NewsItem.NewsCategory.allCases.first {
                        $0.rawValue == categoryStr
                    } ?? .technology
                    
                    let newsItem = NewsItem(
                        title: title,
                        content: "이것은 \(title)에 대한 자세한 내용입니다. 실제 뉴스 앱에서는 이 부분에 실제 기사 내용이 들어갑니다.",
                        category: category,
                        timestamp: Date()
                    )
                    
                    continuation.yield(newsItem)
                    
                    // 5-15초 간격으로 새 뉴스 생성
                    let delay = UInt64.random(in: 5_000_000_000...15_000_000_000)
                    try? await Task.sleep(nanoseconds: delay)
                }
                
                continuation.finish()
            }
        }
    }
}

// 뉴스 메인 View
struct NewsView: View {
    @StateObject private var viewModel = NewsViewModel()
    
    var body: some View {
        NavigationView {
            VStack {
                // 검색 바
                SearchBar(text: $viewModel.searchText)
                
                // 카테고리 필터
                CategoryFilterView(
                    selectedCategory: $viewModel.selectedCategory
                )
                
                // 뉴스 리스트
                List {
                    ForEach(viewModel.filteredNews) { newsItem in
                        NewsRow(
                            newsItem: newsItem,
                            onRead: { viewModel.markAsRead(newsItem) },
                            onDelete: { viewModel.deleteNewsItem(newsItem) }
                        )
                    }
                }
                .refreshable {
                    await viewModel.refreshNews()
                }
                
                // 로딩 상태
                if viewModel.isLoading {
                    HStack {
                        ProgressView()
                        Text("새 뉴스를 가져오는 중...")
                    }
                    .padding()
                }
            }
            .navigationTitle("실시간 뉴스")
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button(viewModel.isLoading ? "중지" : "시작") {
                        if viewModel.isLoading {
                            viewModel.stopNewsFeed()
                        } else {
                            viewModel.startNewsFeed()
                        }
                    }
                }
            }
        }
        .onAppear {
            viewModel.startNewsFeed()
        }
        .onDisappear {
            viewModel.stopNewsFeed()
        }
    }
}

// 검색 바
struct SearchBar: View {
    @Binding var text: String
    
    var body: some View {
        HStack {
            Image(systemName: "magnifyingglass")
                .foregroundColor(.secondary)
            
            TextField("뉴스 검색...", text: $text)
            
            if !text.isEmpty {
                Button("취소") {
                    text = ""
                }
                .foregroundColor(.blue)
            }
        }
        .padding(.horizontal)
        .padding(.vertical, 8)
        .background(Color(.systemGray6))
        .cornerRadius(8)
        .padding(.horizontal)
    }
}

// 카테고리 필터
struct CategoryFilterView: View {
    @Binding var selectedCategory: NewsItem.NewsCategory?
    
    var body: some View {
        ScrollView(.horizontal, showsIndicators: false) {
            HStack {
                // "전체" 버튼
                Button("전체") {
                    selectedCategory = nil
                }
                .padding(.horizontal, 12)
                .padding(.vertical, 6)
                .background(
                    RoundedRectangle(cornerRadius: 16)
                        .fill(selectedCategory == nil ? .blue : .gray.opacity(0.2))
                )
                .foregroundColor(selectedCategory == nil ? .white : .primary)
                
                // 카테고리 버튼들
                ForEach(NewsItem.NewsCategory.allCases, id: \.self) { category in
                    Button(category.rawValue) {
                        selectedCategory = category
                    }
                    .padding(.horizontal, 12)
                    .padding(.vertical, 6)
                    .background(
                        RoundedRectangle(cornerRadius: 16)
                            .fill(selectedCategory == category ? category.color : .gray.opacity(0.2))
                    )
                    .foregroundColor(selectedCategory == category ? .white : .primary)
                }
            }
            .padding(.horizontal)
        }
    }
}

// 뉴스 행
struct NewsRow: View {
    let newsItem: NewsItem
    let onRead: () -> Void
    let onDelete: () -> Void
    
    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            HStack {
                Text(newsItem.category.rawValue)
                    .font(.caption)
                    .padding(.horizontal, 8)
                    .padding(.vertical, 2)
                    .background(
                        RoundedRectangle(cornerRadius: 8)
                            .fill(newsItem.category.color.opacity(0.2))
                    )
                    .foregroundColor(newsItem.category.color)
                
                Spacer()
                
                Text(newsItem.timestamp, style: .relative)
                    .font(.caption)
                    .foregroundColor(.secondary)
                
                if !newsItem.isRead {
                    Circle()
                        .fill(.blue)
                        .frame(width: 8, height: 8)
                }
            }
            
            Text(newsItem.title)
                .font(.headline)
                .fontWeight(newsItem.isRead ? .regular : .semibold)
            
            Text(newsItem.content)
                .font(.body)
                .foregroundColor(.secondary)
                .lineLimit(3)
        }
        .padding(.vertical, 4)
        .contentShape(Rectangle())
        .onTapGesture {
            onRead()
        }
        .swipeActions(edge: .trailing) {
            Button("삭제", role: .destructive) {
                onDelete()
            }
            
            if !newsItem.isRead {
                Button("읽음") {
                    onRead()
                }
                .tint(.blue)
            }
        }
    }
}
```

</details>

---

## 🎯 오늘의 핵심 포인트

1. **@MainActor**: UI 업데이트의 스레드 안전성 보장
2. **ObservableObject**: AsyncSequence와 SwiftUI의 연결고리
3. **.task 수정자**: 뷰의 라이프사이클과 비동기 작업 연동
4. **메모리 관리**: 실시간 데이터의 적절한 제한과 정리
5. **사용자 경험**: 로딩 상태, 에러 처리, 반응성 고려

---

## 📝 다음 학습 미리보기

**Day 9**: 네트워킹과 AsyncSequence - 실제 네트워크 API와 AsyncSequence를 결합하여 웹 데이터를 실시간으로 처리하는 방법을 학습합니다.

**준비사항**: 오늘의 SwiftUI 연동 패턴을 충분히 실습하고, URLSession과 네트워킹 기초를 복습하세요.