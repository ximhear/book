# Day 8: Advanced Shading Techniques

## Learning Objectives

By the end of this lesson, you will be able to:

1. **Understand Physically Based Rendering (PBR)** principles and implement a complete PBR shading model
2. **Implement Image-Based Lighting (IBL)** for realistic environmental lighting
3. **Create and apply normal mapping and parallax mapping** for enhanced surface detail
4. **Master advanced texture techniques** including texture atlasing and streaming
5. **Implement the Cook-Torrance BRDF** for accurate material representation
6. **Set up environment mapping** for realistic reflections and lighting
7. **Optimize shading performance** for real-time applications
8. **Debug and troubleshoot** complex shading issues

## Introduction to Advanced Shading

Advanced shading techniques form the backbone of modern graphics rendering, enabling photorealistic visuals that rival real-world imagery. Today's lesson covers the essential concepts and implementations that power contemporary game engines and visualization applications.

### The Evolution of Shading Models

Traditional shading models like Phong and Blinn-Phong, while computationally efficient, often produce unrealistic results under varying lighting conditions. Modern physically based rendering (PBR) approaches address these limitations by grounding shading calculations in real-world physics principles.

## Physically Based Rendering (PBR) Fundamentals

### Understanding the Physics

PBR is based on three fundamental principles:

1. **Energy Conservation**: The total amount of reflected light never exceeds the incoming light
2. **Metallic/Dielectric Workflow**: Materials are either metals or dielectrics (insulators)
3. **Linear Space Rendering**: All calculations occur in linear color space

### The Rendering Equation

The rendering equation describes how light interacts with surfaces:

```
Lo(p,ωo) = Le(p,ωo) + ∫Ω fr(p,ωi,ωo) Li(p,ωi) n·ωi dωi
```

Where:
- `Lo` is the outgoing radiance
- `Le` is the emitted radiance
- `fr` is the bidirectional reflectance distribution function (BRDF)
- `Li` is the incoming radiance

### PBR Material Properties

PBR materials are typically defined using these parameters:

1. **Albedo/Base Color**: The diffuse color of the surface
2. **Metallic**: Whether the material is metallic or dielectric
3. **Roughness**: How rough or smooth the surface is
4. **Normal**: Surface normal information for bump mapping
5. **Ambient Occlusion**: Self-shadowing information
6. **Emission**: Light emitted by the surface

## Implementing PBR in Metal

### PBR Vertex Shader

```metal
#include <metal_stdlib>
using namespace metal;

struct VertexInput {
    float3 position [[attribute(0)]];
    float3 normal [[attribute(1)]];
    float3 tangent [[attribute(2)]];
    float2 texCoord [[attribute(3)]];
};

struct VertexOutput {
    float4 position [[position]];
    float3 worldPosition;
    float3 worldNormal;
    float3 worldTangent;
    float3 worldBitangent;
    float2 texCoord;
};

struct Uniforms {
    float4x4 modelMatrix;
    float4x4 viewMatrix;
    float4x4 projectionMatrix;
    float4x4 normalMatrix;
    float3 cameraPosition;
};

vertex VertexOutput pbrVertexShader(VertexInput input [[stage_in]],
                                   constant Uniforms& uniforms [[buffer(0)]]) {
    VertexOutput output;
    
    float4 worldPosition = uniforms.modelMatrix * float4(input.position, 1.0);
    output.worldPosition = worldPosition.xyz;
    output.position = uniforms.projectionMatrix * uniforms.viewMatrix * worldPosition;
    
    output.worldNormal = normalize((uniforms.normalMatrix * float4(input.normal, 0.0)).xyz);
    output.worldTangent = normalize((uniforms.modelMatrix * float4(input.tangent, 0.0)).xyz);
    output.worldBitangent = cross(output.worldNormal, output.worldTangent);
    
    output.texCoord = input.texCoord;
    
    return output;
}
```

### PBR Fragment Shader Implementation

```metal
struct MaterialTextures {
    texture2d<float> albedo [[texture(0)]];
    texture2d<float> metallic [[texture(1)]];
    texture2d<float> roughness [[texture(2)]];
    texture2d<float> normal [[texture(3)]];
    texture2d<float> ao [[texture(4)]];
    texture2d<float> emission [[texture(5)]];
    sampler textureSampler [[sampler(0)]];
};

struct DirectionalLight {
    float3 direction;
    float3 color;
    float intensity;
};

struct PointLight {
    float3 position;
    float3 color;
    float intensity;
    float range;
};

struct LightingUniforms {
    DirectionalLight directionalLight;
    PointLight pointLights[8];
    int pointLightCount;
    float3 ambientColor;
};

// Normal distribution function (GGX/Trowbridge-Reitz)
float distributionGGX(float3 N, float3 H, float roughness) {
    float a = roughness * roughness;
    float a2 = a * a;
    float NdotH = max(dot(N, H), 0.0);
    float NdotH2 = NdotH * NdotH;
    
    float num = a2;
    float denom = (NdotH2 * (a2 - 1.0) + 1.0);
    denom = M_PI_F * denom * denom;
    
    return num / denom;
}

// Geometry function using Schlick-GGX approximation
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

// Fresnel equation using Schlick's approximation
float3 fresnelSchlick(float cosTheta, float3 F0) {
    return F0 + (1.0 - F0) * pow(clamp(1.0 - cosTheta, 0.0, 1.0), 5.0);
}

// Sample normal map and convert to world space
float3 sampleNormalMap(texture2d<float> normalTexture, 
                      sampler textureSampler,
                      float2 texCoord,
                      float3 worldNormal,
                      float3 worldTangent,
                      float3 worldBitangent) {
    float3 normalSample = normalTexture.sample(textureSampler, texCoord).xyz;
    normalSample = normalSample * 2.0 - 1.0; // Convert from [0,1] to [-1,1]
    
    float3x3 TBN = float3x3(worldTangent, worldBitangent, worldNormal);
    return normalize(TBN * normalSample);
}

fragment float4 pbrFragmentShader(VertexOutput input [[stage_in]],
                                 constant Uniforms& uniforms [[buffer(0)]],
                                 constant LightingUniforms& lighting [[buffer(1)]],
                                 constant MaterialTextures& textures [[buffer(2)]]) {
    
    // Sample material properties
    float3 albedo = textures.albedo.sample(textures.textureSampler, input.texCoord).rgb;
    float metallic = textures.metallic.sample(textures.textureSampler, input.texCoord).r;
    float roughness = textures.roughness.sample(textures.textureSampler, input.texCoord).r;
    float ao = textures.ao.sample(textures.textureSampler, input.texCoord).r;
    float3 emission = textures.emission.sample(textures.textureSampler, input.texCoord).rgb;
    
    // Calculate normal from normal map
    float3 N = sampleNormalMap(textures.normal, 
                              textures.textureSampler, 
                              input.texCoord,
                              input.worldNormal,
                              input.worldTangent,
                              input.worldBitangent);
    
    float3 V = normalize(uniforms.cameraPosition - input.worldPosition);
    
    // Calculate F0 based on metallic workflow
    float3 F0 = mix(float3(0.04), albedo, metallic);
    
    // Initialize output radiance
    float3 Lo = float3(0.0);
    
    // Process directional light
    if (lighting.directionalLight.intensity > 0.0) {
        float3 L = normalize(-lighting.directionalLight.direction);
        float3 H = normalize(V + L);
        float3 radiance = lighting.directionalLight.color * lighting.directionalLight.intensity;
        
        float NDF = distributionGGX(N, H, roughness);
        float G = geometrySmith(N, V, L, roughness);
        float3 F = fresnelSchlick(max(dot(H, V), 0.0), F0);
        
        float3 kS = F;
        float3 kD = float3(1.0) - kS;
        kD *= 1.0 - metallic;
        
        float3 numerator = NDF * G * F;
        float denominator = 4.0 * max(dot(N, V), 0.0) * max(dot(N, L), 0.0) + 0.0001;
        float3 specular = numerator / denominator;
        
        float NdotL = max(dot(N, L), 0.0);
        Lo += (kD * albedo / M_PI_F + specular) * radiance * NdotL;
    }
    
    // Process point lights
    for (int i = 0; i < lighting.pointLightCount && i < 8; i++) {
        float3 lightPos = lighting.pointLights[i].position;
        float3 L = normalize(lightPos - input.worldPosition);
        float3 H = normalize(V + L);
        float distance = length(lightPos - input.worldPosition);
        float attenuation = 1.0 / (distance * distance);
        attenuation = min(attenuation, 1.0 / (lighting.pointLights[i].range * lighting.pointLights[i].range));
        float3 radiance = lighting.pointLights[i].color * lighting.pointLights[i].intensity * attenuation;
        
        float NDF = distributionGGX(N, H, roughness);
        float G = geometrySmith(N, V, L, roughness);
        float3 F = fresnelSchlick(max(dot(H, V), 0.0), F0);
        
        float3 kS = F;
        float3 kD = float3(1.0) - kS;
        kD *= 1.0 - metallic;
        
        float3 numerator = NDF * G * F;
        float denominator = 4.0 * max(dot(N, V), 0.0) * max(dot(N, L), 0.0) + 0.0001;
        float3 specular = numerator / denominator;
        
        float NdotL = max(dot(N, L), 0.0);
        Lo += (kD * albedo / M_PI_F + specular) * radiance * NdotL;
    }
    
    // Ambient lighting (simplified IBL)
    float3 kS = fresnelSchlick(max(dot(N, V), 0.0), F0);
    float3 kD = 1.0 - kS;
    kD *= 1.0 - metallic;
    float3 irradiance = lighting.ambientColor;
    float3 diffuse = irradiance * albedo;
    
    float3 ambient = (kD * diffuse) * ao;
    
    float3 color = ambient + Lo + emission;
    
    // HDR tonemapping
    color = color / (color + float3(1.0));
    
    // Gamma correction
    color = pow(color, float3(1.0/2.2));
    
    return float4(color, 1.0);
}
```

## Image-Based Lighting (IBL)

Image-Based Lighting uses environment maps to provide realistic lighting from all directions. This technique captures real-world lighting conditions and applies them to 3D scenes.

### Environment Map Processing

```metal
// Precompute irradiance map for diffuse IBL
kernel void computeIrradianceMap(texture2d<float, access::read> environmentMap [[texture(0)]],
                                texture2d<float, access::write> irradianceMap [[texture(1)]],
                                uint2 gid [[thread_position_in_grid]]) {
    
    uint2 texSize = uint2(irradianceMap.get_width(), irradianceMap.get_height());
    if (gid.x >= texSize.x || gid.y >= texSize.y) return;
    
    float2 uv = (float2(gid) + 0.5) / float2(texSize);
    
    // Convert UV to direction (equirectangular mapping)
    float phi = uv.x * 2.0 * M_PI_F;
    float theta = uv.y * M_PI_F;
    
    float3 N = float3(sin(theta) * cos(phi), cos(theta), sin(theta) * sin(phi));
    
    float3 irradiance = float3(0.0);
    uint sampleCount = 0;
    
    float dPhi = 2.0 * M_PI_F / 180.0;
    float dTheta = 0.5 * M_PI_F / 90.0;
    
    for (float phi = 0.0; phi < 2.0 * M_PI_F; phi += dPhi) {
        for (float theta = 0.0; theta < 0.5 * M_PI_F; theta += dTheta) {
            float3 sampleDir = float3(sin(theta) * cos(phi), 
                                    sin(theta) * sin(phi), 
                                    cos(theta));
            
            if (dot(sampleDir, N) > 0.0) {
                // Convert direction to UV
                float2 sampleUV = float2(atan2(sampleDir.z, sampleDir.x) / (2.0 * M_PI_F) + 0.5,
                                       acos(sampleDir.y) / M_PI_F);
                
                float3 color = environmentMap.sample(sampler(mag_filter::linear, min_filter::linear), sampleUV).rgb;
                irradiance += color * cos(theta) * sin(theta);
                sampleCount++;
            }
        }
    }
    
    irradiance = M_PI_F * irradiance / float(sampleCount);
    irradianceMap.write(float4(irradiance, 1.0), gid);
}

// Prefilter environment map for specular IBL
kernel void prefilterEnvironmentMap(texture2d<float, access::read> environmentMap [[texture(0)]],
                                   texture2d<float, access::write> prefilteredMap [[texture(1)]],
                                   constant float& roughness [[buffer(0)]],
                                   uint2 gid [[thread_position_in_grid]]) {
    
    uint2 texSize = uint2(prefilteredMap.get_width(), prefilteredMap.get_height());
    if (gid.x >= texSize.x || gid.y >= texSize.y) return;
    
    float2 uv = (float2(gid) + 0.5) / float2(texSize);
    
    float phi = uv.x * 2.0 * M_PI_F;
    float theta = uv.y * M_PI_F;
    
    float3 N = float3(sin(theta) * cos(phi), cos(theta), sin(theta) * sin(phi));
    float3 R = N;
    float3 V = R;
    
    const uint SAMPLE_COUNT = 1024u;
    float3 prefilteredColor = float3(0.0);
    float totalWeight = 0.0;
    
    for (uint i = 0u; i < SAMPLE_COUNT; ++i) {
        // Generate sample direction using importance sampling
        float2 Xi = hammersley(i, SAMPLE_COUNT);
        float3 H = importanceSampleGGX(Xi, N, roughness);
        float3 L = normalize(2.0 * dot(V, H) * H - V);
        
        float NdotL = max(dot(N, L), 0.0);
        if (NdotL > 0.0) {
            float2 sampleUV = float2(atan2(L.z, L.x) / (2.0 * M_PI_F) + 0.5,
                                   acos(L.y) / M_PI_F);
            
            float3 color = environmentMap.sample(sampler(mag_filter::linear, min_filter::linear), sampleUV).rgb;
            prefilteredColor += color * NdotL;
            totalWeight += NdotL;
        }
    }
    
    prefilteredColor = prefilteredColor / totalWeight;
    prefilteredMap.write(float4(prefilteredColor, 1.0), gid);
}
```

## Normal Mapping and Parallax Mapping

Normal mapping adds surface detail without increasing geometry complexity, while parallax mapping provides depth perception.

### Enhanced Normal Mapping

```metal
float3 sampleDetailNormal(texture2d<float> normalTexture,
                         texture2d<float> detailNormalTexture,
                         sampler textureSampler,
                         float2 texCoord,
                         float2 detailTexCoord,
                         float detailStrength,
                         float3 worldNormal,
                         float3 worldTangent,
                         float3 worldBitangent) {
    
    // Sample base normal
    float3 normalSample = normalTexture.sample(textureSampler, texCoord).xyz;
    normalSample = normalSample * 2.0 - 1.0;
    
    // Sample detail normal
    float3 detailNormal = detailNormalTexture.sample(textureSampler, detailTexCoord).xyz;
    detailNormal = detailNormal * 2.0 - 1.0;
    detailNormal *= detailStrength;
    
    // Blend normals using UDN blending
    float3 blendedNormal = normalize(float3(normalSample.xy + detailNormal.xy, 
                                          normalSample.z * detailNormal.z));
    
    // Transform to world space
    float3x3 TBN = float3x3(worldTangent, worldBitangent, worldNormal);
    return normalize(TBN * blendedNormal);
}
```

### Parallax Occlusion Mapping

```metal
float2 parallaxOcclusionMapping(texture2d<float> heightTexture,
                               sampler textureSampler,
                               float2 texCoord,
                               float3 viewDir,
                               float heightScale,
                               int numLayers) {
    
    // Calculate layer depth
    float layerDepth = 1.0 / float(numLayers);
    float currentLayerDepth = 0.0;
    
    // Calculate direction and step size
    float2 P = viewDir.xy / viewDir.z * heightScale;
    float2 deltaTexCoords = P / float(numLayers);
    
    float2 currentTexCoords = texCoord;
    float currentDepthMapValue = heightTexture.sample(textureSampler, currentTexCoords).r;
    
    // Iterate through layers
    while (currentLayerDepth < currentDepthMapValue) {
        currentTexCoords -= deltaTexCoords;
        currentDepthMapValue = heightTexture.sample(textureSampler, currentTexCoords).r;
        currentLayerDepth += layerDepth;
    }
    
    // Binary search for more precision
    float2 prevTexCoords = currentTexCoords + deltaTexCoords;
    
    float afterDepth = currentDepthMapValue - currentLayerDepth;
    float beforeDepth = heightTexture.sample(textureSampler, prevTexCoords).r - 
                       currentLayerDepth + layerDepth;
    
    float weight = afterDepth / (afterDepth - beforeDepth);
    float2 finalTexCoords = prevTexCoords * weight + currentTexCoords * (1.0 - weight);
    
    return finalTexCoords;
}
```

## Cook-Torrance BRDF Implementation

The Cook-Torrance BRDF provides a physically accurate model for surface reflection.

### Complete BRDF Implementation

```metal
struct BRDFParams {
    float3 albedo;
    float metallic;
    float roughness;
    float3 F0;
    float3 N;
    float3 V;
    float3 L;
};

// Fresnel term with roughness consideration
float3 fresnelSchlickRoughness(float cosTheta, float3 F0, float roughness) {
    return F0 + (max(float3(1.0 - roughness), F0) - F0) * pow(clamp(1.0 - cosTheta, 0.0, 1.0), 5.0);
}

// Enhanced geometry function with height correlation
float geometrySmithCorrelated(float3 N, float3 V, float3 L, float roughness) {
    float NdotV = max(dot(N, V), 0.0);
    float NdotL = max(dot(N, L), 0.0);
    float a2 = roughness * roughness;
    
    float lambdaV = NdotL * sqrt(a2 + (1.0 - a2) * NdotV * NdotV);
    float lambdaL = NdotV * sqrt(a2 + (1.0 - a2) * NdotL * NdotL);
    
    return 0.5 / (lambdaV + lambdaL);
}

// Anisotropic normal distribution
float distributionAnisotropicGGX(float3 N, float3 H, float3 T, float3 B, 
                                float roughnessX, float roughnessY) {
    float NdotH = dot(N, H);
    if (NdotH <= 0.0) return 0.0;
    
    float TdotH = dot(T, H);
    float BdotH = dot(B, H);
    
    float a2X = roughnessX * roughnessX;
    float a2Y = roughnessY * roughnessY;
    
    float denom = TdotH * TdotH / a2X + BdotH * BdotH / a2Y + NdotH * NdotH;
    return 1.0 / (M_PI_F * a2X * a2Y * denom * denom);
}

float3 evaluateBRDF(BRDFParams params) {
    float3 H = normalize(params.V + params.L);
    
    float NdotV = max(dot(params.N, params.V), 0.0);
    float NdotL = max(dot(params.N, params.L), 0.0);
    float NdotH = max(dot(params.N, H), 0.0);
    float VdotH = max(dot(params.V, H), 0.0);
    
    // Distribution term
    float D = distributionGGX(params.N, H, params.roughness);
    
    // Geometry term
    float G = geometrySmithCorrelated(params.N, params.V, params.L, params.roughness);
    
    // Fresnel term
    float3 F = fresnelSchlick(VdotH, params.F0);
    
    // Calculate BRDF
    float3 numerator = D * G * F;
    float denominator = 4.0 * NdotV * NdotL + 0.0001;
    float3 specular = numerator / denominator;
    
    // Energy conservation
    float3 kS = F;
    float3 kD = float3(1.0) - kS;
    kD *= 1.0 - params.metallic;
    
    return kD * params.albedo / M_PI_F + specular;
}
```

## Environment Mapping

Environment mapping provides realistic reflections and ambient lighting using captured environment data.

### Cubemap Environment Mapping

```metal
// Sample environment cubemap with proper filtering
float3 sampleEnvironmentCubemap(texturecube<float> environmentMap,
                               sampler cubeSampler,
                               float3 direction,
                               float roughness) {
    // Calculate mip level based on roughness
    float mipLevel = roughness * log2(environmentMap.get_width());
    
    return environmentMap.sample(cubeSampler, direction, level(mipLevel)).rgb;
}

// Environment BRDF lookup table generation
kernel void generateBRDFLUT(texture2d<float, access::write> brdfLUT [[texture(0)]],
                           uint2 gid [[thread_position_in_grid]]) {
    
    uint2 texSize = uint2(brdfLUT.get_width(), brdfLUT.get_height());
    if (gid.x >= texSize.x || gid.y >= texSize.y) return;
    
    float2 uv = (float2(gid) + 0.5) / float2(texSize);
    float NdotV = uv.x;
    float roughness = uv.y;
    
    float3 V = float3(sqrt(1.0 - NdotV * NdotV), 0.0, NdotV);
    float3 N = float3(0.0, 0.0, 1.0);
    
    float A = 0.0;
    float B = 0.0;
    
    const uint SAMPLE_COUNT = 1024u;
    
    for (uint i = 0u; i < SAMPLE_COUNT; ++i) {
        float2 Xi = hammersley(i, SAMPLE_COUNT);
        float3 H = importanceSampleGGX(Xi, N, roughness);
        float3 L = normalize(2.0 * dot(V, H) * H - V);
        
        float NdotL = max(L.z, 0.0);
        float NdotH = max(H.z, 0.0);
        float VdotH = max(dot(V, H), 0.0);
        
        if (NdotL > 0.0) {
            float G = geometrySmithCorrelated(N, V, L, roughness);
            float G_Vis = (G * VdotH) / (NdotH * NdotV);
            float Fc = pow(1.0 - VdotH, 5.0);
            
            A += (1.0 - Fc) * G_Vis;
            B += Fc * G_Vis;
        }
    }
    
    A /= float(SAMPLE_COUNT);
    B /= float(SAMPLE_COUNT);
    
    brdfLUT.write(float4(A, B, 0.0, 1.0), gid);
}
```

## Advanced Texture Techniques

### Texture Streaming and Management

```swift
class TextureManager {
    private var loadedTextures: [String: MTLTexture] = [:]
    private var textureQueue: [String] = []
    private let maxCachedTextures = 100
    
    func loadTexture(named name: String, device: MTLDevice) -> MTLTexture? {
        if let cachedTexture = loadedTextures[name] {
            return cachedTexture
        }
        
        guard let texture = loadTextureFromFile(named: name, device: device) else {
            return nil
        }
        
        // Implement LRU cache
        if loadedTextures.count >= maxCachedTextures {
            if let oldestTexture = textureQueue.first {
                loadedTextures.removeValue(forKey: oldestTexture)
                textureQueue.removeFirst()
            }
        }
        
        loadedTextures[name] = texture
        textureQueue.append(name)
        
        return texture
    }
    
    private func loadTextureFromFile(named name: String, device: MTLDevice) -> MTLTexture? {
        let textureLoader = MTKTextureLoader(device: device)
        
        do {
            let texture = try textureLoader.newTexture(name: name,
                                                     scaleFactor: 1.0,
                                                     bundle: Bundle.main,
                                                     options: [
                                                        .SRGB: false,
                                                        .generateMipmaps: true
                                                     ])
            return texture
        } catch {
            print("Failed to load texture \(name): \(error)")
            return nil
        }
    }
}
```

### Texture Atlas Management

```metal
struct TextureAtlasInfo {
    float2 offset;
    float2 scale;
    float rotation;
    float padding;
};

float2 sampleTextureAtlas(float2 originalUV, 
                         constant TextureAtlasInfo& atlasInfo) {
    
    // Apply rotation
    float cosR = cos(atlasInfo.rotation);
    float sinR = sin(atlasInfo.rotation);
    float2 rotatedUV = float2(
        originalUV.x * cosR - originalUV.y * sinR,
        originalUV.x * sinR + originalUV.y * cosR
    );
    
    // Apply scale and offset
    return rotatedUV * atlasInfo.scale + atlasInfo.offset;
}
```

## Performance Optimization Techniques

### Shader Optimization Strategies

1. **Minimize Texture Samples**: Combine multiple material properties into single textures
2. **Use Lower Precision**: Use `half` precision for intermediate calculations when possible
3. **Branch Reduction**: Use conditional moves instead of branches
4. **Loop Unrolling**: Unroll small loops for better performance

```metal
// Optimized PBR fragment shader with reduced precision
fragment half4 optimizedPBRFragment(VertexOutput input [[stage_in]],
                                   constant Uniforms& uniforms [[buffer(0)]],
                                   constant MaterialTextures& textures [[buffer(1)]]) {
    
    // Use half precision for intermediate calculations
    half3 albedo = half3(textures.albedo.sample(textures.textureSampler, input.texCoord).rgb);
    half2 metallicRoughness = half2(textures.metallicRoughness.sample(textures.textureSampler, input.texCoord).bg);
    half metallic = metallicRoughness.x;
    half roughness = metallicRoughness.y;
    
    half3 N = half3(normalize(input.worldNormal));
    half3 V = half3(normalize(uniforms.cameraPosition - input.worldPosition));
    
    // Simplified lighting calculation
    half3 L = half3(normalize(-uniforms.lightDirection));
    half3 H = normalize(V + L);
    
    half NdotV = saturate(dot(N, V));
    half NdotL = saturate(dot(N, L));
    half NdotH = saturate(dot(N, H));
    half VdotH = saturate(dot(V, H));
    
    // Simplified BRDF
    half D = distributionGGX_half(NdotH, roughness);
    half G = geometrySmith_half(NdotV, NdotL, roughness);
    half3 F = fresnelSchlick_half(VdotH, mix(half3(0.04h), albedo, metallic));
    
    half3 kS = F;
    half3 kD = (half3(1.0h) - kS) * (1.0h - metallic);
    
    half3 specular = (D * G * F) / max(4.0h * NdotV * NdotL, 0.001h);
    half3 diffuse = kD * albedo / half(M_PI_F);
    
    half3 color = (diffuse + specular) * NdotL;
    
    return half4(color, 1.0h);
}
```

## Debugging Advanced Shaders

### Visual Debugging Techniques

```metal
// Debug visualization modes
enum DebugMode {
    Normal = 0,
    Albedo = 1,
    Metallic = 2,
    Roughness = 3,
    WorldNormal = 4,
    Lighting = 5,
    Specular = 6,
    Diffuse = 7
};

fragment float4 debugPBRShader(VertexOutput input [[stage_in]],
                              constant Uniforms& uniforms [[buffer(0)]],
                              constant int& debugMode [[buffer(1)]],
                              constant MaterialTextures& textures [[buffer(2)]]) {
    
    switch (debugMode) {
        case Albedo:
            return float4(textures.albedo.sample(textures.textureSampler, input.texCoord).rgb, 1.0);
            
        case Metallic:
            float metallic = textures.metallic.sample(textures.textureSampler, input.texCoord).r;
            return float4(metallic, metallic, metallic, 1.0);
            
        case Roughness:
            float roughness = textures.roughness.sample(textures.textureSampler, input.texCoord).r;
            return float4(roughness, roughness, roughness, 1.0);
            
        case WorldNormal:
            float3 normal = normalize(input.worldNormal);
            return float4(normal * 0.5 + 0.5, 1.0);
            
        default:
            // Full PBR rendering
            return pbrFragmentShader(input, uniforms, textures);
    }
}
```

## Practical Exercises

### Exercise 1: Basic PBR Implementation

Create a basic PBR shader that renders a sphere with adjustable material properties:

```swift
class PBRExercise {
    struct MaterialProperties {
        var baseColor = SIMD3<Float>(0.5, 0.5, 0.5)
        var metallic: Float = 0.0
        var roughness: Float = 0.5
    }
    
    func setupPBRPipeline(device: MTLDevice, library: MTLLibrary) -> MTLRenderPipelineState? {
        let vertexFunction = library.makeFunction(name: "pbrVertexShader")
        let fragmentFunction = library.makeFunction(name: "pbrFragmentShader")
        
        let pipelineDescriptor = MTLRenderPipelineDescriptor()
        pipelineDescriptor.vertexFunction = vertexFunction
        pipelineDescriptor.fragmentFunction = fragmentFunction
        pipelineDescriptor.colorAttachments[0].pixelFormat = .bgra8Unorm_srgb
        pipelineDescriptor.depthAttachmentPixelFormat = .depth32Float
        
        return try? device.makeRenderPipelineState(descriptor: pipelineDescriptor)
    }
}
```

### Exercise 2: Environment Mapping Setup

Implement a cubemap environment mapping system:

```swift
class EnvironmentMapper {
    func generateEnvironmentCubemap(from equirectangularTexture: MTLTexture, 
                                  device: MTLDevice, 
                                  commandQueue: MTLCommandQueue) -> MTLTexture? {
        
        let cubemapDescriptor = MTLTextureDescriptor.textureCubeDescriptor(
            pixelFormat: .rgba16Float,
            size: 512,
            mipmapped: true
        )
        
        guard let cubemapTexture = device.makeTexture(descriptor: cubemapDescriptor) else {
            return nil
        }
        
        // Convert equirectangular to cubemap using compute shader
        // Implementation details...
        
        return cubemapTexture
    }
}
```

### Exercise 3: Normal Mapping Implementation

Create a normal mapping system with detail textures:

```metal
// Exercise: Implement blend normal function
float3 blendNormals(float3 baseNormal, float3 detailNormal) {
    // TODO: Implement proper normal blending
    return normalize(float3(baseNormal.xy + detailNormal.xy, baseNormal.z));
}
```

## Real-World Applications

### Game Engine Integration

Modern game engines like Unreal Engine and Unity use similar PBR implementations:

1. **Material Authoring**: Artists create materials using standard PBR workflows
2. **Lighting Pipeline**: Real-time lighting systems use IBL for ambient lighting
3. **Performance Scaling**: LOD systems adjust shading complexity based on distance

### Architectural Visualization

PBR shading is crucial for architectural visualization:

1. **Material Accuracy**: Represents real-world materials accurately
2. **Lighting Simulation**: Uses HDR environment maps from real locations
3. **Interactive Exploration**: Real-time rendering for client presentations

## Performance Considerations

### Memory Bandwidth Optimization

1. **Texture Compression**: Use compressed formats (ASTC, BC7) for mobile platforms
2. **Texture Streaming**: Load textures on-demand to manage memory
3. **Level-of-Detail**: Use lower resolution textures for distant objects

### GPU Utilization

1. **Wavefront Occupancy**: Ensure shaders don't use too many registers
2. **Branching**: Minimize dynamic branching in fragment shaders
3. **Instruction Count**: Keep shader instruction count reasonable

## Common Pitfalls and Solutions

### Linear vs. sRGB Color Space

**Problem**: Incorrect color space handling leads to washed-out or overly dark renders.

**Solution**: Ensure all albedo textures are in sRGB space and lighting calculations are performed in linear space.

### Energy Conservation Violations

**Problem**: Materials that reflect more light than they receive.

**Solution**: Implement proper energy conservation in the BRDF evaluation.

### Normal Map Artifacts

**Problem**: Visible seams or incorrect shading with normal maps.

**Solution**: Ensure proper tangent space calculation and consistent UV mapping.

## Further Study and References

### Essential Reading

1. **"Real-Time Rendering" by Möller, Haines, and Hoffman** - Comprehensive graphics programming reference
2. **"Physically Based Rendering" by Pharr, Jakob, and Humphreys** - Deep dive into PBR theory
3. **"GPU Gems" series** - Practical GPU programming techniques

### Online Resources

1. **LearnOpenGL PBR Tutorial** - Excellent introduction to PBR concepts
2. **Substance Designer Documentation** - Material authoring workflows
3. **Unreal Engine Documentation** - Industry-standard PBR implementation

### Research Papers

1. **"Microfacet Models for Refraction through Rough Surfaces"** - Cook-Torrance BRDF foundation
2. **"Real-time Polygonal-light Shading with Linearly Transformed Cosines"** - Advanced lighting techniques
3. **"A Reflectance Model for Computer Graphics"** - Historical perspective on shading models

## Summary

This lesson covered advanced shading techniques essential for modern graphics programming:

1. **Physically Based Rendering (PBR)** provides a principled approach to shading that produces consistent results under varying lighting conditions
2. **Image-Based Lighting (IBL)** captures real-world lighting for realistic ambient illumination
3. **Normal and parallax mapping** add surface detail without increasing geometry complexity
4. **The Cook-Torrance BRDF** offers physically accurate material representation
5. **Environment mapping** provides realistic reflections and lighting from all directions
6. **Performance optimization** techniques ensure real-time rendering performance

These techniques form the foundation of contemporary graphics rendering and are essential for creating photorealistic real-time graphics. Practice implementing each technique and experiment with different parameters to understand their visual impact and performance characteristics.

The next lesson will explore geometry and tessellation techniques, building upon the shading knowledge gained here to create more complex and detailed geometry.