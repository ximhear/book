# Day 1: Metal 기초와 개발환경 설정

## 학습 목표
- Metal의 역할과 Apple 그래픽스 스택에서의 위치 이해
- Metal 아키텍처와 핵심 컴포넌트 학습
- 개발환경 설정 및 첫 Metal 프로젝트 생성
- GPU 아키텍처 기본 개념 이해

---

## 1. Metal이란 무엇인가?

### 1.1 Metal의 정의와 목적

Metal은 Apple에서 개발한 **저수준 그래픽스 및 컴퓨트 API**입니다. OpenGL과 OpenCL을 대체하기 위해 2014년 iOS 8과 함께 처음 소개되었으며, 현재는 iOS, macOS, tvOS에서 사용됩니다.

**Metal의 핵심 특징:**
- **저수준 접근**: GPU 하드웨어에 직접적인 제어 가능
- **높은 성능**: CPU 오버헤드 최소화
- **통합된 API**: 그래픽스와 컴퓨트 작업을 하나의 API로 처리
- **최적화**: Apple 하드웨어에 특화된 최적화

### 1.2 Metal vs 다른 그래픽스 API 비교

| 특성 | Metal | OpenGL | Vulkan |
|------|-------|--------|---------|
| 수준 | 저수준 | 고수준 | 저수준 |
| CPU 오버헤드 | 매우 낮음 | 높음 | 매우 낮음 |
| 멀티스레딩 | 우수 | 제한적 | 우수 |
| 플랫폼 | Apple 전용 | 크로스플랫폼 | 크로스플랫폼 |
| 학습 곡선 | 중간 | 쉬움 | 어려움 |

### 1.3 언제 Metal을 사용해야 하는가?

**Metal을 사용해야 하는 경우:**
- 고성능 그래픽스 애플리케이션 (게임, 시뮬레이션)
- GPU 기반 병렬 컴퓨팅 작업
- 실시간 이미지/비디오 처리
- AR/VR 애플리케이션
- 머신러닝 추론 (Metal Performance Shaders와 함께)

**Metal을 피해야 하는 경우:**
- 간단한 2D UI 애플리케이션
- 크로스플랫폼 지원이 중요한 경우
- 빠른 프로토타이핑이 필요한 경우

---

## 2. GPU 아키텍처 기초

### 2.1 CPU vs GPU 차이점

**CPU (Central Processing Unit):**
- 적은 수의 강력한 코어 (4-16개)
- 복잡한 제어 로직과 큰 캐시
- 순차적 처리에 최적화
- 분기 예측과 out-of-order 실행

**GPU (Graphics Processing Unit):**
- 많은 수의 간단한 코어 (수백-수천개)
- 작은 캐시와 단순한 제어 로직
- 병렬 처리에 최적화
- SIMD (Single Instruction, Multiple Data) 아키텍처

### 2.2 GPU 메모리 계층구조

```
레지스터 (가장 빠름)
    ↓
Threadgroup 메모리 (공유 메모리)
    ↓
Device 메모리 (글로벌 메모리)
    ↓
System 메모리 (가장 느림)
```

### 2.3 Apple Silicon GPU 특징

**Apple M1/M2 GPU의 특징:**
- **Unified Memory Architecture**: CPU와 GPU가 메모리 공유
- **Tile-Based Deferred Rendering**: 타일 단위로 렌더링 수행
- **On-Chip Memory**: 높은 대역폭의 온칩 메모리
- **Metal Performance Shaders**: 최적화된 컴퓨트 커널 제공

---

## 3. Metal 아키텍처 이해

### 3.1 Metal의 핵심 컴포넌트

```
애플리케이션 레이어
    ↓
Metal 프레임워크
    ↓
Metal 드라이버
    ↓
GPU 하드웨어
```

### 3.2 주요 Metal 객체들

#### MTLDevice
- GPU를 나타내는 메인 인터페이스
- 모든 Metal 리소스의 팩토리 역할
- 하드웨어 기능과 제한사항 정보 제공

```swift
// 기본 GPU 디바이스 가져오기
guard let device = MTLCreateSystemDefaultDevice() else {
    fatalError("Metal을 지원하지 않는 디바이스입니다.")
}

print("GPU 이름: \(device.name)")
print("통합 메모리 지원: \(device.hasUnifiedMemory)")
```

#### MTLCommandQueue
- GPU에 작업을 제출하는 큐
- 스레드 안전하고 다중 스레드에서 사용 가능
- 보통 애플리케이션당 하나의 큐 사용

```swift
// 커맨드 큐 생성
guard let commandQueue = device.makeCommandQueue() else {
    fatalError("커맨드 큐 생성에 실패했습니다.")
}
```

#### MTLCommandBuffer
- GPU 명령들의 컨테이너
- 한 번 사용 후 폐기됨
- 비동기적으로 실행됨

```swift
// 커맨드 버퍼 생성
guard let commandBuffer = commandQueue.makeCommandBuffer() else {
    fatalError("커맨드 버퍼 생성에 실패했습니다.")
}
```

#### MTLCommandEncoder
- 실제 GPU 명령을 인코딩하는 객체
- 렌더링, 컴퓨트, 블리팅 등 용도별로 구분됨

### 3.3 Metal 실행 모델

```
1. 커맨드 버퍼 생성
2. 커맨드 인코더로 명령 기록
3. 커맨드 버퍼 제출
4. GPU에서 비동기 실행
5. 완료 콜백 실행
```

---

## 4. 개발환경 설정

### 4.1 필요한 도구들

**필수 도구:**
- **Xcode 14+**: Metal 개발을 위한 통합 개발환경
- **iOS Simulator**: Metal 제한적 지원 (실제 기기 권장)
- **macOS 10.15+** 또는 **iOS 13+**: Metal 3 지원

**권장 도구:**
- **Instruments**: 성능 프로파일링
- **Metal Debugger**: 렌더링 디버깅
- **RenderDoc**: 크로스플랫폼 그래픽스 디버거

### 4.2 Xcode 프로젝트 설정

#### 1단계: 새 프로젝트 생성
1. Xcode 실행 → "Create a new Xcode project"
2. "iOS" → "App" 선택
3. 프로젝트 이름: "MetalLearning"
4. Interface: "SwiftUI" 선택
5. Language: "Swift" 선택

#### 2단계: Metal 프레임워크 추가
1. 프로젝트 네비게이터에서 프로젝트 선택
2. "Build Phases" → "Link Binary With Libraries"
3. "+" 클릭 → "Metal.framework" 추가
4. "MetalKit.framework"도 추가

#### 3단계: 기본 권한 설정 (필요시)
`Info.plist`에 다음 추가:
```xml
<key>NSCameraUsageDescription</key>
<string>Metal 개발을 위한 카메라 접근</string>
```

### 4.3 Metal 지원 확인

```swift
import Metal
import MetalKit

class MetalChecker {
    static func checkMetalSupport() -> Bool {
        guard MTLCreateSystemDefaultDevice() != nil else {
            print("❌ Metal을 지원하지 않습니다.")
            return false
        }
        
        print("✅ Metal을 지원합니다!")
        return true
    }
    
    static func printDeviceInfo() {
        guard let device = MTLCreateSystemDefaultDevice() else { return }
        
        print("🔧 디바이스 정보:")
        print("  - 이름: \(device.name)")
        print("  - 통합 메모리: \(device.hasUnifiedMemory)")
        print("  - 최대 스레드그룹 크기: \(device.maxThreadsPerThreadgroup)")
        print("  - 지원 기능 집합: \(device.supportsFamily(.apple7) ? "Apple7+" : "이전 버전")")
    }
}
```

---

## 5. 첫 번째 Metal 애플리케이션

### 5.1 기본 Metal 설정

#### MetalView.swift 생성 (SwiftUI + Metal 통합)

```swift
import SwiftUI
import MetalKit

// MARK: - MetalView (UIViewRepresentable)
struct MetalView: UIViewRepresentable {
    
    func makeCoordinator() -> Renderer {
        Renderer()
    }
    
    func makeUIView(context: Context) -> MTKView {
        let mtkView = MTKView()
        mtkView.delegate = context.coordinator
        
        // Metal 디바이스 설정
        guard let device = MTLCreateSystemDefaultDevice() else {
            fatalError("Metal을 지원하지 않는 디바이스입니다.")
        }
        
        mtkView.device = device
        mtkView.clearColor = MTLClearColor(red: 0.2, green: 0.4, blue: 0.8, alpha: 1.0)
        
        // Renderer에 디바이스 전달
        context.coordinator.setupMetal(device: device)
        
        return mtkView
    }
    
    func updateUIView(_ uiView: MTKView, context: Context) {
        // 필요한 경우 뷰 업데이트
    }
}

// MARK: - Renderer (MTKViewDelegate)
class Renderer: NSObject, MTKViewDelegate {
    
    var device: MTLDevice!
    var commandQueue: MTLCommandQueue!
    
    func setupMetal(device: MTLDevice) {
        self.device = device
        print("Metal 디바이스 생성됨: \(device.name)")
        
        // 커맨드 큐 생성
        guard let queue = device.makeCommandQueue() else {
            fatalError("커맨드 큐 생성에 실패했습니다.")
        }
        
        commandQueue = queue
        print("커맨드 큐 생성됨")
    }
    
    func mtkView(_ view: MTKView, drawableSizeWillChange size: CGSize) {
        // 뷰 크기 변경 시 호출
        print("화면 크기 변경: \(size)")
    }
    
    func draw(in view: MTKView) {
        // 매 프레임마다 호출되는 렌더링 함수
        
        // 1. 렌더 패스 디스크립터 가져오기
        guard let renderPassDescriptor = view.currentRenderPassDescriptor else {
            return
        }
        
        // 2. 커맨드 버퍼 생성
        guard let commandBuffer = commandQueue.makeCommandBuffer() else {
            return
        }
        
        // 3. 렌더 인코더 생성
        guard let renderEncoder = commandBuffer.makeRenderCommandEncoder(descriptor: renderPassDescriptor) else {
            return
        }
        
        // 4. 현재는 clear만 수행 (파란색 배경)
        renderEncoder.endEncoding()
        
        // 5. 화면에 표시될 drawable 가져오기
        guard let drawable = view.currentDrawable else {
            return
        }
        
        // 6. present 명령 추가
        commandBuffer.present(drawable)
        
        // 7. 커맨드 버퍼 제출
        commandBuffer.commit()
    }
}
```

#### ContentView.swift 수정

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        NavigationView {
            MetalView()
                .navigationTitle("Metal Learning")
                .navigationBarTitleDisplayMode(.inline)
        }
        .onAppear {
            // Metal 지원 확인
            MetalChecker.checkMetalSupport()
            MetalChecker.printDeviceInfo()
        }
    }
}

struct ContentView_Previews: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}
```

### 5.2 앱 실행 및 확인

1. 시뮬레이터나 실제 기기에서 실행
2. 파란색 배경이 표시되면 성공!
3. 콘솔에서 Metal 디바이스 정보 확인

**예상 출력:**
```
Metal 디바이스 생성됨: Apple M1
커맨드 큐 생성됨
화면 크기 변경: (390.0, 844.0)
```

---

## 6. Metal의 렌더링 파이프라인 개요

### 6.1 그래픽스 파이프라인 단계

```
1. Vertex Shader (정점 셰이더)
   - 3D 좌표를 2D 화면 좌표로 변환
   - 조명 계산 준비
   
2. Rasterization (래스터화)
   - 삼각형을 픽셀로 변환
   - 보간 수행
   
3. Fragment Shader (프래그먼트 셰이더)  
   - 각 픽셀의 최종 색상 계산
   - 텍스처 샘플링, 조명 계산
   
4. Output Merger
   - 깊이 테스트, 블렌딩
   - 최종 이미지 출력
```

### 6.2 Metal에서의 파이프라인 상태

**MTLRenderPipelineState:**
- 정점 셰이더와 프래그먼트 셰이더 지정
- 정점 속성 레이아웃 정의
- 블렌딩 모드 설정
- 출력 형식 지정

**파이프라인 상태 생성 예시:**
```swift
func createRenderPipelineState() -> MTLRenderPipelineState? {
    let pipelineDescriptor = MTLRenderPipelineDescriptor()
    
    // 셰이더 함수 지정 (나중에 구현)
    // pipelineDescriptor.vertexFunction = vertexFunction
    // pipelineDescriptor.fragmentFunction = fragmentFunction
    
    // 색상 첨부점 형식 지정
    pipelineDescriptor.colorAttachments[0].pixelFormat = .bgra8Unorm
    
    do {
        return try device.makeRenderPipelineState(descriptor: pipelineDescriptor)
    } catch {
        print("파이프라인 상태 생성 실패: \(error)")
        return nil
    }
}
```

---

## 7. 실습 과제

### 과제 1: Metal 지원 확인 앱 (SwiftUI)

#### DeviceInfoView.swift

```swift
import SwiftUI
import Metal

struct DeviceInfoView: View {
    @State private var deviceInfo: DeviceInfo?
    
    var body: some View {
        NavigationView {
            ScrollView {
                VStack(alignment: .leading, spacing: 16) {
                    if let info = deviceInfo {
                        DeviceInfoCard(info: info)
                    } else {
                        Text("Metal을 지원하지 않는 디바이스입니다")
                            .foregroundColor(.red)
                            .font(.title2)
                            .frame(maxWidth: .infinity, alignment: .center)
                    }
                }
                .padding()
            }
            .navigationTitle("Device Info")
        }
        .onAppear {
            loadDeviceInfo()
        }
    }
    
    private func loadDeviceInfo() {
        guard let device = MTLCreateSystemDefaultDevice() else {
            deviceInfo = nil
            return
        }
        
        deviceInfo = DeviceInfo(
            name: device.name,
            hasUnifiedMemory: device.hasUnifiedMemory,
            maxThreadsPerThreadgroup: device.maxThreadsPerThreadgroup,
            supportsFamily: device.supportsFamily(.apple7) ? "Apple7+" : "Earlier",
            supportedFeatureSets: getSupportedFeatureSets(device: device)
        )
    }
    
    private func getSupportedFeatureSets(device: MTLDevice) -> [String] {
        var features: [String] = []
        
        if device.supportsFamily(.apple1) { features.append("Apple1") }
        if device.supportsFamily(.apple2) { features.append("Apple2") }
        if device.supportsFamily(.apple3) { features.append("Apple3") }
        if device.supportsFamily(.apple4) { features.append("Apple4") }
        if device.supportsFamily(.apple5) { features.append("Apple5") }
        if device.supportsFamily(.apple6) { features.append("Apple6") }
        if device.supportsFamily(.apple7) { features.append("Apple7") }
        
        return features
    }
}

struct DeviceInfo {
    let name: String
    let hasUnifiedMemory: Bool
    let maxThreadsPerThreadgroup: MTLSize
    let supportsFamily: String
    let supportedFeatureSets: [String]
}

struct DeviceInfoCard: View {
    let info: DeviceInfo
    
    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            HStack {
                Image(systemName: "cpu")
                    .foregroundColor(.blue)
                Text("GPU Information")
                    .font(.title2)
                    .fontWeight(.bold)
            }
            
            VStack(alignment: .leading, spacing: 8) {
                InfoRow(title: "Name", value: info.name)
                InfoRow(title: "Unified Memory", value: info.hasUnifiedMemory ? "Yes" : "No")
                InfoRow(title: "Family Support", value: info.supportsFamily)
                InfoRow(title: "Max Threads", value: "(\(info.maxThreadsPerThreadgroup.width), \(info.maxThreadsPerThreadgroup.height), \(info.maxThreadsPerThreadgroup.depth))")
            }
            
            Divider()
            
            VStack(alignment: .leading, spacing: 8) {
                Text("Supported Feature Sets")
                    .font(.headline)
                
                LazyVGrid(columns: Array(repeating: GridItem(.flexible()), count: 2), spacing: 8) {
                    ForEach(info.supportedFeatureSets, id: \.self) { feature in
                        Text(feature)
                            .padding(.horizontal, 12)
                            .padding(.vertical, 6)
                            .background(Color.blue.opacity(0.1))
                            .cornerRadius(8)
                            .font(.caption)
                    }
                }
            }
        }
        .padding()
        .background(Color(.systemBackground))
        .cornerRadius(12)
        .shadow(radius: 2)
    }
}

struct InfoRow: View {
    let title: String
    let value: String
    
    var body: some View {
        HStack {
            Text(title)
                .fontWeight(.medium)
                .foregroundColor(.secondary)
            Spacer()
            Text(value)
                .fontWeight(.semibold)
        }
    }
}
```

### 과제 2: 색상 변경 앱 (SwiftUI 버전)
시간에 따라 배경색이 변하는 앱을 만들어보세요:

#### AnimatedMetalView.swift

```swift
import SwiftUI
import MetalKit

struct AnimatedMetalView: UIViewRepresentable {
    
    func makeCoordinator() -> AnimatedRenderer {
        AnimatedRenderer()
    }
    
    func makeUIView(context: Context) -> MTKView {
        let mtkView = MTKView()
        mtkView.delegate = context.coordinator
        
        guard let device = MTLCreateSystemDefaultDevice() else {
            fatalError("Metal을 지원하지 않는 디바이스입니다.")
        }
        
        mtkView.device = device
        context.coordinator.setupMetal(device: device, metalView: mtkView)
        
        return mtkView
    }
    
    func updateUIView(_ uiView: MTKView, context: Context) {}
}

class AnimatedRenderer: NSObject, MTKViewDelegate {
    
    var device: MTLDevice!
    var commandQueue: MTLCommandQueue!
    var metalView: MTKView!
    
    func setupMetal(device: MTLDevice, metalView: MTKView) {
        self.device = device
        self.metalView = metalView
        
        guard let queue = device.makeCommandQueue() else {
            fatalError("커맨드 큐 생성에 실패했습니다.")
        }
        
        commandQueue = queue
    }
    
    func mtkView(_ view: MTKView, drawableSizeWillChange size: CGSize) {}
    
    func draw(in view: MTKView) {
        // 시간 기반 색상 계산
        let time = CFAbsoluteTimeGetCurrent()
        let red = sin(time) * 0.5 + 0.5
        let green = sin(time + 2.0) * 0.5 + 0.5  
        let blue = sin(time + 4.0) * 0.5 + 0.5

        view.clearColor = MTLClearColor(red: red, green: green, blue: blue, alpha: 1.0)
        
        // 기본 렌더링 로직
        guard let renderPassDescriptor = view.currentRenderPassDescriptor,
              let commandBuffer = commandQueue.makeCommandBuffer(),
              let renderEncoder = commandBuffer.makeRenderCommandEncoder(descriptor: renderPassDescriptor),
              let drawable = view.currentDrawable else {
            return
        }
        
        renderEncoder.endEncoding()
        commandBuffer.present(drawable)
        commandBuffer.commit()
    }
}
```

#### 사용법:
```swift
struct ContentView: View {
    var body: some View {
        NavigationView {
            AnimatedMetalView()
                .navigationTitle("Animated Metal")
        }
    }
}
```

### 과제 3: 성능 모니터링 (SwiftUI 버전)

#### PerformanceMetalView.swift

```swift
import SwiftUI
import MetalKit

struct PerformanceMetalView: View {
    @StateObject private var performanceMonitor = PerformanceMonitor()
    
    var body: some View {
        ZStack(alignment: .topLeading) {
            PerformanceMetalViewRepresentable(performanceMonitor: performanceMonitor)
            
            // FPS 표시 오버레이
            VStack(alignment: .leading, spacing: 8) {
                Text("FPS: \(String(format: "%.1f", performanceMonitor.fps))")
                    .foregroundColor(.white)
                    .font(.system(font: .body, design: .monospaced))
                
                Text("Frame Time: \(String(format: "%.2f", performanceMonitor.frameTime))ms")
                    .foregroundColor(.white)
                    .font(.system(font: .caption, design: .monospaced))
            }
            .padding()
            .background(Color.black.opacity(0.7))
            .cornerRadius(8)
            .padding()
        }
    }
}

struct PerformanceMetalViewRepresentable: UIViewRepresentable {
    let performanceMonitor: PerformanceMonitor
    
    func makeCoordinator() -> PerformanceRenderer {
        PerformanceRenderer(performanceMonitor: performanceMonitor)
    }
    
    func makeUIView(context: Context) -> MTKView {
        let mtkView = MTKView()
        mtkView.delegate = context.coordinator
        
        guard let device = MTLCreateSystemDefaultDevice() else {
            fatalError("Metal을 지원하지 않는 디바이스입니다.")
        }
        
        mtkView.device = device
        mtkView.clearColor = MTLClearColor(red: 0.2, green: 0.4, blue: 0.8, alpha: 1.0)
        context.coordinator.setupMetal(device: device)
        
        return mtkView
    }
    
    func updateUIView(_ uiView: MTKView, context: Context) {}
}

class PerformanceMonitor: ObservableObject {
    @Published var fps: Double = 0.0
    @Published var frameTime: Double = 0.0
    
    private var lastFrameTime: CFTimeInterval = 0
    private var frameCount: Int = 0
    private var fpsUpdateTime: CFTimeInterval = 0
    
    func updatePerformance() {
        let currentTime = CFAbsoluteTimeGetCurrent()
        
        if lastFrameTime > 0 {
            frameTime = (currentTime - lastFrameTime) * 1000 // ms
        }
        
        frameCount += 1
        
        // FPS를 1초마다 업데이트
        if currentTime - fpsUpdateTime >= 1.0 {
            fps = Double(frameCount)
            frameCount = 0
            fpsUpdateTime = currentTime
        }
        
        lastFrameTime = currentTime
    }
}

class PerformanceRenderer: NSObject, MTKViewDelegate {
    var device: MTLDevice!
    var commandQueue: MTLCommandQueue!
    let performanceMonitor: PerformanceMonitor
    
    init(performanceMonitor: PerformanceMonitor) {
        self.performanceMonitor = performanceMonitor
    }
    
    func setupMetal(device: MTLDevice) {
        self.device = device
        
        guard let queue = device.makeCommandQueue() else {
            fatalError("커맨드 큐 생성에 실패했습니다.")
        }
        
        commandQueue = queue
    }
    
    func mtkView(_ view: MTKView, drawableSizeWillChange size: CGSize) {}
    
    func draw(in view: MTKView) {
        // 성능 측정
        DispatchQueue.main.async {
            self.performanceMonitor.updatePerformance()
        }
        
        // 기본 렌더링
        guard let renderPassDescriptor = view.currentRenderPassDescriptor,
              let commandBuffer = commandQueue.makeCommandBuffer(),
              let renderEncoder = commandBuffer.makeRenderCommandEncoder(descriptor: renderPassDescriptor),
              let drawable = view.currentDrawable else {
            return
        }
        
        renderEncoder.endEncoding()
        commandBuffer.present(drawable)
        commandBuffer.commit()
    }
}
```

---

## 8. 다음 단계 준비

### 내일 학습할 내용 (Day 2)
- MTLBuffer 생성과 관리
- 텍스처 로딩과 샘플링
- 메모리 동기화
- 정점 데이터 준비

### 숙제
1. Metal 공식 문서 읽기: "Metal Programming Guide - Fundamentals"
2. WWDC 2014 "Introducing Metal" 세션 시청
3. 오늘 만든 프로젝트 코드 이해하고 주석 추가

### 추가 리소스
- [Metal Programming Guide](https://developer.apple.com/metal/)
- [Metal Shading Language Specification](https://developer.apple.com/metal/Metal-Shading-Language-Specification.pdf)
- [WWDC Metal Sessions](https://developer.apple.com/videos/metal/)

---

## 요약

오늘 학습한 핵심 내용:
✅ Metal의 정의와 장점 이해  
✅ GPU 아키텍처와 CPU의 차이점 학습  
✅ Metal 핵심 객체들(Device, CommandQueue, CommandBuffer) 이해  
✅ 개발환경 설정 및 첫 Metal 앱 생성  
✅ 기본 렌더링 루프 구현  

**마일스톤 달성:** 파란색 화면을 Metal로 렌더링하는 앱 완성! 🎉

내일은 실제 3D 객체를 그리기 위한 버퍼와 텍스처 관리를 배웁니다.