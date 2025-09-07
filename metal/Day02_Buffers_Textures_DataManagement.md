# Day 2: 버퍼, 텍스처 및 데이터 관리

## 학습 목표
- Metal의 메모리 관리 시스템 이해
- MTLBuffer의 종류와 사용법 학습
- 텍스처 생성, 로딩, 조작 방법 습득
- CPU-GPU 간 데이터 동기화 기법 이해

---

## 1. Metal 메모리 아키텍처 이해

### 1.1 Metal의 메모리 모델

Metal에서는 GPU가 접근할 수 있는 여러 종류의 메모리 공간이 있습니다:

```
📱 Device Memory (디바이스 메모리)
├── Private Storage (GPU 전용)
├── Shared Storage (CPU-GPU 공유)  
├── Managed Storage (동기화 필요)
└── Memoryless Storage (임시 저장)
```

### 1.2 스토리지 모드별 특징

#### Private Storage (.private)
- **용도**: GPU만 접근 가능한 고성능 메모리
- **장점**: 가장 빠른 GPU 접근 속도
- **단점**: CPU에서 직접 접근 불가
- **사용 예**: 중간 연산 결과, GPU 전용 데이터

```swift
let privateBuffer = device.makeBuffer(
    length: dataSize,
    options: .storageModePrivate
)
```

#### Shared Storage (.shared)
- **용도**: CPU와 GPU가 모두 접근 가능
- **장점**: 동기화 불필요, 사용 간편
- **단점**: 상대적으로 느린 속도
- **사용 예**: 정점 데이터, 상수 데이터

```swift
let sharedBuffer = device.makeBuffer(
    bytes: vertexData,
    length: dataSize,
    options: .storageModeShared
)
```

#### Managed Storage (.managed) - macOS 전용
- **용도**: 고성능이 필요한 대용량 데이터
- **장점**: 큰 데이터에 대한 최적화
- **단점**: 수동 동기화 필요
- **사용 예**: 대용량 텍스처, 복잡한 모델 데이터

```swift
// macOS에서만 사용 가능
let managedBuffer = device.makeBuffer(
    length: dataSize,
    options: .storageModeManaged
)

// 수동 동기화 필요
managedBuffer?.didModifyRange(0..<dataSize)
```

### 1.3 메모리 정렬과 성능

GPU는 특정 바이트 정렬을 요구합니다:
- **벡터 데이터**: 16바이트 정렬 (SIMD 최적화)
- **구조체**: 가장 큰 멤버의 크기로 정렬
- **배열**: 요소 크기의 배수로 정렬

```swift
// 잘못된 예 - 정렬되지 않은 구조체
struct BadVertex {
    var position: SIMD3<Float>  // 12바이트
    var color: SIMD4<Float>     // 16바이트
    var textureCoord: SIMD2<Float> // 8바이트
    // 총 36바이트, 비효율적
}

// 올바른 예 - 16바이트 정렬된 구조체  
struct GoodVertex {
    var position: SIMD4<Float>     // 16바이트 (w=1.0)
    var color: SIMD4<Float>        // 16바이트
    var textureCoord: SIMD2<Float> // 8바이트
    var padding: SIMD2<Float>      // 8바이트 (패딩)
    // 총 48바이트, GPU 친화적
}
```

---

## 2. MTLBuffer 심화 학습

### 2.1 버퍼 생성 방법

#### 방법 1: 길이만 지정하여 생성
```swift
func createEmptyBuffer(size: Int) -> MTLBuffer? {
    return device.makeBuffer(
        length: size,
        options: .storageModeShared
    )
}

// 사용 예
let buffer = createEmptyBuffer(size: 1024)
let pointer = buffer?.contents().bindMemory(
    to: Float.self, 
    capacity: 256
)
// pointer를 통해 데이터 직접 수정 가능
```

#### 방법 2: 기존 데이터로 생성
```swift
func createBufferWithData<T>(_ data: [T]) -> MTLBuffer? {
    return device.makeBuffer(
        bytes: data,
        length: MemoryLayout<T>.stride * data.count,
        options: .storageModeShared
    )
}

// 사용 예
let vertices: [Float] = [0.0, 0.5, 0.0, -0.5, -0.5, 0.0, 0.5, -0.5, 0.0]
let vertexBuffer = createBufferWithData(vertices)
```

#### 방법 3: NoCopy로 메모리 공유
```swift
func createNoCopyBuffer(data: UnsafeMutableRawPointer, length: Int) -> MTLBuffer? {
    return device.makeBuffer(
        bytesNoCopy: data,
        length: length,
        options: .storageModeShared
    ) { (pointer, length) in
        // 메모리 해제 콜백
        pointer.deallocate()
    }
}
```

### 2.2 동적 버퍼 관리

실시간 애플리케이션에서는 매 프레임마다 버퍼 내용을 업데이트해야 합니다:

```swift
class DynamicBufferManager {
    private let device: MTLDevice
    private let bufferSize: Int
    private let inflightBufferCount = 3 // Triple buffering
    
    private var buffers: [MTLBuffer] = []
    private var currentBufferIndex = 0
    
    init(device: MTLDevice, size: Int) {
        self.device = device
        self.bufferSize = size
        
        // 3개의 버퍼 미리 생성
        for _ in 0..<inflightBufferCount {
            guard let buffer = device.makeBuffer(
                length: size,
                options: .storageModeShared
            ) else {
                fatalError("버퍼 생성 실패")
            }
            buffers.append(buffer)
        }
    }
    
    func getCurrentBuffer() -> MTLBuffer {
        return buffers[currentBufferIndex]
    }
    
    func nextFrame() {
        currentBufferIndex = (currentBufferIndex + 1) % inflightBufferCount
    }
    
    func updateBuffer<T>(with data: [T]) {
        let buffer = getCurrentBuffer()
        let pointer = buffer.contents().bindMemory(
            to: T.self,
            capacity: data.count
        )
        
        pointer.assign(from: data, count: data.count)
    }
}
```

### 2.3 버퍼 사용 패턴

#### 정적 데이터 (한 번 설정 후 변경 없음)
```swift
struct StaticMesh {
    let vertexBuffer: MTLBuffer
    let indexBuffer: MTLBuffer
    let vertexCount: Int
    let indexCount: Int
    
    init(device: MTLDevice, vertices: [Vertex], indices: [UInt16]) {
        self.vertexCount = vertices.count
        self.indexCount = indices.count
        
        // 정점 버퍼 생성
        guard let vBuffer = device.makeBuffer(
            bytes: vertices,
            length: MemoryLayout<Vertex>.stride * vertices.count,
            options: .storageModeShared
        ) else {
            fatalError("정점 버퍼 생성 실패")
        }
        self.vertexBuffer = vBuffer
        
        // 인덱스 버퍼 생성
        guard let iBuffer = device.makeBuffer(
            bytes: indices,
            length: MemoryLayout<UInt16>.stride * indices.count,
            options: .storageModeShared
        ) else {
            fatalError("인덱스 버퍼 생성 실패")
        }
        self.indexBuffer = iBuffer
    }
}
```

#### 동적 데이터 (매 프레임 업데이트)
```swift
struct DynamicUniforms {
    var modelMatrix: matrix_float4x4
    var viewMatrix: matrix_float4x4
    var projectionMatrix: matrix_float4x4
    var time: Float
}

class UniformsManager {
    private let bufferManager: DynamicBufferManager
    
    init(device: MTLDevice) {
        let size = MemoryLayout<DynamicUniforms>.stride
        self.bufferManager = DynamicBufferManager(device: device, size: size)
    }
    
    func updateUniforms(_ uniforms: DynamicUniforms) {
        bufferManager.updateBuffer(with: [uniforms])
    }
    
    func getCurrentBuffer() -> MTLBuffer {
        return bufferManager.getCurrentBuffer()
    }
    
    func nextFrame() {
        bufferManager.nextFrame()
    }
}
```

---

## 3. 텍스처 시스템

### 3.1 텍스처 기본 개념

**텍스처(Texture)**는 GPU에서 사용하는 다차원 데이터 배열입니다:
- **1D 텍스처**: 그라디언트, 룩업 테이블
- **2D 텍스처**: 일반적인 이미지, 노멀 맵
- **3D 텍스처**: 볼륨 데이터, 노이즈
- **큐브 텍스처**: 환경 맵핑, 스카이박스

### 3.2 픽셀 형식 이해

Metal은 다양한 픽셀 형식을 지원합니다:

```swift
enum CommonPixelFormats {
    case rgba8Unorm      // 8비트 RGBA (0-255)
    case rgba16Float     // 16비트 반정밀도 부동소수점
    case rgba32Float     // 32비트 완전 정밀도 부동소수점
    case depth32Float    // 32비트 깊이 버퍼
    case stencil8        // 8비트 스텐실 버퍼
}

// 형식별 특징
let formatInfo = [
    MTLPixelFormat.rgba8Unorm: (bytes: 4, range: "0-255", use: "일반 색상"),
    MTLPixelFormat.rgba16Float: (bytes: 8, range: "무제한", use: "HDR 렌더링"),
    MTLPixelFormat.rgba32Float: (bytes: 16, range: "무제한", use: "정밀한 계산")
]
```

### 3.3 텍스처 생성

#### 빈 텍스처 생성
```swift
func createEmptyTexture(width: Int, height: Int, format: MTLPixelFormat) -> MTLTexture? {
    let descriptor = MTLTextureDescriptor.texture2DDescriptor(
        pixelFormat: format,
        width: width,
        height: height,
        mipmapped: false
    )
    
    descriptor.usage = [.shaderRead, .renderTarget]
    descriptor.storageMode = .private
    
    return device.makeTexture(descriptor: descriptor)
}
```

#### 이미지에서 텍스처 생성
```swift
import UIKit

func createTextureFromImage(_ image: UIImage) -> MTLTexture? {
    guard let cgImage = image.cgImage else { return nil }
    
    let textureLoader = MTKTextureLoader(device: device)
    
    do {
        let texture = try textureLoader.newTexture(
            cgImage: cgImage,
            options: [
                .textureUsage: MTLTextureUsage.shaderRead.rawValue,
                .textureStorageMode: MTLStorageMode.shared.rawValue
            ]
        )
        return texture
    } catch {
        print("텍스처 로딩 실패: \(error)")
        return nil
    }
}
```

#### 프로그래매틱 텍스처 생성 (체커보드 패턴)
```swift
func createCheckerboardTexture(size: Int, checkerSize: Int) -> MTLTexture? {
    let descriptor = MTLTextureDescriptor.texture2DDescriptor(
        pixelFormat: .rgba8Unorm,
        width: size,
        height: size,
        mipmapped: false
    )
    
    guard let texture = device.makeTexture(descriptor: descriptor) else {
        return nil
    }
    
    // 픽셀 데이터 생성
    var pixels = [UInt32](repeating: 0, count: size * size)
    
    for y in 0..<size {
        for x in 0..<size {
            let checkerX = x / checkerSize
            let checkerY = y / checkerSize
            let isWhite = (checkerX + checkerY) % 2 == 0
            
            pixels[y * size + x] = isWhite ? 0xFFFFFFFF : 0xFF000000
        }
    }
    
    // 텍스처에 데이터 복사
    let region = MTLRegionMake2D(0, 0, size, size)
    texture.replace(
        region: region,
        mipmapLevel: 0,
        withBytes: pixels,
        bytesPerRow: size * 4
    )
    
    return texture
}
```

### 3.4 밉맵 생성

밉맵은 텍스처의 다양한 해상도 버전을 미리 계산해둔 것입니다:

```swift
func createMipmappedTexture(from image: UIImage) -> MTLTexture? {
    guard let cgImage = image.cgImage else { return nil }
    
    let textureLoader = MTKTextureLoader(device: device)
    
    do {
        let texture = try textureLoader.newTexture(
            cgImage: cgImage,
            options: [
                .textureUsage: MTLTextureUsage.shaderRead.rawValue,
                .generateMipmaps: true  // 자동 밉맵 생성
            ]
        )
        return texture
    } catch {
        print("밉맵 텍스처 생성 실패: \(error)")
        return nil
    }
}

// 수동 밉맵 생성
func generateMipmaps(for texture: MTLTexture) {
    guard let commandBuffer = commandQueue.makeCommandBuffer(),
          let blitEncoder = commandBuffer.makeBlitCommandEncoder() else {
        return
    }
    
    blitEncoder.generateMipmaps(for: texture)
    blitEncoder.endEncoding()
    commandBuffer.commit()
}
```

### 3.5 텍스처 배열과 큐브 맵

#### 텍스처 배열
```swift
func createTextureArray(images: [UIImage]) -> MTLTexture? {
    guard !images.isEmpty else { return nil }
    
    let firstImage = images[0]
    guard let cgImage = firstImage.cgImage else { return nil }
    
    let descriptor = MTLTextureDescriptor()
    descriptor.textureType = .type2DArray
    descriptor.pixelFormat = .rgba8Unorm
    descriptor.width = cgImage.width
    descriptor.height = cgImage.height
    descriptor.arrayLength = images.count
    descriptor.usage = .shaderRead
    
    guard let textureArray = device.makeTexture(descriptor: descriptor) else {
        return nil
    }
    
    let textureLoader = MTKTextureLoader(device: device)
    
    for (index, image) in images.enumerated() {
        guard let cgImg = image.cgImage else { continue }
        
        do {
            let tempTexture = try textureLoader.newTexture(cgImage: cgImg)
            
            // 복사 작업을 위한 커맨드 버퍼
            guard let commandBuffer = commandQueue.makeCommandBuffer(),
                  let blitEncoder = commandBuffer.makeBlitCommandEncoder() else {
                continue
            }
            
            blitEncoder.copy(
                from: tempTexture,
                sourceSlice: 0,
                sourceLevel: 0,
                sourceOrigin: MTLOrigin(x: 0, y: 0, z: 0),
                sourceSize: MTLSize(width: tempTexture.width, height: tempTexture.height, depth: 1),
                to: textureArray,
                destinationSlice: index,
                destinationLevel: 0,
                destinationOrigin: MTLOrigin(x: 0, y: 0, z: 0)
            )
            
            blitEncoder.endEncoding()
            commandBuffer.commit()
            
        } catch {
            print("텍스처 \(index) 로딩 실패: \(error)")
        }
    }
    
    return textureArray
}
```

#### 큐브 맵 생성
```swift
func createCubemap(faces: [UIImage]) -> MTLTexture? {
    guard faces.count == 6 else {
        print("큐브맵은 정확히 6개의 면이 필요합니다")
        return nil
    }
    
    guard let firstImage = faces.first?.cgImage else { return nil }
    
    let descriptor = MTLTextureDescriptor.textureCubeDescriptor(
        pixelFormat: .rgba8Unorm,
        size: firstImage.width,
        mipmapped: false
    )
    
    guard let cubeTexture = device.makeTexture(descriptor: descriptor) else {
        return nil
    }
    
    let textureLoader = MTKTextureLoader(device: device)
    
    for (index, image) in faces.enumerated() {
        guard let cgImg = image.cgImage else { continue }
        
        do {
            let faceTexture = try textureLoader.newTexture(cgImage: cgImg)
            
            guard let commandBuffer = commandQueue.makeCommandBuffer(),
                  let blitEncoder = commandBuffer.makeBlitCommandEncoder() else {
                continue
            }
            
            blitEncoder.copy(
                from: faceTexture,
                sourceSlice: 0,
                sourceLevel: 0,
                to: cubeTexture,
                destinationSlice: index,
                destinationLevel: 0
            )
            
            blitEncoder.endEncoding()
            commandBuffer.commit()
            
        } catch {
            print("큐브맵 면 \(index) 로딩 실패: \(error)")
        }
    }
    
    return cubeTexture
}
```

---

## 4. 샘플러 상태

### 4.1 샘플러의 역할

샘플러(Sampler)는 텍스처에서 색상을 읽어오는 방법을 정의합니다:
- **필터링**: 확대/축소 시 보간 방법
- **어드레싱**: 텍스처 경계 처리 방법
- **비교**: 그림자 맵핑 등에서 사용

### 4.2 샘플러 생성

```swift
func createSamplerStates() -> [String: MTLSamplerState] {
    var samplers: [String: MTLSamplerState] = [:]
    
    // 기본 선형 필터링 샘플러
    let linearDescriptor = MTLSamplerDescriptor()
    linearDescriptor.minFilter = .linear
    linearDescriptor.magFilter = .linear
    linearDescriptor.sAddressMode = .repeat
    linearDescriptor.tAddressMode = .repeat
    linearDescriptor.label = "Linear Sampler"
    
    samplers["linear"] = device.makeSamplerState(descriptor: linearDescriptor)
    
    // 가장 가까운 픽셀 샘플러 (픽셀 아트에 적합)
    let nearestDescriptor = MTLSamplerDescriptor()
    nearestDescriptor.minFilter = .nearest
    nearestDescriptor.magFilter = .nearest
    nearestDescriptor.sAddressMode = .clampToEdge
    nearestDescriptor.tAddressMode = .clampToEdge
    nearestDescriptor.label = "Nearest Sampler"
    
    samplers["nearest"] = device.makeSamplerState(descriptor: nearestDescriptor)
    
    // 이방성 필터링 샘플러 (고품질)
    let anisotropicDescriptor = MTLSamplerDescriptor()
    anisotropicDescriptor.minFilter = .linear
    anisotropicDescriptor.magFilter = .linear
    anisotropicDescriptor.mipFilter = .linear
    anisotropicDescriptor.maxAnisotropy = 16
    anisotropicDescriptor.sAddressMode = .repeat
    anisotropicDescriptor.tAddressMode = .repeat
    anisotropicDescriptor.label = "Anisotropic Sampler"
    
    samplers["anisotropic"] = device.makeSamplerState(descriptor: anisotropicDescriptor)
    
    return samplers
}

// 샘플러 모드별 특징
enum SamplerModes {
    case nearest    // 날카로운 픽셀, 픽셀 아트
    case linear     // 부드러운 보간, 일반적
    case anisotropic // 최고 품질, 성능 비용
}
```

### 4.3 어드레싱 모드

```swift
enum AddressingModes {
    case clampToEdge    // 경계 픽셀 반복
    case repeat         // 텍스처 타일링
    case mirrorRepeat   // 미러링하며 반복
    case clampToZero    // 경계 외부는 0
}

func createAddressingSample() {
    let descriptor = MTLSamplerDescriptor()
    
    // UV 좌표가 0-1 범위를 벗어났을 때의 처리
    descriptor.sAddressMode = .repeat      // 가로축 반복
    descriptor.tAddressMode = .mirrorRepeat // 세로축 미러 반복
    descriptor.rAddressMode = .clampToEdge  // 깊이축 경계 고정
    
    let sampler = device.makeSamplerState(descriptor: descriptor)
}
```

---

## 5. 실제 구현: 텍스처가 있는 사각형 렌더링

### 5.1 정점 데이터 구조

```swift
struct TexturedVertex {
    var position: SIMD3<Float>
    var textureCoordinate: SIMD2<Float>
    
    static func createQuadVertices() -> [TexturedVertex] {
        return [
            // 좌하단 삼각형
            TexturedVertex(position: SIMD3<Float>(-0.5, -0.5, 0), textureCoordinate: SIMD2<Float>(0, 1)),
            TexturedVertex(position: SIMD3<Float>( 0.5, -0.5, 0), textureCoordinate: SIMD2<Float>(1, 1)),
            TexturedVertex(position: SIMD3<Float>(-0.5,  0.5, 0), textureCoordinate: SIMD2<Float>(0, 0)),
            
            // 우상단 삼각형
            TexturedVertex(position: SIMD3<Float>( 0.5, -0.5, 0), textureCoordinate: SIMD2<Float>(1, 1)),
            TexturedVertex(position: SIMD3<Float>( 0.5,  0.5, 0), textureCoordinate: SIMD2<Float>(1, 0)),
            TexturedVertex(position: SIMD3<Float>(-0.5,  0.5, 0), textureCoordinate: SIMD2<Float>(0, 0))
        ]
    }
}
```

### 5.2 완전한 TextureRenderer 클래스

```swift
import Metal
import MetalKit
import UIKit

class TextureRenderer {
    let device: MTLDevice
    let commandQueue: MTLCommandQueue
    
    var vertexBuffer: MTLBuffer!
    var texture: MTLTexture!
    var samplerState: MTLSamplerState!
    
    init(device: MTLDevice) {
        self.device = device
        
        guard let queue = device.makeCommandQueue() else {
            fatalError("커맨드 큐 생성 실패")
        }
        self.commandQueue = queue
        
        setupBuffers()
        setupTexture()
        setupSampler()
    }
    
    private func setupBuffers() {
        let vertices = TexturedVertex.createQuadVertices()
        
        guard let buffer = device.makeBuffer(
            bytes: vertices,
            length: MemoryLayout<TexturedVertex>.stride * vertices.count,
            options: .storageModeShared
        ) else {
            fatalError("정점 버퍼 생성 실패")
        }
        
        vertexBuffer = buffer
    }
    
    private func setupTexture() {
        // 체커보드 패턴 텍스처 생성
        texture = createCheckerboardTexture(size: 256, checkerSize: 32)
        
        // 또는 실제 이미지 사용
        // if let image = UIImage(named: "texture.png") {
        //     texture = createTextureFromImage(image)
        // }
    }
    
    private func setupSampler() {
        let descriptor = MTLSamplerDescriptor()
        descriptor.minFilter = .linear
        descriptor.magFilter = .linear
        descriptor.sAddressMode = .repeat
        descriptor.tAddressMode = .repeat
        
        samplerState = device.makeSamplerState(descriptor: descriptor)
    }
    
    func render(in view: MTKView) {
        guard let renderPassDescriptor = view.currentRenderPassDescriptor,
              let commandBuffer = commandQueue.makeCommandBuffer(),
              let renderEncoder = commandBuffer.makeRenderCommandEncoder(descriptor: renderPassDescriptor) else {
            return
        }
        
        // 정점 버퍼 바인딩
        renderEncoder.setVertexBuffer(vertexBuffer, offset: 0, index: 0)
        
        // 텍스처와 샘플러 바인딩 (프래그먼트 셰이더에서 사용)
        renderEncoder.setFragmentTexture(texture, index: 0)
        renderEncoder.setFragmentSamplerState(samplerState, index: 0)
        
        // 그리기 (6개 정점으로 2개 삼각형)
        renderEncoder.drawPrimitives(type: .triangle, vertexStart: 0, vertexCount: 6)
        
        renderEncoder.endEncoding()
        
        if let drawable = view.currentDrawable {
            commandBuffer.present(drawable)
        }
        
        commandBuffer.commit()
    }
}
```

---

## 6. 메모리 관리 모범 사례

### 6.1 리소스 풀링

자주 생성/해제되는 리소스는 풀링으로 관리:

```swift
class MTLBufferPool {
    private let device: MTLDevice
    private let bufferSize: Int
    private var availableBuffers: [MTLBuffer] = []
    private var inUseBuffers: Set<MTLBuffer> = []
    
    init(device: MTLDevice, bufferSize: Int, initialCount: Int = 10) {
        self.device = device
        self.bufferSize = bufferSize
        
        // 초기 버퍼들 생성
        for _ in 0..<initialCount {
            if let buffer = device.makeBuffer(length: bufferSize, options: .storageModeShared) {
                availableBuffers.append(buffer)
            }
        }
    }
    
    func rentBuffer() -> MTLBuffer? {
        if let buffer = availableBuffers.popLast() {
            inUseBuffers.insert(buffer)
            return buffer
        }
        
        // 풀이 비어있으면 새로 생성
        if let buffer = device.makeBuffer(length: bufferSize, options: .storageModeShared) {
            inUseBuffers.insert(buffer)
            return buffer
        }
        
        return nil
    }
    
    func returnBuffer(_ buffer: MTLBuffer) {
        if inUseBuffers.remove(buffer) != nil {
            availableBuffers.append(buffer)
        }
    }
}
```

### 6.2 메모리 사용량 모니터링

```swift
class MemoryMonitor {
    static func printMemoryUsage() {
        let info = mach_task_basic_info()
        var count = mach_msg_type_number_t(MemoryLayout<mach_task_basic_info>.size)/4
        
        let kerr: kern_return_t = withUnsafeMutablePointer(to: &info) {
            $0.withMemoryRebound(to: integer_t.self, capacity: 1) {
                task_info(mach_task_self_,
                         task_flavor_t(MACH_TASK_BASIC_INFO),
                         $0,
                         &count)
            }
        }
        
        if kerr == KERN_SUCCESS {
            let memoryMB = info.resident_size / 1024 / 1024
            print("현재 메모리 사용량: \(memoryMB) MB")
        }
    }
    
    static func checkGPUMemory(device: MTLDevice) {
        print("GPU 정보:")
        print("  - 이름: \(device.name)")
        print("  - 최대 버퍼 길이: \(device.maxBufferLength / 1024 / 1024) MB")
        print("  - 통합 메모리: \(device.hasUnifiedMemory)")
        
        if device.hasUnifiedMemory {
            print("  - 권장 최대 사용량: 시스템 메모리의 75%")
        }
    }
}
```

---

## 7. 실습 과제

### 과제 1: 동적 텍스처 생성
매 프레임마다 변하는 절차적 텍스처를 만들어보세요:

```swift
func createAnimatedTexture(time: Float) -> MTLTexture? {
    let size = 256
    var pixels = [UInt32](repeating: 0, count: size * size)
    
    for y in 0..<size {
        for x in 0..<size {
            let fx = Float(x) / Float(size)
            let fy = Float(y) / Float(size)
            
            // 시간에 따른 파도 패턴
            let wave1 = sin(fx * 10 + time)
            let wave2 = sin(fy * 10 + time * 1.5)
            let intensity = (wave1 + wave2) * 0.5 + 0.5
            
            let color = UInt32(intensity * 255)
            pixels[y * size + x] = (color << 24) | (color << 16) | (color << 8) | 0xFF
        }
    }
    
    // 텍스처에 적용...
    return nil // 구현 완성하기
}
```

### 과제 2: 텍스처 스트리밍 시스템
큰 텍스처를 작은 타일로 나누어 필요할 때만 로딩하는 시스템을 구현해보세요.

### 과제 3: 멀티 텍스처 블렌딩
여러 텍스처를 섞어서 지형 같은 효과를 만들어보세요 (예: 흙, 잔디, 돌 텍스처 블렌딩).

---

## 8. 다음 단계 준비

### 내일 학습할 내용 (Day 3)
- Metal Shading Language (MSL) 문법
- 정점 셰이더와 프래그먼트 셰이더 작성
- 셰이더 간 데이터 전달
- 내장 함수와 최적화 기법

### 숙제
1. 다양한 픽셀 형식으로 텍스처 생성해보기
2. 밉맵이 있는 텍스처와 없는 텍스처의 성능 차이 측정
3. 메모리 사용량 모니터링 도구 만들기

---

## 요약

오늘 학습한 핵심 내용:
✅ Metal 메모리 모델과 스토리지 모드 이해  
✅ MTLBuffer 생성과 관리 기법 습득  
✅ 텍스처 로딩, 생성, 조작 방법 학습  
✅ 샘플러 상태 설정과 필터링 이해  
✅ 메모리 최적화와 리소스 풀링 구현  

**마일스톤 달성:** 텍스처가 적용된 사각형 렌더링 완성! 🎨

내일은 이 데이터들을 처리하는 셰이더 프로그래밍을 배웁니다.