# Day 14: 최종 프로젝트와 총정리
**학습 목표**: 전체 과정 통합 및 마스터 수준 달성

---

## 🎉 2주 과정 완주를 축하합니다!

오늘은 AsyncSequence & AsyncStream 마스터 과정의 마지막 날입니다. 최종 프로젝트를 통해 그동안 학습한 모든 기술을 종합적으로 활용하고, 진정한 전문가로 거듭나보겠습니다.

---

## 🚀 최종 프로젝트: 멀티미디어 스트리밍 플랫폼

### 프로젝트 개요

실시간 영상, 오디오, 데이터를 통합 처리하는 고성능 스트리밍 플랫폼을 구현합니다. 이 프로젝트는 다음과 같은 고급 기능들을 포함합니다:

- 적응형 스트리밍 (네트워크 상태에 따른 품질 조절)
- 실시간 채팅과 상호작용
- 라이브 스트림 분석 및 통계
- 멀티캐스트 지원
- 오프라인 캐싱
- 성능 모니터링 대시보드

### 1. 핵심 도메인 모델

```swift
import SwiftUI
import AVFoundation
import Network
import Combine

// MARK: - 핵심 데이터 모델

struct StreamContent: Identifiable, Codable {
    let id: String
    let title: String
    let description: String
    let creatorId: String
    let creatorName: String
    let thumbnailURL: URL
    let duration: TimeInterval?
    let isLive: Bool
    let viewerCount: Int
    let category: Category
    let quality: [QualityOption]
    let startTime: Date
    let tags: [String]
    
    enum Category: String, Codable, CaseIterable {
        case gaming = "게임"
        case music = "음악"
        case education = "교육"
        case entertainment = "엔터테인먼트"
        case sports = "스포츠"
        case news = "뉴스"
        
        var icon: String {
            switch self {
            case .gaming: return "gamecontroller.fill"
            case .music: return "music.note"
            case .education: return "book.fill"
            case .entertainment: return "tv.fill"
            case .sports: return "sportscourt.fill"
            case .news: return "newspaper.fill"
            }
        }
        
        var color: Color {
            switch self {
            case .gaming: return .purple
            case .music: return .pink
            case .education: return .blue
            case .entertainment: return .orange
            case .sports: return .green
            case .news: return .red
            }
        }
    }
    
    struct QualityOption: Codable, Identifiable {
        let id = UUID()
        let resolution: String
        let bitrate: Int
        let fps: Int
        let streamURL: URL
        
        var displayName: String {
            "\(resolution) (\(bitrate/1000)Kbps)"
        }
        
        enum CodingKeys: String, CodingKey {
            case resolution, bitrate, fps, streamURL
        }
    }
}

struct ChatMessage: Identifiable, Codable {
    let id: String
    let streamId: String
    let userId: String
    let username: String
    let message: String
    let timestamp: Date
    let type: MessageType
    let badges: [Badge]
    
    enum MessageType: String, Codable {
        case normal = "normal"
        case system = "system"
        case moderator = "moderator"
        case donation = "donation"
        case reaction = "reaction"
    }
    
    struct Badge: Codable {
        let type: BadgeType
        let name: String
        
        enum BadgeType: String, Codable {
            case subscriber = "subscriber"
            case moderator = "moderator"
            case vip = "vip"
            case verified = "verified"
        }
    }
}

struct StreamMetrics: Codable {
    let streamId: String
    let timestamp: Date
    let viewerCount: Int
    let bitrate: Int
    let fps: Double
    let droppedFrames: Int
    let bufferHealth: Double
    let networkLatency: TimeInterval
    let cpuUsage: Double
    let memoryUsage: Double
    
    var qualityScore: Double {
        let bitrateScore = min(Double(bitrate) / 5000.0, 1.0) * 0.3
        let fpsScore = min(fps / 60.0, 1.0) * 0.2
        let droppedFrameScore = max(0, 1.0 - Double(droppedFrames) / 100.0) * 0.2
        let bufferScore = bufferHealth * 0.15
        let latencyScore = max(0, 1.0 - networkLatency / 0.5) * 0.15
        
        return bitrateScore + fpsScore + droppedFrameScore + bufferScore + latencyScore
    }
}
```

### 2. 고급 스트리밍 엔진

```swift
// MARK: - 적응형 스트리밍 엔진

class AdaptiveStreamingEngine: ObservableObject {
    @Published var currentQuality: StreamContent.QualityOption?
    @Published var bufferHealth: Double = 1.0
    @Published var isBuffering = false
    @Published var networkCondition: NetworkCondition = .good
    
    private let networkMonitor = NWPathMonitor()
    private let qualitySelector = QualitySelector()
    private let bufferManager = BufferManager()
    private let metricsCollector = StreamMetricsCollector()
    
    enum NetworkCondition: String, CaseIterable {
        case excellent = "최고"
        case good = "좋음"
        case fair = "보통"
        case poor = "나쁨"
        
        var recommendedBitrate: Int {
            switch self {
            case .excellent: return 5000000  // 5Mbps
            case .good: return 2500000       // 2.5Mbps
            case .fair: return 1000000       // 1Mbps
            case .poor: return 500000        // 500Kbps
            }
        }
        
        var color: Color {
            switch self {
            case .excellent: return .green
            case .good: return .blue
            case .fair: return .orange
            case .poor: return .red
            }
        }
    }
    
    func startAdaptiveStreaming(
        content: StreamContent
    ) -> AsyncThrowingStream<StreamingUpdate, Error> {
        AsyncThrowingStream { continuation in
            Task { [weak self] in
                guard let self = self else { return }
                
                await self.initializeStreaming(content: content)
                
                // 네트워크 모니터링 시작
                let networkStream = self.monitorNetworkConditions()
                let metricsStream = self.collectStreamingMetrics(streamId: content.id)
                let bufferStream = self.monitorBufferHealth()
                
                await withTaskGroup(of: Void.self) { group in
                    // 네트워크 조건 모니터링
                    group.addTask { [weak self] in
                        for await condition in networkStream {
                            await self?.handleNetworkConditionChange(
                                condition: condition,
                                content: content,
                                continuation: continuation
                            )
                        }
                    }
                    
                    // 스트리밍 메트릭스 수집
                    group.addTask { [weak self] in
                        for await metrics in metricsStream {
                            await self?.handleMetricsUpdate(
                                metrics: metrics,
                                content: content,
                                continuation: continuation
                            )
                        }
                    }
                    
                    // 버퍼 상태 모니터링
                    group.addTask { [weak self] in
                        for await bufferStatus in bufferStream {
                            await self?.handleBufferStatusChange(
                                status: bufferStatus,
                                continuation: continuation
                            )
                        }
                    }
                }
                
                continuation.finish()
            }
        }
    }
    
    private func initializeStreaming(content: StreamContent) async {
        // 초기 품질 선택
        let initialQuality = qualitySelector.selectInitialQuality(
            availableQualities: content.quality,
            networkCondition: networkCondition
        )
        
        await MainActor.run {
            self.currentQuality = initialQuality
        }
    }
    
    private func monitorNetworkConditions() -> AsyncStream<NetworkCondition> {
        AsyncStream { continuation in
            networkMonitor.pathUpdateHandler = { [weak self] path in
                let condition = self?.assessNetworkCondition(path: path) ?? .poor
                continuation.yield(condition)
            }
            
            let queue = DispatchQueue(label: "NetworkMonitor")
            networkMonitor.start(queue: queue)
        }
    }
    
    private func collectStreamingMetrics(streamId: String) -> AsyncStream<StreamMetrics> {
        AsyncStream { continuation in
            Task {
                while !Task.isCancelled {
                    let metrics = await metricsCollector.collectMetrics(streamId: streamId)
                    continuation.yield(metrics)
                    
                    try? await Task.sleep(nanoseconds: 1_000_000_000) // 1초마다
                }
                continuation.finish()
            }
        }
    }
    
    private func monitorBufferHealth() -> AsyncStream<BufferStatus> {
        bufferManager.bufferStatusStream()
    }
    
    private func assessNetworkCondition(path: NWPath) -> NetworkCondition {
        if path.status != .satisfied {
            return .poor
        }
        
        if path.isExpensive {
            return .fair
        }
        
        if path.usesInterfaceType(.wifi) {
            return .excellent
        } else if path.usesInterfaceType(.cellular) {
            return .good
        } else {
            return .fair
        }
    }
    
    private func handleNetworkConditionChange(
        condition: NetworkCondition,
        content: StreamContent,
        continuation: AsyncThrowingStream<StreamingUpdate, Error>.Continuation
    ) async {
        await MainActor.run {
            self.networkCondition = condition
        }
        
        // 네트워크 상태에 따른 품질 조절
        let newQuality = qualitySelector.selectOptimalQuality(
            availableQualities: content.quality,
            networkCondition: condition,
            currentMetrics: await metricsCollector.getCurrentMetrics()
        )
        
        if newQuality?.id != currentQuality?.id {
            await MainActor.run {
                self.currentQuality = newQuality
            }
            
            continuation.yield(.qualityChanged(newQuality))
        }
    }
    
    private func handleMetricsUpdate(
        metrics: StreamMetrics,
        content: StreamContent,
        continuation: AsyncThrowingStream<StreamingUpdate, Error>.Continuation
    ) async {
        // 메트릭스 기반 자동 조절
        if metrics.qualityScore < 0.5 && currentQuality?.bitrate ?? 0 > 1000000 {
            // 품질 점수가 낮으면 품질 다운
            let lowerQuality = qualitySelector.selectLowerQuality(
                availableQualities: content.quality,
                currentQuality: currentQuality
            )
            
            if let lowerQuality = lowerQuality {
                await MainActor.run {
                    self.currentQuality = lowerQuality
                }
                continuation.yield(.qualityChanged(lowerQuality))
            }
        }
        
        continuation.yield(.metricsUpdate(metrics))
    }
    
    private func handleBufferStatusChange(
        status: BufferStatus,
        continuation: AsyncThrowingStream<StreamingUpdate, Error>.Continuation
    ) async {
        await MainActor.run {
            self.bufferHealth = status.healthPercentage
            self.isBuffering = status.isBuffering
        }
        
        continuation.yield(.bufferStatusChanged(status))
    }
}

// 스트리밍 업데이트 타입
enum StreamingUpdate {
    case qualityChanged(StreamContent.QualityOption?)
    case metricsUpdate(StreamMetrics)
    case bufferStatusChanged(BufferStatus)
    case error(Error)
}

// 품질 선택기
class QualitySelector {
    func selectInitialQuality(
        availableQualities: [StreamContent.QualityOption],
        networkCondition: AdaptiveStreamingEngine.NetworkCondition
    ) -> StreamContent.QualityOption? {
        let recommendedBitrate = networkCondition.recommendedBitrate
        
        return availableQualities
            .filter { $0.bitrate <= recommendedBitrate }
            .max { $0.bitrate < $1.bitrate }
    }
    
    func selectOptimalQuality(
        availableQualities: [StreamContent.QualityOption],
        networkCondition: AdaptiveStreamingEngine.NetworkCondition,
        currentMetrics: StreamMetrics?
    ) -> StreamContent.QualityOption? {
        let recommendedBitrate = networkCondition.recommendedBitrate
        
        // 현재 메트릭스 고려
        let adjustedBitrate = if let metrics = currentMetrics {
            Int(Double(recommendedBitrate) * metrics.qualityScore)
        } else {
            recommendedBitrate
        }
        
        return availableQualities
            .filter { $0.bitrate <= adjustedBitrate }
            .max { $0.bitrate < $1.bitrate }
    }
    
    func selectLowerQuality(
        availableQualities: [StreamContent.QualityOption],
        currentQuality: StreamContent.QualityOption?
    ) -> StreamContent.QualityOption? {
        guard let current = currentQuality else { return availableQualities.first }
        
        return availableQualities
            .filter { $0.bitrate < current.bitrate }
            .max { $0.bitrate < $1.bitrate }
    }
}

// 버퍼 관리자
class BufferManager {
    private var bufferLevels: [TimeInterval] = []
    private let targetBufferSize: TimeInterval = 10.0 // 10초
    private let criticalBufferSize: TimeInterval = 2.0 // 2초
    
    func bufferStatusStream() -> AsyncStream<BufferStatus> {
        AsyncStream { continuation in
            Task {
                while !Task.isCancelled {
                    let status = await self.calculateBufferStatus()
                    continuation.yield(status)
                    
                    try? await Task.sleep(nanoseconds: 500_000_000) // 0.5초마다
                }
                continuation.finish()
            }
        }
    }
    
    private func calculateBufferStatus() async -> BufferStatus {
        let currentBufferSize = bufferLevels.reduce(0, +)
        let healthPercentage = min(currentBufferSize / targetBufferSize, 1.0)
        let isBuffering = currentBufferSize < criticalBufferSize
        
        return BufferStatus(
            currentSize: currentBufferSize,
            targetSize: targetBufferSize,
            healthPercentage: healthPercentage,
            isBuffering: isBuffering
        )
    }
}

struct BufferStatus {
    let currentSize: TimeInterval
    let targetSize: TimeInterval
    let healthPercentage: Double
    let isBuffering: Bool
}

// 메트릭스 수집기
actor StreamMetricsCollector {
    private var currentMetrics: StreamMetrics?
    
    func collectMetrics(streamId: String) async -> StreamMetrics {
        // 실제 환경에서는 AVPlayerLayer, 네트워크 상태 등에서 실제 데이터 수집
        let metrics = StreamMetrics(
            streamId: streamId,
            timestamp: Date(),
            viewerCount: Int.random(in: 100...10000),
            bitrate: Int.random(in: 500000...5000000),
            fps: Double.random(in: 24...60),
            droppedFrames: Int.random(in: 0...10),
            bufferHealth: Double.random(in: 0.5...1.0),
            networkLatency: TimeInterval.random(in: 0.01...0.5),
            cpuUsage: Double.random(in: 0.1...0.8),
            memoryUsage: Double.random(in: 0.2...0.9)
        )
        
        currentMetrics = metrics
        return metrics
    }
    
    func getCurrentMetrics() -> StreamMetrics? {
        return currentMetrics
    }
}
```

### 3. 실시간 채팅 시스템

```swift
// MARK: - 고급 실시간 채팅 시스템

class AdvancedChatSystem: ObservableObject {
    @Published var messages: [ChatMessage] = []
    @Published var connectedUsers: Int = 0
    @Published var isConnected = false
    @Published var userRole: UserRole = .viewer
    
    private let chatEngine = ChatEngine()
    private let moderationSystem = ModerationSystem()
    private let emotionAnalyzer = EmotionAnalyzer()
    
    enum UserRole {
        case viewer
        case subscriber
        case moderator
        case broadcaster
        
        var canDeleteMessages: Bool {
            self == .moderator || self == .broadcaster
        }
        
        var canTimeout: Bool {
            self == .moderator || self == .broadcaster
        }
    }
    
    func connectToChat(streamId: String) -> AsyncThrowingStream<ChatEvent, Error> {
        AsyncThrowingStream { continuation in
            Task { [weak self] in
                guard let self = self else { return }
                
                await MainActor.run {
                    self.isConnected = true
                }
                
                await withTaskGroup(of: Void.self) { group in
                    // 메시지 스트림
                    group.addTask { [weak self] in
                        await self?.handleMessageStream(streamId: streamId, continuation: continuation)
                    }
                    
                    // 시스템 이벤트 스트림
                    group.addTask { [weak self] in
                        await self?.handleSystemEvents(streamId: streamId, continuation: continuation)
                    }
                    
                    // 감정 분석 스트림
                    group.addTask { [weak self] in
                        await self?.handleEmotionAnalysis(continuation: continuation)
                    }
                }
                
                await MainActor.run {
                    self.isConnected = false
                }
                continuation.finish()
            }
        }
    }
    
    private func handleMessageStream(
        streamId: String,
        continuation: AsyncThrowingStream<ChatEvent, Error>.Continuation
    ) async {
        do {
            let messageStream = chatEngine.streamMessages(streamId: streamId)
            
            for try await message in messageStream {
                // 메시지 조정 (스팸, 욕설 등 필터링)
                let moderationResult = await moderationSystem.moderateMessage(message)
                
                if moderationResult.isAllowed {
                    await MainActor.run {
                        self.messages.append(message)
                        
                        // 메시지 개수 제한
                        if self.messages.count > 500 {
                            self.messages.removeFirst(100)
                        }
                    }
                    
                    continuation.yield(.messageReceived(message))
                } else {
                    continuation.yield(.messageBlocked(message, moderationResult.reason))
                }
            }
        } catch {
            continuation.finish(throwing: error)
        }
    }
    
    private func handleSystemEvents(
        streamId: String,
        continuation: AsyncThrowingStream<ChatEvent, Error>.Continuation
    ) async {
        let systemStream = chatEngine.streamSystemEvents(streamId: streamId)
        
        for await event in systemStream {
            switch event {
            case .userJoined(let username):
                await MainActor.run {
                    self.connectedUsers += 1
                }
                continuation.yield(.systemEvent(.userJoined(username)))
                
            case .userLeft(let username):
                await MainActor.run {
                    self.connectedUsers = max(0, self.connectedUsers - 1)
                }
                continuation.yield(.systemEvent(.userLeft(username)))
                
            case .donation(let amount, let username):
                continuation.yield(.systemEvent(.donation(amount, username)))
                
            case .follow(let username):
                continuation.yield(.systemEvent(.follow(username)))
            }
        }
    }
    
    private func handleEmotionAnalysis(
        continuation: AsyncThrowingStream<ChatEvent, Error>.Continuation
    ) async {
        let emotionStream = emotionAnalyzer.analyzeEmotions(messages: messages)
        
        for await analysis in emotionStream {
            continuation.yield(.emotionAnalysis(analysis))
        }
    }
    
    func sendMessage(_ content: String, streamId: String) async throws {
        let message = ChatMessage(
            id: UUID().uuidString,
            streamId: streamId,
            userId: "current_user",
            username: "CurrentUser",
            message: content,
            timestamp: Date(),
            type: .normal,
            badges: []
        )
        
        try await chatEngine.sendMessage(message)
    }
}

// 채팅 이벤트
enum ChatEvent {
    case messageReceived(ChatMessage)
    case messageBlocked(ChatMessage, String)
    case systemEvent(SystemEvent)
    case emotionAnalysis(EmotionAnalysis)
}

enum SystemEvent {
    case userJoined(String)
    case userLeft(String)
    case donation(Double, String)
    case follow(String)
}

// 채팅 엔진
class ChatEngine {
    func streamMessages(streamId: String) -> AsyncThrowingStream<ChatMessage, Error> {
        AsyncThrowingStream { continuation in
            Task {
                // 실제로는 WebSocket 연결
                while !Task.isCancelled {
                    let message = generateMockChatMessage(streamId: streamId)
                    continuation.yield(message)
                    
                    // 랜덤 간격
                    let delay = UInt64.random(in: 500_000_000...3_000_000_000)
                    try? await Task.sleep(nanoseconds: delay)
                }
                continuation.finish()
            }
        }
    }
    
    func streamSystemEvents(streamId: String) -> AsyncStream<SystemEvent> {
        AsyncStream { continuation in
            Task {
                while !Task.isCancelled {
                    let events: [SystemEvent] = [
                        .userJoined("User\(Int.random(in: 1...1000))"),
                        .userLeft("User\(Int.random(in: 1...1000))"),
                        .donation(Double.random(in: 1...100), "Donor\(Int.random(in: 1...100))"),
                        .follow("Follower\(Int.random(in: 1...100))")
                    ]
                    
                    let event = events.randomElement()!
                    continuation.yield(event)
                    
                    try? await Task.sleep(nanoseconds: UInt64.random(in: 5_000_000_000...15_000_000_000))
                }
                continuation.finish()
            }
        }
    }
    
    func sendMessage(_ message: ChatMessage) async throws {
        // 실제 메시지 전송 로직
        try await Task.sleep(nanoseconds: 100_000_000) // 0.1초 지연
    }
    
    private func generateMockChatMessage(streamId: String) -> ChatMessage {
        let usernames = ["ChatUser1", "GamerPro", "MusicLover", "StreamFan", "TechGuru"]
        let messages = [
            "안녕하세요!",
            "정말 재미있는 방송이네요 👍",
            "다음에 또 올게요!",
            "실시간으로 보니까 더 재밌어요",
            "질문이 있는데요...",
            "이 게임 어려워 보여요",
            "음질이 정말 좋네요!",
            "팔로우 했어요 💜"
        ]
        
        return ChatMessage(
            id: UUID().uuidString,
            streamId: streamId,
            userId: "user_\(Int.random(in: 1...1000))",
            username: usernames.randomElement()!,
            message: messages.randomElement()!,
            timestamp: Date(),
            type: .normal,
            badges: []
        )
    }
}

// 조정 시스템
class ModerationSystem {
    private let bannedWords = ["spam", "bad", "inappropriate"]
    
    func moderateMessage(_ message: ChatMessage) async -> ModerationResult {
        // 스팸 감지
        if message.message.count > 200 {
            return ModerationResult(isAllowed: false, reason: "메시지가 너무 깁니다")
        }
        
        // 금지어 감지
        for bannedWord in bannedWords {
            if message.message.lowercased().contains(bannedWord) {
                return ModerationResult(isAllowed: false, reason: "부적절한 내용이 포함되어 있습니다")
            }
        }
        
        // 링크 스팸 감지
        if message.message.contains("http") && message.type != .moderator {
            return ModerationResult(isAllowed: false, reason: "링크 공유가 제한되어 있습니다")
        }
        
        return ModerationResult(isAllowed: true, reason: "")
    }
}

struct ModerationResult {
    let isAllowed: Bool
    let reason: String
}

// 감정 분석기
class EmotionAnalyzer {
    func analyzeEmotions(messages: [ChatMessage]) -> AsyncStream<EmotionAnalysis> {
        AsyncStream { continuation in
            Task {
                while !Task.isCancelled {
                    let recentMessages = Array(messages.suffix(50))
                    let analysis = await analyzeRecentMessages(recentMessages)
                    continuation.yield(analysis)
                    
                    try? await Task.sleep(nanoseconds: 10_000_000_000) // 10초마다
                }
                continuation.finish()
            }
        }
    }
    
    private func analyzeRecentMessages(_ messages: [ChatMessage]) async -> EmotionAnalysis {
        // 간단한 감정 분석 (실제로는 ML 모델 사용)
        let positiveKeywords = ["좋아요", "최고", "재미있어요", "👍", "💜", "😊"]
        let negativeKeywords = ["싫어요", "지겨워요", "😞", "😤"]
        
        var positiveCount = 0
        var negativeCount = 0
        
        for message in messages {
            for keyword in positiveKeywords {
                if message.message.contains(keyword) {
                    positiveCount += 1
                }
            }
            
            for keyword in negativeKeywords {
                if message.message.contains(keyword) {
                    negativeCount += 1
                }
            }
        }
        
        let totalEmotions = positiveCount + negativeCount
        let positiveRatio = totalEmotions > 0 ? Double(positiveCount) / Double(totalEmotions) : 0.5
        
        return EmotionAnalysis(
            positiveRatio: positiveRatio,
            negativeRatio: 1.0 - positiveRatio,
            totalMessages: messages.count,
            timestamp: Date()
        )
    }
}

struct EmotionAnalysis {
    let positiveRatio: Double
    let negativeRatio: Double
    let totalMessages: Int
    let timestamp: Date
    
    var overallMood: Mood {
        if positiveRatio > 0.7 {
            return .veryPositive
        } else if positiveRatio > 0.5 {
            return .positive
        } else if positiveRatio > 0.3 {
            return .neutral
        } else {
            return .negative
        }
    }
    
    enum Mood: String, CaseIterable {
        case veryPositive = "매우 긍정적"
        case positive = "긍정적"
        case neutral = "중립"
        case negative = "부정적"
        
        var color: Color {
            switch self {
            case .veryPositive: return .green
            case .positive: return .blue
            case .neutral: return .yellow
            case .negative: return .red
            }
        }
        
        var emoji: String {
            switch self {
            case .veryPositive: return "😄"
            case .positive: return "😊"
            case .neutral: return "😐"
            case .negative: return "😞"
            }
        }
    }
}
```

### 4. 통합 UI 시스템

```swift
// MARK: - 메인 스트리밍 앱

struct StreamingPlatformApp: View {
    @StateObject private var streamingEngine = AdaptiveStreamingEngine()
    @StateObject private var chatSystem = AdvancedChatSystem()
    @StateObject private var dataManager = StreamingDataManager()
    
    @State private var selectedContent: StreamContent?
    @State private var showingPlayerFullScreen = false
    @State private var showingSettings = false
    @State private var showingAnalytics = false
    
    var body: some View {
        NavigationView {
            VStack(spacing: 0) {
                // 상단 네비게이션
                StreamingNavigationBar(
                    onSettingsPressed: { showingSettings = true },
                    onAnalyticsPressed: { showingAnalytics = true }
                )
                
                // 메인 콘텐츠 영역
                GeometryReader { geometry in
                    if let content = selectedContent {
                        StreamingPlayerView(
                            content: content,
                            streamingEngine: streamingEngine,
                            chatSystem: chatSystem,
                            isFullScreen: $showingPlayerFullScreen,
                            geometry: geometry
                        )
                    } else {
                        StreamBrowserView(
                            contents: dataManager.featuredContent,
                            onContentSelected: { content in
                                selectedContent = content
                            }
                        )
                    }
                }
            }
            .sheet(isPresented: $showingSettings) {
                StreamingSettingsView()
            }
            .sheet(isPresented: $showingAnalytics) {
                AnalyticsView(
                    streamingEngine: streamingEngine,
                    chatSystem: chatSystem
                )
            }
        }
        .onAppear {
            dataManager.loadFeaturedContent()
        }
    }
}

// 네비게이션 바
struct StreamingNavigationBar: View {
    let onSettingsPressed: () -> Void
    let onAnalyticsPressed: () -> Void
    
    var body: some View {
        HStack {
            Text("StreamMax")
                .font(.largeTitle)
                .fontWeight(.bold)
                .foregroundColor(.primary)
            
            Spacer()
            
            HStack(spacing: 16) {
                Button {
                    onAnalyticsPressed()
                } label: {
                    Image(systemName: "chart.bar.fill")
                        .font(.title2)
                }
                
                Button {
                    onSettingsPressed()
                } label: {
                    Image(systemName: "gearshape.fill")
                        .font(.title2)
                }
            }
        }
        .padding()
        .background(Color(.systemBackground))
    }
}

// 스트리밍 플레이어 뷰
struct StreamingPlayerView: View {
    let content: StreamContent
    @ObservedObject var streamingEngine: AdaptiveStreamingEngine
    @ObservedObject var chatSystem: AdvancedChatSystem
    @Binding var isFullScreen: Bool
    let geometry: GeometryProxy
    
    @State private var showingQualitySelector = false
    @State private var streamingTask: Task<Void, Never>?
    @State private var chatTask: Task<Void, Never>?
    
    var body: some View {
        HStack(spacing: 0) {
            // 비디오 플레이어 영역
            VStack {
                // 플레이어 컨테이너
                ZStack {
                    Rectangle()
                        .fill(Color.black)
                        .aspectRatio(16/9, contentMode: .fit)
                        .overlay(
                            StreamPlayerOverlay(
                                content: content,
                                streamingEngine: streamingEngine,
                                onQualityPressed: { showingQualitySelector = true },
                                onFullScreenPressed: { isFullScreen.toggle() }
                            )
                        )
                    
                    // 버퍼링 인디케이터
                    if streamingEngine.isBuffering {
                        VStack {
                            ProgressView()
                                .scaleEffect(1.5)
                                .tint(.white)
                            
                            Text("버퍼링 중...")
                                .foregroundColor(.white)
                                .font(.caption)
                        }
                        .background(Color.black.opacity(0.7))
                        .cornerRadius(8)
                        .padding()
                    }
                }
                
                // 스트림 정보 및 컨트롤
                StreamInfoView(
                    content: content,
                    streamingEngine: streamingEngine
                )
                
                Spacer()
            }
            .frame(maxWidth: isFullScreen ? .infinity : geometry.size.width * 0.7)
            
            // 채팅 영역 (전체화면이 아닐 때만)
            if !isFullScreen {
                ChatView(
                    chatSystem: chatSystem,
                    streamId: content.id
                )
                .frame(width: geometry.size.width * 0.3)
            }
        }
        .onAppear {
            startStreaming()
        }
        .onDisappear {
            stopStreaming()
        }
        .sheet(isPresented: $showingQualitySelector) {
            QualitySelectorView(
                qualities: content.quality,
                currentQuality: streamingEngine.currentQuality,
                onQualitySelected: { quality in
                    // 품질 변경 로직
                }
            )
        }
    }
    
    private func startStreaming() {
        // 스트리밍 시작
        streamingTask = Task {
            do {
                for try await update in streamingEngine.startAdaptiveStreaming(content: content) {
                    await handleStreamingUpdate(update)
                }
            } catch {
                print("스트리밍 오류: \(error)")
            }
        }
        
        // 채팅 시작
        chatTask = Task {
            do {
                for try await event in chatSystem.connectToChat(streamId: content.id) {
                    await handleChatEvent(event)
                }
            } catch {
                print("채팅 오류: \(error)")
            }
        }
    }
    
    private func stopStreaming() {
        streamingTask?.cancel()
        chatTask?.cancel()
    }
    
    private func handleStreamingUpdate(_ update: StreamingUpdate) async {
        switch update {
        case .qualityChanged(let quality):
            print("품질 변경: \(quality?.displayName ?? "Unknown")")
            
        case .metricsUpdate(let metrics):
            print("메트릭스 업데이트: 품질 점수 \(metrics.qualityScore)")
            
        case .bufferStatusChanged(let status):
            if status.isBuffering {
                print("버퍼링 시작")
            }
            
        case .error(let error):
            print("스트리밍 오류: \(error)")
        }
    }
    
    private func handleChatEvent(_ event: ChatEvent) async {
        switch event {
        case .messageReceived(let message):
            print("새 채팅 메시지: \(message.message)")
            
        case .messageBlocked(let message, let reason):
            print("메시지 차단됨: \(reason)")
            
        case .systemEvent(let systemEvent):
            switch systemEvent {
            case .userJoined(let username):
                print("\(username)님이 입장했습니다")
            case .donation(let amount, let username):
                print("\(username)님이 $\(amount) 후원했습니다")
            default:
                break
            }
            
        case .emotionAnalysis(let analysis):
            print("채팅 분위기: \(analysis.overallMood.rawValue)")
        }
    }
}

// 플레이어 오버레이
struct StreamPlayerOverlay: View {
    let content: StreamContent
    @ObservedObject var streamingEngine: AdaptiveStreamingEngine
    let onQualityPressed: () -> Void
    let onFullScreenPressed: () -> Void
    
    @State private var showingControls = true
    @State private var hideControlsTask: Task<Void, Never>?
    
    var body: some View {
        ZStack {
            // 컨트롤 표시 영역 (탭하면 컨트롤 토글)
            Rectangle()
                .fill(Color.clear)
                .contentShape(Rectangle())
                .onTapGesture {
                    withAnimation {
                        showingControls.toggle()
                    }
                    
                    if showingControls {
                        scheduleControlsHiding()
                    }
                }
            
            // 컨트롤 오버레이
            if showingControls {
                VStack {
                    // 상단 정보
                    HStack {
                        VStack(alignment: .leading) {
                            HStack {
                                Circle()
                                    .fill(Color.red)
                                    .frame(width: 8, height: 8)
                                
                                Text("LIVE")
                                    .font(.caption)
                                    .fontWeight(.bold)
                                    .foregroundColor(.white)
                            }
                            
                            Text(content.title)
                                .font(.headline)
                                .foregroundColor(.white)
                                .lineLimit(1)
                            
                            Text("\(content.viewerCount) 시청자")
                                .font(.caption)
                                .foregroundColor(.white.opacity(0.8))
                        }
                        
                        Spacer()
                        
                        // 네트워크 상태 및 품질 표시
                        VStack(alignment: .trailing) {
                            HStack {
                                Circle()
                                    .fill(streamingEngine.networkCondition.color)
                                    .frame(width: 8, height: 8)
                                
                                Text(streamingEngine.networkCondition.rawValue)
                                    .font(.caption)
                                    .foregroundColor(.white)
                            }
                            
                            if let quality = streamingEngine.currentQuality {
                                Button {
                                    onQualityPressed()
                                } label: {
                                    Text(quality.displayName)
                                        .font(.caption)
                                        .foregroundColor(.white)
                                        .padding(.horizontal, 8)
                                        .padding(.vertical, 4)
                                        .background(Color.white.opacity(0.2))
                                        .cornerRadius(4)
                                }
                            }
                        }
                    }
                    .padding()
                    
                    Spacer()
                    
                    // 하단 컨트롤
                    HStack {
                        // 버퍼 상태 표시
                        VStack(alignment: .leading) {
                            Text("버퍼: \(Int(streamingEngine.bufferHealth * 100))%")
                                .font(.caption)
                                .foregroundColor(.white)
                            
                            ProgressView(value: streamingEngine.bufferHealth)
                                .progressViewStyle(LinearProgressViewStyle(tint: .white))
                                .frame(width: 100)
                        }
                        
                        Spacer()
                        
                        Button {
                            onFullScreenPressed()
                        } label: {
                            Image(systemName: "arrow.up.left.and.arrow.down.right")
                                .font(.title2)
                                .foregroundColor(.white)
                        }
                    }
                    .padding()
                }
                .background(
                    LinearGradient(
                        colors: [.black.opacity(0.7), .clear, .black.opacity(0.7)],
                        startPoint: .top,
                        endPoint: .bottom
                    )
                )
                .transition(.opacity)
            }
        }
        .onAppear {
            scheduleControlsHiding()
        }
    }
    
    private func scheduleControlsHiding() {
        hideControlsTask?.cancel()
        hideControlsTask = Task {
            try? await Task.sleep(nanoseconds: 3_000_000_000) // 3초 후
            
            if !Task.isCancelled {
                await MainActor.run {
                    withAnimation {
                        showingControls = false
                    }
                }
            }
        }
    }
}

// 스트림 정보 뷰
struct StreamInfoView: View {
    let content: StreamContent
    @ObservedObject var streamingEngine: AdaptiveStreamingEngine
    
    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            HStack {
                VStack(alignment: .leading) {
                    Text(content.title)
                        .font(.title2)
                        .fontWeight(.bold)
                    
                    Text(content.creatorName)
                        .font(.subheadline)
                        .foregroundColor(.secondary)
                }
                
                Spacer()
                
                VStack(alignment: .trailing) {
                    Text("\(content.viewerCount) 시청자")
                        .font(.headline)
                        .fontWeight(.semibold)
                    
                    Text(content.category.rawValue)
                        .font(.caption)
                        .padding(.horizontal, 8)
                        .padding(.vertical, 4)
                        .background(content.category.color.opacity(0.2))
                        .foregroundColor(content.category.color)
                        .cornerRadius(8)
                }
            }
            
            Text(content.description)
                .font(.body)
                .lineLimit(3)
            
            // 태그들
            if !content.tags.isEmpty {
                ScrollView(.horizontal, showsIndicators: false) {
                    HStack {
                        ForEach(content.tags, id: \.self) { tag in
                            Text("#\(tag)")
                                .font(.caption)
                                .padding(.horizontal, 8)
                                .padding(.vertical, 4)
                                .background(Color.secondary.opacity(0.2))
                                .cornerRadius(8)
                        }
                    }
                    .padding(.horizontal, 1)
                }
            }
        }
        .padding()
    }
}

// 채팅 뷰
struct ChatView: View {
    @ObservedObject var chatSystem: AdvancedChatSystem
    let streamId: String
    
    @State private var messageText = ""
    @State private var emotionAnalysis: EmotionAnalysis?
    
    var body: some View {
        VStack(spacing: 0) {
            // 채팅 헤더
            ChatHeader(
                connectedUsers: chatSystem.connectedUsers,
                emotionAnalysis: emotionAnalysis
            )
            
            Divider()
            
            // 메시지 목록
            ScrollViewReader { proxy in
                ScrollView {
                    LazyVStack(spacing: 8) {
                        ForEach(chatSystem.messages) { message in
                            ChatMessageRow(message: message)
                                .id(message.id)
                        }
                    }
                    .padding()
                }
                .onChange(of: chatSystem.messages.count) { _ in
                    if let lastMessage = chatSystem.messages.last {
                        withAnimation(.easeOut(duration: 0.3)) {
                            proxy.scrollTo(lastMessage.id, anchor: .bottom)
                        }
                    }
                }
            }
            
            Divider()
            
            // 메시지 입력
            ChatInputView(
                messageText: $messageText,
                isConnected: chatSystem.isConnected,
                onSend: {
                    Task {
                        try await chatSystem.sendMessage(messageText, streamId: streamId)
                        messageText = ""
                    }
                }
            )
        }
        .background(Color(.systemBackground))
    }
}

// 채팅 헤더
struct ChatHeader: View {
    let connectedUsers: Int
    let emotionAnalysis: EmotionAnalysis?
    
    var body: some View {
        VStack(spacing: 8) {
            HStack {
                Text("채팅")
                    .font(.headline)
                    .fontWeight(.semibold)
                
                Spacer()
                
                Text("\(connectedUsers)명")
                    .font(.caption)
                    .foregroundColor(.secondary)
            }
            
            if let analysis = emotionAnalysis {
                HStack {
                    Text("\(analysis.overallMood.emoji) \(analysis.overallMood.rawValue)")
                        .font(.caption)
                        .foregroundColor(analysis.overallMood.color)
                    
                    Spacer()
                    
                    Text("메시지 \(analysis.totalMessages)개")
                        .font(.caption)
                        .foregroundColor(.secondary)
                }
            }
        }
        .padding()
    }
}

// 채팅 메시지 행
struct ChatMessageRow: View {
    let message: ChatMessage
    
    var body: some View {
        HStack(alignment: .top, spacing: 8) {
            // 사용자 아바타
            Circle()
                .fill(userColor(for: message.userId))
                .frame(width: 24, height: 24)
                .overlay(
                    Text(String(message.username.prefix(1)))
                        .font(.caption2)
                        .fontWeight(.bold)
                        .foregroundColor(.white)
                )
            
            VStack(alignment: .leading, spacing: 2) {
                HStack {
                    Text(message.username)
                        .font(.caption)
                        .fontWeight(.semibold)
                        .foregroundColor(messageTypeColor(message.type))
                    
                    // 뱃지들
                    ForEach(message.badges, id: \.name) { badge in
                        badgeView(for: badge)
                    }
                    
                    Spacer()
                    
                    Text(message.timestamp, style: .time)
                        .font(.caption2)
                        .foregroundColor(.secondary)
                }
                
                Text(message.message)
                    .font(.body)
                    .fixedSize(horizontal: false, vertical: true)
            }
            
            Spacer(minLength: 0)
        }
    }
    
    private func userColor(for userId: String) -> Color {
        let colors: [Color] = [.blue, .green, .orange, .purple, .red, .pink]
        let hash = userId.hash
        return colors[abs(hash) % colors.count]
    }
    
    private func messageTypeColor(_ type: ChatMessage.MessageType) -> Color {
        switch type {
        case .normal: return .primary
        case .system: return .secondary
        case .moderator: return .green
        case .donation: return .yellow
        case .reaction: return .purple
        }
    }
    
    @ViewBuilder
    private func badgeView(for badge: ChatMessage.Badge) -> some View {
        let badgeColor: Color = switch badge.type {
        case .subscriber: return .blue
        case .moderator: return .green
        case .vip: return .purple
        case .verified: return .yellow
        }
        
        Text(badge.name)
            .font(.caption2)
            .padding(.horizontal, 4)
            .padding(.vertical, 1)
            .background(badgeColor.opacity(0.2))
            .foregroundColor(badgeColor)
            .cornerRadius(4)
    }
}

// 채팅 입력 뷰
struct ChatInputView: View {
    @Binding var messageText: String
    let isConnected: Bool
    let onSend: () -> Void
    
    var body: some View {
        HStack {
            TextField("메시지를 입력하세요...", text: $messageText)
                .textFieldStyle(RoundedBorderTextFieldStyle())
                .disabled(!isConnected)
                .onSubmit {
                    if !messageText.isEmpty {
                        onSend()
                    }
                }
            
            Button("전송") {
                onSend()
            }
            .disabled(messageText.isEmpty || !isConnected)
            .buttonStyle(.borderedProminent)
        }
        .padding()
    }
}

// 데이터 관리자
@MainActor
class StreamingDataManager: ObservableObject {
    @Published var featuredContent: [StreamContent] = []
    @Published var isLoading = false
    
    func loadFeaturedContent() {
        isLoading = true
        
        Task {
            // 시뮬레이션된 데이터 로딩
            try? await Task.sleep(nanoseconds: 1_000_000_000)
            
            let mockContent = generateMockStreamContent()
            
            await MainActor.run {
                self.featuredContent = mockContent
                self.isLoading = false
            }
        }
    }
    
    private func generateMockStreamContent() -> [StreamContent] {
        let categories = StreamContent.Category.allCases
        let creators = ["스트리머A", "게이머B", "음악가C", "교육자D", "뉴스E"]
        
        return (0..<20).map { index in
            let category = categories.randomElement()!
            let creator = creators.randomElement()!
            
            let qualities = [
                StreamContent.QualityOption(
                    resolution: "1080p",
                    bitrate: 5000000,
                    fps: 60,
                    streamURL: URL(string: "https://stream.example.com/1080p/\(index)")!
                ),
                StreamContent.QualityOption(
                    resolution: "720p",
                    bitrate: 2500000,
                    fps: 30,
                    streamURL: URL(string: "https://stream.example.com/720p/\(index)")!
                ),
                StreamContent.QualityOption(
                    resolution: "480p",
                    bitrate: 1000000,
                    fps: 30,
                    streamURL: URL(string: "https://stream.example.com/480p/\(index)")!
                )
            ]
            
            return StreamContent(
                id: "stream_\(index)",
                title: "\(category.rawValue) 라이브 스트리밍 #\(index + 1)",
                description: "실시간 \(category.rawValue) 방송입니다. 함께 즐겨요!",
                creatorId: "creator_\(index % 5)",
                creatorName: creator,
                thumbnailURL: URL(string: "https://thumbnails.example.com/\(index).jpg")!,
                duration: nil,
                isLive: true,
                viewerCount: Int.random(in: 50...10000),
                category: category,
                quality: qualities,
                startTime: Date().addingTimeInterval(-Double.random(in: 0...3600)),
                tags: ["라이브", category.rawValue, "실시간"]
            )
        }
    }
}

// 스트림 브라우저 뷰
struct StreamBrowserView: View {
    let contents: [StreamContent]
    let onContentSelected: (StreamContent) -> Void
    
    var body: some View {
        ScrollView {
            LazyVGrid(columns: [
                GridItem(.adaptive(minimum: 300))
            ], spacing: 16) {
                ForEach(contents) { content in
                    StreamContentCard(content: content) {
                        onContentSelected(content)
                    }
                }
            }
            .padding()
        }
        .navigationTitle("라이브 스트림")
    }
}

// 스트림 콘텐츠 카드
struct StreamContentCard: View {
    let content: StreamContent
    let onTapped: () -> Void
    
    var body: some View {
        Button {
            onTapped()
        } label: {
            VStack(alignment: .leading) {
                // 썸네일
                AsyncImage(url: content.thumbnailURL) { image in
                    image
                        .resizable()
                        .aspectRatio(16/9, contentMode: .fill)
                } placeholder: {
                    Rectangle()
                        .fill(Color.gray.opacity(0.3))
                        .aspectRatio(16/9, contentMode: .fill)
                }
                .clipShape(RoundedRectangle(cornerRadius: 8))
                .overlay(alignment: .topLeading) {
                    if content.isLive {
                        HStack {
                            Circle()
                                .fill(Color.red)
                                .frame(width: 8, height: 8)
                            Text("LIVE")
                                .font(.caption2)
                                .fontWeight(.bold)
                        }
                        .foregroundColor(.white)
                        .padding(.horizontal, 8)
                        .padding(.vertical, 4)
                        .background(Color.black.opacity(0.7))
                        .cornerRadius(4)
                        .padding(8)
                    }
                }
                .overlay(alignment: .bottomTrailing) {
                    Text("\(content.viewerCount) 시청자")
                        .font(.caption2)
                        .foregroundColor(.white)
                        .padding(.horizontal, 6)
                        .padding(.vertical, 2)
                        .background(Color.black.opacity(0.7))
                        .cornerRadius(4)
                        .padding(8)
                }
                
                VStack(alignment: .leading, spacing: 4) {
                    Text(content.title)
                        .font(.headline)
                        .lineLimit(2)
                        .multilineTextAlignment(.leading)
                    
                    Text(content.creatorName)
                        .font(.subheadline)
                        .foregroundColor(.secondary)
                    
                    HStack {
                        Label(content.category.rawValue, systemImage: content.category.icon)
                            .font(.caption)
                            .foregroundColor(content.category.color)
                        
                        Spacer()
                        
                        Text(content.startTime, style: .relative)
                            .font(.caption)
                            .foregroundColor(.secondary)
                    }
                }
                .padding(.horizontal, 4)
            }
        }
        .buttonStyle(PlainButtonStyle())
        .background(Color(.systemBackground))
        .cornerRadius(12)
        .shadow(color: .black.opacity(0.1), radius: 2, x: 0, y: 1)
    }
}

// 품질 선택기 뷰
struct QualitySelectorView: View {
    let qualities: [StreamContent.QualityOption]
    let currentQuality: StreamContent.QualityOption?
    let onQualitySelected: (StreamContent.QualityOption) -> Void
    
    @Environment(\.dismiss) private var dismiss
    
    var body: some View {
        NavigationView {
            List {
                ForEach(qualities) { quality in
                    Button {
                        onQualitySelected(quality)
                        dismiss()
                    } label: {
                        HStack {
                            VStack(alignment: .leading) {
                                Text(quality.resolution)
                                    .font(.headline)
                                
                                Text("\(quality.bitrate/1000)Kbps • \(quality.fps)fps")
                                    .font(.caption)
                                    .foregroundColor(.secondary)
                            }
                            
                            Spacer()
                            
                            if quality.id == currentQuality?.id {
                                Image(systemName: "checkmark")
                                    .foregroundColor(.blue)
                            }
                        }
                    }
                    .foregroundColor(.primary)
                }
            }
            .navigationTitle("화질 선택")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button("완료") {
                        dismiss()
                    }
                }
            }
        }
    }
}

// 분석 뷰
struct AnalyticsView: View {
    @ObservedObject var streamingEngine: AdaptiveStreamingEngine
    @ObservedObject var chatSystem: AdvancedChatSystem
    @Environment(\.dismiss) private var dismiss
    
    var body: some View {
        NavigationView {
            ScrollView {
                VStack(spacing: 20) {
                    // 스트리밍 품질 메트릭스
                    StreamingMetricsSection(streamingEngine: streamingEngine)
                    
                    // 채팅 분석
                    ChatAnalyticsSection(chatSystem: chatSystem)
                    
                    // 네트워크 상태
                    NetworkStatusSection(streamingEngine: streamingEngine)
                }
                .padding()
            }
            .navigationTitle("분석")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button("완료") {
                        dismiss()
                    }
                }
            }
        }
    }
}

struct StreamingMetricsSection: View {
    @ObservedObject var streamingEngine: AdaptiveStreamingEngine
    
    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            Text("스트리밍 품질")
                .font(.headline)
            
            VStack(spacing: 8) {
                MetricRow(
                    title: "현재 화질",
                    value: streamingEngine.currentQuality?.displayName ?? "N/A",
                    icon: "tv"
                )
                
                MetricRow(
                    title: "버퍼 상태",
                    value: "\(Int(streamingEngine.bufferHealth * 100))%",
                    icon: "gauge"
                )
                
                MetricRow(
                    title: "네트워크 상태",
                    value: streamingEngine.networkCondition.rawValue,
                    icon: "wifi",
                    valueColor: streamingEngine.networkCondition.color
                )
            }
            .padding()
            .background(Color(.systemGray6))
            .cornerRadius(12)
        }
    }
}

struct ChatAnalyticsSection: View {
    @ObservedObject var chatSystem: AdvancedChatSystem
    
    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            Text("채팅 분석")
                .font(.headline)
            
            VStack(spacing: 8) {
                MetricRow(
                    title: "연결된 사용자",
                    value: "\(chatSystem.connectedUsers)명",
                    icon: "person.2"
                )
                
                MetricRow(
                    title: "총 메시지",
                    value: "\(chatSystem.messages.count)개",
                    icon: "bubble.left"
                )
                
                MetricRow(
                    title: "연결 상태",
                    value: chatSystem.isConnected ? "연결됨" : "연결 안됨",
                    icon: "link",
                    valueColor: chatSystem.isConnected ? .green : .red
                )
            }
            .padding()
            .background(Color(.systemGray6))
            .cornerRadius(12)
        }
    }
}

struct NetworkStatusSection: View {
    @ObservedObject var streamingEngine: AdaptiveStreamingEngine
    
    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            Text("네트워크 상태")
                .font(.headline)
            
            VStack(spacing: 8) {
                HStack {
                    Text("품질 적응형 스트리밍")
                        .font(.body)
                    
                    Spacer()
                    
                    Circle()
                        .fill(Color.green)
                        .frame(width: 8, height: 8)
                    
                    Text("활성")
                        .font(.caption)
                        .foregroundColor(.green)
                }
                
                if streamingEngine.isBuffering {
                    HStack {
                        ProgressView()
                            .scaleEffect(0.8)
                        
                        Text("버퍼링 중...")
                            .font(.caption)
                            .foregroundColor(.secondary)
                        
                        Spacer()
                    }
                }
            }
            .padding()
            .background(Color(.systemGray6))
            .cornerRadius(12)
        }
    }
}

struct MetricRow: View {
    let title: String
    let value: String
    let icon: String
    var valueColor: Color = .primary
    
    var body: some View {
        HStack {
            Image(systemName: icon)
                .foregroundColor(.secondary)
                .frame(width: 20)
            
            Text(title)
                .font(.body)
            
            Spacer()
            
            Text(value)
                .font(.body)
                .fontWeight(.semibold)
                .foregroundColor(valueColor)
        }
    }
}

// 설정 뷰
struct StreamingSettingsView: View {
    @Environment(\.dismiss) private var dismiss
    @State private var preferredQuality = "자동"
    @State private var enableAdaptiveStreaming = true
    @State private var enableChatFilter = true
    @State private var enableNotifications = true
    
    var body: some View {
        NavigationView {
            Form {
                Section("스트리밍") {
                    Picker("기본 화질", selection: $preferredQuality) {
                        Text("자동").tag("자동")
                        Text("1080p").tag("1080p")
                        Text("720p").tag("720p")
                        Text("480p").tag("480p")
                    }
                    
                    Toggle("적응형 스트리밍", isOn: $enableAdaptiveStreaming)
                }
                
                Section("채팅") {
                    Toggle("채팅 필터", isOn: $enableChatFilter)
                    Toggle("알림", isOn: $enableNotifications)
                }
                
                Section("정보") {
                    HStack {
                        Text("버전")
                        Spacer()
                        Text("1.0.0")
                            .foregroundColor(.secondary)
                    }
                }
            }
            .navigationTitle("설정")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button("완료") {
                        dismiss()
                    }
                }
            }
        }
    }
}
```

### 5. 앱 진입점

```swift
// MARK: - 앱 진입점

@main
struct StreamingPlatformMainApp: App {
    var body: some Scene {
        WindowGroup {
            StreamingPlatformApp()
                .preferredColorScheme(nil) // 시스템 설정 따름
        }
    }
}

// 미리보기
#Preview {
    StreamingPlatformApp()
}
```

---

## 🎓 2주 과정 총정리

### 🏆 달성한 역량들

#### 1주차 성과
✅ **AsyncSequence 기본 개념 완전 마스터**  
✅ **AsyncStream 실전 활용 능력**  
✅ **변환 연산자 자유자재 활용**  
✅ **복수 스트림 병합과 결합 기술**  
✅ **커스텀 AsyncIterator 구현 능력**  
✅ **견고한 에러 처리와 취소 메커니즘**  
✅ **실전 프로젝트 완성**  

#### 2주차 성과
✅ **SwiftUI와 AsyncSequence 완벽 통합**  
✅ **실시간 네트워킹과 스트리밍 구현**  
✅ **고급 성능 최적화 기법**  
✅ **엔터프라이즈급 아키텍처 패턴**  
✅ **전문가 수준의 테스팅과 디버깅**  
✅ **프로덕션급 시스템 구현**  
✅ **멀티미디어 스트리밍 플랫폼 완성**  

### 📊 최종 실력 평가

| 영역 | 레벨 | 설명 |
|------|------|------|
| 기초 개념 | ⭐⭐⭐⭐⭐ | AsyncSequence/AsyncStream 완벽 이해 |
| 실무 활용 | ⭐⭐⭐⭐⭐ | 실제 앱에서 바로 적용 가능한 수준 |
| 성능 최적화 | ⭐⭐⭐⭐⭐ | 메모리 관리와 병렬 처리 전문가급 |
| 아키텍처 | ⭐⭐⭐⭐⭐ | 복잡한 시스템 설계 및 구현 능력 |
| 문제 해결 | ⭐⭐⭐⭐⭐ | 디버깅과 테스팅 전문 기술 |

### 🚀 다음 단계 학습 로드맵

#### 단기 목표 (1-3개월)
1. **실제 프로젝트 적용**: 현재 진행 중인 프로젝트에 AsyncSequence 도입
2. **성능 벤치마킹**: 다양한 시나리오에서 성능 측정 및 최적화
3. **커뮤니티 기여**: Stack Overflow, GitHub에서 AsyncSequence 관련 질문 답변

#### 중기 목표 (3-6개월)
1. **오픈소스 기여**: AsyncSequence 관련 라이브러리 개발 또는 기여
2. **기술 블로그 작성**: 학습한 내용을 정리하여 지식 공유
3. **컨퍼런스 발표**: AsyncSequence 관련 세션 발표

#### 장기 목표 (6개월-1년)
1. **전문가 인정**: Swift 커뮤니티에서 AsyncSequence 전문가로 인정
2. **멘토링**: 다른 개발자들에게 AsyncSequence 교육 및 멘토링
3. **혁신적 활용**: AsyncSequence를 활용한 새로운 패러다임 개발

---

## 💡 마지막 도전 과제

**최종 챌린지**: 지금까지 배운 모든 기술을 활용하여 자신만의 혁신적인 AsyncSequence 활용 사례를 만들어보세요!

**아이디어 예시**:
- 실시간 협업 도구 (Google Docs 스타일)
- IoT 기기 모니터링 대시보드
- 실시간 게임 서버
- 금융 데이터 분석 플랫폼
- 교육 플랫폼의 실시간 상호작용

---

## 🎉 수료증

```
┌─────────────────────────────────────────────────┐
│                                                 │
│             🏆 수료증 🏆                        │
│                                                 │
│        AsyncSequence & AsyncStream              │
│             마스터 과정 완주                    │
│                                                 │
│           ⭐ EXPERT LEVEL ⭐                    │
│                                                 │
│    "진정한 AsyncSequence 전문가가 되신 것을     │
│           축하드립니다!"                        │
│                                                 │
│     🚀 앞으로의 개발 여정을 응원합니다! 🚀      │
│                                                 │
└─────────────────────────────────────────────────┘
```

---

## 📚 참고 자료 및 추가 학습

### Apple 공식 문서
- [AsyncSequence Documentation](https://developer.apple.com/documentation/swift/asyncsequence)
- [Swift Concurrency](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)
- [WWDC Sessions on AsyncSequence](https://developer.apple.com/videos/)

### 커뮤니티 자료
- [Swift Forums](https://forums.swift.org/)
- [Swift Evolution Proposals](https://github.com/apple/swift-evolution)
- [AsyncSequence GitHub Topic](https://github.com/topics/asyncsequence)

### 추천 도서
- "Modern Concurrency in Swift" by Raywenderlich
- "Swift in Depth" by Tjeerd in 't Veen
- "iOS App Development with Swift" by Apple

---

## 🙏 마무리 인사

**2주간의 여정을 완주하신 여러분, 정말 고생하셨습니다!**

AsyncSequence와 AsyncStream은 단순한 기술이 아닙니다. 여러분이 앞으로 만들어갈 혁신적인 앱들의 핵심 동력이 될 것입니다. 

이제 여러분은 실시간 데이터 처리의 진정한 전문가입니다. 이 지식을 바탕으로 더 나은 사용자 경험을 제공하고, 더 효율적인 시스템을 구축하며, iOS 개발 커뮤니티에 기여하시기를 바랍니다.

**Keep coding, keep learning, and keep building amazing things!** 🚀

---

*"The best way to predict the future is to create it."* - Alan Kay

앞으로도 계속해서 새로운 기술을 학습하고, 도전하며, 성장하는 개발자가 되시길 응원합니다! 💪✨