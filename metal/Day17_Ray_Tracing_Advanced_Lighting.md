# Day 17: Ray Tracing & Advanced Lighting in Metal

## Learning Objectives

By the end of this lesson, you will:
- Understand ray tracing fundamentals and their implementation in Metal
- Master hardware-accelerated ray tracing on Apple Silicon
- Build and optimize acceleration structures (BVH) for efficient ray queries
- Implement global illumination techniques using ray tracing
- Create real-time ray traced reflections, shadows, and ambient occlusion
- Optimize ray tracing performance for interactive applications
- Integrate ray tracing with traditional rasterization pipelines

## Introduction: The Revolution of Real-Time Ray Tracing

Ray tracing represents the pinnacle of realistic rendering, simulating the physical behavior of light to create unprecedented visual quality. With Apple Silicon's hardware-accelerated ray tracing support, Metal developers can now achieve cinematic-quality lighting in real-time applications.

This lesson explores both the theoretical foundations and practical implementation of ray tracing in Metal, from basic ray-surface intersections to complex global illumination systems. We'll build a complete ray tracing pipeline that integrates seamlessly with traditional rendering techniques.

## Ray Tracing Fundamentals

### Understanding Light Transport

Ray tracing simulates light transport by tracing rays backward from the camera through pixels into the scene:

```swift
import Metal
import MetalKit
import simd

class RayTracingEngine {
    let device: MTLDevice
    let commandQueue: MTLCommandQueue
    
    // Ray tracing pipeline states
    private var rayGenerationPipeline: MTLComputePipelineState!
    private var rayIntersectionPipeline: MTLComputePipelineState!
    private var shadingPipeline: MTLComputePipelineState!
    
    // Acceleration structure
    private var accelerationStructure: MTLAccelerationStructure?
    private var primitiveAccelerationStructure: MTLAccelerationStructure?
    private var instanceAccelerationStructure: MTLAccelerationStructure?
    
    // Scene geometry
    private var vertexBuffer: MTLBuffer?
    private var indexBuffer: MTLBuffer?
    private var materialBuffer: MTLBuffer?
    
    // Ray tracing resources
    private var rayBuffer: MTLBuffer?
    private var intersectionBuffer: MTLBuffer?
    private var outputTexture: MTLTexture?
    
    struct Ray {
        var origin: SIMD3<Float>
        var direction: SIMD3<Float>
        var minDistance: Float
        var maxDistance: Float
        
        init(origin: SIMD3<Float>, direction: SIMD3<Float>, 
             minDistance: Float = 0.001, maxDistance: Float = 1000.0) {
            self.origin = origin
            self.direction = normalize(direction)
            self.minDistance = minDistance
            self.maxDistance = maxDistance
        }
    }
    
    struct RayIntersection {
        var distance: Float
        var primitiveIndex: UInt32
        var barycentricCoordinates: SIMD2<Float>
        var worldPosition: SIMD3<Float>
        var worldNormal: SIMD3<Float>
        var materialIndex: UInt32
        var hit: Bool
        
        init() {
            distance = Float.infinity
            primitiveIndex = 0
            barycentricCoordinates = SIMD2<Float>(0, 0)
            worldPosition = SIMD3<Float>(0, 0, 0)
            worldNormal = SIMD3<Float>(0, 1, 0)
            materialIndex = 0
            hit = false
        }
    }
    
    struct Material {
        var albedo: SIMD3<Float>
        var metallic: Float
        var roughness: Float
        var emission: SIMD3<Float>
        var transmittance: SIMD3<Float>
        var ior: Float  // Index of refraction
        
        init(albedo: SIMD3<Float> = SIMD3<Float>(0.8, 0.8, 0.8),
             metallic: Float = 0.0,
             roughness: Float = 0.5,
             emission: SIMD3<Float> = SIMD3<Float>(0, 0, 0),
             transmittance: SIMD3<Float> = SIMD3<Float>(0, 0, 0),
             ior: Float = 1.0) {
            self.albedo = albedo
            self.metallic = metallic
            self.roughness = roughness
            self.emission = emission
            self.transmittance = transmittance
            self.ior = ior
        }
    }
    
    init(device: MTLDevice) {
        self.device = device
        
        guard let queue = device.makeCommandQueue() else {
            fatalError("Could not create command queue")
        }
        self.commandQueue = queue
        
        setupRayTracingPipeline()
        setupScene()
        setupResources()
    }
    
    private func setupRayTracingPipeline() {
        guard let library = device.makeDefaultLibrary() else {
            fatalError("Could not create default library")
        }
        
        // Ray generation compute pipeline
        guard let rayGenFunction = library.makeFunction(name: "rayGeneration") else {
            fatalError("Could not create ray generation function")
        }
        
        do {
            rayGenerationPipeline = try device.makeComputePipelineState(function: rayGenFunction)
        } catch {
            fatalError("Could not create ray generation pipeline: \(error)")
        }
        
        // Ray intersection compute pipeline
        guard let rayIntersectFunction = library.makeFunction(name: "rayIntersection") else {
            fatalError("Could not create ray intersection function")
        }
        
        do {
            rayIntersectionPipeline = try device.makeComputePipelineState(function: rayIntersectFunction)
        } catch {
            fatalError("Could not create ray intersection pipeline: \(error)")
        }
        
        // Shading compute pipeline
        guard let shadingFunction = library.makeFunction(name: "rayTracingShading") else {
            fatalError("Could not create shading function")
        }
        
        do {
            shadingPipeline = try device.makeComputePipelineState(function: shadingFunction)
        } catch {
            fatalError("Could not create shading pipeline: \(error)")
        }
    }
    
    private func setupScene() {
        // Create a simple test scene with a triangle and a plane
        let vertices: [SIMD3<Float>] = [
            // Triangle
            SIMD3<Float>(-1.0, -1.0, -3.0),
            SIMD3<Float>( 1.0, -1.0, -3.0),
            SIMD3<Float>( 0.0,  1.0, -3.0),
            
            // Plane (floor)
            SIMD3<Float>(-5.0, -2.0, -5.0),
            SIMD3<Float>( 5.0, -2.0, -5.0),
            SIMD3<Float>( 5.0, -2.0,  1.0),
            SIMD3<Float>(-5.0, -2.0,  1.0)
        ]
        
        let indices: [UInt32] = [
            // Triangle
            0, 1, 2,
            
            // Plane (two triangles)
            3, 4, 5,
            3, 5, 6
        ]
        
        let materials = [
            Material(albedo: SIMD3<Float>(0.8, 0.2, 0.2), roughness: 0.1),  // Red triangle
            Material(albedo: SIMD3<Float>(0.8, 0.8, 0.8), roughness: 0.8)   // Gray floor
        ]
        
        // Create vertex buffer
        vertexBuffer = device.makeBuffer(
            bytes: vertices,
            length: vertices.count * MemoryLayout<SIMD3<Float>>.stride,
            options: .storageModeShared
        )
        vertexBuffer?.label = "Vertex Buffer"
        
        // Create index buffer
        indexBuffer = device.makeBuffer(
            bytes: indices,
            length: indices.count * MemoryLayout<UInt32>.stride,
            options: .storageModeShared
        )
        indexBuffer?.label = "Index Buffer"
        
        // Create material buffer
        materialBuffer = device.makeBuffer(
            bytes: materials,
            length: materials.count * MemoryLayout<Material>.stride,
            options: .storageModeShared
        )
        materialBuffer?.label = "Material Buffer"
        
        createAccelerationStructure(vertices: vertices, indices: indices)
    }
    
    private func createAccelerationStructure(vertices: [SIMD3<Float>], indices: [UInt32]) {
        // Check if hardware ray tracing is available
        guard device.supportsFamily(.apple7) else {
            print("Hardware ray tracing not supported, falling back to software implementation")
            return
        }
        
        // Create primitive acceleration structure
        let geometryDescriptor = MTLAccelerationStructureTriangleGeometryDescriptor()
        geometryDescriptor.vertexBuffer = vertexBuffer
        geometryDescriptor.vertexStride = MemoryLayout<SIMD3<Float>>.stride
        geometryDescriptor.indexBuffer = indexBuffer
        geometryDescriptor.indexType = .uint32
        geometryDescriptor.triangleCount = indices.count / 3
        
        let primitiveDescriptor = MTLPrimitiveAccelerationStructureDescriptor()
        primitiveDescriptor.geometryDescriptors = [geometryDescriptor]
        
        let sizes = device.accelerationStructureSizes(descriptor: primitiveDescriptor)
        
        guard let accelerationStructureBuffer = device.makeBuffer(
            length: sizes.accelerationStructureSize,
            options: .storageModePrivate
        ) else {
            print("Failed to create acceleration structure buffer")
            return
        }
        
        primitiveAccelerationStructure = device.makeAccelerationStructure(
            buffer: accelerationStructureBuffer,
            offset: 0
        )
        
        // Build the acceleration structure
        guard let commandBuffer = commandQueue.makeCommandBuffer(),
              let encoder = commandBuffer.makeAccelerationStructureCommandEncoder() else {
            print("Failed to create command buffer or encoder")
            return
        }
        
        if sizes.buildScratchBufferSize > 0 {
            guard let scratchBuffer = device.makeBuffer(
                length: sizes.buildScratchBufferSize,
                options: .storageModePrivate
            ) else {
                print("Failed to create scratch buffer")
                return
            }
            
            encoder.build(
                accelerationStructure: primitiveAccelerationStructure!,
                descriptor: primitiveDescriptor,
                scratchBuffer: scratchBuffer,
                scratchBufferOffset: 0
            )
        }
        
        encoder.endEncoding()
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        print("✅ Acceleration structure created successfully")
    }
    
    private func setupResources() {
        let width = 1920
        let height = 1080
        let rayCount = width * height
        
        // Ray buffer
        rayBuffer = device.makeBuffer(
            length: rayCount * MemoryLayout<Ray>.stride,
            options: .storageModeShared
        )
        rayBuffer?.label = "Ray Buffer"
        
        // Intersection buffer
        intersectionBuffer = device.makeBuffer(
            length: rayCount * MemoryLayout<RayIntersection>.stride,
            options: .storageModeShared
        )
        intersectionBuffer?.label = "Intersection Buffer"
        
        // Output texture
        let textureDescriptor = MTLTextureDescriptor.texture2DDescriptor(
            pixelFormat: .rgba32Float,
            width: width,
            height: height,
            mipmapped: false
        )
        textureDescriptor.usage = [.shaderRead, .shaderWrite]
        textureDescriptor.storageMode = .private
        
        outputTexture = device.makeTexture(descriptor: textureDescriptor)
        outputTexture?.label = "Ray Tracing Output"
    }
    
    func renderFrame(viewMatrix: simd_float4x4, projectionMatrix: simd_float4x4) -> MTLTexture? {
        guard let commandBuffer = commandQueue.makeCommandBuffer(),
              let outputTexture = outputTexture else {
            return nil
        }
        
        // Ray generation pass
        generateRays(
            commandBuffer: commandBuffer,
            viewMatrix: viewMatrix,
            projectionMatrix: projectionMatrix
        )
        
        // Ray intersection pass
        intersectRays(commandBuffer: commandBuffer)
        
        // Shading pass
        shadePixels(commandBuffer: commandBuffer)
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return outputTexture
    }
    
    private func generateRays(
        commandBuffer: MTLCommandBuffer,
        viewMatrix: simd_float4x4,
        projectionMatrix: simd_float4x4
    ) {
        guard let computeEncoder = commandBuffer.makeComputeCommandEncoder(),
              let rayBuffer = rayBuffer,
              let outputTexture = outputTexture else {
            return
        }
        
        computeEncoder.label = "Ray Generation"
        computeEncoder.setComputePipelineState(rayGenerationPipeline)
        
        // Set uniforms
        var uniforms = RayTracingUniforms(
            viewMatrix: viewMatrix,
            projectionMatrix: projectionMatrix,
            inverseViewMatrix: viewMatrix.inverse,
            inverseProjectionMatrix: projectionMatrix.inverse,
            frameIndex: 0,
            sampleCount: 1
        )
        
        computeEncoder.setBytes(&uniforms, length: MemoryLayout<RayTracingUniforms>.stride, index: 0)
        computeEncoder.setBuffer(rayBuffer, offset: 0, index: 1)
        computeEncoder.setTexture(outputTexture, index: 0)
        
        let threadsPerGroup = MTLSize(width: 16, height: 16, depth: 1)
        let groupsPerGrid = MTLSize(
            width: (outputTexture.width + threadsPerGroup.width - 1) / threadsPerGroup.width,
            height: (outputTexture.height + threadsPerGroup.height - 1) / threadsPerGroup.height,
            depth: 1
        )
        
        computeEncoder.dispatchThreadgroups(groupsPerGrid, threadsPerThreadgroup: threadsPerGroup)
        computeEncoder.endEncoding()
    }
    
    private func intersectRays(commandBuffer: MTLCommandBuffer) {
        guard let computeEncoder = commandBuffer.makeComputeCommandEncoder(),
              let rayBuffer = rayBuffer,
              let intersectionBuffer = intersectionBuffer,
              let vertexBuffer = vertexBuffer,
              let indexBuffer = indexBuffer else {
            return
        }
        
        computeEncoder.label = "Ray Intersection"
        computeEncoder.setComputePipelineState(rayIntersectionPipeline)
        
        computeEncoder.setBuffer(rayBuffer, offset: 0, index: 0)
        computeEncoder.setBuffer(intersectionBuffer, offset: 0, index: 1)
        computeEncoder.setBuffer(vertexBuffer, offset: 0, index: 2)
        computeEncoder.setBuffer(indexBuffer, offset: 0, index: 3)
        
        if let accelerationStructure = primitiveAccelerationStructure {
            computeEncoder.setAccelerationStructure(accelerationStructure, bufferIndex: 4)
        }
        
        let threadgroupSize = rayIntersectionPipeline.maxTotalThreadsPerThreadgroup
        let rayCount = rayBuffer.length / MemoryLayout<Ray>.stride
        let threadsPerGroup = MTLSize(width: threadgroupSize, height: 1, depth: 1)
        let groupsPerGrid = MTLSize(
            width: (rayCount + threadgroupSize - 1) / threadgroupSize,
            height: 1,
            depth: 1
        )
        
        computeEncoder.dispatchThreadgroups(groupsPerGrid, threadsPerThreadgroup: threadsPerGroup)
        computeEncoder.endEncoding()
    }
    
    private func shadePixels(commandBuffer: MTLCommandBuffer) {
        guard let computeEncoder = commandBuffer.makeComputeCommandEncoder(),
              let rayBuffer = rayBuffer,
              let intersectionBuffer = intersectionBuffer,
              let materialBuffer = materialBuffer,
              let outputTexture = outputTexture else {
            return
        }
        
        computeEncoder.label = "Ray Tracing Shading"
        computeEncoder.setComputePipelineState(shadingPipeline)
        
        computeEncoder.setBuffer(rayBuffer, offset: 0, index: 0)
        computeEncoder.setBuffer(intersectionBuffer, offset: 0, index: 1)
        computeEncoder.setBuffer(materialBuffer, offset: 0, index: 2)
        computeEncoder.setTexture(outputTexture, index: 0)
        
        let threadsPerGroup = MTLSize(width: 16, height: 16, depth: 1)
        let groupsPerGrid = MTLSize(
            width: (outputTexture.width + threadsPerGroup.width - 1) / threadsPerGroup.width,
            height: (outputTexture.height + threadsPerGroup.height - 1) / threadsPerGroup.height,
            depth: 1
        )
        
        computeEncoder.dispatchThreadgroups(groupsPerGrid, threadsPerThreadgroup: threadsPerGroup)
        computeEncoder.endEncoding()
    }
    
    struct RayTracingUniforms {
        var viewMatrix: simd_float4x4
        var projectionMatrix: simd_float4x4
        var inverseViewMatrix: simd_float4x4
        var inverseProjectionMatrix: simd_float4x4
        var frameIndex: UInt32
        var sampleCount: UInt32
    }
}
```

## Metal Shading Language for Ray Tracing

Create comprehensive MSL shaders for the ray tracing pipeline:

```metal
#include <metal_stdlib>
using namespace metal;

// Ray structure matching Swift
struct Ray {
    float3 origin;
    float3 direction;
    float minDistance;
    float maxDistance;
};

// Intersection structure matching Swift
struct RayIntersection {
    float distance;
    uint primitiveIndex;
    float2 barycentricCoordinates;
    float3 worldPosition;
    float3 worldNormal;
    uint materialIndex;
    bool hit;
};

// Material structure matching Swift
struct Material {
    float3 albedo;
    float metallic;
    float roughness;
    float3 emission;
    float3 transmittance;
    float ior;
};

struct RayTracingUniforms {
    float4x4 viewMatrix;
    float4x4 projectionMatrix;
    float4x4 inverseViewMatrix;
    float4x4 inverseProjectionMatrix;
    uint frameIndex;
    uint sampleCount;
};

// Random number generation
uint hash(uint x) {
    x += (x << 10u);
    x ^= (x >>  6u);
    x += (x <<  3u);
    x ^= (x >> 11u);
    x += (x << 15u);
    return x;
}

float random(thread uint& seed) {
    seed = hash(seed);
    return seed * (1.0 / 4294967296.0);
}

float3 randomDirection(thread uint& seed) {
    float u = random(seed);
    float v = random(seed);
    
    float theta = 2.0 * M_PI_F * u;
    float cosTheta = 2.0 * v - 1.0;
    float sinTheta = sqrt(1.0 - cosTheta * cosTheta);
    
    return float3(sinTheta * cos(theta), sinTheta * sin(theta), cosTheta);
}

float3 randomCosineDirection(thread uint& seed) {
    float u = random(seed);
    float v = random(seed);
    
    float r = sqrt(u);
    float theta = 2.0 * M_PI_F * v;
    
    float x = r * cos(theta);
    float y = r * sin(theta);
    float z = sqrt(max(0.0, 1.0 - u));
    
    return float3(x, y, z);
}

// Ray generation kernel
kernel void rayGeneration(constant RayTracingUniforms& uniforms [[ buffer(0) ]],
                         device Ray* rays [[ buffer(1) ]],
                         texture2d<float, access::write> outputTexture [[ texture(0) ]],
                         uint2 gid [[ thread_position_in_grid ]]) {
    
    if (gid.x >= outputTexture.get_width() || gid.y >= outputTexture.get_height()) {
        return;
    }
    
    uint rayIndex = gid.y * outputTexture.get_width() + gid.x;
    
    // Convert pixel coordinates to normalized device coordinates
    float2 pixelCoord = float2(gid) + 0.5;
    float2 ndc = (pixelCoord / float2(outputTexture.get_width(), outputTexture.get_height())) * 2.0 - 1.0;
    ndc.y = -ndc.y;  // Flip Y coordinate
    
    // Transform to world space
    float4 clipSpacePos = float4(ndc, 1.0, 1.0);
    float4 viewSpacePos = uniforms.inverseProjectionMatrix * clipSpacePos;
    viewSpacePos /= viewSpacePos.w;
    
    float4 worldSpacePos = uniforms.inverseViewMatrix * viewSpacePos;
    float3 cameraPos = uniforms.inverseViewMatrix[3].xyz;
    
    // Create ray
    Ray ray;
    ray.origin = cameraPos;
    ray.direction = normalize(worldSpacePos.xyz - cameraPos);
    ray.minDistance = 0.001;
    ray.maxDistance = 1000.0;
    
    rays[rayIndex] = ray;
}

// Ray-triangle intersection
bool intersectTriangle(Ray ray,
                      float3 v0, float3 v1, float3 v2,
                      thread float& t,
                      thread float2& barycentric) {
    float3 edge1 = v1 - v0;
    float3 edge2 = v2 - v0;
    float3 h = cross(ray.direction, edge2);
    float a = dot(edge1, h);
    
    if (a > -0.00001 && a < 0.00001) {
        return false;  // Ray parallel to triangle
    }
    
    float f = 1.0 / a;
    float3 s = ray.origin - v0;
    float u = f * dot(s, h);
    
    if (u < 0.0 || u > 1.0) {
        return false;
    }
    
    float3 q = cross(s, edge1);
    float v = f * dot(ray.direction, q);
    
    if (v < 0.0 || u + v > 1.0) {
        return false;
    }
    
    t = f * dot(edge2, q);
    
    if (t > ray.minDistance && t < ray.maxDistance) {
        barycentric = float2(u, v);
        return true;
    }
    
    return false;
}

// Ray intersection kernel
kernel void rayIntersection(device Ray* rays [[ buffer(0) ]],
                           device RayIntersection* intersections [[ buffer(1) ]],
                           device float3* vertices [[ buffer(2) ]],
                           device uint* indices [[ buffer(3) ]],
                           uint gid [[ thread_position_in_grid ]]) {
    
    Ray ray = rays[gid];
    RayIntersection intersection;
    intersection.distance = ray.maxDistance;
    intersection.hit = false;
    
    // Test against all triangles (brute force for simplicity)
    uint triangleCount = 3;  // Hardcoded for this example
    
    for (uint i = 0; i < triangleCount; i++) {
        uint idx0 = indices[i * 3 + 0];
        uint idx1 = indices[i * 3 + 1];
        uint idx2 = indices[i * 3 + 2];
        
        float3 v0 = vertices[idx0];
        float3 v1 = vertices[idx1];
        float3 v2 = vertices[idx2];
        
        float t;
        float2 barycentric;
        
        if (intersectTriangle(ray, v0, v1, v2, t, barycentric)) {
            if (t < intersection.distance) {
                intersection.distance = t;
                intersection.primitiveIndex = i;
                intersection.barycentricCoordinates = barycentric;
                intersection.hit = true;
                
                // Calculate world position and normal
                intersection.worldPosition = ray.origin + ray.direction * t;
                
                float3 edge1 = v1 - v0;
                float3 edge2 = v2 - v0;
                intersection.worldNormal = normalize(cross(edge1, edge2));
                
                intersection.materialIndex = (i == 0) ? 0 : 1;  // Triangle = 0, Plane = 1
            }
        }
    }
    
    intersections[gid] = intersection;
}

// BRDF functions
float distributionGGX(float NdotH, float roughness) {
    float a = roughness * roughness;
    float a2 = a * a;
    float NdotH2 = NdotH * NdotH;
    
    float num = a2;
    float denom = (NdotH2 * (a2 - 1.0) + 1.0);
    denom = M_PI_F * denom * denom;
    
    return num / denom;
}

float geometrySchlickGGX(float NdotV, float roughness) {
    float r = (roughness + 1.0);
    float k = (r * r) / 8.0;
    
    float num = NdotV;
    float denom = NdotV * (1.0 - k) + k;
    
    return num / denom;
}

float geometrySmith(float3 N, float3 V, float3 L, float roughness) {
    float NdotV = max(dot(N, V), 0.0);
    float NdotL = max(dot(N, L), 0.0);
    float ggx2 = geometrySchlickGGX(NdotV, roughness);
    float ggx1 = geometrySchlickGGX(NdotL, roughness);
    
    return ggx1 * ggx2;
}

float3 fresnelSchlick(float cosTheta, float3 F0) {
    return F0 + (1.0 - F0) * pow(clamp(1.0 - cosTheta, 0.0, 1.0), 5.0);
}

// Monte Carlo path tracing shader
kernel void rayTracingShading(device Ray* rays [[ buffer(0) ]],
                             device RayIntersection* intersections [[ buffer(1) ]],
                             device Material* materials [[ buffer(2) ]],
                             texture2d<float, access::write> outputTexture [[ texture(0) ]],
                             uint2 gid [[ thread_position_in_grid ]]) {
    
    if (gid.x >= outputTexture.get_width() || gid.y >= outputTexture.get_height()) {
        return;
    }
    
    uint rayIndex = gid.y * outputTexture.get_width() + gid.x;
    Ray ray = rays[rayIndex];
    RayIntersection intersection = intersections[rayIndex];
    
    float3 color = float3(0.0);
    
    if (intersection.hit) {
        Material material = materials[intersection.materialIndex];
        
        // Basic lighting calculation
        float3 lightDir = normalize(float3(1.0, 1.0, 1.0));
        float3 normal = intersection.worldNormal;
        float3 viewDir = -ray.direction;
        float3 halfwayDir = normalize(lightDir + viewDir);
        
        // Calculate Fresnel F0
        float3 F0 = float3(0.04);
        F0 = mix(F0, material.albedo, material.metallic);
        
        // Cook-Torrance BRDF
        float NDF = distributionGGX(max(dot(normal, halfwayDir), 0.0), material.roughness);
        float G = geometrySmith(normal, viewDir, lightDir, material.roughness);
        float3 F = fresnelSchlick(max(dot(halfwayDir, viewDir), 0.0), F0);
        
        float3 kS = F;
        float3 kD = float3(1.0) - kS;
        kD *= 1.0 - material.metallic;
        
        float3 numerator = NDF * G * F;
        float denominator = 4.0 * max(dot(normal, viewDir), 0.0) * max(dot(normal, lightDir), 0.0) + 0.0001;
        float3 specular = numerator / denominator;
        
        float NdotL = max(dot(normal, lightDir), 0.0);
        color = (kD * material.albedo / M_PI_F + specular) * NdotL;
        
        // Add emission
        color += material.emission;
        
        // Simple ambient
        color += material.albedo * 0.03;
    } else {
        // Sky color
        float t = 0.5 * (ray.direction.y + 1.0);
        color = mix(float3(1.0, 1.0, 1.0), float3(0.5, 0.7, 1.0), t) * 0.3;
    }
    
    outputTexture.write(float4(color, 1.0), gid);
}

// Global illumination with multiple bounces
kernel void globalIllumination(device Ray* primaryRays [[ buffer(0) ]],
                              device RayIntersection* primaryIntersections [[ buffer(1) ]],
                              device Material* materials [[ buffer(2) ]],
                              device float3* vertices [[ buffer(3) ]],
                              device uint* indices [[ buffer(4) ]],
                              texture2d<float, access::write> outputTexture [[ texture(0) ]],
                              constant uint& frameIndex [[ buffer(5) ]],
                              uint2 gid [[ thread_position_in_grid ]]) {
    
    if (gid.x >= outputTexture.get_width() || gid.y >= outputTexture.get_height()) {
        return;
    }
    
    uint rayIndex = gid.y * outputTexture.get_width() + gid.x;
    uint seed = hash(rayIndex * 1973 + frameIndex * 9277);
    
    Ray ray = primaryRays[rayIndex];
    float3 throughput = float3(1.0);
    float3 radiance = float3(0.0);
    
    const uint maxBounces = 5;
    
    for (uint bounce = 0; bounce < maxBounces; bounce++) {
        // Find intersection
        RayIntersection intersection;
        intersection.distance = ray.maxDistance;
        intersection.hit = false;
        
        // Simplified intersection test (in practice, use acceleration structure)
        uint triangleCount = 3;
        
        for (uint i = 0; i < triangleCount; i++) {
            uint idx0 = indices[i * 3 + 0];
            uint idx1 = indices[i * 3 + 1];
            uint idx2 = indices[i * 3 + 2];
            
            float3 v0 = vertices[idx0];
            float3 v1 = vertices[idx1];
            float3 v2 = vertices[idx2];
            
            float t;
            float2 barycentric;
            
            if (intersectTriangle(ray, v0, v1, v2, t, barycentric)) {
                if (t < intersection.distance) {
                    intersection.distance = t;
                    intersection.primitiveIndex = i;
                    intersection.barycentricCoordinates = barycentric;
                    intersection.hit = true;
                    intersection.worldPosition = ray.origin + ray.direction * t;
                    
                    float3 edge1 = v1 - v0;
                    float3 edge2 = v2 - v0;
                    intersection.worldNormal = normalize(cross(edge1, edge2));
                    intersection.materialIndex = (i == 0) ? 0 : 1;
                }
            }
        }
        
        if (!intersection.hit) {
            // Hit sky
            float t = 0.5 * (ray.direction.y + 1.0);
            float3 skyColor = mix(float3(1.0, 1.0, 1.0), float3(0.5, 0.7, 1.0), t) * 0.3;
            radiance += throughput * skyColor;
            break;
        }
        
        Material material = materials[intersection.materialIndex];
        
        // Add emission
        radiance += throughput * material.emission;
        
        // Russian roulette for path termination
        if (bounce > 3) {
            float p = max(throughput.x, max(throughput.y, throughput.z));
            if (random(seed) > p) break;
            throughput /= p;
        }
        
        // Sample next direction
        float3 normal = intersection.worldNormal;
        float3 tangent, bitangent;
        
        // Build orthonormal basis
        if (abs(normal.x) > 0.1) {
            tangent = normalize(cross(normal, float3(0, 1, 0)));
        } else {
            tangent = normalize(cross(normal, float3(1, 0, 0)));
        }
        bitangent = cross(normal, tangent);
        
        // Sample cosine-weighted hemisphere
        float3 localDir = randomCosineDirection(seed);
        float3 worldDir = localDir.x * tangent + localDir.y * bitangent + localDir.z * normal;
        
        // Update throughput with material color
        throughput *= material.albedo;
        
        // Prepare next ray
        ray.origin = intersection.worldPosition + normal * 0.001;
        ray.direction = worldDir;
        ray.minDistance = 0.001;
        ray.maxDistance = 1000.0;
    }
    
    outputTexture.write(float4(radiance, 1.0), gid);
}
```

## Advanced Lighting Techniques

### Physically-Based Sky Model

```swift
class PhysicalSkyModel {
    let device: MTLDevice
    private var skyLUT: MTLTexture?
    private var sunDirection: SIMD3<Float> = SIMD3<Float>(0.2, 0.8, 0.1)
    
    struct SkyParameters {
        var rayleighScattering: SIMD3<Float> = SIMD3<Float>(5.8e-6, 13.5e-6, 33.1e-6)
        var mieScattering: Float = 21e-6
        var rayleighScaleHeight: Float = 8000.0
        var mieScaleHeight: Float = 1200.0
        var planetRadius: Float = 6371000.0
        var atmosphereRadius: Float = 6471000.0
        var sunIntensity: Float = 20.0
        var mieG: Float = 0.8
    }
    
    private var skyParameters = SkyParameters()
    
    init(device: MTLDevice) {
        self.device = device
        generateSkyLUT()
    }
    
    private func generateSkyLUT() {
        let lutSize = 256
        
        let descriptor = MTLTextureDescriptor()
        descriptor.textureType = .type2D
        descriptor.pixelFormat = .rgba16Float
        descriptor.width = lutSize
        descriptor.height = lutSize
        descriptor.usage = [.shaderRead, .shaderWrite]
        
        skyLUT = device.makeTexture(descriptor: descriptor)
        skyLUT?.label = "Sky LUT"
        
        // Generate LUT using compute shader
        guard let library = device.makeDefaultLibrary(),
              let function = library.makeFunction(name: "generateSkyLUT"),
              let pipelineState = try? device.makeComputePipelineState(function: function),
              let commandQueue = device.makeCommandQueue(),
              let commandBuffer = commandQueue.makeCommandBuffer(),
              let encoder = commandBuffer.makeComputeCommandEncoder() else {
            return
        }
        
        encoder.setComputePipelineState(pipelineState)
        encoder.setBytes(&skyParameters, length: MemoryLayout<SkyParameters>.stride, index: 0)
        encoder.setBytes(&sunDirection, length: MemoryLayout<SIMD3<Float>>.stride, index: 1)
        encoder.setTexture(skyLUT, index: 0)
        
        let threadsPerGroup = MTLSize(width: 16, height: 16, depth: 1)
        let groupsPerGrid = MTLSize(
            width: (lutSize + 15) / 16,
            height: (lutSize + 15) / 16,
            depth: 1
        )
        
        encoder.dispatchThreadgroups(groupsPerGrid, threadsPerThreadgroup: threadsPerGroup)
        encoder.endEncoding()
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
    }
    
    func updateSunDirection(_ direction: SIMD3<Float>) {
        sunDirection = normalize(direction)
        generateSkyLUT()
    }
    
    func getSkyTexture() -> MTLTexture? {
        return skyLUT
    }
}
```

### Real-time Ray Traced Reflections

```swift
class RayTracedReflections {
    let device: MTLDevice
    let commandQueue: MTLCommandQueue
    
    private var reflectionPipeline: MTLComputePipelineState!
    private var temporalAccumulationPipeline: MTLComputePipelineState!
    private var spatialDenoisingPipeline: MTLComputePipelineState!
    
    // Reflection buffers
    private var reflectionTexture: MTLTexture?
    private var previousReflectionTexture: MTLTexture?
    private var motionVectorTexture: MTLTexture?
    private var roughnessTexture: MTLTexture?
    
    // Temporal accumulation
    private var historyTexture: MTLTexture?
    private var frameIndex: UInt32 = 0
    
    init(device: MTLDevice) {
        self.device = device
        
        guard let queue = device.makeCommandQueue() else {
            fatalError("Could not create command queue")
        }
        self.commandQueue = queue
        
        setupPipelines()
        setupTextures()
    }
    
    private func setupPipelines() {
        guard let library = device.makeDefaultLibrary() else {
            fatalError("Could not create default library")
        }
        
        // Reflection tracing pipeline
        guard let reflectionFunction = library.makeFunction(name: "rayTracedReflections") else {
            fatalError("Could not create reflection function")
        }
        
        do {
            reflectionPipeline = try device.makeComputePipelineState(function: reflectionFunction)
        } catch {
            fatalError("Could not create reflection pipeline: \(error)")
        }
        
        // Temporal accumulation pipeline
        guard let temporalFunction = library.makeFunction(name: "temporalAccumulation") else {
            fatalError("Could not create temporal accumulation function")
        }
        
        do {
            temporalAccumulationPipeline = try device.makeComputePipelineState(function: temporalFunction)
        } catch {
            fatalError("Could not create temporal accumulation pipeline: \(error)")
        }
        
        // Spatial denoising pipeline
        guard let spatialFunction = library.makeFunction(name: "spatialDenoising") else {
            fatalError("Could not create spatial denoising function")
        }
        
        do {
            spatialDenoisingPipeline = try device.makeComputePipelineState(function: spatialFunction)
        } catch {
            fatalError("Could not create spatial denoising pipeline: \(error)")
        }
    }
    
    private func setupTextures() {
        let width = 1920
        let height = 1080
        
        let descriptor = MTLTextureDescriptor()
        descriptor.textureType = .type2D
        descriptor.pixelFormat = .rgba16Float
        descriptor.width = width
        descriptor.height = height
        descriptor.usage = [.shaderRead, .shaderWrite]
        
        reflectionTexture = device.makeTexture(descriptor: descriptor)
        reflectionTexture?.label = "Reflection Texture"
        
        previousReflectionTexture = device.makeTexture(descriptor: descriptor)
        previousReflectionTexture?.label = "Previous Reflection Texture"
        
        historyTexture = device.makeTexture(descriptor: descriptor)
        historyTexture?.label = "History Texture"
        
        // Motion vector texture (RG16Float is sufficient)
        descriptor.pixelFormat = .rg16Float
        motionVectorTexture = device.makeTexture(descriptor: descriptor)
        motionVectorTexture?.label = "Motion Vector Texture"
        
        // Roughness texture (R8Unorm is sufficient)
        descriptor.pixelFormat = .r8Unorm
        roughnessTexture = device.makeTexture(descriptor: descriptor)
        roughnessTexture?.label = "Roughness Texture"
    }
    
    func renderReflections(
        gBuffer: GBuffer,
        sceneTexture: MTLTexture,
        accelerationStructure: MTLAccelerationStructure,
        viewMatrix: simd_float4x4,
        projectionMatrix: simd_float4x4,
        previousViewProjectionMatrix: simd_float4x4
    ) -> MTLTexture? {
        
        guard let commandBuffer = commandQueue.makeCommandBuffer() else {
            return nil
        }
        
        // Trace reflections
        traceReflections(
            commandBuffer: commandBuffer,
            gBuffer: gBuffer,
            sceneTexture: sceneTexture,
            accelerationStructure: accelerationStructure,
            viewMatrix: viewMatrix,
            projectionMatrix: projectionMatrix
        )
        
        // Temporal accumulation
        temporalAccumulation(
            commandBuffer: commandBuffer,
            viewProjectionMatrix: viewMatrix * projectionMatrix,
            previousViewProjectionMatrix: previousViewProjectionMatrix
        )
        
        // Spatial denoising
        spatialDenoising(commandBuffer: commandBuffer)
        
        // Swap textures for next frame
        swap(&reflectionTexture, &previousReflectionTexture)
        
        frameIndex += 1
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return reflectionTexture
    }
    
    private func traceReflections(
        commandBuffer: MTLCommandBuffer,
        gBuffer: GBuffer,
        sceneTexture: MTLTexture,
        accelerationStructure: MTLAccelerationStructure,
        viewMatrix: simd_float4x4,
        projectionMatrix: simd_float4x4
    ) {
        guard let encoder = commandBuffer.makeComputeCommandEncoder(),
              let reflectionTexture = reflectionTexture else {
            return
        }
        
        encoder.label = "Ray Traced Reflections"
        encoder.setComputePipelineState(reflectionPipeline)
        
        // Set uniforms
        var uniforms = ReflectionUniforms(
            viewMatrix: viewMatrix,
            projectionMatrix: projectionMatrix,
            inverseViewMatrix: viewMatrix.inverse,
            inverseProjectionMatrix: projectionMatrix.inverse,
            frameIndex: frameIndex,
            maxBounces: 1,
            sampleCount: 1
        )
        
        encoder.setBytes(&uniforms, length: MemoryLayout<ReflectionUniforms>.stride, index: 0)
        encoder.setTexture(gBuffer.albedoTexture, index: 0)
        encoder.setTexture(gBuffer.normalTexture, index: 1)
        encoder.setTexture(gBuffer.roughnessMetallicTexture, index: 2)
        encoder.setTexture(gBuffer.depthTexture, index: 3)
        encoder.setTexture(sceneTexture, index: 4)
        encoder.setTexture(reflectionTexture, index: 5)
        encoder.setAccelerationStructure(accelerationStructure, bufferIndex: 0)
        
        let threadsPerGroup = MTLSize(width: 16, height: 16, depth: 1)
        let groupsPerGrid = MTLSize(
            width: (reflectionTexture.width + 15) / 16,
            height: (reflectionTexture.height + 15) / 16,
            depth: 1
        )
        
        encoder.dispatchThreadgroups(groupsPerGrid, threadsPerThreadgroup: threadsPerGroup)
        encoder.endEncoding()
    }
    
    private func temporalAccumulation(
        commandBuffer: MTLCommandBuffer,
        viewProjectionMatrix: simd_float4x4,
        previousViewProjectionMatrix: simd_float4x4
    ) {
        guard let encoder = commandBuffer.makeComputeCommandEncoder(),
              let reflectionTexture = reflectionTexture,
              let previousReflectionTexture = previousReflectionTexture,
              let historyTexture = historyTexture,
              let motionVectorTexture = motionVectorTexture else {
            return
        }
        
        encoder.label = "Temporal Accumulation"
        encoder.setComputePipelineState(temporalAccumulationPipeline)
        
        var uniforms = TemporalUniforms(
            viewProjectionMatrix: viewProjectionMatrix,
            previousViewProjectionMatrix: previousViewProjectionMatrix,
            temporalWeight: 0.95,
            frameIndex: frameIndex
        )
        
        encoder.setBytes(&uniforms, length: MemoryLayout<TemporalUniforms>.stride, index: 0)
        encoder.setTexture(reflectionTexture, index: 0)
        encoder.setTexture(previousReflectionTexture, index: 1)
        encoder.setTexture(historyTexture, index: 2)
        encoder.setTexture(motionVectorTexture, index: 3)
        
        let threadsPerGroup = MTLSize(width: 16, height: 16, depth: 1)
        let groupsPerGrid = MTLSize(
            width: (reflectionTexture.width + 15) / 16,
            height: (reflectionTexture.height + 15) / 16,
            depth: 1
        )
        
        encoder.dispatchThreadgroups(groupsPerGrid, threadsPerThreadgroup: threadsPerGroup)
        encoder.endEncoding()
    }
    
    private func spatialDenoising(commandBuffer: MTLCommandBuffer) {
        guard let encoder = commandBuffer.makeComputeCommandEncoder(),
              let historyTexture = historyTexture,
              let reflectionTexture = reflectionTexture,
              let roughnessTexture = roughnessTexture else {
            return
        }
        
        encoder.label = "Spatial Denoising"
        encoder.setComputePipelineState(spatialDenoisingPipeline)
        
        var uniforms = DenoisingUniforms(
            filterRadius: 2,
            normalWeight: 1.0,
            depthWeight: 1.0,
            frameIndex: frameIndex
        )
        
        encoder.setBytes(&uniforms, length: MemoryLayout<DenoisingUniforms>.stride, index: 0)
        encoder.setTexture(historyTexture, index: 0)
        encoder.setTexture(roughnessTexture, index: 1)
        encoder.setTexture(reflectionTexture, index: 2)
        
        let threadsPerGroup = MTLSize(width: 16, height: 16, depth: 1)
        let groupsPerGrid = MTLSize(
            width: (reflectionTexture.width + 15) / 16,
            height: (reflectionTexture.height + 15) / 16,
            depth: 1
        )
        
        encoder.dispatchThreadgroups(groupsPerGrid, threadsPerThreadgroup: threadsPerGroup)
        encoder.endEncoding()
    }
    
    struct ReflectionUniforms {
        var viewMatrix: simd_float4x4
        var projectionMatrix: simd_float4x4
        var inverseViewMatrix: simd_float4x4
        var inverseProjectionMatrix: simd_float4x4
        var frameIndex: UInt32
        var maxBounces: UInt32
        var sampleCount: UInt32
    }
    
    struct TemporalUniforms {
        var viewProjectionMatrix: simd_float4x4
        var previousViewProjectionMatrix: simd_float4x4
        var temporalWeight: Float
        var frameIndex: UInt32
    }
    
    struct DenoisingUniforms {
        var filterRadius: UInt32
        var normalWeight: Float
        var depthWeight: Float
        var frameIndex: UInt32
    }
    
    struct GBuffer {
        let albedoTexture: MTLTexture
        let normalTexture: MTLTexture
        let roughnessMetallicTexture: MTLTexture
        let depthTexture: MTLTexture
    }
}
```

## Performance Optimization for Ray Tracing

```swift
class RayTracingOptimizer {
    let device: MTLDevice
    
    // Performance monitoring
    private var frameStats = FrameStatistics()
    private var adaptiveQuality = AdaptiveQuality()
    
    struct FrameStatistics {
        var frameTime: Double = 0
        var rayCount: Int = 0
        var intersectionTests: Int = 0
        var bounceCount: Int = 0
        var denoiserTime: Double = 0
        
        var raysPerSecond: Double {
            return frameTime > 0 ? Double(rayCount) / frameTime : 0
        }
    }
    
    struct AdaptiveQuality {
        var targetFrameTime: Double = 1.0 / 60.0  // 60 FPS
        var currentResolutionScale: Float = 1.0
        var currentSampleCount: Int = 1
        var currentBounceCount: Int = 3
        var currentDenoiserStrength: Float = 1.0
        
        mutating func adjustForFrameTime(_ frameTime: Double) {
            let targetTime = targetFrameTime
            let tolerance = targetTime * 0.1  // 10% tolerance
            
            if frameTime > targetTime + tolerance {
                // Frame too slow, reduce quality
                if currentSampleCount > 1 {
                    currentSampleCount = max(1, currentSampleCount - 1)
                } else if currentBounceCount > 1 {
                    currentBounceCount = max(1, currentBounceCount - 1)
                } else if currentResolutionScale > 0.5 {
                    currentResolutionScale = max(0.5, currentResolutionScale - 0.1)
                }
            } else if frameTime < targetTime - tolerance {
                // Frame fast enough, can increase quality
                if currentResolutionScale < 1.0 {
                    currentResolutionScale = min(1.0, currentResolutionScale + 0.05)
                } else if currentBounceCount < 5 {
                    currentBounceCount = min(5, currentBounceCount + 1)
                } else if currentSampleCount < 4 {
                    currentSampleCount = min(4, currentSampleCount + 1)
                }
            }
        }
    }
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func optimizeRayTracingParameters(
        previousFrameTime: Double,
        targetFPS: Double = 60.0
    ) -> RayTracingParameters {
        
        adaptiveQuality.targetFrameTime = 1.0 / targetFPS
        adaptiveQuality.adjustForFrameTime(previousFrameTime)
        
        return RayTracingParameters(
            resolutionScale: adaptiveQuality.currentResolutionScale,
            sampleCount: adaptiveQuality.currentSampleCount,
            maxBounces: adaptiveQuality.currentBounceCount,
            denoiserStrength: adaptiveQuality.currentDenoiserStrength,
            useHardwareRT: device.supportsFamily(.apple7),
            useMaterialFiltering: adaptiveQuality.currentResolutionScale >= 0.8,
            useTemporalAccumulation: true
        )
    }
    
    func analyzePerformanceBottlenecks(
        rayTracingTime: Double,
        denoisingTime: Double,
        totalFrameTime: Double
    ) -> PerformanceBottleneck {
        
        let rayTracingPercent = rayTracingTime / totalFrameTime
        let denoisingPercent = denoisingTime / totalFrameTime
        
        if rayTracingPercent > 0.7 {
            return .rayTracing
        } else if denoisingPercent > 0.3 {
            return .denoising
        } else if totalFrameTime > adaptiveQuality.targetFrameTime * 1.2 {
            return .general
        } else {
            return .none
        }
    }
    
    func recommendOptimizations(
        bottleneck: PerformanceBottleneck
    ) -> [OptimizationRecommendation] {
        
        switch bottleneck {
        case .rayTracing:
            return [
                .reduceResolution,
                .reduceSamples,
                .reduceBounces,
                .improveAccelerationStructure,
                .useMaterialCulling
            ]
        case .denoising:
            return [
                .reduceDenoiserRadius,
                .useSimplifiedDenoiser,
                .skipDenoiserForStaticObjects
            ]
        case .general:
            return [
                .profileGPUUsage,
                .checkMemoryBandwidth,
                .optimizeShaderOccupancy
            ]
        case .none:
            return [.maintainCurrentSettings]
        }
    }
    
    enum PerformanceBottleneck {
        case rayTracing
        case denoising
        case general
        case none
    }
    
    enum OptimizationRecommendation {
        case reduceResolution
        case reduceSamples
        case reduceBounces
        case improveAccelerationStructure
        case useMaterialCulling
        case reduceDenoiserRadius
        case useSimplifiedDenoiser
        case skipDenoiserForStaticObjects
        case profileGPUUsage
        case checkMemoryBandwidth
        case optimizeShaderOccupancy
        case maintainCurrentSettings
    }
    
    struct RayTracingParameters {
        let resolutionScale: Float
        let sampleCount: Int
        let maxBounces: Int
        let denoiserStrength: Float
        let useHardwareRT: Bool
        let useMaterialFiltering: Bool
        let useTemporalAccumulation: Bool
    }
}
```

## Portfolio Project: Complete Ray Tracing System

```swift
class ComprehensiveRayTracingSystem {
    let device: MTLDevice
    let rayTracingEngine: RayTracingEngine
    let reflectionSystem: RayTracedReflections
    let skyModel: PhysicalSkyModel
    let optimizer: RayTracingOptimizer
    
    // Render targets and resources
    private var gBuffer: RayTracedReflections.GBuffer?
    private var sceneTexture: MTLTexture?
    private var finalTexture: MTLTexture?
    
    // Timing and statistics
    private var frameTimer = FrameTimer()
    private var statistics = RenderingStatistics()
    
    struct RenderingStatistics {
        var averageFrameTime: Double = 0
        var rayTracingTime: Double = 0
        var denoisingTime: Double = 0
        var totalRaysTraced: Int = 0
        var frameCount: Int = 0
        
        mutating func updateFrame(
            frameTime: Double,
            rayTracingTime: Double,
            denoisingTime: Double,
            rayCount: Int
        ) {
            frameCount += 1
            totalRaysTraced += rayCount
            
            // Running average
            let alpha = 0.1
            averageFrameTime = averageFrameTime * (1.0 - alpha) + frameTime * alpha
            self.rayTracingTime = self.rayTracingTime * (1.0 - alpha) + rayTracingTime * alpha
            self.denoisingTime = self.denoisingTime * (1.0 - alpha) + denoisingTime * alpha
        }
        
        var raysPerSecond: Double {
            return averageFrameTime > 0 ? Double(totalRaysTraced) / Double(frameCount) / averageFrameTime : 0
        }
    }
    
    init(device: MTLDevice) {
        self.device = device
        self.rayTracingEngine = RayTracingEngine(device: device)
        self.reflectionSystem = RayTracedReflections(device: device)
        self.skyModel = PhysicalSkyModel(device: device)
        self.optimizer = RayTracingOptimizer(device: device)
        
        setupRenderTargets()
    }
    
    private func setupRenderTargets() {
        let width = 1920
        let height = 1080
        
        // Create G-buffer textures
        let albedoDescriptor = MTLTextureDescriptor()
        albedoDescriptor.pixelFormat = .rgba8Unorm
        albedoDescriptor.width = width
        albedoDescriptor.height = height
        albedoDescriptor.usage = [.shaderRead, .shaderWrite, .renderTarget]
        
        let normalDescriptor = MTLTextureDescriptor()
        normalDescriptor.pixelFormat = .rgba16Float
        normalDescriptor.width = width
        normalDescriptor.height = height
        normalDescriptor.usage = [.shaderRead, .shaderWrite, .renderTarget]
        
        let roughnessMetallicDescriptor = MTLTextureDescriptor()
        roughnessMetallicDescriptor.pixelFormat = .rg8Unorm
        roughnessMetallicDescriptor.width = width
        roughnessMetallicDescriptor.height = height
        roughnessMetallicDescriptor.usage = [.shaderRead, .shaderWrite, .renderTarget]
        
        let depthDescriptor = MTLTextureDescriptor()
        depthDescriptor.pixelFormat = .depth32Float
        depthDescriptor.width = width
        depthDescriptor.height = height
        depthDescriptor.usage = [.shaderRead, .shaderWrite, .renderTarget]
        
        guard let albedoTexture = device.makeTexture(descriptor: albedoDescriptor),
              let normalTexture = device.makeTexture(descriptor: normalDescriptor),
              let roughnessMetallicTexture = device.makeTexture(descriptor: roughnessMetallicDescriptor),
              let depthTexture = device.makeTexture(descriptor: depthDescriptor) else {
            fatalError("Failed to create G-buffer textures")
        }
        
        gBuffer = RayTracedReflections.GBuffer(
            albedoTexture: albedoTexture,
            normalTexture: normalTexture,
            roughnessMetallicTexture: roughnessMetallicTexture,
            depthTexture: depthTexture
        )
        
        // Scene and final textures
        let sceneDescriptor = MTLTextureDescriptor()
        sceneDescriptor.pixelFormat = .rgba16Float
        sceneDescriptor.width = width
        sceneDescriptor.height = height
        sceneDescriptor.usage = [.shaderRead, .shaderWrite, .renderTarget]
        
        sceneTexture = device.makeTexture(descriptor: sceneDescriptor)
        finalTexture = device.makeTexture(descriptor: sceneDescriptor)
    }
    
    func renderFrame(
        viewMatrix: simd_float4x4,
        projectionMatrix: simd_float4x4,
        previousViewProjectionMatrix: simd_float4x4,
        sunDirection: SIMD3<Float>
    ) -> MTLTexture? {
        
        let frameStartTime = CFAbsoluteTimeGetCurrent()
        
        // Update sky model if sun direction changed
        skyModel.updateSunDirection(sunDirection)
        
        // Get optimized parameters
        let params = optimizer.optimizeRayTracingParameters(
            previousFrameTime: statistics.averageFrameTime
        )
        
        let rayTracingStartTime = CFAbsoluteTimeGetCurrent()
        
        // Primary ray tracing pass
        guard let rayTracedOutput = rayTracingEngine.renderFrame(
            viewMatrix: viewMatrix,
            projectionMatrix: projectionMatrix
        ) else {
            return nil
        }
        
        let rayTracingTime = CFAbsoluteTimeGetCurrent() - rayTracingStartTime
        let denoisingStartTime = CFAbsoluteTimeGetCurrent()
        
        // Ray traced reflections (if G-buffer and acceleration structure are available)
        var reflectionTexture: MTLTexture?
        if let gBuffer = gBuffer,
           let accelerationStructure = rayTracingEngine.primitiveAccelerationStructure {
            reflectionTexture = reflectionSystem.renderReflections(
                gBuffer: gBuffer,
                sceneTexture: rayTracedOutput,
                accelerationStructure: accelerationStructure,
                viewMatrix: viewMatrix,
                projectionMatrix: projectionMatrix,
                previousViewProjectionMatrix: previousViewProjectionMatrix
            )
        }
        
        let denoisingTime = CFAbsoluteTimeGetCurrent() - denoisingStartTime
        
        // Composite final frame
        let finalOutput = compositeFinalFrame(
            rayTracedOutput: rayTracedOutput,
            reflectionTexture: reflectionTexture,
            skyTexture: skyModel.getSkyTexture()
        )
        
        let frameTime = CFAbsoluteTimeGetCurrent() - frameStartTime
        
        // Update statistics
        statistics.updateFrame(
            frameTime: frameTime,
            rayTracingTime: rayTracingTime,
            denoisingTime: denoisingTime,
            rayCount: rayTracedOutput.width * rayTracedOutput.height
        )
        
        // Analyze performance
        let bottleneck = optimizer.analyzePerformanceBottlenecks(
            rayTracingTime: rayTracingTime,
            denoisingTime: denoisingTime,
            totalFrameTime: frameTime
        )
        
        if bottleneck != .none {
            let recommendations = optimizer.recommendOptimizations(bottleneck: bottleneck)
            print("⚡ Performance bottleneck: \(bottleneck)")
            print("💡 Recommendations: \(recommendations)")
        }
        
        // Print statistics periodically
        if statistics.frameCount % 60 == 0 {
            printStatistics()
        }
        
        return finalOutput
    }
    
    private func compositeFinalFrame(
        rayTracedOutput: MTLTexture,
        reflectionTexture: MTLTexture?,
        skyTexture: MTLTexture?
    ) -> MTLTexture? {
        
        // For this demo, just return the ray traced output
        // In a full implementation, you would composite all the elements
        return rayTracedOutput
    }
    
    private func printStatistics() {
        print("\n=== Ray Tracing Statistics ===")
        print("Average Frame Time: \(String(format: "%.2fms", statistics.averageFrameTime * 1000))")
        print("Ray Tracing Time: \(String(format: "%.2fms", statistics.rayTracingTime * 1000))")
        print("Denoising Time: \(String(format: "%.2fms", statistics.denoisingTime * 1000))")
        print("Rays Per Second: \(String(format: "%.0f", statistics.raysPerSecond))")
        print("Frames Rendered: \(statistics.frameCount)")
        print("Total Rays Traced: \(statistics.totalRaysTraced)")
        
        let currentParams = optimizer.optimizeRayTracingParameters(
            previousFrameTime: statistics.averageFrameTime
        )
        print("\nCurrent Parameters:")
        print("Resolution Scale: \(String(format: "%.2f", currentParams.resolutionScale))")
        print("Sample Count: \(currentParams.sampleCount)")
        print("Max Bounces: \(currentParams.maxBounces)")
        print("Hardware RT: \(currentParams.useHardwareRT)")
    }
    
    func runDemo() {
        print("🚀 Starting Comprehensive Ray Tracing Demo")
        
        // Demo camera matrices
        let viewMatrix = simd_float4x4.lookAt(
            eye: SIMD3<Float>(0, 0, 0),
            target: SIMD3<Float>(0, 0, -1),
            up: SIMD3<Float>(0, 1, 0)
        )
        
        let projectionMatrix = simd_float4x4.perspective(
            fov: Float.pi / 4,
            aspect: 16.0 / 9.0,
            nearZ: 0.1,
            farZ: 100.0
        )
        
        var previousViewProjectionMatrix = projectionMatrix * viewMatrix
        
        // Render demo frames
        for frame in 0..<300 {  // 5 seconds at 60 FPS
            let time = Float(frame) / 60.0
            let sunDirection = SIMD3<Float>(
                sin(time * 0.1),
                0.8,
                cos(time * 0.1)
            )
            
            if let output = renderFrame(
                viewMatrix: viewMatrix,
                projectionMatrix: projectionMatrix,
                previousViewProjectionMatrix: previousViewProjectionMatrix,
                sunDirection: sunDirection
            ) {
                print("✅ Frame \(frame) rendered successfully")
            }
            
            previousViewProjectionMatrix = projectionMatrix * viewMatrix
            
            // Simulate frame timing
            Thread.sleep(forTimeInterval: 1.0 / 60.0)
        }
        
        print("🏁 Ray tracing demo completed!")
        printStatistics()
    }
}

class FrameTimer {
    private var startTime: CFAbsoluteTime = 0
    
    func start() {
        startTime = CFAbsoluteTimeGetCurrent()
    }
    
    func elapsed() -> Double {
        return CFAbsoluteTimeGetCurrent() - startTime
    }
}

extension simd_float4x4 {
    static func lookAt(eye: SIMD3<Float>, target: SIMD3<Float>, up: SIMD3<Float>) -> simd_float4x4 {
        let zAxis = normalize(eye - target)
        let xAxis = normalize(cross(up, zAxis))
        let yAxis = cross(zAxis, xAxis)
        
        return simd_float4x4(
            SIMD4<Float>(xAxis, -dot(xAxis, eye)),
            SIMD4<Float>(yAxis, -dot(yAxis, eye)),
            SIMD4<Float>(zAxis, -dot(zAxis, eye)),
            SIMD4<Float>(0, 0, 0, 1)
        )
    }
    
    static func perspective(fov: Float, aspect: Float, nearZ: Float, farZ: Float) -> simd_float4x4 {
        let yScale = 1.0 / tan(fov * 0.5)
        let xScale = yScale / aspect
        let zRange = farZ - nearZ
        let zScale = -(farZ + nearZ) / zRange
        let wzScale = -2.0 * farZ * nearZ / zRange
        
        return simd_float4x4(
            SIMD4<Float>(xScale, 0, 0, 0),
            SIMD4<Float>(0, yScale, 0, 0),
            SIMD4<Float>(0, 0, zScale, -1),
            SIMD4<Float>(0, 0, wzScale, 0)
        )
    }
}
```

## Best Practices and Common Pitfalls

### Ray Tracing Best Practices

1. **Use Hardware Acceleration**: Always prefer hardware ray tracing on supported devices
2. **Optimize Acceleration Structures**: Build efficient BVH structures for your scene
3. **Implement Denoising**: Real-time ray tracing requires effective denoising
4. **Use Adaptive Quality**: Adjust parameters based on performance requirements
5. **Combine with Rasterization**: Hybrid approaches often provide the best results

### Common Ray Tracing Pitfalls

1. **Ignoring Coherence**: Rays with similar directions should be grouped together
2. **Over-sampling**: More samples don't always mean better quality
3. **Poor BVH Construction**: Inefficient acceleration structures kill performance
4. **Inadequate Denoising**: Noisy output from insufficient samples needs proper filtering
5. **Memory Bandwidth**: Ray tracing is often memory-bound, optimize accordingly

## Conclusion

Ray tracing in Metal represents the cutting edge of real-time rendering technology. This lesson covered the complete pipeline from basic ray-surface intersections to advanced global illumination techniques, with practical implementations optimized for Apple Silicon.

Key takeaways:
- Hardware-accelerated ray tracing provides unprecedented visual quality
- Effective denoising is crucial for real-time performance
- Adaptive quality systems maintain target frame rates
- Hybrid rendering combines the best of ray tracing and rasterization
- Performance optimization requires understanding of the entire pipeline

The comprehensive ray tracing system demonstrates professional-level implementation suitable for games, creative applications, and visualization tools. Tomorrow, we'll explore debugging and development tools that help optimize and troubleshoot complex Metal applications like this ray tracing system.