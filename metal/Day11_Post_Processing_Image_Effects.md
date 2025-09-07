# Day 11: Post-Processing & Image Effects

## Learning Objectives

By the end of this lesson, you will be able to:

1. **Design and implement post-processing pipelines** for modern graphics applications
2. **Create advanced screen-space effects** including reflections, ambient occlusion, and lighting
3. **Master render-to-texture workflows** and multi-pass rendering techniques
4. **Implement tone mapping and HDR rendering** for realistic image presentation
5. **Develop bloom, depth of field, and motion blur effects** for cinematic quality
6. **Optimize post-processing performance** through efficient GPU utilization
7. **Implement anti-aliasing techniques** for high-quality rendering
8. **Debug and profile** complex post-processing chains

## Introduction to Post-Processing

Post-processing refers to image manipulation techniques applied to rendered frames after the initial geometry rendering pass. These effects enhance visual quality, create stylistic appearances, and simulate camera and film characteristics.

### Post-Processing Pipeline Overview

A typical post-processing pipeline consists of:

1. **Scene Rendering** - Primary geometry and lighting
2. **G-Buffer Generation** - Geometric and material data
3. **Screen-Space Effects** - SSAO, SSR, lighting effects
4. **Tone Mapping** - HDR to LDR conversion
5. **Color Grading** - Artistic color manipulation
6. **Anti-Aliasing** - Edge smoothing techniques
7. **Final Composition** - Combining all effects

### Render-to-Texture Fundamentals

```swift
class RenderTargetManager {
    private let device: MTLDevice
    private var renderTargets: [String: MTLTexture] = [:]
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func createRenderTarget(name: String, width: Int, height: Int, 
                          pixelFormat: MTLPixelFormat, mipmapped: Bool = false) -> MTLTexture? {
        let descriptor = MTLTextureDescriptor.texture2DDescriptor(
            pixelFormat: pixelFormat,
            width: width,
            height: height,
            mipmapped: mipmapped
        )
        
        descriptor.usage = [.renderTarget, .shaderRead, .shaderWrite]
        descriptor.storageMode = .private
        
        guard let texture = device.makeTexture(descriptor: descriptor) else { return nil }
        texture.label = name
        renderTargets[name] = texture
        
        return texture
    }
    
    func getRenderTarget(name: String) -> MTLTexture? {
        return renderTargets[name]
    }
    
    func createHDRRenderTarget(name: String, width: Int, height: Int) -> MTLTexture? {
        return createRenderTarget(name: name, width: width, height: height, pixelFormat: .rgba16Float)
    }
    
    func createDepthTarget(name: String, width: Int, height: Int) -> MTLTexture? {
        return createRenderTarget(name: name, width: width, height: height, pixelFormat: .depth32Float)
    }
}
```

## Screen-Space Effects

### Screen-Space Ambient Occlusion (SSAO)

SSAO approximates ambient occlusion by sampling the depth buffer in screen space.

```metal
#include <metal_stdlib>
using namespace metal;

struct SSAOUniforms {
    float4x4 projectionMatrix;
    float4x4 viewMatrix;
    float radius;
    float intensity;
    float bias;
    int sampleCount;
    float2 noiseScale;
    float2 screenSize;
};

// Generate sample hemisphere
constant float3 ssaoSamples[64] = {
    // Pre-computed hemisphere samples
    float3( 0.04977, -0.04471,  0.04996),
    float3( 0.01457, -0.01285,  0.01423),
    float3(-0.04065, -0.01320,  0.03738),
    // ... more samples
};

fragment float4 ssaoFragment(
    VertexOutput input [[stage_in]],
    texture2d<float> gBufferDepth [[texture(0)]],
    texture2d<float> gBufferNormal [[texture(1)]],
    texture2d<float> noiseTexture [[texture(2)]],
    sampler textureSampler [[sampler(0)]],
    constant SSAOUniforms& uniforms [[buffer(0)]]
) {
    
    float2 screenUV = input.texCoord;
    
    // Sample depth and reconstruct world position
    float depth = gBufferDepth.sample(textureSampler, screenUV).r;
    
    // Reconstruct world position from depth
    float4 clipSpacePos = float4(screenUV * 2.0 - 1.0, depth, 1.0);
    clipSpacePos.y *= -1.0; // Flip Y for Metal coordinate system
    
    float4x4 invProjection = inverse(uniforms.projectionMatrix);
    float4 viewSpacePos = invProjection * clipSpacePos;
    viewSpacePos /= viewSpacePos.w;
    
    float3 fragPos = viewSpacePos.xyz;
    
    // Sample normal from G-buffer
    float3 normal = normalize(gBufferNormal.sample(textureSampler, screenUV).xyz * 2.0 - 1.0);
    normal = (uniforms.viewMatrix * float4(normal, 0.0)).xyz;
    
    // Sample noise
    float2 noiseCoord = screenUV * uniforms.noiseScale;
    float3 randomVec = noiseTexture.sample(textureSampler, noiseCoord).xyz;
    
    // Create TBN matrix
    float3 tangent = normalize(randomVec - normal * dot(randomVec, normal));
    float3 bitangent = cross(normal, tangent);
    float3x3 TBN = float3x3(tangent, bitangent, normal);
    
    float occlusion = 0.0;
    for (int i = 0; i < uniforms.sampleCount && i < 64; i++) {
        // Get sample position
        float3 sample = TBN * ssaoSamples[i];
        sample = fragPos + sample * uniforms.radius;
        
        // Project sample position
        float4 offset = uniforms.projectionMatrix * float4(sample, 1.0);
        offset.xyz /= offset.w;
        offset.xy = offset.xy * 0.5 + 0.5;
        offset.y = 1.0 - offset.y; // Flip Y
        
        // Get sample depth
        float sampleDepth = gBufferDepth.sample(textureSampler, offset.xy).r;
        
        // Reconstruct sample position
        float4 sampleClipPos = float4(offset.xy * 2.0 - 1.0, sampleDepth, 1.0);
        sampleClipPos.y *= -1.0;
        float4 sampleViewPos = invProjection * sampleClipPos;
        sampleViewPos /= sampleViewPos.w;
        
        // Range check and accumulate
        float rangeCheck = smoothstep(0.0, 1.0, uniforms.radius / abs(fragPos.z - sampleViewPos.z));
        occlusion += (sampleViewPos.z >= sample.z + uniforms.bias ? 1.0 : 0.0) * rangeCheck;
    }
    
    occlusion = 1.0 - (occlusion / float(uniforms.sampleCount));
    occlusion = pow(occlusion, uniforms.intensity);
    
    return float4(occlusion, occlusion, occlusion, 1.0);
}

// SSAO blur pass
fragment float4 ssaoBlurFragment(
    VertexOutput input [[stage_in]],
    texture2d<float> ssaoTexture [[texture(0)]],
    sampler textureSampler [[sampler(0)]]
) {
    float2 texelSize = 1.0 / float2(ssaoTexture.get_width(), ssaoTexture.get_height());
    float result = 0.0;
    
    for (int x = -2; x <= 2; ++x) {
        for (int y = -2; y <= 2; ++y) {
            float2 offset = float2(float(x), float(y)) * texelSize;
            result += ssaoTexture.sample(textureSampler, input.texCoord + offset).r;
        }
    }
    
    result /= 25.0; // 5x5 kernel
    return float4(result, result, result, 1.0);
}
```

### Screen-Space Reflections (SSR)

SSR creates reflections by ray marching through the depth buffer in screen space.

```metal
struct SSRUniforms {
    float4x4 projectionMatrix;
    float4x4 viewMatrix;
    float4x4 inverseProjectionMatrix;
    float4x4 inverseViewMatrix;
    float maxRayDistance;
    float resolution;
    float thickness;
    int maxSteps;
    int binarySearchSteps;
};

fragment float4 ssrFragment(
    VertexOutput input [[stage_in]],
    texture2d<float> colorTexture [[texture(0)]],
    texture2d<float> depthTexture [[texture(1)]],
    texture2d<float> normalTexture [[texture(2)]],
    sampler linearSampler [[sampler(0)]],
    constant SSRUniforms& uniforms [[buffer(0)]]
) {
    
    float2 screenUV = input.texCoord;
    
    // Sample depth and normal
    float depth = depthTexture.sample(linearSampler, screenUV).r;
    float3 normal = normalTexture.sample(linearSampler, screenUV).xyz * 2.0 - 1.0;
    
    if (depth >= 1.0) {
        return float4(0.0); // No reflection for skybox
    }
    
    // Reconstruct world position
    float4 clipPos = float4(screenUV * 2.0 - 1.0, depth, 1.0);
    clipPos.y *= -1.0;
    
    float4 viewPos = uniforms.inverseProjectionMatrix * clipPos;
    viewPos /= viewPos.w;
    
    float4 worldPos = uniforms.inverseViewMatrix * viewPos;
    float3 worldPosition = worldPos.xyz;
    
    // Transform normal to world space
    float3 worldNormal = normalize((uniforms.inverseViewMatrix * float4(normal, 0.0)).xyz);
    
    // Calculate view direction and reflection
    float3 cameraPos = uniforms.inverseViewMatrix[3].xyz;
    float3 viewDirection = normalize(worldPosition - cameraPos);
    float3 reflectionDir = reflect(viewDirection, worldNormal);
    
    // Ray march in screen space
    float3 rayStart = viewPos.xyz;
    float3 rayDir = (uniforms.viewMatrix * float4(reflectionDir, 0.0)).xyz;
    
    float3 rayEnd = rayStart + rayDir * uniforms.maxRayDistance;
    
    // Project to screen space
    float4 rayStartProj = uniforms.projectionMatrix * float4(rayStart, 1.0);
    float4 rayEndProj = uniforms.projectionMatrix * float4(rayEnd, 1.0);
    
    rayStartProj.xyz /= rayStartProj.w;
    rayEndProj.xyz /= rayEndProj.w;
    
    rayStartProj.xy = rayStartProj.xy * 0.5 + 0.5;
    rayEndProj.xy = rayEndProj.xy * 0.5 + 0.5;
    rayStartProj.y = 1.0 - rayStartProj.y;
    rayEndProj.y = 1.0 - rayEndProj.y;
    
    float2 rayDelta = rayEndProj.xy - rayStartProj.xy;
    float rayLength = length(rayDelta);
    
    if (rayLength < 0.001) {
        return float4(0.0);
    }
    
    // Ray marching
    float2 rayStep = rayDelta / (rayLength * uniforms.resolution);
    float2 rayPos = rayStartProj.xy;
    float rayZ = rayStartProj.z;
    float rayZStep = (rayEndProj.z - rayStartProj.z) / (rayLength * uniforms.resolution);
    
    bool hit = false;
    float hitZ = 0.0;
    float2 hitUV = float2(0.0);
    
    for (int i = 0; i < uniforms.maxSteps && !hit; i++) {
        rayPos += rayStep;
        rayZ += rayZStep;
        
        if (rayPos.x < 0.0 || rayPos.x > 1.0 || rayPos.y < 0.0 || rayPos.y > 1.0) {
            break;
        }
        
        float sampledDepth = depthTexture.sample(linearSampler, rayPos).r;
        
        if (rayZ > sampledDepth) {
            // Binary search for more precision
            float2 binaryRayPos = rayPos - rayStep;
            float binaryRayZ = rayZ - rayZStep;
            float2 binaryRayStep = rayStep * 0.5;
            float binaryRayZStep = rayZStep * 0.5;
            
            for (int j = 0; j < uniforms.binarySearchSteps; j++) {
                binaryRayPos += binaryRayStep;
                binaryRayZ += binaryRayZStep;
                
                float binarySampledDepth = depthTexture.sample(linearSampler, binaryRayPos).r;
                
                if (binaryRayZ > binarySampledDepth) {
                    binaryRayPos -= binaryRayStep;
                    binaryRayZ -= binaryRayZStep;
                }
                
                binaryRayStep *= 0.5;
                binaryRayZStep *= 0.5;
            }
            
            hitZ = binaryRayZ;
            hitUV = binaryRayPos;
            hit = true;
        }
    }
    
    if (!hit) {
        return float4(0.0);
    }
    
    // Sample reflection color
    float4 reflectionColor = colorTexture.sample(linearSampler, hitUV);
    
    // Fade out reflections near screen edges
    float2 screenFade = float2(
        min(hitUV.x, 1.0 - hitUV.x),
        min(hitUV.y, 1.0 - hitUV.y)
    );
    float fadeAmount = min(screenFade.x, screenFade.y);
    fadeAmount = smoothstep(0.0, 0.1, fadeAmount);
    
    return float4(reflectionColor.rgb, fadeAmount);
}
```

### Screen-Space Global Illumination (SSGI)

A simplified approach to global illumination using screen-space data.

```metal
struct SSGIUniforms {
    float4x4 projectionMatrix;
    float4x4 viewMatrix;
    float4x4 inverseProjectionMatrix;
    float radius;
    float intensity;
    int sampleCount;
    float2 screenSize;
};

fragment float4 ssgiFragment(
    VertexOutput input [[stage_in]],
    texture2d<float> colorTexture [[texture(0)]],
    texture2d<float> depthTexture [[texture(1)]],
    texture2d<float> normalTexture [[texture(2)]],
    texture2d<float> noiseTexture [[texture(3)]],
    sampler linearSampler [[sampler(0)]],
    constant SSGIUniforms& uniforms [[buffer(0)]]
) {
    
    float2 screenUV = input.texCoord;
    
    // Sample scene data
    float depth = depthTexture.sample(linearSampler, screenUV).r;
    float3 normal = normalTexture.sample(linearSampler, screenUV).xyz * 2.0 - 1.0;
    float3 albedo = colorTexture.sample(linearSampler, screenUV).rgb;
    
    if (depth >= 1.0) {
        return float4(albedo, 1.0);
    }
    
    // Reconstruct position
    float4 clipPos = float4(screenUV * 2.0 - 1.0, depth, 1.0);
    clipPos.y *= -1.0;
    float4 viewPos = uniforms.inverseProjectionMatrix * clipPos;
    viewPos /= viewPos.w;
    
    float3 fragPos = viewPos.xyz;
    normal = (uniforms.viewMatrix * float4(normal, 0.0)).xyz;
    
    // Sample noise for randomization
    float2 noiseScale = uniforms.screenSize / 64.0;
    float3 randomVec = noiseTexture.sample(linearSampler, screenUV * noiseScale).xyz;
    
    // Create TBN matrix for hemisphere sampling
    float3 tangent = normalize(randomVec - normal * dot(randomVec, normal));
    float3 bitangent = cross(normal, tangent);
    float3x3 TBN = float3x3(tangent, bitangent, normal);
    
    float3 indirectLight = float3(0.0);
    
    for (int i = 0; i < uniforms.sampleCount; i++) {
        // Generate sample direction
        float2 xi = hammersley(uint(i), uint(uniforms.sampleCount));
        float3 sampleDir = uniformSampleHemisphere(xi);
        sampleDir = TBN * sampleDir;
        
        // Calculate sample position
        float3 samplePos = fragPos + sampleDir * uniforms.radius;
        
        // Project sample position
        float4 sampleProj = uniforms.projectionMatrix * float4(samplePos, 1.0);
        sampleProj.xyz /= sampleProj.w;
        sampleProj.xy = sampleProj.xy * 0.5 + 0.5;
        sampleProj.y = 1.0 - sampleProj.y;
        
        if (sampleProj.x < 0.0 || sampleProj.x > 1.0 || 
            sampleProj.y < 0.0 || sampleProj.y > 1.0) continue;
        
        // Sample depth and color at projected position
        float sampledDepth = depthTexture.sample(linearSampler, sampleProj.xy).r;
        
        // Check if sample is occluded
        if (sampleProj.z > sampledDepth + 0.01) {
            float3 sampledColor = colorTexture.sample(linearSampler, sampleProj.xy).rgb;
            float weight = max(0.0, dot(normal, sampleDir));
            indirectLight += sampledColor * weight;
        }
    }
    
    indirectLight /= float(uniforms.sampleCount);
    indirectLight *= uniforms.intensity;
    
    return float4(albedo + indirectLight, 1.0);
}

// Helper functions for hemisphere sampling
float2 hammersley(uint i, uint N) {
    return float2(float(i) / float(N), radicalInverse_VdC(i));
}

float radicalInverse_VdC(uint bits) {
    bits = (bits << 16u) | (bits >> 16u);
    bits = ((bits & 0x55555555u) << 1u) | ((bits & 0xAAAAAAAAu) >> 1u);
    bits = ((bits & 0x33333333u) << 2u) | ((bits & 0xCCCCCCCCu) >> 2u);
    bits = ((bits & 0x0F0F0F0Fu) << 4u) | ((bits & 0xF0F0F0F0u) >> 4u);
    bits = ((bits & 0x00FF00FFu) << 8u) | ((bits & 0xFF00FF00u) >> 8u);
    return float(bits) * 2.3283064365386963e-10; // / 0x100000000
}

float3 uniformSampleHemisphere(float2 xi) {
    float cosTheta = xi.x;
    float sinTheta = sqrt(1.0 - cosTheta * cosTheta);
    float phi = 2.0 * M_PI_F * xi.y;
    return float3(sinTheta * cos(phi), sinTheta * sin(phi), cosTheta);
}
```

## HDR Rendering and Tone Mapping

### HDR Framebuffer Setup

```swift
class HDRRenderer {
    private let device: MTLDevice
    private var hdrTexture: MTLTexture?
    private var ldrTexture: MTLTexture?
    private var brightnessTexture: MTLTexture?
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func setupHDRTargets(width: Int, height: Int) {
        // HDR color buffer (RGBA16Float)
        let hdrDescriptor = MTLTextureDescriptor.texture2DDescriptor(
            pixelFormat: .rgba16Float,
            width: width,
            height: height,
            mipmapped: false
        )
        hdrDescriptor.usage = [.renderTarget, .shaderRead]
        hdrTexture = device.makeTexture(descriptor: hdrDescriptor)
        hdrTexture?.label = "HDR Color Buffer"
        
        // LDR output buffer
        let ldrDescriptor = MTLTextureDescriptor.texture2DDescriptor(
            pixelFormat: .bgra8Unorm_srgb,
            width: width,
            height: height,
            mipmapped: false
        )
        ldrDescriptor.usage = [.renderTarget, .shaderRead]
        ldrTexture = device.makeTexture(descriptor: ldrDescriptor)
        ldrTexture?.label = "LDR Color Buffer"
        
        // Brightness extraction for bloom
        let brightnessDescriptor = MTLTextureDescriptor.texture2DDescriptor(
            pixelFormat: .rgba16Float,
            width: width / 2,
            height: height / 2,
            mipmapped: true
        )
        brightnessDescriptor.usage = [.renderTarget, .shaderRead]
        brightnessTexture = device.makeTexture(descriptor: brightnessDescriptor)
        brightnessTexture?.label = "Brightness Buffer"
    }
}
```

### Tone Mapping Implementations

```metal
struct ToneMappingUniforms {
    float exposure;
    float gamma;
    float brightness;
    float contrast;
    float saturation;
    int toneMappingMode;
};

fragment float4 toneMappingFragment(
    VertexOutput input [[stage_in]],
    texture2d<float> hdrTexture [[texture(0)]],
    sampler linearSampler [[sampler(0)]],
    constant ToneMappingUniforms& uniforms [[buffer(0)]]
) {
    
    float3 hdrColor = hdrTexture.sample(linearSampler, input.texCoord).rgb;
    
    // Apply exposure
    hdrColor *= uniforms.exposure;
    
    float3 toneMapped;
    
    switch (uniforms.toneMappingMode) {
        case 0: // Reinhard
            toneMapped = reinhardToneMapping(hdrColor);
            break;
            
        case 1: // ACES
            toneMapped = acesToneMapping(hdrColor);
            break;
            
        case 2: // Uncharted 2
            toneMapped = uncharted2ToneMapping(hdrColor);
            break;
            
        case 3: // Filmic
            toneMapped = filmicToneMapping(hdrColor);
            break;
            
        default:
            toneMapped = hdrColor;
            break;
    }
    
    // Color grading
    toneMapped = applyColorGrading(toneMapped, uniforms);
    
    // Gamma correction
    toneMapped = pow(toneMapped, float3(1.0 / uniforms.gamma));
    
    return float4(toneMapped, 1.0);
}

// Reinhard tone mapping
float3 reinhardToneMapping(float3 color) {
    return color / (1.0 + color);
}

// ACES tone mapping
float3 acesToneMapping(float3 color) {
    const float a = 2.51;
    const float b = 0.03;
    const float c = 2.43;
    const float d = 0.59;
    const float e = 0.14;
    
    return saturate((color * (a * color + b)) / (color * (c * color + d) + e));
}

// Uncharted 2 tone mapping
float3 uncharted2Partial(float3 x) {
    const float A = 0.15;
    const float B = 0.50;
    const float C = 0.10;
    const float D = 0.20;
    const float E = 0.02;
    const float F = 0.30;
    
    return ((x * (A * x + C * B) + D * E) / (x * (A * x + B) + D * F)) - E / F;
}

float3 uncharted2ToneMapping(float3 color) {
    const float exposureBias = 2.0;
    float3 curr = uncharted2Partial(color * exposureBias);
    float3 whiteScale = 1.0 / uncharted2Partial(float3(11.2));
    return curr * whiteScale;
}

// Filmic tone mapping
float3 filmicToneMapping(float3 color) {
    color = max(float3(0.0), color - 0.004);
    color = (color * (6.2 * color + 0.5)) / (color * (6.2 * color + 1.7) + 0.06);
    return pow(color, float3(2.2));
}

// Color grading functions
float3 applyColorGrading(float3 color, constant ToneMappingUniforms& uniforms) {
    // Brightness
    color += uniforms.brightness;
    
    // Contrast
    color = (color - 0.5) * uniforms.contrast + 0.5;
    
    // Saturation
    float luminance = dot(color, float3(0.299, 0.587, 0.114));
    color = mix(float3(luminance), color, uniforms.saturation);
    
    return color;
}
```

## Bloom Effect Implementation

Bloom creates a glow effect around bright areas by extracting and blurring luminous regions.

```metal
// Brightness extraction pass
fragment float4 brightnessExtractionFragment(
    VertexOutput input [[stage_in]],
    texture2d<float> hdrTexture [[texture(0)]],
    sampler linearSampler [[sampler(0)]],
    constant float& threshold [[buffer(0)]],
    constant float& knee [[buffer(1)]]
) {
    
    float3 color = hdrTexture.sample(linearSampler, input.texCoord).rgb;
    
    // Calculate luminance
    float luminance = dot(color, float3(0.299, 0.587, 0.114));
    
    // Soft threshold
    float contribution = max(0.0, luminance - threshold);
    contribution /= max(0.001, knee);
    contribution = clamp(contribution, 0.0, 1.0);
    
    return float4(color * contribution, 1.0);
}

// Gaussian blur for bloom
fragment float4 bloomBlurFragment(
    VertexOutput input [[stage_in]],
    texture2d<float> inputTexture [[texture(0)]],
    sampler linearSampler [[sampler(0)]],
    constant float2& blurDirection [[buffer(0)]],
    constant float& blurRadius [[buffer(1)]]
) {
    
    float2 texelSize = 1.0 / float2(inputTexture.get_width(), inputTexture.get_height());
    float2 direction = blurDirection * texelSize;
    
    // Gaussian weights for 9-tap blur
    float weights[9] = {
        0.0162162162, 0.0540540541, 0.1216216216, 0.1945945946, 0.2270270270,
        0.1945945946, 0.1216216216, 0.0540540541, 0.0162162162
    };
    
    float3 result = float3(0.0);
    
    for (int i = -4; i <= 4; i++) {
        float2 offset = direction * float(i) * blurRadius;
        float3 sample = inputTexture.sample(linearSampler, input.texCoord + offset).rgb;
        result += sample * weights[i + 4];
    }
    
    return float4(result, 1.0);
}

// Bloom composition
fragment float4 bloomCompositeFragment(
    VertexOutput input [[stage_in]],
    texture2d<float> sceneTexture [[texture(0)]],
    texture2d<float> bloomTexture [[texture(1)]],
    sampler linearSampler [[sampler(0)]],
    constant float& bloomIntensity [[buffer(0)]]
) {
    
    float3 sceneColor = sceneTexture.sample(linearSampler, input.texCoord).rgb;
    float3 bloomColor = bloomTexture.sample(linearSampler, input.texCoord).rgb;
    
    // Additive blending with intensity control
    float3 result = sceneColor + bloomColor * bloomIntensity;
    
    return float4(result, 1.0);
}
```

## Depth of Field Effect

Depth of field simulates camera focus by blurring objects outside the focus range.

```metal
struct DOFUniforms {
    float focusDistance;
    float focusRange;
    float aperture;
    float maxBlurRadius;
    float4x4 inverseProjectionMatrix;
};

// Circle of confusion calculation
fragment float4 cocFragment(
    VertexOutput input [[stage_in]],
    texture2d<float> depthTexture [[texture(0)]],
    sampler depthSampler [[sampler(0)]],
    constant DOFUniforms& uniforms [[buffer(0)]]
) {
    
    float depth = depthTexture.sample(depthSampler, input.texCoord).r;
    
    // Reconstruct linear depth
    float4 clipPos = float4(input.texCoord * 2.0 - 1.0, depth, 1.0);
    clipPos.y *= -1.0;
    float4 viewPos = uniforms.inverseProjectionMatrix * clipPos;
    float linearDepth = -viewPos.z / viewPos.w;
    
    // Calculate circle of confusion
    float coc = abs(linearDepth - uniforms.focusDistance) / uniforms.focusRange;
    coc = clamp(coc * uniforms.aperture, 0.0, uniforms.maxBlurRadius);
    
    // Near/far field separation
    float nearField = (linearDepth < uniforms.focusDistance) ? coc : 0.0;
    float farField = (linearDepth > uniforms.focusDistance) ? coc : 0.0;
    
    return float4(nearField, farField, linearDepth, 1.0);
}

// Bokeh blur using disc sampling
fragment float4 bokehBlurFragment(
    VertexOutput input [[stage_in]],
    texture2d<float> colorTexture [[texture(0)]],
    texture2d<float> cocTexture [[texture(1)]],
    sampler colorSampler [[sampler(0)]],
    constant int& sampleCount [[buffer(0)]]
) {
    
    float2 texelSize = 1.0 / float2(colorTexture.get_width(), colorTexture.get_height());
    float4 cocData = cocTexture.sample(colorSampler, input.texCoord);
    float coc = max(cocData.x, cocData.y); // Max of near and far field
    
    if (coc < 1.0) {
        // No blur needed
        return colorTexture.sample(colorSampler, input.texCoord);
    }
    
    float3 result = float3(0.0);
    float totalWeight = 0.0;
    
    // Poisson disc sampling for bokeh effect
    for (int i = 0; i < sampleCount; i++) {
        float2 offset = poissonDisc[i] * coc * texelSize;
        float2 sampleUV = input.texCoord + offset;
        
        if (sampleUV.x >= 0.0 && sampleUV.x <= 1.0 && 
            sampleUV.y >= 0.0 && sampleUV.y <= 1.0) {
            
            float3 sampleColor = colorTexture.sample(colorSampler, sampleUV).rgb;
            float4 sampleCOC = cocTexture.sample(colorSampler, sampleUV);
            
            // Weight samples based on circle of confusion
            float weight = 1.0;
            if (sampleCOC.z > cocData.z) { // Sample is closer
                weight = max(sampleCOC.x, sampleCOC.y) >= length(offset) ? 1.0 : 0.0;
            }
            
            result += sampleColor * weight;
            totalWeight += weight;
        }
    }
    
    return float4(result / max(totalWeight, 1.0), 1.0);
}
```

## Motion Blur

Motion blur creates trailing effects for moving objects based on velocity vectors.

```metal
struct MotionBlurUniforms {
    float4x4 currentViewProjectionMatrix;
    float4x4 previousViewProjectionMatrix;
    float motionBlurStrength;
    int maxSamples;
};

// Velocity buffer generation
vertex VertexOutput velocityVertexShader(
    VertexInput input [[stage_in]],
    constant MotionBlurUniforms& uniforms [[buffer(0)]],
    constant float4x4& modelMatrix [[buffer(1)]],
    constant float4x4& previousModelMatrix [[buffer(2)]]
) {
    VertexOutput output;
    
    float4 worldPosition = modelMatrix * float4(input.position, 1.0);
    float4 previousWorldPosition = previousModelMatrix * float4(input.position, 1.0);
    
    // Current frame position
    float4 currentClipPos = uniforms.currentViewProjectionMatrix * worldPosition;
    float4 previousClipPos = uniforms.previousViewProjectionMatrix * previousWorldPosition;
    
    // Convert to screen space
    float2 currentScreenPos = (currentClipPos.xy / currentClipPos.w) * 0.5 + 0.5;
    float2 previousScreenPos = (previousClipPos.xy / previousClipPos.w) * 0.5 + 0.5;
    
    currentScreenPos.y = 1.0 - currentScreenPos.y;
    previousScreenPos.y = 1.0 - previousScreenPos.y;
    
    output.position = currentClipPos;
    output.velocity = currentScreenPos - previousScreenPos;
    output.texCoord = input.texCoord;
    
    return output;
}

fragment float4 velocityFragment(VertexOutput input [[stage_in]]) {
    return float4(input.velocity, 0.0, 1.0);
}

// Motion blur application
fragment float4 motionBlurFragment(
    VertexOutput input [[stage_in]],
    texture2d<float> colorTexture [[texture(0)]],
    texture2d<float> velocityTexture [[texture(1)]],
    sampler linearSampler [[sampler(0)]],
    constant MotionBlurUniforms& uniforms [[buffer(0)]]
) {
    
    float2 velocity = velocityTexture.sample(linearSampler, input.texCoord).xy;
    velocity *= uniforms.motionBlurStrength;
    
    // Early exit if no motion
    if (length(velocity) < 0.001) {
        return colorTexture.sample(linearSampler, input.texCoord);
    }
    
    float3 result = float3(0.0);
    int samples = min(int(length(velocity) * 100.0), uniforms.maxSamples);
    samples = max(samples, 1);
    
    for (int i = 0; i < samples; i++) {
        float t = float(i) / float(samples - 1) - 0.5;
        float2 sampleUV = input.texCoord + velocity * t;
        
        if (sampleUV.x >= 0.0 && sampleUV.x <= 1.0 && 
            sampleUV.y >= 0.0 && sampleUV.y <= 1.0) {
            result += colorTexture.sample(linearSampler, sampleUV).rgb;
        } else {
            samples--; // Don't count invalid samples
        }
    }
    
    return float4(result / float(max(samples, 1)), 1.0);
}
```

## Anti-Aliasing Techniques

### FXAA (Fast Approximate Anti-Aliasing)

```metal
struct FXAAUniforms {
    float2 texelSize;
    float contrastThreshold;
    float relativeThreshold;
    float subpixelBlending;
};

fragment float4 fxaaFragment(
    VertexOutput input [[stage_in]],
    texture2d<float> colorTexture [[texture(0)]],
    sampler linearSampler [[sampler(0)]],
    constant FXAAUniforms& uniforms [[buffer(0)]]
) {
    
    float2 uv = input.texCoord;
    
    // Sample the center and four neighbors
    float3 colorCenter = colorTexture.sample(linearSampler, uv).rgb;
    float3 colorNorth = colorTexture.sample(linearSampler, uv + float2(0.0, -uniforms.texelSize.y)).rgb;
    float3 colorSouth = colorTexture.sample(linearSampler, uv + float2(0.0, uniforms.texelSize.y)).rgb;
    float3 colorEast = colorTexture.sample(linearSampler, uv + float2(uniforms.texelSize.x, 0.0)).rgb;
    float3 colorWest = colorTexture.sample(linearSampler, uv + float2(-uniforms.texelSize.x, 0.0)).rgb;
    
    // Convert to luma
    float lumaCenter = dot(colorCenter, float3(0.299, 0.587, 0.114));
    float lumaNorth = dot(colorNorth, float3(0.299, 0.587, 0.114));
    float lumaSouth = dot(colorSouth, float3(0.299, 0.587, 0.114));
    float lumaEast = dot(colorEast, float3(0.299, 0.587, 0.114));
    float lumaWest = dot(colorWest, float3(0.299, 0.587, 0.114));
    
    // Find the maximum and minimum luma around the center
    float lumaMin = min(lumaCenter, min(min(lumaNorth, lumaSouth), min(lumaEast, lumaWest)));
    float lumaMax = max(lumaCenter, max(max(lumaNorth, lumaSouth), max(lumaEast, lumaWest)));
    
    // Compute the delta
    float lumaRange = lumaMax - lumaMin;
    
    // If the luma variation is lower than a threshold, we are not on an edge, don't perform AA
    if (lumaRange < max(uniforms.contrastThreshold, uniforms.relativeThreshold * lumaMax)) {
        return float4(colorCenter, 1.0);
    }
    
    // Sample the four diagonal neighbors
    float3 colorNE = colorTexture.sample(linearSampler, uv + float2(uniforms.texelSize.x, -uniforms.texelSize.y)).rgb;
    float3 colorNW = colorTexture.sample(linearSampler, uv + float2(-uniforms.texelSize.x, -uniforms.texelSize.y)).rgb;
    float3 colorSE = colorTexture.sample(linearSampler, uv + float2(uniforms.texelSize.x, uniforms.texelSize.y)).rgb;
    float3 colorSW = colorTexture.sample(linearSampler, uv + float2(-uniforms.texelSize.x, uniforms.texelSize.y)).rgb;
    
    float lumaNE = dot(colorNE, float3(0.299, 0.587, 0.114));
    float lumaNW = dot(colorNW, float3(0.299, 0.587, 0.114));
    float lumaSE = dot(colorSE, float3(0.299, 0.587, 0.114));
    float lumaSW = dot(colorSW, float3(0.299, 0.587, 0.114));
    
    // Combine the four edges lumas
    float lumaDownUp = lumaSouth + lumaNorth;
    float lumaLeftRight = lumaWest + lumaEast;
    
    // Same for corners
    float lumaLeftCorners = lumaNW + lumaSW;
    float lumaDownCorners = lumaSW + lumaSE;
    float lumaRightCorners = lumaNE + lumaSE;
    float lumaUpCorners = lumaNE + lumaNW;
    
    // Compute an estimation of the gradient along the horizontal and vertical axis
    float edgeHorizontal = abs(-2.0 * lumaWest + lumaLeftCorners) +
                          abs(-2.0 * lumaCenter + lumaDownUp) * 2.0 +
                          abs(-2.0 * lumaEast + lumaRightCorners);
    
    float edgeVertical = abs(-2.0 * lumaNorth + lumaUpCorners) +
                        abs(-2.0 * lumaCenter + lumaLeftRight) * 2.0 +
                        abs(-2.0 * lumaSouth + lumaDownCorners);
    
    // Is the local edge horizontal or vertical?
    bool isHorizontal = (edgeHorizontal >= edgeVertical);
    
    // Choose the step size (one pixel) according to the edge direction
    float stepLength = isHorizontal ? uniforms.texelSize.y : uniforms.texelSize.x;
    
    // Select the two neighboring texels lumas in the opposite direction to the local edge
    float luma1 = isHorizontal ? lumaSouth : lumaWest;
    float luma2 = isHorizontal ? lumaNorth : lumaEast;
    
    // Compute gradients in this direction
    float gradient1 = luma1 - lumaCenter;
    float gradient2 = luma2 - lumaCenter;
    
    // Which direction is the steepest?
    bool is1Steepest = abs(gradient1) >= abs(gradient2);
    
    // Gradient in the corresponding direction, normalized
    float gradientScaled = 0.25 * max(abs(gradient1), abs(gradient2));
    
    // Choose the step size (one pixel) according to the edge direction
    float2 uvEdge = uv;
    if (isHorizontal) {
        uvEdge.y += stepLength * (is1Steepest ? -1.0 : 1.0);
    } else {
        uvEdge.x += stepLength * (is1Steepest ? -1.0 : 1.0);
    }
    
    // Compute offset (for each iteration step) in the right direction
    float2 uvOffset = isHorizontal ? float2(uniforms.texelSize.x, 0.0) : float2(0.0, uniforms.texelSize.y);
    
    // Search for the edge end points
    float2 uv1 = uvEdge - uvOffset;
    float2 uv2 = uvEdge + uvOffset;
    
    // First iteration
    float lumaEnd1 = dot(colorTexture.sample(linearSampler, uv1).rgb, float3(0.299, 0.587, 0.114));
    float lumaEnd2 = dot(colorTexture.sample(linearSampler, uv2).rgb, float3(0.299, 0.587, 0.114));
    lumaEnd1 -= lumaCenter;
    lumaEnd2 -= lumaCenter;
    
    // If the luma deltas at the current extremities are larger than the local gradient, we have reached the side of the edge
    bool reached1 = abs(lumaEnd1) >= gradientScaled;
    bool reached2 = abs(lumaEnd2) >= gradientScaled;
    bool reachedBoth = reached1 && reached2;
    
    // If the side is not reached, we continue to explore in this direction, with a variable quality
    if (!reached1) {
        uv1 -= uvOffset;
    }
    if (!reached2) {
        uv2 += uvOffset;
    }
    
    // If both sides have not been reached, continue to explore
    if (!reachedBoth) {
        for (int i = 0; i < 9; i++) { // FXAA_SEARCH_STEPS
            if (!reached1) {
                lumaEnd1 = dot(colorTexture.sample(linearSampler, uv1).rgb, float3(0.299, 0.587, 0.114));
                lumaEnd1 = lumaEnd1 - lumaCenter;
            }
            if (!reached2) {
                lumaEnd2 = dot(colorTexture.sample(linearSampler, uv2).rgb, float3(0.299, 0.587, 0.114));
                lumaEnd2 = lumaEnd2 - lumaCenter;
            }
            
            reached1 = abs(lumaEnd1) >= gradientScaled;
            reached2 = abs(lumaEnd2) >= gradientScaled;
            reachedBoth = reached1 && reached2;
            
            if (!reached1) {
                uv1 -= uvOffset;
            }
            if (!reached2) {
                uv2 += uvOffset;
            }
            
            if (reachedBoth) break;
        }
    }
    
    // Compute the distances to each extremity of the edge
    float distance1 = isHorizontal ? (uv.x - uv1.x) : (uv.y - uv1.y);
    float distance2 = isHorizontal ? (uv2.x - uv.x) : (uv2.y - uv.y);
    
    // In which direction is the extremity of the edge closer?
    bool isDirection1 = distance1 < distance2;
    float distanceFinal = min(distance1, distance2);
    
    // Length of the edge
    float edgeThickness = (distance1 + distance2);
    
    // UV offset: read in the direction of the closest side of the edge
    float pixelOffset = -distanceFinal / edgeThickness + 0.5;
    
    // Is the luma at center smaller than the local average?
    bool isLumaCenterSmaller = lumaCenter < lumaLocalAverage;
    
    // If the luma at center is smaller than at its neighbor, the delta luma at each end should be positive (same variation)
    // (in the direction of the closer side of the edge.)
    bool correctVariation = ((isDirection1 ? lumaEnd1 : lumaEnd2) < 0.0) != isLumaCenterSmaller;
    
    // If the luma variation is incorrect, do not offset
    float finalOffset = correctVariation ? pixelOffset : 0.0;
    
    // Sub-pixel shifting
    float lumaAverage = (1.0/12.0) * (2.0 * (lumaNorth + lumaEast + lumaSouth + lumaWest) + lumaLeftCorners + lumaRightCorners);
    float subPixelOffset1 = clamp(abs(lumaAverage - lumaCenter) / lumaRange, 0.0, 1.0);
    float subPixelOffset2 = (-2.0 * subPixelOffset1 + 3.0) * subPixelOffset1 * subPixelOffset1;
    float subPixelOffsetFinal = subPixelOffset2 * subPixelOffset2 * uniforms.subpixelBlending;
    
    // Pick the biggest of the two offsets
    finalOffset = max(finalOffset, subPixelOffsetFinal);
    
    // Compute the final UV coordinates
    float2 finalUv = uv;
    if (isHorizontal) {
        finalUv.y += finalOffset * stepLength;
    } else {
        finalUv.x += finalOffset * stepLength;
    }
    
    // Read the color at the new UV coordinates, and return it
    return float4(colorTexture.sample(linearSampler, finalUv).rgb, 1.0);
}
```

## Post-Processing Pipeline Integration

### Complete Post-Processing Manager

```swift
class PostProcessingPipeline {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    
    // Render targets
    private var hdrTexture: MTLTexture?
    private var depthTexture: MTLTexture?
    private var normalTexture: MTLTexture?
    private var velocityTexture: MTLTexture?
    private var ssaoTexture: MTLTexture?
    private var bloomTexture: MTLTexture?
    
    // Pipeline states
    private var ssaoPipelineState: MTLRenderPipelineState?
    private var bloomPipelineState: MTLRenderPipelineState?
    private var toneMappingPipelineState: MTLRenderPipelineState?
    private var fxaaPipelineState: MTLRenderPipelineState?
    
    struct PostProcessSettings {
        var enableSSAO: Bool = true
        var enableBloom: Bool = true
        var enableMotionBlur: Bool = true
        var enableFXAA: Bool = true
        var bloomThreshold: Float = 1.0
        var bloomIntensity: Float = 0.5
        var toneMappingMode: Int = 1 // ACES
        var exposure: Float = 1.0
    }
    
    init(device: MTLDevice) {
        self.device = device
        self.commandQueue = device.makeCommandQueue()!
        setupPipelineStates()
    }
    
    private func setupPipelineStates() {
        guard let library = device.makeDefaultLibrary() else { return }
        
        // Setup all pipeline states for different effects
        // Implementation details...
    }
    
    func processFrame(
        hdrColor: MTLTexture,
        depth: MTLTexture,
        normal: MTLTexture,
        velocity: MTLTexture,
        settings: PostProcessSettings
    ) -> MTLTexture? {
        
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return nil }
        
        var currentTexture = hdrColor
        
        // SSAO pass
        if settings.enableSSAO {
            currentTexture = applySSAO(commandBuffer: commandBuffer,
                                     colorTexture: currentTexture,
                                     depthTexture: depth,
                                     normalTexture: normal) ?? currentTexture
        }
        
        // Bloom pass
        if settings.enableBloom {
            currentTexture = applyBloom(commandBuffer: commandBuffer,
                                      hdrTexture: currentTexture,
                                      threshold: settings.bloomThreshold,
                                      intensity: settings.bloomIntensity) ?? currentTexture
        }
        
        // Motion blur pass
        if settings.enableMotionBlur {
            currentTexture = applyMotionBlur(commandBuffer: commandBuffer,
                                           colorTexture: currentTexture,
                                           velocityTexture: velocity) ?? currentTexture
        }
        
        // Tone mapping pass
        currentTexture = applyToneMapping(commandBuffer: commandBuffer,
                                        hdrTexture: currentTexture,
                                        mode: settings.toneMappingMode,
                                        exposure: settings.exposure) ?? currentTexture
        
        // Anti-aliasing pass
        if settings.enableFXAA {
            currentTexture = applyFXAA(commandBuffer: commandBuffer,
                                     colorTexture: currentTexture) ?? currentTexture
        }
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return currentTexture
    }
    
    private func applySSAO(commandBuffer: MTLCommandBuffer,
                          colorTexture: MTLTexture,
                          depthTexture: MTLTexture,
                          normalTexture: MTLTexture) -> MTLTexture? {
        // SSAO implementation
        return nil
    }
    
    private func applyBloom(commandBuffer: MTLCommandBuffer,
                           hdrTexture: MTLTexture,
                           threshold: Float,
                           intensity: Float) -> MTLTexture? {
        // Bloom implementation
        return nil
    }
    
    private func applyMotionBlur(commandBuffer: MTLCommandBuffer,
                                colorTexture: MTLTexture,
                                velocityTexture: MTLTexture) -> MTLTexture? {
        // Motion blur implementation
        return nil
    }
    
    private func applyToneMapping(commandBuffer: MTLCommandBuffer,
                                 hdrTexture: MTLTexture,
                                 mode: Int,
                                 exposure: Float) -> MTLTexture? {
        // Tone mapping implementation
        return nil
    }
    
    private func applyFXAA(commandBuffer: MTLCommandBuffer,
                          colorTexture: MTLTexture) -> MTLTexture? {
        // FXAA implementation
        return nil
    }
}
```

## Performance Optimization

### GPU Performance Considerations

```swift
class PostProcessingOptimizer {
    // Combine multiple effects into single passes when possible
    func optimizeEffectOrdering(_ effects: [PostProcessEffect]) -> [PostProcessEffect] {
        var optimizedEffects: [PostProcessEffect] = []
        
        // Group compatible effects
        var currentGroup: [PostProcessEffect] = []
        
        for effect in effects {
            if canCombineWithCurrentGroup(effect, currentGroup) {
                currentGroup.append(effect)
            } else {
                if !currentGroup.isEmpty {
                    optimizedEffects.append(createCombinedEffect(currentGroup))
                }
                currentGroup = [effect]
            }
        }
        
        if !currentGroup.isEmpty {
            optimizedEffects.append(createCombinedEffect(currentGroup))
        }
        
        return optimizedEffects
    }
    
    // Use lower precision for intermediate results where possible
    func selectOptimalPixelFormat(for effect: PostProcessEffect, quality: QualityLevel) -> MTLPixelFormat {
        switch (effect.type, quality) {
        case (.bloom, .low):
            return .rgba8Unorm
        case (.bloom, .medium), (.bloom, .high):
            return .rgba16Float
        case (.ssao, _):
            return .r8Unorm
        case (.hdr, _):
            return .rgba16Float
        default:
            return .rgba8Unorm
        }
    }
    
    // Adaptive quality based on performance
    func adjustQualityForPerformance(currentFPS: Float, targetFPS: Float, settings: inout PostProcessSettings) {
        if currentFPS < targetFPS * 0.9 {
            // Reduce quality
            settings.ssaoSampleCount = max(8, settings.ssaoSampleCount - 4)
            settings.bloomMipLevels = max(3, settings.bloomMipLevels - 1)
            settings.motionBlurSamples = max(8, settings.motionBlurSamples - 2)
        } else if currentFPS > targetFPS * 1.1 {
            // Increase quality
            settings.ssaoSampleCount = min(32, settings.ssaoSampleCount + 2)
            settings.bloomMipLevels = min(8, settings.bloomMipLevels + 1)
            settings.motionBlurSamples = min(16, settings.motionBlurSamples + 1)
        }
    }
}

enum QualityLevel {
    case low, medium, high
}

enum PostProcessEffectType {
    case bloom, ssao, motionBlur, hdr, antiAliasing
}

struct PostProcessEffect {
    let type: PostProcessEffectType
    let pipelineState: MTLRenderPipelineState
    let parameters: [String: Any]
}
```

## Debugging and Profiling

### Visual Debugging Tools

```swift
class PostProcessDebugger {
    enum DebugVisualization {
        case none
        case hdrLuminance
        case ssaoOnly
        case bloomMask
        case velocityVectors
        case depthBuffer
        case normalBuffer
    }
    
    func createDebugVisualization(for type: DebugVisualization, 
                                 input: MTLTexture, 
                                 device: MTLDevice) -> MTLTexture? {
        
        guard let library = device.makeDefaultLibrary(),
              let function = library.makeFunction(name: debugFunctionName(for: type)) else {
            return nil
        }
        
        // Create debug visualization render pipeline
        let descriptor = MTLRenderPipelineDescriptor()
        descriptor.vertexFunction = library.makeFunction(name: "fullscreenVertexShader")
        descriptor.fragmentFunction = function
        descriptor.colorAttachments[0].pixelFormat = .bgra8Unorm_srgb
        
        guard let pipelineState = try? device.makeRenderPipelineState(descriptor: descriptor) else {
            return nil
        }
        
        // Render debug visualization
        // Implementation details...
        
        return nil
    }
    
    private func debugFunctionName(for type: DebugVisualization) -> String {
        switch type {
        case .none: return "passthroughFragment"
        case .hdrLuminance: return "luminanceVisualizationFragment"
        case .ssaoOnly: return "ssaoVisualizationFragment"
        case .bloomMask: return "bloomMaskVisualizationFragment"
        case .velocityVectors: return "velocityVisualizationFragment"
        case .depthBuffer: return "depthVisualizationFragment"
        case .normalBuffer: return "normalVisualizationFragment"
        }
    }
}
```

## Summary

This comprehensive lesson covered post-processing and image effects in Metal:

1. **Screen-space effects** like SSAO, SSR, and SSGI provide realistic lighting and occlusion
2. **HDR rendering and tone mapping** enable high dynamic range imagery with proper exposure control
3. **Bloom effects** add cinematic glow to bright areas through brightness extraction and blurring
4. **Depth of field** simulates camera focus with circle of confusion calculations and bokeh blur
5. **Motion blur** creates realistic motion trails using velocity vectors
6. **Anti-aliasing techniques** like FXAA smooth jagged edges efficiently
7. **Pipeline optimization** ensures real-time performance through careful resource management
8. **Debugging tools** help visualize and tune complex effect chains

These techniques are essential for creating visually impressive, cinematically styled graphics applications. The next lesson will focus on performance optimization techniques to ensure these effects run efficiently in real-time applications.