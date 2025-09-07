# Day 11: 고급 패턴과 아키텍처
**학습 목표**: 복잡한 시스템에서 AsyncSequence 활용 패턴

---

## 📚 오늘의 학습 내용

### 1. Repository 패턴과 AsyncSequence

```swift
import Foundation

// 데이터 소스 추상화
protocol DataRepository {
    associatedtype Element
    func stream() -> AsyncThrowingStream<Element, Error>
    func query(filter: String) -> AsyncThrowingStream<Element, Error>
}

// 실시간 데이터 저장소
class RealtimeDataRepository<T: Codable>: DataRepository {
    typealias Element = T
    
    private let networkService: NetworkService
    private let cacheService: CacheService
    private let syncService: SyncService
    
    init(
        networkService: NetworkService,
        cacheService: CacheService,
        syncService: SyncService
    ) {
        self.networkService = networkService
        self.cacheService = cacheService
        self.syncService = syncService
    }
    
    func stream() -> AsyncThrowingStream<T, Error> {
        AsyncThrowingStream { continuation in
            Task {
                // 1. 캐시된 데이터부터 시작
                if let cachedData = await cacheService.getCachedData(for: T.self) {
                    for item in cachedData {
                        continuation.yield(item)
                    }
                }
                
                // 2. 네트워크 스트림 시작
                do {
                    let networkStream = try await networkService.stream(for: T.self)
                    let syncedStream = await syncService.sync(networkStream)
                    
                    for try await item in syncedStream {
                        // 캐시 업데이트
                        await cacheService.cache(item)
                        continuation.yield(item)
                    }
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
    
    func query(filter: String) -> AsyncThrowingStream<T, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    let filteredStream = try await networkService.query(for: T.self, filter: filter)
                    
                    for try await item in filteredStream {
                        continuation.yield(item)
                    }
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
}

// 네트워크 서비스 인터페이스
protocol NetworkService {
    func stream<T: Codable>(for type: T.Type) async throws -> AsyncThrowingStream<T, Error>
    func query<T: Codable>(for type: T.Type, filter: String) async throws -> AsyncThrowingStream<T, Error>
}

// 캐시 서비스 인터페이스
protocol CacheService {
    func getCachedData<T: Codable>(for type: T.Type) async -> [T]?
    func cache<T: Codable>(_ item: T) async
}

// 동기화 서비스 인터페이스
protocol SyncService {
    func sync<T>(_ stream: AsyncThrowingStream<T, Error>) async -> AsyncThrowingStream<T, Error>
}
```

### 2. MVVM 패턴과 AsyncSequence

```swift
import SwiftUI

// 데이터 모델
struct DataItem: Identifiable, Codable {
    let id: String
    let title: String
    let content: String
    let timestamp: Date
    let category: Category
    
    enum Category: String, CaseIterable, Codable {
        case news = "뉴스"
        case tech = "기술"
        case business = "비즈니스"
        case sports = "스포츠"
    }
}

// ViewModel
@MainActor
class DataStreamViewModel: ObservableObject {
    @Published var items: [DataItem] = []
    @Published var filteredItems: [DataItem] = []
    @Published var isLoading = false
    @Published var error: Error?
    @Published var selectedCategory: DataItem.Category?
    @Published var searchText = ""
    
    private let repository: RealtimeDataRepository<DataItem>
    private var streamTask: Task<Void, Never>?
    private let itemProcessor = ItemProcessor()
    
    init(repository: RealtimeDataRepository<DataItem>) {
        self.repository = repository
        
        // 검색과 필터링 로직
        setupFiltering()
    }
    
    func startStreaming() {
        streamTask = Task { [weak self] in
            guard let self = self else { return }
            
            await MainActor.run {
                self.isLoading = true
                self.error = nil
            }
            
            do {
                let stream = repository.stream()
                let processedStream = stream
                    .filter { $0.timestamp > Date().addingTimeInterval(-86400) } // 24시간 이내
                    .map { await self.itemProcessor.process($0) }
                    .chunked(size: 10)
                
                for try await chunk in processedStream {
                    await MainActor.run {
                        self.items.append(contentsOf: chunk)
                        
                        // 메모리 관리: 최대 1000개까지만 보관
                        if self.items.count > 1000 {
                            self.items.removeFirst(self.items.count - 1000)
                        }
                    }
                }
            } catch {
                await MainActor.run {
                    self.error = error
                }
            }
            
            await MainActor.run {
                self.isLoading = false
            }
        }
    }
    
    func stopStreaming() {
        streamTask?.cancel()
        streamTask = nil
        isLoading = false
    }
    
    private func setupFiltering() {
        // Combine을 사용한 필터링 (실제로는 AsyncSequence로 구현 가능)
        // 간단화를 위해 Published 속성 변경 시 필터링 수행
    }
    
    func refreshData() async {
        stopStreaming()
        items.removeAll()
        startStreaming()
    }
}

actor ItemProcessor {
    private let cache: [String: ProcessedItem] = [:]
    
    func process(_ item: DataItem) async -> ProcessedItem {
        // 복잡한 처리 로직 시뮬레이션
        try? await Task.sleep(nanoseconds: 10_000_000) // 0.01초
        
        return ProcessedItem(
            id: item.id,
            originalTitle: item.title,
            processedContent: await processContent(item.content),
            category: item.category,
            processingTime: Date(),
            originalTimestamp: item.timestamp
        )
    }
    
    private func processContent(_ content: String) async -> String {
        // 텍스트 처리 로직
        return content.uppercased().prefix(100) + "..."
    }
}

struct ProcessedItem: Identifiable {
    let id: String
    let originalTitle: String
    let processedContent: String
    let category: DataItem.Category
    let processingTime: Date
    let originalTimestamp: Date
}
```

### 3. Event Sourcing 패턴

```swift
// 이벤트 기반 아키텍처
protocol Event: Codable {
    var eventId: String { get }
    var timestamp: Date { get }
    var eventType: String { get }
    var aggregateId: String { get }
}

// 구체적인 이벤트들
struct UserCreatedEvent: Event {
    let eventId: String
    let timestamp: Date
    let eventType: String = "UserCreated"
    let aggregateId: String
    
    let username: String
    let email: String
}

struct UserUpdatedEvent: Event {
    let eventId: String
    let timestamp: Date
    let eventType: String = "UserUpdated"
    let aggregateId: String
    
    let updatedFields: [String: String]
}

struct OrderPlacedEvent: Event {
    let eventId: String
    let timestamp: Date
    let eventType: String = "OrderPlaced"
    let aggregateId: String
    
    let userId: String
    let items: [OrderItem]
    let totalAmount: Double
}

struct OrderItem: Codable {
    let productId: String
    let quantity: Int
    let price: Double
}

// 이벤트 스토어
class EventStore {
    private let events: AsyncThrowingStream<Event, Error>
    
    init() {
        self.events = createEventStream()
    }
    
    func eventStream() -> AsyncThrowingStream<Event, Error> {
        events
    }
    
    func eventStream(forAggregate aggregateId: String) -> AsyncThrowingStream<Event, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    for try await event in events {
                        if event.aggregateId == aggregateId {
                            continuation.yield(event)
                        }
                    }
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
    
    func eventStream(ofType eventType: String) -> AsyncThrowingStream<Event, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    for try await event in events {
                        if event.eventType == eventType {
                            continuation.yield(event)
                        }
                    }
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
    
    private func createEventStream() -> AsyncThrowingStream<Event, Error> {
        AsyncThrowingStream { continuation in
            Task {
                // 시뮬레이션된 이벤트 스트림
                let userIds = ["user1", "user2", "user3"]
                let orderIds = ["order1", "order2", "order3"]
                
                while !Task.isCancelled {
                    let eventType = Int.random(in: 0...2)
                    let event: Event
                    
                    switch eventType {
                    case 0:
                        event = UserCreatedEvent(
                            eventId: UUID().uuidString,
                            timestamp: Date(),
                            aggregateId: userIds.randomElement()!,
                            username: "user\(Int.random(in: 1...1000))",
                            email: "user@example.com"
                        )
                    case 1:
                        event = UserUpdatedEvent(
                            eventId: UUID().uuidString,
                            timestamp: Date(),
                            aggregateId: userIds.randomElement()!,
                            updatedFields: ["name": "새이름"]
                        )
                    default:
                        event = OrderPlacedEvent(
                            eventId: UUID().uuidString,
                            timestamp: Date(),
                            aggregateId: orderIds.randomElement()!,
                            userId: userIds.randomElement()!,
                            items: [
                                OrderItem(productId: "prod1", quantity: 2, price: 10.0)
                            ],
                            totalAmount: 20.0
                        )
                    }
                    
                    continuation.yield(event)
                    
                    try await Task.sleep(nanoseconds: UInt64.random(in: 500_000_000...2_000_000_000))
                }
                
                continuation.finish()
            }
        }
    }
}

// 이벤트 프로세서
class EventProcessor {
    private let eventStore: EventStore
    private let projectionUpdater: ProjectionUpdater
    
    init(eventStore: EventStore, projectionUpdater: ProjectionUpdater) {
        self.eventStore = eventStore
        self.projectionUpdater = projectionUpdater
    }
    
    func startProcessing() -> AsyncThrowingStream<ProcessingResult, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    let events = eventStore.eventStream()
                    
                    await withTaskGroup(of: Void.self) { group in
                        for try await event in events {
                            group.addTask { [weak self] in
                                await self?.processEvent(event, continuation: continuation)
                            }
                        }
                    }
                    
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
    
    private func processEvent(
        _ event: Event,
        continuation: AsyncThrowingStream<ProcessingResult, Error>.Continuation
    ) async {
        let startTime = Date()
        
        do {
            // 이벤트 타입별 처리
            switch event.eventType {
            case "UserCreated":
                await projectionUpdater.handleUserCreated(event as! UserCreatedEvent)
            case "UserUpdated":
                await projectionUpdater.handleUserUpdated(event as! UserUpdatedEvent)
            case "OrderPlaced":
                await projectionUpdater.handleOrderPlaced(event as! OrderPlacedEvent)
            default:
                break
            }
            
            let result = ProcessingResult(
                eventId: event.eventId,
                eventType: event.eventType,
                processingTime: Date().timeIntervalSince(startTime),
                success: true,
                error: nil
            )
            
            continuation.yield(result)
        } catch {
            let result = ProcessingResult(
                eventId: event.eventId,
                eventType: event.eventType,
                processingTime: Date().timeIntervalSince(startTime),
                success: false,
                error: error
            )
            
            continuation.yield(result)
        }
    }
}

struct ProcessingResult {
    let eventId: String
    let eventType: String
    let processingTime: TimeInterval
    let success: Bool
    let error: Error?
}

// 프로젝션 업데이터
actor ProjectionUpdater {
    private var userProjections: [String: UserProjection] = [:]
    private var orderProjections: [String: OrderProjection] = [:]
    
    func handleUserCreated(_ event: UserCreatedEvent) {
        userProjections[event.aggregateId] = UserProjection(
            id: event.aggregateId,
            username: event.username,
            email: event.email,
            createdAt: event.timestamp,
            updatedAt: event.timestamp
        )
        print("👤 사용자 프로젝션 생성: \(event.username)")
    }
    
    func handleUserUpdated(_ event: UserUpdatedEvent) {
        if var user = userProjections[event.aggregateId] {
            for (field, value) in event.updatedFields {
                if field == "username" {
                    user.username = value
                }
            }
            user.updatedAt = event.timestamp
            userProjections[event.aggregateId] = user
            print("👤 사용자 프로젝션 업데이트: \(event.aggregateId)")
        }
    }
    
    func handleOrderPlaced(_ event: OrderPlacedEvent) {
        orderProjections[event.aggregateId] = OrderProjection(
            id: event.aggregateId,
            userId: event.userId,
            items: event.items,
            totalAmount: event.totalAmount,
            createdAt: event.timestamp
        )
        print("🛒 주문 프로젝션 생성: \(event.aggregateId) (금액: $\(event.totalAmount))")
    }
    
    func getUserProjection(_ userId: String) -> UserProjection? {
        return userProjections[userId]
    }
    
    func getOrderProjection(_ orderId: String) -> OrderProjection? {
        return orderProjections[orderId]
    }
}

struct UserProjection {
    let id: String
    var username: String
    var email: String
    let createdAt: Date
    var updatedAt: Date
}

struct OrderProjection {
    let id: String
    let userId: String
    let items: [OrderItem]
    let totalAmount: Double
    let createdAt: Date
}
```

### 4. CQRS (Command Query Responsibility Segregation) 패턴

```swift
// 명령(Command) 모델
protocol Command {
    var commandId: String { get }
    var timestamp: Date { get }
}

struct CreateUserCommand: Command {
    let commandId: String = UUID().uuidString
    let timestamp: Date = Date()
    let username: String
    let email: String
}

struct UpdateUserCommand: Command {
    let commandId: String = UUID().uuidString
    let timestamp: Date = Date()
    let userId: String
    let updates: [String: String]
}

struct PlaceOrderCommand: Command {
    let commandId: String = UUID().uuidString
    let timestamp: Date = Date()
    let userId: String
    let items: [OrderItem]
}

// 쿼리(Query) 모델
protocol Query {
    associatedtype Result
    var queryId: String { get }
    var timestamp: Date { get }
}

struct GetUserQuery: Query {
    typealias Result = UserProjection?
    let queryId: String = UUID().uuidString
    let timestamp: Date = Date()
    let userId: String
}

struct GetUserOrdersQuery: Query {
    typealias Result = [OrderProjection]
    let queryId: String = UUID().uuidString
    let timestamp: Date = Date()
    let userId: String
}

struct GetOrdersByDateRangeQuery: Query {
    typealias Result = [OrderProjection]
    let queryId: String = UUID().uuidString
    let timestamp: Date = Date()
    let startDate: Date
    let endDate: Date
}

// 명령 처리기
class CommandHandler {
    private let eventStore: EventStore
    
    init(eventStore: EventStore) {
        self.eventStore = eventStore
    }
    
    func processCommands() -> AsyncThrowingStream<CommandResult, Error> {
        AsyncThrowingStream { continuation in
            Task {
                let commandStream = self.createCommandStream()
                
                do {
                    for try await command in commandStream {
                        let result = await self.handleCommand(command)
                        continuation.yield(result)
                    }
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
    
    private func createCommandStream() -> AsyncThrowingStream<Command, Error> {
        AsyncThrowingStream { continuation in
            Task {
                // 시뮬레이션된 명령 스트림
                while !Task.isCancelled {
                    let commandType = Int.random(in: 0...2)
                    let command: Command
                    
                    switch commandType {
                    case 0:
                        command = CreateUserCommand(
                            username: "user\(Int.random(in: 1...1000))",
                            email: "user@example.com"
                        )
                    case 1:
                        command = UpdateUserCommand(
                            userId: "user\(Int.random(in: 1...3))",
                            updates: ["name": "새이름"]
                        )
                    default:
                        command = PlaceOrderCommand(
                            userId: "user\(Int.random(in: 1...3))",
                            items: [
                                OrderItem(productId: "prod1", quantity: 1, price: 15.0)
                            ]
                        )
                    }
                    
                    continuation.yield(command)
                    
                    try await Task.sleep(nanoseconds: UInt64.random(in: 1_000_000_000...3_000_000_000))
                }
                
                continuation.finish()
            }
        }
    }
    
    private func handleCommand(_ command: Command) async -> CommandResult {
        let startTime = Date()
        
        do {
            switch command {
            case let createUser as CreateUserCommand:
                // 사용자 생성 로직
                try await Task.sleep(nanoseconds: 50_000_000) // 0.05초
                return CommandResult(
                    commandId: command.commandId,
                    commandType: "CreateUser",
                    processingTime: Date().timeIntervalSince(startTime),
                    success: true,
                    error: nil
                )
                
            case let updateUser as UpdateUserCommand:
                // 사용자 업데이트 로직
                try await Task.sleep(nanoseconds: 30_000_000) // 0.03초
                return CommandResult(
                    commandId: command.commandId,
                    commandType: "UpdateUser",
                    processingTime: Date().timeIntervalSince(startTime),
                    success: true,
                    error: nil
                )
                
            case let placeOrder as PlaceOrderCommand:
                // 주문 처리 로직
                try await Task.sleep(nanoseconds: 100_000_000) // 0.1초
                return CommandResult(
                    commandId: command.commandId,
                    commandType: "PlaceOrder",
                    processingTime: Date().timeIntervalSince(startTime),
                    success: true,
                    error: nil
                )
                
            default:
                return CommandResult(
                    commandId: command.commandId,
                    commandType: "Unknown",
                    processingTime: Date().timeIntervalSince(startTime),
                    success: false,
                    error: CQRSError.unknownCommand
                )
            }
        } catch {
            return CommandResult(
                commandId: command.commandId,
                commandType: String(describing: type(of: command)),
                processingTime: Date().timeIntervalSince(startTime),
                success: false,
                error: error
            )
        }
    }
}

// 쿼리 처리기
class QueryHandler {
    private let projectionUpdater: ProjectionUpdater
    
    init(projectionUpdater: ProjectionUpdater) {
        self.projectionUpdater = projectionUpdater
    }
    
    func processQueries() -> AsyncThrowingStream<QueryResult, Error> {
        AsyncThrowingStream { continuation in
            Task {
                let queryStream = self.createQueryStream()
                
                do {
                    for try await query in queryStream {
                        let result = await self.handleQuery(query)
                        continuation.yield(result)
                    }
                    continuation.finish()
                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }
    
    private func createQueryStream() -> AsyncThrowingStream<AnyQuery, Error> {
        AsyncThrowingStream { continuation in
            Task {
                while !Task.isCancelled {
                    let queryType = Int.random(in: 0...2)
                    let query: AnyQuery
                    
                    switch queryType {
                    case 0:
                        query = AnyQuery(GetUserQuery(userId: "user\(Int.random(in: 1...3))"))
                    case 1:
                        query = AnyQuery(GetUserOrdersQuery(userId: "user\(Int.random(in: 1...3))"))
                    default:
                        query = AnyQuery(GetOrdersByDateRangeQuery(
                            startDate: Date().addingTimeInterval(-86400),
                            endDate: Date()
                        ))
                    }
                    
                    continuation.yield(query)
                    
                    try await Task.sleep(nanoseconds: UInt64.random(in: 2_000_000_000...4_000_000_000))
                }
                
                continuation.finish()
            }
        }
    }
    
    private func handleQuery(_ query: AnyQuery) async -> QueryResult {
        let startTime = Date()
        
        // 쿼리 처리 시뮬레이션
        try? await Task.sleep(nanoseconds: UInt64.random(in: 10_000_000...50_000_000))
        
        return QueryResult(
            queryId: query.queryId,
            queryType: query.queryType,
            processingTime: Date().timeIntervalSince(startTime),
            success: true,
            resultCount: Int.random(in: 0...10)
        )
    }
}

// 타입 삭제를 위한 AnyQuery
struct AnyQuery {
    let queryId: String
    let queryType: String
    let timestamp: Date
    
    init<Q: Query>(_ query: Q) {
        self.queryId = query.queryId
        self.queryType = String(describing: type(of: query))
        self.timestamp = query.timestamp
    }
}

struct CommandResult {
    let commandId: String
    let commandType: String
    let processingTime: TimeInterval
    let success: Bool
    let error: Error?
}

struct QueryResult {
    let queryId: String
    let queryType: String
    let processingTime: TimeInterval
    let success: Bool
    let resultCount: Int
}

enum CQRSError: Error {
    case unknownCommand
    case unknownQuery
    case processingFailed
}
```

### 5. Saga 패턴 (분산 트랜잭션)

```swift
// Saga 단계 정의
protocol SagaStep {
    var stepId: String { get }
    var stepName: String { get }
    func execute() async throws
    func compensate() async throws
}

// 주문 처리 Saga 단계들
struct ReserveInventoryStep: SagaStep {
    let stepId = UUID().uuidString
    let stepName = "ReserveInventory"
    let orderId: String
    let items: [OrderItem]
    
    func execute() async throws {
        print("📦 재고 예약 시작: \(orderId)")
        try await Task.sleep(nanoseconds: 100_000_000) // 0.1초
        
        // 재고 부족 시뮬레이션 (10% 확률)
        if Double.random(in: 0...1) < 0.1 {
            throw SagaError.inventoryNotAvailable
        }
        
        print("✅ 재고 예약 완료: \(orderId)")
    }
    
    func compensate() async throws {
        print("🔄 재고 예약 취소: \(orderId)")
        try await Task.sleep(nanoseconds: 50_000_000) // 0.05초
        print("✅ 재고 예약 취소 완료: \(orderId)")
    }
}

struct ProcessPaymentStep: SagaStep {
    let stepId = UUID().uuidString
    let stepName = "ProcessPayment"
    let orderId: String
    let amount: Double
    
    func execute() async throws {
        print("💳 결제 처리 시작: \(orderId) - $\(amount)")
        try await Task.sleep(nanoseconds: 200_000_000) // 0.2초
        
        // 결제 실패 시뮬레이션 (5% 확률)
        if Double.random(in: 0...1) < 0.05 {
            throw SagaError.paymentFailed
        }
        
        print("✅ 결제 처리 완료: \(orderId)")
    }
    
    func compensate() async throws {
        print("🔄 결제 환불 시작: \(orderId)")
        try await Task.sleep(nanoseconds: 100_000_000) // 0.1초
        print("✅ 결제 환불 완료: \(orderId)")
    }
}

struct SendNotificationStep: SagaStep {
    let stepId = UUID().uuidString
    let stepName = "SendNotification"
    let orderId: String
    let userId: String
    
    func execute() async throws {
        print("📧 알림 발송 시작: \(orderId)")
        try await Task.sleep(nanoseconds: 50_000_000) // 0.05초
        print("✅ 알림 발송 완료: \(orderId)")
    }
    
    func compensate() async throws {
        print("🔄 알림 취소: \(orderId)")
        // 알림은 일반적으로 보상 불가능하지만 로깅 등은 가능
        print("✅ 알림 취소 완료: \(orderId)")
    }
}

// Saga 오케스트레이터
class SagaOrchestrator {
    private let steps: [SagaStep]
    private var completedSteps: [SagaStep] = []
    
    init(steps: [SagaStep]) {
        self.steps = steps
    }
    
    func execute() -> AsyncThrowingStream<SagaResult, Error> {
        AsyncThrowingStream { continuation in
            Task {
                var success = true
                var failedStep: SagaStep?
                
                // Forward 실행
                for step in steps {
                    do {
                        let startTime = Date()
                        try await step.execute()
                        completedSteps.append(step)
                        
                        let result = SagaResult(
                            stepId: step.stepId,
                            stepName: step.stepName,
                            processingTime: Date().timeIntervalSince(startTime),
                            success: true,
                            isCompensation: false
                        )
                        
                        continuation.yield(result)
                        
                    } catch {
                        success = false
                        failedStep = step
                        
                        let result = SagaResult(
                            stepId: step.stepId,
                            stepName: step.stepName,
                            processingTime: 0,
                            success: false,
                            isCompensation: false,
                            error: error
                        )
                        
                        continuation.yield(result)
                        break
                    }
                }
                
                // 실패 시 보상 트랜잭션 실행
                if !success {
                    for step in completedSteps.reversed() {
                        do {
                            let startTime = Date()
                            try await step.compensate()
                            
                            let result = SagaResult(
                                stepId: step.stepId,
                                stepName: step.stepName,
                                processingTime: Date().timeIntervalSince(startTime),
                                success: true,
                                isCompensation: true
                            )
                            
                            continuation.yield(result)
                            
                        } catch {
                            let result = SagaResult(
                                stepId: step.stepId,
                                stepName: step.stepName,
                                processingTime: 0,
                                success: false,
                                isCompensation: true,
                                error: error
                            )
                            
                            continuation.yield(result)
                        }
                    }
                }
                
                continuation.finish()
            }
        }
    }
}

struct SagaResult {
    let stepId: String
    let stepName: String
    let processingTime: TimeInterval
    let success: Bool
    let isCompensation: Bool
    let error: Error?
    
    init(stepId: String, stepName: String, processingTime: TimeInterval, success: Bool, isCompensation: Bool, error: Error? = nil) {
        self.stepId = stepId
        self.stepName = stepName
        self.processingTime = processingTime
        self.success = success
        self.isCompensation = isCompensation
        self.error = error
    }
}

enum SagaError: Error, LocalizedError {
    case inventoryNotAvailable
    case paymentFailed
    case notificationFailed
    
    var errorDescription: String? {
        switch self {
        case .inventoryNotAvailable:
            return "재고 부족"
        case .paymentFailed:
            return "결제 실패"
        case .notificationFailed:
            return "알림 발송 실패"
        }
    }
}

// 주문 처리 시스템 통합 예제
class OrderProcessingSystem {
    private let eventStore = EventStore()
    private let projectionUpdater = ProjectionUpdater()
    
    func processOrders() -> AsyncThrowingStream<String, Error> {
        AsyncThrowingStream { continuation in
            Task {
                do {
                    let orderEvents = eventStore.eventStream(ofType: "OrderPlaced")
                    
                    for try await event in orderEvents {
                        if let orderEvent = event as? OrderPlacedEvent {
                            let saga = SagaOrchestrator(steps: [
                                ReserveInventoryStep(orderId: orderEvent.aggregateId, items: orderEvent.items),
                                ProcessPaymentStep(orderId: orderEvent.aggregateId, amount: orderEvent.totalAmount),
                                SendNotificationStep(orderId: orderEvent.aggregateId, userId: orderEvent.userId)
                            ])
                            
                            var sagaSucceeded = true
                            for try await sagaResult in saga.execute() {
                                let status = sagaResult.success ? "✅" : "❌"
                                let phase = sagaResult.isCompensation ? "보상" : "실행"
                                let message = "\(status) [\(phase)] \(sagaResult.stepName): \(String(format: "%.3f", sagaResult.processingTime))초"
                                
                                continuation.yield(message)
                                
                                if !sagaResult.success && !sagaResult.isCompensation {
                                    sagaSucceeded = false
                                }
                            }
                            
                            let finalMessage = sagaSucceeded ? 
                                "🎉 주문 처리 완료: \(orderEvent.aggregateId)" :
                                "💥 주문 처리 실패 및 롤백 완료: \(orderEvent.aggregateId)"
                            
                            continuation.yield(finalMessage)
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

### 6. 통합 시스템 예제

```swift
// 마이크로서비스 오케스트레이션 예제
Task {
    print("🚀 고급 아키텍처 패턴 데모 시작")
    print("=" * 60)
    
    // Event Store와 프로젝션 설정
    let eventStore = EventStore()
    let projectionUpdater = ProjectionUpdater()
    
    // CQRS 설정
    let commandHandler = CommandHandler(eventStore: eventStore)
    let queryHandler = QueryHandler(projectionUpdater: projectionUpdater)
    
    // 이벤트 프로세서 설정
    let eventProcessor = EventProcessor(
        eventStore: eventStore,
        projectionUpdater: projectionUpdater
    )
    
    // 주문 처리 시스템 설정
    let orderSystem = OrderProcessingSystem()
    
    await withTaskGroup(of: Void.self) { group in
        
        // 이벤트 처리
        group.addTask {
            do {
                for try await result in eventProcessor.startProcessing() {
                    if result.success {
                        print("📊 이벤트 처리됨: \(result.eventType) (\(String(format: "%.3f", result.processingTime))초)")
                    } else {
                        print("❌ 이벤트 처리 실패: \(result.eventType)")
                    }
                }
            } catch {
                print("이벤트 처리 오류: \(error)")
            }
        }
        
        // 명령 처리
        group.addTask {
            do {
                for try await result in commandHandler.processCommands() {
                    if result.success {
                        print("⚡ 명령 처리됨: \(result.commandType) (\(String(format: "%.3f", result.processingTime))초)")
                    } else {
                        print("❌ 명령 처리 실패: \(result.commandType)")
                    }
                }
            } catch {
                print("명령 처리 오류: \(error)")
            }
        }
        
        // 쿼리 처리
        group.addTask {
            do {
                for try await result in queryHandler.processQueries() {
                    print("🔍 쿼리 처리됨: \(result.queryType) - 결과 \(result.resultCount)개 (\(String(format: "%.3f", result.processingTime))초)")
                }
            } catch {
                print("쿼리 처리 오류: \(error)")
            }
        }
        
        // 주문 처리 (Saga 패턴)
        group.addTask {
            do {
                for try await message in orderSystem.processOrders() {
                    print("🛒 \(message)")
                }
            } catch {
                print("주문 처리 오류: \(error)")
            }
        }
        
        // 30초 후 종료
        group.addTask {
            try? await Task.sleep(nanoseconds: 30_000_000_000)
            print("\n" + "=" * 60)
            print("🏁 데모 완료")
        }
    }
}
```

---

## 🤔 퀴즈

1. **Repository 패턴에서 AsyncSequence를 사용하는 장점은?**
   - A) 코드가 간단해짐
   - B) 실시간 데이터 스트리밍과 캐싱의 자연스러운 통합
   - C) 메모리 사용량 감소
   - D) 네트워크 속도 향상

2. **MVVM에서 AsyncSequence 스트림을 관리할 때 주의사항은?**
   - A) UI 스레드에서만 처리
   - B) @MainActor 사용과 메모리 누수 방지
   - C) 동기 방식으로만 처리
   - D) 에러 처리 불필요

3. **Event Sourcing에서 AsyncSequence가 적합한 이유는?**
   - A) 빠른 처리 속도
   - B) 이벤트의 시간 순서적 특성과 스트림의 자연스러운 매칭
   - C) 단순한 구현
   - D) 메모리 효율성

<details>
<summary>정답 보기</summary>

1. B) 실시간 데이터 스트리밍과 캐싱의 자연스러운 통합
2. B) @MainActor 사용과 메모리 누수 방지
3. B) 이벤트의 시간 순서적 특성과 스트림의 자연스러운 매칭

</details>

---

## 💡 연습문제

**문제**: 실시간 주문 처리 시스템을 설계해보세요.

**요구사항**:
- 주문 이벤트를 받아서 검증, 처리, 알림을 순차적으로 처리하는 파이프라인
- Repository 패턴으로 데이터 계층 추상화
- CQRS 패턴으로 명령과 쿼리 분리
- Saga 패턴으로 분산 트랜잭션 처리
- 실시간 대시보드를 위한 프로젝션 업데이트

<details>
<summary>해답은 위의 통합 시스템 예제를 참고하세요</summary>

위에서 구현한 `OrderProcessingSystem`이 이 요구사항을 모두 포함하고 있습니다.

주요 구성요소:
- **Event Store**: 이벤트 소싱
- **Saga Orchestrator**: 분산 트랜잭션 처리
- **Projection Updater**: 실시간 대시보드용 데이터
- **CQRS**: 명령과 쿼리 분리
- **Repository Pattern**: 데이터 계층 추상화

</details>

---

## 🎯 오늘의 핵심 포인트

1. **Repository 패턴**: 데이터 소스 추상화와 실시간 스트림 통합
2. **MVVM**: AsyncSequence와 SwiftUI의 효과적인 연동
3. **Event Sourcing**: 이벤트 기반 아키텍처 구현
4. **CQRS**: 명령과 쿼리의 책임 분리
5. **Saga 패턴**: 분산 트랜잭션 관리

---

## 📝 다음 학습 미리보기

**Day 12**: 테스팅과 디버깅 - AsyncSequence의 테스트 작성과 디버깅 기법을 학습합니다.

**준비사항**: 오늘의 고급 패턴들을 충분히 이해하고, XCTest 프레임워크 기본 사용법을 복습하세요.