# Day 12: Performance Optimization

## Learning Objectives

By the end of this lesson, you will be able to:

1. **Master GPU profiling tools** including Instruments, Xcode GPU debugger, and Metal Performance HUD
2. **Identify performance bottlenecks** in graphics pipelines and compute workloads
3. **Optimize memory bandwidth** through efficient data structures and access patterns
4. **Implement advanced shader optimization techniques** for maximum GPU utilization
5. **Design efficient draw call batching** and reduce CPU overhead
6. **Profile and optimize** both CPU and GPU performance systematically
7. **Apply platform-specific optimizations** for iOS, macOS, and other Apple platforms
8. **Implement dynamic performance scaling** for consistent frame rates

## Introduction to Performance Optimization

Performance optimization in Metal applications requires a deep understanding of both CPU and GPU architectures, profiling tools, and optimization strategies. Modern graphics applications must balance visual quality with performance across diverse hardware configurations.

### Performance Optimization Philosophy

1. **Measure First**: Always profile before optimizing
2. **Target the Bottleneck**: Focus on the limiting factor
3. **Optimize for the Common Case**: Prioritize frequently executed code paths
4. **Platform-Specific Optimization**: Leverage hardware-specific features
5. **Quality vs. Performance Trade-offs**: Maintain visual fidelity while hitting performance targets

### Performance Metrics Overview

Key performance indicators for Metal applications:

- **Frame Rate (FPS)**: Target 60 FPS for smooth interaction
- **Frame Time**: Consistent frame times prevent stuttering
- **GPU Utilization**: Maximize hardware usage
- **Memory Bandwidth**: Minimize data transfer costs
- **Draw Calls**: Reduce CPU overhead
- **Shader ALU Utilization**: Optimize computational efficiency

## GPU Profiling Tools

### Metal Performance HUD

The Metal Performance HUD provides real-time performance metrics during development.

```swift
class MetalPerformanceMonitor {
    private var device: MTLDevice
    private var performanceHUD: Bool = false
    
    init(device: MTLDevice) {
        self.device = device
        setupPerformanceMonitoring()
    }
    
    private func setupPerformanceMonitoring() {
        #if DEBUG
        // Enable Metal Performance HUD in debug builds
        if let metalLayer = view.layer as? CAMetalLayer {
            metalLayer.allowsDisplayCompositing = false
            metalLayer.displaySyncEnabled = true
        }
        
        // Enable shader validation
        device.setShouldMaximizeConcurrentKernelExecution(true)
        #endif
    }
    
    func enablePerformanceHUD() {
        #if DEBUG
        performanceHUD = true
        // Metal Performance HUD is enabled via environment variables:
        // MTL_HUD_ENABLED=1
        // MTL_DEBUG_LAYER=1
        #endif
    }
    
    func logPerformanceMetrics() {
        #if DEBUG
        print("=== Performance Metrics ===")
        print("Device: \(device.name)")
        print("Max threads per threadgroup: \(device.maxThreadsPerThreadgroup)")
        print("Max buffer length: \(device.maxBufferLength)")
        print("Supports family: \(device.supportsFamily(.common3))")
        #endif
    }
}
```

### Xcode GPU Debugger Integration

```swift
class GPUDebugger {
    private let device: MTLDevice
    private var captureScope: MTLCaptureScope?
    
    init(device: MTLDevice) {
        self.device = device
        setupGPUCapture()
    }
    
    private func setupGPUCapture() {
        #if DEBUG
        // Set up Metal frame capture
        let captureManager = MTLCaptureManager.shared()
        
        if captureManager.supportsDestination(.gpuTraceDocument) {
            let captureDescriptor = MTLCaptureDescriptor()
            captureDescriptor.captureObject = device
            captureDescriptor.destination = .gpuTraceDocument
            captureDescriptor.outputURL = getDocumentsDirectory().appendingPathComponent("MetalCapture.gputrace")
            
            do {
                try captureManager.startCapture(with: captureDescriptor)
            } catch {
                print("Failed to start Metal capture: \(error)")
            }
        }
        
        // Create capture scope for targeted profiling
        captureScope = MTLCaptureManager.shared().makeCaptureScope(device: device)
        captureScope?.label = "Render Frame"
        #endif
    }
    
    func beginFrameCapture() {
        #if DEBUG
        captureScope?.begin()
        #endif
    }
    
    func endFrameCapture() {
        #if DEBUG
        captureScope?.end()
        #endif
    }
    
    private func getDocumentsDirectory() -> URL {
        let paths = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)
        return paths[0]
    }
}
```

### Instruments Integration

```swift
class InstrumentsProfiler {
    private var signpostLog: OSLog
    private var renderingCategory: OSSignpostID
    
    init() {
        signpostLog = OSLog(subsystem: "com.yourapp.graphics", category: "Rendering")
        renderingCategory = OSSignpostID(log: signpostLog)
    }
    
    func beginRenderPass(_ name: String) {
        os_signpost(.begin, log: signpostLog, name: "Render Pass", "%{public}s", name)
    }
    
    func endRenderPass() {
        os_signpost(.end, log: signpostLog, name: "Render Pass")
    }
    
    func markEvent(_ name: String, details: String = "") {
        os_signpost(.event, log: signpostLog, name: "Graphics Event", "%{public}s: %{public}s", name, details)
    }
    
    func profileFunction<T>(_ name: String, _ block: () throws -> T) rethrows -> T {
        os_signpost(.begin, log: signpostLog, name: "Function", "%{public}s", name)
        defer { os_signpost(.end, log: signpostLog, name: "Function") }
        return try block()
    }
}
```

## Performance Bottleneck Identification

### GPU Bottleneck Detection

```swift
class BottleneckAnalyzer {
    struct PerformanceMetrics {
        var frameTime: Double
        var vertexTime: Double
        var fragmentTime: Double
        var computeTime: Double
        var memoryBandwidth: Double
        var triangleCount: Int
        var drawCalls: Int
    }
    
    enum BottleneckType {
        case cpuBound
        case vertexBound
        case fragmentBound
        case memoryBound
        case computeBound
        case drawCallBound
    }
    
    func identifyBottleneck(metrics: PerformanceMetrics) -> BottleneckType {
        // CPU bound detection
        if metrics.frameTime > 16.67 && metrics.drawCalls > 1000 {
            return .drawCallBound
        }
        
        // Vertex bound detection
        let trianglesPerSecond = Double(metrics.triangleCount) / metrics.frameTime * 1000.0
        if trianglesPerSecond > 10_000_000 && metrics.vertexTime > metrics.fragmentTime {
            return .vertexBound
        }
        
        // Fragment bound detection
        if metrics.fragmentTime > metrics.vertexTime * 2.0 {
            return .fragmentBound
        }
        
        // Memory bound detection
        if metrics.memoryBandwidth > 100_000_000 { // 100 GB/s threshold
            return .memoryBound
        }
        
        // Compute bound detection
        if metrics.computeTime > metrics.frameTime * 0.3 {
            return .computeBound
        }
        
        return .cpuBound
    }
    
    func getOptimizationSuggestions(for bottleneck: BottleneckType) -> [String] {
        switch bottleneck {
        case .cpuBound:
            return [
                "Reduce number of state changes",
                "Implement instanced rendering",
                "Use compute shaders for CPU work",
                "Optimize buffer updates"
            ]
            
        case .vertexBound:
            return [
                "Reduce vertex shader complexity",
                "Implement level-of-detail (LOD)",
                "Use simpler vertex formats",
                "Reduce geometry complexity"
            ]
            
        case .fragmentBound:
            return [
                "Optimize fragment shader complexity",
                "Reduce texture sampling",
                "Implement early Z-testing",
                "Use lower resolution render targets"
            ]
            
        case .memoryBound:
            return [
                "Optimize texture compression",
                "Reduce buffer sizes",
                "Implement texture streaming",
                "Use more efficient data layouts"
            ]
            
        case .computeBound:
            return [
                "Optimize compute kernel algorithms",
                "Reduce threadgroup size",
                "Minimize memory accesses",
                "Use shared memory effectively"
            ]
            
        case .drawCallBound:
            return [
                "Batch draw calls",
                "Use instanced rendering",
                "Reduce state changes",
                "Implement indirect drawing"
            ]
        }
    }
}
```

### Automated Performance Testing

```swift
class PerformanceTester {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    private var frameTimer: CFTimeInterval = 0
    private var frameCount: Int = 0
    private var frameTimes: [Double] = []
    
    init(device: MTLDevice) {
        self.device = device
        self.commandQueue = device.makeCommandQueue()!
    }
    
    func beginFrame() {
        frameTimer = CFAbsoluteTimeGetCurrent()
    }
    
    func endFrame() {
        let frameTime = (CFAbsoluteTimeGetCurrent() - frameTimer) * 1000.0 // ms
        frameTimes.append(frameTime)
        frameCount += 1
        
        // Keep only recent frame times
        if frameTimes.count > 300 { // 5 seconds at 60 FPS
            frameTimes.removeFirst()
        }
    }
    
    func getPerformanceReport() -> PerformanceReport {
        let averageFrameTime = frameTimes.reduce(0, +) / Double(frameTimes.count)
        let minFrameTime = frameTimes.min() ?? 0
        let maxFrameTime = frameTimes.max() ?? 0
        let targetFrameTime = 16.67 // 60 FPS
        
        // Calculate frame time consistency
        let variance = frameTimes.reduce(0) { result, frameTime in
            result + pow(frameTime - averageFrameTime, 2)
        } / Double(frameTimes.count)
        let standardDeviation = sqrt(variance)
        
        // Percentiles
        let sortedFrameTimes = frameTimes.sorted()
        let count = sortedFrameTimes.count
        let p95 = sortedFrameTimes[Int(Double(count) * 0.95)]
        let p99 = sortedFrameTimes[Int(Double(count) * 0.99)]
        
        return PerformanceReport(
            averageFrameTime: averageFrameTime,
            minFrameTime: minFrameTime,
            maxFrameTime: maxFrameTime,
            targetFrameTime: targetFrameTime,
            standardDeviation: standardDeviation,
            p95FrameTime: p95,
            p99FrameTime: p99,
            frameCount: frameCount
        )
    }
}

struct PerformanceReport {
    let averageFrameTime: Double
    let minFrameTime: Double
    let maxFrameTime: Double
    let targetFrameTime: Double
    let standardDeviation: Double
    let p95FrameTime: Double
    let p99FrameTime: Double
    let frameCount: Int
    
    var averageFPS: Double { 1000.0 / averageFrameTime }
    var isPerformanceTarget: Bool { p95FrameTime <= targetFrameTime }
    var consistencyScore: Double { max(0, 1 - (standardDeviation / targetFrameTime)) }
}
```

## Memory Bandwidth Optimization

### Efficient Data Structures

```swift
// Structure of Arrays vs Array of Structures optimization
struct ParticleSOA {
    var positions: MTLBuffer
    var velocities: MTLBuffer
    var colors: MTLBuffer
    var lifetimes: MTLBuffer
}

struct ParticleAOS {
    var particles: MTLBuffer // Array of complete particle structs
}

class MemoryLayoutOptimizer {
    private let device: MTLDevice
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func createOptimizedParticleBuffer(count: Int, accessPattern: AccessPattern) -> ParticleSOA? {
        let positionSize = count * MemoryLayout<SIMD3<Float>>.stride
        let velocitySize = count * MemoryLayout<SIMD3<Float>>.stride
        let colorSize = count * MemoryLayout<SIMD4<Float>>.stride
        let lifetimeSize = count * MemoryLayout<Float>.stride
        
        let options: MTLResourceOptions
        switch accessPattern {
        case .frequentCPUAccess:
            options = .storageModeShared
        case .gpuOnly:
            options = .storageModePrivate
        case .readback:
            options = [.storageModeShared, .cpuCacheModeWriteCombined]
        }
        
        guard let positions = device.makeBuffer(length: positionSize, options: options),
              let velocities = device.makeBuffer(length: velocitySize, options: options),
              let colors = device.makeBuffer(length: colorSize, options: options),
              let lifetimes = device.makeBuffer(length: lifetimeSize, options: options) else {
            return nil
        }
        
        positions.label = "Particle Positions"
        velocities.label = "Particle Velocities"
        colors.label = "Particle Colors"
        lifetimes.label = "Particle Lifetimes"
        
        return ParticleSOA(
            positions: positions,
            velocities: velocities,
            colors: colors,
            lifetimes: lifetimes
        )
    }
}

enum AccessPattern {
    case frequentCPUAccess
    case gpuOnly
    case readback
}
```

### Memory Pool Management

```swift
class MetalMemoryPool {
    private let device: MTLDevice
    private var availableBuffers: [Int: [MTLBuffer]] = [:]
    private var usedBuffers: Set<MTLBuffer> = []
    private let poolLock = NSLock()
    
    init(device: MTLDevice) {
        self.device = device
        preallocateCommonSizes()
    }
    
    private func preallocateCommonSizes() {
        let commonSizes = [1024, 4096, 16384, 65536, 262144, 1048576, 4194304]
        
        for size in commonSizes {
            availableBuffers[size] = []
            
            // Pre-allocate a few buffers of each size
            for _ in 0..<4 {
                if let buffer = device.makeBuffer(length: size, options: .storageModeShared) {
                    availableBuffers[size]?.append(buffer)
                }
            }
        }
    }
    
    func acquireBuffer(minimumSize: Int) -> MTLBuffer? {
        poolLock.lock()
        defer { poolLock.unlock() }
        
        // Find the smallest suitable buffer size
        let suitableSize = availableBuffers.keys
            .filter { $0 >= minimumSize }
            .min() ?? minimumSize
        
        // Try to get a buffer from the pool
        if var buffersOfSize = availableBuffers[suitableSize], !buffersOfSize.isEmpty {
            let buffer = buffersOfSize.removeLast()
            availableBuffers[suitableSize] = buffersOfSize
            usedBuffers.insert(buffer)
            return buffer
        }
        
        // Create a new buffer if none available
        let buffer = device.makeBuffer(length: suitableSize, options: .storageModeShared)
        if let buffer = buffer {
            usedBuffers.insert(buffer)
        }
        return buffer
    }
    
    func releaseBuffer(_ buffer: MTLBuffer) {
        poolLock.lock()
        defer { poolLock.unlock() }
        
        guard usedBuffers.contains(buffer) else { return }
        
        usedBuffers.remove(buffer)
        let size = buffer.length
        
        if availableBuffers[size] == nil {
            availableBuffers[size] = []
        }
        
        availableBuffers[size]?.append(buffer)
        
        // Limit pool size to prevent memory bloat
        if let buffers = availableBuffers[size], buffers.count > 10 {
            availableBuffers[size] = Array(buffers.suffix(10))
        }
    }
    
    func getMemoryUsage() -> (used: Int, available: Int, total: Int) {
        poolLock.lock()
        defer { poolLock.unlock() }
        
        let used = usedBuffers.reduce(0) { $0 + $1.length }
        let available = availableBuffers.values.flatMap { $0 }.reduce(0) { $0 + $1.length }
        
        return (used: used, available: available, total: used + available)
    }
}
```

### Texture Compression and Streaming

```swift
class TextureOptimizer {
    private let device: MTLDevice
    private let textureLoader: MTKTextureLoader
    
    init(device: MTLDevice) {
        self.device = device
        self.textureLoader = MTKTextureLoader(device: device)
    }
    
    func loadOptimizedTexture(named name: String, 
                             compressionQuality: CompressionQuality = .balanced) -> MTLTexture? {
        
        let options = getOptimalTextureOptions(for: compressionQuality)
        
        do {
            let texture = try textureLoader.newTexture(name: name,
                                                     scaleFactor: 1.0,
                                                     bundle: Bundle.main,
                                                     options: options)
            
            // Generate mipmaps if beneficial
            if shouldGenerateMipmaps(for: texture) {
                generateMipmaps(for: texture)
            }
            
            return texture
            
        } catch {
            print("Failed to load texture \(name): \(error)")
            return nil
        }
    }
    
    private func getOptimalTextureOptions(for quality: CompressionQuality) -> [MTKTextureLoader.Option: Any] {
        var options: [MTKTextureLoader.Option: Any] = [:]
        
        // Select appropriate pixel format based on device capabilities
        if device.supportsFamily(.apple3) {
            // Use ASTC compression on newer devices
            switch quality {
            case .high:
                options[.texturePixelFormat] = MTLPixelFormat.astc_4x4_ldr
            case .balanced:
                options[.texturePixelFormat] = MTLPixelFormat.astc_6x6_ldr
            case .performance:
                options[.texturePixelFormat] = MTLPixelFormat.astc_8x8_ldr
            }
        } else {
            // Fallback to traditional formats
            options[.texturePixelFormat] = MTLPixelFormat.bc7_rgbaUnorm
        }
        
        options[.generateMipmaps] = true
        options[.SRGB] = false // Handle sRGB conversion manually
        
        return options
    }
    
    private func shouldGenerateMipmaps(for texture: MTLTexture) -> Bool {
        return texture.width > 256 || texture.height > 256
    }
    
    private func generateMipmaps(for texture: MTLTexture) {
        guard let commandBuffer = device.makeCommandQueue()?.makeCommandBuffer(),
              let encoder = commandBuffer.makeBlitCommandEncoder() else {
            return
        }
        
        encoder.generateMipmaps(for: texture)
        encoder.endEncoding()
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
    }
}

enum CompressionQuality {
    case high
    case balanced
    case performance
}
```

## Shader Optimization Techniques

### Arithmetic Optimization

```metal
// Optimized shader techniques
#include <metal_stdlib>
using namespace metal;

// Use native math functions when possible
float fastLength(float3 v) {
    return fast::length(v); // Hardware-optimized
}

float fastNormalize(float3 v) {
    return fast::normalize(v); // Single instruction
}

// Avoid expensive operations in inner loops
fragment float4 optimizedFragment(
    VertexOutput input [[stage_in]],
    texture2d<float> diffuseTexture [[texture(0)]],
    sampler textureSampler [[sampler(0)]],
    constant LightData& lightData [[buffer(0)]]
) {
    // Pre-compute common values
    float3 normal = normalize(input.normal);
    float3 viewDir = normalize(input.viewDirection);
    
    // Use half precision for intermediate calculations when possible
    half3 diffuseColor = half3(diffuseTexture.sample(textureSampler, input.texCoord).rgb);
    
    half3 finalColor = half3(0.0h);
    
    // Unroll small loops for better performance
    for (int i = 0; i < 4; i++) {
        half3 lightDir = half3(normalize(lightData.lights[i].position - input.worldPosition));
        half NdotL = saturate(dot(half3(normal), lightDir));
        finalColor += diffuseColor * lightData.lights[i].color * NdotL;
    }
    
    return float4(finalColor, 1.0);
}

// Branch reduction techniques
float conditionalValue(float condition, float trueValue, float falseValue) {
    // Use mix instead of if-else when possible
    return mix(falseValue, trueValue, step(0.5, condition));
}

// Texture sampling optimization
float4 optimizedTextureSample(texture2d<float> tex, sampler smp, float2 uv) {
    // Use appropriate precision
    return tex.sample(smp, uv);
}

// Vectorization for SIMD efficiency
float4 vectorizedOperation(float4 a, float4 b, float4 c) {
    // Process 4 values simultaneously
    return a * b + c; // Single vector instruction
}
```

### Register Pressure Reduction

```metal
// Minimize register usage
fragment float4 lowRegisterPressureFragment(
    VertexOutput input [[stage_in]],
    texture2d<float> tex0 [[texture(0)]],
    texture2d<float> tex1 [[texture(1)]],
    sampler smp [[sampler(0)]]
) {
    // Reuse variables instead of creating new ones
    float4 color = tex0.sample(smp, input.texCoord);
    
    // Process components in stages to reduce register pressure
    color.rgb *= 0.8;
    color.a = tex1.sample(smp, input.texCoord).r;
    
    // Use immediate constants when possible
    color.rgb += 0.2; // Better than loading from constant buffer
    
    return color;
}

// Shader variants for different quality levels
fragment float4 highQualityFragment(VertexOutput input [[stage_in]]) {
    // Full calculations with all features
    return float4(1.0);
}

fragment float4 mediumQualityFragment(VertexOutput input [[stage_in]]) {
    // Reduced calculations, fewer texture samples
    return float4(1.0);
}

fragment float4 lowQualityFragment(VertexOutput input [[stage_in]]) {
    // Minimal calculations for best performance
    return float4(1.0);
}
```

### Compute Shader Optimization

```metal
// Optimized particle update kernel
kernel void optimizedParticleUpdate(
    device Particle* particles [[buffer(0)]],
    constant ParticleParams& params [[buffer(1)]],
    uint threadId [[thread_position_in_grid]]
) {
    if (threadId >= params.particleCount) return;
    
    // Use local variables to reduce memory traffic
    Particle particle = particles[threadId];
    
    // Early exit for dead particles
    if (particle.life <= 0.0f) return;
    
    // Batch calculations
    float3 acceleration = params.gravity + params.wind * particle.windFactor;
    
    // Update using efficient integration
    particle.velocity += acceleration * params.deltaTime;
    particle.position += particle.velocity * params.deltaTime;
    particle.life -= params.deltaTime;
    
    // Write back only if particle is still alive
    if (particle.life > 0.0f) {
        particles[threadId] = particle;
    } else {
        particles[threadId].life = -1.0f; // Mark as dead
    }
}

// Shared memory optimization
kernel void optimizedReduction(
    device const float* input [[buffer(0)]],
    device float* output [[buffer(1)]],
    uint threadId [[thread_position_in_grid]],
    uint threadIdInGroup [[thread_position_in_threadgroup]],
    uint threadgroupId [[threadgroup_position_in_grid]]
) {
    threadgroup float sharedData[256];
    
    // Coalesced global memory access
    uint globalIndex = threadgroupId * 512 + threadIdInGroup;
    
    // Load two elements per thread to reduce kernel launches
    sharedData[threadIdInGroup] = 
        input[globalIndex] + input[globalIndex + 256];
    
    threadgroup_barrier(mem_flags::mem_threadgroup);
    
    // Unrolled reduction for better performance
    if (threadIdInGroup < 128) {
        sharedData[threadIdInGroup] += sharedData[threadIdInGroup + 128];
    }
    threadgroup_barrier(mem_flags::mem_threadgroup);
    
    if (threadIdInGroup < 64) {
        sharedData[threadIdInGroup] += sharedData[threadIdInGroup + 64];
    }
    threadgroup_barrier(mem_flags::mem_threadgroup);
    
    // Final warp-level reduction
    if (threadIdInGroup < 32) {
        sharedData[threadIdInGroup] += sharedData[threadIdInGroup + 32];
        sharedData[threadIdInGroup] += sharedData[threadIdInGroup + 16];
        sharedData[threadIdInGroup] += sharedData[threadIdInGroup + 8];
        sharedData[threadIdInGroup] += sharedData[threadIdInGroup + 4];
        sharedData[threadIdInGroup] += sharedData[threadIdInGroup + 2];
        sharedData[threadIdInGroup] += sharedData[threadIdInGroup + 1];
    }
    
    if (threadIdInGroup == 0) {
        output[threadgroupId] = sharedData[0];
    }
}
```

## Draw Call Optimization

### Batch Rendering System

```swift
class BatchRenderer {
    private let device: MTLDevice
    private var batches: [RenderBatch] = []
    private var instanceBuffer: MTLBuffer?
    private let maxInstancesPerBatch = 1000
    
    init(device: MTLDevice) {
        self.device = device
        setupInstanceBuffer()
    }
    
    private func setupInstanceBuffer() {
        let bufferSize = maxInstancesPerBatch * MemoryLayout<InstanceData>.stride
        instanceBuffer = device.makeBuffer(length: bufferSize, options: .storageModeShared)
        instanceBuffer?.label = "Instance Data Buffer"
    }
    
    func addDrawCall(mesh: Mesh, material: Material, transform: matrix_float4x4, color: SIMD4<Float>) {
        let drawCall = DrawCall(mesh: mesh, material: material, transform: transform, color: color)
        
        // Find or create batch
        if let batchIndex = findCompatibleBatch(for: drawCall) {
            batches[batchIndex].drawCalls.append(drawCall)
        } else {
            let newBatch = RenderBatch(material: material, mesh: mesh, drawCalls: [drawCall])
            batches.append(newBatch)
        }
    }
    
    private func findCompatibleBatch(for drawCall: DrawCall) -> Int? {
        return batches.firstIndex { batch in
            batch.mesh.vertexBuffer === drawCall.mesh.vertexBuffer &&
            batch.material.pipelineState === drawCall.material.pipelineState &&
            batch.drawCalls.count < maxInstancesPerBatch
        }
    }
    
    func renderBatches(encoder: MTLRenderCommandEncoder) {
        for batch in batches {
            if batch.drawCalls.isEmpty { continue }
            
            // Set pipeline state and resources
            encoder.setRenderPipelineState(batch.material.pipelineState)
            encoder.setVertexBuffer(batch.mesh.vertexBuffer, offset: 0, index: 0)
            
            // Prepare instance data
            let instanceData = prepareInstanceData(for: batch)
            let instanceCount = batch.drawCalls.count
            
            // Copy instance data to buffer
            if let instanceBuffer = instanceBuffer {
                let pointer = instanceBuffer.contents().bindMemory(to: InstanceData.self, capacity: instanceCount)
                for (index, drawCall) in batch.drawCalls.enumerated() {
                    pointer[index] = InstanceData(
                        modelMatrix: drawCall.transform,
                        color: drawCall.color
                    )
                }
                
                encoder.setVertexBuffer(instanceBuffer, offset: 0, index: 1)
            }
            
            // Draw instanced
            if let indexBuffer = batch.mesh.indexBuffer {
                encoder.drawIndexedPrimitives(
                    type: .triangle,
                    indexCount: batch.mesh.indexCount,
                    indexType: .uint32,
                    indexBuffer: indexBuffer,
                    indexBufferOffset: 0,
                    instanceCount: instanceCount
                )
            } else {
                encoder.drawPrimitives(
                    type: .triangle,
                    vertexStart: 0,
                    vertexCount: batch.mesh.vertexCount,
                    instanceCount: instanceCount
                )
            }
        }
        
        // Clear batches for next frame
        batches.removeAll(keepingCapacity: true)
    }
    
    private func prepareInstanceData(for batch: RenderBatch) -> [InstanceData] {
        return batch.drawCalls.map { drawCall in
            InstanceData(modelMatrix: drawCall.transform, color: drawCall.color)
        }
    }
}

struct RenderBatch {
    let material: Material
    let mesh: Mesh
    var drawCalls: [DrawCall]
}

struct DrawCall {
    let mesh: Mesh
    let material: Material
    let transform: matrix_float4x4
    let color: SIMD4<Float>
}

struct InstanceData {
    let modelMatrix: matrix_float4x4
    let color: SIMD4<Float>
}
```

### Indirect Drawing

```swift
class IndirectRenderer {
    private let device: MTLDevice
    private var indirectCommandBuffer: MTLIndirectCommandBuffer?
    private var drawArgumentsBuffer: MTLBuffer?
    
    init(device: MTLDevice, maxCommands: Int) {
        self.device = device
        setupIndirectBuffers(maxCommands: maxCommands)
    }
    
    private func setupIndirectBuffers(maxCommands: Int) {
        // Create indirect command buffer
        let descriptor = MTLIndirectCommandBufferDescriptor()
        descriptor.commandTypes = [.drawIndexed]
        descriptor.inheritBuffers = false
        descriptor.inheritPipelineState = false
        descriptor.maxVertexBufferBindCount = 3
        descriptor.maxFragmentBufferBindCount = 3
        
        indirectCommandBuffer = device.makeIndirectCommandBuffer(
            descriptor: descriptor,
            maxCommandCount: maxCommands,
            options: []
        )
        
        // Create buffer for draw arguments
        let argumentsSize = maxCommands * MemoryLayout<MTLDrawIndexedPrimitivesIndirectArguments>.stride
        drawArgumentsBuffer = device.makeBuffer(length: argumentsSize, options: .storageModeShared)
    }
    
    func prepareIndirectCommands(drawCalls: [IndirectDrawCall]) {
        guard let indirectCommandBuffer = indirectCommandBuffer,
              let argumentsBuffer = drawArgumentsBuffer else { return }
        
        // Populate draw arguments
        let argumentsPointer = argumentsBuffer.contents()
            .bindMemory(to: MTLDrawIndexedPrimitivesIndirectArguments.self, capacity: drawCalls.count)
        
        for (index, drawCall) in drawCalls.enumerated() {
            argumentsPointer[index] = MTLDrawIndexedPrimitivesIndirectArguments(
                indexCount: UInt32(drawCall.indexCount),
                instanceCount: UInt32(drawCall.instanceCount),
                indexStart: UInt32(drawCall.indexStart),
                baseVertex: Int32(drawCall.baseVertex),
                baseInstance: UInt32(drawCall.baseInstance)
            )
            
            // Configure indirect command
            let command = indirectCommandBuffer.indirectRenderCommand(at: index)
            command.setRenderPipelineState(drawCall.pipelineState)
            command.setVertexBuffer(drawCall.vertexBuffer, offset: 0, at: 0)
            command.setVertexBuffer(drawCall.instanceBuffer, offset: 0, at: 1)
            // Set other buffers and textures...
        }
    }
    
    func executeIndirectCommands(encoder: MTLRenderCommandEncoder, commandCount: Int) {
        guard let indirectCommandBuffer = indirectCommandBuffer,
              let argumentsBuffer = drawArgumentsBuffer else { return }
        
        encoder.executeCommandsInBuffer(
            indirectCommandBuffer,
            with: argumentsBuffer,
            range: NSRange(location: 0, length: commandCount)
        )
    }
}

struct IndirectDrawCall {
    let pipelineState: MTLRenderPipelineState
    let vertexBuffer: MTLBuffer
    let indexBuffer: MTLBuffer
    let instanceBuffer: MTLBuffer
    let indexCount: Int
    let instanceCount: Int
    let indexStart: Int
    let baseVertex: Int
    let baseInstance: Int
}
```

## Platform-Specific Optimizations

### iOS/iPadOS Optimizations

```swift
class IOSOptimizer {
    private let device: MTLDevice
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func optimizeForThermalState() -> QualitySettings {
        let thermalState = ProcessInfo.processInfo.thermalState
        
        switch thermalState {
        case .nominal:
            return QualitySettings(
                textureResolution: 1.0,
                effectQuality: .high,
                particleCount: 1000,
                shadowResolution: 2048
            )
            
        case .fair:
            return QualitySettings(
                textureResolution: 0.8,
                effectQuality: .medium,
                particleCount: 500,
                shadowResolution: 1024
            )
            
        case .serious:
            return QualitySettings(
                textureResolution: 0.6,
                effectQuality: .low,
                particleCount: 200,
                shadowResolution: 512
            )
            
        case .critical:
            return QualitySettings(
                textureResolution: 0.5,
                effectQuality: .disabled,
                particleCount: 50,
                shadowResolution: 256
            )
            
        @unknown default:
            return QualitySettings.default
        }
    }
    
    func optimizeForBatteryLevel() -> PerformanceMode {
        let batteryLevel = UIDevice.current.batteryLevel
        let batteryState = UIDevice.current.batteryState
        
        if batteryState == .charging {
            return .performance
        }
        
        switch batteryLevel {
        case 0.5...1.0:
            return .performance
        case 0.2..<0.5:
            return .balanced
        default:
            return .battery
        }
    }
    
    func configureTileMemoryOptimization() {
        // iOS tile-based deferred rendering optimizations
        // Minimize render target switches
        // Keep render targets as small as possible
        // Use memoryless render targets when possible
    }
}

struct QualitySettings {
    let textureResolution: Float
    let effectQuality: EffectQuality
    let particleCount: Int
    let shadowResolution: Int
    
    static let `default` = QualitySettings(
        textureResolution: 1.0,
        effectQuality: .medium,
        particleCount: 500,
        shadowResolution: 1024
    )
}

enum EffectQuality {
    case disabled
    case low
    case medium
    case high
}

enum PerformanceMode {
    case battery
    case balanced
    case performance
}
```

### macOS Optimizations

```swift
class MacOSOptimizer {
    private let device: MTLDevice
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func optimizeForDiscreteGPU() -> OptimizationSettings {
        if device.isRemovable || device.registryID > 0 {
            // Discrete GPU - can handle higher workloads
            return OptimizationSettings(
                useHighPrecisionFloats: true,
                enableAdvancedEffects: true,
                maxTextureResolution: 4096,
                preferPerformanceOverBattery: true
            )
        } else {
            // Integrated GPU - optimize for power efficiency
            return OptimizationSettings(
                useHighPrecisionFloats: false,
                enableAdvancedEffects: false,
                maxTextureResolution: 2048,
                preferPerformanceOverBattery: false
            )
        }
    }
    
    func optimizeForMemoryPressure() {
        let memoryPressure = getMemoryPressure()
        
        switch memoryPressure {
        case .normal:
            // Use full quality settings
            break
        case .warning:
            // Reduce texture quality and buffer sizes
            reduceMemoryUsage(factor: 0.75)
        case .critical:
            // Aggressive memory reduction
            reduceMemoryUsage(factor: 0.5)
        }
    }
    
    private func getMemoryPressure() -> MemoryPressure {
        // Simplified memory pressure detection
        let totalMemory = ProcessInfo.processInfo.physicalMemory
        let usedMemory = getUsedMemory()
        let ratio = Double(usedMemory) / Double(totalMemory)
        
        if ratio > 0.9 {
            return .critical
        } else if ratio > 0.7 {
            return .warning
        } else {
            return .normal
        }
    }
    
    private func getUsedMemory() -> UInt64 {
        // Platform-specific memory usage detection
        return 0 // Simplified
    }
    
    private func reduceMemoryUsage(factor: Double) {
        // Implement memory reduction strategies
    }
}

enum MemoryPressure {
    case normal
    case warning
    case critical
}

struct OptimizationSettings {
    let useHighPrecisionFloats: Bool
    let enableAdvancedEffects: Bool
    let maxTextureResolution: Int
    let preferPerformanceOverBattery: Bool
}
```

## Dynamic Performance Scaling

### Adaptive Quality System

```swift
class AdaptiveQualityManager {
    private var currentFPS: Double = 60.0
    private var targetFPS: Double = 60.0
    private var qualityLevel: Float = 1.0
    private let frameTimeHistory: RingBuffer<Double>
    
    private var settings: AdaptiveSettings
    
    init(targetFPS: Double = 60.0) {
        self.targetFPS = targetFPS
        self.frameTimeHistory = RingBuffer<Double>(capacity: 60)
        self.settings = AdaptiveSettings.default
    }
    
    func updatePerformanceMetrics(frameTime: Double) {
        frameTimeHistory.append(frameTime)
        currentFPS = 1000.0 / frameTime
        
        adjustQuality()
    }
    
    private func adjustQuality() {
        let averageFrameTime = frameTimeHistory.average()
        let targetFrameTime = 1000.0 / targetFPS
        let performanceRatio = averageFrameTime / targetFrameTime
        
        if performanceRatio > 1.1 { // Running slow
            qualityLevel = max(0.1, qualityLevel - 0.05)
        } else if performanceRatio < 0.9 { // Running fast
            qualityLevel = min(1.0, qualityLevel + 0.02)
        }
        
        updateSettings()
    }
    
    private func updateSettings() {
        settings = AdaptiveSettings(
            renderScale: qualityLevel,
            shadowResolution: Int(1024 * qualityLevel),
            particleCount: Int(1000 * qualityLevel),
            effectQuality: getEffectQuality(for: qualityLevel),
            lodBias: 1.0 - qualityLevel * 0.5,
            enableAdvancedEffects: qualityLevel > 0.7
        )
    }
    
    private func getEffectQuality(for level: Float) -> EffectQuality {
        switch level {
        case 0.8...1.0: return .high
        case 0.5..<0.8: return .medium
        case 0.2..<0.5: return .low
        default: return .disabled
        }
    }
    
    func getCurrentSettings() -> AdaptiveSettings {
        return settings
    }
}

struct AdaptiveSettings {
    let renderScale: Float
    let shadowResolution: Int
    let particleCount: Int
    let effectQuality: EffectQuality
    let lodBias: Float
    let enableAdvancedEffects: Bool
    
    static let `default` = AdaptiveSettings(
        renderScale: 1.0,
        shadowResolution: 1024,
        particleCount: 1000,
        effectQuality: .high,
        lodBias: 0.0,
        enableAdvancedEffects: true
    )
}

class RingBuffer<T> {
    private var buffer: [T]
    private var index: Int = 0
    private let capacity: Int
    
    init(capacity: Int) {
        self.capacity = capacity
        self.buffer = []
        self.buffer.reserveCapacity(capacity)
    }
    
    func append(_ item: T) {
        if buffer.count < capacity {
            buffer.append(item)
        } else {
            buffer[index] = item
            index = (index + 1) % capacity
        }
    }
    
    func average() -> Double where T == Double {
        guard !buffer.isEmpty else { return 0.0 }
        return buffer.reduce(0, +) / Double(buffer.count)
    }
}
```

## Performance Best Practices

### CPU-GPU Synchronization

```swift
class SynchronizationOptimizer {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    private var frameBufferIndex: Int = 0
    private let maxBuffersInFlight = 3
    
    // Triple buffering for smooth frame pacing
    private var uniformBuffers: [MTLBuffer] = []
    private var semaphore: DispatchSemaphore
    
    init(device: MTLDevice) {
        self.device = device
        self.commandQueue = device.makeCommandQueue()!
        self.semaphore = DispatchSemaphore(value: maxBuffersInFlight)
        
        setupTripleBuffering()
    }
    
    private func setupTripleBuffering() {
        for _ in 0..<maxBuffersInFlight {
            guard let buffer = device.makeBuffer(
                length: MemoryLayout<Uniforms>.stride,
                options: .storageModeShared
            ) else { continue }
            
            uniformBuffers.append(buffer)
        }
    }
    
    func beginFrame() {
        // Wait for previous frame to complete
        semaphore.wait()
        
        frameBufferIndex = (frameBufferIndex + 1) % maxBuffersInFlight
    }
    
    func getCurrentUniformBuffer() -> MTLBuffer {
        return uniformBuffers[frameBufferIndex]
    }
    
    func submitFrame(commandBuffer: MTLCommandBuffer) {
        commandBuffer.addCompletedHandler { _ in
            self.semaphore.signal()
        }
        
        commandBuffer.commit()
    }
    
    // Asynchronous resource updates
    func updateResourcesAsync<T>(_ data: T, to buffer: MTLBuffer) {
        DispatchQueue.global(qos: .userInitiated).async {
            let pointer = buffer.contents().bindMemory(to: T.self, capacity: 1)
            pointer.pointee = data
        }
    }
}

struct Uniforms {
    var modelMatrix: matrix_float4x4
    var viewMatrix: matrix_float4x4
    var projectionMatrix: matrix_float4x4
    var time: Float
}
```

### Memory Management Best Practices

```swift
class MemoryManager {
    private let device: MTLDevice
    private var memoryWarningObserver: NSObjectProtocol?
    
    init(device: MTLDevice) {
        self.device = device
        setupMemoryWarningHandling()
    }
    
    deinit {
        if let observer = memoryWarningObserver {
            NotificationCenter.default.removeObserver(observer)
        }
    }
    
    private func setupMemoryWarningHandling() {
        #if os(iOS) || os(tvOS)
        memoryWarningObserver = NotificationCenter.default.addObserver(
            forName: UIApplication.didReceiveMemoryWarningNotification,
            object: nil,
            queue: .main
        ) { _ in
            self.handleMemoryWarning()
        }
        #endif
    }
    
    private func handleMemoryWarning() {
        // Implement memory cleanup strategies
        clearUnusedTextures()
        compactBufferPools()
        reduceQualitySettings()
    }
    
    private func clearUnusedTextures() {
        // Clear texture cache
    }
    
    private func compactBufferPools() {
        // Reduce buffer pool sizes
    }
    
    private func reduceQualitySettings() {
        // Temporarily reduce quality to free memory
    }
}
```

## Summary

This comprehensive lesson covered performance optimization in Metal:

1. **Profiling tools** like Instruments, GPU Debugger, and Performance HUD provide essential performance insights
2. **Bottleneck identification** helps focus optimization efforts on the most impactful areas
3. **Memory bandwidth optimization** through efficient data structures and access patterns
4. **Shader optimization** techniques maximize GPU computational efficiency
5. **Draw call optimization** reduces CPU overhead through batching and indirect rendering
6. **Platform-specific optimizations** leverage unique hardware capabilities
7. **Dynamic performance scaling** maintains consistent frame rates across varying conditions
8. **Best practices** for synchronization and memory management ensure stable performance

Performance optimization is an iterative process that requires continuous measurement, analysis, and refinement. The next lesson will explore Metal Performance Shaders (MPS) for specialized high-performance computing tasks.