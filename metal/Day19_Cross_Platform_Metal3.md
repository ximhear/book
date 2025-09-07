# Day 19: Cross-Platform & Metal 3

## Learning Objectives

By the end of this lesson, you will:
- Master Metal 3's cutting-edge features and capabilities
- Implement MetalFX integration for advanced upscaling and effects
- Design cross-platform rendering strategies for Apple's ecosystem
- Understand the future roadmap of Metal development
- Optimize applications for different Apple devices and form factors
- Handle compatibility and feature detection across Metal versions
- Build scalable architectures that leverage the latest Metal innovations

## Introduction: The Evolution of Metal

Metal 3 represents a significant leap forward in graphics and compute capabilities, introducing revolutionary features like MetalFX upscaling, advanced ray tracing enhancements, and improved debugging tools. This lesson explores how to leverage these cutting-edge features while maintaining compatibility across Apple's diverse device ecosystem.

As Apple continues to push the boundaries of what's possible with graphics programming, understanding both the latest features and cross-platform considerations becomes crucial for professional developers building applications that scale from iPhone to Mac Studio.

## Metal 3 Core Features and Enhancements

### Advanced Shader Features

Metal 3 introduces significant improvements to the Metal Shading Language:

```swift
import Metal
import MetalKit

class Metal3FeatureManager {
    let device: MTLDevice
    private var supportedFeatures: Metal3Features
    
    struct Metal3Features {
        let supportsMeshShaders: Bool
        let supportsVariableRateShading: Bool
        let supportsAdvancedRayTracing: Bool
        let supportsMetalFX: Bool
        let supportsFunctionPointers: Bool
        let supportsAsyncComputeCopy: Bool
        let maxThreadsPerThreadgroup: MTLSize
        let maxBufferLength: Int
        
        init(device: MTLDevice) {
            // Check Metal 3 feature support
            supportsMeshShaders = device.supportsFamily(.apple8)
            supportsVariableRateShading = device.supportsFamily(.apple7)
            supportsAdvancedRayTracing = device.supportsFamily(.apple7)
            supportsMetalFX = device.supportsFamily(.apple7)
            supportsFunctionPointers = device.supportsFamily(.apple6)
            supportsAsyncComputeCopy = device.supportsFamily(.apple7)
            maxThreadsPerThreadgroup = device.maxThreadsPerThreadgroup
            maxBufferLength = device.maxBufferLength
        }
    }
    
    init(device: MTLDevice) {
        self.device = device
        self.supportedFeatures = Metal3Features(device: device)
        
        logFeatureSupport()
    }
    
    private func logFeatureSupport() {
        print("🔧 Metal 3 Feature Support:")
        print("   Mesh Shaders: \(supportedFeatures.supportsMeshShaders ? "✅" : "❌")")
        print("   Variable Rate Shading: \(supportedFeatures.supportsVariableRateShading ? "✅" : "❌")")
        print("   Advanced Ray Tracing: \(supportedFeatures.supportsAdvancedRayTracing ? "✅" : "❌")")
        print("   MetalFX: \(supportedFeatures.supportsMetalFX ? "✅" : "❌")")
        print("   Function Pointers: \(supportedFeatures.supportsFunctionPointers ? "✅" : "❌")")
        print("   Async Compute/Copy: \(supportedFeatures.supportsAsyncComputeCopy ? "✅" : "❌")")
        print("   Max Threads per Threadgroup: \(supportedFeatures.maxThreadsPerThreadgroup)")
    }
    
    // Enhanced Buffer Management with Metal 3 features
    func createAdvancedBuffer(
        size: Int,
        usage: MTLResourceUsage = [],
        storageMode: MTLStorageMode = .private
    ) -> MTLBuffer? {
        
        var options: MTLResourceOptions = []
        
        // Use storage mode
        switch storageMode {
        case .shared:
            options.insert(.storageModeShared)
        case .private:
            options.insert(.storageModePrivate)
        case .managed:
            options.insert(.storageModeManaged)
        case .memoryless:
            options.insert(.storageModeMemoryless)
        @unknown default:
            options.insert(.storageModePrivate)
        }
        
        // Enhanced resource options in Metal 3
        if supportedFeatures.supportsAsyncComputeCopy {
            // Optimize for async operations
            if usage.contains(.write) && usage.contains(.read) {
                options.insert(.hazardTrackingModeTracked)
            }
        }
        
        let buffer = device.makeBuffer(length: size, options: options)
        buffer?.label = "Metal3 Advanced Buffer"
        
        return buffer
    }
    
    // Function pointer support for dynamic shader dispatch
    func createFunctionTable(functions: [MTLFunction]) -> MTLVisibleFunctionTable? {
        guard supportedFeatures.supportsFunctionPointers else {
            print("❌ Function pointers not supported on this device")
            return nil
        }
        
        let descriptor = MTLVisibleFunctionTableDescriptor()
        descriptor.functionCount = functions.count
        
        guard let functionTable = device.makeVisibleFunctionTable(descriptor: descriptor) else {
            print("❌ Failed to create function table")
            return nil
        }
        
        for (index, function) in functions.enumerated() {
            let handle = device.makeFunction(name: function.name)
            functionTable.setFunction(handle, index: index)
        }
        
        return functionTable
    }
    
    func getFeatures() -> Metal3Features {
        return supportedFeatures
    }
}
```

### Mesh Shaders Implementation

```swift
class MeshShaderRenderer {
    let device: MTLDevice
    private var meshPipeline: MTLRenderPipelineState?
    private var objectBuffer: MTLBuffer?
    private var meshletBuffer: MTLBuffer?
    
    struct Meshlet {
        var vertexOffset: UInt32
        var triangleOffset: UInt32
        var vertexCount: UInt8
        var triangleCount: UInt8
        var padding: UInt16  // Alignment
    }
    
    struct ObjectData {
        var transform: simd_float4x4
        var meshletCount: UInt32
        var meshletOffset: UInt32
        var padding: SIMD2<UInt32>  // Alignment
    }
    
    init(device: MTLDevice) {
        self.device = device
        
        guard Metal3FeatureManager(device: device).getFeatures().supportsMeshShaders else {
            print("❌ Mesh shaders not supported on this device")
            return
        }
        
        setupMeshPipeline()
        setupMeshData()
    }
    
    private func setupMeshPipeline() {
        guard let library = device.makeDefaultLibrary() else {
            print("❌ Failed to create library")
            return
        }
        
        // Create mesh shader pipeline
        let pipelineDescriptor = MTLMeshRenderPipelineDescriptor()
        
        // Object shader (first stage of mesh pipeline)
        if let objectFunction = library.makeFunction(name: "objectShader") {
            pipelineDescriptor.objectFunction = objectFunction
        }
        
        // Mesh shader (second stage)
        if let meshFunction = library.makeFunction(name: "meshShader") {
            pipelineDescriptor.meshFunction = meshFunction
        }
        
        // Fragment shader
        if let fragmentFunction = library.makeFunction(name: "meshFragmentShader") {
            pipelineDescriptor.fragmentFunction = fragmentFunction
        }
        
        // Configure render state
        pipelineDescriptor.colorAttachments[0].pixelFormat = .bgra8Unorm
        pipelineDescriptor.depthAttachmentPixelFormat = .depth32Float
        
        // Set threadgroup sizes
        pipelineDescriptor.objectThreadgroupSizeIsMultipleOfThreadExecutionWidth = true
        pipelineDescriptor.meshThreadgroupSizeIsMultipleOfThreadExecutionWidth = true
        
        do {
            meshPipeline = try device.makeRenderPipelineState(descriptor: pipelineDescriptor)
            print("✅ Mesh shader pipeline created successfully")
        } catch {
            print("❌ Failed to create mesh pipeline: \(error)")
        }
    }
    
    private func setupMeshData() {
        // Create sample meshlet data
        let meshlets = [
            Meshlet(vertexOffset: 0, triangleOffset: 0, vertexCount: 64, triangleCount: 126, padding: 0),
            Meshlet(vertexOffset: 64, triangleOffset: 126, vertexCount: 32, triangleCount: 60, padding: 0),
            // Add more meshlets as needed
        ]
        
        meshletBuffer = device.makeBuffer(
            bytes: meshlets,
            length: meshlets.count * MemoryLayout<Meshlet>.stride,
            options: .storageModeShared
        )
        meshletBuffer?.label = "Meshlet Buffer"
        
        // Create object data
        let objectData = ObjectData(
            transform: simd_float4x4(1.0),  // Identity matrix
            meshletCount: UInt32(meshlets.count),
            meshletOffset: 0,
            padding: SIMD2<UInt32>(0, 0)
        )
        
        objectBuffer = device.makeBuffer(
            bytes: [objectData],
            length: MemoryLayout<ObjectData>.stride,
            options: .storageModeShared
        )
        objectBuffer?.label = "Object Buffer"
    }
    
    func renderWithMeshShaders(
        commandBuffer: MTLCommandBuffer,
        renderPassDescriptor: MTLRenderPassDescriptor,
        objectCount: Int
    ) {
        
        guard let meshPipeline = meshPipeline,
              let objectBuffer = objectBuffer,
              let meshletBuffer = meshletBuffer else {
            print("❌ Mesh shader resources not available")
            return
        }
        
        guard let renderEncoder = commandBuffer.makeRenderCommandEncoder(descriptor: renderPassDescriptor) else {
            print("❌ Failed to create render encoder")
            return
        }
        
        renderEncoder.label = "Mesh Shader Render Pass"
        renderEncoder.setRenderPipelineState(meshPipeline)
        
        // Bind object data
        renderEncoder.setObjectBuffer(objectBuffer, offset: 0, index: 0)
        renderEncoder.setObjectBuffer(meshletBuffer, offset: 0, index: 1)
        
        // Also bind to mesh stage
        renderEncoder.setMeshBuffer(meshletBuffer, offset: 0, index: 0)
        
        // Dispatch mesh shader threadgroups
        // Each threadgroup processes one object
        let objectsPerThreadgroup = 1
        let threadgroupCount = (objectCount + objectsPerThreadgroup - 1) / objectsPerThreadgroup
        
        renderEncoder.drawMeshThreadgroups(
            MTLSize(width: threadgroupCount, height: 1, depth: 1),
            threadsPerObjectThreadgroup: MTLSize(width: 32, height: 1, depth: 1),
            threadsPerMeshThreadgroup: MTLSize(width: 128, height: 1, depth: 1)
        )
        
        renderEncoder.endEncoding()
        
        print("🎨 Rendered \(objectCount) objects using mesh shaders")
    }
}
```

### Metal Shading Language for Mesh Shaders

```metal
#include <metal_stdlib>
using namespace metal;

struct Meshlet {
    uint vertexOffset;
    uint triangleOffset;
    uchar vertexCount;
    uchar triangleCount;
    ushort padding;
};

struct ObjectData {
    float4x4 transform;
    uint meshletCount;
    uint meshletOffset;
    uint2 padding;
};

struct VertexOut {
    float4 position [[position]];
    float3 normal;
    float2 texCoord;
};

// Object shader - first stage of mesh pipeline
[[object]]
void objectShader(
    uint objectID [[threadgroup_position_in_grid]],
    uint threadID [[thread_position_in_threadgroup]],
    device const ObjectData* objects [[buffer(0)]],
    device const Meshlet* meshlets [[buffer(1)]],
    mesh_grid_properties mgp
) {
    if (objectID >= mgp.threadgroupsPerGrid.x) return;
    
    const ObjectData object = objects[objectID];
    
    // Determine which meshlets this object should process
    uint meshletsToProcess = object.meshletCount;
    
    // Set the number of threadgroups for the mesh stage
    mgp.set_threadgroups_per_grid(uint3(meshletsToProcess, 1, 1));
}

// Mesh shader - second stage of mesh pipeline
[[mesh]]
void meshShader(
    uint meshletID [[threadgroup_position_in_grid]],
    uint localID [[thread_position_in_threadgroup]],
    device const Meshlet* meshlets [[buffer(0)]],
    mesh<VertexOut, void, 126, 64, topology::triangle> output
) {
    if (meshletID >= output.get_threadgroups_per_grid().x) return;
    
    const Meshlet meshlet = meshlets[meshletID];
    
    // Set vertex and primitive counts
    if (localID == 0) {
        output.set_vertex_count(meshlet.vertexCount);
        output.set_primitive_count(meshlet.triangleCount);
    }
    
    threadgroup_barrier(mem_flags::mem_threadgroup);
    
    // Generate vertices
    if (localID < meshlet.vertexCount) {
        uint vertexIndex = meshlet.vertexOffset + localID;
        
        // Generate vertex data (in practice, read from vertex buffer)
        float3 position = float3(
            (vertexIndex % 8) - 4.0,
            ((vertexIndex / 8) % 8) - 4.0,
            0.0
        );
        
        output.set_vertex(localID, VertexOut{
            .position = float4(position, 1.0),
            .normal = float3(0, 0, 1),
            .texCoord = float2((vertexIndex % 8) / 8.0, (vertexIndex / 8) / 8.0)
        });
    }
    
    // Generate primitives (triangles)
    if (localID < meshlet.triangleCount) {
        uint primitiveIndex = localID;
        
        // Generate triangle indices (in practice, read from index buffer)
        uint baseVertex = primitiveIndex * 3;
        output.set_primitive(primitiveIndex, baseVertex, baseVertex + 1, baseVertex + 2);
    }
}

// Fragment shader for mesh pipeline
fragment float4 meshFragmentShader(
    VertexOut in [[stage_in]]
) {
    // Simple shading based on normal
    float3 lightDir = normalize(float3(1, 1, 1));
    float ndotl = max(0.0, dot(in.normal, lightDir));
    
    float3 color = float3(0.7, 0.8, 1.0) * (0.2 + 0.8 * ndotl);
    return float4(color, 1.0);
}
```

## MetalFX Integration

```swift
import MetalFX

class MetalFXManager {
    let device: MTLDevice
    private var spatialUpscaler: MTLFXSpatialScaler?
    private var temporalUpscaler: MTLFXTemporalScaler?
    
    // Configuration
    struct UpscalingConfig {
        let inputWidth: Int
        let inputHeight: Int
        let outputWidth: Int
        let outputHeight: Int
        let colorFormat: MTLPixelFormat
        let depthFormat: MTLPixelFormat
        let motionFormat: MTLPixelFormat
        
        var upscaleFactor: Float {
            return Float(outputWidth) / Float(inputWidth)
        }
    }
    
    init(device: MTLDevice) {
        self.device = device
        
        guard MTLFXSpatialScaler.supportsDevice(device) else {
            print("❌ MetalFX not supported on this device")
            return
        }
        
        print("✅ MetalFX supported")
    }
    
    func setupSpatialUpscaler(config: UpscalingConfig) -> Bool {
        let descriptor = MTLFXSpatialScalerDescriptor()
        descriptor.colorTextureFormat = config.colorFormat
        descriptor.outputTextureFormat = config.colorFormat
        descriptor.inputWidth = config.inputWidth
        descriptor.inputHeight = config.inputHeight
        descriptor.outputWidth = config.outputWidth
        descriptor.outputHeight = config.outputHeight
        
        guard let scaler = descriptor.makeSpatialScaler(device: device) else {
            print("❌ Failed to create spatial upscaler")
            return false
        }
        
        spatialUpscaler = scaler
        print("✅ Spatial upscaler created: \(config.inputWidth)x\(config.inputHeight) → \(config.outputWidth)x\(config.outputHeight)")
        
        return true
    }
    
    func setupTemporalUpscaler(config: UpscalingConfig) -> Bool {
        let descriptor = MTLFXTemporalScalerDescriptor()
        descriptor.colorTextureFormat = config.colorFormat
        descriptor.depthTextureFormat = config.depthFormat
        descriptor.motionTextureFormat = config.motionFormat
        descriptor.outputTextureFormat = config.colorFormat
        descriptor.inputWidth = config.inputWidth
        descriptor.inputHeight = config.inputHeight
        descriptor.outputWidth = config.outputWidth
        descriptor.outputHeight = config.outputHeight
        descriptor.isAutoExposureEnabled = false
        descriptor.inputContentMaxScale = 2.0
        descriptor.inputContentMinScale = 0.5
        
        guard let scaler = descriptor.makeTemporalScaler(device: device) else {
            print("❌ Failed to create temporal upscaler")
            return false
        }
        
        temporalUpscaler = scaler
        print("✅ Temporal upscaler created with motion vectors")
        
        return true
    }
    
    func performSpatialUpscaling(
        commandBuffer: MTLCommandBuffer,
        inputTexture: MTLTexture,
        outputTexture: MTLTexture
    ) -> Bool {
        
        guard let upscaler = spatialUpscaler else {
            print("❌ Spatial upscaler not initialized")
            return false
        }
        
        upscaler.colorTexture = inputTexture
        upscaler.outputTexture = outputTexture
        
        upscaler.encode(commandBuffer: commandBuffer)
        
        return true
    }
    
    func performTemporalUpscaling(
        commandBuffer: MTLCommandBuffer,
        inputTexture: MTLTexture,
        depthTexture: MTLTexture,
        motionTexture: MTLTexture,
        outputTexture: MTLTexture,
        jitterOffset: SIMD2<Float>,
        reset: Bool = false
    ) -> Bool {
        
        guard let upscaler = temporalUpscaler else {
            print("❌ Temporal upscaler not initialized")
            return false
        }
        
        upscaler.colorTexture = inputTexture
        upscaler.depthTexture = depthTexture
        upscaler.motionTexture = motionTexture
        upscaler.outputTexture = outputTexture
        upscaler.jitterOffsetX = jitterOffset.x
        upscaler.jitterOffsetY = jitterOffset.y
        upscaler.reset = reset
        
        upscaler.encode(commandBuffer: commandBuffer)
        
        return true
    }
    
    // Helper function to generate TAA jitter patterns
    func generateTAAJitter(frameIndex: Int, patternSize: Int = 8) -> SIMD2<Float> {
        // Halton sequence for jitter
        func halton(_ index: Int, _ base: Int) -> Float {
            var result: Float = 0
            var fraction: Float = 1
            var i = index
            
            while i > 0 {
                fraction /= Float(base)
                result += Float(i % base) * fraction
                i /= base
            }
            
            return result
        }
        
        let x = halton((frameIndex % patternSize) + 1, 2) - 0.5
        let y = halton((frameIndex % patternSize) + 1, 3) - 0.5
        
        return SIMD2<Float>(x, y)
    }
    
    // Motion vector generation for temporal upscaling
    func generateMotionVectors(
        previousViewProjection: simd_float4x4,
        currentViewProjection: simd_float4x4,
        depthTexture: MTLTexture,
        commandBuffer: MTLCommandBuffer
    ) -> MTLTexture? {
        
        let motionDescriptor = MTLTextureDescriptor()
        motionDescriptor.pixelFormat = .rg16Float
        motionDescriptor.width = depthTexture.width
        motionDescriptor.height = depthTexture.height
        motionDescriptor.usage = [.shaderRead, .shaderWrite]
        
        guard let motionTexture = device.makeTexture(descriptor: motionDescriptor),
              let library = device.makeDefaultLibrary(),
              let function = library.makeFunction(name: "generateMotionVectors"),
              let pipelineState = try? device.makeComputePipelineState(function: function),
              let computeEncoder = commandBuffer.makeComputeCommandEncoder() else {
            return nil
        }
        
        motionTexture.label = "Motion Vectors"
        
        computeEncoder.label = "Motion Vector Generation"
        computeEncoder.setComputePipelineState(pipelineState)
        
        var uniforms = MotionVectorUniforms(
            previousViewProjection: previousViewProjection,
            currentViewProjection: currentViewProjection,
            inverseCurrentViewProjection: currentViewProjection.inverse
        )
        
        computeEncoder.setBytes(&uniforms, length: MemoryLayout<MotionVectorUniforms>.stride, index: 0)
        computeEncoder.setTexture(depthTexture, index: 0)
        computeEncoder.setTexture(motionTexture, index: 1)
        
        let threadsPerGroup = MTLSize(width: 16, height: 16, depth: 1)
        let groupsPerGrid = MTLSize(
            width: (depthTexture.width + 15) / 16,
            height: (depthTexture.height + 15) / 16,
            depth: 1
        )
        
        computeEncoder.dispatchThreadgroups(groupsPerGrid, threadsPerThreadgroup: threadsPerGroup)
        computeEncoder.endEncoding()
        
        return motionTexture
    }
    
    struct MotionVectorUniforms {
        let previousViewProjection: simd_float4x4
        let currentViewProjection: simd_float4x4
        let inverseCurrentViewProjection: simd_float4x4
    }
}

// Motion vector generation shader
extension MetalFXManager {
    static let motionVectorShader = """
    #include <metal_stdlib>
    using namespace metal;
    
    struct MotionVectorUniforms {
        float4x4 previousViewProjection;
        float4x4 currentViewProjection;
        float4x4 inverseCurrentViewProjection;
    };
    
    kernel void generateMotionVectors(
        constant MotionVectorUniforms& uniforms [[ buffer(0) ]],
        texture2d<float> depthTexture [[ texture(0) ]],
        texture2d<float, access::write> motionTexture [[ texture(1) ]],
        uint2 gid [[ thread_position_in_grid ]]
    ) {
        if (gid.x >= depthTexture.get_width() || gid.y >= depthTexture.get_height()) {
            return;
        }
        
        // Sample depth
        float depth = depthTexture.read(gid).r;
        
        if (depth >= 1.0) {
            // Background - no motion
            motionTexture.write(float4(0.0), gid);
            return;
        }
        
        // Convert to normalized device coordinates
        float2 ndc = (float2(gid) + 0.5) / float2(depthTexture.get_width(), depthTexture.get_height());
        ndc = ndc * 2.0 - 1.0;
        ndc.y = -ndc.y;  // Flip Y
        
        // Reconstruct world position
        float4 clipPos = float4(ndc, depth, 1.0);
        float4 worldPos = uniforms.inverseCurrentViewProjection * clipPos;
        worldPos /= worldPos.w;
        
        // Project to previous frame
        float4 prevClipPos = uniforms.previousViewProjection * worldPos;
        prevClipPos /= prevClipPos.w;
        
        // Calculate motion vector
        float2 motion = (clipPos.xy - prevClipPos.xy) * 0.5;
        
        motionTexture.write(float4(motion, 0.0, 1.0), gid);
    }
    """
}
```

## Cross-Platform Rendering Strategies

```swift
class CrossPlatformRenderer {
    let device: MTLDevice
    private let deviceProfile: DeviceProfile
    private var adaptiveSettings: AdaptiveRenderSettings
    
    enum DeviceClass {
        case iPhone
        case iPad
        case macBook
        case macDesktop
        case appleTV
        case unknown
        
        init(device: MTLDevice) {
            #if os(iOS)
            if UIDevice.current.userInterfaceIdiom == .phone {
                self = .iPhone
            } else {
                self = .iPad
            }
            #elseif os(macOS)
            // Check if it's a desktop or laptop Mac
            let info = ProcessInfo.processInfo
            if info.environment["NSApplicationName"] != nil {
                // Running on macOS - could check system_profiler for more details
                self = .macBook  // Default assumption
            } else {
                self = .macDesktop
            }
            #elseif os(tvOS)
            self = .appleTV
            #else
            self = .unknown
            #endif
        }
    }
    
    struct DeviceProfile {
        let deviceClass: DeviceClass
        let metalVersion: Int
        let hasUnifiedMemory: Bool
        let maxTextureSize: Int
        let recommendedRenderScale: Float
        let supportsBandwidthOptimizations: Bool
        let supportsVariableRateShading: Bool
        let optimalThreadgroupSize: MTLSize
        let memoryBudgetMB: Int
        
        init(device: MTLDevice) {
            deviceClass = DeviceClass(device: device)
            metalVersion = Self.getMetalVersion(device: device)
            hasUnifiedMemory = device.hasUnifiedMemory
            maxTextureSize = Self.getMaxTextureSize(device: device)
            recommendedRenderScale = Self.getRecommendedRenderScale(deviceClass: deviceClass)
            supportsBandwidthOptimizations = device.supportsFamily(.apple5)
            supportsVariableRateShading = device.supportsFamily(.apple7)
            optimalThreadgroupSize = Self.getOptimalThreadgroupSize(device: device)
            memoryBudgetMB = Self.getMemoryBudget(deviceClass: deviceClass)
        }
        
        private static func getMetalVersion(device: MTLDevice) -> Int {
            if device.supportsFamily(.apple8) {
                return 3
            } else if device.supportsFamily(.apple5) {
                return 2
            } else {
                return 1
            }
        }
        
        private static func getMaxTextureSize(device: MTLDevice) -> Int {
            if device.supportsFamily(.apple7) {
                return 16384  // 16K textures
            } else if device.supportsFamily(.apple3) {
                return 8192   // 8K textures
            } else {
                return 4096   // 4K textures
            }
        }
        
        private static func getRecommendedRenderScale(deviceClass: DeviceClass) -> Float {
            switch deviceClass {
            case .iPhone:
                return 0.75  // Render at 75% resolution for performance
            case .iPad:
                return 0.85  // Render at 85% resolution
            case .macBook:
                return 0.9   // Render at 90% resolution
            case .macDesktop:
                return 1.0   // Full resolution
            case .appleTV:
                return 1.0   // Full 4K resolution
            case .unknown:
                return 0.5   // Conservative fallback
            }
        }
        
        private static func getOptimalThreadgroupSize(device: MTLDevice) -> MTLSize {
            let width = device.maxThreadsPerThreadgroup.width
            
            // Optimize for SIMD width
            if width >= 1024 {
                return MTLSize(width: 32, height: 32, depth: 1)  // 1024 threads
            } else if width >= 256 {
                return MTLSize(width: 16, height: 16, depth: 1)  // 256 threads
            } else {
                return MTLSize(width: 8, height: 8, depth: 1)    // 64 threads
            }
        }
        
        private static func getMemoryBudget(deviceClass: DeviceClass) -> Int {
            switch deviceClass {
            case .iPhone:
                return 500   // 500MB for iPhone
            case .iPad:
                return 1000  // 1GB for iPad
            case .macBook:
                return 2000  // 2GB for MacBook
            case .macDesktop:
                return 4000  // 4GB for Mac Desktop
            case .appleTV:
                return 1500  // 1.5GB for Apple TV
            case .unknown:
                return 256   // Conservative fallback
            }
        }
    }
    
    struct AdaptiveRenderSettings {
        var renderScale: Float
        var shadowMapSize: Int
        var maxLights: Int
        var useLOD: Bool
        var enablePostProcessing: Bool
        var particleCount: Int
        var textureQuality: TextureQuality
        var useTemporalUpscaling: Bool
        
        enum TextureQuality {
            case low
            case medium
            case high
            case ultra
            
            var compressionFormat: MTLPixelFormat {
                switch self {
                case .low:
                    return .pvrtc_rgba_4bpp
                case .medium:
                    return .astc_4x4_hdr
                case .high:
                    return .bc7_rgbaUnorm
                case .ultra:
                    return .rgba16Float
                }
            }
        }
        
        init(profile: DeviceProfile) {
            renderScale = profile.recommendedRenderScale
            
            switch profile.deviceClass {
            case .iPhone:
                shadowMapSize = 1024
                maxLights = 4
                useLOD = true
                enablePostProcessing = true
                particleCount = 1000
                textureQuality = .medium
                useTemporalUpscaling = profile.supportsVariableRateShading
                
            case .iPad:
                shadowMapSize = 2048
                maxLights = 8
                useLOD = true
                enablePostProcessing = true
                particleCount = 2000
                textureQuality = .high
                useTemporalUpscaling = profile.supportsVariableRateShading
                
            case .macBook:
                shadowMapSize = 2048
                maxLights = 12
                useLOD = false
                enablePostProcessing = true
                particleCount = 5000
                textureQuality = .high
                useTemporalUpscaling = true
                
            case .macDesktop:
                shadowMapSize = 4096
                maxLights = 16
                useLOD = false
                enablePostProcessing = true
                particleCount = 10000
                textureQuality = .ultra
                useTemporalUpscaling = true
                
            case .appleTV:
                shadowMapSize = 2048
                maxLights = 8
                useLOD = true
                enablePostProcessing = true
                particleCount = 3000
                textureQuality = .high
                useTemporalUpscaling = true
                
            case .unknown:
                shadowMapSize = 512
                maxLights = 2
                useLOD = true
                enablePostProcessing = false
                particleCount = 500
                textureQuality = .low
                useTemporalUpscaling = false
            }
        }
    }
    
    init(device: MTLDevice) {
        self.device = device
        self.deviceProfile = DeviceProfile(device: device)
        self.adaptiveSettings = AdaptiveRenderSettings(profile: deviceProfile)
        
        logDeviceProfile()
        setupPlatformOptimizations()
    }
    
    private func logDeviceProfile() {
        print("📱 Device Profile:")
        print("   Class: \(deviceProfile.deviceClass)")
        print("   Metal Version: \(deviceProfile.metalVersion)")
        print("   Unified Memory: \(deviceProfile.hasUnifiedMemory)")
        print("   Max Texture Size: \(deviceProfile.maxTextureSize)")
        print("   Render Scale: \(adaptiveSettings.renderScale)")
        print("   Memory Budget: \(deviceProfile.memoryBudgetMB)MB")
        print("   Variable Rate Shading: \(deviceProfile.supportsVariableRateShading)")
    }
    
    private func setupPlatformOptimizations() {
        // Configure platform-specific optimizations
        switch deviceProfile.deviceClass {
        case .iPhone:
            // Optimize for mobile thermal constraints
            adaptiveSettings.renderScale = min(adaptiveSettings.renderScale, 0.8)
            
        case .iPad:
            // Balance quality and performance for tablet
            if deviceProfile.metalVersion >= 3 {
                adaptiveSettings.useTemporalUpscaling = true
            }
            
        case .macBook:
            // Optimize for laptop power efficiency
            if ProcessInfo.processInfo.isLowPowerModeEnabled {
                reduceQualityForPowerSaving()
            }
            
        case .macDesktop:
            // Maximum quality for desktop
            adaptiveSettings.renderScale = 1.0
            adaptiveSettings.textureQuality = .ultra
            
        case .appleTV:
            // Optimize for 4K TV display
            adaptiveSettings.renderScale = 1.0
            adaptiveSettings.enablePostProcessing = true
            
        case .unknown:
            // Conservative settings for unknown devices
            adaptiveSettings.renderScale = 0.5
        }
    }
    
    private func reduceQualityForPowerSaving() {
        print("🔋 Low power mode detected - reducing quality")
        adaptiveSettings.renderScale *= 0.8
        adaptiveSettings.shadowMapSize = max(512, adaptiveSettings.shadowMapSize / 2)
        adaptiveSettings.maxLights = max(2, adaptiveSettings.maxLights / 2)
        adaptiveSettings.particleCount = max(100, adaptiveSettings.particleCount / 2)
    }
    
    func createPlatformOptimizedTexture(
        width: Int,
        height: Int,
        format: MTLPixelFormat = .rgba8Unorm,
        usage: MTLTextureUsage = [.shaderRead]
    ) -> MTLTexture? {
        
        let descriptor = MTLTextureDescriptor()
        descriptor.width = min(width, deviceProfile.maxTextureSize)
        descriptor.height = min(height, deviceProfile.maxTextureSize)
        descriptor.usage = usage
        
        // Choose optimal pixel format based on device capabilities
        if deviceProfile.supportsBandwidthOptimizations {
            // Use compressed formats when possible
            switch adaptiveSettings.textureQuality {
            case .low:
                descriptor.pixelFormat = .pvrtc_rgba_4bpp
            case .medium:
                descriptor.pixelFormat = deviceProfile.deviceClass == .iPhone ? .astc_4x4_ldr : format
            case .high, .ultra:
                descriptor.pixelFormat = format
            }
        } else {
            descriptor.pixelFormat = format
        }
        
        // Optimize storage mode based on device
        if deviceProfile.hasUnifiedMemory {
            descriptor.storageMode = .shared
        } else {
            descriptor.storageMode = .private
        }
        
        let texture = device.makeTexture(descriptor: descriptor)
        texture?.label = "Platform Optimized Texture"
        
        return texture
    }
    
    func createAdaptiveRenderPipeline(
        vertexFunction: MTLFunction,
        fragmentFunction: MTLFunction,
        colorFormat: MTLPixelFormat
    ) throws -> MTLRenderPipelineState {
        
        let descriptor = MTLRenderPipelineDescriptor()
        descriptor.vertexFunction = vertexFunction
        descriptor.fragmentFunction = fragmentFunction
        
        // Configure render state based on device capabilities
        descriptor.colorAttachments[0].pixelFormat = colorFormat
        
        if adaptiveSettings.enablePostProcessing {
            descriptor.colorAttachments[0].isBlendingEnabled = true
            descriptor.colorAttachments[0].rgbBlendOperation = .add
            descriptor.colorAttachments[0].sourceRGBBlendFactor = .sourceAlpha
            descriptor.colorAttachments[0].destinationRGBBlendFactor = .oneMinusSourceAlpha
        }
        
        // Add depth testing if supported
        if deviceProfile.metalVersion >= 2 {
            descriptor.depthAttachmentPixelFormat = .depth32Float
        } else {
            descriptor.depthAttachmentPixelFormat = .depth16Unorm
        }
        
        // Platform-specific optimizations
        switch deviceProfile.deviceClass {
        case .iPhone:
            // Enable fast math optimizations for mobile
            descriptor.rasterSampleCount = 1  // Disable MSAA for performance
            
        case .macDesktop:
            // Enable higher quality settings for desktop
            descriptor.rasterSampleCount = 4  // 4x MSAA
            
        default:
            descriptor.rasterSampleCount = 1
        }
        
        return try device.makeRenderPipelineState(descriptor: descriptor)
    }
    
    func adaptRenderingForPerformance(frameTime: Double, targetFrameTime: Double) {
        let performance = frameTime / targetFrameTime
        
        if performance > 1.2 {  // 20% over target
            // Reduce quality
            print("📉 Reducing quality due to performance")
            
            adaptiveSettings.renderScale = max(0.5, adaptiveSettings.renderScale * 0.95)
            adaptiveSettings.shadowMapSize = max(512, adaptiveSettings.shadowMapSize)
            adaptiveSettings.particleCount = max(100, Int(Double(adaptiveSettings.particleCount) * 0.9))
            
            if adaptiveSettings.maxLights > 2 {
                adaptiveSettings.maxLights -= 1
            }
            
        } else if performance < 0.8 {  // 20% under target
            // Increase quality gradually
            print("📈 Increasing quality due to good performance")
            
            let maxRenderScale = deviceProfile.recommendedRenderScale
            adaptiveSettings.renderScale = min(maxRenderScale, adaptiveSettings.renderScale * 1.02)
        }
    }
    
    func getRenderSettings() -> AdaptiveRenderSettings {
        return adaptiveSettings
    }
    
    func getDeviceProfile() -> DeviceProfile {
        return deviceProfile
    }
}
```

## Future-Proofing and Compatibility

```swift
class MetalCompatibilityManager {
    private let supportMatrix: FeatureSupportMatrix
    
    struct FeatureSupportMatrix {
        let metalVersion: Int
        let supportedFeatures: Set<MetalFeature>
        let fallbackStrategies: [MetalFeature: FallbackStrategy]
        
        enum MetalFeature: CaseIterable {
            case meshShaders
            case variableRateShading
            case rayTracing
            case metalFX
            case functionPointers
            case asyncComputeCopy
            case indirectCommandBuffers
            case argumentBuffers
            case resourceHeaps
            case tessellation
            
            var minimumMetalVersion: Int {
                switch self {
                case .meshShaders, .variableRateShading, .metalFX:
                    return 3
                case .rayTracing, .functionPointers:
                    return 3
                case .asyncComputeCopy:
                    return 3
                case .indirectCommandBuffers, .argumentBuffers:
                    return 2
                case .resourceHeaps:
                    return 2
                case .tessellation:
                    return 2
                }
            }
        }
        
        enum FallbackStrategy {
            case disable
            case emulateOnCPU
            case useAlternativeApproach
            case reduceQuality
        }
    }
    
    init(device: MTLDevice) {
        self.supportMatrix = FeatureSupportMatrix(
            metalVersion: Self.getMetalVersion(device: device),
            supportedFeatures: Self.detectSupportedFeatures(device: device),
            fallbackStrategies: Self.createFallbackStrategies()
        )
        
        logCompatibilityInfo()
    }
    
    private static func getMetalVersion(device: MTLDevice) -> Int {
        if device.supportsFamily(.apple8) {
            return 3
        } else if device.supportsFamily(.apple5) {
            return 2
        } else {
            return 1
        }
    }
    
    private static func detectSupportedFeatures(device: MTLDevice) -> Set<FeatureSupportMatrix.MetalFeature> {
        var features: Set<FeatureSupportMatrix.MetalFeature> = []
        
        // Check each feature
        if device.supportsFamily(.apple8) {
            features.insert(.meshShaders)
        }
        
        if device.supportsFamily(.apple7) {
            features.insert(.variableRateShading)
            features.insert(.rayTracing)
            features.insert(.metalFX)
            features.insert(.asyncComputeCopy)
        }
        
        if device.supportsFamily(.apple6) {
            features.insert(.functionPointers)
        }
        
        if device.supportsFamily(.apple4) {
            features.insert(.indirectCommandBuffers)
            features.insert(.argumentBuffers)
            features.insert(.resourceHeaps)
        }
        
        if device.supportsFamily(.apple3) {
            features.insert(.tessellation)
        }
        
        return features
    }
    
    private static func createFallbackStrategies() -> [FeatureSupportMatrix.MetalFeature: FeatureSupportMatrix.FallbackStrategy] {
        return [
            .meshShaders: .useAlternativeApproach,
            .variableRateShading: .disable,
            .rayTracing: .useAlternativeApproach,
            .metalFX: .useAlternativeApproach,
            .functionPointers: .useAlternativeApproach,
            .asyncComputeCopy: .disable,
            .indirectCommandBuffers: .emulateOnCPU,
            .argumentBuffers: .useAlternativeApproach,
            .resourceHeaps: .useAlternativeApproach,
            .tessellation: .useAlternativeApproach
        ]
    }
    
    private func logCompatibilityInfo() {
        print("🔧 Metal Compatibility Info:")
        print("   Metal Version: \(supportMatrix.metalVersion)")
        print("   Supported Features:")
        
        for feature in FeatureSupportMatrix.MetalFeature.allCases {
            let supported = supportMatrix.supportedFeatures.contains(feature)
            let icon = supported ? "✅" : "❌"
            print("     \(icon) \(feature)")
            
            if !supported, let fallback = supportMatrix.fallbackStrategies[feature] {
                print("       Fallback: \(fallback)")
            }
        }
    }
    
    func isFeatureSupported(_ feature: FeatureSupportMatrix.MetalFeature) -> Bool {
        return supportMatrix.supportedFeatures.contains(feature)
    }
    
    func getFallbackStrategy(for feature: FeatureSupportMatrix.MetalFeature) -> FeatureSupportMatrix.FallbackStrategy? {
        return supportMatrix.fallbackStrategies[feature]
    }
    
    func createCompatibleRenderPipeline(
        preferredFeatures: Set<FeatureSupportMatrix.MetalFeature>,
        vertexFunction: MTLFunction,
        fragmentFunction: MTLFunction?
    ) -> CompatibilityResult<MTLRenderPipelineState> {
        
        let descriptor = MTLRenderPipelineDescriptor()
        descriptor.vertexFunction = vertexFunction
        descriptor.fragmentFunction = fragmentFunction
        
        var usedFallbacks: [FeatureSupportMatrix.MetalFeature] = []
        var warnings: [String] = []
        
        // Check each preferred feature
        for feature in preferredFeatures {
            if !isFeatureSupported(feature) {
                if let fallback = getFallbackStrategy(for: feature) {
                    usedFallbacks.append(feature)
                    
                    switch fallback {
                    case .disable:
                        warnings.append("Feature \(feature) disabled due to lack of support")
                        
                    case .useAlternativeApproach:
                        warnings.append("Using alternative approach for \(feature)")
                        applyAlternativeApproach(feature: feature, descriptor: descriptor)
                        
                    case .reduceQuality:
                        warnings.append("Reducing quality due to lack of support for \(feature)")
                        
                    case .emulateOnCPU:
                        warnings.append("Emulating \(feature) on CPU - performance impact expected")
                    }
                }
            }
        }
        
        do {
            let pipelineState = try MTLDevice.current!.makeRenderPipelineState(descriptor: descriptor)
            
            return CompatibilityResult(
                value: pipelineState,
                usedFallbacks: usedFallbacks,
                warnings: warnings
            )
        } catch {
            return CompatibilityResult(
                error: error,
                usedFallbacks: usedFallbacks,
                warnings: warnings
            )
        }
    }
    
    private func applyAlternativeApproach(
        feature: FeatureSupportMatrix.MetalFeature,
        descriptor: MTLRenderPipelineDescriptor
    ) {
        
        switch feature {
        case .meshShaders:
            // Fall back to traditional vertex/index rendering
            break
            
        case .variableRateShading:
            // Use fixed rate shading
            break
            
        case .rayTracing:
            // Fall back to screen-space reflections
            break
            
        case .metalFX:
            // Use traditional TAA or spatial upscaling
            break
            
        default:
            break
        }
    }
    
    struct CompatibilityResult<T> {
        let value: T?
        let error: Error?
        let usedFallbacks: [FeatureSupportMatrix.MetalFeature]
        let warnings: [String]
        
        init(value: T, usedFallbacks: [FeatureSupportMatrix.MetalFeature], warnings: [String]) {
            self.value = value
            self.error = nil
            self.usedFallbacks = usedFallbacks
            self.warnings = warnings
        }
        
        init(error: Error, usedFallbacks: [FeatureSupportMatrix.MetalFeature], warnings: [String]) {
            self.value = nil
            self.error = error
            self.usedFallbacks = usedFallbacks
            self.warnings = warnings
        }
        
        var isSuccess: Bool {
            return value != nil && error == nil
        }
    }
}

extension MTLDevice {
    static var current: MTLDevice? {
        return MTLCreateSystemDefaultDevice()
    }
}
```

## Portfolio Project: Next-Generation Rendering System

```swift
class NextGenerationRenderingSystem {
    let device: MTLDevice
    let metal3Manager: Metal3FeatureManager
    let metalFXManager: MetalFXManager
    let crossPlatformRenderer: CrossPlatformRenderer
    let compatibilityManager: MetalCompatibilityManager
    
    // Rendering components
    private var meshShaderRenderer: MeshShaderRenderer?
    private var traditionalRenderer: TraditionalRenderer?
    private var currentRenderer: Renderer
    
    // Performance monitoring
    private var performanceMetrics = PerformanceMetrics()
    private var adaptiveQuality = AdaptiveQuality()
    
    protocol Renderer {
        func render(
            commandBuffer: MTLCommandBuffer,
            renderPassDescriptor: MTLRenderPassDescriptor,
            scene: Scene
        ) -> Bool
    }
    
    struct Scene {
        let objects: [RenderObject]
        let lights: [Light]
        let camera: Camera
        let environment: Environment
    }
    
    struct RenderObject {
        let geometry: Geometry
        let material: Material
        let transform: simd_float4x4
        let lodLevel: Int
    }
    
    struct PerformanceMetrics {
        var frameTime: Double = 0
        var renderTime: Double = 0
        var upscalingTime: Double = 0
        var frameIndex: Int = 0
        var droppedFrames: Int = 0
        
        mutating func recordFrame(frameTime: Double, renderTime: Double, upscalingTime: Double) {
            self.frameTime = frameTime
            self.renderTime = renderTime
            self.upscalingTime = upscalingTime
            self.frameIndex += 1
            
            if frameTime > 1.0 / 30.0 {  // Slower than 30 FPS
                droppedFrames += 1
            }
        }
        
        var averageFPS: Double {
            return frameIndex > 0 ? 1.0 / frameTime : 0
        }
        
        var renderEfficiency: Double {
            return frameTime > 0 ? renderTime / frameTime : 0
        }
    }
    
    struct AdaptiveQuality {
        var targetFrameTime: Double = 1.0 / 60.0  // 60 FPS target
        var currentQualityLevel: Float = 1.0
        var upscalingEnabled: Bool = false
        var dynamicResolution: Bool = true
        
        mutating func adjustForPerformance(actualFrameTime: Double) {
            let performance = actualFrameTime / targetFrameTime
            
            if performance > 1.2 && currentQualityLevel > 0.5 {
                // Too slow - reduce quality
                currentQualityLevel *= 0.95
                if !upscalingEnabled {
                    upscalingEnabled = true
                }
            } else if performance < 0.8 && currentQualityLevel < 1.0 {
                // Fast enough - increase quality
                currentQualityLevel = min(1.0, currentQualityLevel * 1.02)
            }
        }
    }
    
    init(device: MTLDevice) {
        self.device = device
        self.metal3Manager = Metal3FeatureManager(device: device)
        self.metalFXManager = MetalFXManager(device: device)
        self.crossPlatformRenderer = CrossPlatformRenderer(device: device)
        self.compatibilityManager = MetalCompatibilityManager(device: device)
        
        // Choose appropriate renderer based on capabilities
        if compatibilityManager.isFeatureSupported(.meshShaders) {
            meshShaderRenderer = MeshShaderRenderer(device: device)
            currentRenderer = meshShaderRenderer!
            print("✅ Using mesh shader renderer")
        } else {
            traditionalRenderer = TraditionalRenderer(device: device)
            currentRenderer = traditionalRenderer!
            print("ℹ️ Using traditional renderer (mesh shaders not supported)")
        }
        
        setupUpscaling()
        setupAdaptiveQuality()
    }
    
    private func setupUpscaling() {
        let profile = crossPlatformRenderer.getDeviceProfile()
        
        if compatibilityManager.isFeatureSupported(.metalFX) {
            let config = MetalFXManager.UpscalingConfig(
                inputWidth: Int(1920 * profile.recommendedRenderScale),
                inputHeight: Int(1080 * profile.recommendedRenderScale),
                outputWidth: 1920,
                outputHeight: 1080,
                colorFormat: .rgba16Float,
                depthFormat: .depth32Float,
                motionFormat: .rg16Float
            )
            
            if metalFXManager.setupTemporalUpscaler(config: config) {
                adaptiveQuality.upscalingEnabled = true
                print("✅ MetalFX temporal upscaling enabled")
            } else if metalFXManager.setupSpatialUpscaler(config: config) {
                adaptiveQuality.upscalingEnabled = true
                print("✅ MetalFX spatial upscaling enabled")
            }
        }
    }
    
    private func setupAdaptiveQuality() {
        let profile = crossPlatformRenderer.getDeviceProfile()
        
        switch profile.deviceClass {
        case .iPhone:
            adaptiveQuality.targetFrameTime = 1.0 / 60.0  // 60 FPS
            adaptiveQuality.dynamicResolution = true
            
        case .iPad:
            adaptiveQuality.targetFrameTime = 1.0 / 60.0  // 60 FPS
            adaptiveQuality.dynamicResolution = true
            
        case .macBook:
            adaptiveQuality.targetFrameTime = 1.0 / 60.0  // 60 FPS
            adaptiveQuality.dynamicResolution = false
            
        case .macDesktop:
            adaptiveQuality.targetFrameTime = 1.0 / 120.0  // 120 FPS if possible
            adaptiveQuality.dynamicResolution = false
            
        default:
            adaptiveQuality.targetFrameTime = 1.0 / 30.0  // Conservative 30 FPS
        }
    }
    
    func renderFrame(scene: Scene, presentationSize: CGSize) -> MTLTexture? {
        let frameStartTime = CFAbsoluteTimeGetCurrent()
        
        // Create render targets based on adaptive quality
        let renderScale = adaptiveQuality.dynamicResolution ? adaptiveQuality.currentQualityLevel : 1.0
        let renderWidth = Int(presentationSize.width * CGFloat(renderScale))
        let renderHeight = Int(presentationSize.height * CGFloat(renderScale))
        
        guard let renderTarget = createRenderTarget(width: renderWidth, height: renderHeight),
              let depthTarget = createDepthTarget(width: renderWidth, height: renderHeight),
              let commandBuffer = device.makeCommandQueue()?.makeCommandBuffer() else {
            return nil
        }
        
        commandBuffer.label = "Next-Gen Render Frame \(performanceMetrics.frameIndex)"
        
        let renderStartTime = CFAbsoluteTimeGetCurrent()
        
        // Main rendering
        let renderPassDescriptor = MTLRenderPassDescriptor()
        renderPassDescriptor.colorAttachments[0].texture = renderTarget
        renderPassDescriptor.colorAttachments[0].loadAction = .clear
        renderPassDescriptor.colorAttachments[0].clearColor = MTLClearColor(red: 0.1, green: 0.1, blue: 0.2, alpha: 1.0)
        renderPassDescriptor.depthAttachment.texture = depthTarget
        renderPassDescriptor.depthAttachment.loadAction = .clear
        renderPassDescriptor.depthAttachment.clearDepth = 1.0
        
        let renderSuccess = currentRenderer.render(
            commandBuffer: commandBuffer,
            renderPassDescriptor: renderPassDescriptor,
            scene: scene
        )
        
        let renderTime = CFAbsoluteTimeGetCurrent() - renderStartTime
        
        guard renderSuccess else {
            print("❌ Rendering failed")
            return nil
        }
        
        // Upscaling (if needed and available)
        var finalTexture = renderTarget
        let upscalingStartTime = CFAbsoluteTimeGetCurrent()
        var upscalingTime: Double = 0
        
        if adaptiveQuality.upscalingEnabled && renderScale < 1.0 {
            if let upscaledTexture = performUpscaling(
                commandBuffer: commandBuffer,
                inputTexture: renderTarget,
                outputSize: presentationSize
            ) {
                finalTexture = upscaledTexture
                upscalingTime = CFAbsoluteTimeGetCurrent() - upscalingStartTime
            }
        }
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        let totalFrameTime = CFAbsoluteTimeGetCurrent() - frameStartTime
        
        // Update performance metrics
        performanceMetrics.recordFrame(
            frameTime: totalFrameTime,
            renderTime: renderTime,
            upscalingTime: upscalingTime
        )
        
        // Adapt quality based on performance
        adaptiveQuality.adjustForPerformance(actualFrameTime: totalFrameTime)
        
        // Log performance periodically
        if performanceMetrics.frameIndex % 60 == 0 {
            logPerformanceMetrics()
        }
        
        return finalTexture
    }
    
    private func createRenderTarget(width: Int, height: Int) -> MTLTexture? {
        return crossPlatformRenderer.createPlatformOptimizedTexture(
            width: width,
            height: height,
            format: .rgba16Float,
            usage: [.renderTarget, .shaderRead]
        )
    }
    
    private func createDepthTarget(width: Int, height: Int) -> MTLTexture? {
        return crossPlatformRenderer.createPlatformOptimizedTexture(
            width: width,
            height: height,
            format: .depth32Float,
            usage: .renderTarget
        )
    }
    
    private func performUpscaling(
        commandBuffer: MTLCommandBuffer,
        inputTexture: MTLTexture,
        outputSize: CGSize
    ) -> MTLTexture? {
        
        guard let outputTexture = createRenderTarget(
            width: Int(outputSize.width),
            height: Int(outputSize.height)
        ) else {
            return nil
        }
        
        // Try temporal upscaling first, then spatial
        if metalFXManager.performTemporalUpscaling(
            commandBuffer: commandBuffer,
            inputTexture: inputTexture,
            depthTexture: inputTexture,  // Simplified - would normally be separate
            motionTexture: inputTexture, // Simplified - would normally be motion vectors
            outputTexture: outputTexture,
            jitterOffset: metalFXManager.generateTAAJitter(frameIndex: performanceMetrics.frameIndex)
        ) {
            return outputTexture
        } else if metalFXManager.performSpatialUpscaling(
            commandBuffer: commandBuffer,
            inputTexture: inputTexture,
            outputTexture: outputTexture
        ) {
            return outputTexture
        }
        
        return nil
    }
    
    private func logPerformanceMetrics() {
        print("\n📊 Next-Gen Rendering Performance:")
        print("   Frame \(performanceMetrics.frameIndex)")
        print("   Average FPS: \(String(format: "%.1f", performanceMetrics.averageFPS))")
        print("   Frame Time: \(String(format: "%.2fms", performanceMetrics.frameTime * 1000))")
        print("   Render Time: \(String(format: "%.2fms", performanceMetrics.renderTime * 1000))")
        print("   Upscaling Time: \(String(format: "%.2fms", performanceMetrics.upscalingTime * 1000))")
        print("   Quality Level: \(String(format: "%.2f", adaptiveQuality.currentQualityLevel))")
        print("   Upscaling: \(adaptiveQuality.upscalingEnabled ? "ON" : "OFF")")
        print("   Dropped Frames: \(performanceMetrics.droppedFrames)")
    }
    
    func runDemo() {
        print("🚀 Starting Next-Generation Rendering System Demo")
        
        // Create sample scene
        let scene = createDemoScene()
        let presentationSize = CGSize(width: 1920, height: 1080)
        
        print("🎬 Rendering 120 frames at various quality levels...")
        
        for frame in 0..<120 {
            if let finalTexture = renderFrame(scene: scene, presentationSize: presentationSize) {
                if frame % 30 == 0 {
                    print("✅ Frame \(frame) rendered: \(finalTexture.width)x\(finalTexture.height)")
                }
            }
            
            // Simulate varying load
            if frame == 60 {
                print("🔥 Simulating increased load...")
                Thread.sleep(forTimeInterval: 0.02)  // Add 20ms delay
            }
            
            Thread.sleep(forTimeInterval: 1.0 / 120.0)  // Target 120 FPS
        }
        
        print("🏁 Demo completed!")
        logPerformanceMetrics()
    }
    
    private func createDemoScene() -> Scene {
        // Create a simple demo scene
        let objects: [RenderObject] = []  // Would be populated with actual geometry
        let lights: [Light] = []          // Would be populated with lights
        let camera = Camera()             // Would be a real camera
        let environment = Environment()   // Would be a real environment
        
        return Scene(
            objects: objects,
            lights: lights,
            camera: camera,
            environment: environment
        )
    }
}

// Placeholder structures
struct Geometry { }
struct Material { }
struct Light { }
struct Camera { }
struct Environment { }

class TraditionalRenderer: NextGenerationRenderingSystem.Renderer {
    let device: MTLDevice
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func render(
        commandBuffer: MTLCommandBuffer,
        renderPassDescriptor: MTLRenderPassDescriptor,
        scene: NextGenerationRenderingSystem.Scene
    ) -> Bool {
        
        guard let renderEncoder = commandBuffer.makeRenderCommandEncoder(descriptor: renderPassDescriptor) else {
            return false
        }
        
        renderEncoder.label = "Traditional Renderer"
        
        // Simulate traditional rendering
        // In a real implementation, this would:
        // 1. Set up render pipeline states
        // 2. Bind vertex/index buffers
        // 3. Set uniforms and textures
        // 4. Issue draw calls
        
        renderEncoder.endEncoding()
        
        return true
    }
}

extension MeshShaderRenderer: NextGenerationRenderingSystem.Renderer {
    func render(
        commandBuffer: MTLCommandBuffer,
        renderPassDescriptor: MTLRenderPassDescriptor,
        scene: NextGenerationRenderingSystem.Scene
    ) -> Bool {
        
        // Use existing mesh shader rendering
        renderWithMeshShaders(
            commandBuffer: commandBuffer,
            renderPassDescriptor: renderPassDescriptor,
            objectCount: scene.objects.count
        )
        
        return true
    }
}
```

## Best Practices and Future Considerations

### Metal 3 Best Practices

1. **Feature Detection**: Always check for feature availability before using advanced features
2. **Graceful Degradation**: Implement fallback strategies for older devices
3. **MetalFX Integration**: Use temporal upscaling for quality, spatial for performance
4. **Cross-Platform Optimization**: Tailor settings for each device class
5. **Future-Proofing**: Design architectures that can adopt new features easily

### Common Pitfalls to Avoid

1. **Assuming Feature Availability**: Always check device capabilities
2. **Ignoring Power Constraints**: Mobile devices have thermal and battery limitations
3. **Over-Engineering**: Don't use advanced features where simpler approaches suffice
4. **Neglecting Compatibility Testing**: Test on the full range of target devices
5. **Performance Regression**: New features can impact older optimizations

## Conclusion

Metal 3 and cross-platform development represent the future of high-performance graphics on Apple platforms. This lesson explored cutting-edge features like mesh shaders and MetalFX while providing strategies for maintaining compatibility across diverse Apple devices.

Key takeaways:
- Metal 3 introduces revolutionary features that enable new levels of visual quality
- MetalFX provides professional-grade upscaling for improved performance
- Cross-platform strategies require careful consideration of each device's capabilities
- Future-proofing involves building flexible architectures that can adopt new features
- Performance optimization must balance quality with device constraints

The next-generation rendering system demonstrates how to integrate these concepts into a production-ready architecture. Tomorrow, we'll explore advanced shader techniques that leverage these platform capabilities to create sophisticated visual effects.