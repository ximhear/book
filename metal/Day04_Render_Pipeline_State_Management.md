# Day 4: 렌더 파이프라인과 상태 관리

## 학습 목표
- Metal 렌더 파이프라인의 구조와 동작 원리 이해
- Pipeline State Object(PSO) 생성과 관리 방법 학습
- 렌더 패스 디스크립터와 렌더 타겟 설정 습득
- 블렌딩, 깊이 테스트, 스텐실 테스트 상태 관리
- 효율적인 상태 변경과 성능 최적화 기법

---

## 1. Metal 렌더 파이프라인 이해

### 1.1 렌더 파이프라인 개요

Metal의 렌더 파이프라인은 3D 장면을 2D 이미지로 변환하는 일련의 과정입니다:

```
정점 데이터 입력
    ↓
입력 어셈블러 (Input Assembler)
    ↓
버텍스 셰이더 (Vertex Shader)
    ↓
테셀레이션 (Tessellation) - 선택사항
    ↓
지오메트리 셰이더 (Geometry Shader) - Metal에서 미지원
    ↓
래스터화 (Rasterization)
    ↓
프래그먼트 셰이더 (Fragment Shader)
    ↓
출력 병합 (Output Merger)
    ↓
프레임버퍼
```

### 1.2 Metal 파이프라인의 특징

**고정 기능 단계:**
- 입력 어셈블러: 정점 데이터 구성
- 래스터화: 프리미티브를 픽셀로 변환
- 출력 병합: 블렌딩과 깊이/스텐실 테스트

**프로그래머블 단계:**
- 버텍스 셰이더: 정점별 연산
- 프래그먼트 셰이더: 픽셀별 연산
- 컴퓨트 셰이더: 범용 병렬 컴퓨팅

### 1.3 파이프라인 상태의 중요성

```swift
// 파이프라인 상태는 렌더링 품질과 성능에 직접 영향
// 잘못된 상태 설정의 예
let badPipeline = MTLRenderPipelineDescriptor()
badPipeline.colorAttachments[0].pixelFormat = .invalid  // 🚫 잘못된 픽셀 포맷
badPipeline.vertexFunction = nil  // 🚫 셰이더 누락

// 올바른 상태 설정의 예
let goodPipeline = MTLRenderPipelineDescriptor()
goodPipeline.colorAttachments[0].pixelFormat = .bgra8Unorm
goodPipeline.vertexFunction = vertexShader
goodPipeline.fragmentFunction = fragmentShader
```

---

## 2. Pipeline State Object (PSO) 생성

### 2.1 MTLRenderPipelineDescriptor 구성

```swift
import Metal

class PipelineManager {
    private let device: MTLDevice
    private var pipelineCache: [String: MTLRenderPipelineState] = [:]
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func createBasicPipeline(vertexFunction: MTLFunction,
                           fragmentFunction: MTLFunction,
                           pixelFormat: MTLPixelFormat) throws -> MTLRenderPipelineState {
        
        let descriptor = MTLRenderPipelineDescriptor()
        
        // 셰이더 함수 설정
        descriptor.vertexFunction = vertexFunction
        descriptor.fragmentFunction = fragmentFunction
        
        // 컬러 어태치먼트 설정
        descriptor.colorAttachments[0].pixelFormat = pixelFormat
        descriptor.colorAttachments[0].isBlendingEnabled = false
        
        // 깊이 스텐실 설정
        descriptor.depthAttachmentPixelFormat = .depth32Float
        descriptor.stencilAttachmentPixelFormat = .stencil8
        
        // 멀티샘플링 설정
        descriptor.sampleCount = 1
        
        // 파이프라인 생성
        return try device.makeRenderPipelineState(descriptor: descriptor)
    }
}
```

### 2.2 정점 디스크립터 설정

```swift
extension PipelineManager {
    func createVertexDescriptor() -> MTLVertexDescriptor {
        let vertexDescriptor = MTLVertexDescriptor()
        
        // 위치 속성 (attribute 0)
        vertexDescriptor.attributes[0].format = .float3
        vertexDescriptor.attributes[0].offset = 0
        vertexDescriptor.attributes[0].bufferIndex = 0
        
        // 법선 속성 (attribute 1)
        vertexDescriptor.attributes[1].format = .float3
        vertexDescriptor.attributes[1].offset = MemoryLayout<SIMD3<Float>>.stride
        vertexDescriptor.attributes[1].bufferIndex = 0
        
        // 텍스처 좌표 속성 (attribute 2)
        vertexDescriptor.attributes[2].format = .float2
        vertexDescriptor.attributes[2].offset = MemoryLayout<SIMD3<Float>>.stride * 2
        vertexDescriptor.attributes[2].bufferIndex = 0
        
        // 색상 속성 (attribute 3)
        vertexDescriptor.attributes[3].format = .float4
        vertexDescriptor.attributes[3].offset = MemoryLayout<SIMD3<Float>>.stride * 2 + MemoryLayout<SIMD2<Float>>.stride
        vertexDescriptor.attributes[3].bufferIndex = 0
        
        // 버퍼 레이아웃 설정
        let vertexSize = MemoryLayout<SIMD3<Float>>.stride * 2 + 
                        MemoryLayout<SIMD2<Float>>.stride + 
                        MemoryLayout<SIMD4<Float>>.stride
        
        vertexDescriptor.layouts[0].stride = vertexSize
        vertexDescriptor.layouts[0].stepRate = 1
        vertexDescriptor.layouts[0].stepFunction = .perVertex
        
        return vertexDescriptor
    }
    
    func createAdvancedPipeline(with vertexDescriptor: MTLVertexDescriptor) throws -> MTLRenderPipelineState {
        let descriptor = MTLRenderPipelineDescriptor()
        
        // 이전 설정들...
        descriptor.vertexDescriptor = vertexDescriptor
        
        // 래스터화 상태
        descriptor.rasterSampleCount = 4  // 4x MSAA
        descriptor.alphaToCoverageEnabled = true
        descriptor.alphaToOneEnabled = false
        
        return try device.makeRenderPipelineState(descriptor: descriptor)
    }
}
```

### 2.3 파이프라인 캐싱과 재사용

```swift
extension PipelineManager {
    func getCachedPipeline(key: String,
                          creator: () throws -> MTLRenderPipelineState) throws -> MTLRenderPipelineState {
        if let cached = pipelineCache[key] {
            return cached
        }
        
        let pipeline = try creator()
        pipelineCache[key] = pipeline
        return pipeline
    }
    
    func preloadCommonPipelines() {
        // 자주 사용되는 파이프라인들을 미리 로드
        Task {
            do {
                let _ = try getCachedPipeline(key: "solid") {
                    return try createSolidPipeline()
                }
                
                let _ = try getCachedPipeline(key: "textured") {
                    return try createTexturedPipeline()
                }
                
                let _ = try getCachedPipeline(key: "lit") {
                    return try createLitPipeline()
                }
            } catch {
                print("Pipeline preloading failed: \(error)")
            }
        }
    }
}
```

---

## 3. 렌더 패스와 타겟 관리

### 3.1 MTLRenderPassDescriptor 구성

```swift
class RenderPassManager {
    private let device: MTLDevice
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func createBasicRenderPass(colorTexture: MTLTexture,
                              depthTexture: MTLTexture) -> MTLRenderPassDescriptor {
        let renderPassDescriptor = MTLRenderPassDescriptor()
        
        // 컬러 어태치먼트 설정
        renderPassDescriptor.colorAttachments[0].texture = colorTexture
        renderPassDescriptor.colorAttachments[0].loadAction = .clear
        renderPassDescriptor.colorAttachments[0].storeAction = .store
        renderPassDescriptor.colorAttachments[0].clearColor = MTLClearColor(
            red: 0.0, green: 0.2, blue: 0.4, alpha: 1.0
        )
        
        // 깊이 어태치먼트 설정
        renderPassDescriptor.depthAttachment.texture = depthTexture
        renderPassDescriptor.depthAttachment.loadAction = .clear
        renderPassDescriptor.depthAttachment.storeAction = .store
        renderPassDescriptor.depthAttachment.clearDepth = 1.0
        
        return renderPassDescriptor
    }
    
    func createMRTRenderPass(colorTextures: [MTLTexture],
                           depthTexture: MTLTexture) -> MTLRenderPassDescriptor {
        let renderPassDescriptor = MTLRenderPassDescriptor()
        
        // 다중 렌더 타겟 설정
        for (index, texture) in colorTextures.enumerated() {
            guard index < 8 else { break }  // Metal은 최대 8개 MRT 지원
            
            renderPassDescriptor.colorAttachments[index].texture = texture
            renderPassDescriptor.colorAttachments[index].loadAction = .clear
            renderPassDescriptor.colorAttachments[index].storeAction = .store
            
            // 각 타겟별로 다른 클리어 색상
            switch index {
            case 0:  // Albedo
                renderPassDescriptor.colorAttachments[index].clearColor = MTLClearColor(red: 0, green: 0, blue: 0, alpha: 1)
            case 1:  // Normal
                renderPassDescriptor.colorAttachments[index].clearColor = MTLClearColor(red: 0.5, green: 0.5, blue: 1, alpha: 1)
            case 2:  // Material
                renderPassDescriptor.colorAttachments[index].clearColor = MTLClearColor(red: 0, green: 0, blue: 0, alpha: 1)
            default:
                renderPassDescriptor.colorAttachments[index].clearColor = MTLClearColor(red: 0, green: 0, blue: 0, alpha: 0)
            }
        }
        
        renderPassDescriptor.depthAttachment.texture = depthTexture
        renderPassDescriptor.depthAttachment.loadAction = .clear
        renderPassDescriptor.depthAttachment.storeAction = .store
        renderPassDescriptor.depthAttachment.clearDepth = 1.0
        
        return renderPassDescriptor
    }
}
```

### 3.2 렌더 타겟 생성과 관리

```swift
extension RenderPassManager {
    func createRenderTargets(width: Int, height: Int) -> (color: MTLTexture, depth: MTLTexture) {
        
        // 컬러 텍스처 생성
        let colorDescriptor = MTLTextureDescriptor.texture2DDescriptor(
            pixelFormat: .bgra8Unorm,
            width: width,
            height: height,
            mipmapped: false
        )
        colorDescriptor.usage = [.renderTarget, .shaderRead]
        colorDescriptor.storageMode = .private
        
        guard let colorTexture = device.makeTexture(descriptor: colorDescriptor) else {
            fatalError("Failed to create color texture")
        }
        
        // 깊이 텍스처 생성
        let depthDescriptor = MTLTextureDescriptor.texture2DDescriptor(
            pixelFormat: .depth32Float,
            width: width,
            height: height,
            mipmapped: false
        )
        depthDescriptor.usage = [.renderTarget, .shaderRead]
        depthDescriptor.storageMode = .private
        
        guard let depthTexture = device.makeTexture(descriptor: depthDescriptor) else {
            fatalError("Failed to create depth texture")
        }
        
        return (colorTexture, depthTexture)
    }
    
    func createMSAARenderTargets(width: Int, height: Int, sampleCount: Int) -> (color: MTLTexture, colorResolve: MTLTexture, depth: MTLTexture) {
        
        // MSAA 컬러 텍스처
        let msaaColorDescriptor = MTLTextureDescriptor.texture2DDescriptor(
            pixelFormat: .bgra8Unorm,
            width: width,
            height: height,
            mipmapped: false
        )
        msaaColorDescriptor.textureType = .type2DMultisample
        msaaColorDescriptor.sampleCount = sampleCount
        msaaColorDescriptor.usage = .renderTarget
        msaaColorDescriptor.storageMode = .private
        
        let msaaColorTexture = device.makeTexture(descriptor: msaaColorDescriptor)!
        
        // 리졸브 텍스처
        let resolveDescriptor = MTLTextureDescriptor.texture2DDescriptor(
            pixelFormat: .bgra8Unorm,
            width: width,
            height: height,
            mipmapped: false
        )
        resolveDescriptor.usage = [.renderTarget, .shaderRead]
        resolveDescriptor.storageMode = .private
        
        let resolveTexture = device.makeTexture(descriptor: resolveDescriptor)!
        
        // MSAA 깊이 텍스처
        let msaaDepthDescriptor = MTLTextureDescriptor.texture2DDescriptor(
            pixelFormat: .depth32Float,
            width: width,
            height: height,
            mipmapped: false
        )
        msaaDepthDescriptor.textureType = .type2DMultisample
        msaaDepthDescriptor.sampleCount = sampleCount
        msaaDepthDescriptor.usage = .renderTarget
        msaaDepthDescriptor.storageMode = .private
        
        let msaaDepthTexture = device.makeTexture(descriptor: msaaDepthDescriptor)!
        
        return (msaaColorTexture, resolveTexture, msaaDepthTexture)
    }
}
```

---

## 4. 깊이 스텐실 상태 관리

### 4.1 MTLDepthStencilState 생성

```swift
class DepthStencilManager {
    private let device: MTLDevice
    private var stateCache: [String: MTLDepthStencilState] = [:]
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func createDepthTestState() -> MTLDepthStencilState? {
        let descriptor = MTLDepthStencilDescriptor()
        
        // 깊이 테스트 활성화
        descriptor.depthCompareFunction = .lessEqual
        descriptor.isDepthWriteEnabled = true
        
        return device.makeDepthStencilState(descriptor: descriptor)
    }
    
    func createDepthOnlyState() -> MTLDepthStencilState? {
        let descriptor = MTLDepthStencilDescriptor()
        
        // 깊이 테스트만 하고 쓰기는 비활성화
        descriptor.depthCompareFunction = .lessEqual
        descriptor.isDepthWriteEnabled = false
        
        return device.makeDepthStencilState(descriptor: descriptor)
    }
    
    func createStencilMaskState(maskValue: UInt32) -> MTLDepthStencilState? {
        let descriptor = MTLDepthStencilDescriptor()
        
        // 깊이 테스트 설정
        descriptor.depthCompareFunction = .lessEqual
        descriptor.isDepthWriteEnabled = true
        
        // 스텐실 테스트 설정
        descriptor.frontFaceStencil.stencilCompareFunction = .always
        descriptor.frontFaceStencil.stencilFailureOperation = .keep
        descriptor.frontFaceStencil.depthFailureOperation = .keep
        descriptor.frontFaceStencil.depthStencilPassOperation = .replace
        descriptor.frontFaceStencil.writeMask = 0xFF
        descriptor.frontFaceStencil.readMask = 0xFF
        
        descriptor.backFaceStencil = descriptor.frontFaceStencil
        
        return device.makeDepthStencilState(descriptor: descriptor)
    }
}
```

### 4.2 고급 스텐실 기법

```swift
extension DepthStencilManager {
    // 그림자 볼륨을 위한 스텐실 상태
    func createShadowVolumeStates() -> (increment: MTLDepthStencilState?, decrement: MTLDepthStencilState?) {
        
        // 전면 삼각형용 (스텐실 증가)
        let incrementDescriptor = MTLDepthStencilDescriptor()
        incrementDescriptor.depthCompareFunction = .lessEqual
        incrementDescriptor.isDepthWriteEnabled = false
        
        incrementDescriptor.frontFaceStencil.stencilCompareFunction = .always
        incrementDescriptor.frontFaceStencil.stencilFailureOperation = .keep
        incrementDescriptor.frontFaceStencil.depthFailureOperation = .incrementWrap
        incrementDescriptor.frontFaceStencil.depthStencilPassOperation = .keep
        
        let incrementState = device.makeDepthStencilState(descriptor: incrementDescriptor)
        
        // 후면 삼각형용 (스텐실 감소)
        let decrementDescriptor = MTLDepthStencilDescriptor()
        decrementDescriptor.depthCompareFunction = .lessEqual
        decrementDescriptor.isDepthWriteEnabled = false
        
        decrementDescriptor.frontFaceStencil.stencilCompareFunction = .always
        decrementDescriptor.frontFaceStencil.stencilFailureOperation = .keep
        decrementDescriptor.frontFaceStencil.depthFailureOperation = .decrementWrap
        decrementDescriptor.frontFaceStencil.depthStencilPassOperation = .keep
        
        let decrementState = device.makeDepthStencilState(descriptor: decrementDescriptor)
        
        return (incrementState, decrementState)
    }
    
    // 아웃라인 렌더링을 위한 스텐실 상태
    func createOutlineStates() -> (write: MTLDepthStencilState?, test: MTLDepthStencilState?) {
        
        // 오브젝트 렌더링 (스텐실에 마스크 쓰기)
        let writeDescriptor = MTLDepthStencilDescriptor()
        writeDescriptor.depthCompareFunction = .lessEqual
        writeDescriptor.isDepthWriteEnabled = true
        
        writeDescriptor.frontFaceStencil.stencilCompareFunction = .always
        writeDescriptor.frontFaceStencil.stencilFailureOperation = .replace
        writeDescriptor.frontFaceStencil.depthFailureOperation = .replace
        writeDescriptor.frontFaceStencil.depthStencilPassOperation = .replace
        writeDescriptor.frontFaceStencil.writeMask = 0xFF
        
        let writeState = device.makeDepthStencilState(descriptor: writeDescriptor)
        
        // 아웃라인 렌더링 (스텐실 테스트)
        let testDescriptor = MTLDepthStencilDescriptor()
        testDescriptor.depthCompareFunction = .always
        testDescriptor.isDepthWriteEnabled = false
        
        testDescriptor.frontFaceStencil.stencilCompareFunction = .equal
        testDescriptor.frontFaceStencil.stencilFailureOperation = .keep
        testDescriptor.frontFaceStencil.depthFailureOperation = .keep
        testDescriptor.frontFaceStencil.depthStencilPassOperation = .keep
        testDescriptor.frontFaceStencil.readMask = 0xFF
        
        let testState = device.makeDepthStencilState(descriptor: testDescriptor)
        
        return (writeState, testState)
    }
}
```

---

## 5. 블렌딩 상태 관리

### 5.1 기본 블렌딩 모드

```swift
class BlendStateManager {
    
    static func configureAlphaBlending(_ attachment: MTLRenderPipelineColorAttachmentDescriptor) {
        attachment.isBlendingEnabled = true
        
        // 소스 블렌딩 (새로 그려지는 픽셀)
        attachment.sourceRGBBlendFactor = .sourceAlpha
        attachment.sourceAlphaBlendFactor = .sourceAlpha
        
        // 대상 블렌딩 (기존 픽셀)
        attachment.destinationRGBBlendFactor = .oneMinusSourceAlpha
        attachment.destinationAlphaBlendFactor = .oneMinusSourceAlpha
        
        // 블렌딩 연산
        attachment.rgbBlendOperation = .add
        attachment.alphaBlendOperation = .add
    }
    
    static func configureAdditiveBlending(_ attachment: MTLRenderPipelineColorAttachmentDescriptor) {
        attachment.isBlendingEnabled = true
        
        attachment.sourceRGBBlendFactor = .sourceAlpha
        attachment.sourceAlphaBlendFactor = .zero
        
        attachment.destinationRGBBlendFactor = .one
        attachment.destinationAlphaBlendFactor = .one
        
        attachment.rgbBlendOperation = .add
        attachment.alphaBlendOperation = .add
    }
    
    static func configureMultiplicativeBlending(_ attachment: MTLRenderPipelineColorAttachmentDescriptor) {
        attachment.isBlendingEnabled = true
        
        attachment.sourceRGBBlendFactor = .destinationColor
        attachment.sourceAlphaBlendFactor = .destinationAlpha
        
        attachment.destinationRGBBlendFactor = .zero
        attachment.destinationAlphaBlendFactor = .zero
        
        attachment.rgbBlendOperation = .add
        attachment.alphaBlendOperation = .add
    }
    
    static func configureScreenBlending(_ attachment: MTLRenderPipelineColorAttachmentDescriptor) {
        attachment.isBlendingEnabled = true
        
        // Screen: 1 - (1-src) * (1-dst)
        attachment.sourceRGBBlendFactor = .oneMinusDestinationColor
        attachment.sourceAlphaBlendFactor = .oneMinusDestinationAlpha
        
        attachment.destinationRGBBlendFactor = .one
        attachment.destinationAlphaBlendFactor = .one
        
        attachment.rgbBlendOperation = .add
        attachment.alphaBlendOperation = .add
    }
}
```

### 5.2 고급 블렌딩 기법

```swift
extension BlendStateManager {
    static func configurePremultipliedAlpha(_ attachment: MTLRenderPipelineColorAttachmentDescriptor) {
        // 프리멀티플라이된 알파 블렌딩
        attachment.isBlendingEnabled = true
        
        attachment.sourceRGBBlendFactor = .one
        attachment.sourceAlphaBlendFactor = .sourceAlpha
        
        attachment.destinationRGBBlendFactor = .oneMinusSourceAlpha
        attachment.destinationAlphaBlendFactor = .oneMinusSourceAlpha
        
        attachment.rgbBlendOperation = .add
        attachment.alphaBlendOperation = .add
    }
    
    static func configureDualSourceBlending(_ attachment: MTLRenderPipelineColorAttachmentDescriptor) {
        // 듀얼 소스 블렌딩 (고급 기법)
        attachment.isBlendingEnabled = true
        
        attachment.sourceRGBBlendFactor = .source1Color
        attachment.sourceAlphaBlendFactor = .source1Alpha
        
        attachment.destinationRGBBlendFactor = .oneMinusSource1Color
        attachment.destinationAlphaBlendFactor = .oneMinusSource1Alpha
        
        attachment.rgbBlendOperation = .add
        attachment.alphaBlendOperation = .add
    }
    
    static func configureColorMask(_ attachment: MTLRenderPipelineColorAttachmentDescriptor, 
                                  mask: MTLColorWriteMask) {
        // 특정 색상 채널만 쓰기
        attachment.writeMask = mask
    }
}
```

---

## 6. 렌더링 상태 최적화

### 6.1 상태 변경 최소화

```swift
class RenderStateOptimizer {
    private var currentPipelineState: MTLRenderPipelineState?
    private var currentDepthStencilState: MTLDepthStencilState?
    private var currentCullMode: MTLCullMode = .none
    private var currentFrontFacing: MTLWinding = .clockwise
    
    func optimizedSetPipelineState(_ renderEncoder: MTLRenderCommandEncoder,
                                  pipelineState: MTLRenderPipelineState) {
        guard currentPipelineState !== pipelineState else { return }
        
        renderEncoder.setRenderPipelineState(pipelineState)
        currentPipelineState = pipelineState
    }
    
    func optimizedSetDepthStencilState(_ renderEncoder: MTLRenderCommandEncoder,
                                      depthStencilState: MTLDepthStencilState?) {
        guard currentDepthStencilState !== depthStencilState else { return }
        
        renderEncoder.setDepthStencilState(depthStencilState)
        currentDepthStencilState = depthStencilState
    }
    
    func optimizedSetCullMode(_ renderEncoder: MTLRenderCommandEncoder,
                             cullMode: MTLCullMode) {
        guard currentCullMode != cullMode else { return }
        
        renderEncoder.setCullMode(cullMode)
        currentCullMode = cullMode
    }
    
    func optimizedSetFrontFacing(_ renderEncoder: MTLRenderCommandEncoder,
                                frontFacing: MTLWinding) {
        guard currentFrontFacing != frontFacing else { return }
        
        renderEncoder.setFrontFacing(frontFacing)
        currentFrontFacing = frontFacing
    }
    
    func reset() {
        currentPipelineState = nil
        currentDepthStencilState = nil
        currentCullMode = .none
        currentFrontFacing = .clockwise
    }
}
```

### 6.2 파이프라인 상태 캐싱

```swift
class PipelineStateCache {
    private let device: MTLDevice
    private var cache: [PipelineKey: MTLRenderPipelineState] = [:]
    
    struct PipelineKey: Hashable {
        let vertexShader: String
        let fragmentShader: String
        let pixelFormat: MTLPixelFormat
        let depthFormat: MTLPixelFormat
        let sampleCount: Int
        let blendEnabled: Bool
        let depthTestEnabled: Bool
        
        func hash(into hasher: inout Hasher) {
            hasher.combine(vertexShader)
            hasher.combine(fragmentShader)
            hasher.combine(pixelFormat.rawValue)
            hasher.combine(depthFormat.rawValue)
            hasher.combine(sampleCount)
            hasher.combine(blendEnabled)
            hasher.combine(depthTestEnabled)
        }
    }
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func getPipelineState(for key: PipelineKey,
                         creator: () throws -> MTLRenderPipelineState) throws -> MTLRenderPipelineState {
        if let cached = cache[key] {
            return cached
        }
        
        let pipelineState = try creator()
        cache[key] = pipelineState
        return pipelineState
    }
    
    func preloadVariants() {
        // 일반적으로 사용되는 파이프라인 변형들을 미리 생성
        let commonVariants: [(String, String)] = [
            ("basic_vertex", "solid_fragment"),
            ("basic_vertex", "textured_fragment"),
            ("lit_vertex", "lit_fragment"),
            ("skinned_vertex", "lit_fragment")
        ]
        
        Task {
            for (vertex, fragment) in commonVariants {
                let key = PipelineKey(
                    vertexShader: vertex,
                    fragmentShader: fragment,
                    pixelFormat: .bgra8Unorm,
                    depthFormat: .depth32Float,
                    sampleCount: 1,
                    blendEnabled: false,
                    depthTestEnabled: true
                )
                
                do {
                    let _ = try getPipelineState(for: key) {
                        return try createPipelineState(key: key)
                    }
                } catch {
                    print("Failed to preload pipeline variant: \(error)")
                }
            }
        }
    }
    
    private func createPipelineState(key: PipelineKey) throws -> MTLRenderPipelineState {
        // 실제 파이프라인 상태 생성 로직
        let descriptor = MTLRenderPipelineDescriptor()
        // ... 설정 코드 ...
        return try device.makeRenderPipelineState(descriptor: descriptor)
    }
}
```

---

## 7. 다중 패스 렌더링

### 7.1 지연 렌더링 (Deferred Rendering)

```swift
class DeferredRenderer {
    private let device: MTLDevice
    private let gBufferPipeline: MTLRenderPipelineState
    private let lightingPipeline: MTLRenderPipelineState
    
    // G-Buffer 텍스처들
    private var albedoTexture: MTLTexture!
    private var normalTexture: MTLTexture!
    private var materialTexture: MTLTexture!
    private var depthTexture: MTLTexture!
    
    init(device: MTLDevice) throws {
        self.device = device
        self.gBufferPipeline = try Self.createGBufferPipeline(device: device)
        self.lightingPipeline = try Self.createLightingPipeline(device: device)
    }
    
    func render(commandBuffer: MTLCommandBuffer, scene: Scene) {
        // 1단계: G-Buffer 패스
        renderGBuffer(commandBuffer: commandBuffer, scene: scene)
        
        // 2단계: 라이팅 패스
        renderLighting(commandBuffer: commandBuffer, scene: scene)
    }
    
    private func renderGBuffer(commandBuffer: MTLCommandBuffer, scene: Scene) {
        let renderPassDescriptor = MTLRenderPassDescriptor()
        
        // MRT 설정
        renderPassDescriptor.colorAttachments[0].texture = albedoTexture
        renderPassDescriptor.colorAttachments[0].loadAction = .clear
        renderPassDescriptor.colorAttachments[0].storeAction = .store
        
        renderPassDescriptor.colorAttachments[1].texture = normalTexture
        renderPassDescriptor.colorAttachments[1].loadAction = .clear
        renderPassDescriptor.colorAttachments[1].storeAction = .store
        
        renderPassDescriptor.colorAttachments[2].texture = materialTexture
        renderPassDescriptor.colorAttachments[2].loadAction = .clear
        renderPassDescriptor.colorAttachments[2].storeAction = .store
        
        renderPassDescriptor.depthAttachment.texture = depthTexture
        renderPassDescriptor.depthAttachment.loadAction = .clear
        renderPassDescriptor.depthAttachment.storeAction = .store
        
        guard let renderEncoder = commandBuffer.makeRenderCommandEncoder(descriptor: renderPassDescriptor) else {
            return
        }
        
        renderEncoder.setRenderPipelineState(gBufferPipeline)
        
        // 지오메트리 렌더링
        for object in scene.objects {
            renderObject(encoder: renderEncoder, object: object)
        }
        
        renderEncoder.endEncoding()
    }
    
    private func renderLighting(commandBuffer: MTLCommandBuffer, scene: Scene) {
        // 라이팅 패스 구현...
    }
    
    static func createGBufferPipeline(device: MTLDevice) throws -> MTLRenderPipelineState {
        let descriptor = MTLRenderPipelineDescriptor()
        
        // G-Buffer 셰이더 설정
        let library = device.makeDefaultLibrary()
        descriptor.vertexFunction = library?.makeFunction(name: "gbuffer_vertex")
        descriptor.fragmentFunction = library?.makeFunction(name: "gbuffer_fragment")
        
        // MRT 설정
        descriptor.colorAttachments[0].pixelFormat = .rgba8Unorm    // Albedo
        descriptor.colorAttachments[1].pixelFormat = .rgba16Float   // Normal + Depth
        descriptor.colorAttachments[2].pixelFormat = .rgba8Unorm    // Material Properties
        
        descriptor.depthAttachmentPixelFormat = .depth32Float
        
        return try device.makeRenderPipelineState(descriptor: descriptor)
    }
    
    static func createLightingPipeline(device: MTLDevice) throws -> MTLRenderPipelineState {
        let descriptor = MTLRenderPipelineDescriptor()
        
        let library = device.makeDefaultLibrary()
        descriptor.vertexFunction = library?.makeFunction(name: "fullscreen_vertex")
        descriptor.fragmentFunction = library?.makeFunction(name: "deferred_lighting_fragment")
        
        descriptor.colorAttachments[0].pixelFormat = .bgra8Unorm
        
        return try device.makeRenderPipelineState(descriptor: descriptor)
    }
}
```

### 7.2 전방 렌더링 플러스 (Forward+)

```swift
class ForwardPlusRenderer {
    private let device: MTLDevice
    private let depthPrepassPipeline: MTLRenderPipelineState
    private let lightCullingPipeline: MTLComputePipelineState
    private let shadingPipeline: MTLRenderPipelineState
    
    private var depthBuffer: MTLTexture!
    private var lightListBuffer: MTLBuffer!
    private var visibleLightIndicesBuffer: MTLBuffer!
    
    init(device: MTLDevice) throws {
        self.device = device
        self.depthPrepassPipeline = try Self.createDepthPrepassPipeline(device: device)
        self.lightCullingPipeline = try Self.createLightCullingPipeline(device: device)
        self.shadingPipeline = try Self.createShadingPipeline(device: device)
    }
    
    func render(commandBuffer: MTLCommandBuffer, scene: Scene) {
        // 1단계: 깊이 프리패스
        depthPrepass(commandBuffer: commandBuffer, scene: scene)
        
        // 2단계: 라이트 컬링
        lightCulling(commandBuffer: commandBuffer, scene: scene)
        
        // 3단계: 셰이딩
        shading(commandBuffer: commandBuffer, scene: scene)
    }
    
    private func depthPrepass(commandBuffer: MTLCommandBuffer, scene: Scene) {
        // 깊이만 렌더링하는 패스
    }
    
    private func lightCulling(commandBuffer: MTLCommandBuffer, scene: Scene) {
        // 컴퓨트 셰이더로 타일별 라이트 컬링
    }
    
    private func shading(commandBuffer: MTLCommandBuffer, scene: Scene) {
        // 최종 셰이딩 패스
    }
}
```

---

## 8. 실습 프로젝트: 렌더링 엔진 구축

### 8.1 기본 렌더러 클래스

```swift
import Metal
import MetalKit

class BasicRenderer: NSObject, MTKViewDelegate {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    
    // 파이프라인과 상태 관리자들
    private let pipelineManager: PipelineManager
    private let renderPassManager: RenderPassManager
    private let depthStencilManager: DepthStencilManager
    private let stateOptimizer: RenderStateOptimizer
    
    // 렌더 타겟들
    private var colorTexture: MTLTexture?
    private var depthTexture: MTLTexture?
    
    // 렌더링 상태들
    private var basicPipeline: MTLRenderPipelineState!
    private var depthState: MTLDepthStencilState!
    
    init(device: MTLDevice) {
        self.device = device
        self.commandQueue = device.makeCommandQueue()!
        
        self.pipelineManager = PipelineManager(device: device)
        self.renderPassManager = RenderPassManager(device: device)
        self.depthStencilManager = DepthStencilManager(device: device)
        self.stateOptimizer = RenderStateOptimizer()
        
        super.init()
        
        setupRenderStates()
    }
    
    private func setupRenderStates() {
        do {
            let library = device.makeDefaultLibrary()
            let vertexFunction = library?.makeFunction(name: "basic_vertex")
            let fragmentFunction = library?.makeFunction(name: "basic_fragment")
            
            basicPipeline = try pipelineManager.createBasicPipeline(
                vertexFunction: vertexFunction!,
                fragmentFunction: fragmentFunction!,
                pixelFormat: .bgra8Unorm
            )
            
            depthState = depthStencilManager.createDepthTestState()
            
        } catch {
            fatalError("Failed to create render states: \(error)")
        }
    }
    
    // MARK: - MTKViewDelegate
    
    func mtkView(_ view: MTKView, drawableSizeWillChange size: CGSize) {
        let (color, depth) = renderPassManager.createRenderTargets(
            width: Int(size.width),
            height: Int(size.height)
        )
        
        colorTexture = color
        depthTexture = depth
    }
    
    func draw(in view: MTKView) {
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return }
        guard let drawable = view.currentDrawable else { return }
        
        let renderPassDescriptor = MTLRenderPassDescriptor()
        renderPassDescriptor.colorAttachments[0].texture = drawable.texture
        renderPassDescriptor.colorAttachments[0].loadAction = .clear
        renderPassDescriptor.colorAttachments[0].clearColor = MTLClearColor(red: 0.2, green: 0.3, blue: 0.5, alpha: 1.0)
        renderPassDescriptor.colorAttachments[0].storeAction = .store
        
        if let depthTexture = depthTexture {
            renderPassDescriptor.depthAttachment.texture = depthTexture
            renderPassDescriptor.depthAttachment.loadAction = .clear
            renderPassDescriptor.depthAttachment.clearDepth = 1.0
            renderPassDescriptor.depthAttachment.storeAction = .dontCare
        }
        
        guard let renderEncoder = commandBuffer.makeRenderCommandEncoder(descriptor: renderPassDescriptor) else {
            return
        }
        
        // 렌더링 상태 설정
        stateOptimizer.optimizedSetPipelineState(renderEncoder, pipelineState: basicPipeline)
        stateOptimizer.optimizedSetDepthStencilState(renderEncoder, depthStencilState: depthState)
        
        // 실제 렌더링은 여기에 구현
        renderScene(encoder: renderEncoder)
        
        renderEncoder.endEncoding()
        
        commandBuffer.present(drawable)
        commandBuffer.commit()
        
        // 다음 프레임을 위해 상태 리셋
        stateOptimizer.reset()
    }
    
    private func renderScene(encoder: MTLRenderCommandEncoder) {
        // 여기에 실제 오브젝트들을 렌더링하는 코드 구현
    }
}
```

### 8.2 멀티패스 렌더러

```swift
class MultipassRenderer: BasicRenderer {
    
    private var shadowMapTexture: MTLTexture!
    private var shadowMapPipeline: MTLRenderPipelineState!
    private var shadowDepthState: MTLDepthStencilState!
    
    override func setupRenderStates() {
        super.setupRenderStates()
        
        do {
            // 섀도우 맵 파이프라인 생성
            let library = device.makeDefaultLibrary()
            let shadowVertexFunction = library?.makeFunction(name: "shadow_vertex")
            
            let shadowDescriptor = MTLRenderPipelineDescriptor()
            shadowDescriptor.vertexFunction = shadowVertexFunction
            shadowDescriptor.fragmentFunction = nil  // 깊이만 렌더링
            shadowDescriptor.depthAttachmentPixelFormat = .depth32Float
            
            shadowMapPipeline = try device.makeRenderPipelineState(descriptor: shadowDescriptor)
            shadowDepthState = depthStencilManager.createDepthTestState()
            
            // 섀도우 맵 텍스처 생성
            createShadowMapTexture(size: 1024)
            
        } catch {
            fatalError("Failed to create shadow render states: \(error)")
        }
    }
    
    private func createShadowMapTexture(size: Int) {
        let descriptor = MTLTextureDescriptor.texture2DDescriptor(
            pixelFormat: .depth32Float,
            width: size,
            height: size,
            mipmapped: false
        )
        descriptor.usage = [.renderTarget, .shaderRead]
        descriptor.storageMode = .private
        
        shadowMapTexture = device.makeTexture(descriptor: descriptor)
    }
    
    override func draw(in view: MTKView) {
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return }
        
        // 1단계: 섀도우 맵 렌더링
        renderShadowMap(commandBuffer: commandBuffer)
        
        // 2단계: 메인 렌더링
        renderMainPass(commandBuffer: commandBuffer, view: view)
        
        commandBuffer.commit()
    }
    
    private func renderShadowMap(commandBuffer: MTLCommandBuffer) {
        let shadowRenderPass = MTLRenderPassDescriptor()
        shadowRenderPass.depthAttachment.texture = shadowMapTexture
        shadowRenderPass.depthAttachment.loadAction = .clear
        shadowRenderPass.depthAttachment.clearDepth = 1.0
        shadowRenderPass.depthAttachment.storeAction = .store
        
        guard let shadowEncoder = commandBuffer.makeRenderCommandEncoder(descriptor: shadowRenderPass) else {
            return
        }
        
        stateOptimizer.optimizedSetPipelineState(shadowEncoder, pipelineState: shadowMapPipeline)
        stateOptimizer.optimizedSetDepthStencilState(shadowEncoder, depthStencilState: shadowDepthState)
        
        // 라이트 뷰포인트에서 씬 렌더링
        renderSceneFromLightPOV(encoder: shadowEncoder)
        
        shadowEncoder.endEncoding()
    }
    
    private func renderMainPass(commandBuffer: MTLCommandBuffer, view: MTKView) {
        // 기본 렌더러의 메인 패스 수행
        super.draw(in: view)
    }
    
    private func renderSceneFromLightPOV(encoder: MTLRenderCommandEncoder) {
        // 라이트 관점에서 씬 렌더링
    }
}
```

---

## 9. 성능 최적화 기법

### 9.1 GPU 파이프라인 최적화

```swift
class PerformanceOptimizedRenderer {
    
    // 인스턴스 데이터 배치
    struct InstanceData {
        let transform: simd_float4x4
        let color: simd_float4
    }
    
    private var instanceBuffer: MTLBuffer!
    private var instanceCount: Int = 0
    
    func setupInstancing() {
        let maxInstances = 10000
        let instanceSize = MemoryLayout<InstanceData>.stride
        
        instanceBuffer = device.makeBuffer(
            length: instanceSize * maxInstances,
            options: .storageModeShared
        )
    }
    
    func renderInstanced(encoder: MTLRenderCommandEncoder, 
                        mesh: Mesh, 
                        instances: [InstanceData]) {
        
        // 인스턴스 데이터 업데이트
        let instancePointer = instanceBuffer.contents().bindMemory(
            to: InstanceData.self, 
            capacity: instances.count
        )
        
        for (index, instance) in instances.enumerated() {
            instancePointer[index] = instance
        }
        
        // 버퍼 바인딩
        encoder.setVertexBuffer(mesh.vertexBuffer, offset: 0, index: 0)
        encoder.setVertexBuffer(instanceBuffer, offset: 0, index: 1)
        
        // 인스턴싱 드로우 콜
        encoder.drawIndexedPrimitives(
            type: .triangle,
            indexCount: mesh.indexCount,
            indexType: .uint32,
            indexBuffer: mesh.indexBuffer,
            indexBufferOffset: 0,
            instanceCount: instances.count
        )
    }
}
```

### 9.2 배치 렌더링

```swift
extension PerformanceOptimizedRenderer {
    
    struct RenderBatch {
        let pipeline: MTLRenderPipelineState
        let depthState: MTLDepthStencilState?
        let objects: [RenderObject]
    }
    
    func renderBatched(encoder: MTLRenderCommandEncoder, batches: [RenderBatch]) {
        for batch in batches {
            // 상태 설정 (배치당 한 번만)
            stateOptimizer.optimizedSetPipelineState(encoder, pipelineState: batch.pipeline)
            stateOptimizer.optimizedSetDepthStencilState(encoder, depthStencilState: batch.depthState)
            
            // 배치 내 모든 오브젝트 렌더링
            for object in batch.objects {
                renderObject(encoder: encoder, object: object)
            }
        }
    }
    
    func sortRenderObjects(_ objects: [RenderObject]) -> [RenderBatch] {
        var batches: [String: RenderBatch] = [:]
        
        for object in objects {
            let key = "\(object.pipelineStateID)_\(object.depthStateID)"
            
            if var batch = batches[key] {
                batch.objects.append(object)
                batches[key] = batch
            } else {
                batches[key] = RenderBatch(
                    pipeline: object.pipelineState,
                    depthState: object.depthState,
                    objects: [object]
                )
            }
        }
        
        return Array(batches.values)
    }
}
```

---

## 10. 과제와 연습문제

### 과제 1: 커스텀 블렌딩 모드 (난이도: 초급)

다음 블렌딩 모드들을 구현하세요:
- 소프트 라이트 (Soft Light)
- 컬러 닷지 (Color Dodge)
- 리니어 번 (Linear Burn)

각 모드의 수학적 공식을 이해하고 Metal 블렌딩 상태로 구현하거나 셰이더에서 직접 계산하세요.

### 과제 2: 다중 렌더 타겟 (난이도: 중급)

G-Buffer를 사용한 지연 렌더링 시스템을 구현하세요:
- 알베도, 법선, 재질 속성을 각각 다른 텍스처에 저장
- 풀스크린 패스로 라이팅 계산
- 디버그 모드로 각 G-Buffer 시각화

### 과제 3: 동적 파이프라인 생성 (난이도: 고급)

런타임에 셰이더 변형을 생성하는 시스템을 만드세요:
- 라이트 개수에 따른 셰이더 변형
- 머티리얼 속성에 따른 파이프라인 상태
- 효율적인 캐싱과 재사용 메커니즘

---

## 11. 디버깅과 프로파일링

### 11.1 렌더 패스 디버깅

```swift
class RenderPassDebugger {
    
    static func debugRenderPass(_ descriptor: MTLRenderPassDescriptor) {
        print("=== Render Pass Debug Info ===")
        
        for i in 0..<8 {
            if let attachment = descriptor.colorAttachments[i].texture {
                print("Color Attachment \(i):")
                print("  Texture: \(attachment.width)x\(attachment.height), \(attachment.pixelFormat)")
                print("  Load Action: \(descriptor.colorAttachments[i].loadAction)")
                print("  Store Action: \(descriptor.colorAttachments[i].storeAction)")
            }
        }
        
        if let depthTexture = descriptor.depthAttachment.texture {
            print("Depth Attachment:")
            print("  Texture: \(depthTexture.width)x\(depthTexture.height), \(depthTexture.pixelFormat)")
            print("  Load Action: \(descriptor.depthAttachment.loadAction)")
            print("  Clear Depth: \(descriptor.depthAttachment.clearDepth)")
        }
        
        if let stencilTexture = descriptor.stencilAttachment.texture {
            print("Stencil Attachment:")
            print("  Texture: \(stencilTexture.width)x\(stencilTexture.height), \(stencilTexture.pixelFormat)")
        }
    }
}
```

### 11.2 파이프라인 상태 검증

```swift
class PipelineValidator {
    
    static func validatePipelineDescriptor(_ descriptor: MTLRenderPipelineDescriptor) -> [String] {
        var warnings: [String] = []
        
        // 셰이더 함수 검증
        if descriptor.vertexFunction == nil {
            warnings.append("Missing vertex function")
        }
        
        if descriptor.fragmentFunction == nil {
            warnings.append("Fragment function is nil - depth-only pass?")
        }
        
        // 픽셀 포맷 검증
        for i in 0..<8 {
            let attachment = descriptor.colorAttachments[i]
            if attachment.pixelFormat != .invalid {
                if attachment.isBlendingEnabled {
                    // 블렌딩 설정 검증
                    if attachment.sourceRGBBlendFactor == .zero && 
                       attachment.destinationRGBBlendFactor == .zero {
                        warnings.append("Color attachment \(i): Blending enabled but both factors are zero")
                    }
                }
            }
        }
        
        // 샘플 카운트 검증
        if descriptor.rasterSampleCount > 1 && descriptor.alphaToCoverageEnabled == false {
            warnings.append("MSAA enabled but alpha-to-coverage disabled - potential performance issue")
        }
        
        return warnings
    }
}
```

---

## 12. 다음 단계 준비

### 12.1 Day 5 예고

다음 강의에서 다룰 내용:
- 3D 수학 기초 (벡터, 행렬, 쿼터니언)
- 모델-뷰-프로젝션 변환
- 카메라 시스템 구현
- 좌표계 변환과 공간 변환

### 12.2 추가 학습 자료

**권장 도서:**
- "Real-Time Rendering" - 렌더링 파이프라인 심화
- "GPU Pro" 시리즈 - 고급 렌더링 기법
- "Game Engine Architecture" - 렌더링 엔진 설계

**Apple 공식 문서:**
- Metal Rendering Pipeline Programming Guide
- Metal Best Practices Guide
- Metal Performance Optimization Guide

---

## 요약

Day 4에서는 Metal의 렌더 파이프라인과 상태 관리에 대해 학습했습니다:

1. **파이프라인 구조**: Metal 렌더 파이프라인의 각 단계와 역할
2. **PSO 생성**: 효율적인 파이프라인 상태 객체 관리
3. **렌더 패스**: 렌더 타겟과 다중 패스 렌더링
4. **상태 관리**: 깊이/스텐실, 블렌딩 상태 최적화
5. **성능 최적화**: 상태 변경 최소화와 배치 렌더링
6. **실습**: 멀티패스 렌더러 구현

렌더 파이프라인 상태 관리는 Metal 애플리케이션의 성능에 직접적인 영향을 미치므로, 효율적인 상태 관리 패턴을 익히는 것이 중요합니다. 다음 강의에서는 이러한 파이프라인을 통해 3D 오브젝트를 실제로 변환하고 렌더링하는 방법을 학습하겠습니다.