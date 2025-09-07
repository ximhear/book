# Day 6: 조명과 셰이딩 모델

## 학습 목표
- 물리 기반 조명 이론과 실제 구현 방법 이해
- 다양한 조명 모델 (Lambert, Phong, Blinn-Phong, PBR) 구현
- 그림자 기법 (Shadow Mapping, CSM) 마스터
- 고급 조명 효과 (IBL, SSR, SSAO) 이해
- 실시간 조명 최적화 기법 학습

---

## 1. 조명 이론 기초

### 1.1 빛과 물질의 상호작용

빛이 표면에 닿을 때 일어나는 현상들:

```
입사광 (Incident Light)
    ↓
표면 상호작용
    ↓
┌─────────────┬─────────────┬─────────────┐
│   반사광     │   굴절광     │   흡수       │
│ (Reflection) │(Refraction) │ (Absorption) │
└─────────────┴─────────────┴─────────────┘
    ↓              ↓              ↓
관찰자에게 도달   투과/산란      열에너지
```

### 1.2 BRDF (양방향 반사율 분포 함수)

BRDF는 표면에서의 빛 반사를 수학적으로 모델링합니다:

```cpp
// MSL에서 BRDF 구현
#include <metal_stdlib>
using namespace metal;

// 기본 BRDF 구조
struct BRDF {
    float3 diffuse;
    float3 specular;
    float roughness;
    float metallic;
};

// Lambert 확산 반사
float3 lambertDiffuse(float3 albedo) {
    return albedo / M_PI_F;
}

// 프레넬 효과 (Schlick 근사)
float3 fresnelSchlick(float cosTheta, float3 F0) {
    return F0 + (1.0 - F0) * pow(1.0 - cosTheta, 5.0);
}

// 마이크로패싯 분포 (GGX/Trowbridge-Reitz)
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

// 기하학적 감쇠 (Smith 방법)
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
```

### 1.3 조명 방정식

렌더링 방정식의 실시간 근사:

```cpp
// 실시간 렌더링에서의 조명 계산
float3 calculateLighting(float3 worldPos,
                        float3 normal,
                        float3 viewDir,
                        float3 albedo,
                        float roughness,
                        float metallic,
                        constant LightData* lights,
                        int lightCount) {
    
    float3 F0 = mix(float3(0.04), albedo, metallic);  // 기본 반사율
    float3 Lo = float3(0.0);  // 출력 휘도
    
    // 각 광원에 대해 조명 계산
    for (int i = 0; i < lightCount; i++) {
        float3 lightDir = normalize(lights[i].position - worldPos);
        float3 halfwayDir = normalize(viewDir + lightDir);
        float distance = length(lights[i].position - worldPos);
        float attenuation = 1.0 / (distance * distance);  // 물리적 감쇠
        float3 radiance = lights[i].color * lights[i].intensity * attenuation;
        
        // Cook-Torrance BRDF
        float NDF = distributionGGX(normal, halfwayDir, roughness);
        float G = geometrySmith(normal, viewDir, lightDir, roughness);
        float3 F = fresnelSchlick(max(dot(halfwayDir, viewDir), 0.0), F0);
        
        float3 kS = F;
        float3 kD = float3(1.0) - kS;
        kD *= 1.0 - metallic;  // 금속은 확산 반사 없음
        
        float3 numerator = NDF * G * F;
        float denominator = 4.0 * max(dot(normal, viewDir), 0.0) * 
                                  max(dot(normal, lightDir), 0.0) + 0.0001;
        float3 specular = numerator / denominator;
        
        float NdotL = max(dot(normal, lightDir), 0.0);
        Lo += (kD * albedo / M_PI_F + specular) * radiance * NdotL;
    }
    
    return Lo;
}
```

---

## 2. 기본 조명 모델 구현

### 2.1 Lambert 확산 반사

가장 단순한 확산 반사 모델:

```cpp
// Lambert.metal
#include <metal_stdlib>
using namespace metal;

struct VertexIn {
    float3 position [[attribute(0)]];
    float3 normal   [[attribute(1)]];
    float2 texCoord [[attribute(2)]];
};

struct VertexOut {
    float4 position [[position]];
    float3 worldPosition;
    float3 worldNormal;
    float2 texCoord;
};

struct Uniforms {
    float4x4 modelMatrix;
    float4x4 viewMatrix;
    float4x4 projectionMatrix;
    float4x4 normalMatrix;
    float3 lightPosition;
    float3 lightColor;
    float lightIntensity;
};

[[vertex]]
VertexOut lambert_vertex_main(VertexIn in [[stage_in]],
                              constant Uniforms& uniforms [[buffer(1)]]) {
    VertexOut out;
    
    float4x4 mvp = uniforms.projectionMatrix * uniforms.viewMatrix * uniforms.modelMatrix;
    out.position = mvp * float4(in.position, 1.0);
    out.worldPosition = (uniforms.modelMatrix * float4(in.position, 1.0)).xyz;
    out.worldNormal = normalize((uniforms.normalMatrix * float4(in.normal, 0.0)).xyz);
    out.texCoord = in.texCoord;
    
    return out;
}

[[fragment]]
float4 lambert_fragment_main(VertexOut in [[stage_in]],
                             constant Uniforms& uniforms [[buffer(1)]],
                             texture2d<float> albedoTexture [[texture(0)]],
                             sampler textureSampler [[sampler(0)]]) {
    
    // 재질 속성
    float3 albedo = albedoTexture.sample(textureSampler, in.texCoord).rgb;
    
    // 조명 벡터
    float3 lightDir = normalize(uniforms.lightPosition - in.worldPosition);
    float3 normal = normalize(in.worldNormal);
    
    // Lambert 확산 반사
    float NdotL = max(dot(normal, lightDir), 0.0);
    
    // 거리 감쇠
    float distance = length(uniforms.lightPosition - in.worldPosition);
    float attenuation = 1.0 / (1.0 + 0.1 * distance + 0.01 * distance * distance);
    
    // 최종 색상
    float3 diffuse = albedo * uniforms.lightColor * uniforms.lightIntensity * NdotL * attenuation;
    float3 ambient = albedo * 0.1;  // 간단한 환경광
    
    return float4(ambient + diffuse, 1.0);
}
```

### 2.2 Phong 반사 모델

정반사를 포함한 고전적 모델:

```cpp
// Phong.metal
[[fragment]]
float4 phong_fragment_main(VertexOut in [[stage_in]],
                           constant Uniforms& uniforms [[buffer(1)]],
                           texture2d<float> albedoTexture [[texture(0)]],
                           sampler textureSampler [[sampler(0)]]) {
    
    float3 albedo = albedoTexture.sample(textureSampler, in.texCoord).rgb;
    
    // 조명 벡터들
    float3 lightDir = normalize(uniforms.lightPosition - in.worldPosition);
    float3 viewDir = normalize(uniforms.cameraPosition - in.worldPosition);
    float3 normal = normalize(in.worldNormal);
    
    // 반사 벡터 (Phong 모델)
    float3 reflectDir = reflect(-lightDir, normal);
    
    // 확산 반사 (Lambert)
    float NdotL = max(dot(normal, lightDir), 0.0);
    float3 diffuse = albedo * uniforms.lightColor * NdotL;
    
    // 정반사 (Phong)
    float RdotV = max(dot(reflectDir, viewDir), 0.0);
    float specularStrength = 0.5;
    float shininess = 32.0;  // 광택도
    float3 specular = specularStrength * uniforms.lightColor * pow(RdotV, shininess);
    
    // 환경광
    float3 ambient = albedo * 0.1;
    
    // 거리 감쇠
    float distance = length(uniforms.lightPosition - in.worldPosition);
    float attenuation = 1.0 / (distance * distance);
    
    return float4(ambient + (diffuse + specular) * attenuation, 1.0);
}
```

### 2.3 Blinn-Phong 반사 모델

계산 효율성을 개선한 모델:

```cpp
// BlinnPhong.metal
[[fragment]]
float4 blinn_phong_fragment_main(VertexOut in [[stage_in]],
                                 constant Uniforms& uniforms [[buffer(1)]],
                                 texture2d<float> albedoTexture [[texture(0)]],
                                 sampler textureSampler [[sampler(0)]]) {
    
    float3 albedo = albedoTexture.sample(textureSampler, in.texCoord).rgb;
    
    // 조명 벡터들
    float3 lightDir = normalize(uniforms.lightPosition - in.worldPosition);
    float3 viewDir = normalize(uniforms.cameraPosition - in.worldPosition);
    float3 normal = normalize(in.worldNormal);
    
    // 하프웨이 벡터 (Blinn-Phong의 핵심)
    float3 halfwayDir = normalize(lightDir + viewDir);
    
    // 확산 반사
    float NdotL = max(dot(normal, lightDir), 0.0);
    float3 diffuse = albedo * uniforms.lightColor * NdotL;
    
    // 정반사 (Blinn-Phong)
    float NdotH = max(dot(normal, halfwayDir), 0.0);
    float specularStrength = 0.5;
    float shininess = 64.0;  // Blinn-Phong은 더 높은 지수 사용
    float3 specular = specularStrength * uniforms.lightColor * pow(NdotH, shininess);
    
    // 환경광
    float3 ambient = albedo * 0.1;
    
    // 거리 감쇠
    float distance = length(uniforms.lightPosition - in.worldPosition);
    float attenuation = 1.0 / (distance * distance);
    
    return float4(ambient + (diffuse + specular) * attenuation, 1.0);
}
```

---

## 3. 물리 기반 렌더링 (PBR)

### 3.1 PBR 재질 시스템

```swift
// PBRMaterial.swift
import Metal

struct PBRMaterial {
    var albedo: SIMD3<Float> = SIMD3<Float>(1.0, 1.0, 1.0)
    var metallic: Float = 0.0
    var roughness: Float = 0.5
    var ao: Float = 1.0  // Ambient Occlusion
    var emissive: SIMD3<Float> = SIMD3<Float>(0.0, 0.0, 0.0)
    
    // 텍스처 맵들
    var albedoTexture: MTLTexture?
    var metallicRoughnessTexture: MTLTexture?  // R=?, G=Roughness, B=Metallic
    var normalTexture: MTLTexture?
    var aoTexture: MTLTexture?
    var emissiveTexture: MTLTexture?
}

class PBRMaterialManager {
    private let device: MTLDevice
    private var materials: [String: PBRMaterial] = [:]
    
    init(device: MTLDevice) {
        self.device = device
        createDefaultMaterials()
    }
    
    private func createDefaultMaterials() {
        // 금속 재질
        var metal = PBRMaterial()
        metal.albedo = SIMD3<Float>(0.7, 0.7, 0.7)
        metal.metallic = 1.0
        metal.roughness = 0.1
        materials["metal"] = metal
        
        // 플라스틱 재질
        var plastic = PBRMaterial()
        plastic.albedo = SIMD3<Float>(0.9, 0.1, 0.1)
        plastic.metallic = 0.0
        plastic.roughness = 0.3
        materials["plastic"] = plastic
        
        // 러버 재질
        var rubber = PBRMaterial()
        rubber.albedo = SIMD3<Float>(0.1, 0.1, 0.1)
        rubber.metallic = 0.0
        rubber.roughness = 0.9
        materials["rubber"] = rubber
    }
    
    func getMaterial(name: String) -> PBRMaterial? {
        return materials[name]
    }
    
    func addMaterial(name: String, material: PBRMaterial) {
        materials[name] = material
    }
}
```

### 3.2 PBR 셰이더 구현

```cpp
// PBR.metal
#include <metal_stdlib>
using namespace metal;

struct PBRUniforms {
    float4x4 modelMatrix;
    float4x4 viewMatrix;
    float4x4 projectionMatrix;
    float4x4 normalMatrix;
    float3 cameraPosition;
    int lightCount;
};

struct LightData {
    float3 position;
    float3 color;
    float intensity;
    float range;
    int type;  // 0=directional, 1=point, 2=spot
};

struct MaterialData {
    float3 albedo;
    float metallic;
    float roughness;
    float ao;
    float3 emissive;
};

// PBR 유틸리티 함수들
float3 getNormalFromMap(texture2d<float> normalMap,
                       sampler normalSampler,
                       float2 texCoord,
                       float3 worldPos,
                       float3 normal) {
    float3 tangentNormal = normalMap.sample(normalSampler, texCoord).xyz * 2.0 - 1.0;
    
    float3 Q1 = dfdx(worldPos);
    float3 Q2 = dfdy(worldPos);
    float2 st1 = dfdx(texCoord);
    float2 st2 = dfdy(texCoord);
    
    float3 N = normalize(normal);
    float3 T = normalize(Q1 * st2.t - Q2 * st1.t);
    float3 B = -normalize(cross(N, T));
    float3x3 TBN = float3x3(T, B, N);
    
    return normalize(TBN * tangentNormal);
}

[[fragment]]
float4 pbr_fragment_main(VertexOut in [[stage_in]],
                         constant PBRUniforms& uniforms [[buffer(1)]],
                         constant MaterialData& material [[buffer(2)]],
                         constant LightData* lights [[buffer(3)]],
                         texture2d<float> albedoTexture [[texture(0)]],
                         texture2d<float> metallicRoughnessTexture [[texture(1)]],
                         texture2d<float> normalTexture [[texture(2)]],
                         texture2d<float> aoTexture [[texture(3)]],
                         texture2d<float> emissiveTexture [[texture(4)]],
                         sampler textureSampler [[sampler(0)]]) {
    
    // 재질 속성 샘플링
    float3 albedo = albedoTexture.sample(textureSampler, in.texCoord).rgb * material.albedo;
    float3 metallicRoughness = metallicRoughnessTexture.sample(textureSampler, in.texCoord).rgb;
    float metallic = metallicRoughness.b * material.metallic;
    float roughness = metallicRoughness.g * material.roughness;
    float ao = aoTexture.sample(textureSampler, in.texCoord).r * material.ao;
    float3 emissive = emissiveTexture.sample(textureSampler, in.texCoord).rgb * material.emissive;
    
    // 법선 계산
    float3 N = getNormalFromMap(normalTexture, textureSampler, in.texCoord, 
                               in.worldPosition, in.worldNormal);
    float3 V = normalize(uniforms.cameraPosition - in.worldPosition);
    
    // 기본 반사율 계산
    float3 F0 = mix(float3(0.04), albedo, metallic);
    
    // 반사 방정식
    float3 Lo = float3(0.0);
    
    for (int i = 0; i < uniforms.lightCount; i++) {
        LightData light = lights[i];
        
        // 조명 방향과 거리
        float3 L;
        float attenuation = 1.0;
        
        if (light.type == 0) {  // Directional light
            L = normalize(-light.position);
        } else {  // Point/Spot light
            L = normalize(light.position - in.worldPosition);
            float distance = length(light.position - in.worldPosition);
            attenuation = 1.0 / (distance * distance);
            
            // 범위 제한
            if (distance > light.range) {
                attenuation = 0.0;
            }
        }
        
        float3 H = normalize(V + L);
        float3 radiance = light.color * light.intensity * attenuation;
        
        // Cook-Torrance BRDF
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
    
    // 환경광 (간단한 근사)
    float3 ambient = float3(0.03) * albedo * ao;
    
    // 최종 색상
    float3 color = ambient + Lo + emissive;
    
    // HDR 톤매핑 (Reinhard)
    color = color / (color + float3(1.0));
    
    // 감마 보정
    color = pow(color, float3(1.0 / 2.2));
    
    return float4(color, 1.0);
}
```

---

## 4. 그림자 구현

### 4.1 Shadow Mapping 기초

```swift
// ShadowMapRenderer.swift
import Metal

class ShadowMapRenderer {
    private let device: MTLDevice
    private var shadowMapTexture: MTLTexture!
    private var shadowMapPipeline: MTLRenderPipelineState!
    private var shadowDepthState: MTLDepthStencilState!
    
    private let shadowMapSize: Int = 1024
    
    init(device: MTLDevice) throws {
        self.device = device
        try setupShadowMapping()
    }
    
    private func setupShadowMapping() throws {
        // 섀도우 맵 텍스처 생성
        let shadowMapDescriptor = MTLTextureDescriptor.texture2DDescriptor(
            pixelFormat: .depth32Float,
            width: shadowMapSize,
            height: shadowMapSize,
            mipmapped: false
        )
        shadowMapDescriptor.usage = [.renderTarget, .shaderRead]
        shadowMapDescriptor.storageMode = .private
        
        shadowMapTexture = device.makeTexture(descriptor: shadowMapDescriptor)
        
        // 섀도우 맵 파이프라인 생성
        let library = device.makeDefaultLibrary()
        let shadowVertexFunction = library?.makeFunction(name: "shadow_vertex_main")
        
        let shadowPipelineDescriptor = MTLRenderPipelineDescriptor()
        shadowPipelineDescriptor.vertexFunction = shadowVertexFunction
        shadowPipelineDescriptor.fragmentFunction = nil  // 깊이만 렌더링
        shadowPipelineDescriptor.depthAttachmentPixelFormat = .depth32Float
        
        shadowMapPipeline = try device.makeRenderPipelineState(descriptor: shadowPipelineDescriptor)
        
        // 깊이 스텐실 상태
        let depthDescriptor = MTLDepthStencilDescriptor()
        depthDescriptor.depthCompareFunction = .less
        depthDescriptor.isDepthWriteEnabled = true
        
        shadowDepthState = device.makeDepthStencilState(descriptor: depthDescriptor)
    }
    
    func renderShadowMap(commandBuffer: MTLCommandBuffer, 
                        scene: Scene, 
                        lightViewMatrix: simd_float4x4,
                        lightProjectionMatrix: simd_float4x4) {
        
        let renderPassDescriptor = MTLRenderPassDescriptor()
        renderPassDescriptor.depthAttachment.texture = shadowMapTexture
        renderPassDescriptor.depthAttachment.loadAction = .clear
        renderPassDescriptor.depthAttachment.clearDepth = 1.0
        renderPassDescriptor.depthAttachment.storeAction = .store
        
        guard let renderEncoder = commandBuffer.makeRenderCommandEncoder(descriptor: renderPassDescriptor) else {
            return
        }
        
        renderEncoder.setRenderPipelineState(shadowMapPipeline)
        renderEncoder.setDepthStencilState(shadowDepthState)
        
        let lightViewProjectionMatrix = lightProjectionMatrix * lightViewMatrix
        
        // 씬의 모든 오브젝트를 라이트 관점에서 렌더링
        for object in scene.objects {
            let modelMatrix = object.transform.matrix
            let mvpMatrix = lightViewProjectionMatrix * modelMatrix
            
            var shadowUniforms = ShadowUniforms(mvpMatrix: mvpMatrix)
            renderEncoder.setVertexBytes(&shadowUniforms, 
                                       length: MemoryLayout<ShadowUniforms>.size, 
                                       index: 1)
            
            object.render(encoder: renderEncoder)
        }
        
        renderEncoder.endEncoding()
    }
}

struct ShadowUniforms {
    var mvpMatrix: simd_float4x4
}
```

### 4.2 Shadow Mapping 셰이더

```cpp
// Shadow.metal
#include <metal_stdlib>
using namespace metal;

struct ShadowVertexIn {
    float3 position [[attribute(0)]];
};

struct ShadowVertexOut {
    float4 position [[position]];
};

struct ShadowUniforms {
    float4x4 mvpMatrix;
};

// 섀도우 맵 생성용 버텍스 셰이더
[[vertex]]
ShadowVertexOut shadow_vertex_main(ShadowVertexIn in [[stage_in]],
                                   constant ShadowUniforms& uniforms [[buffer(1)]]) {
    ShadowVertexOut out;
    out.position = uniforms.mvpMatrix * float4(in.position, 1.0);
    return out;
}

// 섀도우 맵 사용 (메인 렌더링)
struct MainVertexOut {
    float4 position [[position]];
    float3 worldPosition;
    float3 worldNormal;
    float2 texCoord;
    float4 shadowPosition;  // 라이트 공간 좌표
};

struct MainUniforms {
    float4x4 modelMatrix;
    float4x4 viewMatrix;
    float4x4 projectionMatrix;
    float4x4 lightViewProjectionMatrix;  // 섀도우 매트릭스
    float3 lightPosition;
    float3 lightColor;
    float3 cameraPosition;
};

[[vertex]]
MainVertexOut main_vertex_with_shadow(VertexIn in [[stage_in]],
                                     constant MainUniforms& uniforms [[buffer(1)]]) {
    MainVertexOut out;
    
    float4x4 mvp = uniforms.projectionMatrix * uniforms.viewMatrix * uniforms.modelMatrix;
    out.position = mvp * float4(in.position, 1.0);
    out.worldPosition = (uniforms.modelMatrix * float4(in.position, 1.0)).xyz;
    out.worldNormal = normalize((uniforms.modelMatrix * float4(in.normal, 0.0)).xyz);
    out.texCoord = in.texCoord;
    
    // 라이트 공간으로 변환
    out.shadowPosition = uniforms.lightViewProjectionMatrix * float4(out.worldPosition, 1.0);
    
    return out;
}

// PCF (Percentage Closer Filtering)를 사용한 부드러운 그림자
float shadowCalculation(float4 shadowPos, 
                       depth2d<float> shadowMap, 
                       sampler shadowSampler) {
    // 원근 나눗셈
    float3 projCoords = shadowPos.xyz / shadowPos.w;
    
    // NDC를 [0,1] 범위로 변환
    projCoords = projCoords * 0.5 + 0.5;
    
    // 그림자 맵 범위를 벗어나면 그림자 없음
    if (projCoords.z > 1.0) {
        return 0.0;
    }
    
    float currentDepth = projCoords.z;
    
    // PCF (Percentage Closer Filtering)
    float shadow = 0.0;
    float2 texelSize = 1.0 / float2(1024.0);  // 섀도우 맵 크기
    
    for (int x = -1; x <= 1; ++x) {
        for (int y = -1; y <= 1; ++y) {
            float2 offset = float2(x, y) * texelSize;
            float pcfDepth = shadowMap.sample(shadowSampler, projCoords.xy + offset);
            shadow += (currentDepth - 0.005 > pcfDepth) ? 1.0 : 0.0;  // 바이어스 추가
        }
    }
    shadow /= 9.0;
    
    return shadow;
}

[[fragment]]
float4 main_fragment_with_shadow(MainVertexOut in [[stage_in]],
                                constant MainUniforms& uniforms [[buffer(1)]],
                                texture2d<float> albedoTexture [[texture(0)]],
                                depth2d<float> shadowMap [[texture(1)]],
                                sampler textureSampler [[sampler(0)]],
                                sampler shadowSampler [[sampler(1)]]) {
    
    float3 albedo = albedoTexture.sample(textureSampler, in.texCoord).rgb;
    
    // 조명 계산
    float3 lightDir = normalize(uniforms.lightPosition - in.worldPosition);
    float3 viewDir = normalize(uniforms.cameraPosition - in.worldPosition);
    float3 normal = normalize(in.worldNormal);
    
    // Blinn-Phong 조명
    float3 halfwayDir = normalize(lightDir + viewDir);
    float NdotL = max(dot(normal, lightDir), 0.0);
    float NdotH = max(dot(normal, halfwayDir), 0.0);
    
    float3 diffuse = albedo * uniforms.lightColor * NdotL;
    float3 specular = uniforms.lightColor * pow(NdotH, 64.0) * 0.5;
    
    // 그림자 계산
    float shadow = shadowCalculation(in.shadowPosition, shadowMap, shadowSampler);
    
    // 환경광
    float3 ambient = albedo * 0.15;
    
    // 최종 색상 (그림자 영역은 확산광과 정반사가 감소)
    float3 lighting = ambient + (1.0 - shadow) * (diffuse + specular);
    
    return float4(lighting, 1.0);
}
```

### 4.3 Cascaded Shadow Maps (CSM)

원거리 그림자 품질 향상을 위한 기법:

```swift
class CascadedShadowMapRenderer {
    private let device: MTLDevice
    private let cascadeCount: Int = 4
    private var shadowMapArray: MTLTexture!
    private var cascadeSplits: [Float] = []
    
    init(device: MTLDevice) throws {
        self.device = device
        try setupCSM()
    }
    
    private func setupCSM() throws {
        // 텍스처 배열 생성
        let descriptor = MTLTextureDescriptor()
        descriptor.textureType = .type2DArray
        descriptor.pixelFormat = .depth32Float
        descriptor.width = 1024
        descriptor.height = 1024
        descriptor.arrayLength = cascadeCount
        descriptor.usage = [.renderTarget, .shaderRead]
        descriptor.storageMode = .private
        
        shadowMapArray = device.makeTexture(descriptor: descriptor)
        
        // 캐스케이드 분할 거리 계산
        calculateCascadeSplits()
    }
    
    private func calculateCascadeSplits() {
        let nearPlane: Float = 0.1
        let farPlane: Float = 100.0
        let lambda: Float = 0.5  // 로그-선형 혼합 비율
        
        cascadeSplits = []
        
        for i in 0...cascadeCount {
            let p = Float(i) / Float(cascadeCount)
            
            // 로그 분할
            let logSplit = nearPlane * pow(farPlane / nearPlane, p)
            
            // 선형 분할
            let linearSplit = nearPlane + (farPlane - nearPlane) * p
            
            // 혼합
            let split = lambda * logSplit + (1.0 - lambda) * linearSplit
            cascadeSplits.append(split)
        }
    }
    
    func renderCSM(commandBuffer: MTLCommandBuffer,
                   scene: Scene,
                   camera: Camera,
                   lightDirection: SIMD3<Float>) {
        
        for cascade in 0..<cascadeCount {
            let nearPlane = cascadeSplits[cascade]
            let farPlane = cascadeSplits[cascade + 1]
            
            // 프러스텀 모서리 계산
            let frustumCorners = calculateFrustumCorners(
                camera: camera,
                nearPlane: nearPlane,
                farPlane: farPlane
            )
            
            // 라이트 뷰 매트릭스 계산
            let lightViewMatrix = calculateLightViewMatrix(
                frustumCorners: frustumCorners,
                lightDirection: lightDirection
            )
            
            // 라이트 프로젝션 매트릭스 계산
            let lightProjectionMatrix = calculateLightProjectionMatrix(
                frustumCorners: frustumCorners,
                lightViewMatrix: lightViewMatrix
            )
            
            // 섀도우 맵 렌더링
            renderCascade(
                commandBuffer: commandBuffer,
                cascadeIndex: cascade,
                scene: scene,
                lightViewMatrix: lightViewMatrix,
                lightProjectionMatrix: lightProjectionMatrix
            )
        }
    }
    
    private func renderCascade(commandBuffer: MTLCommandBuffer,
                             cascadeIndex: Int,
                             scene: Scene,
                             lightViewMatrix: simd_float4x4,
                             lightProjectionMatrix: simd_float4x4) {
        
        let renderPassDescriptor = MTLRenderPassDescriptor()
        renderPassDescriptor.depthAttachment.texture = shadowMapArray
        renderPassDescriptor.depthAttachment.slice = cascadeIndex
        renderPassDescriptor.depthAttachment.loadAction = .clear
        renderPassDescriptor.depthAttachment.clearDepth = 1.0
        renderPassDescriptor.depthAttachment.storeAction = .store
        
        // 렌더링 로직...
    }
}
```

---

## 5. 고급 조명 기법

### 5.1 Image-Based Lighting (IBL)

환경 맵을 사용한 현실적 조명:

```cpp
// IBL.metal
#include <metal_stdlib>
using namespace metal;

// 큐브맵에서 환경광 샘플링
float3 sampleEnvironmentMap(texturecube<float> envMap,
                           sampler envSampler,
                           float3 direction,
                           float roughness) {
    // 러프니스에 따른 밉맵 레벨 계산
    float mipLevel = roughness * 6.0;  // 6개 밉레벨 가정
    return envMap.sample(envSampler, direction, level(mipLevel)).rgb;
}

// 프레넬 반사율 계산 (환경 매핑용)
float3 fresnelSchlickRoughness(float cosTheta, float3 F0, float roughness) {
    return F0 + (max(float3(1.0 - roughness), F0) - F0) * pow(1.0 - cosTheta, 5.0);
}

[[fragment]]
float4 ibl_fragment_main(VertexOut in [[stage_in]],
                         constant PBRUniforms& uniforms [[buffer(1)]],
                         constant MaterialData& material [[buffer(2)]],
                         texturecube<float> irradianceMap [[texture(5)]],
                         texturecube<float> prefilterMap [[texture(6)]],
                         texture2d<float> brdfLUT [[texture(7)]],
                         sampler envSampler [[sampler(1)]]) {
    
    // 기본 PBR 계산...
    float3 albedo = /* ... */;
    float metallic = /* ... */;
    float roughness = /* ... */;
    float ao = /* ... */;
    
    float3 N = normalize(in.worldNormal);
    float3 V = normalize(uniforms.cameraPosition - in.worldPosition);
    float3 R = reflect(-V, N);
    
    float3 F0 = mix(float3(0.04), albedo, metallic);
    
    // 직접 조명 계산 (이전과 동일)
    float3 Lo = /* 직접 조명 계산 */;
    
    // 간접 조명 (IBL)
    float3 F = fresnelSchlickRoughness(max(dot(N, V), 0.0), F0, roughness);
    
    float3 kS = F;
    float3 kD = 1.0 - kS;
    kD *= 1.0 - metallic;
    
    // 확산 간접광 (Irradiance)
    float3 irradiance = irradianceMap.sample(envSampler, N).rgb;
    float3 diffuse = irradiance * albedo;
    
    // 정반사 간접광 (Prefiltered Environment Map)
    float3 prefilteredColor = prefilterMap.sample(envSampler, R, level(roughness * 6.0)).rgb;
    float2 envBRDF = brdfLUT.sample(envSampler, float2(max(dot(N, V), 0.0), roughness)).rg;
    float3 specular = prefilteredColor * (F * envBRDF.x + envBRDF.y);
    
    float3 ambient = (kD * diffuse + specular) * ao;
    
    float3 color = ambient + Lo;
    
    // HDR 톤매핑과 감마 보정
    color = color / (color + float3(1.0));
    color = pow(color, float3(1.0/2.2));
    
    return float4(color, 1.0);
}
```

### 5.2 Screen-Space Ambient Occlusion (SSAO)

스크린 공간에서의 환경 차폐 계산:

```cpp
// SSAO.metal
#include <metal_stdlib>
using namespace metal;

// SSAO 매개변수
constant float ssaoRadius = 0.5;
constant float ssaoBias = 0.025;
constant int ssaoSampleCount = 64;

// 랜덤 벡터 생성
float3 generateRandomVector(float2 texCoord, int index) {
    // 노이즈 텍스처 또는 계산된 랜덤 벡터 사용
    float angle = (texCoord.x * texCoord.y + float(index)) * 43758.5453;
    return normalize(float3(cos(angle), sin(angle), 0.5 + 0.5 * sin(angle * 2.0)));
}

[[fragment]]
float4 ssao_fragment_main(QuadVertexOut in [[stage_in]],
                          constant SSAOUniforms& uniforms [[buffer(0)]],
                          texture2d<float> gBufferDepth [[texture(0)]],
                          texture2d<float> gBufferNormal [[texture(1)]],
                          texture2d<float> noiseTexture [[texture(2)]],
                          sampler pointSampler [[sampler(0)]],
                          sampler noiseSampler [[sampler(1)]]) {
    
    float2 texCoord = in.texCoord;
    
    // G-Buffer에서 정보 읽기
    float depth = gBufferDepth.sample(pointSampler, texCoord).r;
    float3 normal = normalize(gBufferNormal.sample(pointSampler, texCoord).xyz * 2.0 - 1.0);
    
    // 뷰 공간 위치 재구성
    float3 viewPos = reconstructViewPosition(texCoord, depth, uniforms.invProjectionMatrix);
    
    // 반구 샘플링을 위한 TBN 매트릭스 구축
    float3 randomVec = noiseTexture.sample(noiseSampler, texCoord * uniforms.noiseScale).xyz;
    float3 tangent = normalize(randomVec - normal * dot(randomVec, normal));
    float3 bitangent = cross(normal, tangent);
    float3x3 TBN = float3x3(tangent, bitangent, normal);
    
    float occlusion = 0.0;
    
    // 샘플 포인트들 검사
    for (int i = 0; i < ssaoSampleCount; i++) {
        // 반구 내 랜덤 샘플 생성
        float3 sampleVec = generateSampleVector(i);
        sampleVec = TBN * sampleVec;
        sampleVec = viewPos + sampleVec * ssaoRadius;
        
        // 샘플 위치를 스크린 공간으로 변환
        float4 offset = float4(sampleVec, 1.0);
        offset = uniforms.projectionMatrix * offset;
        offset.xyz /= offset.w;
        offset.xyz = offset.xyz * 0.5 + 0.5;
        
        // 깊이 비교
        float sampleDepth = gBufferDepth.sample(pointSampler, offset.xy).r;
        float3 sampleViewPos = reconstructViewPosition(offset.xy, sampleDepth, uniforms.invProjectionMatrix);
        
        // 범위 체크와 차폐 계산
        float rangeCheck = smoothstep(0.0, 1.0, ssaoRadius / abs(viewPos.z - sampleViewPos.z));
        occlusion += (sampleViewPos.z >= sampleVec.z + ssaoBias ? 1.0 : 0.0) * rangeCheck;
    }
    
    occlusion = 1.0 - (occlusion / float(ssaoSampleCount));
    
    return float4(occlusion, occlusion, occlusion, 1.0);
}

// SSAO 블러 (노이즈 제거)
[[fragment]]
float4 ssao_blur_fragment_main(QuadVertexOut in [[stage_in]],
                               texture2d<float> ssaoTexture [[texture(0)]],
                               sampler linearSampler [[sampler(0)]]) {
    
    float2 texelSize = 1.0 / float2(textureSize(ssaoTexture, 0));
    float result = 0.0;
    
    for (int x = -2; x < 2; x++) {
        for (int y = -2; y < 2; y++) {
            float2 offset = float2(float(x), float(y)) * texelSize;
            result += ssaoTexture.sample(linearSampler, in.texCoord + offset).r;
        }
    }
    
    result /= 16.0;  // 4x4 커널
    
    return float4(result, result, result, 1.0);
}
```

---

## 6. 실습 프로젝트: 고급 조명 시스템

### 6.1 통합 조명 관리자

```swift
import Metal

class LightingSystem {
    private let device: MTLDevice
    
    // 조명 데이터
    private var directionalLights: [DirectionalLight] = []
    private var pointLights: [PointLight] = []
    private var spotLights: [SpotLight] = []
    
    // 버퍼들
    private var lightDataBuffer: MTLBuffer!
    private var maxLights: Int = 64
    
    // 그림자 시스템
    private var shadowMapRenderer: ShadowMapRenderer!
    private var csmRenderer: CascadedShadowMapRenderer!
    
    // IBL 시스템
    private var environmentMap: MTLTexture?
    private var irradianceMap: MTLTexture?
    private var prefilterMap: MTLTexture?
    private var brdfLUT: MTLTexture?
    
    init(device: MTLDevice) throws {
        self.device = device
        try setupLightingSystem()
    }
    
    private func setupLightingSystem() throws {
        // 조명 데이터 버퍼 생성
        lightDataBuffer = device.makeBuffer(
            length: MemoryLayout<LightData>.stride * maxLights,
            options: .storageModeShared
        )
        
        // 그림자 시스템 초기화
        shadowMapRenderer = try ShadowMapRenderer(device: device)
        csmRenderer = try CascadedShadowMapRenderer(device: device)
        
        // IBL 리소스 생성
        try setupIBL()
    }
    
    private func setupIBL() throws {
        // HDR 환경 맵 로딩 및 전처리
        // (실제로는 파일에서 로딩하거나 프로시저럴 생성)
    }
    
    func addLight(_ light: Light) {
        switch light {
        case let directional as DirectionalLight:
            directionalLights.append(directional)
        case let point as PointLight:
            pointLights.append(point)
        case let spot as SpotLight:
            spotLights.append(spot)
        default:
            break
        }
    }
    
    func updateLightBuffer() {
        guard let pointer = lightDataBuffer.contents().bindMemory(to: LightData.self, capacity: maxLights) else {
            return
        }
        
        var index = 0
        
        // 방향광 데이터 복사
        for light in directionalLights {
            if index >= maxLights { break }
            pointer[index] = light.lightData
            index += 1
        }
        
        // 점광 데이터 복사
        for light in pointLights {
            if index >= maxLights { break }
            pointer[index] = light.lightData
            index += 1
        }
        
        // 스포트라이트 데이터 복사
        for light in spotLights {
            if index >= maxLights { break }
            pointer[index] = light.lightData
            index += 1
        }
    }
    
    func render(commandBuffer: MTLCommandBuffer, scene: Scene, camera: Camera) {
        // 그림자 맵 렌더링
        if !directionalLights.isEmpty {
            let mainLight = directionalLights[0]
            
            // CSM 렌더링
            csmRenderer.renderCSM(
                commandBuffer: commandBuffer,
                scene: scene,
                camera: camera,
                lightDirection: mainLight.direction
            )
        }
        
        // 메인 렌더링 패스에서 조명 데이터 바인딩
        updateLightBuffer()
    }
}

// 조명 클래스들
protocol Light {
    var lightData: LightData { get }
}

class DirectionalLight: Light {
    var direction: SIMD3<Float>
    var color: SIMD3<Float>
    var intensity: Float
    
    var lightData: LightData {
        return LightData(
            position: direction,  // 방향광은 position에 방향 저장
            color: color,
            intensity: intensity,
            range: 0,
            type: 0
        )
    }
    
    init(direction: SIMD3<Float>, color: SIMD3<Float>, intensity: Float) {
        self.direction = normalize(direction)
        self.color = color
        self.intensity = intensity
    }
}

class PointLight: Light {
    var position: SIMD3<Float>
    var color: SIMD3<Float>
    var intensity: Float
    var range: Float
    
    var lightData: LightData {
        return LightData(
            position: position,
            color: color,
            intensity: intensity,
            range: range,
            type: 1
        )
    }
    
    init(position: SIMD3<Float>, color: SIMD3<Float>, intensity: Float, range: Float) {
        self.position = position
        self.color = color
        self.intensity = intensity
        self.range = range
    }
}

struct LightData {
    var position: SIMD3<Float>
    var color: SIMD3<Float>
    var intensity: Float
    var range: Float
    var type: Int32
    // 패딩을 위해 필요시 추가 변수들
}
```

---

## 7. 과제와 연습문제

### 과제 1: 동적 조명 시스템 (난이도: 초급)

다음 기능을 포함한 조명 시스템을 구현하세요:
- 여러 점광원 지원
- 조명 색상과 강도 실시간 조절
- 감쇠 함수 선택 (선형, 제곱, 지수)
- 조명 시각화 (디버그 렌더링)

### 과제 2: 그림자 품질 향상 (난이도: 중급)

다음 그림자 기법들을 구현하세요:
- Variance Shadow Maps (VSM)
- Exponential Shadow Maps (ESM)
- 소프트 셰도우 기법
- 셰도우 아크네 제거

### 과제 3: 고급 PBR 재질 (난이도: 고급)

다음을 포함한 완전한 PBR 시스템을 구현하세요:
- 다층 재질 (클리어 코트, 서브서페이스 스캐터링)
- 이방성 반사 (Anisotropic BRDF)
- 발광 재질 (Emissive Materials)
- 재질 블렌딩과 디테일 매핑

---

## 8. 성능 최적화

### 8.1 조명 컬링

```swift
class LightCulling {
    private let device: MTLDevice
    private var tiledLightCullingPipeline: MTLComputePipelineState!
    
    private let tileSize: Int = 16
    private var visibleLightIndices: MTLBuffer!
    private var lightCount: MTLBuffer!
    
    init(device: MTLDevice) throws {
        self.device = device
        try setupLightCulling()
    }
    
    private func setupLightCulling() throws {
        let library = device.makeDefaultLibrary()
        let function = library?.makeFunction(name: "light_culling_compute")
        
        tiledLightCullingPipeline = try device.makeComputePipelineState(function: function!)
        
        // 타일당 최대 1024개 조명 인덱스
        visibleLightIndices = device.makeBuffer(
            length: MemoryLayout<UInt32>.stride * 1024 * maxTiles(),
            options: .storageModePrivate
        )
        
        lightCount = device.makeBuffer(
            length: MemoryLayout<UInt32>.stride * maxTiles(),
            options: .storageModePrivate
        )
    }
    
    func cullLights(commandBuffer: MTLCommandBuffer,
                   depthTexture: MTLTexture,
                   lights: [LightData],
                   camera: Camera) {
        
        guard let computeEncoder = commandBuffer.makeComputeCommandEncoder() else {
            return
        }
        
        computeEncoder.setComputePipelineState(tiledLightCullingPipeline)
        
        // 유니폼 데이터 설정
        var uniforms = LightCullingUniforms(
            viewMatrix: camera.viewMatrix,
            projectionMatrix: camera.projectionMatrix,
            screenSize: SIMD2<UInt32>(UInt32(depthTexture.width), UInt32(depthTexture.height)),
            tileSize: UInt32(tileSize),
            lightCount: UInt32(lights.count)
        )
        
        computeEncoder.setBytes(&uniforms, length: MemoryLayout<LightCullingUniforms>.size, index: 0)
        computeEncoder.setTexture(depthTexture, index: 0)
        computeEncoder.setBuffer(visibleLightIndices, offset: 0, index: 1)
        computeEncoder.setBuffer(lightCount, offset: 0, index: 2)
        
        // 스레드 그룹 계산
        let tilesX = (depthTexture.width + tileSize - 1) / tileSize
        let tilesY = (depthTexture.height + tileSize - 1) / tileSize
        
        let threadsPerThreadgroup = MTLSize(width: tileSize, height: tileSize, depth: 1)
        let threadgroupsPerGrid = MTLSize(width: tilesX, height: tilesY, depth: 1)
        
        computeEncoder.dispatchThreadgroups(threadgroupsPerGrid, threadsPerThreadgroup: threadsPerThreadgroup)
        computeEncoder.endEncoding()
    }
    
    private func maxTiles() -> Int {
        return (2048 / tileSize) * (2048 / tileSize)  // 최대 해상도 가정
    }
}
```

### 8.2 조명 최적화 셰이더

```cpp
// LightCulling.metal
#include <metal_stdlib>
using namespace metal;

constant uint TILE_SIZE = 16;
constant uint MAX_LIGHTS_PER_TILE = 1024;

struct LightCullingUniforms {
    float4x4 viewMatrix;
    float4x4 projectionMatrix;
    uint2 screenSize;
    uint tileSize;
    uint lightCount;
};

// 타일 좌표에서 뷰 공간 AABB 계산
float3 screenToView(float2 screenPos, float depth, constant LightCullingUniforms& uniforms) {
    float2 ndc = (screenPos / float2(uniforms.screenSize)) * 2.0 - 1.0;
    float4 viewPos = uniforms.projectionMatrix.inverse * float4(ndc, depth, 1.0);
    return viewPos.xyz / viewPos.w;
}

[[kernel]]
void light_culling_compute(uint2 tileID [[thread_position_in_grid]],
                          constant LightCullingUniforms& uniforms [[buffer(0)]],
                          texture2d<float> depthTexture [[texture(0)]],
                          device uint* visibleLightIndices [[buffer(1)]],
                          device uint* lightCount [[buffer(2)]],
                          constant LightData* lights [[buffer(3)]],
                          threadgroup uint* sharedLightCount [[threadgroup(0)]],
                          threadgroup uint* sharedLightIndices [[threadgroup(1)]],
                          uint threadInGroup [[thread_index_in_threadgroup]]) {
    
    uint tileIndex = tileID.y * ((uniforms.screenSize.x + TILE_SIZE - 1) / TILE_SIZE) + tileID.x;
    
    // 타일 범위 계산
    uint2 tileStart = tileID * TILE_SIZE;
    uint2 tileEnd = min(tileStart + TILE_SIZE, uniforms.screenSize);
    
    // 타일의 깊이 범위 찾기
    float minDepth = 1.0;
    float maxDepth = 0.0;
    
    for (uint x = tileStart.x; x < tileEnd.x; x += 4) {  // 4픽셀씩 건너뛰어 성능 향상
        for (uint y = tileStart.y; y < tileEnd.y; y += 4) {
            float depth = depthTexture.read(uint2(x, y)).r;
            minDepth = min(minDepth, depth);
            maxDepth = max(maxDepth, depth);
        }
    }
    
    // 뷰 공간 AABB 계산
    float3 tileMinView = screenToView(float2(tileStart), minDepth, uniforms);
    float3 tileMaxView = screenToView(float2(tileEnd), maxDepth, uniforms);
    
    // 쓰레드 동기화
    threadgroup_barrier(mem_flags::mem_threadgroup);
    
    if (threadInGroup == 0) {
        *sharedLightCount = 0;
    }
    
    threadgroup_barrier(mem_flags::mem_threadgroup);
    
    // 각 조명에 대해 컬링 테스트
    for (uint lightIndex = threadInGroup; lightIndex < uniforms.lightCount; lightIndex += TILE_SIZE * TILE_SIZE) {
        LightData light = lights[lightIndex];
        
        bool inFrustum = false;
        
        if (light.type == 1) {  // Point light
            // 구-AABB 교차 테스트
            float3 lightPosView = (uniforms.viewMatrix * float4(light.position, 1.0)).xyz;
            
            float3 closest = clamp(lightPosView, tileMinView, tileMaxView);
            float3 distance = lightPosView - closest;
            
            inFrustum = dot(distance, distance) <= (light.range * light.range);
        }
        
        if (inFrustum) {
            uint index = atomic_fetch_add_explicit(sharedLightCount, 1, memory_order_relaxed);
            if (index < MAX_LIGHTS_PER_TILE) {
                sharedLightIndices[index] = lightIndex;
            }
        }
    }
    
    threadgroup_barrier(mem_flags::mem_threadgroup);
    
    // 결과를 글로벌 메모리에 쓰기
    if (threadInGroup == 0) {
        lightCount[tileIndex] = min(*sharedLightCount, MAX_LIGHTS_PER_TILE);
        
        for (uint i = 0; i < lightCount[tileIndex]; i++) {
            visibleLightIndices[tileIndex * MAX_LIGHTS_PER_TILE + i] = sharedLightIndices[i];
        }
    }
}
```

---

## 9. 다음 단계 준비

### 9.1 Day 7 예고

다음 강의에서 다룰 내용:
- Week 1의 모든 개념을 통합한 3D 씬 뷰어 프로젝트
- 완전한 렌더링 파이프라인 구축
- 성능 측정과 최적화
- 사용자 인터페이스 통합

---

## 요약

Day 6에서는 조명과 셰이딩의 핵심 개념들을 학습했습니다:

1. **조명 이론**: BRDF, 렌더링 방정식의 실시간 근사
2. **기본 모델**: Lambert, Phong, Blinn-Phong 구현
3. **PBR**: 물리 기반 렌더링의 이론과 구현
4. **그림자**: Shadow Mapping과 CSM
5. **고급 기법**: IBL, SSAO 등
6. **최적화**: 조명 컬링과 타일드 렌더링

조명 시스템은 3D 그래픽스의 현실감을 결정하는 핵심 요소입니다. 물리적으로 정확한 조명 모델을 이해하고 실시간 성능을 고려한 최적화를 함께 고려하는 것이 중요합니다. 다음 강의에서는 지금까지 학습한 모든 개념을 통합한 완성된 프로젝트를 만들어보겠습니다.