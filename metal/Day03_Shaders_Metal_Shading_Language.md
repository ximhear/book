# Day 3: 셰이더와 Metal 셰이딩 언어(MSL)

## 학습 목표
- Metal Shading Language(MSL)의 기본 문법과 구조 이해
- 버텍스 셰이더와 프래그먼트 셰이더의 역할과 작성법 학습
- 셰이더 파이프라인과 데이터 흐름 이해
- 기본적인 셰이더 프로그래밍 패턴 습득
- 셰이더 컴파일과 디버깅 방법 학습

---

## 1. Metal Shading Language 개요

### 1.1 MSL이란?

Metal Shading Language(MSL)은 Apple이 개발한 GPU 프로그래밍 언어로, C++14를 기반으로 하면서 GPU 프로그래밍에 특화된 기능들을 제공합니다.

**MSL의 특징:**
- **C++14 기반**: 친숙한 C++ 문법 사용
- **GPU 최적화**: 벡터 연산과 행렬 연산에 최적화
- **타입 안전성**: 강력한 타입 시스템으로 런타임 오류 방지
- **Metal 통합**: Metal API와 완벽한 통합
- **성능**: 컴파일 타임 최적화와 하드웨어 특화 최적화

### 1.2 MSL vs 다른 셰이딩 언어 비교

| 특성 | MSL | HLSL | GLSL |
|------|-----|------|------|
| 기반 언어 | C++14 | C | C |
| 벡터 지원 | 우수 | 좋음 | 좋음 |
| 타입 안전성 | 매우 강함 | 강함 | 보통 |
| 플랫폼 | Apple 전용 | Windows/Xbox | 크로스플랫폼 |
| 컴파일 | AOT/JIT | Runtime | Runtime |

### 1.3 셰이더 파이프라인 이해

```
정점 데이터
    ↓
버텍스 셰이더 (Vertex Shader)
    ↓
래스터화 (Rasterization)
    ↓  
프래그먼트 셰이더 (Fragment Shader)
    ↓
프레임버퍼
```

**각 단계의 역할:**
- **버텍스 셰이더**: 정점별 연산 (변환, 조명 계산)
- **래스터화**: 삼각형을 픽셀로 변환
- **프래그먼트 셰이더**: 픽셀별 색상 계산

---

## 2. MSL 기본 문법

### 2.1 데이터 타입과 벡터

```cpp
// 기본 스칼라 타입
int32_t i = 42;
float f = 3.14f;
bool b = true;
uint32_t u = 123u;

// 벡터 타입
float2 vec2 = float2(1.0, 2.0);
float3 vec3 = float3(1.0, 2.0, 3.0);
float4 vec4 = float4(1.0, 2.0, 3.0, 4.0);

// 정수 벡터
int2 ivec2 = int2(1, 2);
uint3 uvec3 = uint3(1u, 2u, 3u);

// 벡터 컴포넌트 접근
float x = vec4.x;  // 또는 vec4[0]
float y = vec4.y;  // 또는 vec4[1]
float2 xy = vec4.xy;
float3 rgb = vec4.rgb;
```

### 2.2 행렬과 벡터 연산

```cpp
// 행렬 타입
float3x3 mat3;
float4x4 mat4;

// 행렬 초기화
float4x4 identity = float4x4(
    1.0, 0.0, 0.0, 0.0,
    0.0, 1.0, 0.0, 0.0,
    0.0, 0.0, 1.0, 0.0,
    0.0, 0.0, 0.0, 1.0
);

// 벡터-행렬 연산
float4 transformed = mat4 * vec4;

// 벡터 연산
float3 a = float3(1.0, 2.0, 3.0);
float3 b = float3(4.0, 5.0, 6.0);

float3 add = a + b;           // 덧셈
float3 mul = a * b;           // 컴포넌트별 곱셈
float dot_product = dot(a, b); // 내적
float3 cross_product = cross(a, b); // 외적
float length = length(a);     // 벡터 길이
float3 normalized = normalize(a); // 정규화
```

### 2.3 함수와 속성

```cpp
// 함수 정의
float distance_to_origin(float3 point) {
    return length(point);
}

// 인라인 함수
inline float square(float x) {
    return x * x;
}

// 셰이더 함수 속성
[[vertex]] 
float4 vertex_main(/* 매개변수 */) {
    // 버텍스 셰이더 코드
}

[[fragment]] 
float4 fragment_main(/* 매개변수 */) {
    // 프래그먼트 셰이더 코드
}
```

### 2.4 구조체와 버퍼

```cpp
// 정점 구조체
struct Vertex {
    float3 position [[attribute(0)]];
    float3 normal   [[attribute(1)]];
    float2 texCoord [[attribute(2)]];
    float4 color    [[attribute(3)]];
};

// 유니폼 구조체
struct Uniforms {
    float4x4 modelMatrix;
    float4x4 viewMatrix;
    float4x4 projectionMatrix;
    float3 lightPosition;
    float3 cameraPosition;
};

// 버텍스 셰이더에서 구조체 사용
[[vertex]]
VertexOut vertex_main(Vertex in [[stage_in]],
                      constant Uniforms& uniforms [[buffer(1)]]) {
    VertexOut out;
    
    // 변환 행렬 계산
    float4x4 mvp = uniforms.projectionMatrix * 
                   uniforms.viewMatrix * 
                   uniforms.modelMatrix;
    
    // 정점 변환
    out.position = mvp * float4(in.position, 1.0);
    out.worldPosition = uniforms.modelMatrix * float4(in.position, 1.0);
    
    return out;
}
```

---

## 3. 버텍스 셰이더 프로그래밍

### 3.1 기본 버텍스 셰이더

```cpp
#include <metal_stdlib>
using namespace metal;

// 버텍스 입력 구조체
struct VertexIn {
    float3 position [[attribute(0)]];
    float4 color    [[attribute(1)]];
    float2 texCoord [[attribute(2)]];
};

// 버텍스 출력 구조체
struct VertexOut {
    float4 position [[position]];  // 클립 공간 위치
    float4 color;                  // 색상 (interpolated)
    float2 texCoord;               // 텍스처 좌표
    float3 worldPosition;          // 월드 공간 위치
    float3 worldNormal;            // 월드 공간 법선
};

// 유니폼 버퍼
struct Uniforms {
    float4x4 modelMatrix;
    float4x4 viewMatrix;
    float4x4 projectionMatrix;
    float4x4 normalMatrix;  // 법선 변환용
    float time;             // 애니메이션용
};

[[vertex]]
VertexOut vertex_main(VertexIn in [[stage_in]],
                      constant Uniforms& uniforms [[buffer(1)]]) {
    VertexOut out;
    
    // MVP 변환
    float4x4 mvp = uniforms.projectionMatrix * 
                   uniforms.viewMatrix * 
                   uniforms.modelMatrix;
    
    // 위치 변환
    float4 worldPos = uniforms.modelMatrix * float4(in.position, 1.0);
    out.position = mvp * float4(in.position, 1.0);
    out.worldPosition = worldPos.xyz;
    
    // 색상과 텍스처 좌표는 그대로 전달
    out.color = in.color;
    out.texCoord = in.texCoord;
    
    return out;
}
```

### 3.2 애니메이션 버텍스 셰이더

```cpp
[[vertex]]
VertexOut animated_vertex_main(VertexIn in [[stage_in]],
                               constant Uniforms& uniforms [[buffer(1)]]) {
    VertexOut out;
    
    // 시간 기반 웨이브 애니메이션
    float wave = sin(uniforms.time * 2.0 + in.position.x * 0.5) * 0.1;
    float3 animatedPosition = in.position;
    animatedPosition.y += wave;
    
    // 변환 적용
    float4x4 mvp = uniforms.projectionMatrix * 
                   uniforms.viewMatrix * 
                   uniforms.modelMatrix;
    
    out.position = mvp * float4(animatedPosition, 1.0);
    out.worldPosition = (uniforms.modelMatrix * float4(animatedPosition, 1.0)).xyz;
    
    // 색상에 애니메이션 효과 적용
    out.color = in.color * (0.8 + 0.2 * sin(uniforms.time));
    out.texCoord = in.texCoord;
    
    return out;
}
```

### 3.3 인스턴싱 버텍스 셰이더

```cpp
// 인스턴스 데이터 구조체
struct InstanceData {
    float4x4 instanceMatrix;
    float4 instanceColor;
};

[[vertex]]
VertexOut instanced_vertex_main(VertexIn in [[stage_in]],
                                constant Uniforms& uniforms [[buffer(1)]],
                                constant InstanceData* instances [[buffer(2)]],
                                uint instanceID [[instance_id]]) {
    VertexOut out;
    
    // 인스턴스별 변환 행렬
    float4x4 instanceMatrix = instances[instanceID].instanceMatrix;
    float4x4 mvp = uniforms.projectionMatrix * 
                   uniforms.viewMatrix * 
                   instanceMatrix;
    
    out.position = mvp * float4(in.position, 1.0);
    out.worldPosition = (instanceMatrix * float4(in.position, 1.0)).xyz;
    
    // 인스턴스별 색상
    out.color = in.color * instances[instanceID].instanceColor;
    out.texCoord = in.texCoord;
    
    return out;
}
```

---

## 4. 프래그먼트 셰이더 프로그래밍

### 4.1 기본 프래그먼트 셰이더

```cpp
[[fragment]]
float4 fragment_main(VertexOut in [[stage_in]],
                     constant Uniforms& uniforms [[buffer(1)]],
                     texture2d<float> colorTexture [[texture(0)]],
                     sampler textureSampler [[sampler(0)]]) {
    
    // 텍스처 샘플링
    float4 textureColor = colorTexture.sample(textureSampler, in.texCoord);
    
    // 최종 색상 계산
    float4 finalColor = in.color * textureColor;
    
    return finalColor;
}
```

### 4.2 기본 조명 프래그먼트 셰이더

```cpp
struct LightData {
    float3 position;
    float3 color;
    float intensity;
    float range;
};

[[fragment]]
float4 lit_fragment_main(VertexOut in [[stage_in]],
                         constant Uniforms& uniforms [[buffer(1)]],
                         constant LightData& light [[buffer(2)]],
                         texture2d<float> diffuseTexture [[texture(0)]],
                         sampler textureSampler [[sampler(0)]]) {
    
    // 텍스처 색상
    float4 albedo = diffuseTexture.sample(textureSampler, in.texCoord);
    
    // 조명 벡터 계산
    float3 lightDirection = normalize(light.position - in.worldPosition);
    float3 normal = normalize(in.worldNormal);
    
    // 램버트 조명 (Lambertian Lighting)
    float lambertian = max(dot(normal, lightDirection), 0.0);
    
    // 거리 감쇠
    float distance = length(light.position - in.worldPosition);
    float attenuation = 1.0 / (1.0 + 0.1 * distance + 0.01 * distance * distance);
    
    // 최종 조명 계산
    float3 diffuse = light.color * light.intensity * lambertian * attenuation;
    float3 ambient = float3(0.1, 0.1, 0.1);  // 환경광
    
    // 최종 색상
    float3 finalColor = (ambient + diffuse) * albedo.rgb;
    
    return float4(finalColor, albedo.a);
}
```

### 4.3 PBR 기반 프래그먼트 셰이더

```cpp
// PBR 재질 파라미터
struct PBRMaterial {
    float3 albedo;
    float metallic;
    float roughness;
    float ao;  // ambient occlusion
};

// Fresnel 계산 (Schlick's approximation)
float3 fresnelSchlick(float cosTheta, float3 F0) {
    return F0 + (1.0 - F0) * pow(1.0 - cosTheta, 5.0);
}

// 법선 분포 함수 (Trowbridge-Reitz GGX)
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

// 기하학적 차단 함수
float geometrySchlickGGX(float NdotV, float roughness) {
    float r = (roughness + 1.0);
    float k = (r * r) / 8.0;
    
    float num = NdotV;
    float denom = NdotV * (1.0 - k) + k;
    
    return num / denom;
}

[[fragment]]
float4 pbr_fragment_main(VertexOut in [[stage_in]],
                         constant Uniforms& uniforms [[buffer(1)]],
                         constant LightData& light [[buffer(2)]],
                         texture2d<float> albedoTexture [[texture(0)]],
                         texture2d<float> metallicTexture [[texture(1)]],
                         texture2d<float> roughnessTexture [[texture(2)]],
                         texture2d<float> normalTexture [[texture(3)]],
                         sampler textureSampler [[sampler(0)]]) {
    
    // 텍스처에서 재질 속성 읽기
    float3 albedo = albedoTexture.sample(textureSampler, in.texCoord).rgb;
    float metallic = metallicTexture.sample(textureSampler, in.texCoord).r;
    float roughness = roughnessTexture.sample(textureSampler, in.texCoord).r;
    
    // 법선 매핑
    float3 normal = normalize(in.worldNormal);
    
    // 조명 벡터들
    float3 lightDir = normalize(light.position - in.worldPosition);
    float3 viewDir = normalize(uniforms.cameraPosition - in.worldPosition);
    float3 halfwayDir = normalize(lightDir + viewDir);
    
    // PBR 계산
    float3 F0 = mix(float3(0.04), albedo, metallic);
    
    // Cook-Torrance BRDF
    float NDF = distributionGGX(normal, halfwayDir, roughness);
    float G = geometrySchlickGGX(max(dot(normal, viewDir), 0.0), roughness) *
              geometrySchlickGGX(max(dot(normal, lightDir), 0.0), roughness);
    float3 F = fresnelSchlick(max(dot(halfwayDir, viewDir), 0.0), F0);
    
    float3 kS = F;
    float3 kD = float3(1.0) - kS;
    kD *= 1.0 - metallic;
    
    float3 numerator = NDF * G * F;
    float denominator = 4.0 * max(dot(normal, viewDir), 0.0) * 
                               max(dot(normal, lightDir), 0.0) + 0.0001;
    float3 specular = numerator / denominator;
    
    // 조명 기여도
    float NdotL = max(dot(normal, lightDir), 0.0);
    float3 Lo = (kD * albedo / M_PI_F + specular) * light.color * NdotL;
    
    // 환경광
    float3 ambient = float3(0.03) * albedo;
    
    float3 color = ambient + Lo;
    
    // HDR 톤매핑
    color = color / (color + float3(1.0));
    
    // 감마 보정
    color = pow(color, float3(1.0/2.2));
    
    return float4(color, 1.0);
}
```

---

## 5. 셰이더 속성과 한정자

### 5.1 버퍼와 텍스처 바인딩

```cpp
// 버퍼 바인딩 속성
[[buffer(0)]]   // 첫 번째 버퍼
[[buffer(1)]]   // 두 번째 버퍼
[[buffer(2)]]   // 세 번째 버퍼

// 텍스처 바인딩 속성
[[texture(0)]]  // 첫 번째 텍스처
[[texture(1)]]  // 두 번째 텍스처

// 샘플러 바인딩 속성
[[sampler(0)]]  // 첫 번째 샘플러
[[sampler(1)]]  // 두 번째 샘플러

// 사용 예
[[fragment]]
float4 multi_texture_fragment(VertexOut in [[stage_in]],
                              constant Uniforms& uniforms [[buffer(1)]],
                              texture2d<float> diffuse [[texture(0)]],
                              texture2d<float> normal [[texture(1)]],
                              texture2d<float> specular [[texture(2)]],
                              sampler linearSampler [[sampler(0)]],
                              sampler nearestSampler [[sampler(1)]]) {
    // 셰이더 구현...
}
```

### 5.2 정점 속성

```cpp
struct VertexInput {
    float3 position  [[attribute(0)]];  // 위치
    float3 normal    [[attribute(1)]];  // 법선
    float2 texCoord  [[attribute(2)]];  // 텍스처 좌표
    float4 color     [[attribute(3)]];  // 정점 색상
    float3 tangent   [[attribute(4)]];  // 접선 벡터
    float3 bitangent [[attribute(5)]];  // 이접선 벡터
};
```

### 5.3 내장 변수와 함수

```cpp
// 내장 변수들
[[vertex]]
VertexOut vertex_main(VertexIn in [[stage_in]],
                      uint vertexID [[vertex_id]],          // 정점 ID
                      uint instanceID [[instance_id]]) {    // 인스턴스 ID
    // ...
}

[[fragment]]
float4 fragment_main(VertexOut in [[stage_in]],
                     float2 pointCoord [[point_coord]],     // 포인트 좌표
                     bool frontFacing [[front_facing]]) {   // 전면/후면
    // ...
}

// 유용한 내장 함수들
float4 result;

// 수학 함수
result.x = sin(angle);
result.y = cos(angle);
result.z = sqrt(value);
result.w = pow(base, exponent);

// 벡터 함수
float len = length(vector);
float3 norm = normalize(vector);
float dotProd = dot(vec1, vec2);
float3 crossProd = cross(vec1, vec2);

// 텍스처 함수
float4 texColor = texture.sample(sampler, coords);
float4 texColorLOD = texture.sample(sampler, coords, level(lod));
```

---

## 6. 고급 셰이더 기법

### 6.1 조건문과 분기

```cpp
[[fragment]]
float4 conditional_fragment(VertexOut in [[stage_in]],
                            constant Uniforms& uniforms [[buffer(1)]]) {
    float4 color;
    
    // 정적 분기 (컴파일 타임에 결정)
    if (ENABLE_LIGHTING) {  // 전처리기 상수
        color = calculateLighting(in);
    } else {
        color = in.color;
    }
    
    // 동적 분기 (런타임에 결정)
    if (uniforms.time > 5.0) {
        color.rgb *= 0.5;  // 어둡게
    }
    
    // 조건부 할당 (삼항 연산자)
    color.a = (in.worldPosition.y > 0.0) ? 1.0 : 0.5;
    
    return color;
}
```

### 6.2 반복문과 언롤링

```cpp
[[fragment]]
float4 loop_fragment(VertexOut in [[stage_in]],
                     constant LightData* lights [[buffer(2)]],
                     constant int& lightCount [[buffer(3)]]) {
    float3 finalColor = float3(0.0);
    
    // 정적 반복문 (컴파일러가 언롤링)
    for (int i = 0; i < MAX_LIGHTS; i++) {
        if (i >= lightCount) break;  // 조기 종료
        
        float3 lightContrib = calculateLightContribution(in, lights[i]);
        finalColor += lightContrib;
    }
    
    return float4(finalColor, 1.0);
}

// 언롤링 힌트 사용
[[fragment]]
float4 unrolled_fragment(VertexOut in [[stage_in]]) {
    float3 result = float3(0.0);
    
    // 컴파일러에게 언롤링 힌트 제공
    [[unroll]]
    for (int i = 0; i < 4; i++) {
        result += calculateSomething(i);
    }
    
    return float4(result, 1.0);
}
```

### 6.3 프로시저럴 텍스처링

```cpp
// 노이즈 함수
float random(float2 st) {
    return fract(sin(dot(st.xy, float2(12.9898, 78.233))) * 43758.5453123);
}

float noise(float2 st) {
    float2 i = floor(st);
    float2 f = fract(st);
    
    // 네 코너의 랜덤 값
    float a = random(i);
    float b = random(i + float2(1.0, 0.0));
    float c = random(i + float2(0.0, 1.0));
    float d = random(i + float2(1.0, 1.0));
    
    // 스무스한 보간
    float2 u = f * f * (3.0 - 2.0 * f);
    
    return mix(a, b, u.x) + 
           (c - a) * u.y * (1.0 - u.x) + 
           (d - b) * u.x * u.y;
}

[[fragment]]
float4 procedural_fragment(VertexOut in [[stage_in]],
                           constant Uniforms& uniforms [[buffer(1)]]) {
    float2 st = in.texCoord * 8.0;  // 스케일링
    
    // 다중 옥타브 노이즈 (fractal noise)
    float n = 0.0;
    float amplitude = 0.5;
    for (int i = 0; i < 4; i++) {
        n += noise(st) * amplitude;
        st *= 2.0;
        amplitude *= 0.5;
    }
    
    // 시간 기반 애니메이션
    n += sin(uniforms.time) * 0.1;
    
    // 색상 매핑
    float3 color1 = float3(0.1, 0.2, 0.8);  // 파란색
    float3 color2 = float3(0.8, 0.4, 0.1);  // 주황색
    float3 finalColor = mix(color1, color2, n);
    
    return float4(finalColor, 1.0);
}
```

---

## 7. 셰이더 최적화 기법

### 7.1 벡터화와 SIMD 활용

```cpp
// 비효율적인 코드
[[fragment]]
float4 inefficient_fragment(VertexOut in [[stage_in]]) {
    float r = calculateR(in);
    float g = calculateG(in);
    float b = calculateB(in);
    float a = calculateA(in);
    
    return float4(r, g, b, a);
}

// 효율적인 코드 (벡터화)
[[fragment]]
float4 efficient_fragment(VertexOut in [[stage_in]]) {
    float4 color = calculateColor(in);  // 한 번에 4개 성분 계산
    return color;
}

// SIMD 활용 예제
[[fragment]]
float4 simd_optimized_fragment(VertexOut in [[stage_in]],
                               constant float4* colors [[buffer(1)]]) {
    // 4개의 색상을 동시에 처리
    float4 result = float4(0.0);
    
    // 벡터 연산 활용
    float4 weights = float4(0.25, 0.25, 0.25, 0.25);
    for (int i = 0; i < 4; i++) {
        result += colors[i] * weights[i];
    }
    
    return result;
}
```

### 7.2 텍스처 접근 최적화

```cpp
[[fragment]]
float4 texture_optimized_fragment(VertexOut in [[stage_in]],
                                  texture2d<float> mainTexture [[texture(0)]],
                                  sampler texSampler [[sampler(0)]]) {
    float2 uv = in.texCoord;
    
    // 좋은 예: 연속적인 텍스처 접근
    float4 color = mainTexture.sample(texSampler, uv);
    
    // 나쁜 예: 랜덤한 텍스처 접근
    // float4 randomColor = mainTexture.sample(texSampler, 
    //                                         float2(random(uv), random(uv.yx)));
    
    // 좋은 예: 밉맵 레벨 명시
    float lod = calculateLOD(in.worldPosition);
    float4 detailColor = mainTexture.sample(texSampler, uv * 4.0, level(lod));
    
    return mix(color, detailColor, 0.5);
}
```

### 7.3 조건부 실행 최적화

```cpp
[[fragment]]
float4 branch_optimized_fragment(VertexOut in [[stage_in]],
                                 constant Uniforms& uniforms [[buffer(1)]]) {
    float4 color = in.color;
    
    // 좋은 예: 균등한 분기 (coherent branching)
    if (in.texCoord.x > 0.5) {
        color.rgb *= 1.2;  // 대부분의 프래그먼트가 같은 경로
    } else {
        color.rgb *= 0.8;
    }
    
    // 나쁜 예: 발산하는 분기 (divergent branching)
    // if (random(in.texCoord) > 0.5) {  // 각 프래그먼트마다 다른 경로
    //     // 복잡한 계산...
    // }
    
    // 조건부 실행 대신 블렌딩 사용
    float factor = step(0.5, in.texCoord.x);  // 0.0 또는 1.0
    color.rgb = mix(color.rgb * 0.8, color.rgb * 1.2, factor);
    
    return color;
}
```

---

## 8. 셰이더 디버깅과 프로파일링

### 8.1 시각적 디버깅 기법

```cpp
// 디버그 모드 플래그
#define DEBUG_MODE_NONE      0
#define DEBUG_MODE_NORMALS   1
#define DEBUG_MODE_TEXCOORDS 2
#define DEBUG_MODE_DEPTH     3

[[fragment]]
float4 debug_fragment(VertexOut in [[stage_in]],
                      constant Uniforms& uniforms [[buffer(1)]],
                      constant int& debugMode [[buffer(2)]]) {
    
    switch (debugMode) {
        case DEBUG_MODE_NORMALS:
            // 법선을 색상으로 시각화
            return float4(in.worldNormal * 0.5 + 0.5, 1.0);
            
        case DEBUG_MODE_TEXCOORDS:
            // 텍스처 좌표를 색상으로 시각화
            return float4(in.texCoord, 0.0, 1.0);
            
        case DEBUG_MODE_DEPTH:
            // 깊이를 그레이스케일로 시각화
            float depth = in.position.z / in.position.w;
            return float4(depth, depth, depth, 1.0);
            
        default:
            // 일반 렌더링
            return calculateNormalColor(in, uniforms);
    }
}
```

### 8.2 성능 측정과 최적화

```cpp
// 성능 카운터 (시뮬레이션)
struct PerformanceCounters {
    uint textureReads;
    uint mathOperations;
    uint branchTaken;
};

[[fragment]]
float4 profiled_fragment(VertexOut in [[stage_in]],
                         constant Uniforms& uniforms [[buffer(1)]],
                         device PerformanceCounters& counters [[buffer(2)]]) {
    
    // 텍스처 읽기 카운트
    atomic_fetch_add_explicit(&counters.textureReads, 1, memory_order_relaxed);
    
    float4 color = in.color;
    
    // 수학 연산 카운트
    atomic_fetch_add_explicit(&counters.mathOperations, 3, memory_order_relaxed);
    color.rgb = pow(color.rgb, float3(2.2));  // 3개의 pow 연산
    
    // 분기 카운트
    if (color.r > 0.5) {
        atomic_fetch_add_explicit(&counters.branchTaken, 1, memory_order_relaxed);
        color.g *= 1.2;
    }
    
    return color;
}
```

---

## 9. 실습 프로젝트

### 9.1 기본 셰이더 세트 구현

다음 셰이더들을 구현해보겠습니다:

#### A. 단색 셰이더

```cpp
// Solid.metal
#include <metal_stdlib>
using namespace metal;

struct VertexIn {
    float3 position [[attribute(0)]];
};

struct VertexOut {
    float4 position [[position]];
};

struct Uniforms {
    float4x4 mvpMatrix;
    float4 color;
};

[[vertex]]
VertexOut solid_vertex_main(VertexIn in [[stage_in]],
                            constant Uniforms& uniforms [[buffer(1)]]) {
    VertexOut out;
    out.position = uniforms.mvpMatrix * float4(in.position, 1.0);
    return out;
}

[[fragment]]
float4 solid_fragment_main(VertexOut in [[stage_in]],
                           constant Uniforms& uniforms [[buffer(1)]]) {
    return uniforms.color;
}
```

#### B. 텍스처 셰이더

```cpp
// Textured.metal
#include <metal_stdlib>
using namespace metal;

struct VertexIn {
    float3 position [[attribute(0)]];
    float2 texCoord [[attribute(1)]];
};

struct VertexOut {
    float4 position [[position]];
    float2 texCoord;
};

struct Uniforms {
    float4x4 mvpMatrix;
    float4 tintColor;
};

[[vertex]]
VertexOut textured_vertex_main(VertexIn in [[stage_in]],
                               constant Uniforms& uniforms [[buffer(1)]]) {
    VertexOut out;
    out.position = uniforms.mvpMatrix * float4(in.position, 1.0);
    out.texCoord = in.texCoord;
    return out;
}

[[fragment]]
float4 textured_fragment_main(VertexOut in [[stage_in]],
                              constant Uniforms& uniforms [[buffer(1)]],
                              texture2d<float> colorTexture [[texture(0)]],
                              sampler textureSampler [[sampler(0)]]) {
    float4 textureColor = colorTexture.sample(textureSampler, in.texCoord);
    return textureColor * uniforms.tintColor;
}
```

#### C. 기본 조명 셰이더

```cpp
// BasicLighting.metal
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
    float3 cameraPosition;
};

[[vertex]]
VertexOut lit_vertex_main(VertexIn in [[stage_in]],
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
float4 lit_fragment_main(VertexOut in [[stage_in]],
                         constant Uniforms& uniforms [[buffer(1)]],
                         texture2d<float> diffuseTexture [[texture(0)]],
                         sampler textureSampler [[sampler(0)]]) {
    
    // 재질 속성
    float3 albedo = diffuseTexture.sample(textureSampler, in.texCoord).rgb;
    
    // 조명 벡터들
    float3 lightDir = normalize(uniforms.lightPosition - in.worldPosition);
    float3 viewDir = normalize(uniforms.cameraPosition - in.worldPosition);
    float3 normal = normalize(in.worldNormal);
    
    // 확산 반사 (Lambertian)
    float lambertian = max(dot(normal, lightDir), 0.0);
    
    // 정반사 (Blinn-Phong)
    float3 halfDir = normalize(lightDir + viewDir);
    float specAngle = max(dot(halfDir, normal), 0.0);
    float specular = pow(specAngle, 32.0);  // 32 = 광택도
    
    // 최종 색상 계산
    float3 ambient = albedo * 0.1;
    float3 diffuse = albedo * uniforms.lightColor * lambertian;
    float3 spec = uniforms.lightColor * specular * 0.3;
    
    return float4(ambient + diffuse + spec, 1.0);
}
```

### 9.2 애니메이션 셰이더

```cpp
// Animated.metal
#include <metal_stdlib>
using namespace metal;

struct VertexIn {
    float3 position [[attribute(0)]];
    float3 normal   [[attribute(1)]];
    float4 color    [[attribute(2)]];
};

struct VertexOut {
    float4 position [[position]];
    float3 worldNormal;
    float4 color;
};

struct Uniforms {
    float4x4 mvpMatrix;
    float4x4 normalMatrix;
    float time;
    float amplitude;
    float frequency;
};

[[vertex]]
VertexOut animated_vertex_main(VertexIn in [[stage_in]],
                               constant Uniforms& uniforms [[buffer(1)]]) {
    VertexOut out;
    
    // 사인파 기반 변형
    float wave = sin(uniforms.time * uniforms.frequency + in.position.x * 2.0) * uniforms.amplitude;
    
    float3 animatedPosition = in.position;
    animatedPosition.y += wave;
    
    out.position = uniforms.mvpMatrix * float4(animatedPosition, 1.0);
    out.worldNormal = normalize((uniforms.normalMatrix * float4(in.normal, 0.0)).xyz);
    
    // 파동에 따른 색상 변화
    float colorWave = (sin(uniforms.time * 2.0) + 1.0) * 0.5;
    out.color = mix(in.color, float4(1.0, 0.5, 0.2, 1.0), colorWave * 0.3);
    
    return out;
}

[[fragment]]
float4 animated_fragment_main(VertexOut in [[stage_in]]) {
    return in.color;
}
```

---

## 10. 최적화와 베스트 프랙티스

### 10.1 성능 최적화 가이드

**1. 벡터 연산 활용**
```cpp
// 좋음: 벡터 연산 사용
float4 result = inputA * inputB + inputC;

// 나쁨: 스칼라 연산
float result_x = inputA.x * inputB.x + inputC.x;
float result_y = inputA.y * inputB.y + inputC.y;
float result_z = inputA.z * inputB.z + inputC.z;
float result_w = inputA.w * inputB.w + inputC.w;
```

**2. 조건부 실행 최소화**
```cpp
// 좋음: 수학적 블렌딩
float factor = step(0.5, input);
float3 result = mix(colorA, colorB, factor);

// 나쁨: 조건문
float3 result;
if (input > 0.5) {
    result = colorB;
} else {
    result = colorA;
}
```

**3. 텍스처 접근 최적화**
```cpp
// 좋음: 연속적인 텍스처 좌표
float4 color = texture.sample(sampler, uv);

// 나쁨: 불연속적인 텍스처 좌표
float4 color = texture.sample(sampler, floor(uv * 64.0) / 64.0);
```

### 10.2 메모리 사용 최적화

```cpp
// 메모리 효율적인 구조체 설계
struct OptimizedVertex {
    packed_float3 position;  // 12바이트 대신 12바이트 (패킹됨)
    packed_float3 normal;    // 12바이트 대신 12바이트 (패킹됨)
    half2 texCoord;          // 8바이트 대신 4바이트 (half precision)
    // 총 28바이트
};

// vs 비효율적인 구조체
struct IneffientVertex {
    float3 position;  // 16바이트 (패딩 포함)
    float3 normal;    // 16바이트 (패딩 포함)
    float2 texCoord;  // 8바이트
    // 총 40바이트
};
```

### 10.3 디버깅 팁

**1. 시각적 디버깅**
```cpp
// 법선 시각화
return float4(normalize(normal) * 0.5 + 0.5, 1.0);

// 텍스처 좌표 시각화
return float4(texCoord, 0.0, 1.0);

// 깊이 시각화
float depth = (position.z / position.w + 1.0) * 0.5;
return float4(depth, depth, depth, 1.0);
```

**2. 단계별 확인**
```cpp
// 각 단계별로 중간 결과 확인
float3 diffuse = calculateDiffuse();
if (DEBUG_DIFFUSE) return float4(diffuse, 1.0);

float3 specular = calculateSpecular();
if (DEBUG_SPECULAR) return float4(specular, 1.0);

float3 final = diffuse + specular;
return float4(final, 1.0);
```

---

## 11. 과제와 연습문제

### 과제 1: 그라디언트 셰이더 (난이도: 초급)

다음 요구사항을 만족하는 그라디언트 셰이더를 구현하세요:
- 두 색상 간의 선형 보간
- 그라디언트 방향을 유니폼으로 조절 가능
- 애니메이션으로 색상이 변화

### 과제 2: 물결 효과 셰이더 (난이도: 중급)

다음 기능을 포함한 물결 효과 셰이더를 구현하세요:
- 사인파 기반의 정점 변형
- 시간에 따른 애니메이션
- 물결의 진폭과 주파수 조절 가능
- 법선 재계산으로 올바른 조명

### 과제 3: 트윈클 효과 셰이더 (난이도: 고급)

다음을 구현하세요:
- 별이 반짝이는 효과
- 노이즈 함수를 이용한 랜덤성
- 시간에 따른 반짝임 패턴
- 거리에 따른 강도 변화

---

## 12. 다음 단계 준비

### 12.1 Day 4 예고

다음 강의에서 다룰 내용:
- 렌더 파이프라인 상태 객체 (PSO) 생성
- 렌더 패스 디스크립터 구성
- 블렌딩과 깊이 테스트 설정
- 멀티플 렌더 타겟

### 12.2 추가 학습 자료

**권장 도서:**
- "Real-Time Rendering" 4판 - GPU 그래픽스 파이프라인
- "GPU Gems" 시리즈 - 고급 셰이더 기법
- "Physically Based Rendering" - PBR 이론

**온라인 리소스:**
- Apple Metal Documentation
- Metal by Example
- Learn Metal Tutorial Series

**실습 도구:**
- Metal Shader Converter
- GPU Frame Debugger in Xcode
- Metal System Trace

---

## 요약

Day 3에서는 Metal Shading Language(MSL)의 기초부터 고급 기법까지 학습했습니다:

1. **MSL 기초**: C++14 기반 문법과 GPU 특화 기능
2. **버텍스 셰이더**: 정점 변환과 애니메이션 구현
3. **프래그먼트 셰이더**: 색상 계산과 조명 모델
4. **고급 기법**: PBR, 프로시저럴 텍스처링, 최적화
5. **디버깅**: 시각적 디버깅과 성능 분석
6. **실습**: 다양한 셰이더 구현

다음 강의에서는 이러한 셰이더들을 실제로 사용하는 렌더 파이프라인 설정에 대해 학습하겠습니다.

MSL은 Metal의 핵심이므로, 충분한 연습을 통해 숙달하시기 바랍니다. 셰이더 프로그래밍은 창의성과 수학적 사고가 결합된 예술이니, 다양한 시각 효과를 실험해보세요!