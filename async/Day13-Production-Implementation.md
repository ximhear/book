# Day 13: 실제 프로덕션 사례 구현
**학습 목표**: 실제 앱에서 사용할 수 있는 완전한 시스템 구현

---

## 📚 오늘의 학습 내용

### 프로젝트 개요: 실시간 소셜 미디어 플랫폼

오늘은 실제 프로덕션 환경에서 사용할 수 있는 수준의 실시간 소셜 미디어 플랫폼을 구현해보겠습니다. 이 프로젝트는 지금까지 학습한 모든 AsyncSequence 기술을 종합적으로 활용합니다.

### 1. 아키텍처 설계

```swift
import SwiftUI
import Foundation

// MARK: - 도메인 모델

struct Post: Identifiable, Codable, Hashable {
    let id: String
    let authorId: String
    let authorName: String
    let authorAvatar: URL?
    let content: String
    let imageURL: URL?
    let timestamp: Date
    let likes: Int
    let comments: Int
    let shares: Int
    let hashtags: [String]
    
    enum CodingKeys: String, CodingKey {
        case id, authorId, authorName, authorAvatar, content, imageURL, timestamp, likes, comments, shares, hashtags
    }
}

struct Comment: Identifiable, Codable, Hashable {
    let id: String
    let postId: String
    let authorId: String
    let authorName: String
    let content: String
    let timestamp: Date
    let likes: Int
    
    enum CodingKeys: String, CodingKey {
        case id, postId, authorId, authorName, content, timestamp, likes
    }
}

struct User: Identifiable, Codable, Hashable {
    let id: String
    let username: String
    let displayName: String
    let avatar: URL?
    let bio: String?
    let followers: Int
    let following: Int
    let verified: Bool
    
    enum CodingKeys: String, CodingKey {
        case id, username, displayName, avatar, bio, followers, following, verified
    }
}

struct Notification: Identifiable, Codable {
    let id: String
    let userId: String
    let type: NotificationType
    let message: String
    let timestamp: Date
    let read: Bool
    let relatedId: String?
    
    enum NotificationType: String, Codable, CaseIterable {
        case like = "like"
        case comment = "comment"
        case follow = "follow"
        case mention = "mention"
        case share = "share"
        
        var icon: String {
            switch self {
            case .like: return "heart.fill"
            case .comment: return "bubble.left.fill"
            case .follow: return "person.badge.plus"
            case .mention: return "at"
            case .share: return "arrow.2.squarepath"
            }
        }
        
        var color: Color {
            switch self {
            case .like: return .red
            case .comment: return .blue
            case .follow: return .green
            case .mention: return .orange
            case .share: return .purple
            }
        }
    }
}
```

### 2. 네트워크 레이어

```swift
// MARK: - 네트워크 서비스

protocol SocialMediaNetworkService {
    func streamPosts(for category: PostCategory) -> AsyncThrowingStream<[Post], Error>
    func streamComments(for postId: String) -> AsyncThrowingStream<[Comment], Error>
    func streamNotifications(for userId: String) -> AsyncThrowingStream<[Notification], Error>
    func streamUserActivity(userId: String) -> AsyncThrowingStream<UserActivity, Error>
}

enum PostCategory: String, CaseIterable {
    case timeline = "timeline"
    case trending = "trending"
    case following = "following"
    case hashtag = "hashtag"
    
    var displayName: String {
        switch self {
        case .timeline: return "타임라인"
        case .trending: return "인기"
        case .following: return "팔로잉"
        case .hashtag: return "해시태그"
        }
    }
}

struct UserActivity: Codable {
    let userId: String
    let action: Action
    let targetId: String?
    let timestamp: Date
    
    enum Action: String, Codable {
        case post = "post"
        case like = "like"
        case comment = "comment"
        case follow = "follow"
        case share = "share"
    }
}

class RealTimeSocialMediaService: SocialMediaNetworkService, ObservableObject {
    private let baseURL = URL(string: "https://api.socialmedia.example.com")!
    private let session = URLSession.shared
    private let decoder = JSONDecoder()
    
    init() {
        decoder.dateDecodingStrategy = .iso8601
    }
    
    // 실시간 포스트 스트림
    func streamPosts(for category: PostCategory) -> AsyncThrowingStream<[Post], Error> {
        AsyncThrowingStream { continuation in
            Task {
                // 실제 환경에서는 WebSocket 또는 Server-Sent Events 사용
                // 여기서는 폴링으로 시뮬레이션
                while !Task.isCancelled {
                    do {
                        let posts = try await self.generateMockPosts(category: category)
                        continuation.yield(posts)
                        
                        // 카테고리별 다른 업데이트 주기
                        let interval: UInt64 = switch category {
                        case .timeline: 2_000_000_000  // 2초
                        case .trending: 5_000_000_000  // 5초
                        case .following: 3_000_000_000 // 3초
                        case .hashtag: 10_000_000_000  // 10초
                        }
                        
                        try await Task.sleep(nanoseconds: interval)
                        
                    } catch {
                        continuation.finish(throwing: error)
                        return
                    }
                }
                continuation.finish()
            }
        }
    }
    
    // 실시간 댓글 스트림
    func streamComments(for postId: String) -> AsyncThrowingStream<[Comment], Error> {
        AsyncThrowingStream { continuation in
            Task {
                while !Task.isCancelled {
                    do {
                        let comments = try await self.generateMockComments(postId: postId)
                        continuation.yield(comments)
                        
                        try await Task.sleep(nanoseconds: 1_500_000_000) // 1.5초
                        
                    } catch {
                        continuation.finish(throwing: error)
                        return
                    }
                }
                continuation.finish()
            }
        }
    }
    
    // 실시간 알림 스트림
    func streamNotifications(for userId: String) -> AsyncThrowingStream<[Notification], Error> {
        AsyncThrowingStream { continuation in
            Task {
                while !Task.isCancelled {
                    do {
                        let notifications = try await self.generateMockNotifications(userId: userId)
                        continuation.yield(notifications)
                        
                        try await Task.sleep(nanoseconds: 4_000_000_000) // 4초
                        
                    } catch {
                        continuation.finish(throwing: error)
                        return
                    }
                }
                continuation.finish()
            }
        }
    }
    
    // 사용자 활동 스트림
    func streamUserActivity(userId: String) -> AsyncThrowingStream<UserActivity, Error> {
        AsyncThrowingStream { continuation in
            Task {
                while !Task.isCancelled {
                    do {
                        let activity = try await self.generateMockUserActivity(userId: userId)
                        continuation.yield(activity)
                        
                        // 랜덤한 활동 주기
                        let delay = UInt64.random(in: 1_000_000_000...10_000_000_000) // 1-10초
                        try await Task.sleep(nanoseconds: delay)
                        
                    } catch {
                        continuation.finish(throwing: error)
                        return
                    }
                }
                continuation.finish()
            }
        }
    }
    
    // MARK: - Mock 데이터 생성
    
    private func generateMockPosts(category: PostCategory) async throws -> [Post] {
        // 실제로는 네트워크 요청
        try await Task.sleep(nanoseconds: 100_000_000) // 0.1초 네트워크 지연
        
        let authors = ["Alice", "Bob", "Charlie", "Diana", "Eve", "Frank", "Grace"]
        let contents = [
            "오늘 정말 좋은 날씨네요! ☀️",
            "새로운 프로젝트를 시작했어요 🚀",
            "맛있는 커피 한 잔과 함께하는 아침 ☕",
            "SwiftUI로 개발하는 재미 📱",
            "AsyncSequence 정말 유용해요!",
            "실시간 앱 개발 중... 💻",
            "주말 계획 세우기 📝"
        ]
        let hashtags = [["#일상", "#좋은날"], ["#프로젝트", "#개발"], ["#커피", "#모닝"], ["#SwiftUI", "#iOS"], ["#Swift", "#비동기"], ["#개발", "#실시간"], ["#주말", "#계획"]]
        
        let postCount = Int.random(in: 1...3)
        var posts: [Post] = []
        
        for i in 0..<postCount {
            let author = authors.randomElement()!
            let content = contents.randomElement()!
            let postHashtags = hashtags.randomElement()!
            
            let post = Post(
                id: UUID().uuidString,
                authorId: "user_\(author.lowercased())",
                authorName: author,
                authorAvatar: URL(string: "https://avatar.example.com/\(author.lowercased()).jpg"),
                content: content,
                imageURL: Bool.random() ? URL(string: "https://images.example.com/post_\(i).jpg") : nil,
                timestamp: Date().addingTimeInterval(-Double.random(in: 0...3600)),
                likes: Int.random(in: 0...1000),
                comments: Int.random(in: 0...100),
                shares: Int.random(in: 0...50),
                hashtags: postHashtags
            )
            
            posts.append(post)
        }
        
        return posts
    }
    
    private func generateMockComments(postId: String) async throws -> [Comment] {
        try await Task.sleep(nanoseconds: 50_000_000) // 0.05초
        
        let authors = ["User1", "User2", "User3", "User4"]
        let commentTexts = [
            "좋은 글이네요!",
            "동감합니다 👍",
            "더 자세한 내용이 궁금해요",
            "공유 감사합니다",
            "정말 유용한 정보예요"
        ]
        
        let commentCount = Int.random(in: 0...2)
        var comments: [Comment] = []
        
        for _ in 0..<commentCount {
            let comment = Comment(
                id: UUID().uuidString,
                postId: postId,
                authorId: "user_\(Int.random(in: 1...100))",
                authorName: authors.randomElement()!,
                content: commentTexts.randomElement()!,
                timestamp: Date(),
                likes: Int.random(in: 0...50)
            )
            
            comments.append(comment)
        }
        
        return comments
    }
    
    private func generateMockNotifications(userId: String) async throws -> [Notification] {
        try await Task.sleep(nanoseconds: 30_000_000) // 0.03초
        
        let notificationCount = Int.random(in: 0...1)
        var notifications: [Notification] = []
        
        for _ in 0..<notificationCount {
            let type = Notification.NotificationType.allCases.randomElement()!
            let message = switch type {
            case .like: "누군가가 당신의 게시물을 좋아합니다"
            case .comment: "새 댓글이 달렸습니다"
            case .follow: "새로운 팔로워가 생겼습니다"
            case .mention: "누군가가 당신을 언급했습니다"
            case .share: "누군가가 당신의 게시물을 공유했습니다"
            }
            
            let notification = Notification(
                id: UUID().uuidString,
                userId: userId,
                type: type,
                message: message,
                timestamp: Date(),
                read: false,
                relatedId: UUID().uuidString
            )
            
            notifications.append(notification)
        }
        
        return notifications
    }
    
    private func generateMockUserActivity(userId: String) async throws -> UserActivity {
        try await Task.sleep(nanoseconds: 20_000_000) // 0.02초
        
        let actions = UserActivity.Action.allCases
        let action = actions.randomElement()!
        
        return UserActivity(
            userId: userId,
            action: action,
            targetId: action == .post ? nil : UUID().uuidString,
            timestamp: Date()
        )
    }
}

// 네트워크 에러
enum NetworkError: Error, LocalizedError {
    case notConnected
    case serverError(Int)
    case rateLimitExceeded
    case invalidResponse
    case decodingError
    
    var errorDescription: String? {
        switch self {
        case .notConnected:
            return "인터넷 연결을 확인해주세요"
        case .serverError(let code):
            return "서버 오류 (코드: \(code))"
        case .rateLimitExceeded:
            return "요청 제한을 초과했습니다"
        case .invalidResponse:
            return "잘못된 서버 응답"
        case .decodingError:
            return "데이터 파싱 오류"
        }
    }
}
```

### 3. 데이터 관리 레이어

```swift
// MARK: - 데이터 매니저

@MainActor
class SocialMediaDataManager: ObservableObject {
    @Published var posts: [PostCategory: [Post]] = [:]
    @Published var comments: [String: [Comment]] = [:]
    @Published var notifications: [Notification] = []
    @Published var isLoading: [PostCategory: Bool] = [:]
    @Published var errors: [String: Error] = [:]
    
    private let networkService: SocialMediaNetworkService
    private var streamTasks: [String: Task<Void, Never>] = [:]
    private let currentUserId = "current_user"
    
    // 성능 모니터링
    private var performanceMonitor = PerformanceMonitor()
    
    init(networkService: SocialMediaNetworkService = RealTimeSocialMediaService()) {
        self.networkService = networkService
        setupInitialData()
    }
    
    private func setupInitialData() {
        for category in PostCategory.allCases {
            posts[category] = []
            isLoading[category] = false
        }
    }
    
    // 특정 카테고리 포스트 스트리밍 시작
    func startStreamingPosts(category: PostCategory) {
        let taskKey = "posts_\(category.rawValue)"
        
        // 기존 태스크가 있으면 취소
        streamTasks[taskKey]?.cancel()
        
        isLoading[category] = true
        errors.removeValue(forKey: taskKey)
        
        streamTasks[taskKey] = Task { [weak self] in
            guard let self = self else { return }
            
            do {
                let postsStream = self.networkService.streamPosts(for: category)
                
                for try await newPosts in postsStream {
                    // 성능 모니터링
                    self.performanceMonitor.recordDataUpdate(
                        category: category.rawValue,
                        count: newPosts.count
                    )
                    
                    await MainActor.run {
                        self.updatePosts(category: category, newPosts: newPosts)
                        self.isLoading[category] = false
                    }
                }
            } catch {
                await MainActor.run {
                    self.errors[taskKey] = error
                    self.isLoading[category] = false
                }
            }
        }
    }
    
    // 댓글 스트리밍 시작
    func startStreamingComments(postId: String) {
        let taskKey = "comments_\(postId)"
        
        streamTasks[taskKey]?.cancel()
        
        streamTasks[taskKey] = Task { [weak self] in
            guard let self = self else { return }
            
            do {
                let commentsStream = self.networkService.streamComments(for: postId)
                
                for try await newComments in commentsStream {
                    await MainActor.run {
                        self.updateComments(postId: postId, newComments: newComments)
                    }
                }
            } catch {
                await MainActor.run {
                    self.errors[taskKey] = error
                }
            }
        }
    }
    
    // 알림 스트리밍 시작
    func startStreamingNotifications() {
        let taskKey = "notifications"
        
        streamTasks[taskKey]?.cancel()
        
        streamTasks[taskKey] = Task { [weak self] in
            guard let self = self else { return }
            
            do {
                let notificationsStream = self.networkService.streamNotifications(for: self.currentUserId)
                
                for try await newNotifications in notificationsStream {
                    await MainActor.run {
                        self.addNotifications(newNotifications)
                    }
                }
            } catch {
                await MainActor.run {
                    self.errors[taskKey] = error
                }
            }
        }
    }
    
    // 모든 스트리밍 중지
    func stopAllStreaming() {
        for (_, task) in streamTasks {
            task.cancel()
        }
        streamTasks.removeAll()
        
        // 로딩 상태 초기화
        for category in PostCategory.allCases {
            isLoading[category] = false
        }
    }
    
    // MARK: - 데이터 업데이트 로직
    
    private func updatePosts(category: PostCategory, newPosts: [Post]) {
        var existingPosts = posts[category] ?? []
        
        // 중복 제거 및 병합
        for newPost in newPosts {
            if !existingPosts.contains(where: { $0.id == newPost.id }) {
                existingPosts.append(newPost)
            }
        }
        
        // 타임스탬프로 정렬
        existingPosts.sort { $0.timestamp > $1.timestamp }
        
        // 메모리 관리: 최대 200개까지만 보관
        if existingPosts.count > 200 {
            existingPosts = Array(existingPosts.prefix(200))
        }
        
        posts[category] = existingPosts
    }
    
    private func updateComments(postId: String, newComments: [Comment]) {
        var existingComments = comments[postId] ?? []
        
        for newComment in newComments {
            if !existingComments.contains(where: { $0.id == newComment.id }) {
                existingComments.append(newComment)
            }
        }
        
        // 타임스탬프로 정렬 (오래된 것부터)
        existingComments.sort { $0.timestamp < $1.timestamp }
        
        // 메모리 관리: 최대 50개까지만 보관
        if existingComments.count > 50 {
            existingComments = Array(existingComments.suffix(50))
        }
        
        comments[postId] = existingComments
    }
    
    private func addNotifications(_ newNotifications: [Notification]) {
        for notification in newNotifications {
            if !notifications.contains(where: { $0.id == notification.id }) {
                notifications.append(notification)
            }
        }
        
        // 최신순 정렬
        notifications.sort { $0.timestamp > $1.timestamp }
        
        // 메모리 관리: 최대 100개까지만 보관
        if notifications.count > 100 {
            notifications = Array(notifications.prefix(100))
        }
    }
    
    // 성능 통계 가져오기
    func getPerformanceStats() -> PerformanceStats {
        return performanceMonitor.getStats()
    }
}

// 성능 모니터링
class PerformanceMonitor {
    private var updateCounts: [String: Int] = [:]
    private var lastUpdateTimes: [String: Date] = [:]
    private let startTime = Date()
    
    func recordDataUpdate(category: String, count: Int) {
        updateCounts[category, default: 0] += count
        lastUpdateTimes[category] = Date()
    }
    
    func getStats() -> PerformanceStats {
        let totalUpdates = updateCounts.values.reduce(0, +)
        let runtime = Date().timeIntervalSince(startTime)
        let updatesPerSecond = Double(totalUpdates) / runtime
        
        return PerformanceStats(
            totalUpdates: totalUpdates,
            runtime: runtime,
            updatesPerSecond: updatesPerSecond,
            categoryBreakdown: updateCounts
        )
    }
}

struct PerformanceStats {
    let totalUpdates: Int
    let runtime: TimeInterval
    let updatesPerSecond: Double
    let categoryBreakdown: [String: Int]
}
```

### 4. 사용자 인터페이스

```swift
// MARK: - 메인 앱 뷰

struct SocialMediaApp: View {
    @StateObject private var dataManager = SocialMediaDataManager()
    @State private var selectedTab = 0
    @State private var showPerformanceStats = false
    
    var body: some View {
        TabView(selection: $selectedTab) {
            // 타임라인 탭
            PostsFeedView(
                category: .timeline,
                posts: dataManager.posts[.timeline] ?? [],
                isLoading: dataManager.isLoading[.timeline] ?? false,
                onAppear: { dataManager.startStreamingPosts(category: .timeline) }
            )
            .tabItem {
                Image(systemName: "house.fill")
                Text("홈")
            }
            .tag(0)
            
            // 인기 탭
            PostsFeedView(
                category: .trending,
                posts: dataManager.posts[.trending] ?? [],
                isLoading: dataManager.isLoading[.trending] ?? false,
                onAppear: { dataManager.startStreamingPosts(category: .trending) }
            )
            .tabItem {
                Image(systemName: "flame.fill")
                Text("인기")
            }
            .tag(1)
            
            // 알림 탭
            NotificationsView(
                notifications: dataManager.notifications,
                onAppear: { dataManager.startStreamingNotifications() }
            )
            .tabItem {
                Image(systemName: "bell.fill")
                Text("알림")
            }
            .tag(2)
            
            // 프로필 탭
            ProfileView()
                .tabItem {
                    Image(systemName: "person.fill")
                    Text("프로필")
                }
                .tag(3)
        }
        .sheet(isPresented: $showPerformanceStats) {
            PerformanceStatsView(stats: dataManager.getPerformanceStats())
        }
        .toolbar {
            ToolbarItem(placement: .navigationBarTrailing) {
                Button {
                    showPerformanceStats = true
                } label: {
                    Image(systemName: "chart.bar.fill")
                }
            }
        }
        .onDisappear {
            dataManager.stopAllStreaming()
        }
    }
}

// 포스트 피드 뷰
struct PostsFeedView: View {
    let category: PostCategory
    let posts: [Post]
    let isLoading: Bool
    let onAppear: () -> Void
    
    @StateObject private var dataManager = SocialMediaDataManager()
    
    var body: some View {
        NavigationView {
            ScrollView {
                LazyVStack(spacing: 16) {
                    if isLoading && posts.isEmpty {
                        ForEach(0..<3, id: \.self) { _ in
                            PostCardSkeleton()
                        }
                    } else {
                        ForEach(posts) { post in
                            PostCard(
                                post: post,
                                comments: dataManager.comments[post.id] ?? [],
                                onCommentsAppear: {
                                    dataManager.startStreamingComments(postId: post.id)
                                }
                            )
                        }
                    }
                }
                .padding()
            }
            .navigationTitle(category.displayName)
            .refreshable {
                onAppear()
            }
        }
        .onAppear {
            onAppear()
        }
    }
}

// 포스트 카드
struct PostCard: View {
    let post: Post
    let comments: [Comment]
    let onCommentsAppear: () -> Void
    
    @State private var showComments = false
    @State private var isLiked = false
    @State private var likeCount: Int
    
    init(post: Post, comments: [Comment], onCommentsAppear: @escaping () -> Void) {
        self.post = post
        self.comments = comments
        self.onCommentsAppear = onCommentsAppear
        self._likeCount = State(initialValue: post.likes)
    }
    
    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            // 작성자 정보
            HStack {
                AsyncImage(url: post.authorAvatar) { image in
                    image
                        .resizable()
                        .aspectRatio(contentMode: .fill)
                } placeholder: {
                    Circle()
                        .fill(Color.gray.opacity(0.3))
                }
                .frame(width: 40, height: 40)
                .clipShape(Circle())
                
                VStack(alignment: .leading) {
                    Text(post.authorName)
                        .font(.headline)
                    Text(post.timestamp, style: .relative)
                        .font(.caption)
                        .foregroundColor(.secondary)
                }
                
                Spacer()
                
                Button {
                    // 더보기 메뉴
                } label: {
                    Image(systemName: "ellipsis")
                        .foregroundColor(.secondary)
                }
            }
            
            // 포스트 내용
            Text(post.content)
                .font(.body)
            
            // 해시태그
            if !post.hashtags.isEmpty {
                ScrollView(.horizontal, showsIndicators: false) {
                    HStack {
                        ForEach(post.hashtags, id: \.self) { hashtag in
                            Text(hashtag)
                                .font(.caption)
                                .padding(.horizontal, 8)
                                .padding(.vertical, 4)
                                .background(Color.blue.opacity(0.1))
                                .foregroundColor(.blue)
                                .cornerRadius(8)
                        }
                    }
                    .padding(.horizontal, 1)
                }
            }
            
            // 이미지 (있는 경우)
            if let imageURL = post.imageURL {
                AsyncImage(url: imageURL) { image in
                    image
                        .resizable()
                        .aspectRatio(contentMode: .fit)
                } placeholder: {
                    Rectangle()
                        .fill(Color.gray.opacity(0.3))
                        .frame(height: 200)
                }
                .cornerRadius(12)
            }
            
            // 상호작용 버튼들
            HStack {
                Button {
                    isLiked.toggle()
                    likeCount += isLiked ? 1 : -1
                } label: {
                    HStack {
                        Image(systemName: isLiked ? "heart.fill" : "heart")
                            .foregroundColor(isLiked ? .red : .secondary)
                        Text("\(likeCount)")
                            .foregroundColor(.secondary)
                    }
                }
                
                Button {
                    showComments.toggle()
                    if showComments {
                        onCommentsAppear()
                    }
                } label: {
                    HStack {
                        Image(systemName: "bubble.left")
                            .foregroundColor(.secondary)
                        Text("\(post.comments)")
                            .foregroundColor(.secondary)
                    }
                }
                
                Button {
                    // 공유 기능
                } label: {
                    HStack {
                        Image(systemName: "arrow.2.squarepath")
                            .foregroundColor(.secondary)
                        Text("\(post.shares)")
                            .foregroundColor(.secondary)
                    }
                }
                
                Spacer()
                
                Button {
                    // 북마크 기능
                } label: {
                    Image(systemName: "bookmark")
                        .foregroundColor(.secondary)
                }
            }
            .font(.caption)
            
            // 댓글 섹션
            if showComments {
                Divider()
                
                VStack(alignment: .leading, spacing: 8) {
                    Text("댓글 \(comments.count)개")
                        .font(.headline)
                    
                    if comments.isEmpty {
                        Text("아직 댓글이 없습니다")
                            .foregroundColor(.secondary)
                            .italic()
                    } else {
                        ForEach(comments.prefix(3)) { comment in
                            CommentRow(comment: comment)
                        }
                        
                        if comments.count > 3 {
                            Button("댓글 \(comments.count - 3)개 더보기") {
                                // 더 많은 댓글 보기
                            }
                            .font(.caption)
                            .foregroundColor(.blue)
                        }
                    }
                }
            }
        }
        .padding()
        .background(Color(.systemBackground))
        .cornerRadius(16)
        .shadow(color: .black.opacity(0.1), radius: 2, x: 0, y: 1)
    }
}

// 댓글 행
struct CommentRow: View {
    let comment: Comment
    
    var body: some View {
        HStack(alignment: .top) {
            Circle()
                .fill(Color.blue.opacity(0.3))
                .frame(width: 24, height: 24)
                .overlay(
                    Text(String(comment.authorName.prefix(1)))
                        .font(.caption2)
                        .fontWeight(.bold)
                )
            
            VStack(alignment: .leading, spacing: 2) {
                HStack {
                    Text(comment.authorName)
                        .font(.caption)
                        .fontWeight(.semibold)
                    
                    Text(comment.timestamp, style: .relative)
                        .font(.caption2)
                        .foregroundColor(.secondary)
                    
                    Spacer()
                }
                
                Text(comment.content)
                    .font(.caption)
                
                HStack {
                    Button {
                        // 댓글 좋아요
                    } label: {
                        HStack {
                            Image(systemName: "heart")
                            Text("\(comment.likes)")
                        }
                        .font(.caption2)
                        .foregroundColor(.secondary)
                    }
                    
                    Button("답글") {
                        // 답글 달기
                    }
                    .font(.caption2)
                    .foregroundColor(.blue)
                    
                    Spacer()
                }
            }
        }
    }
}

// 알림 뷰
struct NotificationsView: View {
    let notifications: [Notification]
    let onAppear: () -> Void
    
    var body: some View {
        NavigationView {
            ScrollView {
                LazyVStack(spacing: 0) {
                    ForEach(notifications) { notification in
                        NotificationRow(notification: notification)
                        Divider()
                    }
                }
            }
            .navigationTitle("알림")
        }
        .onAppear {
            onAppear()
        }
    }
}

// 알림 행
struct NotificationRow: View {
    let notification: Notification
    
    var body: some View {
        HStack {
            Image(systemName: notification.type.icon)
                .foregroundColor(notification.type.color)
                .frame(width: 24, height: 24)
            
            VStack(alignment: .leading, spacing: 4) {
                Text(notification.message)
                    .font(.body)
                    .fontWeight(notification.read ? .regular : .semibold)
                
                Text(notification.timestamp, style: .relative)
                    .font(.caption)
                    .foregroundColor(.secondary)
            }
            
            Spacer()
            
            if !notification.read {
                Circle()
                    .fill(Color.blue)
                    .frame(width: 8, height: 8)
            }
        }
        .padding()
        .background(notification.read ? Color.clear : Color.blue.opacity(0.05))
    }
}

// 스켈레톤 뷰 (로딩 중)
struct PostCardSkeleton: View {
    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            HStack {
                Circle()
                    .fill(Color.gray.opacity(0.3))
                    .frame(width: 40, height: 40)
                
                VStack(alignment: .leading) {
                    Rectangle()
                        .fill(Color.gray.opacity(0.3))
                        .frame(width: 120, height: 16)
                    Rectangle()
                        .fill(Color.gray.opacity(0.3))
                        .frame(width: 80, height: 12)
                }
                
                Spacer()
            }
            
            Rectangle()
                .fill(Color.gray.opacity(0.3))
                .frame(height: 60)
            
            Rectangle()
                .fill(Color.gray.opacity(0.3))
                .frame(height: 200)
                .cornerRadius(12)
            
            HStack {
                ForEach(0..<3) { _ in
                    Rectangle()
                        .fill(Color.gray.opacity(0.3))
                        .frame(width: 60, height: 16)
                }
                Spacer()
            }
        }
        .padding()
        .background(Color(.systemBackground))
        .cornerRadius(16)
        .shadow(color: .black.opacity(0.1), radius: 2, x: 0, y: 1)
        .redacted(reason: .placeholder)
    }
}

// 성능 통계 뷰
struct PerformanceStatsView: View {
    let stats: PerformanceStats
    @Environment(\.dismiss) private var dismiss
    
    var body: some View {
        NavigationView {
            VStack(spacing: 20) {
                VStack(spacing: 16) {
                    StatCard(
                        title: "총 업데이트 수",
                        value: "\(stats.totalUpdates)",
                        icon: "arrow.clockwise",
                        color: .blue
                    )
                    
                    StatCard(
                        title: "실행 시간",
                        value: String(format: "%.1f초", stats.runtime),
                        icon: "clock",
                        color: .green
                    )
                    
                    StatCard(
                        title: "초당 업데이트",
                        value: String(format: "%.1f", stats.updatesPerSecond),
                        icon: "speedometer",
                        color: .orange
                    )
                }
                
                VStack(alignment: .leading, spacing: 12) {
                    Text("카테고리별 상세")
                        .font(.headline)
                    
                    ForEach(Array(stats.categoryBreakdown.keys.sorted()), id: \.self) { category in
                        HStack {
                            Text(category)
                                .font(.body)
                            
                            Spacer()
                            
                            Text("\(stats.categoryBreakdown[category] ?? 0)")
                                .font(.body)
                                .fontWeight(.semibold)
                        }
                        .padding(.horizontal)
                    }
                }
                .padding()
                .background(Color(.systemGray6))
                .cornerRadius(12)
                
                Spacer()
            }
            .padding()
            .navigationTitle("성능 통계")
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

struct StatCard: View {
    let title: String
    let value: String
    let icon: String
    let color: Color
    
    var body: some View {
        HStack {
            Image(systemName: icon)
                .foregroundColor(color)
                .font(.title2)
            
            VStack(alignment: .leading) {
                Text(title)
                    .font(.caption)
                    .foregroundColor(.secondary)
                
                Text(value)
                    .font(.title2)
                    .fontWeight(.bold)
            }
            
            Spacer()
        }
        .padding()
        .background(Color(.systemBackground))
        .cornerRadius(12)
        .shadow(color: .black.opacity(0.1), radius: 1, x: 0, y: 1)
    }
}

// 프로필 뷰 (간단한 버전)
struct ProfileView: View {
    var body: some View {
        NavigationView {
            VStack {
                Circle()
                    .fill(Color.blue.opacity(0.3))
                    .frame(width: 100, height: 100)
                    .overlay(
                        Text("ME")
                            .font(.title)
                            .fontWeight(.bold)
                    )
                
                Text("내 프로필")
                    .font(.title)
                    .fontWeight(.bold)
                
                Text("@myusername")
                    .font(.subheadline)
                    .foregroundColor(.secondary)
                
                Spacer()
            }
            .padding()
            .navigationTitle("프로필")
        }
    }
}
```

### 5. 앱 진입점

```swift
// MARK: - 앱 진입점

@main
struct RealTimeSocialMediaApp: App {
    var body: some Scene {
        WindowGroup {
            SocialMediaApp()
                .preferredColorScheme(.light) // 또는 사용자 설정에 따라
        }
    }
}

// 미리보기
#Preview {
    SocialMediaApp()
}
```

---

## 🤔 퀴즈

1. **실제 프로덕션 환경에서 AsyncSequence 사용 시 가장 중요한 고려사항은?**
   - A) 코드의 간결성
   - B) 메모리 관리와 성능 최적화
   - C) UI의 화려함
   - D) 개발 속도

2. **대규모 실시간 데이터를 처리할 때 필수적인 패턴은?**
   - A) 모든 데이터를 메모리에 저장
   - B) 페이지네이션과 데이터 제한, 백프레셔 처리
   - C) 동기 처리만 사용
   - D) 캐싱 없이 처리

3. **사용자 경험을 위해 중요한 UI 패턴은?**
   - A) 즉시 모든 데이터 표시
   - B) 스켈레톤 UI, 로딩 상태, 에러 처리
   - C) 단순한 텍스트만 표시
   - D) 새로고침 기능 제거

<details>
<summary>정답 보기</summary>

1. B) 메모리 관리와 성능 최적화
2. B) 페이지네이션과 데이터 제한, 백프레셔 처리
3. B) 스켈레톤 UI, 로딩 상태, 에러 처리

</details>

---

## 💡 연습문제

**문제**: 위의 소셜 미디어 앱에 다음 기능들을 추가해보세요.

**추가할 기능들**:
1. 오프라인 모드 (캐시된 데이터 표시)
2. 검색 기능 (해시태그, 사용자명)
3. 다크모드 지원
4. 접근성 개선
5. 로컬라이제이션 (다국어 지원)

<details>
<summary>구현 힌트</summary>

1. **오프라인 모드**: Core Data나 UserDefaults를 활용한 로컬 캐싱
2. **검색 기능**: 별도의 검색 AsyncSequence와 디바운스 처리
3. **다크모드**: SwiftUI의 `@Environment(\.colorScheme)` 활용
4. **접근성**: `accessibilityLabel`, `accessibilityHint` 등 추가
5. **로컬라이제이션**: `Localizable.strings` 파일과 `NSLocalizedString` 사용

핵심은 기존 AsyncSequence 아키텍처를 유지하면서 새로운 기능들을 통합하는 것입니다.

</details>

---

## 🎯 오늘의 핵심 포인트

1. **실제 프로덕션 고려사항**: 메모리 관리, 성능 모니터링, 에러 처리
2. **사용자 경험**: 로딩 상태, 스켈레톤 UI, 부드러운 전환
3. **확장성**: 모듈화된 아키텍처와 유지보수 가능한 코드
4. **성능 최적화**: 데이터 제한, 적절한 업데이트 주기
5. **견고성**: 네트워크 오류, 메모리 부족 등 예외 상황 대비

---

## 📝 다음 학습 미리보기

**Day 14**: 최종 프로젝트와 총정리 - 멀티미디어 스트리밍 플랫폼을 구현하고 AsyncSequence 마스터 과정을 완성합니다.

**준비사항**: 오늘 구현한 소셜 미디어 앱을 충분히 분석하고, 추가 기능 구현을 시도해보세요. 2주 과정의 모든 내용을 총복습하세요.