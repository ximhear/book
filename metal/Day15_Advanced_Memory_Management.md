# Day 15: Advanced Memory Management in Metal

## Learning Objectives

By the end of this lesson, you will:
- Master Metal's memory model and understand memory heaps
- Implement efficient resource allocation strategies
- Work with sparse resources and virtual textures
- Build resource streaming systems for large datasets
- Apply advanced memory debugging techniques
- Handle memory pressure scenarios in production applications
- Optimize memory usage patterns for different Apple devices

## Introduction: The Foundation of High-Performance Metal

Memory management is the cornerstone of high-performance Metal applications. Unlike higher-level graphics APIs that abstract memory details, Metal provides direct control over GPU memory, enabling unprecedented optimization opportunities. This lesson explores advanced memory management techniques that separate professional Metal developers from beginners.

In production environments, memory management often determines application success. A game that crashes due to memory pressure, a creative tool that stutters during large operations, or a scientific application that cannot process datasets efficiently all stem from inadequate memory management.

## Metal's Memory Architecture Deep Dive

### Understanding Memory Heaps

Metal organizes memory into distinct heaps, each optimized for different usage patterns:

```swift
import Metal
import MetalKit

class AdvancedMemoryManager {
    let device: MTLDevice
    private var heaps: [MTLHeap] = []
    private var resourceTracking: [MTLResource: HeapAllocation] = [:]
    
    struct HeapAllocation {
        let heap: MTLHeap
        let offset: Int
        let size: Int
        let timestamp: TimeInterval
    }
    
    enum HeapType {
        case transient    // Short-lived resources
        case persistent   // Long-lived resources
        case streaming    // Resources that change frequently
        case sparse       // Large, sparsely accessed resources
    }
    
    init(device: MTLDevice) {
        self.device = device
        setupMemoryHeaps()
    }
    
    private func setupMemoryHeaps() {
        // Create specialized heaps for different usage patterns
        createTransientHeap()
        createPersistentHeap()
        createStreamingHeap()
        createSparseHeap()
    }
    
    private func createTransientHeap() {
        let heapDescriptor = MTLHeapDescriptor()
        heapDescriptor.size = 64 * 1024 * 1024  // 64MB for temporary resources
        heapDescriptor.storageMode = .private
        heapDescriptor.cpuCacheMode = .defaultCache
        heapDescriptor.hazardTrackingMode = .tracked
        heapDescriptor.resourceOptions = .storageModePrivate
        heapDescriptor.type = .automatic
        
        guard let heap = device.makeHeap(descriptor: heapDescriptor) else {
            fatalError("Failed to create transient heap")
        }
        
        heap.label = "Transient Resources Heap"
        heaps.append(heap)
    }
    
    private func createPersistentHeap() {
        let heapDescriptor = MTLHeapDescriptor()
        heapDescriptor.size = 256 * 1024 * 1024  // 256MB for long-lived resources
        heapDescriptor.storageMode = .private
        heapDescriptor.cpuCacheMode = .defaultCache
        heapDescriptor.hazardTrackingMode = .tracked
        heapDescriptor.resourceOptions = .storageModePrivate
        heapDescriptor.type = .automatic
        
        guard let heap = device.makeHeap(descriptor: heapDescriptor) else {
            fatalError("Failed to create persistent heap")
        }
        
        heap.label = "Persistent Resources Heap"
        heaps.append(heap)
    }
    
    private func createStreamingHeap() {
        let heapDescriptor = MTLHeapDescriptor()
        heapDescriptor.size = 128 * 1024 * 1024  // 128MB for streaming resources
        heapDescriptor.storageMode = .shared
        heapDescriptor.cpuCacheMode = .writeCombined
        heapDescriptor.hazardTrackingMode = .tracked
        heapDescriptor.resourceOptions = [.storageModeShared, .cpuCacheModeWriteCombined]
        heapDescriptor.type = .automatic
        
        guard let heap = device.makeHeap(descriptor: heapDescriptor) else {
            fatalError("Failed to create streaming heap")
        }
        
        heap.label = "Streaming Resources Heap"
        heaps.append(heap)
    }
    
    private func createSparseHeap() {
        // Check for sparse texture support
        guard device.supportsFamily(.apple5) else {
            print("Sparse textures not supported on this device")
            return
        }
        
        let heapDescriptor = MTLHeapDescriptor()
        heapDescriptor.size = 1024 * 1024 * 1024  // 1GB virtual space
        heapDescriptor.storageMode = .private
        heapDescriptor.cpuCacheMode = .defaultCache
        heapDescriptor.hazardTrackingMode = .tracked
        heapDescriptor.resourceOptions = .storageModePrivate
        heapDescriptor.type = .sparse
        
        guard let heap = device.makeHeap(descriptor: heapDescriptor) else {
            print("Failed to create sparse heap")
            return
        }
        
        heap.label = "Sparse Resources Heap"
        heaps.append(heap)
    }
}
```

### Memory Storage Modes and Cache Modes

Understanding storage modes is crucial for optimal performance:

```swift
extension AdvancedMemoryManager {
    
    func createOptimalBuffer(
        size: Int,
        usage: MTLResourceUsage,
        accessPattern: BufferAccessPattern
    ) -> MTLBuffer? {
        
        let storageMode: MTLStorageMode
        let cpuCacheMode: MTLCPUCacheMode
        
        switch accessPattern {
        case .gpuReadOnly:
            // GPU only access - fastest for GPU
            storageMode = .private
            cpuCacheMode = .defaultCache
            
        case .cpuWriteGpuRead:
            // CPU writes once, GPU reads multiple times
            storageMode = .shared
            cpuCacheMode = .writeCombined
            
        case .cpuReadGpuWrite:
            // GPU writes, CPU reads back (rare but useful for readback)
            storageMode = .shared
            cpuCacheMode = .defaultCache
            
        case .frequentCpuAccess:
            // Frequent CPU access required
            storageMode = .shared
            cpuCacheMode = .defaultCache
            
        case .managedMemory:
            // Automatically managed between CPU and GPU
            storageMode = .managed
            cpuCacheMode = .defaultCache
        }
        
        // Find appropriate heap
        guard let heap = findOptimalHeap(
            size: size,
            storageMode: storageMode,
            usage: usage
        ) else {
            // Fallback to device allocation
            return device.makeBuffer(length: size, options: [
                storageMode.resourceOptions,
                cpuCacheMode.resourceOptions
            ])
        }
        
        // Allocate from heap
        let buffer = heap.makeBuffer(
            length: size,
            options: [storageMode.resourceOptions, cpuCacheMode.resourceOptions]
        )
        
        // Track allocation
        if let buffer = buffer {
            trackAllocation(resource: buffer, heap: heap, size: size)
        }
        
        return buffer
    }
    
    enum BufferAccessPattern {
        case gpuReadOnly
        case cpuWriteGpuRead
        case cpuReadGpuWrite
        case frequentCpuAccess
        case managedMemory
    }
    
    private func findOptimalHeap(
        size: Int,
        storageMode: MTLStorageMode,
        usage: MTLResourceUsage
    ) -> MTLHeap? {
        
        // Score each heap based on suitability
        var bestHeap: MTLHeap?
        var bestScore = -1
        
        for heap in heaps {
            guard heap.currentAllocatedSize + size <= heap.size else { continue }
            
            var score = 0
            
            // Storage mode compatibility
            if heap.resourceOptions.contains(storageMode.resourceOptions) {
                score += 10
            }
            
            // Usage pattern matching
            if usage.contains(.read) && heap.label?.contains("Persistent") == true {
                score += 5
            }
            
            if usage.contains(.write) && heap.label?.contains("Streaming") == true {
                score += 5
            }
            
            // Available space score
            let availableSpace = heap.size - heap.currentAllocatedSize
            let spaceRatio = Double(availableSpace) / Double(heap.size)
            score += Int(spaceRatio * 5)
            
            if score > bestScore {
                bestScore = score
                bestHeap = heap
            }
        }
        
        return bestHeap
    }
    
    private func trackAllocation(resource: MTLResource, heap: MTLHeap, size: Int) {
        let allocation = HeapAllocation(
            heap: heap,
            offset: heap.currentAllocatedSize - size,
            size: size,
            timestamp: CFAbsoluteTimeGetCurrent()
        )
        
        resourceTracking[resource] = allocation
    }
}

extension MTLStorageMode {
    var resourceOptions: MTLResourceOptions {
        switch self {
        case .shared: return .storageModeShared
        case .managed: return .storageModeManaged
        case .private: return .storageModePrivate
        case .memoryless: return .storageModeMemoryless
        @unknown default: return .storageModePrivate
        }
    }
}

extension MTLCPUCacheMode {
    var resourceOptions: MTLResourceOptions {
        switch self {
        case .defaultCache: return .cpuCacheModeDefaultCache
        case .writeCombined: return .cpuCacheModeWriteCombined
        @unknown default: return .cpuCacheModeDefaultCache
        }
    }
}
```

## Sparse Resources and Virtual Textures

Sparse resources enable handling massive datasets that exceed physical memory:

```swift
class SparseTextureManager {
    let device: MTLDevice
    private var sparseTextures: [SparseTexture] = []
    private let tileSize: Int = 16384  // 16K tiles
    
    struct SparseTexture {
        let texture: MTLTexture
        let virtualSize: MTLSize
        let tileSize: MTLSize
        var mappedRegions: Set<TileRegion> = []
        let heap: MTLHeap?
    }
    
    struct TileRegion: Hashable {
        let x: Int
        let y: Int
        let level: Int
    }
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func createSparseTexture(
        width: Int,
        height: Int,
        pixelFormat: MTLPixelFormat = .rgba8Unorm,
        mipmapped: Bool = true
    ) -> SparseTexture? {
        
        guard device.supportsFamily(.apple5) else {
            print("Sparse textures not supported")
            return nil
        }
        
        let descriptor = MTLTextureDescriptor()
        descriptor.textureType = .type2D
        descriptor.pixelFormat = pixelFormat
        descriptor.width = width
        descriptor.height = height
        descriptor.depth = 1
        descriptor.arrayLength = 1
        descriptor.mipmapLevelCount = mipmapped ? 
            Int(log2(Double(max(width, height))).rounded(.up)) + 1 : 1
        descriptor.storageMode = .private
        descriptor.usage = [.shaderRead, .shaderWrite]
        descriptor.resourceOptions = .sparseTextures
        
        // Calculate required heap size
        let sizeAndAlign = device.heapTextureSizeAndAlign(descriptor: descriptor)
        
        let heapDescriptor = MTLHeapDescriptor()
        heapDescriptor.size = sizeAndAlign.size
        heapDescriptor.storageMode = .private
        heapDescriptor.type = .sparse
        
        guard let heap = device.makeHeap(descriptor: heapDescriptor) else {
            print("Failed to create sparse heap")
            return nil
        }
        
        guard let texture = heap.makeTexture(descriptor: descriptor) else {
            print("Failed to create sparse texture")
            return nil
        }
        
        let sparseTexture = SparseTexture(
            texture: texture,
            virtualSize: MTLSize(width: width, height: height, depth: 1),
            tileSize: MTLSize(width: tileSize, height: tileSize, depth: 1),
            heap: heap
        )
        
        sparseTextures.append(sparseTexture)
        return sparseTexture
    }
    
    func mapTileRegion(
        sparseTexture: inout SparseTexture,
        region: TileRegion,
        sourceData: Data
    ) -> Bool {
        
        guard let heap = sparseTexture.heap else { return false }
        
        // Calculate tile offset in virtual texture
        let tileX = region.x * sparseTexture.tileSize.width
        let tileY = region.y * sparseTexture.tileSize.height
        
        // Ensure tile is within bounds
        guard tileX < sparseTexture.virtualSize.width &&
              tileY < sparseTexture.virtualSize.height else {
            return false
        }
        
        // Map the tile
        let actualTileWidth = min(sparseTexture.tileSize.width, 
                                sparseTexture.virtualSize.width - tileX)
        let actualTileHeight = min(sparseTexture.tileSize.height,
                                 sparseTexture.virtualSize.height - tileY)
        
        let tileRegion = MTLRegion(
            origin: MTLOrigin(x: tileX, y: tileY, z: 0),
            size: MTLSize(width: actualTileWidth, height: actualTileHeight, depth: 1)
        )
        
        // Copy data to the mapped region
        sourceData.withUnsafeBytes { bytes in
            sparseTexture.texture.replace(
                region: tileRegion,
                mipmapLevel: region.level,
                withBytes: bytes.baseAddress!,
                bytesPerRow: actualTileWidth * 4  // Assuming RGBA8
            )
        }
        
        sparseTexture.mappedRegions.insert(region)
        return true
    }
    
    func unmapTileRegion(
        sparseTexture: inout SparseTexture,
        region: TileRegion
    ) {
        // In Metal, unmapping happens automatically when heap space is reclaimed
        // We just need to track what's mapped
        sparseTexture.mappedRegions.remove(region)
    }
    
    func getMemoryFootprint(sparseTexture: SparseTexture) -> Int {
        let bytesPerPixel = 4  // Assuming RGBA8
        let tileBytes = sparseTexture.tileSize.width * 
                       sparseTexture.tileSize.height * 
                       bytesPerPixel
        
        return sparseTexture.mappedRegions.count * tileBytes
    }
}
```

## Resource Streaming Systems

For applications handling large datasets, streaming systems are essential:

```swift
class ResourceStreamingSystem {
    let device: MTLDevice
    private var streamingQueue: DispatchQueue
    private var activeStreams: [ResourceStream] = []
    private let memoryManager: AdvancedMemoryManager
    
    struct ResourceStream {
        let id: UUID
        let resource: StreamableResource
        var state: StreamState
        let priority: StreamPriority
        var bytesLoaded: Int
        var totalBytes: Int
        let completionHandler: ((Bool) -> Void)?
    }
    
    enum StreamState {
        case pending
        case loading
        case ready
        case failed
        case evicted
    }
    
    enum StreamPriority: Int, Comparable {
        case low = 0
        case normal = 1
        case high = 2
        case critical = 3
        
        static func < (lhs: StreamPriority, rhs: StreamPriority) -> Bool {
            return lhs.rawValue < rhs.rawValue
        }
    }
    
    protocol StreamableResource {
        var dataSize: Int { get }
        var isResident: Bool { get }
        func loadData() async -> Data?
        func unload()
    }
    
    init(device: MTLDevice, memoryManager: AdvancedMemoryManager) {
        self.device = device
        self.memoryManager = memoryManager
        self.streamingQueue = DispatchQueue(
            label: "com.metal.streaming",
            qos: .userInitiated,
            attributes: .concurrent
        )
        
        startMemoryMonitoring()
    }
    
    func streamResource(
        _ resource: StreamableResource,
        priority: StreamPriority = .normal,
        completion: ((Bool) -> Void)? = nil
    ) -> UUID {
        
        let streamId = UUID()
        let stream = ResourceStream(
            id: streamId,
            resource: resource,
            state: .pending,
            priority: priority,
            bytesLoaded: 0,
            totalBytes: resource.dataSize,
            completionHandler: completion
        )
        
        activeStreams.append(stream)
        scheduleStreaming()
        
        return streamId
    }
    
    private func scheduleStreaming() {
        // Sort by priority
        activeStreams.sort { $0.priority > $1.priority }
        
        streamingQueue.async { [weak self] in
            self?.processStreamQueue()
        }
    }
    
    private func processStreamQueue() {
        let pendingStreams = activeStreams.filter { $0.state == .pending }
        let maxConcurrentStreams = 3
        let currentlyStreaming = activeStreams.filter { $0.state == .loading }.count
        
        guard currentlyStreaming < maxConcurrentStreams else { return }
        
        let streamsToStart = min(
            maxConcurrentStreams - currentlyStreaming,
            pendingStreams.count
        )
        
        for i in 0..<streamsToStart {
            if let index = activeStreams.firstIndex(where: { 
                $0.id == pendingStreams[i].id 
            }) {
                activeStreams[index].state = .loading
                loadResourceAsync(streamIndex: index)
            }
        }
    }
    
    private func loadResourceAsync(streamIndex: Int) {
        guard streamIndex < activeStreams.count else { return }
        
        let stream = activeStreams[streamIndex]
        
        Task {
            do {
                guard let data = await stream.resource.loadData() else {
                    await MainActor.run {
                        self.activeStreams[streamIndex].state = .failed
                        stream.completionHandler?(false)
                    }
                    return
                }
                
                // Check memory pressure before allocating
                if await checkMemoryPressure() {
                    await evictLowPriorityResources()
                }
                
                await MainActor.run {
                    self.activeStreams[streamIndex].state = .ready
                    self.activeStreams[streamIndex].bytesLoaded = data.count
                    stream.completionHandler?(true)
                    
                    // Continue processing queue
                    self.scheduleStreaming()
                }
                
            } catch {
                await MainActor.run {
                    self.activeStreams[streamIndex].state = .failed
                    stream.completionHandler?(false)
                }
            }
        }
    }
    
    private func checkMemoryPressure() async -> Bool {
        // Check system memory pressure
        let processInfo = ProcessInfo.processInfo
        
        // Check available physical memory
        var info = mach_task_basic_info()
        var count = mach_msg_type_number_t(MemoryLayout<mach_task_basic_info>.size) / 4
        
        let kerr: kern_return_t = withUnsafeMutablePointer(to: &info) {
            $0.withMemoryRebound(to: integer_t.self, capacity: 1) {
                task_info(mach_task_self_, task_flavor_t(MACH_TASK_BASIC_INFO), $0, &count)
            }
        }
        
        if kerr == KERN_SUCCESS {
            let usedMemory = info.resident_size
            let memoryPressureThreshold: UInt64 = 500 * 1024 * 1024  // 500MB threshold
            return usedMemory > memoryPressureThreshold
        }
        
        return false
    }
    
    private func evictLowPriorityResources() async {
        let evictableStreams = activeStreams.filter { 
            $0.state == .ready && $0.priority == .low 
        }
        
        for stream in evictableStreams.prefix(3) {  // Evict up to 3 low priority resources
            if let index = activeStreams.firstIndex(where: { $0.id == stream.id }) {
                activeStreams[index].resource.unload()
                activeStreams[index].state = .evicted
            }
        }
        
        print("Evicted \(evictableStreams.prefix(3).count) low priority resources due to memory pressure")
    }
    
    private func startMemoryMonitoring() {
        Timer.scheduledTimer(withTimeInterval: 5.0, repeats: true) { _ in
            Task {
                if await self.checkMemoryPressure() {
                    print("Memory pressure detected")
                    await self.evictLowPriorityResources()
                }
            }
        }
    }
    
    func cancelStream(id: UUID) {
        if let index = activeStreams.firstIndex(where: { $0.id == id }) {
            activeStreams[index].resource.unload()
            activeStreams.remove(at: index)
        }
    }
    
    func getStreamingStatistics() -> StreamingStatistics {
        let totalStreams = activeStreams.count
        let readyStreams = activeStreams.filter { $0.state == .ready }.count
        let loadingStreams = activeStreams.filter { $0.state == .loading }.count
        let failedStreams = activeStreams.filter { $0.state == .failed }.count
        
        let totalBytes = activeStreams.reduce(0) { $0 + $1.totalBytes }
        let loadedBytes = activeStreams.reduce(0) { $0 + $1.bytesLoaded }
        
        return StreamingStatistics(
            totalStreams: totalStreams,
            readyStreams: readyStreams,
            loadingStreams: loadingStreams,
            failedStreams: failedStreams,
            totalBytes: totalBytes,
            loadedBytes: loadedBytes,
            memoryEfficiency: totalBytes > 0 ? Double(loadedBytes) / Double(totalBytes) : 0
        )
    }
    
    struct StreamingStatistics {
        let totalStreams: Int
        let readyStreams: Int
        let loadingStreams: Int
        let failedStreams: Int
        let totalBytes: Int
        let loadedBytes: Int
        let memoryEfficiency: Double
    }
}
```

## Memory Debugging Techniques

Professional debugging tools for memory issues:

```swift
class MemoryDebugger {
    let device: MTLDevice
    private var allocations: [AllocationRecord] = []
    private var heapUsage: [String: HeapUsageRecord] = [:]
    private let debugQueue = DispatchQueue(label: "memory.debug", attributes: .concurrent)
    
    struct AllocationRecord {
        let resource: MTLResource
        let size: Int
        let timestamp: TimeInterval
        let stackTrace: [String]
        let category: String
        var isLeaked: Bool = false
    }
    
    struct HeapUsageRecord {
        var totalAllocated: Int = 0
        var currentUsed: Int = 0
        var peakUsage: Int = 0
        var allocationCount: Int = 0
        var fragmentation: Double = 0
    }
    
    init(device: MTLDevice) {
        self.device = device
        setupMemoryWarnings()
    }
    
    func trackAllocation(_ resource: MTLResource, size: Int, category: String = "General") {
        debugQueue.async(flags: .barrier) {
            let record = AllocationRecord(
                resource: resource,
                size: size,
                timestamp: CFAbsoluteTimeGetCurrent(),
                stackTrace: Thread.callStackSymbols,
                category: category
            )
            
            self.allocations.append(record)
            self.updateHeapUsage(category: category, size: size, allocated: true)
            
            if self.allocations.count % 100 == 0 {
                self.checkForLeaks()
            }
        }
    }
    
    func trackDeallocation(_ resource: MTLResource) {
        debugQueue.async(flags: .barrier) {
            if let index = self.allocations.firstIndex(where: { 
                ObjectIdentifier($0.resource) == ObjectIdentifier(resource) 
            }) {
                let record = self.allocations.remove(at: index)
                self.updateHeapUsage(category: record.category, size: record.size, allocated: false)
            }
        }
    }
    
    private func updateHeapUsage(category: String, size: Int, allocated: Bool) {
        if heapUsage[category] == nil {
            heapUsage[category] = HeapUsageRecord()
        }
        
        if allocated {
            heapUsage[category]!.totalAllocated += size
            heapUsage[category]!.currentUsed += size
            heapUsage[category]!.allocationCount += 1
            heapUsage[category]!.peakUsage = max(heapUsage[category]!.peakUsage, 
                                               heapUsage[category]!.currentUsed)
        } else {
            heapUsage[category]!.currentUsed -= size
        }
        
        // Calculate fragmentation
        let total = heapUsage[category]!.totalAllocated
        let current = heapUsage[category]!.currentUsed
        if total > 0 {
            heapUsage[category]!.fragmentation = 1.0 - (Double(current) / Double(total))
        }
    }
    
    private func checkForLeaks() {
        let currentTime = CFAbsoluteTimeGetCurrent()
        let leakThreshold: TimeInterval = 60.0  // 60 seconds
        
        for (index, record) in allocations.enumerated() {
            if currentTime - record.timestamp > leakThreshold && !record.isLeaked {
                allocations[index].isLeaked = true
                reportPotentialLeak(record)
            }
        }
    }
    
    private func reportPotentialLeak(_ record: AllocationRecord) {
        print("⚠️ Potential memory leak detected:")
        print("  Category: \(record.category)")
        print("  Size: \(formatBytes(record.size))")
        print("  Age: \(Int(CFAbsoluteTimeGetCurrent() - record.timestamp))s")
        print("  Stack trace:")
        for (index, frame) in record.stackTrace.prefix(5).enumerated() {
            print("    \(index): \(frame)")
        }
        print("")
    }
    
    func generateMemoryReport() -> MemoryReport {
        return debugQueue.sync {
            let totalAllocations = allocations.count
            let totalMemory = allocations.reduce(0) { $0 + $1.size }
            let leakedAllocations = allocations.filter { $0.isLeaked }
            let leakedMemory = leakedAllocations.reduce(0) { $0 + $1.size }
            
            var categoryBreakdown: [String: CategoryReport] = [:]
            for (category, usage) in heapUsage {
                categoryBreakdown[category] = CategoryReport(
                    allocations: usage.allocationCount,
                    currentMemory: usage.currentUsed,
                    peakMemory: usage.peakUsage,
                    fragmentation: usage.fragmentation
                )
            }
            
            return MemoryReport(
                totalAllocations: totalAllocations,
                totalMemory: totalMemory,
                leakedAllocations: leakedAllocations.count,
                leakedMemory: leakedMemory,
                categoryBreakdown: categoryBreakdown,
                timestamp: Date()
            )
        }
    }
    
    func printDetailedReport() {
        let report = generateMemoryReport()
        
        print("=== Metal Memory Debug Report ===")
        print("Generated: \(report.timestamp)")
        print("Total Allocations: \(report.totalAllocations)")
        print("Total Memory: \(formatBytes(report.totalMemory))")
        print("Leaked Allocations: \(report.leakedAllocations)")
        print("Leaked Memory: \(formatBytes(report.leakedMemory))")
        print("")
        
        print("Category Breakdown:")
        for (category, categoryReport) in report.categoryBreakdown {
            print("  \(category):")
            print("    Allocations: \(categoryReport.allocations)")
            print("    Current: \(formatBytes(categoryReport.currentMemory))")
            print("    Peak: \(formatBytes(categoryReport.peakMemory))")
            print("    Fragmentation: \(String(format: "%.2f%%", categoryReport.fragmentation * 100))")
        }
    }
    
    private func formatBytes(_ bytes: Int) -> String {
        let formatter = ByteCountFormatter()
        formatter.countStyle = .memory
        return formatter.string(fromByteCount: Int64(bytes))
    }
    
    private func setupMemoryWarnings() {
        NotificationCenter.default.addObserver(
            forName: UIApplication.didReceiveMemoryWarningNotification,
            object: nil,
            queue: .main
        ) { _ in
            print("🚨 Memory warning received - generating report")
            self.printDetailedReport()
        }
    }
    
    struct MemoryReport {
        let totalAllocations: Int
        let totalMemory: Int
        let leakedAllocations: Int
        let leakedMemory: Int
        let categoryBreakdown: [String: CategoryReport]
        let timestamp: Date
    }
    
    struct CategoryReport {
        let allocations: Int
        let currentMemory: Int
        let peakMemory: Int
        let fragmentation: Double
    }
}
```

## Memory Pressure Handling

Sophisticated memory pressure handling for production applications:

```swift
class MemoryPressureManager {
    static let shared = MemoryPressureManager()
    
    private let memorySource: DispatchSourceMemoryPressure
    private var pressureHandlers: [PressureHandler] = []
    private var currentPressureLevel: MemoryPressureLevel = .normal
    
    enum MemoryPressureLevel {
        case normal
        case warning
        case urgent
        case critical
    }
    
    struct PressureHandler {
        let level: MemoryPressureLevel
        let priority: Int
        let handler: () -> Int  // Returns bytes freed
        let description: String
    }
    
    private init() {
        memorySource = DispatchSource.makeMemoryPressureSource(
            eventMask: [.normal, .warning, .urgent, .critical],
            queue: .global(qos: .userInitiated)
        )
        
        setupMemoryMonitoring()
    }
    
    private func setupMemoryMonitoring() {
        memorySource.setEventHandler { [weak self] in
            guard let self = self else { return }
            
            let event = self.memorySource.mask
            
            if event.contains(.critical) {
                self.currentPressureLevel = .critical
            } else if event.contains(.urgent) {
                self.currentPressureLevel = .urgent
            } else if event.contains(.warning) {
                self.currentPressureLevel = .warning
            } else {
                self.currentPressureLevel = .normal
            }
            
            self.handleMemoryPressure()
        }
        
        memorySource.resume()
    }
    
    func registerPressureHandler(
        level: MemoryPressureLevel,
        priority: Int,
        description: String,
        handler: @escaping () -> Int
    ) {
        let pressureHandler = PressureHandler(
            level: level,
            priority: priority,
            handler: handler,
            description: description
        )
        
        pressureHandlers.append(pressureHandler)
        pressureHandlers.sort { $0.priority > $1.priority }
    }
    
    private func handleMemoryPressure() {
        print("📊 Memory pressure level: \(currentPressureLevel)")
        
        let applicableHandlers = pressureHandlers.filter { 
            handler in
            switch (currentPressureLevel, handler.level) {
            case (.critical, _):
                return true
            case (.urgent, .urgent), (.urgent, .warning):
                return true
            case (.warning, .warning):
                return true
            default:
                return false
            }
        }
        
        var totalBytesFreed = 0
        
        for handler in applicableHandlers {
            let bytesFreed = handler.handler()
            totalBytesFreed += bytesFreed
            
            print("🧹 \(handler.description): freed \(formatBytes(bytesFreed))")
            
            // Check if we've freed enough memory for warning/urgent levels
            if currentPressureLevel != .critical && totalBytesFreed > 50 * 1024 * 1024 {
                break
            }
        }
        
        print("🧹 Total memory freed: \(formatBytes(totalBytesFreed))")
    }
    
    private func formatBytes(_ bytes: Int) -> String {
        let formatter = ByteCountFormatter()
        formatter.countStyle = .memory
        return formatter.string(fromByteCount: Int64(bytes))
    }
}

// Example usage in a Metal application
class MetalApplicationMemoryManager {
    let device: MTLDevice
    let advancedManager: AdvancedMemoryManager
    let streamingSystem: ResourceStreamingSystem
    
    private var textureCache: [String: MTLTexture] = [:]
    private var bufferPool: [MTLBuffer] = []
    private var temporaryResources: [MTLResource] = []
    
    init(device: MTLDevice) {
        self.device = device
        self.advancedManager = AdvancedMemoryManager(device: device)
        self.streamingSystem = ResourceStreamingSystem(device: device, memoryManager: advancedManager)
        
        setupMemoryPressureHandlers()
    }
    
    private func setupMemoryPressureHandlers() {
        // Clear texture cache on warning
        MemoryPressureManager.shared.registerPressureHandler(
            level: .warning,
            priority: 3,
            description: "Clear texture cache"
        ) { [weak self] in
            guard let self = self else { return 0 }
            
            let bytesFreed = self.textureCache.values.reduce(0) { total, texture in
                return total + self.estimateTextureSize(texture)
            }
            
            self.textureCache.removeAll()
            return bytesFreed
        }
        
        // Return buffers to pool on urgent
        MemoryPressureManager.shared.registerPressureHandler(
            level: .urgent,
            priority: 2,
            description: "Clear buffer pool"
        ) { [weak self] in
            guard let self = self else { return 0 }
            
            let bytesFreed = self.bufferPool.reduce(0) { $0 + $1.length }
            self.bufferPool.removeAll()
            return bytesFreed
        }
        
        // Release temporary resources on critical
        MemoryPressureManager.shared.registerPressureHandler(
            level: .critical,
            priority: 1,
            description: "Release temporary resources"
        ) { [weak self] in
            guard let self = self else { return 0 }
            
            var bytesFreed = 0
            
            for resource in self.temporaryResources {
                if let texture = resource as? MTLTexture {
                    bytesFreed += self.estimateTextureSize(texture)
                } else if let buffer = resource as? MTLBuffer {
                    bytesFreed += buffer.length
                }
            }
            
            self.temporaryResources.removeAll()
            return bytesFreed
        }
    }
    
    private func estimateTextureSize(_ texture: MTLTexture) -> Int {
        let bytesPerPixel: Int
        
        switch texture.pixelFormat {
        case .rgba8Unorm, .rgba8Unorm_srgb, .bgra8Unorm, .bgra8Unorm_srgb:
            bytesPerPixel = 4
        case .rg8Unorm:
            bytesPerPixel = 2
        case .r8Unorm:
            bytesPerPixel = 1
        case .rgba16Float:
            bytesPerPixel = 8
        case .rgba32Float:
            bytesPerPixel = 16
        default:
            bytesPerPixel = 4  // Conservative estimate
        }
        
        var totalSize = 0
        for level in 0..<texture.mipmapLevelCount {
            let levelWidth = max(1, texture.width >> level)
            let levelHeight = max(1, texture.height >> level)
            totalSize += levelWidth * levelHeight * bytesPerPixel
        }
        
        return totalSize * texture.arrayLength
    }
}
```

## Production Memory Optimization Patterns

Essential patterns for production applications:

```swift
// Memory-efficient resource management
class ProductionResourceManager {
    
    // Object pooling for frequently created/destroyed resources
    class ResourcePool<T: MTLResource> {
        private var available: [T] = []
        private var inUse: Set<ObjectIdentifier> = []
        private let createResource: () -> T?
        private let resetResource: (T) -> Void
        
        init(
            initialCount: Int = 5,
            createResource: @escaping () -> T?,
            resetResource: @escaping (T) -> Void = { _ in }
        ) {
            self.createResource = createResource
            self.resetResource = resetResource
            
            // Pre-populate pool
            for _ in 0..<initialCount {
                if let resource = createResource() {
                    available.append(resource)
                }
            }
        }
        
        func acquire() -> T? {
            if let resource = available.popLast() {
                inUse.insert(ObjectIdentifier(resource))
                resetResource(resource)
                return resource
            }
            
            // Pool exhausted, create new resource
            if let resource = createResource() {
                inUse.insert(ObjectIdentifier(resource))
                return resource
            }
            
            return nil
        }
        
        func release(_ resource: T) {
            let id = ObjectIdentifier(resource)
            guard inUse.contains(id) else { return }
            
            inUse.remove(id)
            available.append(resource)
            
            // Prevent pool from growing too large
            if available.count > 20 {
                available.removeFirst(available.count - 20)
            }
        }
        
        var statistics: (available: Int, inUse: Int) {
            return (available: available.count, inUse: inUse.count)
        }
    }
    
    // Ring buffer for streaming resources
    class RingBuffer {
        private let buffers: [MTLBuffer]
        private var currentIndex = 0
        private let device: MTLDevice
        
        init(device: MTLDevice, bufferSize: Int, count: Int = 3) {
            self.device = device
            
            var tempBuffers: [MTLBuffer] = []
            for i in 0..<count {
                guard let buffer = device.makeBuffer(
                    length: bufferSize,
                    options: [.storageModeShared, .cpuCacheModeWriteCombined]
                ) else {
                    fatalError("Failed to create ring buffer \(i)")
                }
                buffer.label = "Ring Buffer \(i)"
                tempBuffers.append(buffer)
            }
            
            self.buffers = tempBuffers
        }
        
        func nextBuffer() -> MTLBuffer {
            let buffer = buffers[currentIndex]
            currentIndex = (currentIndex + 1) % buffers.count
            return buffer
        }
        
        func currentBuffer() -> MTLBuffer {
            return buffers[currentIndex]
        }
    }
    
    // Memory budget manager
    class MemoryBudgetManager {
        private let totalBudget: Int
        private var allocatedMemory: [String: Int] = [:]
        
        init(totalBudgetMB: Int) {
            self.totalBudget = totalBudgetMB * 1024 * 1024
        }
        
        func requestAllocation(category: String, size: Int) -> Bool {
            let currentUsage = allocatedMemory.values.reduce(0, +)
            
            guard currentUsage + size <= totalBudget else {
                print("❌ Memory allocation denied: would exceed budget")
                print("   Requested: \(formatBytes(size))")
                print("   Current usage: \(formatBytes(currentUsage))")
                print("   Budget: \(formatBytes(totalBudget))")
                return false
            }
            
            allocatedMemory[category, default: 0] += size
            
            print("✅ Memory allocated: \(category) - \(formatBytes(size))")
            print("   Total usage: \(formatBytes(currentUsage + size))/\(formatBytes(totalBudget))")
            
            return true
        }
        
        func releaseAllocation(category: String, size: Int) {
            allocatedMemory[category, default: 0] -= size
            if allocatedMemory[category]! <= 0 {
                allocatedMemory.removeValue(forKey: category)
            }
        }
        
        var utilizationPercentage: Double {
            let currentUsage = allocatedMemory.values.reduce(0, +)
            return Double(currentUsage) / Double(totalBudget) * 100.0
        }
        
        private func formatBytes(_ bytes: Int) -> String {
            let formatter = ByteCountFormatter()
            formatter.countStyle = .memory
            return formatter.string(fromByteCount: Int64(bytes))
        }
    }
}
```

## Best Practices and Common Pitfalls

### Memory Management Best Practices

1. **Use Appropriate Storage Modes**: Choose storage modes based on access patterns
2. **Implement Resource Pooling**: Avoid frequent allocation/deallocation
3. **Monitor Memory Pressure**: Respond proactively to system memory warnings
4. **Profile Regularly**: Use Instruments to identify memory bottlenecks
5. **Plan for Different Devices**: Account for varying memory capacities

### Common Pitfalls to Avoid

1. **Memory Leaks in Command Buffers**: Always complete or release command buffers
2. **Excessive Texture Uploads**: Batch texture operations when possible
3. **Ignoring Memory Warnings**: Always respond to system memory pressure
4. **Over-allocating Heaps**: Size heaps appropriately for your use case
5. **Synchronous Resource Creation**: Create resources asynchronously when possible

## Portfolio Project: Advanced Memory System

Build a comprehensive memory management system demonstrating all concepts:

```swift
class PortfolioMemorySystem {
    let device: MTLDevice
    let memoryManager: AdvancedMemoryManager
    let streamingSystem: ResourceStreamingSystem
    let debugger: MemoryDebugger
    let pressureManager = MemoryPressureManager.shared
    
    // Performance metrics
    private var performanceMetrics = PerformanceMetrics()
    
    struct PerformanceMetrics {
        var totalAllocations = 0
        var totalDeallocations = 0
        var peakMemoryUsage = 0
        var currentMemoryUsage = 0
        var pressureEvents = 0
        var streamingOperations = 0
    }
    
    init(device: MTLDevice) {
        self.device = device
        self.memoryManager = AdvancedMemoryManager(device: device)
        self.streamingSystem = ResourceStreamingSystem(device: device, memoryManager: memoryManager)
        self.debugger = MemoryDebugger(device: device)
        
        setupPerformanceMonitoring()
    }
    
    func runMemorySystemDemo() {
        print("🚀 Starting Advanced Memory System Demo")
        
        // Demonstrate heap allocation
        demonstrateHeapAllocation()
        
        // Demonstrate sparse textures
        demonstrateSparseTextures()
        
        // Demonstrate resource streaming
        demonstrateResourceStreaming()
        
        // Demonstrate memory debugging
        demonstrateMemoryDebugging()
        
        // Generate final report
        generateFinalReport()
    }
    
    private func demonstrateHeapAllocation() {
        print("\n=== Heap Allocation Demo ===")
        
        // Create various buffer types
        let readOnlyBuffer = memoryManager.createOptimalBuffer(
            size: 1024 * 1024,
            usage: .read,
            accessPattern: .gpuReadOnly
        )
        
        let streamingBuffer = memoryManager.createOptimalBuffer(
            size: 512 * 1024,
            usage: [.read, .write],
            accessPattern: .cpuWriteGpuRead
        )
        
        print("✅ Created optimized buffers with heap allocation")
        
        performanceMetrics.totalAllocations += 2
    }
    
    private func demonstrateSparseTextures() {
        print("\n=== Sparse Texture Demo ===")
        
        let sparseManager = SparseTextureManager(device: device)
        
        if var sparseTexture = sparseManager.createSparseTexture(
            width: 8192,
            height: 8192,
            mipmapped: true
        ) {
            print("✅ Created sparse texture: 8K x 8K")
            
            // Map some tiles
            let testData = Data(repeating: 255, count: 16384 * 16384 * 4)
            
            for x in 0..<2 {
                for y in 0..<2 {
                    let region = SparseTextureManager.TileRegion(x: x, y: y, level: 0)
                    if sparseManager.mapTileRegion(
                        sparseTexture: &sparseTexture,
                        region: region,
                        sourceData: testData
                    ) {
                        print("✅ Mapped tile at (\(x), \(y))")
                    }
                }
            }
            
            let footprint = sparseManager.getMemoryFootprint(sparseTexture: sparseTexture)
            print("📊 Sparse texture memory footprint: \(formatBytes(footprint))")
        }
    }
    
    private func demonstrateResourceStreaming() {
        print("\n=== Resource Streaming Demo ===")
        
        // Create mock streamable resources
        for i in 0..<5 {
            let resource = MockStreamableResource(id: i, size: 1024 * 1024)
            let priority: ResourceStreamingSystem.StreamPriority = i < 2 ? .high : .normal
            
            let streamId = streamingSystem.streamResource(resource, priority: priority) { success in
                print("Stream \(i) completed: \(success)")
            }
            
            print("🌊 Started streaming resource \(i) with ID: \(streamId)")
            performanceMetrics.streamingOperations += 1
        }
        
        // Wait a moment and check statistics
        DispatchQueue.main.asyncAfter(deadline: .now() + 2.0) {
            let stats = self.streamingSystem.getStreamingStatistics()
            print("📊 Streaming Statistics:")
            print("   Total streams: \(stats.totalStreams)")
            print("   Ready streams: \(stats.readyStreams)")
            print("   Loading streams: \(stats.loadingStreams)")
            print("   Memory efficiency: \(String(format: "%.1f%%", stats.memoryEfficiency * 100))")
        }
    }
    
    private func demonstrateMemoryDebugging() {
        print("\n=== Memory Debugging Demo ===")
        
        // Create some resources to track
        for i in 0..<10 {
            if let buffer = device.makeBuffer(length: 1024 * (i + 1), options: .storageModeShared) {
                buffer.label = "Debug Buffer \(i)"
                debugger.trackAllocation(buffer, size: buffer.length, category: "Demo")
            }
        }
        
        // Generate and print debug report
        DispatchQueue.main.asyncAfter(deadline: .now() + 1.0) {
            self.debugger.printDetailedReport()
        }
    }
    
    private func setupPerformanceMonitoring() {
        // Monitor memory usage periodically
        Timer.scheduledTimer(withTimeInterval: 10.0, repeats: true) { _ in
            self.updatePerformanceMetrics()
        }
    }
    
    private func updatePerformanceMetrics() {
        // Update metrics based on current state
        let debugReport = debugger.generateMemoryReport()
        performanceMetrics.currentMemoryUsage = debugReport.totalMemory
        performanceMetrics.peakMemoryUsage = max(
            performanceMetrics.peakMemoryUsage,
            debugReport.totalMemory
        )
    }
    
    private func generateFinalReport() {
        print("\n=== Final Memory System Report ===")
        print("Total allocations: \(performanceMetrics.totalAllocations)")
        print("Current memory usage: \(formatBytes(performanceMetrics.currentMemoryUsage))")
        print("Peak memory usage: \(formatBytes(performanceMetrics.peakMemoryUsage))")
        print("Streaming operations: \(performanceMetrics.streamingOperations)")
        print("Memory system demo completed successfully! ✅")
    }
    
    private func formatBytes(_ bytes: Int) -> String {
        let formatter = ByteCountFormatter()
        formatter.countStyle = .memory
        return formatter.string(fromByteCount: Int64(bytes))
    }
}

// Mock resource for streaming demo
class MockStreamableResource: ResourceStreamingSystem.StreamableResource {
    let id: Int
    let dataSize: Int
    private var _isResident = false
    
    var isResident: Bool { _isResident }
    
    init(id: Int, size: Int) {
        self.id = id
        self.dataSize = size
    }
    
    func loadData() async -> Data? {
        // Simulate loading delay
        try? await Task.sleep(nanoseconds: UInt64.random(in: 100_000_000...500_000_000))
        
        _isResident = true
        return Data(repeating: UInt8(id), count: dataSize)
    }
    
    func unload() {
        _isResident = false
    }
}
```

## Conclusion

Advanced memory management in Metal requires understanding multiple interconnected systems: heap management, sparse resources, streaming, debugging, and pressure handling. This lesson provided comprehensive coverage of professional-level memory management techniques.

Key takeaways:
- Use specialized heaps for different resource types and usage patterns
- Implement sparse resources for large datasets that exceed physical memory
- Build streaming systems for dynamic content loading
- Always include debugging and profiling capabilities in production code
- Design systems that gracefully handle memory pressure

The portfolio project demonstrates integration of all these concepts into a cohesive system. As you build production Metal applications, these memory management patterns will be essential for creating performant, stable software that works well across the entire range of Apple devices.

Tomorrow, we'll explore multi-threading and synchronization in Metal, building upon this memory management foundation to create highly parallel, efficient graphics applications.