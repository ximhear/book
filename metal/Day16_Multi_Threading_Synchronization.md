# Day 16: Multi-Threading & Synchronization in Metal

## Learning Objectives

By the end of this lesson, you will:
- Master Metal's threading model and understand GPU/CPU parallelism
- Implement multi-threaded command encoding for maximum performance
- Use fences, events, and semaphores for proper synchronization
- Build producer-consumer patterns for continuous rendering
- Implement frame pipelining for optimal GPU utilization
- Identify and resolve resource hazards and race conditions
- Design thread-safe Metal applications for production use

## Introduction: Unlocking Metal's Parallel Power

Multi-threading in Metal isn't just an optimization—it's a fundamental requirement for achieving peak performance. Modern graphics applications must leverage both CPU and GPU parallelism while maintaining data integrity and avoiding race conditions. This lesson explores advanced threading patterns that enable professional-grade Metal applications.

The complexity of modern rendering pipelines demands sophisticated synchronization strategies. A single frame might involve multiple render passes, compute dispatches, resource uploads, and readback operations—all happening concurrently across multiple threads and GPU command queues.

## Metal's Threading Model Deep Dive

### Understanding Command Queue Architecture

Metal's threading model is built around command queues and command buffers:

```swift
import Metal
import MetalKit

class MetalThreadingManager {
    let device: MTLDevice
    
    // Multiple command queues for different purposes
    private let graphicsQueue: MTLCommandQueue
    private let computeQueue: MTLCommandQueue
    private let transferQueue: MTLCommandQueue
    
    // Thread-safe command buffer creation
    private let commandBufferLock = NSLock()
    private var activeCommandBuffers: Set<ObjectIdentifier> = []
    
    // Performance tracking
    private var frameMetrics = FrameMetrics()
    
    struct FrameMetrics {
        var cpuTime: CFTimeInterval = 0
        var gpuTime: CFTimeInterval = 0
        var threadWaitTime: CFTimeInterval = 0
        var parallelEfficiency: Double = 0
    }
    
    init(device: MTLDevice) {
        self.device = device
        
        // Create specialized command queues
        guard let graphics = device.makeCommandQueue(),
              let compute = device.makeCommandQueue(),
              let transfer = device.makeCommandQueue() else {
            fatalError("Failed to create command queues")
        }
        
        self.graphicsQueue = graphics
        self.computeQueue = compute
        self.transferQueue = transfer
        
        // Label queues for debugging
        graphicsQueue.label = "Graphics Queue"
        computeQueue.label = "Compute Queue" 
        transferQueue.label = "Transfer Queue"
        
        setupPerformanceMonitoring()
    }
    
    func createThreadSafeCommandBuffer(
        from queue: MTLCommandQueue,
        label: String? = nil
    ) -> MTLCommandBuffer? {
        
        commandBufferLock.lock()
        defer { commandBufferLock.unlock() }
        
        guard let commandBuffer = queue.makeCommandBuffer() else {
            print("❌ Failed to create command buffer")
            return nil
        }
        
        commandBuffer.label = label
        activeCommandBuffers.insert(ObjectIdentifier(commandBuffer))
        
        // Add completion handler for tracking
        commandBuffer.addCompletedHandler { [weak self] buffer in
            self?.commandBufferLock.lock()
            self?.activeCommandBuffers.remove(ObjectIdentifier(buffer))
            self?.commandBufferLock.unlock()
        }
        
        return commandBuffer
    }
    
    func waitForAllCommandBuffers(timeout: TimeInterval = 1.0) {
        let startTime = CFAbsoluteTimeGetCurrent()
        
        while !activeCommandBuffers.isEmpty {
            Thread.sleep(forTimeInterval: 0.001)
            
            let elapsed = CFAbsoluteTimeGetCurrent() - startTime
            if elapsed > timeout {
                print("⚠️ Timeout waiting for command buffers")
                break
            }
        }
        
        frameMetrics.threadWaitTime = CFAbsoluteTimeGetCurrent() - startTime
    }
    
    private func setupPerformanceMonitoring() {
        // Monitor threading efficiency
        Timer.scheduledTimer(withTimeInterval: 1.0, repeats: true) { _ in
            self.updateFrameMetrics()
        }
    }
    
    private func updateFrameMetrics() {
        commandBufferLock.lock()
        let activeCount = activeCommandBuffers.count
        commandBufferLock.unlock()
        
        // Calculate parallel efficiency (simplified metric)
        let maxConcurrency = 3.0  // Graphics, Compute, Transfer
        frameMetrics.parallelEfficiency = min(Double(activeCount) / maxConcurrency, 1.0)
    }
    
    func getPerformanceMetrics() -> FrameMetrics {
        return frameMetrics
    }
}
```

### Multi-Threaded Command Encoding

Efficient multi-threaded command encoding requires careful coordination:

```swift
class MultiThreadedRenderer {
    let device: MTLDevice
    let threadingManager: MetalThreadingManager
    
    // Thread management
    private let renderQueue = DispatchQueue(
        label: "com.metal.render",
        qos: .userInteractive,
        attributes: .concurrent
    )
    
    private let computeQueue = DispatchQueue(
        label: "com.metal.compute",
        qos: .userInitiated,
        attributes: .concurrent
    )
    
    // Synchronization primitives
    private let frameSemaphore = DispatchSemaphore(value: 3)  // Triple buffering
    private let resourceSemaphore = DispatchSemaphore(value: 1)
    
    // Render data structures
    private var frameData: [FrameData] = []
    private var currentFrameIndex = 0
    
    struct FrameData {
        let frameIndex: Int
        var uniformBuffer: MTLBuffer?
        var vertexBuffer: MTLBuffer?
        var instanceBuffer: MTLBuffer?
        let frameCompletedSemaphore = DispatchSemaphore(value: 0)
        var isReady = false
    }
    
    init(device: MTLDevice, threadingManager: MetalThreadingManager) {
        self.device = device
        self.threadingManager = threadingManager
        
        setupFrameData()
    }
    
    private func setupFrameData() {
        for i in 0..<3 {  // Triple buffering
            let frameData = FrameData(frameIndex: i)
            self.frameData.append(frameData)
        }
    }
    
    func renderFrame() {
        frameSemaphore.wait()  // Wait for available frame slot
        
        let frameIndex = currentFrameIndex
        currentFrameIndex = (currentFrameIndex + 1) % 3
        
        // Prepare frame data on background thread
        prepareFrameDataAsync(frameIndex: frameIndex) { [weak self] in
            self?.encodeRenderCommandsAsync(frameIndex: frameIndex)
        }
    }
    
    private func prepareFrameDataAsync(
        frameIndex: Int,
        completion: @escaping () -> Void
    ) {
        renderQueue.async { [weak self] in
            guard let self = self else { return }
            
            let startTime = CFAbsoluteTimeGetCurrent()
            
            // Update uniforms (CPU work)
            self.updateUniforms(frameIndex: frameIndex)
            
            // Update vertex data (CPU work)
            self.updateVertexData(frameIndex: frameIndex)
            
            // Update instance data (CPU work)
            self.updateInstanceData(frameIndex: frameIndex)
            
            let prepTime = CFAbsoluteTimeGetCurrent() - startTime
            print("📊 Frame \(frameIndex) prep time: \(String(format: "%.2fms", prepTime * 1000))")
            
            // Mark frame as ready
            self.frameData[frameIndex].isReady = true
            
            completion()
        }
    }
    
    private func encodeRenderCommandsAsync(frameIndex: Int) {
        renderQueue.async { [weak self] in
            guard let self = self else { return }
            
            // Wait for frame preparation to complete
            while !self.frameData[frameIndex].isReady {
                Thread.sleep(forTimeInterval: 0.001)
            }
            
            self.encodeGraphicsCommands(frameIndex: frameIndex)
            self.encodeComputeCommands(frameIndex: frameIndex)
            
            // Signal frame completion
            self.frameData[frameIndex].frameCompletedSemaphore.signal()
            self.frameSemaphore.signal()  // Release frame slot
        }
    }
    
    private func encodeGraphicsCommands(frameIndex: Int) {
        guard let commandBuffer = threadingManager.createThreadSafeCommandBuffer(
            from: threadingManager.graphicsQueue,
            label: "Graphics Frame \(frameIndex)"
        ) else { return }
        
        // Encode multiple render passes in parallel
        let renderGroup = DispatchGroup()
        
        // Shadow pass
        renderGroup.enter()
        renderQueue.async {
            self.encodeShadowPass(commandBuffer: commandBuffer, frameIndex: frameIndex)
            renderGroup.leave()
        }
        
        // Main render pass
        renderGroup.enter()
        renderQueue.async {
            self.encodeMainRenderPass(commandBuffer: commandBuffer, frameIndex: frameIndex)
            renderGroup.leave()
        }
        
        // Wait for all encoding to complete
        renderGroup.wait()
        
        commandBuffer.commit()
    }
    
    private func encodeComputeCommands(frameIndex: Int) {
        guard let commandBuffer = threadingManager.createThreadSafeCommandBuffer(
            from: threadingManager.computeQueue,
            label: "Compute Frame \(frameIndex)"
        ) else { return }
        
        // Particle simulation
        encodeParticleSimulation(commandBuffer: commandBuffer, frameIndex: frameIndex)
        
        // Post-processing
        encodePostProcessing(commandBuffer: commandBuffer, frameIndex: frameIndex)
        
        commandBuffer.commit()
    }
    
    // Placeholder implementations for render passes
    private func encodeShadowPass(commandBuffer: MTLCommandBuffer, frameIndex: Int) {
        // Implementation would go here
        print("🌒 Encoding shadow pass for frame \(frameIndex)")
    }
    
    private func encodeMainRenderPass(commandBuffer: MTLCommandBuffer, frameIndex: Int) {
        // Implementation would go here
        print("🎨 Encoding main render pass for frame \(frameIndex)")
    }
    
    private func encodeParticleSimulation(commandBuffer: MTLCommandBuffer, frameIndex: Int) {
        // Implementation would go here
        print("✨ Encoding particle simulation for frame \(frameIndex)")
    }
    
    private func encodePostProcessing(commandBuffer: MTLCommandBuffer, frameIndex: Int) {
        // Implementation would go here
        print("🎭 Encoding post-processing for frame \(frameIndex)")
    }
    
    private func updateUniforms(frameIndex: Int) {
        // Update uniform buffers for frame
        print("📊 Updating uniforms for frame \(frameIndex)")
    }
    
    private func updateVertexData(frameIndex: Int) {
        // Update vertex data for frame
        print("📐 Updating vertex data for frame \(frameIndex)")
    }
    
    private func updateInstanceData(frameIndex: Int) {
        // Update instance data for frame
        print("📦 Updating instance data for frame \(frameIndex)")
    }
}
```

## Advanced Synchronization Techniques

### Fences and Events for GPU Synchronization

```swift
class MetalSynchronizationManager {
    let device: MTLDevice
    
    // Event objects for GPU-GPU synchronization
    private var frameEvents: [MTLEvent] = []
    private var computeEvents: [MTLEvent] = []
    
    // Shared event for CPU-GPU synchronization
    private var sharedEvent: MTLSharedEvent?
    
    // Fence tracking
    private var activeFences: [FenceInfo] = []
    
    struct FenceInfo {
        let fence: MTLFence
        let commandBuffer: MTLCommandBuffer
        let timestamp: CFTimeInterval
        let label: String
    }
    
    init(device: MTLDevice) {
        self.device = device
        setupSynchronizationObjects()
    }
    
    private func setupSynchronizationObjects() {
        // Create events for frame synchronization
        for i in 0..<3 {
            if let event = device.makeEvent() {
                event.label = "Frame Event \(i)"
                frameEvents.append(event)
            }
        }
        
        // Create events for compute synchronization
        for i in 0..<2 {
            if let event = device.makeEvent() {
                event.label = "Compute Event \(i)"
                computeEvents.append(event)
            }
        }
        
        // Create shared event for CPU-GPU synchronization
        sharedEvent = device.makeSharedEvent()
        sharedEvent?.label = "CPU-GPU Shared Event"
    }
    
    func synchronizeRenderAndCompute(
        renderCommandBuffer: MTLCommandBuffer,
        computeCommandBuffer: MTLCommandBuffer,
        frameIndex: Int
    ) {
        
        guard frameIndex < frameEvents.count else { return }
        
        let frameEvent = frameEvents[frameIndex]
        
        // Render signals event when complete
        renderCommandBuffer.encodeSignalEvent(frameEvent, value: 1)
        
        // Compute waits for render to complete
        computeCommandBuffer.encodeWaitForEvent(frameEvent, value: 1)
        
        print("🔄 Synchronized render and compute for frame \(frameIndex)")
    }
    
    func createFencedCommandBuffer(
        queue: MTLCommandQueue,
        label: String
    ) -> (commandBuffer: MTLCommandBuffer, fence: MTLFence)? {
        
        guard let commandBuffer = queue.makeCommandBuffer(),
              let fence = device.makeFence() else {
            return nil
        }
        
        commandBuffer.label = label
        fence.label = "\(label) Fence"
        
        // Track fence for debugging
        let fenceInfo = FenceInfo(
            fence: fence,
            commandBuffer: commandBuffer,
            timestamp: CFAbsoluteTimeGetCurrent(),
            label: label
        )
        activeFences.append(fenceInfo)
        
        // Add completion handler to clean up fence tracking
        commandBuffer.addCompletedHandler { [weak self] _ in
            self?.removeFence(fence: fence)
        }
        
        return (commandBuffer, fence)
    }
    
    func waitForFence(
        fence: MTLFence,
        timeout: TimeInterval = 1.0
    ) -> Bool {
        
        let startTime = CFAbsoluteTimeGetCurrent()
        
        // CPU wait for fence (this is a simplified approach)
        // In practice, you'd typically use GPU-GPU synchronization
        while CFAbsoluteTimeGetCurrent() - startTime < timeout {
            if isFenceSignaled(fence: fence) {
                return true
            }
            Thread.sleep(forTimeInterval: 0.001)
        }
        
        print("⚠️ Timeout waiting for fence: \(fence.label ?? "Unknown")")
        return false
    }
    
    private func isFenceSignaled(fence: MTLFence) -> Bool {
        // Check if the command buffer associated with this fence has completed
        for fenceInfo in activeFences {
            if ObjectIdentifier(fenceInfo.fence) == ObjectIdentifier(fence) {
                // Simple heuristic: if fence is older than 16ms, assume it's done
                return CFAbsoluteTimeGetCurrent() - fenceInfo.timestamp > 0.016
            }
        }
        return true  // If not found, assume completed
    }
    
    private func removeFence(fence: MTLFence) {
        activeFences.removeAll { 
            ObjectIdentifier($0.fence) == ObjectIdentifier(fence) 
        }
    }
    
    func synchronizeWithCPU(value: UInt64) {
        guard let sharedEvent = sharedEvent else { return }
        
        // GPU signals when work is complete
        // This would typically be done in a command buffer
        sharedEvent.signaledValue = value
        
        // CPU can wait for the event
        let listener = MTLSharedEventListener()
        sharedEvent.notify(listener, atValue: value) { event, value in
            print("🔔 CPU notified of GPU completion: value \(value)")
        }
    }
}
```

### Producer-Consumer Patterns

```swift
class ProducerConsumerPipeline {
    let device: MTLDevice
    let synchronizationManager: MetalSynchronizationManager
    
    // Producer-Consumer queues
    private let producerQueue = DispatchQueue(
        label: "com.metal.producer",
        qos: .userInitiated
    )
    
    private let consumerQueue = DispatchQueue(
        label: "com.metal.consumer", 
        qos: .userInitiated
    )
    
    // Resource pools for producer-consumer pattern
    private let bufferPool = ResourcePool<MTLBuffer>()
    private let texturePool = ResourcePool<MTLTexture>()
    
    // Synchronization
    private let resourceSemaphore = DispatchSemaphore(value: 3)
    private let productionQueue = DispatchQueue(
        label: "com.metal.production",
        qos: .userInitiated,
        attributes: .concurrent
    )
    
    struct ResourcePool<T: MTLResource> {
        private var available: [T] = []
        private var inUse: Set<ObjectIdentifier> = []
        private let lock = NSLock()
        
        mutating func acquire() -> T? {
            lock.lock()
            defer { lock.unlock() }
            
            guard let resource = available.popLast() else { return nil }
            inUse.insert(ObjectIdentifier(resource))
            return resource
        }
        
        mutating func release(_ resource: T) {
            lock.lock()
            defer { lock.unlock() }
            
            let id = ObjectIdentifier(resource)
            guard inUse.contains(id) else { return }
            
            inUse.remove(id)
            available.append(resource)
        }
        
        mutating func addToPool(_ resource: T) {
            lock.lock()
            defer { lock.unlock() }
            available.append(resource)
        }
        
        var statistics: (available: Int, inUse: Int) {
            lock.lock()
            defer { lock.unlock() }
            return (available.count, inUse.count)
        }
    }
    
    init(device: MTLDevice, synchronizationManager: MetalSynchronizationManager) {
        self.device = device
        self.synchronizationManager = synchronizationManager
        
        setupResourcePools()
        startProducerConsumerLoop()
    }
    
    private func setupResourcePools() {
        // Pre-populate buffer pool
        for i in 0..<5 {
            if let buffer = device.makeBuffer(
                length: 1024 * 1024,
                options: .storageModeShared
            ) {
                buffer.label = "Pool Buffer \(i)"
                bufferPool.addToPool(buffer)
            }
        }
        
        // Pre-populate texture pool
        let textureDescriptor = MTLTextureDescriptor()
        textureDescriptor.pixelFormat = .rgba8Unorm
        textureDescriptor.width = 1024
        textureDescriptor.height = 1024
        textureDescriptor.usage = [.shaderRead, .shaderWrite]
        
        for i in 0..<3 {
            if let texture = device.makeTexture(descriptor: textureDescriptor) {
                texture.label = "Pool Texture \(i)"
                texturePool.addToPool(texture)
            }
        }
    }
    
    private func startProducerConsumerLoop() {
        // Start producer
        producerQueue.async {
            self.runProducer()
        }
        
        // Start consumer
        consumerQueue.async {
            self.runConsumer()
        }
    }
    
    private func runProducer() {
        var frameIndex = 0
        
        while true {
            resourceSemaphore.wait()  // Wait for available resource
            
            productionQueue.async { [weak self] in
                self?.produceFrame(frameIndex: frameIndex)
                frameIndex += 1
            }
            
            Thread.sleep(forTimeInterval: 1.0 / 60.0)  // 60 FPS target
        }
    }
    
    private func produceFrame(frameIndex: Int) {
        print("🏭 Producing frame \(frameIndex)")
        
        // Acquire resources from pools
        guard let buffer = bufferPool.acquire(),
              let texture = texturePool.acquire() else {
            print("❌ Failed to acquire resources for frame \(frameIndex)")
            resourceSemaphore.signal()
            return
        }
        
        // Simulate production work
        simulateProductionWork(buffer: buffer, texture: texture, frameIndex: frameIndex)
        
        // Package frame data for consumer
        let frameData = FrameData(
            frameIndex: frameIndex,
            buffer: buffer,
            texture: texture,
            timestamp: CFAbsoluteTimeGetCurrent()
        )
        
        // Send to consumer
        consumeFrameAsync(frameData)
    }
    
    private func runConsumer() {
        while true {
            // Consumer waits for frames to be produced
            Thread.sleep(forTimeInterval: 1.0 / 120.0)  // Check at 120Hz
        }
    }
    
    private func consumeFrameAsync(_ frameData: FrameData) {
        consumerQueue.async { [weak self] in
            guard let self = self else { return }
            
            print("🍽️ Consuming frame \(frameData.frameIndex)")
            
            // Simulate consumption work
            self.simulateConsumptionWork(frameData: frameData)
            
            // Release resources back to pools
            self.bufferPool.release(frameData.buffer)
            self.texturePool.release(frameData.texture)
            
            // Signal resource availability
            self.resourceSemaphore.signal()
            
            let processingTime = CFAbsoluteTimeGetCurrent() - frameData.timestamp
            print("⏱️ Frame \(frameData.frameIndex) processing time: \(String(format: "%.2fms", processingTime * 1000))")
        }
    }
    
    private func simulateProductionWork(
        buffer: MTLBuffer,
        texture: MTLTexture,
        frameIndex: Int
    ) {
        // Simulate CPU work to prepare GPU resources
        Thread.sleep(forTimeInterval: Double.random(in: 0.002...0.008))
        
        // Update buffer contents
        let bufferPointer = buffer.contents().bindMemory(to: Float.self, capacity: buffer.length / 4)
        for i in 0..<(buffer.length / 4) {
            bufferPointer[i] = Float(frameIndex + i)
        }
    }
    
    private func simulateConsumptionWork(frameData: FrameData) {
        // Simulate GPU command encoding and submission
        Thread.sleep(forTimeInterval: Double.random(in: 0.001...0.005))
    }
    
    struct FrameData {
        let frameIndex: Int
        let buffer: MTLBuffer
        let texture: MTLTexture
        let timestamp: CFTimeInterval
    }
    
    func getPoolStatistics() {
        let bufferStats = bufferPool.statistics
        let textureStats = texturePool.statistics
        
        print("📊 Resource Pool Statistics:")
        print("   Buffers - Available: \(bufferStats.available), In Use: \(bufferStats.inUse)")
        print("   Textures - Available: \(textureStats.available), In Use: \(textureStats.inUse)")
    }
}
```

## Frame Pipelining for Maximum Performance

```swift
class FramePipeline {
    let device: MTLDevice
    let threadingManager: MetalThreadingManager
    
    // Pipeline stages
    private let stages: [PipelineStage]
    private let maxFramesInFlight: Int
    private var currentFrame: Int = 0
    
    // Frame tracking
    private var frameData: [Int: FrameContext] = [:]
    private let frameLock = NSLock()
    
    struct FrameContext {
        let frameIndex: Int
        var stage: PipelineStageType = .preparation
        var startTime: CFTimeInterval
        var stageCompletionTimes: [PipelineStageType: CFTimeInterval] = [:]
        var resources: [String: MTLResource] = [:]
        
        init(frameIndex: Int) {
            self.frameIndex = frameIndex
            self.startTime = CFAbsoluteTimeGetCurrent()
        }
    }
    
    enum PipelineStageType: CaseIterable {
        case preparation
        case shadowMapping
        case mainRender
        case postProcessing
        case presentation
        
        var description: String {
            switch self {
            case .preparation: return "Preparation"
            case .shadowMapping: return "Shadow Mapping"
            case .mainRender: return "Main Render"
            case .postProcessing: return "Post-Processing"
            case .presentation: return "Presentation"
            }
        }
    }
    
    protocol PipelineStage {
        var stageType: PipelineStageType { get }
        var dependencies: [PipelineStageType] { get }
        
        func execute(
            context: inout FrameContext,
            device: MTLDevice,
            threadingManager: MetalThreadingManager
        ) async -> Bool
    }
    
    init(device: MTLDevice, threadingManager: MetalThreadingManager, maxFramesInFlight: Int = 3) {
        self.device = device
        self.threadingManager = threadingManager
        self.maxFramesInFlight = maxFramesInFlight
        
        // Initialize pipeline stages
        self.stages = [
            PreparationStage(),
            ShadowMappingStage(),
            MainRenderStage(),
            PostProcessingStage(),
            PresentationStage()
        ]
        
        startPipeline()
    }
    
    private func startPipeline() {
        // Start pipeline with initial frames
        for i in 0..<maxFramesInFlight {
            Task {
                await processFrame(frameIndex: i)
            }
        }
    }
    
    private func processFrame(frameIndex: Int) async {
        // Create frame context
        var context = FrameContext(frameIndex: frameIndex)
        
        frameLock.lock()
        frameData[frameIndex] = context
        frameLock.unlock()
        
        print("🎬 Starting frame \(frameIndex)")
        
        // Execute pipeline stages
        for stage in stages {
            // Wait for dependencies
            await waitForDependencies(
                frameIndex: frameIndex,
                dependencies: stage.dependencies
            )
            
            // Execute stage
            let success = await stage.execute(
                context: &context,
                device: device,
                threadingManager: threadingManager
            )
            
            if !success {
                print("❌ Stage \(stage.stageType.description) failed for frame \(frameIndex)")
                break
            }
            
            // Update context
            context.stage = stage.stageType
            context.stageCompletionTimes[stage.stageType] = CFAbsoluteTimeGetCurrent()
            
            frameLock.lock()
            frameData[frameIndex] = context
            frameLock.unlock()
            
            print("✅ Completed \(stage.stageType.description) for frame \(frameIndex)")
        }
        
        // Frame complete
        let totalTime = CFAbsoluteTimeGetCurrent() - context.startTime
        print("🏁 Frame \(frameIndex) completed in \(String(format: "%.2fms", totalTime * 1000))")
        
        // Clean up old frame data
        frameLock.lock()
        frameData.removeValue(forKey: frameIndex)
        frameLock.unlock()
        
        // Start next frame
        let nextFrameIndex = frameIndex + maxFramesInFlight
        Task {
            await processFrame(frameIndex: nextFrameIndex)
        }
    }
    
    private func waitForDependencies(
        frameIndex: Int,
        dependencies: [PipelineStageType]
    ) async {
        
        for dependency in dependencies {
            await waitForStageCompletion(
                frameIndex: frameIndex - 1,  // Previous frame
                stage: dependency
            )
        }
    }
    
    private func waitForStageCompletion(
        frameIndex: Int,
        stage: PipelineStageType
    ) async {
        
        let startWait = CFAbsoluteTimeGetCurrent()
        
        while true {
            frameLock.lock()
            let hasCompleted = frameData[frameIndex]?.stageCompletionTimes[stage] != nil
            frameLock.unlock()
            
            if hasCompleted || frameIndex < 0 {
                break
            }
            
            // Yield to other tasks
            await Task.yield()
            
            // Timeout check
            if CFAbsoluteTimeGetCurrent() - startWait > 1.0 {
                print("⚠️ Timeout waiting for frame \(frameIndex) stage \(stage.description)")
                break
            }
        }
    }
    
    func getPipelineStatistics() -> PipelineStatistics {
        frameLock.lock()
        let activeFrames = frameData.count
        let stageDistribution = frameData.values.reduce(into: [PipelineStageType: Int]()) { result, context in
            result[context.stage, default: 0] += 1
        }
        frameLock.unlock()
        
        return PipelineStatistics(
            activeFrames: activeFrames,
            maxFramesInFlight: maxFramesInFlight,
            stageDistribution: stageDistribution
        )
    }
    
    struct PipelineStatistics {
        let activeFrames: Int
        let maxFramesInFlight: Int
        let stageDistribution: [PipelineStageType: Int]
    }
}

// Pipeline Stage Implementations
class PreparationStage: FramePipeline.PipelineStage {
    let stageType: FramePipeline.PipelineStageType = .preparation
    let dependencies: [FramePipeline.PipelineStageType] = []
    
    func execute(
        context: inout FramePipeline.FrameContext,
        device: MTLDevice,
        threadingManager: MetalThreadingManager
    ) async -> Bool {
        
        // Simulate preparation work
        try? await Task.sleep(nanoseconds: 2_000_000)  // 2ms
        
        // Create frame resources
        if let buffer = device.makeBuffer(length: 1024, options: .storageModeShared) {
            buffer.label = "Frame \(context.frameIndex) Uniforms"
            context.resources["uniforms"] = buffer
        }
        
        return true
    }
}

class ShadowMappingStage: FramePipeline.PipelineStage {
    let stageType: FramePipeline.PipelineStageType = .shadowMapping
    let dependencies: [FramePipeline.PipelineStageType] = [.preparation]
    
    func execute(
        context: inout FramePipeline.FrameContext,
        device: MTLDevice,
        threadingManager: MetalThreadingManager
    ) async -> Bool {
        
        // Simulate shadow mapping work
        try? await Task.sleep(nanoseconds: 3_000_000)  // 3ms
        
        // Create shadow map
        let descriptor = MTLTextureDescriptor()
        descriptor.pixelFormat = .depth32Float
        descriptor.width = 2048
        descriptor.height = 2048
        descriptor.usage = [.renderTarget, .shaderRead]
        
        if let shadowMap = device.makeTexture(descriptor: descriptor) {
            shadowMap.label = "Frame \(context.frameIndex) Shadow Map"
            context.resources["shadowMap"] = shadowMap
        }
        
        return true
    }
}

class MainRenderStage: FramePipeline.PipelineStage {
    let stageType: FramePipeline.PipelineStageType = .mainRender
    let dependencies: [FramePipeline.PipelineStageType] = [.shadowMapping]
    
    func execute(
        context: inout FramePipeline.FrameContext,
        device: MTLDevice,
        threadingManager: MetalThreadingManager
    ) async -> Bool {
        
        // Simulate main render work
        try? await Task.sleep(nanoseconds: 8_000_000)  // 8ms
        
        return true
    }
}

class PostProcessingStage: FramePipeline.PipelineStage {
    let stageType: FramePipeline.PipelineStageType = .postProcessing
    let dependencies: [FramePipeline.PipelineStageType] = [.mainRender]
    
    func execute(
        context: inout FramePipeline.FrameContext,
        device: MTLDevice,
        threadingManager: MetalThreadingManager
    ) async -> Bool {
        
        // Simulate post-processing work
        try? await Task.sleep(nanoseconds: 4_000_000)  // 4ms
        
        return true
    }
}

class PresentationStage: FramePipeline.PipelineStage {
    let stageType: FramePipeline.PipelineStageType = .presentation
    let dependencies: [FramePipeline.PipelineStageType] = [.postProcessing]
    
    func execute(
        context: inout FramePipeline.FrameContext,
        device: MTLDevice,
        threadingManager: MetalThreadingManager
    ) async -> Bool {
        
        // Simulate presentation work
        try? await Task.sleep(nanoseconds: 1_000_000)  // 1ms
        
        return true
    }
}
```

## Resource Hazard Detection and Prevention

```swift
class ResourceHazardDetector {
    private var resourceAccess: [ObjectIdentifier: AccessRecord] = [:]
    private let accessLock = NSLock()
    
    struct AccessRecord {
        let resourceId: ObjectIdentifier
        var readers: Set<String> = []
        var writer: String?
        var lastAccessTime: CFTimeInterval
        let resourceType: String
        
        init(resourceId: ObjectIdentifier, resourceType: String) {
            self.resourceId = resourceId
            self.resourceType = resourceType
            self.lastAccessTime = CFAbsoluteTimeGetCurrent()
        }
        
        var hasHazard: Bool {
            return !readers.isEmpty && writer != nil
        }
    }
    
    func trackResourceRead(
        resource: MTLResource,
        by accessor: String
    ) -> Bool {
        
        accessLock.lock()
        defer { accessLock.unlock() }
        
        let resourceId = ObjectIdentifier(resource)
        let resourceType = String(describing: type(of: resource))
        
        if var record = resourceAccess[resourceId] {
            // Check for write-after-read hazard
            if let writer = record.writer {
                print("⚠️ Read-after-write hazard detected!")
                print("   Resource: \(resource.label ?? "Unknown") (\(resourceType))")
                print("   Writer: \(writer)")
                print("   Reader: \(accessor)")
                return false
            }
            
            record.readers.insert(accessor)
            record.lastAccessTime = CFAbsoluteTimeGetCurrent()
            resourceAccess[resourceId] = record
        } else {
            var record = AccessRecord(resourceId: resourceId, resourceType: resourceType)
            record.readers.insert(accessor)
            resourceAccess[resourceId] = record
        }
        
        return true
    }
    
    func trackResourceWrite(
        resource: MTLResource,
        by accessor: String
    ) -> Bool {
        
        accessLock.lock()
        defer { accessLock.unlock() }
        
        let resourceId = ObjectIdentifier(resource)
        let resourceType = String(describing: type(of: resource))
        
        if var record = resourceAccess[resourceId] {
            // Check for write-after-read hazard
            if !record.readers.isEmpty {
                print("⚠️ Write-after-read hazard detected!")
                print("   Resource: \(resource.label ?? "Unknown") (\(resourceType))")
                print("   Readers: \(record.readers)")
                print("   Writer: \(accessor)")
                return false
            }
            
            // Check for write-after-write hazard
            if let existingWriter = record.writer {
                print("⚠️ Write-after-write hazard detected!")
                print("   Resource: \(resource.label ?? "Unknown") (\(resourceType))")
                print("   Existing Writer: \(existingWriter)")
                print("   New Writer: \(accessor)")
                return false
            }
            
            record.writer = accessor
            record.lastAccessTime = CFAbsoluteTimeGetCurrent()
            resourceAccess[resourceId] = record
        } else {
            var record = AccessRecord(resourceId: resourceId, resourceType: resourceType)
            record.writer = accessor
            resourceAccess[resourceId] = record
        }
        
        return true
    }
    
    func releaseResourceAccess(
        resource: MTLResource,
        by accessor: String
    ) {
        accessLock.lock()
        defer { accessLock.unlock() }
        
        let resourceId = ObjectIdentifier(resource)
        
        guard var record = resourceAccess[resourceId] else { return }
        
        // Remove reader or writer
        record.readers.remove(accessor)
        if record.writer == accessor {
            record.writer = nil
        }
        
        // Remove record if no more accesses
        if record.readers.isEmpty && record.writer == nil {
            resourceAccess.removeValue(forKey: resourceId)
        } else {
            resourceAccess[resourceId] = record
        }
    }
    
    func generateHazardReport() -> HazardReport {
        accessLock.lock()
        defer { accessLock.unlock() }
        
        let totalResources = resourceAccess.count
        let hazardousResources = resourceAccess.values.filter { $0.hasHazard }
        
        var resourceTypeBreakdown: [String: Int] = [:]
        for record in resourceAccess.values {
            resourceTypeBreakdown[record.resourceType, default: 0] += 1
        }
        
        return HazardReport(
            totalTrackedResources: totalResources,
            hazardousResources: hazardousResources.count,
            resourceTypeBreakdown: resourceTypeBreakdown,
            hazardDetails: hazardousResources.map { record in
                HazardDetail(
                    resourceType: record.resourceType,
                    readers: Array(record.readers),
                    writer: record.writer
                )
            }
        )
    }
    
    struct HazardReport {
        let totalTrackedResources: Int
        let hazardousResources: Int
        let resourceTypeBreakdown: [String: Int]
        let hazardDetails: [HazardDetail]
    }
    
    struct HazardDetail {
        let resourceType: String
        let readers: [String]
        let writer: String?
    }
}
```

## Production Threading Patterns

```swift
class ProductionThreadingSystem {
    let device: MTLDevice
    let threadingManager: MetalThreadingManager
    let synchronizationManager: MetalSynchronizationManager
    let hazardDetector = ResourceHazardDetector()
    
    // Thread-safe performance monitoring
    private var performanceMonitor = PerformanceMonitor()
    
    init(
        device: MTLDevice,
        threadingManager: MetalThreadingManager,
        synchronizationManager: MetalSynchronizationManager
    ) {
        self.device = device
        self.threadingManager = threadingManager
        self.synchronizationManager = synchronizationManager
        
        startPerformanceMonitoring()
    }
    
    func renderFrameThreadSafe(frameIndex: Int) async {
        let frameStartTime = CFAbsoluteTimeGetCurrent()
        
        // Track frame in performance monitor
        performanceMonitor.startFrame(frameIndex: frameIndex)
        
        do {
            // Execute rendering pipeline with hazard detection
            try await executeRenderPipelineWithHazardDetection(frameIndex: frameIndex)
            
            let frameTime = CFAbsoluteTimeGetCurrent() - frameStartTime
            performanceMonitor.endFrame(frameIndex: frameIndex, duration: frameTime)
            
            print("✅ Frame \(frameIndex) completed in \(String(format: "%.2fms", frameTime * 1000))")
            
        } catch {
            performanceMonitor.recordFrameError(frameIndex: frameIndex, error: error)
            print("❌ Frame \(frameIndex) failed: \(error)")
        }
    }
    
    private func executeRenderPipelineWithHazardDetection(frameIndex: Int) async throws {
        // Create frame-specific resources
        guard let uniformBuffer = device.makeBuffer(
            length: 1024,
            options: .storageModeShared
        ) else {
            throw RenderError.resourceCreationFailed
        }
        uniformBuffer.label = "Frame \(frameIndex) Uniforms"
        
        // Track resource access
        guard hazardDetector.trackResourceWrite(
            resource: uniformBuffer,
            by: "UniformUpdate-\(frameIndex)"
        ) else {
            throw RenderError.resourceHazardDetected
        }
        
        // Simulate parallel command encoding
        await withTaskGroup(of: Void.self) { group in
            
            // Shadow mapping task
            group.addTask { [weak self] in
                await self?.encodeShadowMapping(
                    frameIndex: frameIndex,
                    uniformBuffer: uniformBuffer
                )
            }
            
            // Main rendering task
            group.addTask { [weak self] in
                await self?.encodeMainRendering(
                    frameIndex: frameIndex,
                    uniformBuffer: uniformBuffer
                )
            }
            
            // Post-processing task (depends on main render)
            group.addTask { [weak self] in
                await self?.encodePostProcessing(frameIndex: frameIndex)
            }
        }
        
        // Release resource access
        hazardDetector.releaseResourceAccess(
            resource: uniformBuffer,
            by: "UniformUpdate-\(frameIndex)"
        )
    }
    
    private func encodeShadowMapping(
        frameIndex: Int,
        uniformBuffer: MTLBuffer
    ) async {
        
        // Track read access to uniforms
        guard hazardDetector.trackResourceRead(
            resource: uniformBuffer,
            by: "ShadowMapping-\(frameIndex)"
        ) else {
            print("❌ Hazard detected in shadow mapping")
            return
        }
        
        // Simulate shadow mapping work
        try? await Task.sleep(nanoseconds: 3_000_000)
        
        print("🌒 Shadow mapping completed for frame \(frameIndex)")
        
        // Release access
        hazardDetector.releaseResourceAccess(
            resource: uniformBuffer,
            by: "ShadowMapping-\(frameIndex)"
        )
    }
    
    private func encodeMainRendering(
        frameIndex: Int,
        uniformBuffer: MTLBuffer
    ) async {
        
        // Track read access to uniforms
        guard hazardDetector.trackResourceRead(
            resource: uniformBuffer,
            by: "MainRender-\(frameIndex)"
        ) else {
            print("❌ Hazard detected in main rendering")
            return
        }
        
        // Simulate main rendering work
        try? await Task.sleep(nanoseconds: 8_000_000)
        
        print("🎨 Main rendering completed for frame \(frameIndex)")
        
        // Release access
        hazardDetector.releaseResourceAccess(
            resource: uniformBuffer,
            by: "MainRender-\(frameIndex)"
        )
    }
    
    private func encodePostProcessing(frameIndex: Int) async {
        // Simulate post-processing work
        try? await Task.sleep(nanoseconds: 4_000_000)
        
        print("🎭 Post-processing completed for frame \(frameIndex)")
    }
    
    private func startPerformanceMonitoring() {
        Timer.scheduledTimer(withTimeInterval: 5.0, repeats: true) { _ in
            self.printPerformanceReport()
        }
    }
    
    private func printPerformanceReport() {
        let report = performanceMonitor.generateReport()
        let hazardReport = hazardDetector.generateHazardReport()
        
        print("\n=== Performance Report ===")
        print("Average frame time: \(String(format: "%.2fms", report.averageFrameTime * 1000))")
        print("Frames processed: \(report.totalFrames)")
        print("Frame errors: \(report.frameErrors)")
        print("Active threads: \(report.activeThreads)")
        
        print("\n=== Hazard Report ===")
        print("Tracked resources: \(hazardReport.totalTrackedResources)")
        print("Hazardous resources: \(hazardReport.hazardousResources)")
        
        if hazardReport.hazardousResources > 0 {
            print("⚠️ Resource hazards detected!")
            for hazard in hazardReport.hazardDetails {
                print("   \(hazard.resourceType): readers=\(hazard.readers), writer=\(hazard.writer ?? "none")")
            }
        }
    }
    
    enum RenderError: Error {
        case resourceCreationFailed
        case resourceHazardDetected
        case synchronizationTimeout
    }
}

class PerformanceMonitor {
    private var frameData: [Int: FrameData] = [:]
    private let lock = NSLock()
    
    struct FrameData {
        let startTime: CFTimeInterval
        var endTime: CFTimeInterval?
        var duration: CFTimeInterval?
        var error: Error?
    }
    
    func startFrame(frameIndex: Int) {
        lock.lock()
        defer { lock.unlock() }
        
        frameData[frameIndex] = FrameData(startTime: CFAbsoluteTimeGetCurrent())
    }
    
    func endFrame(frameIndex: Int, duration: CFTimeInterval) {
        lock.lock()
        defer { lock.unlock() }
        
        if var data = frameData[frameIndex] {
            data.endTime = CFAbsoluteTimeGetCurrent()
            data.duration = duration
            frameData[frameIndex] = data
        }
    }
    
    func recordFrameError(frameIndex: Int, error: Error) {
        lock.lock()
        defer { lock.unlock() }
        
        if var data = frameData[frameIndex] {
            data.error = error
            frameData[frameIndex] = data
        }
    }
    
    func generateReport() -> PerformanceReport {
        lock.lock()
        defer { lock.unlock() }
        
        let completedFrames = frameData.values.compactMap { $0.duration }
        let averageFrameTime = completedFrames.isEmpty ? 0 : 
            completedFrames.reduce(0, +) / Double(completedFrames.count)
        
        let errorCount = frameData.values.filter { $0.error != nil }.count
        
        return PerformanceReport(
            totalFrames: frameData.count,
            averageFrameTime: averageFrameTime,
            frameErrors: errorCount,
            activeThreads: Thread.activeProcessorCount
        )
    }
    
    struct PerformanceReport {
        let totalFrames: Int
        let averageFrameTime: CFTimeInterval
        let frameErrors: Int
        let activeThreads: Int
    }
}
```

## Portfolio Project: Complete Threading System

```swift
class ComprehensiveThreadingSystem {
    let device: MTLDevice
    let threadingManager: MetalThreadingManager
    let synchronizationManager: MetalSynchronizationManager
    let producerConsumer: ProducerConsumerPipeline
    let framePipeline: FramePipeline
    let productionSystem: ProductionThreadingSystem
    
    // System metrics
    private var systemMetrics = SystemMetrics()
    
    struct SystemMetrics {
        var totalFramesProcessed = 0
        var averageFrameTime: CFTimeInterval = 0
        var threadingEfficiency: Double = 0
        var memoryPressureEvents = 0
        var synchronizationTimeouts = 0
    }
    
    init(device: MTLDevice) {
        self.device = device
        self.threadingManager = MetalThreadingManager(device: device)
        self.synchronizationManager = MetalSynchronizationManager(device: device)
        self.producerConsumer = ProducerConsumerPipeline(
            device: device,
            synchronizationManager: synchronizationManager
        )
        self.framePipeline = FramePipeline(
            device: device,
            threadingManager: threadingManager
        )
        self.productionSystem = ProductionThreadingSystem(
            device: device,
            threadingManager: threadingManager,
            synchronizationManager: synchronizationManager
        )
        
        startSystemMonitoring()
    }
    
    func runComprehensiveDemo() async {
        print("🚀 Starting Comprehensive Threading System Demo")
        
        // Start multiple concurrent rendering streams
        await withTaskGroup(of: Void.self) { group in
            
            // Main rendering loop
            group.addTask { [weak self] in
                await self?.runMainRenderingLoop()
            }
            
            // Background processing
            group.addTask { [weak self] in
                await self?.runBackgroundProcessing()
            }
            
            // Resource management
            group.addTask { [weak self] in
                await self?.runResourceManagement()
            }
        }
    }
    
    private func runMainRenderingLoop() async {
        for frameIndex in 0..<100 {
            await productionSystem.renderFrameThreadSafe(frameIndex: frameIndex)
            systemMetrics.totalFramesProcessed += 1
            
            // Target 60 FPS
            try? await Task.sleep(nanoseconds: 16_666_666)
        }
    }
    
    private func runBackgroundProcessing() async {
        while systemMetrics.totalFramesProcessed < 100 {
            // Simulate background work (asset loading, etc.)
            try? await Task.sleep(nanoseconds: 100_000_000)  // 100ms
            print("🔄 Background processing cycle completed")
        }
    }
    
    private func runResourceManagement() async {
        while systemMetrics.totalFramesProcessed < 100 {
            // Monitor resource pools
            producerConsumer.getPoolStatistics()
            
            // Check pipeline status
            let pipelineStats = framePipeline.getPipelineStatistics()
            print("📊 Pipeline: \(pipelineStats.activeFrames)/\(pipelineStats.maxFramesInFlight) frames active")
            
            try? await Task.sleep(nanoseconds: 1_000_000_000)  // 1 second
        }
    }
    
    private func startSystemMonitoring() {
        Timer.scheduledTimer(withTimeInterval: 10.0, repeats: true) { _ in
            self.generateSystemReport()
        }
    }
    
    private func generateSystemReport() {
        let threadingMetrics = threadingManager.getPerformanceMetrics()
        let pipelineStats = framePipeline.getPipelineStatistics()
        
        systemMetrics.threadingEfficiency = threadingMetrics.parallelEfficiency
        
        print("\n=== System Performance Report ===")
        print("Frames Processed: \(systemMetrics.totalFramesProcessed)")
        print("Threading Efficiency: \(String(format: "%.1f%%", systemMetrics.threadingEfficiency * 100))")
        print("Active Pipeline Frames: \(pipelineStats.activeFrames)")
        print("CPU Frame Time: \(String(format: "%.2fms", threadingMetrics.cpuTime * 1000))")
        print("Thread Wait Time: \(String(format: "%.2fms", threadingMetrics.threadWaitTime * 1000))")
        
        // Stage distribution
        print("Stage Distribution:")
        for (stage, count) in pipelineStats.stageDistribution {
            print("   \(stage.description): \(count)")
        }
    }
}
```

## Best Practices and Common Pitfalls

### Threading Best Practices

1. **Use Command Queues Appropriately**: Separate graphics, compute, and transfer operations
2. **Implement Proper Synchronization**: Use events and fences for GPU-GPU sync
3. **Avoid CPU-GPU Stalls**: Never block the CPU waiting for GPU completion
4. **Design for Parallelism**: Structure code to maximize concurrent execution
5. **Monitor Resource Hazards**: Track resource access patterns

### Common Threading Pitfalls

1. **Resource Races**: Multiple threads accessing the same resource without synchronization
2. **Deadlocks**: Circular dependencies in synchronization primitives
3. **Excessive Context Switching**: Too many small tasks causing overhead
4. **Memory Barriers**: Forgetting to synchronize memory access between CPU and GPU
5. **Command Buffer Leaks**: Not properly completing or releasing command buffers

## Conclusion

Multi-threading and synchronization in Metal require careful orchestration of CPU and GPU resources. This lesson covered advanced patterns for maximizing parallel efficiency while maintaining data integrity and avoiding hazards.

Key takeaways:
- Use specialized command queues for different types of work
- Implement frame pipelining for maximum GPU utilization
- Build producer-consumer patterns for continuous processing
- Always include hazard detection in development builds
- Monitor performance metrics to optimize threading efficiency

The comprehensive threading system demonstrates how these concepts integrate to create a high-performance, production-ready Metal application. Tomorrow, we'll explore ray tracing and advanced lighting techniques, building upon this threading foundation to create sophisticated real-time rendering effects.