# Day 9: 네트워킹과 AsyncSequence
**학습 목표**: 네트워크 통신에서 AsyncSequence 활용

---

## 📚 오늘의 학습 내용

### 1. 네트워킹과 AsyncSequence 개요

실제 네트워크 API와 AsyncSequence를 결합하면 Server-Sent Events, WebSocket, HTTP 스트리밍 등을 효율적으로 처리할 수 있습니다.

### 2. URLSession.bytes를 활용한 HTTP 스트리밍

```swift
import Foundation

// HTTP 스트리밍 클라이언트
class HTTPStreamClient {
    private let session = URLSession.shared
    
    // Server-Sent Events (SSE) 스트림
    func streamServerSentEvents(from url: URL) -> AsyncThrowingStream<String, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    let (asyncBytes, response) = try await session.bytes(from: url)
                    
                    // HTTP 상태 코드 확인
                    if let httpResponse = response as? HTTPURLResponse,
                       httpResponse.statusCode != 200 {
                        throw NetworkError.invalidResponse(httpResponse.statusCode)
                    }
                    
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
                            let decoder = JSONDecoder()
                            decoder.dateDecodingStrategy = .iso8601
                            
                            let object = try decoder.decode(T.self, from: data)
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
    
    // 청크 단위로 데이터 다운로드
    func downloadInChunks(from url: URL, chunkSize: Int = 1024) -> AsyncThrowingStream<Data, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    let (asyncBytes, _) = try await session.bytes(from: url)
                    var buffer = Data()
                    
                    for try await byte in asyncBytes {
                        buffer.append(byte)
                        
                        if buffer.count >= chunkSize {
                            continuation.yield(buffer)
                            buffer = Data()
                        }
                        
                        try Task.checkCancellation()
                    }
                    
                    // 남은 데이터 전송
                    if !buffer.isEmpty {
                        continuation.yield(buffer)
                    }
                    
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
}

enum NetworkError: Error, LocalizedError {
    case invalidURL
    case invalidResponse(Int)
    case noData
    case decodingError
    case connectionTimeout
    
    var errorDescription: String? {
        switch self {
        case .invalidURL:
            return "잘못된 URL입니다"
        case .invalidResponse(let code):
            return "HTTP 오류 (코드: \(code))"
        case .noData:
            return "데이터가 없습니다"
        case .decodingError:
            return "데이터 디코딩 실패"
        case .connectionTimeout:
            return "연결 시간 초과"
        }
    }
}
```

### 3. WebSocket 구현

```swift
import Network

// WebSocket 스트림
class WebSocketStream {
    private let connection: NWConnection
    private let queue = DispatchQueue(label: "websocket")
    private var isConnected = false
    
    init(url: URL) {
        let parameters = NWParameters.tcp
        let wsOptions = NWProtocolWebSocket.Options()
        parameters.defaultProtocolStack.applicationProtocols.insert(wsOptions, at: 0)
        
        connection = NWConnection(to: .url(url), using: parameters)
    }
    
    func connect() -> AsyncThrowingStream<WebSocketMessage, Error> {
        AsyncThrowingStream { continuation in
            connection.stateUpdateHandler = { [weak self] state in
                switch state {
                case .ready:
                    print("WebSocket 연결됨")
                    self?.isConnected = true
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
                    
                    if let data = content {
                        let message = WebSocketMessage(data: data, context: context)
                        continuation.yield(message)
                    }
                    
                    if isComplete {
                        continuation.finish()
                    } else {
                        receiveMessage()
                    }
                }
            }
            
            connection.start(queue: queue)
            receiveMessage()
        }
    }
    
    func send(message: String) async throws {
        guard isConnected else {
            throw NetworkError.invalidResponse(0)
        }
        
        let data = message.data(using: .utf8)!
        let metadata = NWProtocolWebSocket.Metadata(opcode: .text)
        let context = NWConnection.ContentContext(
            identifier: "message",
            metadata: [metadata]
        )
        
        return await withCheckedContinuation { continuation in
            connection.send(
                content: data,
                contentContext: context,
                completion: .contentProcessed { error in
                    if let error = error {
                        continuation.resume(throwing: error)
                    } else {
                        continuation.resume()
                    }
                }
            )
        }
    }
    
    func disconnect() {
        connection.cancel()
        isConnected = false
    }
}

struct WebSocketMessage {
    let data: Data
    let context: NWConnection.ContentContext?
    
    var text: String? {
        String(data: data, encoding: .utf8)
    }
}
```

### 4. 실전 예제: 암호화폐 가격 스트림

```swift
// 암호화폐 데이터 모델
struct CryptoPriceData: Codable, Identifiable {
    let id = UUID()
    let symbol: String
    let price: String
    let priceChange24h: String?
    let timestamp: Int64
    
    private enum CodingKeys: String, CodingKey {
        case symbol = "s"
        case price = "p"
        case priceChange24h = "P"
        case timestamp = "T"
    }
    
    var formattedPrice: Double {
        Double(price) ?? 0.0
    }
    
    var formattedChange: Double {
        Double(priceChange24h ?? "0") ?? 0.0
    }
}

// 암호화폐 스트림 서비스
class CryptoStreamService {
    private let httpClient = HTTPStreamClient()
    private let baseURL = "wss://stream.binance.com:9443/ws/"
    
    func subscribeToPriceUpdates(symbols: [String]) -> AsyncThrowingStream<CryptoPriceData, Error> {
        // WebSocket 구독 메시지 생성
        let streams = symbols.map { "\($0.lowercased())@ticker" }.joined(separator: "/")
        
        // HTTP로 시뮬레이션 (실제로는 WebSocket 사용)
        return simulateCryptoPriceStream(symbols: symbols)
    }
    
    private func simulateCryptoPriceStream(symbols: [String]) -> AsyncThrowingStream<CryptoPriceData, Error> {
        AsyncThrowingStream { continuation in
            Task {
                var prices: [String: Double] = [
                    "BTCUSDT": 30000.0,
                    "ETHUSDT": 2000.0,
                    "ADAUSDT": 0.5,
                    "BNBUSDT": 300.0,
                    "XRPUSDT": 0.6
                ]
                
                while !Task.isCancelled {
                    for symbol in symbols {
                        guard let currentPrice = prices[symbol] else { continue }
                        
                        // 가격 변동 시뮬레이션 (-2% ~ +2%)
                        let changePercent = Double.random(in: -0.02...0.02)
                        let newPrice = currentPrice * (1 + changePercent)
                        prices[symbol] = newPrice
                        
                        let priceData = CryptoPriceData(
                            symbol: symbol,
                            price: String(format: "%.8f", newPrice),
                            priceChange24h: String(format: "%.2f", changePercent * 100),
                            timestamp: Int64(Date().timeIntervalSince1970 * 1000)
                        )
                        
                        continuation.yield(priceData)
                        
                        // 랜덤 지연
                        try? await Task.sleep(nanoseconds: UInt64.random(in: 500_000_000...2_000_000_000))
                    }
                }
                
                continuation.finish()
            }
        }
    }
    
    // 상위 종목 가져오기
    func getTopMovers(symbols: [String]) -> AsyncThrowingStream<[CryptoPriceData], Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    let priceStream = subscribeToPriceUpdates(symbols: symbols)
                    var priceBuffer: [String: CryptoPriceData] = [:]
                    var lastUpdate = Date()
                    
                    for try await price in priceStream {
                        priceBuffer[price.symbol] = price
                        
                        // 5초마다 상위 종목 전송
                        if Date().timeIntervalSince(lastUpdate) >= 5.0 {
                            let sortedPrices = priceBuffer.values.sorted { lhs, rhs in
                                abs(lhs.formattedChange) > abs(rhs.formattedChange)
                            }
                            
                            continuation.yield(Array(sortedPrices.prefix(3)))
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

### 5. GitHub API 스트리밍

```swift
// GitHub 이벤트 모델
struct GitHubEvent: Codable, Identifiable {
    let id: String
    let type: String
    let repo: Repository
    let actor: Actor
    let createdAt: String
    
    private enum CodingKeys: String, CodingKey {
        case id
        case type
        case repo
        case actor
        case createdAt = "created_at"
    }
    
    struct Repository: Codable {
        let id: Int
        let name: String
        let url: String
    }
    
    struct Actor: Codable {
        let id: Int
        let login: String
        let avatarUrl: String
        
        private enum CodingKeys: String, CodingKey {
            case id
            case login
            case avatarUrl = "avatar_url"
        }
    }
    
    var formattedDate: Date {
        let formatter = ISO8601DateFormatter()
        return formatter.date(from: createdAt) ?? Date()
    }
}

// GitHub 이벤트 스트림 서비스
class GitHubEventService {
    private let httpClient = HTTPStreamClient()
    
    func streamRepositoryEvents(owner: String, repo: String) -> AsyncThrowingStream<[GitHubEvent], Error> {
        AsyncThrowingStream { continuation in
            Task {
                let url = URL(string: "https://api.github.com/repos/\(owner)/\(repo)/events")!
                
                while !Task.isCancelled {
                    do {
                        // GitHub API 호출 (폴링 방식)
                        let (data, response) = try await URLSession.shared.data(from: url)
                        
                        if let httpResponse = response as? HTTPURLResponse,
                           httpResponse.statusCode == 200 {
                            
                            let decoder = JSONDecoder()
                            let events = try decoder.decode([GitHubEvent].self, from: data)
                            
                            continuation.yield(events)
                        }
                        
                        // 60초마다 폴링
                        try await Task.sleep(nanoseconds: 60_000_000_000)
                        
                    } catch {
                        continuation.finish(throwing: error)
                        return
                    }
                }
                
                continuation.finish()
            }
        }
    }
    
    func streamUserActivity(username: String) -> AsyncThrowingStream<GitHubEvent, Error> {
        AsyncThrowingStream { continuation in
            Task {
                let url = URL(string: "https://api.github.com/users/\(username)/events")!
                
                while !Task.isCancelled {
                    do {
                        let (data, response) = try await URLSession.shared.data(from: url)
                        
                        if let httpResponse = response as? HTTPURLResponse,
                           httpResponse.statusCode == 200 {
                            
                            let decoder = JSONDecoder()
                            let events = try decoder.decode([GitHubEvent].self, from: data)
                            
                            // 각 이벤트를 개별적으로 스트림
                            for event in events {
                                continuation.yield(event)
                                try? await Task.sleep(nanoseconds: 500_000_000) // 0.5초 간격
                            }
                        }
                        
                        // 5분마다 폴링
                        try await Task.sleep(nanoseconds: 300_000_000_000)
                        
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
```

### 6. 날씨 API 스트리밍

```swift
// 날씨 데이터 모델
struct WeatherResponse: Codable {
    let main: Main
    let weather: [Weather]
    let name: String
    
    struct Main: Codable {
        let temp: Double
        let humidity: Int
        let pressure: Double
    }
    
    struct Weather: Codable {
        let main: String
        let description: String
        let icon: String
    }
}

// 날씨 스트림 서비스
class WeatherStreamService {
    private let apiKey = "YOUR_API_KEY" // 실제 API 키 필요
    
    func streamWeatherUpdates(for cities: [String]) -> AsyncThrowingStream<WeatherResponse, Error> {
        AsyncThrowingStream { continuation in
            Task {
                while !Task.isCancelled {
                    for city in cities {
                        do {
                            let weather = try await fetchWeatherData(for: city)
                            continuation.yield(weather)
                            
                            // 각 도시 사이에 1초 간격
                            try await Task.sleep(nanoseconds: 1_000_000_000)
                            
                        } catch {
                            print("날씨 데이터 가져오기 실패 (\(city)): \(error)")
                        }
                    }
                    
                    // 모든 도시를 확인한 후 30초 대기
                    try await Task.sleep(nanoseconds: 30_000_000_000)
                }
                
                continuation.finish()
            }
        }
    }
    
    private func fetchWeatherData(for city: String) async throws -> WeatherResponse {
        // 시뮬레이션된 날씨 데이터 반환
        return WeatherResponse(
            main: WeatherResponse.Main(
                temp: Double.random(in: -10...35),
                humidity: Int.random(in: 30...90),
                pressure: Double.random(in: 980...1030)
            ),
            weather: [
                WeatherResponse.Weather(
                    main: ["Clear", "Clouds", "Rain", "Snow"].randomElement() ?? "Clear",
                    description: "시뮬레이션된 날씨",
                    icon: "01d"
                )
            ],
            name: city
        )
    }
}
```

### 7. 네트워크 상태 모니터링

```swift
import Network

// 네트워크 상태 모니터
class NetworkStatusMonitor {
    private let monitor = NWPathMonitor()
    private let queue = DispatchQueue(label: "NetworkMonitor")
    
    func createNetworkStatusStream() -> AsyncStream<NetworkStatus> {
        AsyncStream { continuation in
            monitor.pathUpdateHandler = { path in
                let status = NetworkStatus(
                    isConnected: path.status == .satisfied,
                    connectionType: self.getConnectionType(path),
                    isExpensive: path.isExpensive,
                    timestamp: Date()
                )
                continuation.yield(status)
            }
            
            monitor.start(queue: queue)
        }
    }
    
    private func getConnectionType(_ path: NWPath) -> NetworkConnectionType {
        if path.usesInterfaceType(.wifi) {
            return .wifi
        } else if path.usesInterfaceType(.cellular) {
            return .cellular
        } else if path.usesInterfaceType(.wiredEthernet) {
            return .ethernet
        } else {
            return .unknown
        }
    }
    
    func stopMonitoring() {
        monitor.cancel()
    }
}

struct NetworkStatus {
    let isConnected: Bool
    let connectionType: NetworkConnectionType
    let isExpensive: Bool
    let timestamp: Date
}

enum NetworkConnectionType {
    case wifi
    case cellular
    case ethernet
    case unknown
    
    var description: String {
        switch self {
        case .wifi: return "Wi-Fi"
        case .cellular: return "셀룰러"
        case .ethernet: return "이더넷"
        case .unknown: return "알 수 없음"
        }
    }
}
```

### 8. 통합 네트워크 서비스

```swift
// 통합 네트워크 관리자
class NetworkManager: ObservableObject {
    @Published var isConnected = true
    @Published var connectionType: NetworkConnectionType = .wifi
    
    private let cryptoService = CryptoStreamService()
    private let githubService = GitHubEventService()
    private let weatherService = WeatherStreamService()
    private let networkMonitor = NetworkStatusMonitor()
    
    private var monitoringTask: Task<Void, Never>?
    
    func startMonitoring() {
        monitoringTask = Task { [weak self] in
            guard let self = self else { return }
            
            let networkStream = self.networkMonitor.createNetworkStatusStream()
            
            for await status in networkStream {
                await MainActor.run {
                    self.isConnected = status.isConnected
                    self.connectionType = status.connectionType
                }
                
                print("🌐 네트워크 상태 변경: \(status.isConnected ? "연결됨" : "연결 안됨") (\(status.connectionType.description))")
            }
        }
    }
    
    func stopMonitoring() {
        monitoringTask?.cancel()
        monitoringTask = nil
        networkMonitor.stopMonitoring()
    }
    
    // 네트워크 상태에 따른 적응형 스트림
    func createAdaptiveDataStream<T>(
        highQualityStream: () -> AsyncThrowingStream<T, Error>,
        lowQualityStream: () -> AsyncThrowingStream<T, Error>
    ) -> AsyncThrowingStream<T, Error> {
        AsyncThrowingStream { continuation in
            Task { [weak self] in
                while !Task.isCancelled {
                    guard let self = self else { break }
                    
                    do {
                        let stream = self.connectionType == .wifi ?
                            highQualityStream() : lowQualityStream()
                        
                        for try await data in stream {
                            continuation.yield(data)
                        }
                    } catch {
                        // 네트워크 에러 시 재연결 시도
                        print("네트워크 에러, 재연결 시도: \(error)")
                        try? await Task.sleep(nanoseconds: 5_000_000_000) // 5초 대기
                    }
                }
                
                continuation.finish()
            }
        }
    }
}

// 사용 예제
Task {
    let networkManager = NetworkManager()
    networkManager.startMonitoring()
    
    let cryptoService = CryptoStreamService()
    
    // 네트워크 상태에 따른 적응형 스트림
    let adaptiveStream = networkManager.createAdaptiveDataStream(
        highQualityStream: {
            cryptoService.subscribeToPriceUpdates(symbols: ["BTCUSDT", "ETHUSDT", "ADAUSDT"])
        },
        lowQualityStream: {
            cryptoService.subscribeToPriceUpdates(symbols: ["BTCUSDT"])
        }
    )
    
    print("🚀 적응형 암호화폐 스트림 시작")
    
    do {
        for try await priceData in adaptiveStream {
            print("💰 \(priceData.symbol): $\(priceData.formattedPrice) (\(priceData.formattedChange > 0 ? "+" : "")\(String(format: "%.2f", priceData.formattedChange))%)")
        }
    } catch {
        print("❌ 스트림 에러: \(error)")
    }
    
    networkManager.stopMonitoring()
}
```

---

## 🤔 퀴즈

1. **Server-Sent Events와 WebSocket의 차이점은?**
   - A) 성능의 차이만 있음
   - B) SSE는 서버→클라이언트 단방향, WebSocket은 양방향
   - C) 사용하는 프로토콜이 다름
   - D) 보안 수준이 다름

2. **AsyncSequence에서 네트워크 에러를 어떻게 처리해야 하나요?**
   - A) 무시하고 계속 진행
   - B) AsyncThrowingStream을 사용하여 적절한 에러 처리
   - C) 에러 발생 시 앱 종료
   - D) 에러 처리가 불가능

3. **대용량 스트림 데이터를 처리할 때 주의사항은?**
   - A) 모든 데이터를 메모리에 저장
   - B) 청크 단위로 처리하고 적절한 백프레셔 구현
   - C) 단일 스레드에서만 처리
   - D) 동기 방식으로 처리

<details>
<summary>정답 보기</summary>

1. B) SSE는 서버→클라이언트 단방향, WebSocket은 양방향
2. B) AsyncThrowingStream을 사용하여 적절한 에러 처리
3. B) 청크 단위로 처리하고 적절한 백프레셔 구현

</details>

---

## 💡 연습문제

**문제**: GitHub API를 사용하여 특정 레포지토리의 실시간 이벤트를 스트리밍하는 서비스를 구현해보세요.

**요구사항**:
- 레포지토리 이벤트 모니터링 (Push, Issue, PR 등)
- 이벤트 타입별 필터링 기능
- 네트워크 오류 시 자동 재연결
- 최근 50개 이벤트만 메모리에 보관
- 에러 발생 시 사용자에게 알림

<details>
<summary>해답 보기</summary>

```swift
import Foundation

// GitHub 이벤트 모델 (확장)
struct DetailedGitHubEvent: Codable, Identifiable {
    let id: String
    let type: EventType
    let repo: Repository
    let actor: Actor
    let createdAt: String
    let payload: EventPayload?
    
    private enum CodingKeys: String, CodingKey {
        case id, type, repo, actor
        case createdAt = "created_at"
        case payload
    }
    
    enum EventType: String, Codable, CaseIterable {
        case push = "PushEvent"
        case issues = "IssuesEvent"
        case pullRequest = "PullRequestEvent"
        case fork = "ForkEvent"
        case star = "WatchEvent"
        case release = "ReleaseEvent"
        case other = "Unknown"
        
        var displayName: String {
            switch self {
            case .push: return "푸시"
            case .issues: return "이슈"
            case .pullRequest: return "풀 리퀘스트"
            case .fork: return "포크"
            case .star: return "스타"
            case .release: return "릴리스"
            case .other: return "기타"
            }
        }
        
        var emoji: String {
            switch self {
            case .push: return "📤"
            case .issues: return "🐛"
            case .pullRequest: return "🔄"
            case .fork: return "🍴"
            case .star: return "⭐"
            case .release: return "🚀"
            case .other: return "❓"
            }
        }
    }
    
    struct Repository: Codable {
        let id: Int
        let name: String
        let url: String
    }
    
    struct Actor: Codable {
        let id: Int
        let login: String
        let avatarUrl: String
        
        private enum CodingKeys: String, CodingKey {
            case id, login
            case avatarUrl = "avatar_url"
        }
    }
    
    struct EventPayload: Codable {
        let action: String?
        let number: Int?
        let size: Int? // for push events
    }
    
    var formattedDate: Date {
        let formatter = ISO8601DateFormatter()
        return formatter.date(from: createdAt) ?? Date()
    }
}

// GitHub 실시간 이벤트 서비스
class GitHubRealtimeService: ObservableObject {
    @Published var events: [DetailedGitHubEvent] = []
    @Published var isConnected = false
    @Published var errorMessage: String?
    @Published var filteredEventTypes: Set<DetailedGitHubEvent.EventType> = Set(DetailedGitHubEvent.EventType.allCases)
    
    private var streamingTask: Task<Void, Never>?
    private let maxEvents = 50
    private var lastEventId: String?
    
    func startMonitoring(owner: String, repo: String) {
        streamingTask = Task { [weak self] in
            await self?.monitorRepositoryEvents(owner: owner, repo: repo)
        }
    }
    
    func stopMonitoring() {
        streamingTask?.cancel()
        streamingTask = nil
        
        Task { @MainActor in
            self.isConnected = false
        }
    }
    
    func toggleEventType(_ eventType: DetailedGitHubEvent.EventType) {
        if filteredEventTypes.contains(eventType) {
            filteredEventTypes.remove(eventType)
        } else {
            filteredEventTypes.insert(eventType)
        }
    }
    
    var filteredEvents: [DetailedGitHubEvent] {
        events.filter { event in
            filteredEventTypes.contains(event.type)
        }
    }
    
    private func monitorRepositoryEvents(owner: String, repo: String) async {
        let maxRetries = 3
        var retryCount = 0
        
        while retryCount < maxRetries && !Task.isCancelled {
            do {
                await MainActor.run {
                    self.isConnected = true
                    self.errorMessage = nil
                }
                
                let eventStream = createGitHubEventStream(owner: owner, repo: repo)
                
                for try await newEvents in eventStream {
                    let filteredNewEvents = filterNewEvents(newEvents)
                    
                    await MainActor.run {
                        // 새 이벤트 추가
                        self.events.append(contentsOf: filteredNewEvents)
                        
                        // 이벤트 수 제한
                        if self.events.count > self.maxEvents {
                            let removeCount = self.events.count - self.maxEvents
                            self.events.removeFirst(removeCount)
                        }
                        
                        // 최신 이벤트 ID 업데이트
                        if let latestEvent = filteredNewEvents.first {
                            self.lastEventId = latestEvent.id
                        }
                    }
                }
                
                // 정상 종료 시 루프 탈출
                break
                
            } catch {
                retryCount += 1
                
                await MainActor.run {
                    self.isConnected = false
                    self.errorMessage = "연결 오류 (재시도 \(retryCount)/\(maxRetries)): \(error.localizedDescription)"
                }
                
                if retryCount < maxRetries {
                    // 지수 백오프로 재연결 대기
                    let delay = UInt64(pow(2.0, Double(retryCount)) * 1_000_000_000)
                    try? await Task.sleep(nanoseconds: delay)
                } else {
                    await MainActor.run {
                        self.errorMessage = "최대 재시도 횟수 초과. 연결을 포기합니다."
                    }
                }
            }
        }
        
        await MainActor.run {
            self.isConnected = false
        }
    }
    
    private func createGitHubEventStream(owner: String, repo: String) -> AsyncThrowingStream<[DetailedGitHubEvent], Error> {
        AsyncThrowingStream { continuation in
            Task {
                while !Task.isCancelled {
                    do {
                        let url = URL(string: "https://api.github.com/repos/\(owner)/\(repo)/events")!
                        
                        var request = URLRequest(url: url)
                        request.setValue("application/vnd.github.v3+json", forHTTPHeaderField: "Accept")
                        
                        // ETag를 활용한 효율적인 폴링 (실제 구현에서는 저장된 ETag 사용)
                        // request.setValue(storedETag, forHTTPHeaderField: "If-None-Match")
                        
                        let (data, response) = try await URLSession.shared.data(for: request)
                        
                        guard let httpResponse = response as? HTTPURLResponse else {
                            throw NetworkError.invalidResponse(0)
                        }
                        
                        switch httpResponse.statusCode {
                        case 200:
                            let decoder = JSONDecoder()
                            let rawEvents = try decoder.decode([GitHubRawEvent].self, from: data)
                            
                            let events = rawEvents.compactMap { rawEvent -> DetailedGitHubEvent? in
                                return DetailedGitHubEvent(
                                    id: rawEvent.id,
                                    type: DetailedGitHubEvent.EventType(rawValue: rawEvent.type) ?? .other,
                                    repo: DetailedGitHubEvent.Repository(
                                        id: rawEvent.repo.id,
                                        name: rawEvent.repo.name,
                                        url: rawEvent.repo.url
                                    ),
                                    actor: DetailedGitHubEvent.Actor(
                                        id: rawEvent.actor.id,
                                        login: rawEvent.actor.login,
                                        avatarUrl: rawEvent.actor.avatarUrl
                                    ),
                                    createdAt: rawEvent.createdAt,
                                    payload: nil // 간단히 하기 위해 생략
                                )
                            }
                            
                            continuation.yield(events)
                            
                        case 304:
                            // Not Modified - 새 이벤트 없음
                            break
                            
                        case 403:
                            // Rate limit exceeded
                            throw NetworkError.invalidResponse(403)
                            
                        default:
                            throw NetworkError.invalidResponse(httpResponse.statusCode)
                        }
                        
                        // GitHub API rate limit를 고려하여 60초마다 폴링
                        try await Task.sleep(nanoseconds: 60_000_000_000)
                        
                    } catch {
                        continuation.finish(throwing: error)
                        return
                    }
                }
                
                continuation.finish()
            }
        }
    }
    
    private func filterNewEvents(_ events: [DetailedGitHubEvent]) -> [DetailedGitHubEvent] {
        guard let lastEventId = lastEventId else {
            return events
        }
        
        // 마지막으로 받은 이벤트 이후의 새 이벤트만 필터링
        if let lastIndex = events.firstIndex(where: { $0.id == lastEventId }) {
            return Array(events.prefix(lastIndex))
        }
        
        return events
    }
}

// GitHub API 응답을 위한 임시 모델
private struct GitHubRawEvent: Codable {
    let id: String
    let type: String
    let repo: Repository
    let actor: Actor
    let createdAt: String
    
    private enum CodingKeys: String, CodingKey {
        case id, type, repo, actor
        case createdAt = "created_at"
    }
    
    struct Repository: Codable {
        let id: Int
        let name: String
        let url: String
    }
    
    struct Actor: Codable {
        let id: Int
        let login: String
        let avatarUrl: String
        
        private enum CodingKeys: String, CodingKey {
            case id, login
            case avatarUrl = "avatar_url"
        }
    }
}

// SwiftUI View
struct GitHubEventMonitorView: View {
    @StateObject private var service = GitHubRealtimeService()
    @State private var ownerText = "apple"
    @State private var repoText = "swift"
    
    var body: some View {
        NavigationView {
            VStack {
                // 레포지토리 입력
                HStack {
                    TextField("Owner", text: $ownerText)
                        .textFieldStyle(.roundedBorder)
                    
                    Text("/")
                    
                    TextField("Repository", text: $repoText)
                        .textFieldStyle(.roundedBorder)
                }
                .padding()
                
                // 연결 상태
                HStack {
                    Circle()
                        .fill(service.isConnected ? .green : .red)
                        .frame(width: 10, height: 10)
                    
                    Text(service.isConnected ? "연결됨" : "연결 안됨")
                        .font(.caption)
                    
                    Spacer()
                    
                    Button(service.isConnected ? "중지" : "시작") {
                        if service.isConnected {
                            service.stopMonitoring()
                        } else {
                            service.startMonitoring(owner: ownerText, repo: repoText)
                        }
                    }
                    .buttonStyle(.bordered)
                }
                .padding(.horizontal)
                
                // 에러 메시지
                if let error = service.errorMessage {
                    Text(error)
                        .foregroundColor(.red)
                        .font(.caption)
                        .padding(.horizontal)
                }
                
                // 이벤트 타입 필터
                ScrollView(.horizontal, showsIndicators: false) {
                    HStack {
                        ForEach(DetailedGitHubEvent.EventType.allCases, id: \.self) { eventType in
                            Button {
                                service.toggleEventType(eventType)
                            } label: {
                                HStack {
                                    Text(eventType.emoji)
                                    Text(eventType.displayName)
                                }
                                .padding(.horizontal, 12)
                                .padding(.vertical, 6)
                                .background(
                                    RoundedRectangle(cornerRadius: 16)
                                        .fill(service.filteredEventTypes.contains(eventType) ? .blue : .gray.opacity(0.3))
                                )
                                .foregroundColor(service.filteredEventTypes.contains(eventType) ? .white : .primary)
                            }
                        }
                    }
                    .padding(.horizontal)
                }
                
                // 이벤트 목록
                List(service.filteredEvents) { event in
                    EventRow(event: event)
                }
            }
            .navigationTitle("GitHub 이벤트 모니터")
        }
    }
}

struct EventRow: View {
    let event: DetailedGitHubEvent
    
    var body: some View {
        HStack {
            Text(event.type.emoji)
                .font(.title2)
            
            VStack(alignment: .leading, spacing: 4) {
                Text("\(event.actor.login) • \(event.type.displayName)")
                    .font(.headline)
                
                Text(event.repo.name)
                    .font(.caption)
                    .foregroundColor(.secondary)
                
                Text(event.formattedDate, style: .relative)
                    .font(.caption2)
                    .foregroundColor(.secondary)
            }
            
            Spacer()
        }
        .padding(.vertical, 4)
    }
}

// 사용 예제
#Preview {
    GitHubEventMonitorView()
}
```

</details>

---

## 🎯 오늘의 핵심 포인트

1. **URLSession.bytes**: HTTP 스트리밍의 기본
2. **WebSocket**: 실시간 양방향 통신
3. **Server-Sent Events**: 서버 푸시 이벤트 처리
4. **에러 처리와 재연결**: 견고한 네트워크 서비스
5. **적응형 스트리밍**: 네트워크 상태에 따른 품질 조절

---

## 📝 다음 학습 미리보기

**Day 10**: 병렬 처리와 성능 최적화 - AsyncSequence의 성능을 극대화하는 고급 최적화 기법을 학습합니다.

**준비사항**: 오늘의 네트워킹 개념을 충분히 실습하고, Swift Concurrency의 TaskGroup과 Actor 개념을 복습하세요.