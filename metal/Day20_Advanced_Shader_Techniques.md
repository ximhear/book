# Day 20: Advanced Shader Techniques in Metal

## Learning Objectives

By the end of this lesson, you will:
- Master complex shader programming patterns and architectures
- Implement dynamic shader generation and compilation systems
- Build sophisticated shader variant management systems
- Optimize shader compilation workflows for production applications
- Create advanced procedural generation techniques using compute shaders
- Explore cutting-edge MSL features and GPU programming techniques
- Design maintainable and scalable shader code architectures

## Introduction: The Art and Science of Advanced Shading

Advanced shader programming in Metal transcends basic rendering to become a sophisticated discipline combining mathematical precision, artistic vision, and engineering excellence. This lesson explores professional-level shader techniques that push the boundaries of real-time graphics while maintaining the performance and maintainability required for production applications.

Modern graphics applications often require hundreds or thousands of shader variants, complex material systems, and sophisticated procedural generation. Managing this complexity while delivering optimal performance across diverse Apple devices demands advanced architectural approaches and deep understanding of GPU behavior.

## Complex Shader Programming Patterns

### Shader Architecture Framework

```swift
import Metal
import MetalKit

class AdvancedShaderFramework {
    let device: MTLDevice
    private var shaderCache: ShaderCache
    private var variantManager: ShaderVariantManager
    private var proceduralGenerators: [ProceduralGenerator] = []
    
    struct ShaderModule {
        let identifier: String
        let source: String
        let dependencies: [String]
        let parameters: [ShaderParameter]
        let variants: [ShaderVariant]
    }
    
    struct ShaderParameter {
        let name: String
        let type: ParameterType
        let defaultValue: Any
        let range: ParameterRange?
        
        enum ParameterType {
            case bool
            case int(range: ClosedRange<Int>)
            case float(range: ClosedRange<Float>)
            case float2, float3, float4
            case matrix4x4
            case texture2D
            case textureCube
            case buffer
        }
        
        struct ParameterRange {
            let min: Any
            let max: Any
            let step: Any?
        }
    }
    
    struct ShaderVariant {
        let name: String
        let defines: [String: Any]
        let optimizationLevel: OptimizationLevel
        let targetDevices: [DeviceFamily]
        
        enum OptimizationLevel {
            case debug
            case release
            case size
            case speed
        }
        
        enum DeviceFamily {
            case iPhone
            case iPad
            case macOS
            case appleTV
        }
    }
    
    init(device: MTLDevice) {
        self.device = device
        self.shaderCache = ShaderCache(device: device)
        self.variantManager = ShaderVariantManager(device: device)
        
        setupShaderModules()
        setupProceduralGenerators()
    }
    
    private func setupShaderModules() {
        // Register common shader modules
        registerShaderModule(createLightingModule())
        registerShaderModule(createMaterialModule())
        registerShaderModule(createShadowModule())
        registerShaderModule(createPostProcessingModule())
        registerShaderModule(createProceduralModule())
    }
    
    private func createLightingModule() -> ShaderModule {
        let lightingSource = """
        #include <metal_stdlib>
        using namespace metal;
        
        // Advanced lighting functions
        struct LightingResult {
            float3 diffuse;
            float3 specular;
            float3 ambient;
            float shadow;
        };
        
        float3 fresnelSchlick(float cosTheta, float3 F0) {
            return F0 + (1.0 - F0) * pow(clamp(1.0 - cosTheta, 0.0, 1.0), 5.0);
        }
        
        float3 fresnelSchlickRoughness(float cosTheta, float3 F0, float roughness) {
            return F0 + (max(float3(1.0 - roughness), F0) - F0) * pow(clamp(1.0 - cosTheta, 0.0, 1.0), 5.0);
        }
        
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
        
        LightingResult calculatePBRLighting(
            float3 albedo,
            float metallic,
            float roughness,
            float3 normal,
            float3 viewDir,
            float3 lightDir,
            float3 lightColor,
            float attenuation
        ) {
            float3 halfwayDir = normalize(lightDir + viewDir);
            
            float3 F0 = float3(0.04);
            F0 = mix(F0, albedo, metallic);
            
            float NDF = distributionGGX(normal, halfwayDir, roughness);
            float G = geometrySmith(normal, viewDir, lightDir, roughness);
            float3 F = fresnelSchlick(max(dot(halfwayDir, viewDir), 0.0), F0);
            
            float3 kS = F;
            float3 kD = float3(1.0) - kS;
            kD *= 1.0 - metallic;
            
            float3 numerator = NDF * G * F;
            float denominator = 4.0 * max(dot(normal, viewDir), 0.0) * max(dot(normal, lightDir), 0.0) + 0.0001;
            float3 specular = numerator / denominator;
            
            float NdotL = max(dot(normal, lightDir), 0.0);
            float3 radiance = lightColor * attenuation;
            
            LightingResult result;
            result.diffuse = (kD * albedo / M_PI_F) * radiance * NdotL;
            result.specular = specular * radiance * NdotL;
            result.ambient = albedo * 0.03;
            result.shadow = 1.0;
            
            return result;
        }
        """
        
        let parameters = [
            ShaderParameter(name: "lightCount", type: .int(range: 1...16), defaultValue: 4, range: nil),
            ShaderParameter(name: "shadowMapSize", type: .int(range: 512...4096), defaultValue: 2048, range: nil),
            ShaderParameter(name: "enablePCF", type: .bool, defaultValue: true, range: nil)
        ]
        
        let variants = [
            ShaderVariant(name: "mobile", defines: ["MOBILE_OPTIMIZED": 1], optimizationLevel: .speed, targetDevices: [.iPhone]),
            ShaderVariant(name: "desktop", defines: ["HIGH_QUALITY": 1], optimizationLevel: .release, targetDevices: [.macOS])
        ]
        
        return ShaderModule(
            identifier: "lighting",
            source: lightingSource,
            dependencies: [],
            parameters: parameters,
            variants: variants
        )
    }
    
    private func createMaterialModule() -> ShaderModule {
        let materialSource = """
        struct Material {
            float3 albedo;
            float metallic;
            float roughness;
            float3 normal;
            float3 emission;
            float ao;
            float alpha;
        };
        
        struct MaterialTextures {
            texture2d<float> albedoTexture;
            texture2d<float> normalTexture;
            texture2d<float> roughnessMetallicTexture;
            texture2d<float> emissionTexture;
            texture2d<float> aoTexture;
            sampler textureSampler;
        };
        
        float3 sampleNormalMap(texture2d<float> normalMap, sampler s, float2 uv) {
            float3 normal = normalMap.sample(s, uv).rgb;
            normal = normal * 2.0 - 1.0;
            return normalize(normal);
        }
        
        float3 calculateTangentSpaceNormal(float3 normalMap, float3 worldNormal, float3 worldTangent) {
            float3 N = normalize(worldNormal);
            float3 T = normalize(worldTangent - dot(worldTangent, N) * N);
            float3 B = cross(N, T);
            
            float3x3 TBN = float3x3(T, B, N);
            return normalize(TBN * normalMap);
        }
        
        Material sampleMaterial(MaterialTextures textures, float2 uv, float3 worldNormal, float3 worldTangent) {
            Material material;
            
            material.albedo = textures.albedoTexture.sample(textures.textureSampler, uv).rgb;
            
            float3 normalMap = sampleNormalMap(textures.normalTexture, textures.textureSampler, uv);
            material.normal = calculateTangentSpaceNormal(normalMap, worldNormal, worldTangent);
            
            float4 roughnessMetallic = textures.roughnessMetallicTexture.sample(textures.textureSampler, uv);
            material.roughness = roughnessMetallic.g;
            material.metallic = roughnessMetallic.b;
            
            material.emission = textures.emissionTexture.sample(textures.textureSampler, uv).rgb;
            material.ao = textures.aoTexture.sample(textures.textureSampler, uv).r;
            material.alpha = 1.0;
            
            return material;
        }
        
        // Procedural material functions
        float3 proceduralCheckerboard(float2 uv, float scale) {
            float2 c = floor(uv * scale);
            float checker = mod(c.x + c.y, 2.0);
            return checker * float3(0.8) + (1.0 - checker) * float3(0.2);
        }
        
        float3 proceduralMarble(float2 uv, float scale, float time) {
            float2 pos = uv * scale;
            float noise = sin(pos.x + sin(pos.y + time)) * 0.5 + 0.5;
            noise += sin(pos.x * 2.0 + sin(pos.y * 2.0 + time * 1.5)) * 0.25;
            return mix(float3(0.9, 0.9, 0.8), float3(0.4, 0.3, 0.3), noise);
        }
        """
        
        return ShaderModule(
            identifier: "material",
            source: materialSource,
            dependencies: [],
            parameters: [],
            variants: []
        )
    }
    
    private func createShadowModule() -> ShaderModule {
        let shadowSource = """
        float sampleShadowMap(texture2d<float> shadowMap, sampler shadowSampler, float3 shadowCoord) {
            if (shadowCoord.z > 1.0 || any(shadowCoord.xy < 0.0) || any(shadowCoord.xy > 1.0)) {
                return 1.0;
            }
            
            float closestDepth = shadowMap.sample(shadowSampler, shadowCoord.xy).r;
            float currentDepth = shadowCoord.z;
            
            return currentDepth > closestDepth + 0.005 ? 0.0 : 1.0;
        }
        
        float sampleShadowMapPCF(texture2d<float> shadowMap, sampler shadowSampler, float3 shadowCoord, float2 texelSize) {
            if (shadowCoord.z > 1.0 || any(shadowCoord.xy < 0.0) || any(shadowCoord.xy > 1.0)) {
                return 1.0;
            }
            
            float shadow = 0.0;
            float currentDepth = shadowCoord.z;
            
            for (int x = -1; x <= 1; ++x) {
                for (int y = -1; y <= 1; ++y) {
                    float2 offset = float2(x, y) * texelSize;
                    float closestDepth = shadowMap.sample(shadowSampler, shadowCoord.xy + offset).r;
                    shadow += currentDepth > closestDepth + 0.005 ? 0.0 : 1.0;
                }
            }
            
            return shadow / 9.0;
        }
        
        // Variance Shadow Mapping
        float2 computeMoments(float depth) {
            float2 moments;
            moments.x = depth;
            moments.y = depth * depth;
            return moments;
        }
        
        float varianceShadowMap(texture2d<float> shadowMap, sampler shadowSampler, float3 shadowCoord) {
            float2 moments = shadowMap.sample(shadowSampler, shadowCoord.xy).rg;
            float depth = shadowCoord.z;
            
            if (depth <= moments.x) {
                return 1.0;
            }
            
            float variance = moments.y - moments.x * moments.x;
            variance = max(variance, 0.00002);
            
            float d = depth - moments.x;
            return variance / (variance + d * d);
        }
        
        // Cascaded Shadow Maps
        int selectCascade(float viewSpaceDepth, constant float* cascadeDistances, int cascadeCount) {
            for (int i = 0; i < cascadeCount; ++i) {
                if (viewSpaceDepth < cascadeDistances[i]) {
                    return i;
                }
            }
            return cascadeCount - 1;
        }
        """
        
        return ShaderModule(
            identifier: "shadow",
            source: shadowSource,
            dependencies: [],
            parameters: [],
            variants: []
        )
    }
    
    private func createPostProcessingModule() -> ShaderModule {
        let postProcessSource = """
        // Tone mapping operators
        float3 reinhardToneMapping(float3 color) {
            return color / (1.0 + color);
        }
        
        float3 acesToneMapping(float3 color) {
            const float a = 2.51;
            const float b = 0.03;
            const float c = 2.43;
            const float d = 0.59;
            const float e = 0.14;
            
            return clamp((color * (a * color + b)) / (color * (c * color + d) + e), 0.0, 1.0);
        }
        
        float3 uncharted2ToneMapping(float3 color) {
            const float A = 0.15;
            const float B = 0.50;
            const float C = 0.10;
            const float D = 0.20;
            const float E = 0.02;
            const float F = 0.30;
            
            return ((color * (A * color + C * B) + D * E) / (color * (A * color + B) + D * F)) - E / F;
        }
        
        // Color grading
        float3 colorGrade(float3 color, float exposure, float contrast, float3 colorFilter) {
            // Exposure
            color *= pow(2.0, exposure);
            
            // Contrast
            color = (color - 0.5) * contrast + 0.5;
            
            // Color filter
            color *= colorFilter;
            
            return color;
        }
        
        // Bloom
        float3 downsample4x(texture2d<float> tex, sampler s, float2 uv, float2 texelSize) {
            float3 color = tex.sample(s, uv).rgb * 4.0;
            color += tex.sample(s, uv + float2(texelSize.x, 0)).rgb * 2.0;
            color += tex.sample(s, uv + float2(-texelSize.x, 0)).rgb * 2.0;
            color += tex.sample(s, uv + float2(0, texelSize.y)).rgb * 2.0;
            color += tex.sample(s, uv + float2(0, -texelSize.y)).rgb * 2.0;
            color += tex.sample(s, uv + texelSize).rgb;
            color += tex.sample(s, uv + float2(texelSize.x, -texelSize.y)).rgb;
            color += tex.sample(s, uv + float2(-texelSize.x, texelSize.y)).rgb;
            color += tex.sample(s, uv - texelSize).rgb;
            
            return color / 16.0;
        }
        
        float3 upsample(texture2d<float> tex, sampler s, float2 uv, float2 texelSize) {
            float3 color = tex.sample(s, uv + float2(-texelSize.x, texelSize.y)).rgb;
            color += tex.sample(s, uv + float2(0, texelSize.y)).rgb * 2.0;
            color += tex.sample(s, uv + float2(texelSize.x, texelSize.y)).rgb;
            color += tex.sample(s, uv + float2(-texelSize.x, 0)).rgb * 2.0;
            color += tex.sample(s, uv).rgb * 4.0;
            color += tex.sample(s, uv + float2(texelSize.x, 0)).rgb * 2.0;
            color += tex.sample(s, uv + float2(-texelSize.x, -texelSize.y)).rgb;
            color += tex.sample(s, uv + float2(0, -texelSize.y)).rgb * 2.0;
            color += tex.sample(s, uv + float2(texelSize.x, -texelSize.y)).rgb;
            
            return color / 16.0;
        }
        
        // Screen Space Ambient Occlusion (SSAO)
        float calculateSSAO(texture2d<float> depthTexture,
                          texture2d<float> normalTexture,
                          sampler s,
                          float2 uv,
                          float4x4 projection,
                          constant float3* samples,
                          int sampleCount,
                          float radius,
                          float bias) {
            
            float depth = depthTexture.sample(s, uv).r;
            float3 normal = normalTexture.sample(s, uv).rgb * 2.0 - 1.0;
            
            // Reconstruct position from depth
            float4 clipPos = float4(uv * 2.0 - 1.0, depth, 1.0);
            clipPos.y = -clipPos.y;
            
            float occlusion = 0.0;
            
            for (int i = 0; i < sampleCount; ++i) {
                float3 samplePos = samples[i];
                // Transform sample to view space and add to fragment position
                // ... SSAO implementation continues
            }
            
            return occlusion;
        }
        """
        
        return ShaderModule(
            identifier: "postprocessing",
            source: postProcessSource,
            dependencies: [],
            parameters: [],
            variants: []
        )
    }
    
    private func createProceduralModule() -> ShaderModule {
        let proceduralSource = """
        // Advanced noise functions
        float hash(float n) {
            return fract(sin(n) * 43758.5453123);
        }
        
        float noise(float2 p) {
            float2 i = floor(p);
            float2 f = fract(p);
            
            float a = hash(i.x + i.y * 57.0);
            float b = hash(i.x + 1.0 + i.y * 57.0);
            float c = hash(i.x + (i.y + 1.0) * 57.0);
            float d = hash(i.x + 1.0 + (i.y + 1.0) * 57.0);
            
            float2 u = f * f * (3.0 - 2.0 * f);
            return mix(mix(a, b, u.x), mix(c, d, u.x), u.y);
        }
        
        float fbm(float2 p, int octaves) {
            float value = 0.0;
            float amplitude = 0.5;
            float frequency = 1.0;
            
            for (int i = 0; i < octaves; ++i) {
                value += amplitude * noise(p * frequency);
                amplitude *= 0.5;
                frequency *= 2.0;
            }
            
            return value;
        }
        
        // Simplex noise
        float3 mod289(float3 x) {
            return x - floor(x * (1.0 / 289.0)) * 289.0;
        }
        
        float2 mod289(float2 x) {
            return x - floor(x * (1.0 / 289.0)) * 289.0;
        }
        
        float3 permute(float3 x) {
            return mod289(((x * 34.0) + 1.0) * x);
        }
        
        float simplexNoise(float2 v) {
            const float4 C = float4(0.211324865405187, 0.366025403784439, -0.577350269189626, 0.024390243902439);
            
            float2 i = floor(v + dot(v, C.yy));
            float2 x0 = v - i + dot(i, C.xx);
            
            float2 i1 = (x0.x > x0.y) ? float2(1.0, 0.0) : float2(0.0, 1.0);
            float4 x12 = x0.xyxy + C.xxzz;
            x12.xy -= i1;
            
            i = mod289(i);
            float3 p = permute(permute(i.y + float3(0.0, i1.y, 1.0)) + i.x + float3(0.0, i1.x, 1.0));
            
            float3 m = max(0.5 - float3(dot(x0, x0), dot(x12.xy, x12.xy), dot(x12.zw, x12.zw)), 0.0);
            m = m * m;
            m = m * m;
            
            float3 x = 2.0 * fract(p * C.www) - 1.0;
            float3 h = abs(x) - 0.5;
            float3 ox = floor(x + 0.5);
            float3 a0 = x - ox;
            
            m *= 1.79284291400159 - 0.85373472095314 * (a0 * a0 + h * h);
            
            float3 g;
            g.x = a0.x * x0.x + h.x * x0.y;
            g.yz = a0.yz * x12.xz + h.yz * x12.yw;
            
            return 130.0 * dot(m, g);
        }
        
        // Voronoi noise
        float2 voronoiHash(float2 p) {
            p = float2(dot(p, float2(127.1, 311.7)), dot(p, float2(269.5, 183.3)));
            return -1.0 + 2.0 * fract(sin(p) * 43758.5453123);
        }
        
        float voronoiNoise(float2 p) {
            float2 i = floor(p);
            float2 f = fract(p);
            
            float minDist = 10.0;
            
            for (int x = -1; x <= 1; ++x) {
                for (int y = -1; y <= 1; ++y) {
                    float2 neighbor = float2(x, y);
                    float2 point = voronoiHash(i + neighbor);
                    point = 0.5 + 0.5 * sin(6.2831 * point);
                    float2 diff = neighbor + point - f;
                    float dist = length(diff);
                    minDist = min(minDist, dist);
                }
            }
            
            return minDist;
        }
        
        // Advanced procedural textures
        float3 proceduralWood(float2 uv, float ringScale, float3 darkColor, float3 lightColor) {
            float rings = sin(length(uv) * ringScale) * 0.5 + 0.5;
            float noise = simplexNoise(uv * 8.0) * 0.1;
            rings += noise;
            
            return mix(darkColor, lightColor, smoothstep(0.3, 0.7, rings));
        }
        
        float3 proceduralCloud(float2 uv, float time) {
            float cloud = fbm(uv + float2(time * 0.1, 0), 4);
            cloud += fbm(uv * 2.0 + float2(time * 0.15, 0), 4) * 0.5;
            cloud += fbm(uv * 4.0 + float2(time * 0.2, 0), 4) * 0.25;
            
            cloud = smoothstep(0.3, 0.8, cloud);
            return float3(cloud);
        }
        """
        
        return ShaderModule(
            identifier: "procedural",
            source: proceduralSource,
            dependencies: [],
            parameters: [],
            variants: []
        )
    }
    
    private func setupProceduralGenerators() {
        proceduralGenerators = [
            TerrainGenerator(device: device),
            CloudGenerator(device: device),
            WaveGenerator(device: device),
            ParticleSystemGenerator(device: device)
        ]
    }
    
    func registerShaderModule(_ module: ShaderModule) {
        shaderCache.addModule(module)
        variantManager.registerVariants(for: module)
    }
    
    func compileShader(
        moduleID: String,
        variant: String? = nil,
        defines: [String: Any] = [:],
        optimization: ShaderVariant.OptimizationLevel = .release
    ) -> MTLFunction? {
        
        return shaderCache.getOrCompileFunction(
            moduleID: moduleID,
            variant: variant,
            defines: defines,
            optimization: optimization
        )
    }
    
    func getProceduralGenerator<T: ProceduralGenerator>(type: T.Type) -> T? {
        return proceduralGenerators.first(where: { $0 is T }) as? T
    }
}
```

## Dynamic Shader Generation System

```swift
class DynamicShaderGenerator {
    let device: MTLDevice
    private var templateEngine: ShaderTemplateEngine
    private var compilationQueue: DispatchQueue
    private var compiledShaders: [String: CompiledShader] = [:]
    
    struct ShaderTemplate {
        let name: String
        let vertexTemplate: String
        let fragmentTemplate: String
        let computeTemplate: String?
        let parameters: [TemplateParameter]
        let conditionalBlocks: [ConditionalBlock]
    }
    
    struct TemplateParameter {
        let name: String
        let type: ParameterType
        let defaultValue: String
        let validation: ParameterValidation?
        
        enum ParameterType {
            case constant
            case uniform
            case texture
            case buffer
        }
        
        struct ParameterValidation {
            let minValue: Double?
            let maxValue: Double?
            let allowedValues: [String]?
        }
    }
    
    struct ConditionalBlock {
        let condition: String
        let content: String
        let elseContent: String?
    }
    
    struct CompiledShader {
        let function: MTLFunction
        let metadata: ShaderMetadata
        let compilationTime: TimeInterval
        let optimizationApplied: Bool
    }
    
    struct ShaderMetadata {
        let instructionCount: Int
        let registerUsage: RegisterUsage
        let performanceHint: PerformanceHint
        
        struct RegisterUsage {
            let scalar: Int
            let vector: Int
            let texture: Int
        }
        
        enum PerformanceHint {
            case optimal
            case good
            case caution
            case poor
        }
    }
    
    struct GenerationParameters {
        let lightingModel: LightingModel
        let materialComplexity: MaterialComplexity
        let shadowTechnique: ShadowTechnique
        let postProcessing: [PostProcessEffect]
        let targetDevice: TargetDevice
        let optimizationLevel: OptimizationLevel
        
        enum LightingModel {
            case lambertian
            case blinnPhong
            case cookTorrance
            case oren_nayar
        }
        
        enum MaterialComplexity {
            case simple
            case standard
            case complex
            case procedural
        }
        
        enum ShadowTechnique {
            case none
            case basicShadowMap
            case pcf
            case vsm
            case cascadedShadowMaps
        }
        
        enum PostProcessEffect {
            case toneMapping(ToneMappingType)
            case bloom
            case ssao
            case fxaa
            case colorGrading
            
            enum ToneMappingType {
                case reinhard
                case aces
                case uncharted2
                case custom(String)
            }
        }
        
        enum TargetDevice {
            case mobile
            case desktop
            case highEnd
        }
        
        enum OptimizationLevel {
            case debug
            case balanced
            case performance
            case size
        }
    }
    
    init(device: MTLDevice) {
        self.device = device
        self.templateEngine = ShaderTemplateEngine()
        self.compilationQueue = DispatchQueue(
            label: "shader.compilation",
            qos: .userInitiated,
            attributes: .concurrent
        )
        
        setupTemplates()
    }
    
    private func setupTemplates() {
        // Create advanced shader templates
        let pbrTemplate = createPBRTemplate()
        let proceduralTemplate = createProceduralTemplate()
        let postProcessTemplate = createPostProcessTemplate()
        
        templateEngine.registerTemplate(pbrTemplate)
        templateEngine.registerTemplate(proceduralTemplate)
        templateEngine.registerTemplate(postProcessTemplate)
    }
    
    private func createPBRTemplate() -> ShaderTemplate {
        let vertexTemplate = """
        #include <metal_stdlib>
        using namespace metal;
        
        struct VertexIn {
            float3 position [[attribute(0)]];
            float3 normal [[attribute(1)]];
            float2 texCoord [[attribute(2)]];
            {{#if HAS_TANGENT}}
            float3 tangent [[attribute(3)]];
            {{/if}}
        };
        
        struct VertexOut {
            float4 position [[position]];
            float3 worldPosition;
            float3 worldNormal;
            float2 texCoord;
            {{#if HAS_TANGENT}}
            float3 worldTangent;
            {{/if}}
            {{#if SHADOW_MAPPING}}
            float4 shadowCoord[{{SHADOW_CASCADE_COUNT}}];
            {{/if}}
        };
        
        struct Uniforms {
            float4x4 modelMatrix;
            float4x4 viewMatrix;
            float4x4 projectionMatrix;
            float4x4 normalMatrix;
            {{#if SHADOW_MAPPING}}
            float4x4 lightViewProjectionMatrix[{{SHADOW_CASCADE_COUNT}}];
            {{/if}}
        };
        
        vertex VertexOut vertexShader(
            VertexIn in [[stage_in]],
            constant Uniforms& uniforms [[buffer(1)]]
        ) {
            VertexOut out;
            
            float4 worldPosition = uniforms.modelMatrix * float4(in.position, 1.0);
            out.worldPosition = worldPosition.xyz;
            out.position = uniforms.projectionMatrix * uniforms.viewMatrix * worldPosition;
            
            out.worldNormal = normalize((uniforms.normalMatrix * float4(in.normal, 0.0)).xyz);
            out.texCoord = in.texCoord;
            
            {{#if HAS_TANGENT}}
            out.worldTangent = normalize((uniforms.normalMatrix * float4(in.tangent, 0.0)).xyz);
            {{/if}}
            
            {{#if SHADOW_MAPPING}}
            for (int i = 0; i < {{SHADOW_CASCADE_COUNT}}; ++i) {
                out.shadowCoord[i] = uniforms.lightViewProjectionMatrix[i] * worldPosition;
            }
            {{/if}}
            
            return out;
        }
        """
        
        let fragmentTemplate = """
        fragment float4 fragmentShader(
            VertexOut in [[stage_in]],
            {{#each TEXTURES}}
            texture2d<float> {{name}} [[texture({{index}})]],
            {{/each}}
            sampler texSampler [[sampler(0)]]
        ) {
            // Material sampling
            float3 albedo = {{ALBEDO_SOURCE}};
            float roughness = {{ROUGHNESS_SOURCE}};
            float metallic = {{METALLIC_SOURCE}};
            
            {{#if HAS_NORMAL_MAP}}
            float3 normalMap = {{NORMAL_MAP_SOURCE}};
            float3 normal = calculateTangentSpaceNormal(normalMap, in.worldNormal, in.worldTangent);
            {{else}}
            float3 normal = normalize(in.worldNormal);
            {{/if}}
            
            // Lighting calculation
            float3 viewDir = normalize(cameraPosition - in.worldPosition);
            float3 finalColor = float3(0.0);
            
            {{#each LIGHTS}}
            {
                {{#if IS_DIRECTIONAL}}
                float3 lightDir = normalize(-{{direction}});
                float attenuation = 1.0;
                {{else}}
                float3 lightDir = normalize({{position}} - in.worldPosition);
                float distance = length({{position}} - in.worldPosition);
                float attenuation = 1.0 / (1.0 + 0.09 * distance + 0.032 * distance * distance);
                {{/if}}
                
                {{#if ../SHADOW_MAPPING}}
                float shadow = calculateShadow(in.shadowCoord[{{index}}], shadowMap{{index}}, shadowSampler);
                attenuation *= shadow;
                {{/if}}
                
                LightingResult lighting = calculatePBRLighting(
                    albedo, metallic, roughness, normal, viewDir, lightDir, {{color}}, attenuation
                );
                
                finalColor += lighting.diffuse + lighting.specular;
            }
            {{/each}}
            
            // Environment lighting
            {{#if IBL}}
            float3 R = reflect(-viewDir, normal);
            float3 F = fresnelSchlickRoughness(max(dot(normal, viewDir), 0.0), F0, roughness);
            
            float3 kS = F;
            float3 kD = 1.0 - kS;
            kD *= 1.0 - metallic;
            
            float3 irradiance = irradianceMap.sample(texSampler, normal).rgb;
            float3 diffuse = irradiance * albedo;
            
            const float MAX_REFLECTION_LOD = 4.0;
            float3 prefilteredColor = prefilterMap.sample(texSampler, R, level(roughness * MAX_REFLECTION_LOD)).rgb;
            float2 brdf = brdfLUT.sample(texSampler, float2(max(dot(normal, viewDir), 0.0), roughness)).rg;
            float3 specular = prefilteredColor * (F * brdf.x + brdf.y);
            
            float3 ambient = (kD * diffuse + specular) * ao;
            finalColor += ambient;
            {{else}}
            finalColor += albedo * 0.03; // Simple ambient
            {{/if}}
            
            {{#if EMISSION}}
            finalColor += {{EMISSION_SOURCE}};
            {{/if}}
            
            return float4(finalColor, 1.0);
        }
        """
        
        let parameters = [
            TemplateParameter(name: "LIGHT_COUNT", type: .constant, defaultValue: "4", validation: nil),
            TemplateParameter(name: "HAS_TANGENT", type: .constant, defaultValue: "true", validation: nil),
            TemplateParameter(name: "SHADOW_MAPPING", type: .constant, defaultValue: "true", validation: nil),
            TemplateParameter(name: "IBL", type: .constant, defaultValue: "false", validation: nil)
        ]
        
        return ShaderTemplate(
            name: "PBR",
            vertexTemplate: vertexTemplate,
            fragmentTemplate: fragmentTemplate,
            computeTemplate: nil,
            parameters: parameters,
            conditionalBlocks: []
        )
    }
    
    private func createProceduralTemplate() -> ShaderTemplate {
        let computeTemplate = """
        #include <metal_stdlib>
        using namespace metal;
        
        struct ProceduralUniforms {
            float time;
            float2 resolution;
            float scale;
            int octaves;
            float lacunarity;
            float gain;
        };
        
        kernel void proceduralGeneration(
            texture2d<float, access::write> outputTexture [[texture(0)]],
            constant ProceduralUniforms& uniforms [[buffer(0)]],
            uint2 gid [[thread_position_in_grid]]
        ) {
            if (gid.x >= outputTexture.get_width() || gid.y >= outputTexture.get_height()) {
                return;
            }
            
            float2 uv = float2(gid) / uniforms.resolution;
            float3 color = float3(0.0);
            
            {{#if NOISE_TYPE_PERLIN}}
            float noise = fbm(uv * uniforms.scale, uniforms.octaves);
            color = float3(noise);
            {{/if}}
            
            {{#if NOISE_TYPE_VORONOI}}
            float voronoi = voronoiNoise(uv * uniforms.scale);
            color = float3(voronoi);
            {{/if}}
            
            {{#if PATTERN_WOOD}}
            color = proceduralWood(uv, uniforms.scale, float3(0.4, 0.2, 0.1), float3(0.8, 0.6, 0.4));
            {{/if}}
            
            {{#if PATTERN_MARBLE}}
            color = proceduralMarble(uv, uniforms.scale, uniforms.time);
            {{/if}}
            
            {{#if PATTERN_CLOUD}}
            color = proceduralCloud(uv, uniforms.time);
            {{/if}}
            
            {{#if POST_PROCESS_CONTRAST}}
            color = (color - 0.5) * {{CONTRAST_VALUE}} + 0.5;
            {{/if}}
            
            {{#if POST_PROCESS_SATURATION}}
            float luminance = dot(color, float3(0.299, 0.587, 0.114));
            color = mix(float3(luminance), color, {{SATURATION_VALUE}});
            {{/if}}
            
            outputTexture.write(float4(color, 1.0), gid);
        }
        """
        
        return ShaderTemplate(
            name: "Procedural",
            vertexTemplate: "",
            fragmentTemplate: "",
            computeTemplate: computeTemplate,
            parameters: [],
            conditionalBlocks: []
        )
    }
    
    private func createPostProcessTemplate() -> ShaderTemplate {
        let fragmentTemplate = """
        fragment float4 postProcessFragment(
            VertexOut in [[stage_in]],
            texture2d<float> inputTexture [[texture(0)]],
            {{#if BLOOM}}
            texture2d<float> bloomTexture [[texture(1)]],
            {{/if}}
            {{#if SSAO}}
            texture2d<float> ssaoTexture [[texture(2)]],
            {{/if}}
            sampler texSampler [[sampler(0)]]
        ) {
            float3 color = inputTexture.sample(texSampler, in.texCoord).rgb;
            
            {{#if BLOOM}}
            float3 bloom = bloomTexture.sample(texSampler, in.texCoord).rgb;
            color += bloom * {{BLOOM_INTENSITY}};
            {{/if}}
            
            {{#if SSAO}}
            float ssao = ssaoTexture.sample(texSampler, in.texCoord).r;
            color *= ssao;
            {{/if}}
            
            {{#if TONE_MAPPING}}
            {{#if TONE_MAPPING_REINHARD}}
            color = reinhardToneMapping(color);
            {{/if}}
            {{#if TONE_MAPPING_ACES}}
            color = acesToneMapping(color);
            {{/if}}
            {{#if TONE_MAPPING_UNCHARTED2}}
            color = uncharted2ToneMapping(color);
            {{/if}}
            {{/if}}
            
            {{#if GAMMA_CORRECTION}}
            color = pow(color, float3(1.0 / 2.2));
            {{/if}}
            
            return float4(color, 1.0);
        }
        """
        
        return ShaderTemplate(
            name: "PostProcess",
            vertexTemplate: "",
            fragmentTemplate: fragmentTemplate,
            computeTemplate: nil,
            parameters: [],
            conditionalBlocks: []
        )
    }
    
    func generateShader(
        templateName: String,
        parameters: GenerationParameters,
        customDefines: [String: Any] = [:]
    ) -> CompiledShader? {
        
        // Create unique key for this shader variant
        let shaderKey = createShaderKey(templateName: templateName, parameters: parameters, customDefines: customDefines)
        
        // Check if already compiled
        if let cached = compiledShaders[shaderKey] {
            return cached
        }
        
        // Generate shader source
        guard let template = templateEngine.getTemplate(templateName) else {
            print("❌ Template '\(templateName)' not found")
            return nil
        }
        
        let defines = createDefines(from: parameters, custom: customDefines)
        let shaderSource = templateEngine.generateShader(template: template, defines: defines)
        
        // Compile shader
        let compilationStart = CFAbsoluteTimeGetCurrent()
        
        do {
            let library = try device.makeLibrary(source: shaderSource, options: createCompilationOptions(for: parameters))
            
            let functionName = determineFunctionName(template: template, parameters: parameters)
            guard let function = library.makeFunction(name: functionName) else {
                print("❌ Function '\(functionName)' not found in compiled library")
                return nil
            }
            
            let compilationTime = CFAbsoluteTimeGetCurrent() - compilationStart
            let metadata = analyzeShaderMetadata(function: function)
            
            let compiledShader = CompiledShader(
                function: function,
                metadata: metadata,
                compilationTime: compilationTime,
                optimizationApplied: parameters.optimizationLevel != .debug
            )
            
            compiledShaders[shaderKey] = compiledShader
            
            print("✅ Compiled shader '\(templateName)' in \(String(format: "%.2fms", compilationTime * 1000))")
            return compiledShader
            
        } catch {
            print("❌ Shader compilation failed: \(error)")
            return nil
        }
    }
    
    private func createShaderKey(
        templateName: String,
        parameters: GenerationParameters,
        customDefines: [String: Any]
    ) -> String {
        
        let parametersData = try! JSONEncoder().encode([
            "lightingModel": "\(parameters.lightingModel)",
            "materialComplexity": "\(parameters.materialComplexity)",
            "shadowTechnique": "\(parameters.shadowTechnique)",
            "postProcessing": parameters.postProcessing.map { "\($0)" },
            "targetDevice": "\(parameters.targetDevice)",
            "optimizationLevel": "\(parameters.optimizationLevel)"
        ])
        
        let customData = try! JSONSerialization.data(withJSONObject: customDefines)
        
        let combinedData = parametersData + customData
        let hash = combinedData.sha256
        
        return "\(templateName)_\(hash)"
    }
    
    private func createDefines(
        from parameters: GenerationParameters,
        custom: [String: Any]
    ) -> [String: Any] {
        
        var defines = custom
        
        // Lighting model defines
        switch parameters.lightingModel {
        case .lambertian:
            defines["LIGHTING_LAMBERTIAN"] = true
        case .blinnPhong:
            defines["LIGHTING_BLINN_PHONG"] = true
        case .cookTorrance:
            defines["LIGHTING_COOK_TORRANCE"] = true
        case .oren_nayar:
            defines["LIGHTING_OREN_NAYAR"] = true
        }
        
        // Material complexity defines
        switch parameters.materialComplexity {
        case .simple:
            defines["MATERIAL_SIMPLE"] = true
        case .standard:
            defines["MATERIAL_STANDARD"] = true
            defines["HAS_NORMAL_MAP"] = true
        case .complex:
            defines["MATERIAL_COMPLEX"] = true
            defines["HAS_NORMAL_MAP"] = true
            defines["HAS_ROUGHNESS_MAP"] = true
            defines["HAS_METALLIC_MAP"] = true
        case .procedural:
            defines["MATERIAL_PROCEDURAL"] = true
        }
        
        // Shadow technique defines
        switch parameters.shadowTechnique {
        case .none:
            break
        case .basicShadowMap:
            defines["SHADOW_MAPPING"] = true
            defines["SHADOW_CASCADE_COUNT"] = 1
        case .pcf:
            defines["SHADOW_MAPPING"] = true
            defines["SHADOW_PCF"] = true
        case .vsm:
            defines["SHADOW_MAPPING"] = true
            defines["SHADOW_VSM"] = true
        case .cascadedShadowMaps:
            defines["SHADOW_MAPPING"] = true
            defines["SHADOW_CASCADE_COUNT"] = 4
        }
        
        // Post-processing defines
        for effect in parameters.postProcessing {
            switch effect {
            case .toneMapping(let type):
                defines["TONE_MAPPING"] = true
                switch type {
                case .reinhard:
                    defines["TONE_MAPPING_REINHARD"] = true
                case .aces:
                    defines["TONE_MAPPING_ACES"] = true
                case .uncharted2:
                    defines["TONE_MAPPING_UNCHARTED2"] = true
                case .custom(let functionName):
                    defines["TONE_MAPPING_CUSTOM"] = functionName
                }
            case .bloom:
                defines["BLOOM"] = true
            case .ssao:
                defines["SSAO"] = true
            case .fxaa:
                defines["FXAA"] = true
            case .colorGrading:
                defines["COLOR_GRADING"] = true
            }
        }
        
        // Target device optimizations
        switch parameters.targetDevice {
        case .mobile:
            defines["TARGET_MOBILE"] = true
            defines["MAX_LIGHTS"] = 4
        case .desktop:
            defines["TARGET_DESKTOP"] = true
            defines["MAX_LIGHTS"] = 8
        case .highEnd:
            defines["TARGET_HIGH_END"] = true
            defines["MAX_LIGHTS"] = 16
        }
        
        return defines
    }
    
    private func createCompilationOptions(for parameters: GenerationParameters) -> MTLCompileOptions {
        let options = MTLCompileOptions()
        
        switch parameters.optimizationLevel {
        case .debug:
            options.optimizationLevel = .none
        case .balanced:
            options.optimizationLevel = .default
        case .performance:
            options.optimizationLevel = .size  // Optimize for performance
        case .size:
            options.optimizationLevel = .size
        }
        
        return options
    }
    
    private func determineFunctionName(template: ShaderTemplate, parameters: GenerationParameters) -> String {
        // Simple function name determination
        if !template.fragmentTemplate.isEmpty {
            return "fragmentShader"
        } else if !template.vertexTemplate.isEmpty {
            return "vertexShader"
        } else if !template.computeTemplate.isEmpty {
            return "proceduralGeneration"
        }
        return "main"
    }
    
    private func analyzeShaderMetadata(function: MTLFunction) -> ShaderMetadata {
        // Simplified metadata analysis
        // In a real implementation, this would analyze the compiled shader
        
        let instructionCount = estimateInstructionCount(function)
        let registerUsage = estimateRegisterUsage(function)
        let performanceHint = determinePerformanceHint(instructionCount: instructionCount, registerUsage: registerUsage)
        
        return ShaderMetadata(
            instructionCount: instructionCount,
            registerUsage: registerUsage,
            performanceHint: performanceHint
        )
    }
    
    private func estimateInstructionCount(_ function: MTLFunction) -> Int {
        // Simplified estimation based on function name and complexity
        return function.name.count * 10  // Placeholder
    }
    
    private func estimateRegisterUsage(_ function: MTLFunction) -> ShaderMetadata.RegisterUsage {
        // Simplified estimation
        return ShaderMetadata.RegisterUsage(scalar: 8, vector: 16, texture: 4)
    }
    
    private func determinePerformanceHint(
        instructionCount: Int,
        registerUsage: ShaderMetadata.RegisterUsage
    ) -> ShaderMetadata.PerformanceHint {
        
        let totalRegisters = registerUsage.scalar + registerUsage.vector + registerUsage.texture
        
        if instructionCount < 50 && totalRegisters < 16 {
            return .optimal
        } else if instructionCount < 100 && totalRegisters < 24 {
            return .good
        } else if instructionCount < 200 && totalRegisters < 32 {
            return .caution
        } else {
            return .poor
        }
    }
}
```

## Shader Template Engine

```swift
class ShaderTemplateEngine {
    private var templates: [String: DynamicShaderGenerator.ShaderTemplate] = [:]
    
    func registerTemplate(_ template: DynamicShaderGenerator.ShaderTemplate) {
        templates[template.name] = template
    }
    
    func getTemplate(_ name: String) -> DynamicShaderGenerator.ShaderTemplate? {
        return templates[name]
    }
    
    func generateShader(
        template: DynamicShaderGenerator.ShaderTemplate,
        defines: [String: Any]
    ) -> String {
        
        var result = ""
        
        // Add vertex shader if present
        if !template.vertexTemplate.isEmpty {
            result += processTemplate(template.vertexTemplate, defines: defines)
            result += "\n\n"
        }
        
        // Add fragment shader if present
        if !template.fragmentTemplate.isEmpty {
            result += processTemplate(template.fragmentTemplate, defines: defines)
            result += "\n\n"
        }
        
        // Add compute shader if present
        if let computeTemplate = template.computeTemplate, !computeTemplate.isEmpty {
            result += processTemplate(computeTemplate, defines: defines)
            result += "\n\n"
        }
        
        return result
    }
    
    private func processTemplate(_ template: String, defines: [String: Any]) -> String {
        var result = template
        
        // Process conditional blocks {{#if CONDITION}}...{{/if}}
        result = processConditionalBlocks(result, defines: defines)
        
        // Process loops {{#each ARRAY}}...{{/each}}
        result = processLoops(result, defines: defines)
        
        // Process variable substitutions {{VARIABLE}}
        result = processVariableSubstitutions(result, defines: defines)
        
        return result
    }
    
    private func processConditionalBlocks(_ template: String, defines: [String: Any]) -> String {
        var result = template
        
        // Match {{#if CONDITION}}...{{/if}} blocks
        let ifPattern = #"\{\{#if\s+(\w+)\}\}(.*?)\{\{/if\}\}"#
        let ifRegex = try! NSRegularExpression(pattern: ifPattern, options: [.dotMatchesLineSeparators])
        
        let matches = ifRegex.matches(in: result, options: [], range: NSRange(location: 0, length: result.count))
        
        // Process matches in reverse order to maintain string indices
        for match in matches.reversed() {
            let fullRange = match.range(at: 0)
            let conditionRange = match.range(at: 1)
            let contentRange = match.range(at: 2)
            
            let condition = String(result[Range(conditionRange, in: result)!])
            let content = String(result[Range(contentRange, in: result)!])
            
            // Check if condition is true
            let shouldInclude = evaluateCondition(condition, defines: defines)
            let replacement = shouldInclude ? content : ""
            
            result.replaceSubrange(Range(fullRange, in: result)!, with: replacement)
        }
        
        return result
    }
    
    private func processLoops(_ template: String, defines: [String: Any]) -> String {
        var result = template
        
        // Match {{#each ARRAY}}...{{/each}} blocks
        let eachPattern = #"\{\{#each\s+(\w+)\}\}(.*?)\{\{/each\}\}"#
        let eachRegex = try! NSRegularExpression(pattern: eachPattern, options: [.dotMatchesLineSeparators])
        
        let matches = eachRegex.matches(in: result, options: [], range: NSRange(location: 0, length: result.count))
        
        for match in matches.reversed() {
            let fullRange = match.range(at: 0)
            let arrayNameRange = match.range(at: 1)
            let contentRange = match.range(at: 2)
            
            let arrayName = String(result[Range(arrayNameRange, in: result)!])
            let content = String(result[Range(contentRange, in: result)!])
            
            // Process the array
            let replacement = processArrayLoop(arrayName: arrayName, content: content, defines: defines)
            result.replaceSubrange(Range(fullRange, in: result)!, with: replacement)
        }
        
        return result
    }
    
    private func processArrayLoop(arrayName: String, content: String, defines: [String: Any]) -> String {
        guard let array = defines[arrayName] as? [Any] else {
            return ""
        }
        
        var result = ""
        
        for (index, item) in array.enumerated() {
            var itemContent = content
            
            // Replace {{index}} with current index
            itemContent = itemContent.replacingOccurrences(of: "{{index}}", with: String(index))
            
            // If item is a dictionary, replace properties
            if let itemDict = item as? [String: Any] {
                for (key, value) in itemDict {
                    itemContent = itemContent.replacingOccurrences(of: "{{\(key)}}", with: String(describing: value))
                }
            } else {
                // Replace {{.}} with item value
                itemContent = itemContent.replacingOccurrences(of: "{{.}}", with: String(describing: item))
            }
            
            result += itemContent
        }
        
        return result
    }
    
    private func processVariableSubstitutions(_ template: String, defines: [String: Any]) -> String {
        var result = template
        
        // Match {{VARIABLE}} patterns
        let variablePattern = #"\{\{(\w+)\}\}"#
        let variableRegex = try! NSRegularExpression(pattern: variablePattern, options: [])
        
        let matches = variableRegex.matches(in: result, options: [], range: NSRange(location: 0, length: result.count))
        
        for match in matches.reversed() {
            let fullRange = match.range(at: 0)
            let variableRange = match.range(at: 1)
            
            let variable = String(result[Range(variableRange, in: result)!])
            
            if let value = defines[variable] {
                let replacement = String(describing: value)
                result.replaceSubrange(Range(fullRange, in: result)!, with: replacement)
            }
        }
        
        return result
    }
    
    private func evaluateCondition(_ condition: String, defines: [String: Any]) -> Bool {
        // Simple condition evaluation
        if let value = defines[condition] {
            if let boolValue = value as? Bool {
                return boolValue
            } else if let stringValue = value as? String {
                return !stringValue.isEmpty && stringValue != "false"
            } else if let numberValue = value as? NSNumber {
                return numberValue.boolValue
            }
        }
        return false
    }
}
```

## Procedural Generation Systems

```swift
protocol ProceduralGenerator {
    var identifier: String { get }
    func generate(parameters: [String: Any], outputTexture: MTLTexture, commandBuffer: MTLCommandBuffer) -> Bool
}

class TerrainGenerator: ProceduralGenerator {
    let identifier = "terrain"
    let device: MTLDevice
    private var computePipeline: MTLComputePipelineState?
    
    struct TerrainParameters {
        var seed: UInt32 = 42
        var scale: Float = 1.0
        var octaves: Int = 6
        var lacunarity: Float = 2.0
        var gain: Float = 0.5
        var heightMultiplier: Float = 100.0
        var waterLevel: Float = 0.3
    }
    
    init(device: MTLDevice) {
        self.device = device
        setupComputePipeline()
    }
    
    private func setupComputePipeline() {
        let shaderSource = """
        #include <metal_stdlib>
        using namespace metal;
        
        struct TerrainParameters {
            uint seed;
            float scale;
            int octaves;
            float lacunarity;
            float gain;
            float heightMultiplier;
            float waterLevel;
        };
        
        uint hash(uint x) {
            x += (x << 10u);
            x ^= (x >>  6u);
            x += (x <<  3u);
            x ^= (x >> 11u);
            x += (x << 15u);
            return x;
        }
        
        float random(uint2 p, uint seed) {
            uint h = hash(p.x ^ hash(p.y ^ seed));
            return h * (1.0 / 4294967296.0);
        }
        
        float interpolate(float a, float b, float t) {
            return a + t * t * (3.0 - 2.0 * t) * (b - a);
        }
        
        float noise(float2 p, uint seed) {
            uint2 i = uint2(floor(p));
            float2 f = fract(p);
            
            float a = random(i, seed);
            float b = random(i + uint2(1, 0), seed);
            float c = random(i + uint2(0, 1), seed);
            float d = random(i + uint2(1, 1), seed);
            
            return interpolate(
                interpolate(a, b, f.x),
                interpolate(c, d, f.x),
                f.y
            );
        }
        
        float fbm(float2 p, constant TerrainParameters& params) {
            float value = 0.0;
            float amplitude = 1.0;
            float frequency = 1.0;
            
            for (int i = 0; i < params.octaves; ++i) {
                value += amplitude * noise(p * frequency, params.seed + uint(i));
                amplitude *= params.gain;
                frequency *= params.lacunarity;
            }
            
            return value;
        }
        
        float3 calculateNormal(float2 p, constant TerrainParameters& params, float epsilon) {
            float hL = fbm(p + float2(-epsilon, 0), params);
            float hR = fbm(p + float2(epsilon, 0), params);
            float hD = fbm(p + float2(0, -epsilon), params);
            float hU = fbm(p + float2(0, epsilon), params);
            
            float3 normal = normalize(float3(hL - hR, 2.0 * epsilon, hD - hU));
            return normal;
        }
        
        kernel void generateTerrain(
            texture2d<float, access::write> heightmap [[texture(0)]],
            texture2d<float, access::write> normalmap [[texture(1)]],
            constant TerrainParameters& params [[buffer(0)]],
            uint2 gid [[thread_position_in_grid]]
        ) {
            if (gid.x >= heightmap.get_width() || gid.y >= heightmap.get_height()) {
                return;
            }
            
            float2 uv = float2(gid) / float2(heightmap.get_width(), heightmap.get_height());
            float2 pos = uv * params.scale;
            
            // Generate height
            float height = fbm(pos, params) * params.heightMultiplier;
            
            // Apply water level
            float water = smoothstep(params.waterLevel - 0.1, params.waterLevel + 0.1, height);
            height = max(height, params.waterLevel * params.heightMultiplier);
            
            // Calculate normal
            float epsilon = 1.0 / float(heightmap.get_width());
            float3 normal = calculateNormal(pos, params, epsilon);
            normal = normal * 0.5 + 0.5;  // Convert to [0,1] range
            
            // Store results
            heightmap.write(float4(height / params.heightMultiplier, water, 0, 1), gid);
            normalmap.write(float4(normal, 1), gid);
        }
        """
        
        do {
            let library = try device.makeLibrary(source: shaderSource, options: nil)
            let function = library.makeFunction(name: "generateTerrain")!
            computePipeline = try device.makeComputePipelineState(function: function)
        } catch {
            print("❌ Failed to create terrain generation pipeline: \(error)")
        }
    }
    
    func generate(parameters: [String: Any], outputTexture: MTLTexture, commandBuffer: MTLCommandBuffer) -> Bool {
        guard let computePipeline = computePipeline,
              let computeEncoder = commandBuffer.makeComputeCommandEncoder() else {
            return false
        }
        
        // Parse parameters
        var terrainParams = TerrainParameters()
        if let seed = parameters["seed"] as? UInt32 { terrainParams.seed = seed }
        if let scale = parameters["scale"] as? Float { terrainParams.scale = scale }
        if let octaves = parameters["octaves"] as? Int { terrainParams.octaves = octaves }
        if let lacunarity = parameters["lacunarity"] as? Float { terrainParams.lacunarity = lacunarity }
        if let gain = parameters["gain"] as? Float { terrainParams.gain = gain }
        if let heightMultiplier = parameters["heightMultiplier"] as? Float { terrainParams.heightMultiplier = heightMultiplier }
        if let waterLevel = parameters["waterLevel"] as? Float { terrainParams.waterLevel = waterLevel }
        
        // Create normal map texture
        let normalMapDescriptor = MTLTextureDescriptor()
        normalMapDescriptor.pixelFormat = .rgba8Unorm
        normalMapDescriptor.width = outputTexture.width
        normalMapDescriptor.height = outputTexture.height
        normalMapDescriptor.usage = .shaderWrite
        
        guard let normalMap = device.makeTexture(descriptor: normalMapDescriptor) else {
            return false
        }
        
        computeEncoder.setComputePipelineState(computePipeline)
        computeEncoder.setBytes(&terrainParams, length: MemoryLayout<TerrainParameters>.stride, index: 0)
        computeEncoder.setTexture(outputTexture, index: 0)
        computeEncoder.setTexture(normalMap, index: 1)
        
        let threadsPerGroup = MTLSize(width: 16, height: 16, depth: 1)
        let groupsPerGrid = MTLSize(
            width: (outputTexture.width + 15) / 16,
            height: (outputTexture.height + 15) / 16,
            depth: 1
        )
        
        computeEncoder.dispatchThreadgroups(groupsPerGrid, threadsPerThreadgroup: threadsPerGroup)
        computeEncoder.endEncoding()
        
        return true
    }
}

class CloudGenerator: ProceduralGenerator {
    let identifier = "clouds"
    let device: MTLDevice
    private var computePipeline: MTLComputePipelineState?
    
    init(device: MTLDevice) {
        self.device = device
        setupComputePipeline()
    }
    
    private func setupComputePipeline() {
        let shaderSource = """
        #include <metal_stdlib>
        using namespace metal;
        
        struct CloudParameters {
            float time;
            float coverage;
            float density;
            float3 windDirection;
            float windSpeed;
            int octaves;
        };
        
        // 3D Simplex noise implementation
        float3 mod289(float3 x) {
            return x - floor(x * (1.0 / 289.0)) * 289.0;
        }
        
        float4 mod289(float4 x) {
            return x - floor(x * (1.0 / 289.0)) * 289.0;
        }
        
        float4 permute(float4 x) {
            return mod289(((x * 34.0) + 1.0) * x);
        }
        
        float4 taylorInvSqrt(float4 r) {
            return 1.79284291400159 - 0.85373472095314 * r;
        }
        
        float simplexNoise3D(float3 v) {
            const float2 C = float2(1.0/6.0, 1.0/3.0);
            const float4 D = float4(0.0, 0.5, 1.0, 2.0);
            
            float3 i  = floor(v + dot(v, C.yyy));
            float3 x0 = v - i + dot(i, C.xxx);
            
            float3 g = step(x0.yzx, x0.xyz);
            float3 l = 1.0 - g;
            float3 i1 = min(g.xyz, l.zxy);
            float3 i2 = max(g.xyz, l.zxy);
            
            float3 x1 = x0 - i1 + C.xxx;
            float3 x2 = x0 - i2 + C.yyy;
            float3 x3 = x0 - D.yyy;
            
            i = mod289(i);
            float4 p = permute(permute(permute(
                i.z + float4(0.0, i1.z, i2.z, 1.0))
                + i.y + float4(0.0, i1.y, i2.y, 1.0))
                + i.x + float4(0.0, i1.x, i2.x, 1.0));
            
            float n_ = 0.142857142857;
            float3 ns = n_ * D.wyz - D.xzx;
            
            float4 j = p - 49.0 * floor(p * ns.z * ns.z);
            
            float4 x_ = floor(j * ns.z);
            float4 y_ = floor(j - 7.0 * x_);
            
            float4 x = x_ * ns.x + ns.yyyy;
            float4 y = y_ * ns.x + ns.yyyy;
            float4 h = 1.0 - abs(x) - abs(y);
            
            float4 b0 = float4(x.xy, y.xy);
            float4 b1 = float4(x.zw, y.zw);
            
            float4 s0 = floor(b0) * 2.0 + 1.0;
            float4 s1 = floor(b1) * 2.0 + 1.0;
            float4 sh = -step(h, float4(0.0));
            
            float4 a0 = b0.xzyw + s0.xzyw * sh.xxyy;
            float4 a1 = b1.xzyw + s1.xzyw * sh.zzww;
            
            float3 p0 = float3(a0.xy, h.x);
            float3 p1 = float3(a0.zw, h.y);
            float3 p2 = float3(a1.xy, h.z);
            float3 p3 = float3(a1.zw, h.w);
            
            float4 norm = taylorInvSqrt(float4(dot(p0, p0), dot(p1, p1), dot(p2, p2), dot(p3, p3)));
            p0 *= norm.x;
            p1 *= norm.y;
            p2 *= norm.z;
            p3 *= norm.w;
            
            float4 m = max(0.6 - float4(dot(x0, x0), dot(x1, x1), dot(x2, x2), dot(x3, x3)), 0.0);
            m = m * m;
            return 42.0 * dot(m*m, float4(dot(p0, x0), dot(p1, x1), dot(p2, x2), dot(p3, x3)));
        }
        
        float cloudNoise(float3 p, constant CloudParameters& params) {
            float noise = 0.0;
            float amplitude = 1.0;
            float frequency = 1.0;
            
            for (int i = 0; i < params.octaves; ++i) {
                noise += amplitude * simplexNoise3D(p * frequency);
                amplitude *= 0.5;
                frequency *= 2.0;
            }
            
            return noise;
        }
        
        kernel void generateClouds(
            texture3d<float, access::write> cloudTexture [[texture(0)]],
            constant CloudParameters& params [[buffer(0)]],
            uint3 gid [[thread_position_in_grid]]
        ) {
            if (gid.x >= cloudTexture.get_width() || 
                gid.y >= cloudTexture.get_height() || 
                gid.z >= cloudTexture.get_depth()) {
                return;
            }
            
            float3 pos = float3(gid) / float3(cloudTexture.get_width(), 
                                             cloudTexture.get_height(), 
                                             cloudTexture.get_depth());
            
            // Animate with wind
            pos += params.windDirection * params.windSpeed * params.time;
            
            // Generate base cloud shape
            float baseNoise = cloudNoise(pos * 4.0, params);
            
            // Add detail
            float detailNoise = cloudNoise(pos * 16.0, params) * 0.5;
            
            // Combine noises
            float cloud = baseNoise + detailNoise;
            
            // Apply coverage and density
            cloud = smoothstep(1.0 - params.coverage, 1.0, cloud + 0.5);
            cloud *= params.density;
            
            cloudTexture.write(float4(cloud, cloud, cloud, cloud), gid);
        }
        """
        
        do {
            let library = try device.makeLibrary(source: shaderSource, options: nil)
            let function = library.makeFunction(name: "generateClouds")!
            computePipeline = try device.makeComputePipelineState(function: function)
        } catch {
            print("❌ Failed to create cloud generation pipeline: \(error)")
        }
    }
    
    func generate(parameters: [String: Any], outputTexture: MTLTexture, commandBuffer: MTLCommandBuffer) -> Bool {
        guard let computePipeline = computePipeline,
              let computeEncoder = commandBuffer.makeComputeCommandEncoder() else {
            return false
        }
        
        struct CloudParameters {
            var time: Float = 0.0
            var coverage: Float = 0.5
            var density: Float = 1.0
            var windDirection: SIMD3<Float> = SIMD3<Float>(1, 0, 0)
            var windSpeed: Float = 0.1
            var octaves: Int32 = 4
        }
        
        var cloudParams = CloudParameters()
        if let time = parameters["time"] as? Float { cloudParams.time = time }
        if let coverage = parameters["coverage"] as? Float { cloudParams.coverage = coverage }
        if let density = parameters["density"] as? Float { cloudParams.density = density }
        if let windDirection = parameters["windDirection"] as? SIMD3<Float> { cloudParams.windDirection = windDirection }
        if let windSpeed = parameters["windSpeed"] as? Float { cloudParams.windSpeed = windSpeed }
        if let octaves = parameters["octaves"] as? Int { cloudParams.octaves = Int32(octaves) }
        
        computeEncoder.setComputePipelineState(computePipeline)
        computeEncoder.setBytes(&cloudParams, length: MemoryLayout<CloudParameters>.stride, index: 0)
        computeEncoder.setTexture(outputTexture, index: 0)
        
        let threadsPerGroup = MTLSize(width: 8, height: 8, depth: 8)
        let groupsPerGrid = MTLSize(
            width: (outputTexture.width + 7) / 8,
            height: (outputTexture.height + 7) / 8,
            depth: (outputTexture.depth + 7) / 8
        )
        
        computeEncoder.dispatchThreadgroups(groupsPerGrid, threadsPerThreadgroup: threadsPerGroup)
        computeEncoder.endEncoding()
        
        return true
    }
}

// Additional generators would follow similar patterns...
class WaveGenerator: ProceduralGenerator {
    let identifier = "waves"
    let device: MTLDevice
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func generate(parameters: [String: Any], outputTexture: MTLTexture, commandBuffer: MTLCommandBuffer) -> Bool {
        // Wave generation implementation
        return true
    }
}

class ParticleSystemGenerator: ProceduralGenerator {
    let identifier = "particles"
    let device: MTLDevice
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func generate(parameters: [String: Any], outputTexture: MTLTexture, commandBuffer: MTLCommandBuffer) -> Bool {
        // Particle system generation implementation
        return true
    }
}
```

## Portfolio Project: Advanced Shader System

```swift
class AdvancedShaderSystem {
    let device: MTLDevice
    let framework: AdvancedShaderFramework
    let generator: DynamicShaderGenerator
    
    // System components
    private var materialSystem: MaterialSystem
    private var lightingSystem: LightingSystem
    private var effectSystem: EffectSystem
    
    init(device: MTLDevice) {
        self.device = device
        self.framework = AdvancedShaderFramework(device: device)
        self.generator = DynamicShaderGenerator(device: device)
        self.materialSystem = MaterialSystem(device: device, framework: framework)
        self.lightingSystem = LightingSystem(device: device, framework: framework)
        self.effectSystem = EffectSystem(device: device, framework: framework)
    }
    
    func runComprehensiveDemo() {
        print("🚀 Starting Advanced Shader System Demo")
        
        // Demo 1: Dynamic shader compilation
        demonstrateDynamicShaderGeneration()
        
        // Demo 2: Procedural generation
        demonstrateProceduralGeneration()
        
        // Demo 3: Material system
        demonstrateMaterialSystem()
        
        // Demo 4: Advanced lighting
        demonstrateAdvancedLighting()
        
        // Demo 5: Effect pipeline
        demonstrateEffectPipeline()
        
        print("🏁 Advanced shader system demo completed!")
    }
    
    private func demonstrateDynamicShaderGeneration() {
        print("\n=== Dynamic Shader Generation Demo ===")
        
        let parameters = DynamicShaderGenerator.GenerationParameters(
            lightingModel: .cookTorrance,
            materialComplexity: .complex,
            shadowTechnique: .cascadedShadowMaps,
            postProcessing: [
                .toneMapping(.aces),
                .bloom,
                .ssao
            ],
            targetDevice: .desktop,
            optimizationLevel: .performance
        )
        
        if let shader = generator.generateShader(
            templateName: "PBR",
            parameters: parameters
        ) {
            print("✅ Generated PBR shader:")
            print("   Instructions: ~\(shader.metadata.instructionCount)")
            print("   Compilation time: \(String(format: "%.2fms", shader.compilationTime * 1000))")
            print("   Performance hint: \(shader.metadata.performanceHint)")
        } else {
            print("❌ Failed to generate shader")
        }
    }
    
    private func demonstrateProceduralGeneration() {
        print("\n=== Procedural Generation Demo ===")
        
        guard let terrainGenerator = framework.getProceduralGenerator(type: TerrainGenerator.self) else {
            print("❌ Terrain generator not available")
            return
        }
        
        // Create output texture
        let descriptor = MTLTextureDescriptor()
        descriptor.pixelFormat = .rgba32Float
        descriptor.width = 512
        descriptor.height = 512
        descriptor.usage = .shaderWrite
        
        guard let outputTexture = device.makeTexture(descriptor: descriptor),
              let commandQueue = device.makeCommandQueue(),
              let commandBuffer = commandQueue.makeCommandBuffer() else {
            print("❌ Failed to create resources")
            return
        }
        
        let parameters: [String: Any] = [
            "seed": UInt32(42),
            "scale": Float(8.0),
            "octaves": Int(6),
            "heightMultiplier": Float(100.0),
            "waterLevel": Float(0.3)
        ]
        
        if terrainGenerator.generate(
            parameters: parameters,
            outputTexture: outputTexture,
            commandBuffer: commandBuffer
        ) {
            commandBuffer.commit()
            commandBuffer.waitUntilCompleted()
            print("✅ Generated 512x512 procedural terrain")
        } else {
            print("❌ Failed to generate terrain")
        }
    }
    
    private func demonstrateMaterialSystem() {
        print("\n=== Material System Demo ===")
        
        // Create various material types
        let materials = [
            materialSystem.createMetallicMaterial(
                baseColor: SIMD3<Float>(0.8, 0.1, 0.1),
                metallic: 0.9,
                roughness: 0.1
            ),
            materialSystem.createDielectricMaterial(
                baseColor: SIMD3<Float>(0.1, 0.8, 0.1),
                roughness: 0.8
            ),
            materialSystem.createEmissiveMaterial(
                emission: SIMD3<Float>(1.0, 0.5, 0.0),
                intensity: 2.0
            )
        ]
        
        for (index, material) in materials.enumerated() {
            print("✅ Created material \(index + 1): \(material.type)")
        }
    }
    
    private func demonstrateAdvancedLighting() {
        print("\n=== Advanced Lighting Demo ===")
        
        // Create different light types
        let lights = [
            lightingSystem.createDirectionalLight(
                direction: SIMD3<Float>(0.2, -0.8, 0.3),
                color: SIMD3<Float>(1.0, 0.9, 0.8),
                intensity: 3.0
            ),
            lightingSystem.createPointLight(
                position: SIMD3<Float>(5, 5, 5),
                color: SIMD3<Float>(1.0, 0.0, 0.0),
                intensity: 10.0,
                range: 20.0
            ),
            lightingSystem.createSpotLight(
                position: SIMD3<Float>(-5, 5, -5),
                direction: SIMD3<Float>(0.5, -1, 0.5),
                color: SIMD3<Float>(0.0, 0.0, 1.0),
                intensity: 15.0,
                innerAngle: 0.5,
                outerAngle: 0.8
            )
        ]
        
        for (index, light) in lights.enumerated() {
            print("✅ Created light \(index + 1): \(light.type)")
        }
    }
    
    private func demonstrateEffectPipeline() {
        print("\n=== Effect Pipeline Demo ===")
        
        let effects = [
            effectSystem.createBloomEffect(threshold: 1.0, intensity: 0.8, iterations: 5),
            effectSystem.createSSAOEffect(radius: 0.5, intensity: 1.0, samples: 16),
            effectSystem.createFXAAEffect(threshold: 0.125),
            effectSystem.createColorGradingEffect(
                exposure: 0.0,
                contrast: 1.1,
                saturation: 1.2,
                colorFilter: SIMD3<Float>(1.0, 0.95, 0.9)
            )
        ]
        
        for (index, effect) in effects.enumerated() {
            print("✅ Created effect \(index + 1): \(effect.name)")
        }
    }
}

// Supporting systems
class MaterialSystem {
    let device: MTLDevice
    let framework: AdvancedShaderFramework
    
    init(device: MTLDevice, framework: AdvancedShaderFramework) {
        self.device = device
        self.framework = framework
    }
    
    func createMetallicMaterial(baseColor: SIMD3<Float>, metallic: Float, roughness: Float) -> Material {
        return Material(type: "Metallic", baseColor: baseColor, metallic: metallic, roughness: roughness)
    }
    
    func createDielectricMaterial(baseColor: SIMD3<Float>, roughness: Float) -> Material {
        return Material(type: "Dielectric", baseColor: baseColor, metallic: 0.0, roughness: roughness)
    }
    
    func createEmissiveMaterial(emission: SIMD3<Float>, intensity: Float) -> Material {
        return Material(type: "Emissive", baseColor: emission, metallic: 0.0, roughness: 0.5)
    }
}

class LightingSystem {
    let device: MTLDevice
    let framework: AdvancedShaderFramework
    
    init(device: MTLDevice, framework: AdvancedShaderFramework) {
        self.device = device
        self.framework = framework
    }
    
    func createDirectionalLight(direction: SIMD3<Float>, color: SIMD3<Float>, intensity: Float) -> Light {
        return Light(type: "Directional", color: color, intensity: intensity)
    }
    
    func createPointLight(position: SIMD3<Float>, color: SIMD3<Float>, intensity: Float, range: Float) -> Light {
        return Light(type: "Point", color: color, intensity: intensity)
    }
    
    func createSpotLight(position: SIMD3<Float>, direction: SIMD3<Float>, color: SIMD3<Float>, intensity: Float, innerAngle: Float, outerAngle: Float) -> Light {
        return Light(type: "Spot", color: color, intensity: intensity)
    }
}

class EffectSystem {
    let device: MTLDevice
    let framework: AdvancedShaderFramework
    
    init(device: MTLDevice, framework: AdvancedShaderFramework) {
        self.device = device
        self.framework = framework
    }
    
    func createBloomEffect(threshold: Float, intensity: Float, iterations: Int) -> Effect {
        return Effect(name: "Bloom")
    }
    
    func createSSAOEffect(radius: Float, intensity: Float, samples: Int) -> Effect {
        return Effect(name: "SSAO")
    }
    
    func createFXAAEffect(threshold: Float) -> Effect {
        return Effect(name: "FXAA")
    }
    
    func createColorGradingEffect(exposure: Float, contrast: Float, saturation: Float, colorFilter: SIMD3<Float>) -> Effect {
        return Effect(name: "Color Grading")
    }
}

// Supporting structures
struct Material {
    let type: String
    let baseColor: SIMD3<Float>
    let metallic: Float
    let roughness: Float
}

struct Light {
    let type: String
    let color: SIMD3<Float>
    let intensity: Float
}

struct Effect {
    let name: String
}

// Shader cache and variant management
class ShaderCache {
    let device: MTLDevice
    private var modules: [String: AdvancedShaderFramework.ShaderModule] = [:]
    private var compiledFunctions: [String: MTLFunction] = [:]
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func addModule(_ module: AdvancedShaderFramework.ShaderModule) {
        modules[module.identifier] = module
    }
    
    func getOrCompileFunction(
        moduleID: String,
        variant: String?,
        defines: [String: Any],
        optimization: AdvancedShaderFramework.ShaderVariant.OptimizationLevel
    ) -> MTLFunction? {
        
        let key = createCacheKey(moduleID: moduleID, variant: variant, defines: defines)
        
        if let cached = compiledFunctions[key] {
            return cached
        }
        
        // Compile new function
        guard let module = modules[moduleID] else { return nil }
        
        // This would implement the actual compilation logic
        // For now, return nil as placeholder
        return nil
    }
    
    private func createCacheKey(moduleID: String, variant: String?, defines: [String: Any]) -> String {
        return "\(moduleID)_\(variant ?? "default")_\(defines.hashValue)"
    }
}

class ShaderVariantManager {
    let device: MTLDevice
    private var variants: [String: [AdvancedShaderFramework.ShaderVariant]] = [:]
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func registerVariants(for module: AdvancedShaderFramework.ShaderModule) {
        variants[module.identifier] = module.variants
    }
}

// Hash extension for Data
extension Data {
    var sha256: String {
        // Simplified hash - in production use proper SHA256
        return "\(self.hashValue)"
    }
}
```

## Best Practices and Performance Considerations

### Advanced Shader Best Practices

1. **Modular Design**: Create reusable shader modules with clear interfaces
2. **Dynamic Compilation**: Generate shaders based on runtime requirements
3. **Variant Management**: Systematically manage shader variants for different scenarios
4. **Performance Profiling**: Continuously profile shader performance across devices
5. **Documentation**: Maintain comprehensive documentation for complex shader systems

### Common Advanced Pitfalls

1. **Over-Engineering**: Don't create complex systems where simple shaders suffice
2. **Compilation Overhead**: Balance dynamic compilation with runtime performance
3. **Memory Usage**: Monitor memory usage of large shader variant libraries
4. **Debugging Complexity**: Complex generated shaders can be difficult to debug
5. **Cross-Platform Compatibility**: Ensure generated shaders work across all target devices

## Conclusion

Advanced shader techniques in Metal enable the creation of sophisticated visual effects and optimized rendering pipelines. This lesson covered professional-level approaches to shader architecture, dynamic generation, and procedural content creation.

Key takeaways:
- Complex shader systems require careful architectural planning
- Dynamic shader generation enables runtime optimization
- Procedural generation techniques can create rich content efficiently
- Professional shader development demands comprehensive tooling and debugging support
- Performance optimization must be balanced with maintainability

The advanced shader system demonstrates industry-standard approaches to managing complex graphics programming challenges. Tomorrow, we'll conclude our Metal journey with a comprehensive capstone project that integrates all the advanced techniques we've learned.