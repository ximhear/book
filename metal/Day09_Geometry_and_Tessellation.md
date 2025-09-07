# Day 9: Geometry and Tessellation

## Learning Objectives

By the end of this lesson, you will be able to:

1. **Understand tessellation fundamentals** and implement tessellation control and evaluation shaders
2. **Create adaptive Level-of-Detail (LOD) systems** for dynamic geometry complexity
3. **Implement instanced rendering patterns** for efficient rendering of multiple objects
4. **Master geometry shader capabilities** for primitive generation and manipulation
5. **Design procedural geometry systems** using tessellation and geometry shaders
6. **Optimize geometry processing** for real-time applications
7. **Debug and profile** geometry-heavy rendering pipelines
8. **Apply tessellation techniques** to terrain, surfaces, and displacement mapping

## Introduction to Geometry and Tessellation

Modern graphics applications require sophisticated geometry processing capabilities to create detailed, dynamic scenes while maintaining real-time performance. Tessellation and geometry shaders provide powerful tools for generating and manipulating geometry directly on the GPU, enabling techniques like adaptive level-of-detail, displacement mapping, and procedural geometry generation.

### The Graphics Pipeline with Tessellation

The modern graphics pipeline includes tessellation stages between vertex and fragment processing:

1. **Vertex Shader** - Processes input vertices
2. **Tessellation Control Shader** - Determines tessellation levels
3. **Tessellation Primitive Generator** - Fixed-function tessellation
4. **Tessellation Evaluation Shader** - Computes final vertex positions
5. **Geometry Shader** - Optional primitive manipulation
6. **Rasterization** - Fragment generation
7. **Fragment Shader** - Per-pixel shading

## Tessellation Fundamentals

Tessellation subdivides patches (typically triangles or quads) into smaller primitives, allowing for adaptive detail levels based on viewing conditions.

### Tessellation Control Shader

The tessellation control shader determines how much to subdivide each patch:

```metal
#include <metal_stdlib>
using namespace metal;

struct VertexInput {
    float3 position [[attribute(0)]];
    float3 normal [[attribute(1)]];
    float2 texCoord [[attribute(2)]];
};

struct ControlPointOutput {
    float3 position;
    float3 normal;
    float2 texCoord;
};

struct TessellationFactors {
    float edgeTessellationFactor[3];
    float insideTessellationFactor;
};

// Tessellation control shader (kernel function in Metal)
kernel void tessellationControlShader(
    device const VertexInput* inputVertices [[buffer(0)]],
    device ControlPointOutput* outputControlPoints [[buffer(1)]],
    device TessellationFactors* tessellationFactors [[buffer(2)]],
    constant float4x4& viewMatrix [[buffer(3)]],
    constant float4x4& projectionMatrix [[buffer(4)]],
    constant float& maxTessellationLevel [[buffer(5)]],
    constant float& minTessellationLevel [[buffer(6)]],
    constant float3& cameraPosition [[buffer(7)]],
    uint3 threadgroup_position_in_grid [[threadgroup_position_in_grid]],
    uint3 thread_position_in_threadgroup [[thread_position_in_threadgroup]]
) {
    uint patchId = threadgroup_position_in_grid.x;
    uint controlPointId = thread_position_in_threadgroup.x;
    
    if (controlPointId >= 3) return; // Assuming triangle patches
    
    uint vertexIndex = patchId * 3 + controlPointId;
    
    // Pass through control points
    outputControlPoints[vertexIndex] = {
        inputVertices[vertexIndex].position,
        inputVertices[vertexIndex].normal,
        inputVertices[vertexIndex].texCoord
    };
    
    // Calculate tessellation factors (only for first thread in patch)
    if (controlPointId == 0) {
        // Get triangle vertices
        float3 v0 = inputVertices[patchId * 3 + 0].position;
        float3 v1 = inputVertices[patchId * 3 + 1].position;
        float3 v2 = inputVertices[patchId * 3 + 2].position;
        
        // Calculate triangle center
        float3 center = (v0 + v1 + v2) / 3.0;
        
        // Calculate distance-based tessellation factor
        float distance = length(cameraPosition - center);
        float tessellationLevel = mix(maxTessellationLevel, minTessellationLevel, 
                                    saturate(distance / 50.0));
        
        // Calculate edge lengths for adaptive tessellation
        float edge0Length = length(v1 - v2);
        float edge1Length = length(v2 - v0);
        float edge2Length = length(v0 - v1);
        
        // Project vertices to screen space for screen-space tessellation
        float4x4 viewProjection = projectionMatrix * viewMatrix;
        float4 p0 = viewProjection * float4(v0, 1.0);
        float4 p1 = viewProjection * float4(v1, 1.0);
        float4 p2 = viewProjection * float4(v2, 1.0);
        
        p0 /= p0.w;
        p1 /= p1.w;
        p2 /= p2.w;
        
        float screenEdge0 = length(p1.xy - p2.xy) * 500.0; // Scale factor for screen resolution
        float screenEdge1 = length(p2.xy - p0.xy) * 500.0;
        float screenEdge2 = length(p0.xy - p1.xy) * 500.0;
        
        // Clamp tessellation factors
        tessellationFactors[patchId].edgeTessellationFactor[0] = 
            clamp(max(tessellationLevel, screenEdge0), minTessellationLevel, maxTessellationLevel);
        tessellationFactors[patchId].edgeTessellationFactor[1] = 
            clamp(max(tessellationLevel, screenEdge1), minTessellationLevel, maxTessellationLevel);
        tessellationFactors[patchId].edgeTessellationFactor[2] = 
            clamp(max(tessellationLevel, screenEdge2), minTessellationLevel, maxTessellationLevel);
        
        tessellationFactors[patchId].insideTessellationFactor = 
            clamp((tessellationFactors[patchId].edgeTessellationFactor[0] +
                   tessellationFactors[patchId].edgeTessellationFactor[1] +
                   tessellationFactors[patchId].edgeTessellationFactor[2]) / 3.0,
                  minTessellationLevel, maxTessellationLevel);
    }
}
```

### Tessellation Evaluation Shader

The tessellation evaluation shader computes the final positions of tessellated vertices:

```metal
struct TessellationVertexOutput {
    float4 position [[position]];
    float3 worldPosition;
    float3 worldNormal;
    float2 texCoord;
    float tessellationLevel;
};

[[patch(triangle, 3)]]
vertex TessellationVertexOutput tessellationEvaluationShader(
    patch_control_point<ControlPointOutput> controlPoints,
    float3 barycentricCoord [[position_in_patch]],
    constant float4x4& modelMatrix [[buffer(0)]],
    constant float4x4& viewMatrix [[buffer(1)]],
    constant float4x4& projectionMatrix [[buffer(2)]],
    constant float4x4& normalMatrix [[buffer(3)]],
    texture2d<float> heightTexture [[texture(0)]],
    sampler heightSampler [[sampler(0)]],
    constant float& displacementScale [[buffer(4)]]
) {
    
    TessellationVertexOutput output;
    
    // Interpolate attributes using barycentric coordinates
    float3 position = barycentricCoord.x * controlPoints[0].position +
                     barycentricCoord.y * controlPoints[1].position +
                     barycentricCoord.z * controlPoints[2].position;
    
    float3 normal = normalize(barycentricCoord.x * controlPoints[0].normal +
                             barycentricCoord.y * controlPoints[1].normal +
                             barycentricCoord.z * controlPoints[2].normal);
    
    float2 texCoord = barycentricCoord.x * controlPoints[0].texCoord +
                     barycentricCoord.y * controlPoints[1].texCoord +
                     barycentricCoord.z * controlPoints[2].texCoord;
    
    // Sample height map for displacement
    float height = heightTexture.sample(heightSampler, texCoord).r;
    position += normal * height * displacementScale;
    
    // Transform to world space
    float4 worldPosition = modelMatrix * float4(position, 1.0);
    output.worldPosition = worldPosition.xyz;
    output.worldNormal = normalize((normalMatrix * float4(normal, 0.0)).xyz);
    output.texCoord = texCoord;
    
    // Transform to clip space
    output.position = projectionMatrix * viewMatrix * worldPosition;
    
    // Store tessellation level for debugging
    output.tessellationLevel = (barycentricCoord.x + barycentricCoord.y + barycentricCoord.z) / 3.0;
    
    return output;
}
```

## Advanced Tessellation Techniques

### Adaptive Tessellation with Multiple Factors

```metal
struct AdaptiveTessellationParams {
    float distanceScale;
    float sizeScale;
    float normalScale;
    float minTessellation;
    float maxTessellation;
    float3 cameraPosition;
    float4x4 viewProjectionMatrix;
};

float calculateAdaptiveTessellation(float3 v0, float3 v1, float3 v2,
                                  constant AdaptiveTessellationParams& params) {
    float3 center = (v0 + v1 + v2) / 3.0;
    
    // Distance-based factor
    float distance = length(params.cameraPosition - center);
    float distanceFactor = 1.0 / (1.0 + distance * params.distanceScale);
    
    // Size-based factor (screen space)
    float4 p0 = params.viewProjectionMatrix * float4(v0, 1.0);
    float4 p1 = params.viewProjectionMatrix * float4(v1, 1.0);
    float4 p2 = params.viewProjectionMatrix * float4(v2, 1.0);
    
    p0 /= p0.w; p1 /= p1.w; p2 /= p2.w;
    
    float area = abs((p1.x - p0.x) * (p2.y - p0.y) - (p2.x - p0.x) * (p1.y - p0.y));
    float sizeFactor = area * params.sizeScale;
    
    // Normal variation factor (for curved surfaces)
    float3 n0 = normalize(cross(v1 - v0, v2 - v0));
    float3 edge0 = v1 - v0;
    float3 edge1 = v2 - v1;
    float3 edge2 = v0 - v2;
    
    float normalVariation = length(cross(edge0, n0)) + 
                           length(cross(edge1, n0)) + 
                           length(cross(edge2, n0));
    float normalFactor = normalVariation * params.normalScale;
    
    float combinedFactor = max(distanceFactor, max(sizeFactor, normalFactor));
    return clamp(combinedFactor * params.maxTessellation, 
                params.minTessellation, params.maxTessellation);
}
```

### Seamless Tessellation at Patch Boundaries

```metal
// Ensure consistent tessellation at shared edges
float calculateConsistentEdgeTessellation(float3 v0, float3 v1, 
                                        constant AdaptiveTessellationParams& params,
                                        device atomic<float>* sharedEdgeTessellation,
                                        uint edgeId) {
    float tessellation = calculateEdgeTessellation(v0, v1, params);
    
    // Use atomic operations to ensure consistency
    float expectedValue = 0.0;
    if (atomic_compare_exchange_weak_explicit(&sharedEdgeTessellation[edgeId], 
                                            &expectedValue, tessellation,
                                            memory_order_relaxed, memory_order_relaxed)) {
        return tessellation;
    } else {
        return atomic_load_explicit(&sharedEdgeTessellation[edgeId], memory_order_relaxed);
    }
}
```

## Level-of-Detail (LOD) Systems

LOD systems dynamically adjust geometry complexity based on viewing conditions to maintain performance.

### Distance-Based LOD Implementation

```swift
class GeometryLODManager {
    struct LODLevel {
        let mesh: MTLBuffer
        let indexBuffer: MTLBuffer
        let indexCount: Int
        let maxDistance: Float
    }
    
    struct GeometryObject {
        var position: SIMD3<Float>
        var lodLevels: [LODLevel]
        var currentLOD: Int = 0
    }
    
    private var objects: [GeometryObject] = []
    private var cameraPosition: SIMD3<Float> = SIMD3(0, 0, 0)
    
    func updateLOD(for objectIndex: Int) {
        guard objectIndex < objects.count else { return }
        
        let object = objects[objectIndex]
        let distance = length(object.position - cameraPosition)
        
        // Find appropriate LOD level
        var selectedLOD = object.lodLevels.count - 1
        for (index, lodLevel) in object.lodLevels.enumerated() {
            if distance <= lodLevel.maxDistance {
                selectedLOD = index
                break
            }
        }
        
        objects[objectIndex].currentLOD = selectedLOD
    }
    
    func renderObject(_ objectIndex: Int, renderEncoder: MTLRenderCommandEncoder) {
        let object = objects[objectIndex]
        let lodLevel = object.lodLevels[object.currentLOD]
        
        renderEncoder.setVertexBuffer(lodLevel.mesh, offset: 0, index: 0)
        renderEncoder.drawIndexedPrimitives(type: .triangle,
                                          indexCount: lodLevel.indexCount,
                                          indexType: .uint32,
                                          indexBuffer: lodLevel.indexBuffer,
                                          indexBufferOffset: 0)
    }
}
```

### Procedural LOD Generation

```metal
// Generate simplified mesh using edge collapse
kernel void generateLODMesh(
    device const float3* inputVertices [[buffer(0)]],
    device const uint* inputIndices [[buffer(1)]],
    device float3* outputVertices [[buffer(2)]],
    device uint* outputIndices [[buffer(3)]],
    constant uint& inputVertexCount [[buffer(4)]],
    constant uint& inputIndexCount [[buffer(5)]],
    device uint& outputVertexCount [[buffer(6)]],
    device uint& outputIndexCount [[buffer(7)]],
    constant float& simplificationRatio [[buffer(8)]],
    uint threadId [[thread_position_in_grid]]
) {
    
    if (threadId >= inputIndexCount / 3) return;
    
    uint triangleIndex = threadId;
    uint i0 = inputIndices[triangleIndex * 3 + 0];
    uint i1 = inputIndices[triangleIndex * 3 + 1];
    uint i2 = inputIndices[triangleIndex * 3 + 2];
    
    float3 v0 = inputVertices[i0];
    float3 v1 = inputVertices[i1];
    float3 v2 = inputVertices[i2];
    
    // Calculate triangle area
    float area = length(cross(v1 - v0, v2 - v0)) * 0.5;
    
    // Skip small triangles based on simplification ratio
    if (area < simplificationRatio) {
        return;
    }
    
    // Copy triangle to output (simplified logic)
    uint outputTriangleIndex = atomic_fetch_add_explicit(
        (device atomic_uint*)&outputIndexCount, 3, memory_order_relaxed) / 3;
    
    if (outputTriangleIndex * 3 + 2 < inputIndexCount) {
        outputIndices[outputTriangleIndex * 3 + 0] = i0;
        outputIndices[outputTriangleIndex * 3 + 1] = i1;
        outputIndices[outputTriangleIndex * 3 + 2] = i2;
    }
}
```

## Instanced Rendering

Instanced rendering efficiently renders multiple copies of the same geometry with different transformations.

### Basic Instanced Rendering Setup

```metal
struct InstanceData {
    float4x4 modelMatrix;
    float4x4 normalMatrix;
    float4 color;
    float scale;
    float3 padding;
};

struct VertexInput {
    float3 position [[attribute(0)]];
    float3 normal [[attribute(1)]];
    float2 texCoord [[attribute(2)]];
};

struct VertexOutput {
    float4 position [[position]];
    float3 worldPosition;
    float3 worldNormal;
    float2 texCoord;
    float4 instanceColor;
};

vertex VertexOutput instancedVertexShader(
    VertexInput input [[stage_in]],
    constant float4x4& viewMatrix [[buffer(1)]],
    constant float4x4& projectionMatrix [[buffer(2)]],
    constant InstanceData* instanceData [[buffer(3)]],
    uint instanceId [[instance_id]]
) {
    VertexOutput output;
    
    InstanceData instance = instanceData[instanceId];
    
    // Scale and transform vertex
    float3 scaledPosition = input.position * instance.scale;
    float4 worldPosition = instance.modelMatrix * float4(scaledPosition, 1.0);
    
    output.worldPosition = worldPosition.xyz;
    output.position = projectionMatrix * viewMatrix * worldPosition;
    output.worldNormal = normalize((instance.normalMatrix * float4(input.normal, 0.0)).xyz);
    output.texCoord = input.texCoord;
    output.instanceColor = instance.color;
    
    return output;
}
```

### Dynamic Instancing with Culling

```metal
struct CullingData {
    float4 frustumPlanes[6];
    float3 cameraPosition;
    float maxDistance;
};

// Frustum culling for instances
kernel void cullInstances(
    device const InstanceData* inputInstances [[buffer(0)]],
    device InstanceData* visibleInstances [[buffer(1)]],
    device uint* visibleCount [[buffer(2)]],
    constant CullingData& cullingData [[buffer(3)]],
    constant uint& instanceCount [[buffer(4)]],
    uint threadId [[thread_position_in_grid]]
) {
    
    if (threadId >= instanceCount) return;
    
    InstanceData instance = inputInstances[threadId];
    
    // Extract position from model matrix
    float3 instancePosition = instance.modelMatrix.columns[3].xyz;
    float instanceRadius = instance.scale * 2.0; // Approximate bounding sphere
    
    // Distance culling
    float distance = length(cullingData.cameraPosition - instancePosition);
    if (distance > cullingData.maxDistance) return;
    
    // Frustum culling
    bool visible = true;
    for (int i = 0; i < 6; i++) {
        float4 plane = cullingData.frustumPlanes[i];
        float distanceToPlane = dot(plane.xyz, instancePosition) + plane.w;
        if (distanceToPlane < -instanceRadius) {
            visible = false;
            break;
        }
    }
    
    if (visible) {
        uint index = atomic_fetch_add_explicit(
            (device atomic_uint*)visibleCount, 1, memory_order_relaxed);
        visibleInstances[index] = instance;
    }
}
```

### Advanced Instancing Techniques

```swift
class AdvancedInstanceRenderer {
    struct GPUInstanceData {
        var modelMatrix: matrix_float4x4
        var normalMatrix: matrix_float4x4
        var color: SIMD4<Float>
        var scale: Float
        var animationTime: Float
        var materialID: UInt32
        var padding: UInt32
    }
    
    private var instanceBuffer: MTLBuffer?
    private var culledInstanceBuffer: MTLBuffer?
    private var indirectCommandBuffer: MTLIndirectCommandBuffer?
    
    func setupIndirectRendering(device: MTLDevice, maxInstances: Int) {
        // Create indirect command buffer for GPU-driven rendering
        let indirectCommandBufferDescriptor = MTLIndirectCommandBufferDescriptor()
        indirectCommandBufferDescriptor.commandTypes = [.drawIndexed]
        indirectCommandBufferDescriptor.inheritBuffers = false
        indirectCommandBufferDescriptor.inheritPipelineState = false
        indirectCommandBufferDescriptor.maxVertexBufferBindCount = 5
        indirectCommandBufferDescriptor.maxFragmentBufferBindCount = 5
        
        indirectCommandBuffer = device.makeIndirectCommandBuffer(
            descriptor: indirectCommandBufferDescriptor,
            maxCommandCount: maxInstances,
            options: [])
    }
    
    func encodeGPUDrivenRender(computeEncoder: MTLComputeCommandEncoder,
                              renderEncoder: MTLRenderCommandEncoder) {
        // First pass: Cull instances and generate indirect commands
        computeEncoder.setComputePipelineState(cullingPipelineState)
        computeEncoder.setBuffer(instanceBuffer, offset: 0, index: 0)
        computeEncoder.setBuffer(culledInstanceBuffer, offset: 0, index: 1)
        computeEncoder.setBuffer(indirectCommandBuffer?.buffer, offset: 0, index: 2)
        // ... set other parameters
        
        let threadsPerGroup = MTLSize(width: 64, height: 1, depth: 1)
        let threadgroups = MTLSize(width: (maxInstances + 63) / 64, height: 1, depth: 1)
        computeEncoder.dispatchThreadgroups(threadgroups, threadsPerThreadgroup: threadsPerGroup)
        
        // Second pass: Execute indirect rendering
        renderEncoder.executeCommandsInBuffer(indirectCommandBuffer!,
                                            range: NSMakeRange(0, maxInstances))
    }
}
```

## Geometry Shaders (Vertex Amplification)

While Metal doesn't have traditional geometry shaders, we can achieve similar results using vertex amplification techniques.

### Vertex Amplification for Point Sprites

```metal
struct PointSpriteInput {
    float3 position [[attribute(0)]];
    float size [[attribute(1)]];
    float4 color [[attribute(2)]];
};

struct PointSpriteOutput {
    float4 position [[position]];
    float2 texCoord;
    float4 color;
    float pointSize [[point_size]];
};

// Generate quad from point using amplification
vertex PointSpriteOutput pointSpriteVertexShader(
    PointSpriteInput input [[stage_in]],
    constant float4x4& viewMatrix [[buffer(0)]],
    constant float4x4& projectionMatrix [[buffer(1)]],
    uint vertexId [[vertex_id]]
) {
    PointSpriteOutput output;
    
    float4 worldPosition = float4(input.position, 1.0);
    float4 viewPosition = viewMatrix * worldPosition;
    
    // Generate quad vertices
    float2 offsets[4] = {
        float2(-0.5, -0.5),
        float2( 0.5, -0.5),
        float2(-0.5,  0.5),
        float2( 0.5,  0.5)
    };
    
    float2 texCoords[4] = {
        float2(0.0, 1.0),
        float2(1.0, 1.0),
        float2(0.0, 0.0),
        float2(1.0, 0.0)
    };
    
    uint quadVertex = vertexId % 4;
    float2 offset = offsets[quadVertex] * input.size;
    
    viewPosition.xy += offset;
    output.position = projectionMatrix * viewPosition;
    output.texCoord = texCoords[quadVertex];
    output.color = input.color;
    output.pointSize = input.size;
    
    return output;
}
```

### Primitive Generation Using Tessellation

```metal
// Generate grass blades using tessellation
[[patch(triangle, 1)]]
vertex GrassOutput grassTessellationShader(
    patch_control_point<GrassControlPoint> controlPoint,
    float3 barycentricCoord [[position_in_patch]],
    constant GrassParams& params [[buffer(0)]]
) {
    GrassOutput output;
    
    float3 basePosition = controlPoint[0].position;
    float3 normal = controlPoint[0].normal;
    
    // Generate multiple grass blades per control point
    uint bladeId = uint(barycentricCoord.x * float(params.bladesPerPatch));
    
    // Random offset for blade position
    float2 randomOffset = hash22(float2(basePosition.x, basePosition.z) + float(bladeId));
    randomOffset = (randomOffset - 0.5) * params.bladeSpread;
    
    float3 bladePosition = basePosition + float3(randomOffset.x, 0, randomOffset.y);
    
    // Generate blade geometry
    float bladeHeight = params.bladeHeight * (0.5 + 0.5 * hash11(float(bladeId)));
    float3 windOffset = calculateWindOffset(bladePosition, params.time, params.windStrength);
    
    output.position = float4(bladePosition + normal * bladeHeight + windOffset, 1.0);
    output.normal = normal;
    output.texCoord = float2(barycentricCoord.x, barycentricCoord.y);
    
    return output;
}
```

## Terrain Tessellation

Terrain rendering benefits greatly from adaptive tessellation to provide detail where needed.

### Heightfield-Based Terrain

```metal
struct TerrainParams {
    float4x4 modelMatrix;
    float4x4 viewMatrix;
    float4x4 projectionMatrix;
    float3 cameraPosition;
    float heightScale;
    float textureScale;
    float tessellationScale;
};

// Terrain tessellation control
kernel void terrainTessellationControl(
    device const TerrainVertex* inputVertices [[buffer(0)]],
    device TerrainControlPoint* outputControlPoints [[buffer(1)]],
    device TessellationFactors* tessellationFactors [[buffer(2)]],
    constant TerrainParams& params [[buffer(3)]],
    texture2d<float> heightTexture [[texture(0)]],
    sampler heightSampler [[sampler(0)]],
    uint3 threadgroup_position_in_grid [[threadgroup_position_in_grid]],
    uint3 thread_position_in_threadgroup [[thread_position_in_threadgroup]]
) {
    uint patchId = threadgroup_position_in_grid.x;
    uint controlPointId = thread_position_in_threadgroup.x;
    
    if (controlPointId >= 4) return; // Quad patches
    
    uint vertexIndex = patchId * 4 + controlPointId;
    TerrainVertex vertex = inputVertices[vertexIndex];
    
    // Sample height at control point
    float height = heightTexture.sample(heightSampler, vertex.texCoord).r;
    vertex.position.y = height * params.heightScale;
    
    outputControlPoints[vertexIndex] = {
        vertex.position,
        vertex.normal,
        vertex.texCoord
    };
    
    if (controlPointId == 0) {
        // Calculate tessellation based on distance and slope
        float3 patchCenter = (outputControlPoints[patchId * 4 + 0].position +
                             outputControlPoints[patchId * 4 + 1].position +
                             outputControlPoints[patchId * 4 + 2].position +
                             outputControlPoints[patchId * 4 + 3].position) * 0.25;
        
        float distance = length(params.cameraPosition - patchCenter);
        float distanceFactor = 1.0 / (1.0 + distance * 0.01);
        
        // Sample height gradient for slope-based tessellation
        float2 texelSize = 1.0 / float2(heightTexture.get_width(), heightTexture.get_height());
        float h0 = heightTexture.sample(heightSampler, vertex.texCoord + float2(-texelSize.x, 0)).r;
        float h1 = heightTexture.sample(heightSampler, vertex.texCoord + float2(texelSize.x, 0)).r;
        float h2 = heightTexture.sample(heightSampler, vertex.texCoord + float2(0, -texelSize.y)).r;
        float h3 = heightTexture.sample(heightSampler, vertex.texCoord + float2(0, texelSize.y)).r;
        
        float slope = abs(h1 - h0) + abs(h3 - h2);
        float slopeFactor = saturate(slope * 10.0);
        
        float tessellationLevel = (distanceFactor + slopeFactor) * params.tessellationScale;
        tessellationLevel = clamp(tessellationLevel, 1.0, 64.0);
        
        tessellationFactors[patchId].edgeTessellationFactor[0] = tessellationLevel;
        tessellationFactors[patchId].edgeTessellationFactor[1] = tessellationLevel;
        tessellationFactors[patchId].edgeTessellationFactor[2] = tessellationLevel;
        tessellationFactors[patchId].edgeTessellationFactor[3] = tessellationLevel;
        tessellationFactors[patchId].insideTessellationFactor = tessellationLevel;
    }
}

// Terrain tessellation evaluation with normal calculation
[[patch(quad, 4)]]
vertex TerrainVertexOutput terrainTessellationEvaluation(
    patch_control_point<TerrainControlPoint> controlPoints,
    float2 patchCoord [[position_in_patch]],
    constant TerrainParams& params [[buffer(0)]],
    texture2d<float> heightTexture [[texture(0)]],
    sampler heightSampler [[sampler(0)]]
) {
    TerrainVertexOutput output;
    
    // Bilinear interpolation of control points
    float3 position = mix(
        mix(controlPoints[0].position, controlPoints[1].position, patchCoord.x),
        mix(controlPoints[3].position, controlPoints[2].position, patchCoord.x),
        patchCoord.y
    );
    
    float2 texCoord = mix(
        mix(controlPoints[0].texCoord, controlPoints[1].texCoord, patchCoord.x),
        mix(controlPoints[3].texCoord, controlPoints[2].texCoord, patchCoord.x),
        patchCoord.y
    );
    
    // Sample height with higher precision
    float height = heightTexture.sample(heightSampler, texCoord, level(0)).r;
    position.y = height * params.heightScale;
    
    // Calculate normal from height map
    float2 texelSize = 1.0 / float2(heightTexture.get_width(), heightTexture.get_height());
    float hL = heightTexture.sample(heightSampler, texCoord + float2(-texelSize.x, 0)).r;
    float hR = heightTexture.sample(heightSampler, texCoord + float2(texelSize.x, 0)).r;
    float hD = heightTexture.sample(heightSampler, texCoord + float2(0, -texelSize.y)).r;
    float hU = heightTexture.sample(heightSampler, texCoord + float2(0, texelSize.y)).r;
    
    float3 normal = normalize(float3(
        (hL - hR) * params.heightScale,
        2.0,
        (hD - hU) * params.heightScale
    ));
    
    float4 worldPosition = params.modelMatrix * float4(position, 1.0);
    output.worldPosition = worldPosition.xyz;
    output.worldNormal = normal;
    output.texCoord = texCoord;
    output.position = params.projectionMatrix * params.viewMatrix * worldPosition;
    
    return output;
}
```

## Performance Optimization

### Tessellation Performance Guidelines

```swift
class TessellationOptimizer {
    struct OptimizationSettings {
        var maxTessellationLevel: Float = 64.0
        var minTessellationLevel: Float = 1.0
        var distanceScaling: Float = 0.01
        var screenSpaceThreshold: Float = 10.0
        var enableFrustumCulling: Bool = true
        var enableOcclusionCulling: Bool = false
    }
    
    func optimizeTessellationLevels(
        patches: [TerrainPatch],
        cameraPosition: SIMD3<Float>,
        frustum: ViewFrustum,
        settings: OptimizationSettings
    ) -> [Float] {
        
        var tessellationLevels: [Float] = []
        
        for patch in patches {
            // Skip patches outside frustum
            if settings.enableFrustumCulling && !frustum.contains(patch.boundingBox) {
                tessellationLevels.append(0.0)
                continue
            }
            
            // Distance-based tessellation
            let distance = length(patch.center - cameraPosition)
            let distanceFactor = 1.0 / (1.0 + distance * settings.distanceScaling)
            
            // Screen-space size consideration
            let screenSize = calculateScreenSpaceSize(patch: patch, camera: cameraPosition)
            let sizeFactor = min(screenSize / settings.screenSpaceThreshold, 1.0)
            
            let finalLevel = max(distanceFactor, sizeFactor) * settings.maxTessellationLevel
            let clampedLevel = max(settings.minTessellationLevel, 
                                 min(finalLevel, settings.maxTessellationLevel))
            
            tessellationLevels.append(clampedLevel)
        }
        
        return tessellationLevels
    }
    
    private func calculateScreenSpaceSize(patch: TerrainPatch, camera: SIMD3<Float>) -> Float {
        let distance = length(patch.center - camera)
        let angularSize = patch.size / distance
        return angularSize * 1000.0 // Scale to screen pixels
    }
}
```

### Memory Management for Geometry

```swift
class GeometryMemoryManager {
    private var geometryBuffers: [String: MTLBuffer] = [:]
    private var bufferPool: [MTLBuffer] = []
    private let device: MTLDevice
    
    init(device: MTLDevice) {
        self.device = device
        preallocateBuffers()
    }
    
    private func preallocateBuffers() {
        // Pre-allocate common buffer sizes
        let commonSizes = [1024, 4096, 16384, 65536, 262144] // Bytes
        
        for size in commonSizes {
            for _ in 0..<4 { // 4 buffers per size
                if let buffer = device.makeBuffer(length: size, options: .storageModeShared) {
                    bufferPool.append(buffer)
                }
            }
        }
    }
    
    func acquireBuffer(size: Int, label: String) -> MTLBuffer? {
        // Try to reuse from pool
        for (index, buffer) in bufferPool.enumerated() {
            if buffer.length >= size {
                let reusedBuffer = bufferPool.remove(at: index)
                reusedBuffer.label = label
                return reusedBuffer
            }
        }
        
        // Create new buffer if none available
        let buffer = device.makeBuffer(length: size, options: .storageModeShared)
        buffer?.label = label
        return buffer
    }
    
    func releaseBuffer(_ buffer: MTLBuffer) {
        buffer.label = "Pooled Buffer"
        bufferPool.append(buffer)
        
        // Limit pool size
        if bufferPool.count > 100 {
            bufferPool.removeFirst(bufferPool.count - 100)
        }
    }
}
```

## Debugging and Profiling

### Tessellation Debug Visualization

```metal
fragment float4 tessellationDebugFragment(
    TessellationVertexOutput input [[stage_in]],
    constant int& debugMode [[buffer(0)]]
) {
    switch (debugMode) {
        case 0: // Wireframe
            return float4(1.0, 1.0, 1.0, 1.0);
            
        case 1: // Tessellation level heatmap
            float level = input.tessellationLevel / 64.0;
            return float4(level, 1.0 - level, 0.0, 1.0);
            
        case 2: // Barycentric coordinates
            return float4(input.barycentricCoord, 1.0);
            
        case 3: // Normal visualization
            float3 normal = normalize(input.worldNormal);
            return float4(normal * 0.5 + 0.5, 1.0);
            
        default:
            return float4(1.0, 0.0, 1.0, 1.0); // Magenta for unknown mode
    }
}
```

### Performance Profiling Tools

```swift
class GeometryProfiler {
    struct PerformanceMetrics {
        var tessellationTime: Double = 0
        var geometryProcessingTime: Double = 0
        var triangleCount: Int = 0
        var patchCount: Int = 0
        var averageTessellationLevel: Float = 0
    }
    
    private var metrics = PerformanceMetrics()
    private var frameCount = 0
    
    func beginProfiling() {
        metrics = PerformanceMetrics()
    }
    
    func recordTessellation(time: Double, patchCount: Int, avgLevel: Float) {
        metrics.tessellationTime += time
        metrics.patchCount += patchCount
        metrics.averageTessellationLevel += avgLevel
    }
    
    func recordGeometryProcessing(time: Double, triangleCount: Int) {
        metrics.geometryProcessingTime += time
        metrics.triangleCount += triangleCount
    }
    
    func endFrame() {
        frameCount += 1
    }
    
    func getAverageMetrics() -> PerformanceMetrics {
        guard frameCount > 0 else { return metrics }
        
        return PerformanceMetrics(
            tessellationTime: metrics.tessellationTime / Double(frameCount),
            geometryProcessingTime: metrics.geometryProcessingTime / Double(frameCount),
            triangleCount: metrics.triangleCount / frameCount,
            patchCount: metrics.patchCount / frameCount,
            averageTessellationLevel: metrics.averageTessellationLevel / Float(frameCount)
        )
    }
}
```

## Practical Exercises

### Exercise 1: Basic Tessellation Implementation

Create a simple tessellation system for a subdivided plane:

```swift
class BasicTessellationDemo {
    private var device: MTLDevice
    private var tessellationPipeline: MTLComputePipelineState?
    private var renderPipeline: MTLRenderPipelineState?
    
    init(device: MTLDevice) {
        self.device = device
        setupPipelines()
    }
    
    private func setupPipelines() {
        guard let library = device.makeDefaultLibrary() else { return }
        
        // Setup tessellation compute pipeline
        if let function = library.makeFunction(name: "tessellationControlShader") {
            tessellationPipeline = try? device.makeComputePipelineState(function: function)
        }
        
        // Setup render pipeline with tessellation
        let descriptor = MTLRenderPipelineDescriptor()
        descriptor.vertexFunction = library.makeFunction(name: "tessellationEvaluationShader")
        descriptor.fragmentFunction = library.makeFunction(name: "basicFragmentShader")
        descriptor.colorAttachments[0].pixelFormat = .bgra8Unorm_srgb
        descriptor.depthAttachmentPixelFormat = .depth32Float
        
        renderPipeline = try? device.makeRenderPipelineState(descriptor: descriptor)
    }
    
    func render(commandBuffer: MTLCommandBuffer, renderPassDescriptor: MTLRenderPassDescriptor) {
        // Implementation for basic tessellation rendering
    }
}
```

### Exercise 2: Adaptive LOD System

Implement a distance-based LOD system:

```swift
class AdaptiveLODSystem {
    struct LODSettings {
        var distances: [Float] = [10.0, 25.0, 50.0, 100.0]
        var tessellationLevels: [Float] = [32.0, 16.0, 8.0, 4.0, 1.0]
    }
    
    func calculateLOD(objectPosition: SIMD3<Float>, 
                     cameraPosition: SIMD3<Float>, 
                     settings: LODSettings) -> Int {
        let distance = length(objectPosition - cameraPosition)
        
        for (index, maxDistance) in settings.distances.enumerated() {
            if distance <= maxDistance {
                return index
            }
        }
        
        return settings.distances.count
    }
}
```

### Exercise 3: Instanced Grass Rendering

Create a grass rendering system using instanced rendering:

```metal
// TODO: Implement grass blade generation
struct GrassInstance {
    float3 position;
    float3 normal;
    float height;
    float bend;
    float2 windDirection;
};

vertex GrassVertexOutput grassVertexShader(
    GrassVertexInput input [[stage_in]],
    constant GrassInstance* instances [[buffer(1)]],
    uint instanceId [[instance_id]]
) {
    // TODO: Implement grass vertex transformation
    GrassVertexOutput output;
    return output;
}
```

## Real-World Applications

### Game Development

1. **Open-World Terrain**: Tessellation for large-scale terrain with adaptive detail
2. **Vegetation Systems**: Instanced rendering for grass, trees, and foliage
3. **Character Animation**: LOD systems for crowd rendering and distant characters

### Architectural Visualization

1. **Displacement Mapping**: High-detail surface representation without complex geometry
2. **Procedural Details**: Tessellation for architectural elements like roof tiles
3. **Performance Scaling**: LOD systems for interactive walkthroughs

### Scientific Visualization

1. **Data Visualization**: Tessellation for smooth isosurfaces and data representations
2. **Simulation Rendering**: Adaptive detail for particle systems and fluid simulations
3. **Medical Imaging**: High-precision geometry for anatomical models

## Common Pitfalls and Solutions

### Tessellation Artifacts

**Problem**: Visible seams between tessellated patches.

**Solution**: Ensure consistent edge tessellation levels between adjacent patches.

```metal
// Ensure edge consistency
float getConsistentEdgeTessellation(float3 v0, float3 v1, uint edgeId) {
    float hash = hash11(float(edgeId));
    return floor(calculateTessellationLevel(v0, v1) + hash) + (1.0 - hash);
}
```

### Performance Degradation

**Problem**: Over-tessellation causing performance issues.

**Solution**: Implement proper LOD and culling systems.

```metal
// Maximum tessellation level clamping
float clampTessellation(float level, float distance) {
    float maxLevel = mix(1.0, 64.0, 1.0 / (1.0 + distance * 0.1));
    return min(level, maxLevel);
}
```

### Memory Management Issues

**Problem**: Excessive memory usage with high tessellation levels.

**Solution**: Use streaming and pooling systems for geometry buffers.

## Advanced Topics

### Displacement Mapping with Tessellation

```metal
// Advanced displacement with multiple height maps
float sampleDisplacement(texture2d<float> heightMap,
                        texture2d<float> detailMap,
                        sampler texSampler,
                        float2 texCoord,
                        float scale,
                        float detailScale) {
    
    float baseHeight = heightMap.sample(texSampler, texCoord).r;
    float detailHeight = detailMap.sample(texSampler, texCoord * 16.0).r;
    
    return baseHeight * scale + detailHeight * detailScale * 0.1;
}
```

### Procedural Geometry Generation

```metal
// Generate procedural rocks using noise
float3 generateRockVertex(float3 basePosition, 
                         float2 noiseCoord,
                         float roughness) {
    float noise1 = snoise(noiseCoord * 2.0) * 0.5;
    float noise2 = snoise(noiseCoord * 8.0) * 0.25;
    float noise3 = snoise(noiseCoord * 16.0) * 0.125;
    
    float totalNoise = (noise1 + noise2 + noise3) * roughness;
    return basePosition + normalize(basePosition) * totalNoise;
}
```

## Future Considerations

### Mesh Shaders

While not available in Metal, mesh shaders represent the future of geometry processing:

1. **Direct Primitive Output**: Generate primitives without vertex stages
2. **Task Shaders**: GPU-driven culling and processing
3. **Flexible Geometry**: Dynamic primitive counts and types

### Machine Learning Integration

1. **AI-Driven LOD**: Neural networks for intelligent level-of-detail selection
2. **Procedural Generation**: ML-based geometry and texture generation
3. **Performance Prediction**: AI models for tessellation level optimization

## Summary

This lesson covered comprehensive geometry and tessellation techniques:

1. **Tessellation fundamentals** provide adaptive geometry detail for surfaces and terrain
2. **Level-of-Detail systems** maintain performance while preserving visual quality
3. **Instanced rendering** efficiently handles large numbers of similar objects
4. **Advanced techniques** enable sophisticated geometry processing and generation
5. **Performance optimization** ensures real-time rendering of complex scenes
6. **Debugging tools** help identify and resolve geometry-related issues

These techniques are essential for creating detailed, efficient graphics applications that scale from simple scenes to complex, dynamic environments. The next lesson will explore compute shaders and GPU computing, expanding our capabilities beyond traditional graphics rendering.