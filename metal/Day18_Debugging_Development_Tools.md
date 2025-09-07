# Day 18: Debugging & Development Tools for Metal

## Learning Objectives

By the end of this lesson, you will:
- Master Metal's debugging tools including GPU Frame Capture and Performance HUD
- Implement source-level shader debugging techniques
- Analyze GPU timeline and performance bottlenecks systematically
- Build comprehensive error handling and validation systems
- Create automated testing frameworks for graphics applications
- Establish professional debugging workflows for production development
- Understand Metal System Trace and advanced profiling techniques

## Introduction: Professional Metal Development Workflows

Debugging graphics applications presents unique challenges that traditional software debugging approaches cannot address. GPU execution is massively parallel, asynchronous, and often opaque to conventional debugging tools. This lesson explores comprehensive debugging strategies that professional Metal developers use to ship robust, high-performance applications.

Modern Metal applications involve complex interactions between CPU and GPU, multiple render passes, compute dispatches, and resource management systems. When issues arise—whether performance bottlenecks, rendering artifacts, or crashes—systematic debugging approaches are essential for efficient problem resolution.

## Metal Debugging Tools Mastery

### GPU Frame Capture and Analysis

The Metal GPU Frame Capture is your primary tool for understanding GPU behavior:

```swift
import Metal
import MetalKit

class MetalDebugger {
    let device: MTLDevice
    let commandQueue: MTLCommandQueue
    
    // Debug configuration
    private var debugConfig = DebugConfiguration()
    private var captureManager: MTLCaptureManager
    private var frameStats = FrameStatistics()
    
    struct DebugConfiguration {
        var enableAPIValidation = true
        var enableShaderValidation = true
        var enableGPUValidation = true
        var captureNextFrame = false
        var enablePerformanceHUD = false
        var verboseLogging = false
    }
    
    struct FrameStatistics {
        var frameNumber: Int = 0
        var drawCallCount: Int = 0
        var computeDispatchCount: Int = 0
        var bufferAllocations: Int = 0
        var textureAllocations: Int = 0
        var commandBufferCount: Int = 0
        var totalGPUTime: Double = 0
        var totalCPUTime: Double = 0
    }
    
    init(device: MTLDevice) {
        self.device = device
        
        guard let queue = device.makeCommandQueue() else {
            fatalError("Could not create command queue")
        }
        self.commandQueue = queue
        self.captureManager = MTLCaptureManager.shared()
        
        setupDebugEnvironment()
        configureValidation()
    }
    
    private func setupDebugEnvironment() {
        // Enable Metal validation in debug builds
        #if DEBUG
        debugConfig.enableAPIValidation = true
        debugConfig.enableShaderValidation = true
        debugConfig.enableGPUValidation = true
        debugConfig.verboseLogging = true
        #endif
        
        // Configure capture manager
        captureManager.defaultCaptureScope = captureManager.makeCaptureScope(device: device)
        captureManager.defaultCaptureScope?.label = "Main Render Scope"
    }
    
    private func configureValidation() {
        // Set environment variables for validation (in a real app, these would be set externally)
        if debugConfig.enableAPIValidation {
            // Metal API validation catches incorrect API usage
            setenv("METAL_DEVICE_WRAPPER_TYPE", "1", 1)
        }
        
        if debugConfig.enableShaderValidation {
            // Shader validation catches shader errors and undefined behavior
            setenv("METAL_SHADER_VALIDATION", "1", 1)
        }
        
        if debugConfig.enableGPUValidation {
            // GPU validation catches more complex issues but impacts performance
            setenv("METAL_DEBUG_ERROR_MODE", "1", 1)
        }
    }
    
    func beginFrameCapture(label: String = "Debug Frame") {
        guard !captureManager.isCapturing else {
            print("⚠️ Capture already in progress")
            return
        }
        
        let captureDescriptor = MTLCaptureDescriptor()
        captureDescriptor.captureObject = device
        captureDescriptor.destination = .developerTools
        
        do {
            try captureManager.startCapture(with: captureDescriptor)
            print("📸 Started frame capture: \(label)")
        } catch {
            print("❌ Failed to start capture: \(error)")
        }
    }
    
    func endFrameCapture() {
        guard captureManager.isCapturing else {
            print("⚠️ No capture in progress")
            return
        }
        
        captureManager.stopCapture()
        print("📸 Frame capture completed")
    }
    
    func createInstrumentedCommandBuffer(label: String) -> MTLCommandBuffer? {
        guard let commandBuffer = commandQueue.makeCommandBuffer() else {
            return nil
        }
        
        commandBuffer.label = label
        frameStats.commandBufferCount += 1
        
        // Add error handler
        commandBuffer.addCompletedHandler { buffer in
            if let error = buffer.error {
                self.handleCommandBufferError(error: error, buffer: buffer)
            } else {
                self.logCommandBufferCompletion(buffer: buffer)
            }
        }
        
        return commandBuffer
    }
    
    private func handleCommandBufferError(error: Error, buffer: MTLCommandBuffer) {
        print("❌ Command Buffer Error in '\(buffer.label ?? "Unknown")':")
        print("   Error: \(error.localizedDescription)")
        
        if let metalError = error as? MTLCommandBufferError {
            switch metalError.code {
            case .none:
                print("   No error")
            case .internal:
                print("   Internal error")
            case .timeout:
                print("   GPU timeout - possible infinite loop or deadlock")
            case .pageNotPresent:
                print("   Page not present - memory access violation")
            case .accessRevoked:
                print("   Access revoked - device lost or reset")
            case .notPermitted:
                print("   Not permitted - insufficient privileges")
            case .outOfMemory:
                print("   Out of memory")
            case .invalidResource:
                print("   Invalid resource")
            case .memoryless:
                print("   Memoryless resource error")
            case .deviceRemoved:
                print("   Device removed")
            case .stackOverflow:
                print("   Stack overflow in shader")
            @unknown default:
                print("   Unknown error code: \(metalError.code.rawValue)")
            }
        }
        
        // Print debug logs if available
        if let logs = buffer.logs {
            print("   Debug logs:")
            for log in logs {
                print("     \(log.debugLocation): \(log.debugDescription)")
            }
        }
    }
    
    private func logCommandBufferCompletion(buffer: MTLCommandBuffer) {
        if debugConfig.verboseLogging {
            let gpuTime = buffer.gpuEndTime - buffer.gpuStartTime
            let cpuTime = buffer.kernelEndTime - buffer.kernelStartTime
            
            print("✅ Command Buffer '\(buffer.label ?? "Unknown")' completed")
            print("   GPU Time: \(String(format: "%.3fms", gpuTime * 1000))")
            print("   CPU Time: \(String(format: "%.3fms", cpuTime * 1000))")
            
            frameStats.totalGPUTime += gpuTime
            frameStats.totalCPUTime += cpuTime
        }
    }
    
    func logDrawCall(
        vertexCount: Int,
        instanceCount: Int = 1,
        primitiveType: MTLPrimitiveType,
        renderPassName: String = "Unknown"
    ) {
        frameStats.drawCallCount += 1
        
        if debugConfig.verboseLogging {
            print("🎨 Draw Call #\(frameStats.drawCallCount):")
            print("   Render Pass: \(renderPassName)")
            print("   Primitive Type: \(primitiveType)")
            print("   Vertices: \(vertexCount), Instances: \(instanceCount)")
        }
    }
    
    func logComputeDispatch(
        threadsPerGrid: MTLSize,
        threadsPerThreadgroup: MTLSize,
        computePassName: String = "Unknown"
    ) {
        frameStats.computeDispatchCount += 1
        
        if debugConfig.verboseLogging {
            print("⚡ Compute Dispatch #\(frameStats.computeDispatchCount):")
            print("   Compute Pass: \(computePassName)")
            print("   Threads per Grid: \(threadsPerGrid)")
            print("   Threads per Threadgroup: \(threadsPerThreadgroup)")
            
            let totalThreads = threadsPerGrid.width * threadsPerGrid.height * threadsPerGrid.depth
            print("   Total Threads: \(totalThreads)")
        }
    }
    
    func validateResource(_ resource: MTLResource, usage: String) -> Bool {
        guard debugConfig.enableAPIValidation else { return true }
        
        // Basic validation
        if resource.label == nil && debugConfig.verboseLogging {
            print("⚠️ Resource used in '\(usage)' has no label - consider adding one for debugging")
        }
        
        // Check for common issues
        if let buffer = resource as? MTLBuffer {
            return validateBuffer(buffer, usage: usage)
        } else if let texture = resource as? MTLTexture {
            return validateTexture(texture, usage: usage)
        }
        
        return true
    }
    
    private func validateBuffer(_ buffer: MTLBuffer, usage: String) -> Bool {
        // Check buffer size
        if buffer.length == 0 {
            print("❌ Buffer validation failed in '\(usage)': Zero-length buffer")
            return false
        }
        
        // Check alignment
        if buffer.length % 4 != 0 {
            print("⚠️ Buffer in '\(usage)' is not 4-byte aligned (length: \(buffer.length))")
        }
        
        // Check storage mode appropriateness
        if buffer.storageMode == .memoryless && usage.contains("read") {
            print("❌ Buffer validation failed in '\(usage)': Cannot read from memoryless buffer")
            return false
        }
        
        return true
    }
    
    private func validateTexture(_ texture: MTLTexture, usage: String) -> Bool {
        // Check texture dimensions
        if texture.width == 0 || texture.height == 0 {
            print("❌ Texture validation failed in '\(usage)': Zero-size texture")
            return false
        }
        
        // Check mipmap level count
        let maxMipLevels = Int(log2(Double(max(texture.width, texture.height)))) + 1
        if texture.mipmapLevelCount > maxMipLevels {
            print("❌ Texture validation failed in '\(usage)': Too many mipmap levels")
            return false
        }
        
        // Check usage flags
        if usage.contains("write") && !texture.usage.contains(.shaderWrite) {
            print("⚠️ Texture in '\(usage)' is being written to but lacks shaderWrite usage flag")
        }
        
        return true
    }
    
    func beginFrameStatistics() {
        frameStats = FrameStatistics()
        frameStats.frameNumber += 1
        
        if debugConfig.captureNextFrame {
            beginFrameCapture(label: "Auto Capture Frame \(frameStats.frameNumber)")
            debugConfig.captureNextFrame = false
        }
    }
    
    func endFrameStatistics() -> FrameStatistics {
        let stats = frameStats
        
        if captureManager.isCapturing {
            endFrameCapture()
        }
        
        if debugConfig.verboseLogging || stats.frameNumber % 60 == 0 {
            printFrameStatistics(stats)
        }
        
        return stats
    }
    
    private func printFrameStatistics(_ stats: FrameStatistics) {
        print("\n=== Frame \(stats.frameNumber) Statistics ===")
        print("Draw Calls: \(stats.drawCallCount)")
        print("Compute Dispatches: \(stats.computeDispatchCount)")
        print("Command Buffers: \(stats.commandBufferCount)")
        print("Buffer Allocations: \(stats.bufferAllocations)")
        print("Texture Allocations: \(stats.textureAllocations)")
        print("Total GPU Time: \(String(format: "%.3fms", stats.totalGPUTime * 1000))")
        print("Total CPU Time: \(String(format: "%.3fms", stats.totalCPUTime * 1000))")
    }
    
    func captureNextFrame() {
        debugConfig.captureNextFrame = true
    }
    
    func setVerboseLogging(_ enabled: Bool) {
        debugConfig.verboseLogging = enabled
    }
}
```

### Source-Level Shader Debugging

```swift
class ShaderDebugger {
    let device: MTLDevice
    let library: MTLLibrary
    
    // Shader debugging state
    private var debugShaders: [String: DebugShader] = [:]
    private var compilationCache: [String: MTLFunction] = [:]
    
    struct DebugShader {
        let name: String
        let source: String
        let function: MTLFunction?
        let compilationErrors: [CompilationError]
        let debugInfo: ShaderDebugInfo
    }
    
    struct CompilationError {
        let line: Int
        let column: Int
        let message: String
        let severity: Severity
        
        enum Severity {
            case warning
            case error
        }
    }
    
    struct ShaderDebugInfo {
        let instructionCount: Int
        let registerUsage: RegisterUsage
        let threadgroupMemoryUsage: Int
        let occupancyHint: OccupancyHint
    }
    
    struct RegisterUsage {
        let scalar: Int
        let vector: Int
        let texture: Int
        let sampler: Int
    }
    
    struct OccupancyHint {
        let recommendedThreadsPerThreadgroup: Int
        let maxThreadsPerThreadgroup: Int
        let occupancyLimiter: String
    }
    
    init(device: MTLDevice) {
        self.device = device
        
        guard let library = device.makeDefaultLibrary() else {
            fatalError("Could not create default library")
        }
        self.library = library
    }
    
    func compileShaderWithDebugInfo(
        name: String,
        source: String,
        functionName: String,
        constantValues: MTLFunctionConstantValues? = nil
    ) -> DebugShader {
        
        print("🔧 Compiling shader '\(name)' with debug info...")
        
        var debugShader = DebugShader(
            name: name,
            source: source,
            function: nil,
            compilationErrors: [],
            debugInfo: ShaderDebugInfo(
                instructionCount: 0,
                registerUsage: RegisterUsage(scalar: 0, vector: 0, texture: 0, sampler: 0),
                threadgroupMemoryUsage: 0,
                occupancyHint: OccupancyHint(
                    recommendedThreadsPerThreadgroup: 0,
                    maxThreadsPerThreadgroup: 0,
                    occupancyLimiter: "Unknown"
                )
            )
        )
        
        do {
            // Compile with debug information
            let options = MTLCompileOptions()
            options.libraryType = .executable
            options.debugInfoEnabled = true
            options.optimizationLevel = .none  // Disable optimization for debugging
            
            let library = try device.makeLibrary(source: source, options: options)
            
            let function = constantValues != nil ?
                try library.makeFunction(name: functionName, constantValues: constantValues!) :
                library.makeFunction(name: functionName)
            
            debugShader = DebugShader(
                name: name,
                source: source,
                function: function,
                compilationErrors: [],
                debugInfo: analyzeShaderFunction(function)
            )
            
            print("✅ Shader '\(name)' compiled successfully")
            logShaderDebugInfo(debugShader.debugInfo)
            
        } catch let error as NSError {
            print("❌ Shader compilation failed for '\(name)':")
            
            let compilationErrors = parseCompilationError(error)
            debugShader = DebugShader(
                name: name,
                source: source,
                function: nil,
                compilationErrors: compilationErrors,
                debugInfo: debugShader.debugInfo
            )
            
            for error in compilationErrors {
                print("   Line \(error.line), Column \(error.column): \(error.message)")
            }
        }
        
        debugShaders[name] = debugShader
        return debugShader
    }
    
    private func parseCompilationError(_ error: NSError) -> [CompilationError] {
        var errors: [CompilationError] = []
        
        // Parse the error message to extract line numbers and details
        let errorMessage = error.localizedDescription
        let lines = errorMessage.components(separatedBy: .newlines)
        
        for line in lines {
            // Look for patterns like "program_source:42:15: error: message"
            if let match = line.range(of: #"program_source:(\d+):(\d+): (error|warning): (.+)"#,
                                     options: .regularExpression) {
                
                let matchString = String(line[match])
                let components = matchString.components(separatedBy: ":")
                
                if components.count >= 5 {
                    let lineNumber = Int(components[1]) ?? 0
                    let columnNumber = Int(components[2]) ?? 0
                    let severity: CompilationError.Severity = components[3].contains("error") ? .error : .warning
                    let message = components[4...].joined(separator: ":").trimmingCharacters(in: .whitespaces)
                    
                    errors.append(CompilationError(
                        line: lineNumber,
                        column: columnNumber,
                        message: message,
                        severity: severity
                    ))
                }
            }
        }
        
        // If no specific errors found, create a general error
        if errors.isEmpty {
            errors.append(CompilationError(
                line: 0,
                column: 0,
                message: errorMessage,
                severity: .error
            ))
        }
        
        return errors
    }
    
    private func analyzeShaderFunction(_ function: MTLFunction?) -> ShaderDebugInfo {
        guard let function = function else {
            return ShaderDebugInfo(
                instructionCount: 0,
                registerUsage: RegisterUsage(scalar: 0, vector: 0, texture: 0, sampler: 0),
                threadgroupMemoryUsage: 0,
                occupancyHint: OccupancyHint(
                    recommendedThreadsPerThreadgroup: 0,
                    maxThreadsPerThreadgroup: 0,
                    occupancyLimiter: "Compilation Failed"
                )
            )
        }
        
        // Analyze function characteristics
        // Note: Some of these properties may not be directly accessible in Metal
        // In a real implementation, you might use Metal Performance Shaders for analysis
        
        let threadgroupSize = function.threadExecutionWidth
        let maxThreadsPerThreadgroup = device.maxThreadsPerThreadgroup.width
        
        // Estimate based on function type and device capabilities
        var recommendedThreads = threadgroupSize
        var occupancyLimiter = "Unknown"
        
        if function.functionType == .kernel {
            // For compute kernels, recommend multiples of SIMD width
            recommendedThreads = min(threadgroupSize * 2, maxThreadsPerThreadgroup)
            occupancyLimiter = "SIMD Width"
        }
        
        return ShaderDebugInfo(
            instructionCount: estimateInstructionCount(function),
            registerUsage: estimateRegisterUsage(function),
            threadgroupMemoryUsage: 0,  // Would need static analysis
            occupancyHint: OccupancyHint(
                recommendedThreadsPerThreadgroup: recommendedThreads,
                maxThreadsPerThreadgroup: maxThreadsPerThreadgroup,
                occupancyLimiter: occupancyLimiter
            )
        )
    }
    
    private func estimateInstructionCount(_ function: MTLFunction) -> Int {
        // This is a simplified estimation
        // In practice, you'd use more sophisticated analysis
        return function.name.count * 10  // Placeholder
    }
    
    private func estimateRegisterUsage(_ function: MTLFunction) -> RegisterUsage {
        // This is a simplified estimation
        // Real analysis would require disassembly or compiler feedback
        return RegisterUsage(
            scalar: 8,
            vector: 16,
            texture: function.functionType == .fragment ? 4 : 0,
            sampler: function.functionType == .fragment ? 2 : 0
        )
    }
    
    private func logShaderDebugInfo(_ debugInfo: ShaderDebugInfo) {
        print("📊 Shader Analysis:")
        print("   Estimated Instructions: \(debugInfo.instructionCount)")
        print("   Register Usage - Scalar: \(debugInfo.registerUsage.scalar), Vector: \(debugInfo.registerUsage.vector)")
        print("   Texture Slots: \(debugInfo.registerUsage.texture), Sampler Slots: \(debugInfo.registerUsage.sampler)")
        print("   Recommended Threads/Group: \(debugInfo.occupancyHint.recommendedThreadsPerThreadgroup)")
        print("   Max Threads/Group: \(debugInfo.occupancyHint.maxThreadsPerThreadgroup)")
        print("   Occupancy Limiter: \(debugInfo.occupancyHint.occupancyLimiter)")
    }
    
    func generateShaderReport() -> String {
        var report = "=== Shader Debug Report ===\n\n"
        
        for (name, shader) in debugShaders {
            report += "Shader: \(name)\n"
            report += "Status: \(shader.function != nil ? "✅ Compiled" : "❌ Failed")\n"
            
            if !shader.compilationErrors.isEmpty {
                report += "Errors:\n"
                for error in shader.compilationErrors {
                    let icon = error.severity == .error ? "❌" : "⚠️"
                    report += "  \(icon) Line \(error.line): \(error.message)\n"
                }
            }
            
            if shader.function != nil {
                let debug = shader.debugInfo
                report += "Instructions: ~\(debug.instructionCount)\n"
                report += "Recommended Threadgroup Size: \(debug.occupancyHint.recommendedThreadsPerThreadgroup)\n"
            }
            
            report += "\n"
        }
        
        return report
    }
    
    func validateShaderCompatibility(_ functionName: String, device: MTLDevice) -> Bool {
        guard let shader = debugShaders[functionName],
              let function = shader.function else {
            print("❌ Shader '\(functionName)' not found or failed to compile")
            return false
        }
        
        // Check device compatibility
        let deviceSupportsFunction = device.supportsFeatureSet(.iOS_GPUFamily5_v1) // Example check
        
        if !deviceSupportsFunction {
            print("❌ Device does not support required feature set for '\(functionName)'")
            return false
        }
        
        // Check resource limits
        let debugInfo = shader.debugInfo
        if debugInfo.registerUsage.texture > 31 {  // Metal texture limit
            print("❌ Shader '\(functionName)' uses too many texture slots")
            return false
        }
        
        if debugInfo.registerUsage.sampler > 16 {  // Metal sampler limit
            print("❌ Shader '\(functionName)' uses too many sampler slots")
            return false
        }
        
        print("✅ Shader '\(functionName)' is compatible with device")
        return true
    }
}
```

## GPU Timeline Analysis

```swift
class GPUTimelineAnalyzer {
    let device: MTLDevice
    private var timelineEvents: [TimelineEvent] = []
    private var currentFrame: Int = 0
    private let eventLock = NSLock()
    
    struct TimelineEvent {
        let frame: Int
        let timestamp: CFTimeInterval
        let eventType: EventType
        let label: String
        let duration: CFTimeInterval?
        let metadata: [String: Any]
        
        enum EventType {
            case commandBufferStart
            case commandBufferEnd
            case renderPassStart
            case renderPassEnd
            case computePassStart
            case computePassEnd
            case memoryTransfer
            case synchronization
            case resourceAllocation
            case error
        }
    }
    
    struct PerformanceBottleneck {
        let type: BottleneckType
        let severity: Severity
        let description: String
        let recommendation: String
        let affectedFrames: [Int]
        
        enum BottleneckType {
            case gpuIdle
            case cpuWait
            case memoryBandwidth
            case computeBottleneck
            case fragmentBottleneck
            case synchronizationStall
        }
        
        enum Severity {
            case low
            case medium
            case high
            case critical
        }
    }
    
    init(device: MTLDevice) {
        self.device = device
        startTimelineCollection()
    }
    
    private func startTimelineCollection() {
        // Set up performance monitoring
        Timer.scheduledTimer(withTimeInterval: 1.0, repeats: true) { _ in
            self.analyzeRecentPerformance()
        }
    }
    
    func recordEvent(
        type: TimelineEvent.EventType,
        label: String,
        duration: CFTimeInterval? = nil,
        metadata: [String: Any] = [:]
    ) {
        eventLock.lock()
        defer { eventLock.unlock() }
        
        let event = TimelineEvent(
            frame: currentFrame,
            timestamp: CFAbsoluteTimeGetCurrent(),
            eventType: type,
            label: label,
            duration: duration,
            metadata: metadata
        )
        
        timelineEvents.append(event)
        
        // Keep only recent events (last 300 events)
        if timelineEvents.count > 300 {
            timelineEvents.removeFirst(timelineEvents.count - 300)
        }
    }
    
    func beginFrame() {
        currentFrame += 1
        recordEvent(type: .commandBufferStart, label: "Frame \(currentFrame) Start")
    }
    
    func endFrame(frameTime: CFTimeInterval) {
        recordEvent(
            type: .commandBufferEnd,
            label: "Frame \(currentFrame) End",
            duration: frameTime,
            metadata: ["frameNumber": currentFrame]
        )
    }
    
    func instrumentCommandBuffer(_ commandBuffer: MTLCommandBuffer) {
        let startTime = CFAbsoluteTimeGetCurrent()
        let label = commandBuffer.label ?? "Unknown Command Buffer"
        
        recordEvent(type: .commandBufferStart, label: label)
        
        commandBuffer.addCompletedHandler { buffer in
            let endTime = CFAbsoluteTimeGetCurrent()
            let duration = endTime - startTime
            let gpuTime = buffer.gpuEndTime - buffer.gpuStartTime
            
            self.recordEvent(
                type: .commandBufferEnd,
                label: label,
                duration: duration,
                metadata: [
                    "cpuTime": duration,
                    "gpuTime": gpuTime,
                    "scheduled": buffer.kernelStartTime - startTime,
                    "executed": buffer.gpuEndTime - buffer.gpuStartTime
                ]
            )
        }
    }
    
    func instrumentRenderPass(
        label: String,
        encoder: MTLRenderCommandEncoder
    ) {
        recordEvent(type: .renderPassStart, label: label)
        
        // Since we can't directly get the end callback, we'll estimate
        // In practice, you'd instrument each render pass individually
        DispatchQueue.main.asyncAfter(deadline: .now() + 0.016) {
            self.recordEvent(type: .renderPassEnd, label: label)
        }
    }
    
    private func analyzeRecentPerformance() {
        eventLock.lock()
        let recentEvents = Array(timelineEvents.suffix(100))
        eventLock.unlock()
        
        let bottlenecks = identifyBottlenecks(in: recentEvents)
        
        for bottleneck in bottlenecks {
            if bottleneck.severity == .high || bottleneck.severity == .critical {
                print("⚠️ Performance Issue Detected:")
                print("   Type: \(bottleneck.type)")
                print("   Severity: \(bottleneck.severity)")
                print("   Description: \(bottleneck.description)")
                print("   Recommendation: \(bottleneck.recommendation)")
            }
        }
    }
    
    private func identifyBottlenecks(in events: [TimelineEvent]) -> [PerformanceBottleneck] {
        var bottlenecks: [PerformanceBottleneck] = []
        
        // Analyze GPU idle time
        let gpuIdleBottleneck = analyzeGPUIdle(events: events)
        if let bottleneck = gpuIdleBottleneck {
            bottlenecks.append(bottleneck)
        }
        
        // Analyze CPU wait time
        let cpuWaitBottleneck = analyzeCPUWait(events: events)
        if let bottleneck = cpuWaitBottleneck {
            bottlenecks.append(bottleneck)
        }
        
        // Analyze frame time variance
        let frameTimeBottleneck = analyzeFrameTimeVariance(events: events)
        if let bottleneck = frameTimeBottleneck {
            bottlenecks.append(bottleneck)
        }
        
        return bottlenecks
    }
    
    private func analyzeGPUIdle(events: [TimelineEvent]) -> PerformanceBottleneck? {
        let commandBufferEvents = events.filter {
            $0.eventType == .commandBufferEnd
        }
        
        guard commandBufferEvents.count > 5 else { return nil }
        
        let totalGPUTime = commandBufferEvents.compactMap {
            $0.metadata["gpuTime"] as? CFTimeInterval
        }.reduce(0, +)
        
        let totalFrameTime = commandBufferEvents.compactMap {
            $0.duration
        }.reduce(0, +)
        
        let gpuUtilization = totalGPUTime / totalFrameTime
        
        if gpuUtilization < 0.3 {  // Less than 30% GPU utilization
            return PerformanceBottleneck(
                type: .gpuIdle,
                severity: gpuUtilization < 0.1 ? .critical : .high,
                description: "GPU utilization is low (\(String(format: "%.1f%%", gpuUtilization * 100)))",
                recommendation: "Consider batching draw calls, reducing CPU overhead, or increasing workload",
                affectedFrames: commandBufferEvents.map { $0.frame }
            )
        }
        
        return nil
    }
    
    private func analyzeCPUWait(events: [TimelineEvent]) -> PerformanceBottleneck? {
        let commandBufferEvents = events.filter {
            $0.eventType == .commandBufferEnd && $0.metadata["scheduled"] != nil
        }
        
        guard commandBufferEvents.count > 5 else { return nil }
        
        let schedulingDelays = commandBufferEvents.compactMap {
            $0.metadata["scheduled"] as? CFTimeInterval
        }
        
        let averageSchedulingDelay = schedulingDelays.reduce(0, +) / Double(schedulingDelays.count)
        
        if averageSchedulingDelay > 0.005 {  // 5ms scheduling delay
            return PerformanceBottleneck(
                type: .cpuWait,
                severity: averageSchedulingDelay > 0.010 ? .high : .medium,
                description: "High CPU-GPU scheduling delay (\(String(format: "%.2fms", averageSchedulingDelay * 1000)))",
                recommendation: "Reduce CPU overhead, use command buffer completion handlers efficiently",
                affectedFrames: commandBufferEvents.map { $0.frame }
            )
        }
        
        return nil
    }
    
    private func analyzeFrameTimeVariance(events: [TimelineEvent]) -> PerformanceBottleneck? {
        let frameEvents = events.filter {
            $0.eventType == .commandBufferEnd && $0.metadata["frameNumber"] != nil
        }
        
        guard frameEvents.count > 10 else { return nil }
        
        let frameTimes = frameEvents.compactMap { $0.duration }
        let averageFrameTime = frameTimes.reduce(0, +) / Double(frameTimes.count)
        
        let variance = frameTimes.map { pow($0 - averageFrameTime, 2) }.reduce(0, +) / Double(frameTimes.count)
        let standardDeviation = sqrt(variance)
        
        let coefficientOfVariation = standardDeviation / averageFrameTime
        
        if coefficientOfVariation > 0.3 {  // 30% variance
            return PerformanceBottleneck(
                type: .synchronizationStall,
                severity: coefficientOfVariation > 0.5 ? .high : .medium,
                description: "High frame time variance (CV: \(String(format: "%.2f", coefficientOfVariation)))",
                recommendation: "Check for synchronization issues, resource contention, or memory pressure",
                affectedFrames: frameEvents.map { $0.frame }
            )
        }
        
        return nil
    }
    
    func generateTimelineReport() -> String {
        eventLock.lock()
        let events = Array(timelineEvents)
        eventLock.unlock()
        
        var report = "=== GPU Timeline Analysis Report ===\n\n"
        
        // Summary statistics
        let totalEvents = events.count
        let frameEvents = events.filter { $0.eventType == .commandBufferEnd }
        let averageFrameTime = frameEvents.compactMap { $0.duration }.reduce(0, +) / Double(max(frameEvents.count, 1))
        
        report += "Summary:\n"
        report += "  Total Events: \(totalEvents)\n"
        report += "  Frames Analyzed: \(frameEvents.count)\n"
        report += "  Average Frame Time: \(String(format: "%.3fms", averageFrameTime * 1000))\n\n"
        
        // Recent bottlenecks
        let bottlenecks = identifyBottlenecks(in: events)
        if !bottlenecks.isEmpty {
            report += "Performance Issues:\n"
            for bottleneck in bottlenecks {
                report += "  ⚠️ \(bottleneck.type) (\(bottleneck.severity))\n"
                report += "     \(bottleneck.description)\n"
                report += "     💡 \(bottleneck.recommendation)\n\n"
            }
        } else {
            report += "✅ No significant performance issues detected\n\n"
        }
        
        // Timeline summary
        report += "Recent Activity:\n"
        for event in events.suffix(10) {
            let timeStr = String(format: "%.3fs", event.timestamp)
            let durationStr = event.duration != nil ? String(format: " (%.2fms)", event.duration! * 1000) : ""
            report += "  \(timeStr): \(event.eventType) - \(event.label)\(durationStr)\n"
        }
        
        return report
    }
    
    func exportTimelineData() -> Data? {
        eventLock.lock()
        let events = Array(timelineEvents)
        eventLock.unlock()
        
        // Export as JSON for external analysis
        let exportData: [String: Any] = [
            "device": device.name,
            "exportTime": Date().timeIntervalSince1970,
            "events": events.map { event in
                [
                    "frame": event.frame,
                    "timestamp": event.timestamp,
                    "type": "\(event.eventType)",
                    "label": event.label,
                    "duration": event.duration ?? NSNull(),
                    "metadata": event.metadata
                ]
            }
        ]
        
        do {
            return try JSONSerialization.data(withJSONObject: exportData, options: .prettyPrinted)
        } catch {
            print("❌ Failed to export timeline data: \(error)")
            return nil
        }
    }
}
```

## Error Handling and Validation Systems

```swift
class MetalErrorHandler {
    static let shared = MetalErrorHandler()
    
    private var errorLog: [ErrorEntry] = []
    private let errorQueue = DispatchQueue(label: "metal.error.handler", qos: .utility)
    
    struct ErrorEntry {
        let timestamp: Date
        let errorType: ErrorType
        let description: String
        let context: String
        let stackTrace: [String]
        let severity: Severity
        
        enum ErrorType {
            case validation
            case runtime
            case compilation
            case resource
            case synchronization
            case performance
        }
        
        enum Severity {
            case info
            case warning
            case error
            case critical
        }
    }
    
    private init() {
        setupErrorHandling()
    }
    
    private func setupErrorHandling() {
        // Set up global error handlers
        NSSetUncaughtExceptionHandler { exception in
            MetalErrorHandler.shared.handleException(exception)
        }
    }
    
    func logError(
        type: ErrorEntry.ErrorType,
        description: String,
        context: String = "",
        severity: ErrorEntry.Severity = .error
    ) {
        errorQueue.async {
            let entry = ErrorEntry(
                timestamp: Date(),
                errorType: type,
                description: description,
                context: context,
                stackTrace: Thread.callStackSymbols,
                severity: severity
            )
            
            self.errorLog.append(entry)
            
            // Keep only recent errors (last 1000)
            if self.errorLog.count > 1000 {
                self.errorLog.removeFirst(self.errorLog.count - 1000)
            }
            
            // Print critical errors immediately
            if severity == .critical {
                print("🚨 CRITICAL ERROR: \(description)")
                print("   Context: \(context)")
                print("   Stack trace:")
                for frame in entry.stackTrace.prefix(5) {
                    print("     \(frame)")
                }
            }
        }
    }
    
    func handleCommandBufferError(
        buffer: MTLCommandBuffer,
        error: Error
    ) {
        var context = "Command buffer: \(buffer.label ?? "Unknown")"
        var severity: ErrorEntry.Severity = .error
        
        if let metalError = error as? MTLCommandBufferError {
            switch metalError.code {
            case .timeout:
                context += " (GPU Timeout - possible infinite loop)"
                severity = .critical
            case .pageNotPresent:
                context += " (Memory violation)"
                severity = .critical
            case .outOfMemory:
                context += " (Out of memory)"
                severity = .critical
            case .deviceRemoved:
                context += " (Device lost)"
                severity = .critical
            default:
                break
            }
        }
        
        logError(
            type: .runtime,
            description: error.localizedDescription,
            context: context,
            severity: severity
        )
        
        // Additional debugging for critical errors
        if severity == .critical {
            dumpDebugInfo(for: buffer)
        }
    }
    
    private func dumpDebugInfo(for buffer: MTLCommandBuffer) {
        print("🔍 Debug Information for Command Buffer '\(buffer.label ?? "Unknown")':")
        print("   Status: \(buffer.status)")
        
        if let logs = buffer.logs {
            print("   Debug Logs:")
            for log in logs {
                print("     \(log)")
            }
        }
        
        // Print recent error history
        let recentErrors = errorLog.suffix(5)
        if !recentErrors.isEmpty {
            print("   Recent Errors:")
            for error in recentErrors {
                print("     \(error.timestamp): \(error.description)")
            }
        }
    }
    
    private func handleException(_ exception: NSException) {
        logError(
            type: .runtime,
            description: "Uncaught exception: \(exception.name.rawValue) - \(exception.reason ?? "Unknown")",
            context: "Exception Handler",
            severity: .critical
        )
    }
    
    func validatePipelineState(
        _ pipelineState: MTLRenderPipelineState?,
        context: String
    ) -> Bool {
        
        guard let pipelineState = pipelineState else {
            logError(
                type: .validation,
                description: "Null pipeline state",
                context: context,
                severity: .error
            )
            return false
        }
        
        // Validate pipeline state properties
        if pipelineState.vertexFunction == nil {
            logError(
                type: .validation,
                description: "Pipeline state has no vertex function",
                context: context,
                severity: .warning
            )
        }
        
        return true
    }
    
    func validateResourceBinding(
        buffer: MTLBuffer?,
        index: Int,
        context: String
    ) -> Bool {
        
        guard let buffer = buffer else {
            logError(
                type: .validation,
                description: "Attempting to bind null buffer at index \(index)",
                context: context,
                severity: .error
            )
            return false
        }
        
        if buffer.length == 0 {
            logError(
                type: .validation,
                description: "Binding empty buffer at index \(index)",
                context: context,
                severity: .warning
            )
        }
        
        return true
    }
    
    func generateErrorReport() -> String {
        return errorQueue.sync {
            var report = "=== Metal Error Report ===\n\n"
            
            let errorCounts = Dictionary(grouping: errorLog, by: { $0.errorType })
                .mapValues { $0.count }
            
            report += "Error Summary:\n"
            for (type, count) in errorCounts {
                report += "  \(type): \(count) errors\n"
            }
            report += "\n"
            
            let recentErrors = errorLog.suffix(20)
            report += "Recent Errors:\n"
            
            for error in recentErrors {
                let timeStr = DateFormatter().string(from: error.timestamp)
                report += "[\(timeStr)] \(error.severity) - \(error.errorType)\n"
                report += "  \(error.description)\n"
                if !error.context.isEmpty {
                    report += "  Context: \(error.context)\n"
                }
                report += "\n"
            }
            
            return report
        }
    }
    
    func clearErrorLog() {
        errorQueue.sync {
            errorLog.removeAll()
        }
    }
    
    var hasRecentCriticalErrors: Bool {
        return errorQueue.sync {
            let fiveMinutesAgo = Date().addingTimeInterval(-300)
            return errorLog.contains { error in
                error.severity == .critical && error.timestamp > fiveMinutesAgo
            }
        }
    }
}
```

## Automated Testing Framework

```swift
class MetalTestFramework {
    let device: MTLDevice
    private var testSuites: [TestSuite] = []
    private var testResults: [TestResult] = []
    
    struct TestSuite {
        let name: String
        let tests: [MetalTest]
        let setup: (() -> Void)?
        let teardown: (() -> Void)?
    }
    
    protocol MetalTest {
        var name: String { get }
        var description: String { get }
        func run(device: MTLDevice) throws -> TestResult
    }
    
    struct TestResult {
        let testName: String
        let passed: Bool
        let executionTime: TimeInterval
        let message: String
        let metadata: [String: Any]
    }
    
    enum TestError: Error {
        case deviceNotSupported
        case resourceCreationFailed
        case validationFailed(String)
        case performanceThresholdExceeded(expected: TimeInterval, actual: TimeInterval)
        case renderingMismatch(expected: [Float], actual: [Float])
    }
    
    init(device: MTLDevice) {
        self.device = device
        setupTestSuites()
    }
    
    private func setupTestSuites() {
        // Basic functionality tests
        let basicTests = TestSuite(
            name: "Basic Functionality",
            tests: [
                DeviceCapabilityTest(),
                BufferCreationTest(),
                TextureCreationTest(),
                ShaderCompilationTest(),
                BasicRenderTest()
            ],
            setup: nil,
            teardown: nil
        )
        
        // Performance tests
        let performanceTests = TestSuite(
            name: "Performance",
            tests: [
                DrawCallPerformanceTest(),
                ComputePerformanceTest(),
                MemoryBandwidthTest(),
                TextureUploadTest()
            ],
            setup: nil,
            teardown: nil
        )
        
        // Validation tests
        let validationTests = TestSuite(
            name: "Validation",
            tests: [
                APIValidationTest(),
                ShaderValidationTest(),
                ResourceValidationTest()
            ],
            setup: nil,
            teardown: nil
        )
        
        testSuites = [basicTests, performanceTests, validationTests]
    }
    
    func runAllTests() -> [TestResult] {
        print("🧪 Starting Metal Test Suite")
        testResults.removeAll()
        
        for suite in testSuites {
            print("\n📋 Running test suite: \(suite.name)")
            
            suite.setup?()
            
            for test in suite.tests {
                let result = runSingleTest(test)
                testResults.append(result)
                
                let status = result.passed ? "✅" : "❌"
                let time = String(format: "%.3fms", result.executionTime * 1000)
                print("  \(status) \(test.name) (\(time))")
                
                if !result.passed {
                    print("     \(result.message)")
                }
            }
            
            suite.teardown?()
        }
        
        printTestSummary()
        return testResults
    }
    
    private func runSingleTest(_ test: MetalTest) -> TestResult {
        let startTime = CFAbsoluteTimeGetCurrent()
        
        do {
            let result = try test.run(device: device)
            let endTime = CFAbsoluteTimeGetCurrent()
            
            return TestResult(
                testName: result.testName,
                passed: result.passed,
                executionTime: endTime - startTime,
                message: result.message,
                metadata: result.metadata
            )
        } catch {
            let endTime = CFAbsoluteTimeGetCurrent()
            
            return TestResult(
                testName: test.name,
                passed: false,
                executionTime: endTime - startTime,
                message: "Test threw exception: \(error.localizedDescription)",
                metadata: [:]
            )
        }
    }
    
    private func printTestSummary() {
        let totalTests = testResults.count
        let passedTests = testResults.filter { $0.passed }.count
        let failedTests = totalTests - passedTests
        
        print("\n=== Test Summary ===")
        print("Total Tests: \(totalTests)")
        print("Passed: ✅ \(passedTests)")
        print("Failed: ❌ \(failedTests)")
        print("Success Rate: \(String(format: "%.1f%%", Double(passedTests) / Double(totalTests) * 100))")
        
        if failedTests > 0 {
            print("\nFailed Tests:")
            for result in testResults where !result.passed {
                print("  ❌ \(result.testName): \(result.message)")
            }
        }
    }
}

// Example test implementations
struct DeviceCapabilityTest: MetalTest {
    let name = "Device Capability Check"
    let description = "Verify device supports required Metal features"
    
    func run(device: MTLDevice) throws -> MetalTestFramework.TestResult {
        var issues: [String] = []
        
        // Check basic capabilities
        if !device.supportsFamily(.apple1) {
            issues.append("Device doesn't support Apple GPU family")
        }
        
        // Check memory
        if device.hasUnifiedMemory != true {
            issues.append("Device doesn't have unified memory")
        }
        
        // Check feature support
        let requiredFeatures: [(MTLFeatureSet, String)] = [
            (.iOS_GPUFamily3_v1, "iOS GPU Family 3"),
        ]
        
        for (featureSet, name) in requiredFeatures {
            if !device.supportsFeatureSet(featureSet) {
                issues.append("Device doesn't support \(name)")
            }
        }
        
        let passed = issues.isEmpty
        let message = passed ? "All capabilities supported" : issues.joined(separator: ", ")
        
        return MetalTestFramework.TestResult(
            testName: name,
            passed: passed,
            executionTime: 0,
            message: message,
            metadata: ["deviceName": device.name]
        )
    }
}

struct BufferCreationTest: MetalTest {
    let name = "Buffer Creation Test"
    let description = "Test buffer creation with various configurations"
    
    func run(device: MTLDevice) throws -> MetalTestFramework.TestResult {
        let bufferConfigs: [(Int, MTLResourceOptions, String)] = [
            (1024, .storageModeShared, "Shared 1KB"),
            (1024 * 1024, .storageModePrivate, "Private 1MB"),
            (4096, .cpuCacheModeWriteCombined, "Write Combined 4KB")
        ]
        
        var createdBuffers: [MTLBuffer] = []
        var failedConfigs: [String] = []
        
        for (size, options, description) in bufferConfigs {
            if let buffer = device.makeBuffer(length: size, options: options) {
                buffer.label = "Test Buffer - \(description)"
                createdBuffers.append(buffer)
                
                // Validate buffer properties
                if buffer.length != size {
                    failedConfigs.append("\(description): incorrect size")
                }
            } else {
                failedConfigs.append("\(description): creation failed")
            }
        }
        
        let passed = failedConfigs.isEmpty
        let message = passed ? 
            "Created \(createdBuffers.count) buffers successfully" : 
            "Failures: \(failedConfigs.joined(separator: ", "))"
        
        return MetalTestFramework.TestResult(
            testName: name,
            passed: passed,
            executionTime: 0,
            message: message,
            metadata: ["buffersCreated": createdBuffers.count]
        )
    }
}

struct BasicRenderTest: MetalTest {
    let name = "Basic Render Test"
    let description = "Test basic rendering pipeline functionality"
    
    func run(device: MTLDevice) throws -> MetalTestFramework.TestResult {
        // Create render pipeline
        guard let library = device.makeDefaultLibrary() else {
            throw MetalTestFramework.TestError.resourceCreationFailed
        }
        
        guard let vertexFunction = library.makeFunction(name: "vertex_main"),
              let fragmentFunction = library.makeFunction(name: "fragment_main") else {
            throw MetalTestFramework.TestError.resourceCreationFailed
        }
        
        let pipelineDescriptor = MTLRenderPipelineDescriptor()
        pipelineDescriptor.vertexFunction = vertexFunction
        pipelineDescriptor.fragmentFunction = fragmentFunction
        pipelineDescriptor.colorAttachments[0].pixelFormat = .rgba8Unorm
        
        do {
            let pipelineState = try device.makeRenderPipelineState(descriptor: pipelineDescriptor)
            
            // Create render target
            let textureDescriptor = MTLTextureDescriptor()
            textureDescriptor.width = 256
            textureDescriptor.height = 256
            textureDescriptor.pixelFormat = .rgba8Unorm
            textureDescriptor.usage = .renderTarget
            
            guard let renderTarget = device.makeTexture(descriptor: textureDescriptor) else {
                throw MetalTestFramework.TestError.resourceCreationFailed
            }
            
            // Test rendering
            guard let commandQueue = device.makeCommandQueue(),
                  let commandBuffer = commandQueue.makeCommandBuffer() else {
                throw MetalTestFramework.TestError.resourceCreationFailed
            }
            
            let renderPassDescriptor = MTLRenderPassDescriptor()
            renderPassDescriptor.colorAttachments[0].texture = renderTarget
            renderPassDescriptor.colorAttachments[0].loadAction = .clear
            renderPassDescriptor.colorAttachments[0].clearColor = MTLClearColor(red: 1, green: 0, blue: 0, alpha: 1)
            
            guard let renderEncoder = commandBuffer.makeRenderCommandEncoder(descriptor: renderPassDescriptor) else {
                throw MetalTestFramework.TestError.resourceCreationFailed
            }
            
            renderEncoder.setRenderPipelineState(pipelineState)
            renderEncoder.drawPrimitives(type: .triangle, vertexStart: 0, vertexCount: 3)
            renderEncoder.endEncoding()
            
            commandBuffer.commit()
            commandBuffer.waitUntilCompleted()
            
            if let error = commandBuffer.error {
                throw error
            }
            
            return MetalTestFramework.TestResult(
                testName: name,
                passed: true,
                executionTime: 0,
                message: "Basic rendering completed successfully",
                metadata: ["renderTargetSize": "256x256"]
            )
            
        } catch {
            return MetalTestFramework.TestResult(
                testName: name,
                passed: false,
                executionTime: 0,
                message: "Render pipeline creation failed: \(error)",
                metadata: [:]
            )
        }
    }
}
```

## Portfolio Project: Complete Debugging System

```swift
class ComprehensiveDebuggingSystem {
    let device: MTLDevice
    let debugger: MetalDebugger
    let shaderDebugger: ShaderDebugger
    let timelineAnalyzer: GPUTimelineAnalyzer
    let errorHandler: MetalErrorHandler
    let testFramework: MetalTestFramework
    
    // Debug UI state
    private var debugUIEnabled = false
    private var performanceHUDVisible = false
    
    init(device: MTLDevice) {
        self.device = device
        self.debugger = MetalDebugger(device: device)
        self.shaderDebugger = ShaderDebugger(device: device)
        self.timelineAnalyzer = GPUTimelineAnalyzer(device: device)
        self.errorHandler = MetalErrorHandler.shared
        self.testFramework = MetalTestFramework(device: device)
        
        setupDebugInterface()
    }
    
    private func setupDebugInterface() {
        // Set up keyboard shortcuts for debug features
        #if DEBUG
        print("🔧 Debug System Initialized")
        print("   Key Commands:")
        print("   - 'c': Capture next frame")
        print("   - 'v': Toggle verbose logging")
        print("   - 'p': Toggle performance HUD")
        print("   - 't': Run test suite")
        print("   - 'r': Generate reports")
        #endif
    }
    
    func processDebugInput(_ key: String) {
        switch key.lowercased() {
        case "c":
            captureNextFrame()
        case "v":
            toggleVerboseLogging()
        case "p":
            togglePerformanceHUD()
        case "t":
            runTestSuite()
        case "r":
            generateAllReports()
        default:
            break
        }
    }
    
    private func captureNextFrame() {
        debugger.captureNextFrame()
        print("📸 Frame capture queued for next frame")
    }
    
    private func toggleVerboseLogging() {
        let currentState = debugger.debugConfig.verboseLogging
        debugger.setVerboseLogging(!currentState)
        print("📝 Verbose logging: \(!currentState ? "ON" : "OFF")")
    }
    
    private func togglePerformanceHUD() {
        performanceHUDVisible.toggle()
        print("📊 Performance HUD: \(performanceHUDVisible ? "ON" : "OFF")")
    }
    
    private func runTestSuite() {
        print("🧪 Running automated test suite...")
        
        DispatchQueue.global(qos: .userInitiated).async {
            let results = self.testFramework.runAllTests()
            
            DispatchQueue.main.async {
                let passedCount = results.filter { $0.passed }.count
                print("✅ Test suite completed: \(passedCount)/\(results.count) tests passed")
            }
        }
    }
    
    private func generateAllReports() {
        print("📋 Generating comprehensive debug reports...")
        
        let shaderReport = shaderDebugger.generateShaderReport()
        let timelineReport = timelineAnalyzer.generateTimelineReport()
        let errorReport = errorHandler.generateErrorReport()
        
        let combinedReport = """
        ================================
        COMPREHENSIVE METAL DEBUG REPORT
        ================================
        Generated: \(Date())
        Device: \(device.name)
        
        \(shaderReport)
        
        \(timelineReport)
        
        \(errorReport)
        """
        
        print(combinedReport)
        
        // Save to file in debug builds
        #if DEBUG
        saveReportToFile(combinedReport)
        #endif
    }
    
    private func saveReportToFile(_ report: String) {
        let documentsPath = FileManager.default.urls(for: .documentDirectory,
                                                   in: .userDomainMask).first!
        let reportURL = documentsPath.appendingPathComponent("MetalDebugReport.txt")
        
        do {
            try report.write(to: reportURL, atomically: true, encoding: .utf8)
            print("📄 Debug report saved to: \(reportURL.path)")
        } catch {
            print("❌ Failed to save debug report: \(error)")
        }
    }
    
    func instrumentRenderFrame(
        label: String,
        renderWork: () -> Void
    ) {
        debugger.beginFrameStatistics()
        timelineAnalyzer.beginFrame()
        
        let startTime = CFAbsoluteTimeGetCurrent()
        
        renderWork()
        
        let frameTime = CFAbsoluteTimeGetCurrent() - startTime
        
        timelineAnalyzer.endFrame(frameTime: frameTime)
        let stats = debugger.endFrameStatistics()
        
        if performanceHUDVisible {
            displayPerformanceHUD(stats: stats, frameTime: frameTime)
        }
    }
    
    private func displayPerformanceHUD(
        stats: MetalDebugger.FrameStatistics,
        frameTime: CFTimeInterval
    ) {
        // In a real app, this would update an on-screen display
        let fps = 1.0 / frameTime
        
        print("📊 Performance HUD:")
        print("   FPS: \(String(format: "%.1f", fps))")
        print("   Frame Time: \(String(format: "%.2fms", frameTime * 1000))")
        print("   Draw Calls: \(stats.drawCallCount)")
        print("   GPU Time: \(String(format: "%.2fms", stats.totalGPUTime * 1000))")
        print("   CPU Time: \(String(format: "%.2fms", stats.totalCPUTime * 1000))")
    }
    
    func validateAndInstrumentCommandBuffer(
        label: String,
        work: (MTLCommandBuffer) -> Void
    ) -> Bool {
        
        guard let commandBuffer = debugger.createInstrumentedCommandBuffer(label: label) else {
            errorHandler.logError(
                type: .resource,
                description: "Failed to create command buffer",
                context: label,
                severity: .error
            )
            return false
        }
        
        timelineAnalyzer.instrumentCommandBuffer(commandBuffer)
        
        work(commandBuffer)
        
        commandBuffer.commit()
        
        // Wait for completion in debug builds to catch errors immediately
        #if DEBUG
        commandBuffer.waitUntilCompleted()
        
        if let error = commandBuffer.error {
            errorHandler.handleCommandBufferError(buffer: commandBuffer, error: error)
            return false
        }
        #endif
        
        return true
    }
    
    func compileAndValidateShader(
        name: String,
        source: String,
        functionName: String
    ) -> MTLFunction? {
        
        let debugShader = shaderDebugger.compileShaderWithDebugInfo(
            name: name,
            source: source,
            functionName: functionName
        )
        
        if !debugShader.compilationErrors.isEmpty {
            for error in debugShader.compilationErrors {
                errorHandler.logError(
                    type: .compilation,
                    description: error.message,
                    context: "\(name) line \(error.line)",
                    severity: error.severity == .error ? .error : .warning
                )
            }
        }
        
        if let function = debugShader.function {
            if !shaderDebugger.validateShaderCompatibility(name, device: device) {
                errorHandler.logError(
                    type: .validation,
                    description: "Shader is not compatible with device",
                    context: name,
                    severity: .warning
                )
            }
        }
        
        return debugShader.function
    }
    
    func runHealthCheck() -> HealthCheckResult {
        var issues: [HealthIssue] = []
        
        // Check for recent critical errors
        if errorHandler.hasRecentCriticalErrors {
            issues.append(HealthIssue(
                severity: .critical,
                description: "Recent critical errors detected",
                recommendation: "Check error log for details"
            ))
        }
        
        // Check device capabilities
        if !device.supportsFamily(.apple3) {
            issues.append(HealthIssue(
                severity: .warning,
                description: "Device has limited Metal capabilities",
                recommendation: "Consider fallback rendering paths"
            ))
        }
        
        // Run basic functionality test
        let basicTests = testFramework.runAllTests().filter { result in
            result.testName.contains("Basic") || result.testName.contains("Device")
        }
        
        let failedBasicTests = basicTests.filter { !$0.passed }
        if !failedBasicTests.isEmpty {
            issues.append(HealthIssue(
                severity: .error,
                description: "Basic functionality tests failed",
                recommendation: "Fix fundamental issues before proceeding"
            ))
        }
        
        let overallHealth: HealthCheckResult.Health
        if issues.contains(where: { $0.severity == .critical }) {
            overallHealth = .critical
        } else if issues.contains(where: { $0.severity == .error }) {
            overallHealth = .degraded
        } else if issues.contains(where: { $0.severity == .warning }) {
            overallHealth = .warning
        } else {
            overallHealth = .healthy
        }
        
        return HealthCheckResult(
            overallHealth: overallHealth,
            issues: issues,
            timestamp: Date()
        )
    }
    
    struct HealthIssue {
        let severity: Severity
        let description: String
        let recommendation: String
        
        enum Severity {
            case warning
            case error
            case critical
        }
    }
    
    struct HealthCheckResult {
        let overallHealth: Health
        let issues: [HealthIssue]
        let timestamp: Date
        
        enum Health {
            case healthy
            case warning
            case degraded
            case critical
        }
    }
    
    func runComprehensiveDemo() {
        print("🚀 Starting Comprehensive Debugging System Demo")
        
        // Run health check
        let healthCheck = runHealthCheck()
        print("🏥 System Health: \(healthCheck.overallHealth)")
        
        for issue in healthCheck.issues {
            let icon = issue.severity == .critical ? "🚨" : 
                      issue.severity == .error ? "❌" : "⚠️"
            print("   \(icon) \(issue.description)")
        }
        
        // Demonstrate instrumented rendering
        print("\n🎨 Demonstrating instrumented rendering...")
        
        for frame in 0..<10 {
            instrumentRenderFrame(label: "Demo Frame \(frame)") {
                // Simulate render work
                simulateRenderWork(frame: frame)
            }
            
            Thread.sleep(forTimeInterval: 1.0 / 60.0)  // 60 FPS
        }
        
        // Generate final reports
        print("\n📋 Generating final reports...")
        generateAllReports()
        
        print("🏁 Debugging system demo completed!")
    }
    
    private func simulateRenderWork(frame: Int) {
        // Create and submit some work to demonstrate debugging
        let success = validateAndInstrumentCommandBuffer(
            label: "Demo Render Work \(frame)"
        ) { commandBuffer in
            
            // Simulate render pass
            timelineAnalyzer.recordEvent(
                type: .renderPassStart,
                label: "Main Render Pass",
                metadata: ["frameNumber": frame]
            )
            
            // Simulate draw calls
            debugger.logDrawCall(
                vertexCount: 3,
                instanceCount: 1,
                primitiveType: .triangle,
                renderPassName: "Main Render Pass"
            )
            
            // Simulate compute work
            debugger.logComputeDispatch(
                threadsPerGrid: MTLSize(width: 256, height: 256, depth: 1),
                threadsPerThreadgroup: MTLSize(width: 16, height: 16, depth: 1),
                computePassName: "Post Process"
            )
            
            timelineAnalyzer.recordEvent(
                type: .renderPassEnd,
                label: "Main Render Pass"
            )
        }
        
        if !success {
            print("⚠️ Frame \(frame) encountered issues")
        }
    }
}
```

## Best Practices and Common Pitfalls

### Debugging Best Practices

1. **Enable Validation Early**: Always use Metal validation during development
2. **Instrument Systematically**: Add instrumentation to all render passes and command buffers
3. **Monitor Performance Continuously**: Use timeline analysis to catch performance regressions
4. **Automate Testing**: Create comprehensive test suites for graphics functionality
5. **Log Comprehensively**: Include context and metadata in all debug logs

### Common Debugging Pitfalls

1. **Ignoring Validation Warnings**: Validation warnings often indicate future errors
2. **Debugging Without Frame Capture**: Always use GPU Frame Capture for rendering issues
3. **Not Testing on Target Hardware**: Debug on the actual devices your users will use
4. **Inadequate Error Handling**: Implement comprehensive error handling throughout your pipeline
5. **Performance Debugging in Release Builds**: Always profile and debug performance issues

## Conclusion

Professional Metal development requires sophisticated debugging and validation systems. This lesson covered comprehensive approaches to identifying, analyzing, and resolving issues in complex Metal applications.

Key takeaways:
- Use Metal's debugging tools systematically and early in development
- Implement comprehensive error handling and validation systems
- Build automated testing frameworks for graphics functionality
- Monitor performance continuously with timeline analysis
- Create professional debugging workflows that scale with team size

The comprehensive debugging system demonstrates industry-standard practices for maintaining high-quality Metal applications. Tomorrow, we'll explore cross-platform strategies and Metal 3 features, building upon this solid debugging foundation to create cutting-edge graphics applications.