# Day 10: Compute Shaders & GPU Computing

## Learning Objectives

By the end of this lesson, you will be able to:

1. **Understand Metal compute kernel architecture** and thread organization patterns
2. **Implement parallel computing algorithms** using GPU compute shaders
3. **Master thread synchronization** and memory access patterns
4. **Design efficient particle systems** using compute shaders
5. **Perform image processing operations** on the GPU
6. **Optimize compute performance** through proper resource management
7. **Debug and profile** compute shader performance
8. **Integrate compute shaders** with graphics rendering pipelines

## Introduction to GPU Computing

GPU computing leverages the massively parallel architecture of graphics processors to accelerate computational tasks beyond traditional graphics rendering. Metal's compute shaders provide a powerful framework for implementing general-purpose GPU (GPGPU) applications.

### GPU Architecture Overview

Modern GPUs contain thousands of processing cores organized into:

1. **Streaming Multiprocessors (SMs)** or **Compute Units**
2. **SIMD (Single Instruction, Multiple Data) lanes**
3. **Memory hierarchies** with different access patterns and speeds
4. **Thread scheduling** and execution units

### Compute Shader Advantages

1. **Massive Parallelism**: Thousands of threads executing simultaneously
2. **Memory Bandwidth**: High-speed memory access for data-intensive tasks
3. **Integrated Graphics Pipeline**: Seamless integration with rendering
4. **Energy Efficiency**: Better performance per watt than CPU alternatives

## Metal Compute Kernel Fundamentals

### Basic Compute Kernel Structure

```metal
#include <metal_stdlib>
using namespace metal;

kernel void basicComputeKernel(
    device float* inputData [[buffer(0)]],
    device float* outputData [[buffer(1)]],
    constant uint& dataSize [[buffer(2)]],
    uint threadId [[thread_position_in_grid]]
) {
    // Check bounds
    if (threadId >= dataSize) return;
    
    // Perform computation
    outputData[threadId] = inputData[threadId] * 2.0f;
}
```

### Thread Organization Concepts

```metal
kernel void threadOrganizationExample(
    device float* data [[buffer(0)]],
    uint threadId [[thread_position_in_grid]],
    uint threadgroupId [[threadgroup_position_in_grid]],
    uint threadIdInGroup [[thread_position_in_threadgroup]],
    uint threadsPerThreadgroup [[threads_per_threadgroup]]
) {
    // Global thread index
    uint globalIndex = threadId;
    
    // Calculate 2D position from 1D index
    uint width = 1024;
    uint x = globalIndex % width;
    uint y = globalIndex / width;
    
    // Threadgroup-relative calculations
    uint groupStartIndex = threadgroupId * threadsPerThreadgroup;
    uint localIndex = threadIdInGroup;
    
    data[globalIndex] = float(x + y);
}
```

### Multi-Dimensional Thread Organization

```metal
kernel void multiDimensionalKernel(
    texture2d<float, access::read> inputTexture [[texture(0)]],
    texture2d<float, access::write> outputTexture [[texture(1)]],
    uint2 threadId [[thread_position_in_grid]]
) {
    uint2 textureSize = uint2(outputTexture.get_width(), outputTexture.get_height());
    
    if (threadId.x >= textureSize.x || threadId.y >= textureSize.y) return;
    
    float4 inputColor = inputTexture.read(threadId);
    float4 outputColor = inputColor * 0.5f;
    
    outputTexture.write(outputColor, threadId);
}
```

## Thread Synchronization and Memory Patterns

### Threadgroup Shared Memory

```metal
kernel void sharedMemoryExample(
    device float* inputData [[buffer(0)]],
    device float* outputData [[buffer(1)]],
    uint threadId [[thread_position_in_grid]],
    uint threadIdInGroup [[thread_position_in_threadgroup]],
    uint threadgroupId [[threadgroup_position_in_grid]]
) {
    // Declare shared memory
    threadgroup float sharedData[256];
    
    uint groupSize = 256;
    uint groupStartIndex = threadgroupId * groupSize;
    uint globalIndex = groupStartIndex + threadIdInGroup;
    
    // Load data into shared memory
    if (threadIdInGroup < groupSize && globalIndex < 10000) {
        sharedData[threadIdInGroup] = inputData[globalIndex];
    }
    
    // Synchronize threads in threadgroup
    threadgroup_barrier(mem_flags::mem_threadgroup);
    
    // Perform reduction in shared memory
    for (uint stride = groupSize / 2; stride > 0; stride /= 2) {
        if (threadIdInGroup < stride) {
            sharedData[threadIdInGroup] += sharedData[threadIdInGroup + stride];
        }
        threadgroup_barrier(mem_flags::mem_threadgroup);
    }
    
    // Write result
    if (threadIdInGroup == 0) {
        outputData[threadgroupId] = sharedData[0];
    }
}
```

### Memory Coalescing Patterns

```metal
// Good: Coalesced memory access
kernel void coalescedAccess(
    device float* data [[buffer(0)]],
    uint threadId [[thread_position_in_grid]]
) {
    // Threads access consecutive memory locations
    data[threadId] = data[threadId] * 2.0f;
}

// Bad: Non-coalesced memory access
kernel void nonCoalescedAccess(
    device float* data [[buffer(0)]],
    uint threadId [[thread_position_in_grid]]
) {
    // Threads access strided memory locations
    uint stride = 32;
    data[threadId * stride] = data[threadId * stride] * 2.0f;
}

// Optimized: Structure of arrays for better coalescing
struct ParticleSOA {
    device float* positionsX;
    device float* positionsY;
    device float* positionsZ;
    device float* velocitiesX;
    device float* velocitiesY;
    device float* velocitiesZ;
};

kernel void optimizedParticleUpdate(
    device ParticleSOA& particles [[buffer(0)]],
    constant float& deltaTime [[buffer(1)]],
    uint threadId [[thread_position_in_grid]]
) {
    // Coalesced access to each component
    particles.positionsX[threadId] += particles.velocitiesX[threadId] * deltaTime;
    particles.positionsY[threadId] += particles.velocitiesY[threadId] * deltaTime;
    particles.positionsZ[threadId] += particles.velocitiesZ[threadId] * deltaTime;
}
```

### Advanced Synchronization Patterns

```metal
kernel void advancedSynchronization(
    device float* data [[buffer(0)]],
    device atomic<uint>* counter [[buffer(1)]],
    uint threadId [[thread_position_in_grid]],
    uint threadIdInGroup [[thread_position_in_threadgroup]]
) {
    threadgroup atomic<uint> groupCounter;
    threadgroup float groupSum;
    
    // Initialize group-shared variables
    if (threadIdInGroup == 0) {
        atomic_store_explicit(&groupCounter, 0u, memory_order_relaxed);
        groupSum = 0.0f;
    }
    
    threadgroup_barrier(mem_flags::mem_threadgroup);
    
    // Atomic operations within threadgroup
    if (data[threadId] > 0.5f) {
        atomic_fetch_add_explicit(&groupCounter, 1u, memory_order_relaxed);
    }
    
    threadgroup_barrier(mem_flags::mem_threadgroup);
    
    // Single thread per group updates global counter
    if (threadIdInGroup == 0) {
        uint localCount = atomic_load_explicit(&groupCounter, memory_order_relaxed);
        atomic_fetch_add_explicit(counter, localCount, memory_order_relaxed);
    }
}
```

## Parallel Computing Algorithms

### Parallel Reduction

```metal
kernel void parallelReduction(
    device const float* input [[buffer(0)]],
    device float* output [[buffer(1)]],
    constant uint& inputSize [[buffer(2)]],
    uint threadId [[thread_position_in_grid]],
    uint threadIdInGroup [[thread_position_in_threadgroup]],
    uint threadgroupId [[threadgroup_position_in_grid]]
) {
    threadgroup float sharedData[256];
    
    uint groupSize = 256;
    uint globalIndex = threadgroupId * groupSize * 2 + threadIdInGroup;
    
    // Load and perform first level of reduction during load
    float sum = 0.0f;
    if (globalIndex < inputSize) {
        sum += input[globalIndex];
    }
    if (globalIndex + groupSize < inputSize) {
        sum += input[globalIndex + groupSize];
    }
    
    sharedData[threadIdInGroup] = sum;
    threadgroup_barrier(mem_flags::mem_threadgroup);
    
    // Parallel reduction in shared memory
    for (uint stride = groupSize / 2; stride > 0; stride >>= 1) {
        if (threadIdInGroup < stride) {
            sharedData[threadIdInGroup] += sharedData[threadIdInGroup + stride];
        }
        threadgroup_barrier(mem_flags::mem_threadgroup);
    }
    
    // Write result
    if (threadIdInGroup == 0) {
        output[threadgroupId] = sharedData[0];
    }
}
```

### Parallel Scan (Prefix Sum)

```metal
kernel void parallelScan(
    device float* data [[buffer(0)]],
    constant uint& dataSize [[buffer(1)]],
    uint threadId [[thread_position_in_grid]],
    uint threadIdInGroup [[thread_position_in_threadgroup]]
) {
    threadgroup float temp[256];
    
    uint groupSize = 256;
    uint pout = 0, pin = 1;
    
    // Load data
    temp[threadIdInGroup] = (threadId < dataSize) ? data[threadId] : 0.0f;
    threadgroup_barrier(mem_flags::mem_threadgroup);
    
    // Up-sweep phase
    for (uint offset = 1; offset < groupSize; offset *= 2) {
        pout = 1 - pout;
        pin = 1 - pout;
        
        if (threadIdInGroup >= offset) {
            temp[pout * groupSize + threadIdInGroup] = 
                temp[pin * groupSize + threadIdInGroup] + 
                temp[pin * groupSize + threadIdInGroup - offset];
        } else {
            temp[pout * groupSize + threadIdInGroup] = 
                temp[pin * groupSize + threadIdInGroup];
        }
        
        threadgroup_barrier(mem_flags::mem_threadgroup);
    }
    
    // Store result
    if (threadId < dataSize) {
        data[threadId] = temp[pout * groupSize + threadIdInGroup];
    }
}
```

### Sorting Algorithms

```metal
// Bitonic sort implementation
kernel void bitonicSort(
    device float* data [[buffer(0)]],
    constant uint& stage [[buffer(1)]],
    constant uint& passOfStage [[buffer(2)]],
    uint threadId [[thread_position_in_grid]]
) {
    uint pairDistance = 1 << (stage - passOfStage);
    uint blockWidth = 2 * pairDistance;
    
    uint leftId = (threadId % pairDistance) + (threadId / pairDistance) * blockWidth;
    uint rightId = leftId + pairDistance;
    
    uint ascending = (threadId / (1 << stage)) % 2;
    
    float leftElement = data[leftId];
    float rightElement = data[rightId];
    
    bool swap = (leftElement > rightElement) == bool(ascending);
    
    if (swap) {
        data[leftId] = rightElement;
        data[rightId] = leftElement;
    }
}

// Radix sort for integers
kernel void radixSortPass(
    device uint* input [[buffer(0)]],
    device uint* output [[buffer(1)]],
    device uint* histogram [[buffer(2)]],
    constant uint& bit [[buffer(3)]],
    constant uint& dataSize [[buffer(4)]],
    uint threadId [[thread_position_in_grid]]
) {
    if (threadId >= dataSize) return;
    
    uint value = input[threadId];
    uint digit = (value >> bit) & 1;
    
    // Find position in output array
    uint position = threadId;
    if (digit == 0) {
        // Count zeros before this position
        for (uint i = 0; i < threadId; i++) {
            if (((input[i] >> bit) & 1) == 0) {
                position = i;
                break;
            }
        }
    } else {
        // Count ones and place after zeros
        position = histogram[0]; // Number of zeros
        for (uint i = 0; i < threadId; i++) {
            if (((input[i] >> bit) & 1) == 1) {
                position++;
            }
        }
    }
    
    output[position] = value;
}
```

## Particle System Implementation

### Basic Particle Structure

```metal
struct Particle {
    float3 position;
    float3 velocity;
    float3 acceleration;
    float life;
    float maxLife;
    float size;
    float4 color;
};

struct ParticleSystemParams {
    float3 gravity;
    float deltaTime;
    float3 emitterPosition;
    float emissionRate;
    uint maxParticles;
    float particleLifespan;
    float3 windForce;
    float damping;
};
```

### Particle Update Kernel

```metal
kernel void updateParticles(
    device Particle* particles [[buffer(0)]],
    constant ParticleSystemParams& params [[buffer(1)]],
    device atomic<uint>* aliveCount [[buffer(2)]],
    uint threadId [[thread_position_in_grid]]
) {
    if (threadId >= params.maxParticles) return;
    
    device Particle& particle = particles[threadId];
    
    // Skip dead particles
    if (particle.life <= 0.0f) return;
    
    // Update life
    particle.life -= params.deltaTime;
    
    if (particle.life <= 0.0f) {
        // Particle died
        return;
    }
    
    // Physics integration
    float3 totalForce = params.gravity + params.windForce;
    particle.acceleration = totalForce;
    
    // Verlet integration
    particle.velocity += particle.acceleration * params.deltaTime;
    particle.velocity *= params.damping;
    particle.position += particle.velocity * params.deltaTime;
    
    // Update visual properties
    float lifeRatio = particle.life / particle.maxLife;
    particle.color.a = lifeRatio;
    particle.size *= 0.999f; // Gradually shrink
    
    // Collision with ground
    if (particle.position.y < 0.0f) {
        particle.position.y = 0.0f;
        particle.velocity.y = -particle.velocity.y * 0.7f; // Bounce with energy loss
    }
    
    // Increment alive counter
    atomic_fetch_add_explicit(aliveCount, 1u, memory_order_relaxed);
}
```

### Particle Emission System

```metal
kernel void emitParticles(
    device Particle* particles [[buffer(0)]],
    constant ParticleSystemParams& params [[buffer(1)]],
    device uint* deadParticleIndices [[buffer(2)]],
    device atomic<uint>* deadParticleCount [[buffer(3)]],
    constant uint& particlesToEmit [[buffer(4)]],
    uint threadId [[thread_position_in_grid]]
) {
    if (threadId >= particlesToEmit) return;
    
    // Find dead particle to reuse
    uint deadCount = atomic_load_explicit(deadParticleCount, memory_order_relaxed);
    if (threadId >= deadCount) return;
    
    uint particleIndex = deadParticleIndices[threadId];
    device Particle& particle = particles[particleIndex];
    
    // Initialize particle
    particle.position = params.emitterPosition;
    
    // Random velocity using thread ID as seed
    float3 randomDir = normalize(hash33(float(threadId)) - 0.5f);
    particle.velocity = randomDir * mix(2.0f, 8.0f, hash11(float(threadId + 1000)));
    
    particle.acceleration = float3(0.0f);
    particle.life = params.particleLifespan * mix(0.8f, 1.2f, hash11(float(threadId + 2000)));
    particle.maxLife = particle.life;
    particle.size = mix(0.1f, 0.3f, hash11(float(threadId + 3000)));
    
    // Random color
    particle.color = float4(
        mix(0.8f, 1.0f, hash11(float(threadId + 4000))),
        mix(0.4f, 0.8f, hash11(float(threadId + 5000))),
        mix(0.0f, 0.2f, hash11(float(threadId + 6000))),
        1.0f
    );
}
```

### Advanced Particle Features

```metal
// GPU-based collision detection
kernel void particleCollision(
    device Particle* particles [[buffer(0)]],
    constant uint& particleCount [[buffer(1)]],
    constant float& collisionRadius [[buffer(2)]],
    uint threadId [[thread_position_in_grid]]
) {
    if (threadId >= particleCount) return;
    
    device Particle& particleA = particles[threadId];
    if (particleA.life <= 0.0f) return;
    
    // Check collision with other particles
    for (uint i = threadId + 1; i < particleCount; i++) {
        device Particle& particleB = particles[i];
        if (particleB.life <= 0.0f) continue;
        
        float3 delta = particleB.position - particleA.position;
        float distance = length(delta);
        float minDistance = collisionRadius * (particleA.size + particleB.size);
        
        if (distance < minDistance && distance > 0.001f) {
            // Collision response
            float3 normal = normalize(delta);
            float overlap = minDistance - distance;
            
            // Separate particles
            float3 separation = normal * overlap * 0.5f;
            particleA.position -= separation;
            particleB.position += separation;
            
            // Elastic collision response
            float3 relativeVelocity = particleB.velocity - particleA.velocity;
            float velocityProjection = dot(relativeVelocity, normal);
            
            if (velocityProjection < 0.0f) {
                float3 impulse = normal * velocityProjection;
                particleA.velocity += impulse;
                particleB.velocity -= impulse;
            }
        }
    }
}

// Spatial partitioning for optimization
struct SpatialGrid {
    device uint* cellStart [[buffer(0)]];
    device uint* cellEnd [[buffer(1)]];
    device uint* particleIndices [[buffer(2)]];
    uint3 gridDimensions;
    float3 gridMin;
    float cellSize;
};

kernel void buildSpatialGrid(
    device const Particle* particles [[buffer(0)]],
    device SpatialGrid& grid [[buffer(1)]],
    constant uint& particleCount [[buffer(2)]],
    uint threadId [[thread_position_in_grid]]
) {
    if (threadId >= particleCount) return;
    
    float3 position = particles[threadId].position;
    uint3 cellCoord = uint3((position - grid.gridMin) / grid.cellSize);
    
    // Clamp to grid bounds
    cellCoord = min(cellCoord, grid.gridDimensions - 1);
    
    uint cellIndex = cellCoord.x + 
                    cellCoord.y * grid.gridDimensions.x + 
                    cellCoord.z * grid.gridDimensions.x * grid.gridDimensions.y;
    
    // Store particle index in grid
    grid.particleIndices[threadId] = (cellIndex << 16) | threadId;
}
```

## Image Processing with Compute Shaders

### Basic Image Operations

```metal
// Gaussian blur implementation
kernel void gaussianBlur(
    texture2d<float, access::read> inputTexture [[texture(0)]],
    texture2d<float, access::write> outputTexture [[texture(1)]],
    constant float& sigma [[buffer(0)]],
    uint2 threadId [[thread_position_in_grid]]
) {
    uint2 textureSize = uint2(outputTexture.get_width(), outputTexture.get_height());
    if (threadId.x >= textureSize.x || threadId.y >= textureSize.y) return;
    
    int radius = int(ceil(3.0 * sigma));
    float4 sum = float4(0.0);
    float weightSum = 0.0;
    
    for (int dy = -radius; dy <= radius; dy++) {
        for (int dx = -radius; dx <= radius; dx++) {
            int2 samplePos = int2(threadId) + int2(dx, dy);
            
            // Clamp to texture bounds
            samplePos = clamp(samplePos, int2(0), int2(textureSize) - 1);
            
            float distance = length(float2(dx, dy));
            float weight = exp(-(distance * distance) / (2.0 * sigma * sigma));
            
            float4 color = inputTexture.read(uint2(samplePos));
            sum += color * weight;
            weightSum += weight;
        }
    }
    
    outputTexture.write(sum / weightSum, threadId);
}

// Edge detection using Sobel operator
kernel void sobelEdgeDetection(
    texture2d<float, access::read> inputTexture [[texture(0)]],
    texture2d<float, access::write> outputTexture [[texture(1)]],
    uint2 threadId [[thread_position_in_grid]]
) {
    uint2 textureSize = uint2(outputTexture.get_width(), outputTexture.get_height());
    if (threadId.x >= textureSize.x || threadId.y >= textureSize.y) return;
    
    // Sobel X kernel
    int3 sobelX[3] = {
        int3(-1, 0, 1),
        int3(-2, 0, 2),
        int3(-1, 0, 1)
    };
    
    // Sobel Y kernel
    int3 sobelY[3] = {
        int3(-1, -2, -1),
        int3( 0,  0,  0),
        int3( 1,  2,  1)
    };
    
    float gx = 0.0, gy = 0.0;
    
    for (int y = 0; y < 3; y++) {
        for (int x = 0; x < 3; x++) {
            int2 samplePos = int2(threadId) + int2(x - 1, y - 1);
            samplePos = clamp(samplePos, int2(0), int2(textureSize) - 1);
            
            float intensity = dot(inputTexture.read(uint2(samplePos)).rgb, float3(0.299, 0.587, 0.114));
            
            gx += intensity * float(sobelX[y][x]);
            gy += intensity * float(sobelY[y][x]);
        }
    }
    
    float magnitude = sqrt(gx * gx + gy * gy);
    outputTexture.write(float4(magnitude, magnitude, magnitude, 1.0), threadId);
}
```

### Advanced Image Processing

```metal
// Bilateral filter for noise reduction while preserving edges
kernel void bilateralFilter(
    texture2d<float, access::read> inputTexture [[texture(0)]],
    texture2d<float, access::write> outputTexture [[texture(1)]],
    constant float& spatialSigma [[buffer(0)]],
    constant float& intensitySigma [[buffer(1)]],
    uint2 threadId [[thread_position_in_grid]]
) {
    uint2 textureSize = uint2(outputTexture.get_width(), outputTexture.get_height());
    if (threadId.x >= textureSize.x || threadId.y >= textureSize.y) return;
    
    int radius = int(ceil(3.0 * spatialSigma));
    float4 centerColor = inputTexture.read(threadId);
    
    float4 filteredColor = float4(0.0);
    float totalWeight = 0.0;
    
    for (int dy = -radius; dy <= radius; dy++) {
        for (int dx = -radius; dx <= radius; dx++) {
            int2 samplePos = int2(threadId) + int2(dx, dy);
            samplePos = clamp(samplePos, int2(0), int2(textureSize) - 1);
            
            float4 sampleColor = inputTexture.read(uint2(samplePos));
            
            // Spatial weight
            float spatialDistance = length(float2(dx, dy));
            float spatialWeight = exp(-(spatialDistance * spatialDistance) / 
                                    (2.0 * spatialSigma * spatialSigma));
            
            // Intensity weight
            float intensityDistance = length(sampleColor.rgb - centerColor.rgb);
            float intensityWeight = exp(-(intensityDistance * intensityDistance) / 
                                      (2.0 * intensitySigma * intensitySigma));
            
            float weight = spatialWeight * intensityWeight;
            
            filteredColor += sampleColor * weight;
            totalWeight += weight;
        }
    }
    
    outputTexture.write(filteredColor / totalWeight, threadId);
}

// Histogram equalization
kernel void computeHistogram(
    texture2d<float, access::read> inputTexture [[texture(0)]],
    device atomic<uint>* histogram [[buffer(0)]],
    uint2 threadId [[thread_position_in_grid]]
) {
    uint2 textureSize = uint2(inputTexture.get_width(), inputTexture.get_height());
    if (threadId.x >= textureSize.x || threadId.y >= textureSize.y) return;
    
    float4 color = inputTexture.read(threadId);
    float luminance = dot(color.rgb, float3(0.299, 0.587, 0.114));
    
    uint bin = uint(clamp(luminance * 255.0, 0.0, 255.0));
    atomic_fetch_add_explicit(&histogram[bin], 1u, memory_order_relaxed);
}
```

## Performance Optimization Techniques

### Memory Access Optimization

```swift
class ComputeOptimizer {
    // Optimize buffer allocation for different access patterns
    func createOptimizedBuffer(device: MTLDevice, size: Int, accessPattern: AccessPattern) -> MTLBuffer? {
        let options: MTLResourceOptions
        
        switch accessPattern {
        case .sequential:
            options = [.storageModeShared]
        case .random:
            options = [.storageModePrivate]
        case .writeOnly:
            options = [.storageModePrivate, .hazardTrackingModeUntracked]
        case .readWrite:
            options = [.storageModeShared]
        }
        
        return device.makeBuffer(length: size, options: options)
    }
    
    // Calculate optimal threadgroup size
    func calculateOptimalThreadgroupSize(pipelineState: MTLComputePipelineState, 
                                       dataSize: Int) -> MTLSize {
        let maxThreadsPerGroup = pipelineState.maxTotalThreadsPerThreadgroup
        let threadExecutionWidth = pipelineState.threadExecutionWidth
        
        // Prefer multiples of thread execution width
        var threadsPerGroup = min(256, maxThreadsPerGroup)
        threadsPerGroup = (threadsPerGroup / threadExecutionWidth) * threadExecutionWidth
        
        return MTLSize(width: threadsPerGroup, height: 1, depth: 1)
    }
}

enum AccessPattern {
    case sequential
    case random
    case writeOnly
    case readWrite
}
```

### Compute Pipeline Optimization

```metal
// Optimized matrix multiplication using shared memory
kernel void optimizedMatrixMultiply(
    device const float* matrixA [[buffer(0)]],
    device const float* matrixB [[buffer(1)]],
    device float* matrixC [[buffer(2)]],
    constant uint& N [[buffer(3)]],
    uint2 threadId [[thread_position_in_grid]],
    uint2 threadIdInGroup [[thread_position_in_threadgroup]]
) {
    constexpr uint TILE_SIZE = 16;
    threadgroup float tileA[TILE_SIZE][TILE_SIZE];
    threadgroup float tileB[TILE_SIZE][TILE_SIZE];
    
    uint row = threadId.y;
    uint col = threadId.x;
    
    float sum = 0.0f;
    
    // Loop over tiles
    for (uint tile = 0; tile < (N + TILE_SIZE - 1) / TILE_SIZE; ++tile) {
        // Load tile into shared memory
        uint tileRow = tile * TILE_SIZE + threadIdInGroup.y;
        uint tileCol = tile * TILE_SIZE + threadIdInGroup.x;
        
        tileA[threadIdInGroup.y][threadIdInGroup.x] = 
            (row < N && tileCol < N) ? matrixA[row * N + tileCol] : 0.0f;
        
        tileB[threadIdInGroup.y][threadIdInGroup.x] = 
            (tileRow < N && col < N) ? matrixB[tileRow * N + col] : 0.0f;
        
        threadgroup_barrier(mem_flags::mem_threadgroup);
        
        // Compute partial sum
        for (uint k = 0; k < TILE_SIZE; ++k) {
            sum += tileA[threadIdInGroup.y][k] * tileB[k][threadIdInGroup.x];
        }
        
        threadgroup_barrier(mem_flags::mem_threadgroup);
    }
    
    // Write result
    if (row < N && col < N) {
        matrixC[row * N + col] = sum;
    }
}
```

### Resource Management

```swift
class ComputeResourceManager {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    private var bufferPool: [MTLBuffer] = []
    private var texturePool: [MTLTexture] = []
    
    init(device: MTLDevice) {
        self.device = device
        self.commandQueue = device.makeCommandQueue()!
        setupResourcePools()
    }
    
    private func setupResourcePools() {
        // Pre-allocate common buffer sizes
        let commonSizes = [1024, 4096, 16384, 65536, 262144, 1048576]
        
        for size in commonSizes {
            for _ in 0..<4 {
                if let buffer = device.makeBuffer(length: size, options: .storageModeShared) {
                    bufferPool.append(buffer)
                }
            }
        }
    }
    
    func acquireBuffer(minimumSize: Int) -> MTLBuffer? {
        // Find suitable buffer from pool
        for (index, buffer) in bufferPool.enumerated() {
            if buffer.length >= minimumSize {
                return bufferPool.remove(at: index)
            }
        }
        
        // Create new buffer if none available
        return device.makeBuffer(length: minimumSize, options: .storageModeShared)
    }
    
    func releaseBuffer(_ buffer: MTLBuffer) {
        // Return buffer to pool
        bufferPool.append(buffer)
        
        // Limit pool size
        if bufferPool.count > 50 {
            bufferPool.sort { $0.length < $1.length }
            bufferPool = Array(bufferPool.suffix(50))
        }
    }
    
    func executeCompute(with descriptor: ComputeTaskDescriptor) {
        guard let commandBuffer = commandQueue.makeCommandBuffer(),
              let computeEncoder = commandBuffer.makeComputeCommandEncoder() else {
            return
        }
        
        // Set up compute pass
        computeEncoder.setComputePipelineState(descriptor.pipelineState)
        
        for (index, buffer) in descriptor.buffers.enumerated() {
            computeEncoder.setBuffer(buffer, offset: 0, index: index)
        }
        
        for (index, texture) in descriptor.textures.enumerated() {
            computeEncoder.setTexture(texture, index: index)
        }
        
        // Dispatch compute work
        let threadgroupSize = descriptor.threadgroupSize
        let threadgroupCount = MTLSize(
            width: (descriptor.workSize.width + threadgroupSize.width - 1) / threadgroupSize.width,
            height: (descriptor.workSize.height + threadgroupSize.height - 1) / threadgroupSize.height,
            depth: (descriptor.workSize.depth + threadgroupSize.depth - 1) / threadgroupSize.depth
        )
        
        computeEncoder.dispatchThreadgroups(threadgroupCount, threadsPerThreadgroup: threadgroupSize)
        computeEncoder.endEncoding()
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
    }
}

struct ComputeTaskDescriptor {
    let pipelineState: MTLComputePipelineState
    let buffers: [MTLBuffer]
    let textures: [MTLTexture]
    let workSize: MTLSize
    let threadgroupSize: MTLSize
}
```

## Debugging and Profiling

### Compute Shader Debugging

```swift
class ComputeDebugger {
    private let device: MTLDevice
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func debugComputeExecution(
        pipelineState: MTLComputePipelineState,
        buffers: [MTLBuffer],
        workSize: MTLSize,
        threadgroupSize: MTLSize
    ) {
        // Enable GPU debugging
        let commandQueue = device.makeCommandQueue()!
        let commandBuffer = commandQueue.makeCommandBuffer()!
        
        // Add debug signposts
        commandBuffer.pushDebugGroup("Compute Kernel Execution")
        
        let computeEncoder = commandBuffer.makeComputeCommandEncoder()!
        computeEncoder.setComputePipelineState(pipelineState)
        
        for (index, buffer) in buffers.enumerated() {
            computeEncoder.setBuffer(buffer, offset: 0, index: index)
            print("Buffer \(index): size=\(buffer.length), options=\(buffer.resourceOptions)")
        }
        
        // Calculate dispatch parameters
        let threadgroupCount = MTLSize(
            width: (workSize.width + threadgroupSize.width - 1) / threadgroupSize.width,
            height: (workSize.height + threadgroupSize.height - 1) / threadgroupSize.height,
            depth: (workSize.depth + threadgroupSize.depth - 1) / threadgroupSize.depth
        )
        
        print("Dispatching: \(threadgroupCount) threadgroups of \(threadgroupSize) threads")
        print("Total threads: \(threadgroupCount.width * threadgroupCount.height * threadgroupCount.depth * threadgroupSize.width * threadgroupSize.height * threadgroupSize.depth)")
        
        computeEncoder.dispatchThreadgroups(threadgroupCount, threadsPerThreadgroup: threadgroupSize)
        computeEncoder.endEncoding()
        
        commandBuffer.popDebugGroup()
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        if commandBuffer.error != nil {
            print("Compute execution error: \(commandBuffer.error!)")
        }
    }
}
```

### Performance Profiling

```metal
// Add timing markers to compute shaders
kernel void timedComputeKernel(
    device const float* input [[buffer(0)]],
    device float* output [[buffer(1)]],
    device uint* timing [[buffer(2)]],
    uint threadId [[thread_position_in_grid]]
) {
    // Record start time (approximate)
    uint startTime = threadId; // Simplified timing
    
    // Perform computation
    float result = 0.0f;
    for (int i = 0; i < 1000; i++) {
        result += sin(input[threadId] + float(i));
    }
    output[threadId] = result;
    
    // Record end time
    timing[threadId] = startTime;
}
```

## Integration with Graphics Pipeline

### Compute-Graphics Interop

```swift
class ComputeGraphicsIntegration {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    
    init(device: MTLDevice) {
        self.device = device
        self.commandQueue = device.makeCommandQueue()!
    }
    
    func renderWithCompute(
        computePipeline: MTLComputePipelineState,
        renderPipeline: MTLRenderPipelineState,
        vertexBuffer: MTLBuffer,
        computeBuffer: MTLBuffer
    ) {
        
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return }
        
        // Compute pass
        if let computeEncoder = commandBuffer.makeComputeCommandEncoder() {
            computeEncoder.setComputePipelineState(computePipeline)
            computeEncoder.setBuffer(computeBuffer, offset: 0, index: 0)
            computeEncoder.setBuffer(vertexBuffer, offset: 0, index: 1)
            
            let threadgroupSize = MTLSize(width: 64, height: 1, depth: 1)
            let threadgroupCount = MTLSize(width: (vertexBuffer.length / 64 + 63) / 64, height: 1, depth: 1)
            
            computeEncoder.dispatchThreadgroups(threadgroupCount, threadsPerThreadgroup: threadgroupSize)
            computeEncoder.endEncoding()
        }
        
        // Render pass
        let renderPassDescriptor = MTLRenderPassDescriptor()
        // Configure render pass...
        
        if let renderEncoder = commandBuffer.makeRenderCommandEncoder(descriptor: renderPassDescriptor) {
            renderEncoder.setRenderPipelineState(renderPipeline)
            renderEncoder.setVertexBuffer(vertexBuffer, offset: 0, index: 0)
            
            // Draw geometry updated by compute shader
            renderEncoder.drawPrimitives(type: .point, vertexStart: 0, vertexCount: vertexBuffer.length / MemoryLayout<Float>.stride)
            renderEncoder.endEncoding()
        }
        
        commandBuffer.commit()
    }
}
```

## Practical Exercises

### Exercise 1: Parallel Array Processing

Implement a compute shader that performs element-wise operations on arrays:

```metal
kernel void arrayOperations(
    device const float* inputA [[buffer(0)]],
    device const float* inputB [[buffer(1)]],
    device float* output [[buffer(2)]],
    constant uint& operation [[buffer(3)]],
    constant uint& arraySize [[buffer(4)]],
    uint threadId [[thread_position_in_grid]]
) {
    // TODO: Implement different operations based on 'operation' parameter
    // 0: Add, 1: Multiply, 2: Dot product, 3: Cross product
    
    if (threadId >= arraySize) return;
    
    switch (operation) {
        case 0:
            // TODO: Implement addition
            break;
        case 1:
            // TODO: Implement multiplication
            break;
        // Add more cases
    }
}
```

### Exercise 2: Conway's Game of Life

Implement Conway's Game of Life using compute shaders:

```metal
kernel void gameOfLife(
    texture2d<uint, access::read> currentState [[texture(0)]],
    texture2d<uint, access::write> nextState [[texture(1)]],
    uint2 threadId [[thread_position_in_grid]]
) {
    // TODO: Implement Game of Life rules
    // 1. Count living neighbors
    // 2. Apply rules:
    //    - Living cell with 2-3 neighbors survives
    //    - Dead cell with exactly 3 neighbors becomes alive
    //    - All other cells die or remain dead
}
```

### Exercise 3: N-Body Simulation

Create an N-body gravitational simulation:

```metal
struct Body {
    float3 position;
    float3 velocity;
    float mass;
};

kernel void nBodySimulation(
    device Body* bodies [[buffer(0)]],
    constant uint& bodyCount [[buffer(1)]],
    constant float& deltaTime [[buffer(2)]],
    constant float& G [[buffer(3)]], // Gravitational constant
    uint threadId [[thread_position_in_grid]]
) {
    // TODO: Implement N-body physics
    // 1. Calculate gravitational forces from all other bodies
    // 2. Update velocity based on acceleration
    // 3. Update position based on velocity
}
```

## Real-World Applications

### Scientific Computing

1. **Fluid Dynamics**: CFD simulations using compute shaders
2. **Weather Modeling**: Large-scale atmospheric simulations
3. **Molecular Dynamics**: Protein folding and chemical reactions
4. **Astrophysics**: Galaxy formation and stellar evolution

### Machine Learning

1. **Neural Networks**: Forward and backward propagation
2. **Computer Vision**: Image classification and object detection
3. **Natural Language Processing**: Text analysis and generation
4. **Reinforcement Learning**: Game AI and robotics

### Computer Graphics

1. **Procedural Generation**: Terrain, vegetation, and texture synthesis
2. **Physics Simulation**: Cloth, fluid, and rigid body dynamics
3. **Post-Processing**: Advanced image filters and effects
4. **Ray Tracing**: Lighting and reflection calculations

## Advanced Topics

### GPU Memory Architecture

```metal
// Example of using different memory types effectively
kernel void memoryHierarchyExample(
    device const float* globalInput [[buffer(0)]],
    device float* globalOutput [[buffer(1)]],
    constant float& multiplier [[buffer(2)]], // Constant memory
    uint threadId [[thread_position_in_grid]],
    uint threadIdInGroup [[thread_position_in_threadgroup]]
) {
    // Threadgroup (shared) memory
    threadgroup float sharedData[256];
    
    // Private (register) memory
    float localSum = 0.0f;
    
    // Load from global to shared memory (coalesced)
    sharedData[threadIdInGroup] = globalInput[threadId];
    threadgroup_barrier(mem_flags::mem_threadgroup);
    
    // Process data in shared memory
    for (uint i = 0; i < 256; i++) {
        localSum += sharedData[i] * multiplier; // Use constant memory
    }
    
    // Write back to global memory
    globalOutput[threadId] = localSum;
}
```

### Asynchronous Compute

```swift
class AsyncComputeManager {
    private let computeQueue: MTLCommandQueue
    private let renderQueue: MTLCommandQueue
    
    init(device: MTLDevice) {
        self.computeQueue = device.makeCommandQueue()!
        self.renderQueue = device.makeCommandQueue()!
    }
    
    func executeAsyncCompute() {
        // Create compute work that runs parallel to rendering
        let computeBuffer = computeQueue.makeCommandBuffer()!
        let renderBuffer = renderQueue.makeCommandBuffer()!
        
        // Set up compute work
        if let computeEncoder = computeBuffer.makeComputeCommandEncoder() {
            // Configure compute pass
            computeEncoder.endEncoding()
        }
        
        // Set up render work
        // Configure render pass
        
        // Submit both command buffers
        computeBuffer.commit()
        renderBuffer.commit()
        
        // Wait for completion or use completion handlers
        computeBuffer.waitUntilCompleted()
        renderBuffer.waitUntilCompleted()
    }
}
```

## Summary

This comprehensive lesson covered GPU computing with Metal compute shaders:

1. **Compute kernel architecture** provides massively parallel processing capabilities
2. **Thread organization** and synchronization enable efficient parallel algorithms
3. **Memory access patterns** are crucial for achieving optimal performance
4. **Particle systems** demonstrate real-world physics simulation applications
5. **Image processing** showcases the power of GPU-accelerated algorithms
6. **Performance optimization** techniques ensure maximum GPU utilization
7. **Integration patterns** connect compute work with graphics rendering

These concepts form the foundation for modern GPU computing applications, from scientific simulations to machine learning and advanced graphics effects. The next lesson will explore post-processing and image effects, building on the compute shader knowledge gained here.