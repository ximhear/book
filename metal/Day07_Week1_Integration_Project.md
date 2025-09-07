# Day 7: Week 1 통합 프로젝트 - 3D 씬 뷰어

## 학습 목표
- Week 1에서 학습한 모든 Metal 개념들을 통합
- 완전한 3D 렌더링 엔진 아키텍처 구현
- 실제 애플리케이션 수준의 코드 조직화
- 성능 측정과 최적화 적용
- 사용자 인터페이스와 상호작용 구현

---

## 1. 프로젝트 개요

### 1.1 3D 씬 뷰어 기능 명세

우리가 구축할 3D 씬 뷰어는 다음 기능들을 포함합니다:

**핵심 기능:**
- 다중 3D 모델 로딩과 렌더링
- 실시간 PBR 조명 시스템
- 그림자 매핑 (Shadow Mapping)
- 여러 카메라 모드 (FPS, Orbit, Fly)
- 실시간 재질과 조명 편집

**고급 기능:**
- 성능 모니터링과 통계
- 다중 렌더링 모드 (와이어프레임, 솔리드, 셰이딩)
- 환경 매핑과 스카이박스
- 포스트 프로세싱 효과

### 1.2 아키텍처 설계

```
SceneViewerApp
├── Core/
│   ├── Renderer/          # 렌더링 엔진 핵심
│   ├── Scene/            # 씬 그래프와 오브젝트 관리
│   ├── Resources/        # 텍스처, 메시, 재질 관리
│   └── Math/             # 수학 유틸리티
├── Rendering/
│   ├── Pipelines/        # 렌더링 파이프라인들
│   ├── Lighting/         # 조명 시스템
│   ├── Shadows/          # 그림자 시스템
│   └── PostProcessing/   # 포스트 프로세싱
├── UI/
│   ├── SceneView/        # Metal 뷰
│   ├── Controls/         # 사용자 인터페이스
│   └── Inspectors/       # 속성 편집기
└── Assets/               # 리소스 파일들
```

---

## 2. 핵심 렌더링 엔진 구현

### 2.1 메인 렌더러 클래스

```swift
import Metal
import MetalKit
import simd

class SceneRenderer: NSObject {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    private let library: MTLLibrary
    
    // 렌더링 시스템들
    private let pipelineManager: PipelineManager
    private let lightingSystem: LightingSystem
    private let shadowSystem: ShadowSystem
    private let resourceManager: ResourceManager
    private let sceneManager: SceneManager
    
    // 렌더링 상태
    private var currentFrameIndex: Int = 0
    private let maxFramesInFlight: Int = 3
    private var frameSemaphore: DispatchSemaphore
    
    // 성능 통계
    private var frameStats: FrameStatistics = FrameStatistics()
    private var lastFrameTime: CFTimeInterval = 0
    
    init(device: MTLDevice) throws {
        self.device = device
        self.commandQueue = device.makeCommandQueue()!
        self.library = device.makeDefaultLibrary()!
        
        self.pipelineManager = PipelineManager(device: device, library: library)
        self.lightingSystem = try LightingSystem(device: device)
        self.shadowSystem = try ShadowSystem(device: device)
        self.resourceManager = ResourceManager(device: device)
        self.sceneManager = SceneManager()
        
        self.frameSemaphore = DispatchSemaphore(value: maxFramesInFlight)
        
        super.init()
        
        try setupRenderingResources()
    }
    
    private func setupRenderingResources() throws {
        // 파이프라인 상태들 생성
        try pipelineManager.createPipelines()
        
        // 기본 씬 설정
        setupDefaultScene()
        
        // 성능 모니터링 초기화
        frameStats.startTime = CACurrentMediaTime()
    }
    
    private func setupDefaultScene() {
        // 기본 카메라
        let camera = PerspectiveCamera()
        camera.transform.position = simd_float3(0, 2, 5)
        camera.lookAt(target: simd_float3(0, 0, 0))
        sceneManager.setActiveCamera(camera)
        
        // 기본 조명
        let mainLight = DirectionalLight(
            direction: simd_float3(-0.3, -0.7, -0.6),
            color: simd_float3(1.0, 0.95, 0.8),
            intensity: 3.0
        )
        lightingSystem.addLight(mainLight)
        
        let fillLight = DirectionalLight(
            direction: simd_float3(0.3, -0.2, 0.7),
            color: simd_float3(0.4, 0.5, 0.7),
            intensity: 1.0
        )
        lightingSystem.addLight(fillLight)
    }
}

// MARK: - MTKViewDelegate
extension SceneRenderer: MTKViewDelegate {
    
    func mtkView(_ view: MTKView, drawableSizeWillChange size: CGSize) {
        sceneManager.activeCamera?.setAspectRatio(Float(size.width / size.height))
        shadowSystem.updateShadowMapSize(Int(size.width), Int(size.height))
    }
    
    func draw(in view: MTKView) {
        frameSemaphore.wait()
        
        let frameStartTime = CACurrentMediaTime()
        let deltaTime = Float(frameStartTime - lastFrameTime)
        lastFrameTime = frameStartTime
        
        guard let commandBuffer = commandQueue.makeCommandBuffer() else {
            frameSemaphore.signal()
            return
        }
        
        commandBuffer.addCompletedHandler { [weak self] _ in
            self?.frameSemaphore.signal()
        }
        
        // 씬 업데이트
        sceneManager.update(deltaTime: deltaTime)
        lightingSystem.update(deltaTime: deltaTime)
        
        // 렌더링 수행
        performRendering(commandBuffer: commandBuffer, view: view)
        
        // 성능 통계 업데이트
        updateFrameStatistics(deltaTime: deltaTime)
        
        // 프레임 인덱스 업데이트
        currentFrameIndex = (currentFrameIndex + 1) % maxFramesInFlight
    }
    
    private func performRendering(commandBuffer: MTLCommandBuffer, view: MTKView) {
        guard let drawable = view.currentDrawable,
              let camera = sceneManager.activeCamera else {
            return
        }
        
        let renderPassDescriptor = view.currentRenderPassDescriptor!
        
        // 1단계: 섀도우 맵 렌더링
        shadowSystem.renderShadowMaps(
            commandBuffer: commandBuffer,
            scene: sceneManager.currentScene,
            lights: lightingSystem.shadowCastingLights
        )
        
        // 2단계: 메인 렌더링 패스
        guard let renderEncoder = commandBuffer.makeRenderCommandEncoder(descriptor: renderPassDescriptor) else {
            return
        }
        
        renderEncoder.label = "Main Render Pass"
        
        // 글로벌 유니폼 설정
        setupGlobalUniforms(renderEncoder: renderEncoder, camera: camera)
        
        // 씬 렌더링
        renderScene(renderEncoder: renderEncoder, camera: camera)
        
        renderEncoder.endEncoding()
        
        commandBuffer.present(drawable)
        commandBuffer.commit()
    }
    
    private func setupGlobalUniforms(renderEncoder: MTLRenderCommandEncoder, camera: PerspectiveCamera) {
        var globalUniforms = GlobalUniforms(
            viewMatrix: camera.viewMatrix,
            projectionMatrix: camera.projectionMatrix,
            viewProjectionMatrix: camera.viewProjectionMatrix,
            cameraPosition: camera.transform.position,
            time: Float(CACurrentMediaTime()),
            deltaTime: frameStats.deltaTime,
            frameIndex: UInt32(currentFrameIndex)
        )
        
        renderEncoder.setVertexBytes(&globalUniforms, 
                                   length: MemoryLayout<GlobalUniforms>.size, 
                                   index: BufferIndex.globalUniforms.rawValue)
        renderEncoder.setFragmentBytes(&globalUniforms, 
                                     length: MemoryLayout<GlobalUniforms>.size, 
                                     index: BufferIndex.globalUniforms.rawValue)
        
        // 조명 데이터 바인딩
        lightingSystem.bindLightingData(renderEncoder: renderEncoder)
        
        // 섀도우 맵 바인딩
        shadowSystem.bindShadowMaps(renderEncoder: renderEncoder)
    }
    
    private func renderScene(renderEncoder: MTLRenderCommandEncoder, camera: PerspectiveCamera) {
        let scene = sceneManager.currentScene
        
        // 프러스텀 컬링
        let frustum = camera.frustum
        let visibleObjects = scene.cullObjects(frustum: frustum)
        
        // 렌더링 배치별로 정렬
        let batches = RenderBatcher.batchObjects(visibleObjects)
        
        for batch in batches {
            renderBatch(batch, renderEncoder: renderEncoder)
        }
        
        // 디버그 렌더링 (옵션)
        if SceneViewerSettings.shared.showDebugInfo {
            renderDebugInfo(renderEncoder: renderEncoder, camera: camera)
        }
    }
    
    private func renderBatch(_ batch: RenderBatch, renderEncoder: MTLRenderCommandEncoder) {
        // 파이프라인 상태 설정
        renderEncoder.setRenderPipelineState(batch.pipelineState)
        renderEncoder.setDepthStencilState(batch.depthStencilState)
        
        for renderable in batch.renderables {
            // 오브젝트별 유니폼 설정
            var objectUniforms = ObjectUniforms(
                modelMatrix: renderable.transform.worldMatrix,
                normalMatrix: renderable.transform.normalMatrix
            )
            
            renderEncoder.setVertexBytes(&objectUniforms,
                                       length: MemoryLayout<ObjectUniforms>.size,
                                       index: BufferIndex.objectUniforms.rawValue)
            
            // 재질 데이터 바인딩
            renderable.material.bind(renderEncoder: renderEncoder)
            
            // 메시 렌더링
            renderable.mesh.render(renderEncoder: renderEncoder)
        }
    }
}
```

### 2.2 씬 관리 시스템

```swift
class SceneManager {
    private(set) var currentScene: Scene
    private(set) var activeCamera: PerspectiveCamera?
    
    // 카메라 컨트롤러들
    private var cameraControllers: [String: CameraController] = [:]
    private var currentCameraController: CameraController?
    
    init() {
        self.currentScene = Scene()
        setupCameraControllers()
    }
    
    private func setupCameraControllers() {
        let orbitController = OrbitCameraController()
        let fpsController = FPSCameraController()
        let flyController = FlyCameraController()
        
        cameraControllers["orbit"] = orbitController
        cameraControllers["fps"] = fpsController
        cameraControllers["fly"] = flyController
        
        // 기본 컨트롤러 설정
        setActiveCameraController("orbit")
    }
    
    func setActiveCamera(_ camera: PerspectiveCamera) {
        activeCamera = camera
        currentCameraController?.setCamera(camera)
    }
    
    func setActiveCameraController(_ name: String) {
        guard let controller = cameraControllers[name] else { return }
        
        currentCameraController = controller
        if let camera = activeCamera {
            controller.setCamera(camera)
        }
    }
    
    func handleInput(_ input: InputEvent) {
        currentCameraController?.handleInput(input)
    }
    
    func update(deltaTime: Float) {
        currentScene.update(deltaTime: deltaTime)
        currentCameraController?.update(deltaTime: deltaTime)
        activeCamera?.updateMatrices()
    }
    
    // 씬 오브젝트 관리
    func addObject(_ object: SceneObject) {
        currentScene.rootNode.addChild(object)
    }
    
    func removeObject(_ object: SceneObject) {
        object.removeFromParent()
    }
    
    func findObject(name: String) -> SceneObject? {
        return currentScene.rootNode.findChild(name: name)
    }
    
    // 씬 로딩/저장
    func loadScene(from url: URL) throws {
        let loader = SceneLoader()
        currentScene = try loader.loadScene(from: url)
    }
    
    func saveScene(to url: URL) throws {
        let exporter = SceneExporter()
        try exporter.saveScene(currentScene, to: url)
    }
}

class Scene {
    let rootNode: SceneNode
    private var objects: [SceneObject] = []
    
    init() {
        self.rootNode = SceneNode()
    }
    
    func update(deltaTime: Float) {
        rootNode.update(deltaTime: deltaTime)
        
        // 애니메이션 업데이트
        for object in objects {
            object.updateAnimation(deltaTime: deltaTime)
        }
    }
    
    func cullObjects(frustum: Frustum) -> [RenderableObject] {
        var visibleObjects: [RenderableObject] = []
        
        rootNode.traverse { node in
            if let renderable = node as? RenderableObject {
                if frustum.intersects(boundingBox: renderable.boundingBox) {
                    visibleObjects.append(renderable)
                }
            }
        }
        
        return visibleObjects
    }
}
```

### 2.3 리소스 관리 시스템

```swift
class ResourceManager {
    private let device: MTLDevice
    private let loader: MTKTextureLoader
    
    // 리소스 캐시
    private var meshCache: [String: Mesh] = [:]
    private var textureCache: [String: MTLTexture] = [:]
    private var materialCache: [String: Material] = [:]
    
    // 비동기 로딩
    private let loadingQueue = DispatchQueue(label: "resource.loading", qos: .utility)
    
    init(device: MTLDevice) {
        self.device = device
        self.loader = MTKTextureLoader(device: device)
        
        createBuiltinResources()
    }
    
    private func createBuiltinResources() {
        // 기본 지오메트리들
        meshCache["cube"] = MeshGenerator.createCube(device: device)
        meshCache["sphere"] = MeshGenerator.createSphere(device: device, segments: 32)
        meshCache["plane"] = MeshGenerator.createPlane(device: device)
        meshCache["cylinder"] = MeshGenerator.createCylinder(device: device)
        
        // 기본 텍스처들
        textureCache["white"] = createSolidColorTexture(color: .white)
        textureCache["black"] = createSolidColorTexture(color: .black)
        textureCache["normal"] = createNormalTexture()
        textureCache["checker"] = createCheckerboardTexture()
        
        // 기본 재질들
        materialCache["default"] = createDefaultMaterial()
        materialCache["metal"] = createMetalMaterial()
        materialCache["plastic"] = createPlasticMaterial()
    }
    
    // 텍스처 로딩
    func loadTexture(name: String, completion: @escaping (MTLTexture?) -> Void) {
        if let cached = textureCache[name] {
            completion(cached)
            return
        }
        
        loadingQueue.async { [weak self] in
            guard let self = self else { return }
            
            guard let url = Bundle.main.url(forResource: name, withExtension: nil) else {
                DispatchQueue.main.async { completion(nil) }
                return
            }
            
            do {
                let texture = try self.loader.newTexture(URL: url, options: [
                    .textureUsage: MTLTextureUsage.shaderRead.rawValue,
                    .textureStorageMode: MTLStorageMode.private.rawValue,
                    .generateMipmaps: true
                ])
                
                DispatchQueue.main.async {
                    self.textureCache[name] = texture
                    completion(texture)
                }
            } catch {
                print("Failed to load texture: \(name), error: \(error)")
                DispatchQueue.main.async { completion(nil) }
            }
        }
    }
    
    // 메시 로딩 (OBJ, FBX 등)
    func loadMesh(name: String, completion: @escaping (Mesh?) -> Void) {
        if let cached = meshCache[name] {
            completion(cached)
            return
        }
        
        loadingQueue.async { [weak self] in
            guard let self = self else { return }
            
            let loader = ModelLoader(device: self.device)
            
            do {
                let mesh = try loader.loadMesh(named: name)
                
                DispatchQueue.main.async {
                    self.meshCache[name] = mesh
                    completion(mesh)
                }
            } catch {
                print("Failed to load mesh: \(name), error: \(error)")
                DispatchQueue.main.async { completion(nil) }
            }
        }
    }
    
    // 재질 생성
    func createMaterial(descriptor: MaterialDescriptor) -> Material {
        let material = PBRMaterial(device: device)
        
        material.albedo = descriptor.albedo
        material.metallic = descriptor.metallic
        material.roughness = descriptor.roughness
        material.emissive = descriptor.emissive
        
        // 텍스처 로딩 (비동기)
        if let albedoTextureName = descriptor.albedoTexture {
            loadTexture(name: albedoTextureName) { texture in
                material.albedoTexture = texture
            }
        }
        
        if let normalTextureName = descriptor.normalTexture {
            loadTexture(name: normalTextureName) { texture in
                material.normalTexture = texture
            }
        }
        
        return material
    }
    
    // 리소스 정리
    func cleanup() {
        meshCache.removeAll()
        textureCache.removeAll()
        materialCache.removeAll()
    }
}

// MARK: - 유틸리티 메서드들
extension ResourceManager {
    
    private func createSolidColorTexture(color: simd_float4) -> MTLTexture? {
        let descriptor = MTLTextureDescriptor.texture2DDescriptor(
            pixelFormat: .rgba8Unorm,
            width: 1,
            height: 1,
            mipmapped: false
        )
        descriptor.usage = .shaderRead
        
        guard let texture = device.makeTexture(descriptor: descriptor) else { return nil }
        
        var pixelColor = [UInt8(color.x * 255), UInt8(color.y * 255), UInt8(color.z * 255), UInt8(color.w * 255)]
        
        texture.replace(region: MTLRegionMake2D(0, 0, 1, 1),
                       mipmapLevel: 0,
                       withBytes: &pixelColor,
                       bytesPerRow: 4)
        
        return texture
    }
    
    private func createCheckerboardTexture(size: Int = 256) -> MTLTexture? {
        let descriptor = MTLTextureDescriptor.texture2DDescriptor(
            pixelFormat: .rgba8Unorm,
            width: size,
            height: size,
            mipmapped: true
        )
        descriptor.usage = .shaderRead
        
        guard let texture = device.makeTexture(descriptor: descriptor) else { return nil }
        
        var pixels = [UInt8](repeating: 0, count: size * size * 4)
        
        for y in 0..<size {
            for x in 0..<size {
                let checkerSize = size / 8
                let isWhite = ((x / checkerSize) + (y / checkerSize)) % 2 == 0
                let color: UInt8 = isWhite ? 255 : 0
                
                let index = (y * size + x) * 4
                pixels[index + 0] = color  // R
                pixels[index + 1] = color  // G
                pixels[index + 2] = color  // B
                pixels[index + 3] = 255    // A
            }
        }
        
        texture.replace(region: MTLRegionMake2D(0, 0, size, size),
                       mipmapLevel: 0,
                       withBytes: pixels,
                       bytesPerRow: size * 4)
        
        return texture
    }
}
```

---

## 3. 사용자 인터페이스 구현

### 3.1 메인 뷰 컨트롤러

```swift
import UIKit
import MetalKit

class SceneViewController: UIViewController {
    
    @IBOutlet weak var metalView: MTKView!
    @IBOutlet weak var controlPanel: UIView!
    @IBOutlet weak var performanceLabel: UILabel!
    @IBOutlet weak var renderModeSegment: UISegmentedControl!
    @IBOutlet weak var lightingIntensitySlider: UISlider!
    
    private var renderer: SceneRenderer!
    private var inputHandler: InputHandler!
    private var uiUpdateTimer: Timer?
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        setupMetalView()
        setupRenderer()
        setupInputHandling()
        setupUI()
        startUIUpdateTimer()
        loadDefaultScene()
    }
    
    private func setupMetalView() {
        guard let device = MTLCreateSystemDefaultDevice() else {
            fatalError("Metal is not supported")
        }
        
        metalView.device = device
        metalView.colorPixelFormat = .bgra8Unorm
        metalView.depthStencilPixelFormat = .depth32Float
        metalView.sampleCount = 4  // 4x MSAA
        metalView.clearColor = MTLClearColor(red: 0.1, green: 0.1, blue: 0.1, alpha: 1.0)
    }
    
    private func setupRenderer() {
        do {
            renderer = try SceneRenderer(device: metalView.device!)
            metalView.delegate = renderer
        } catch {
            fatalError("Failed to initialize renderer: \(error)")
        }
    }
    
    private func setupInputHandling() {
        inputHandler = InputHandler()
        inputHandler.delegate = self
        
        // 제스처 인식기들
        let panGesture = UIPanGestureRecognizer(target: inputHandler, action: #selector(InputHandler.handlePan(_:)))
        let pinchGesture = UIPinchGestureRecognizer(target: inputHandler, action: #selector(InputHandler.handlePinch(_:)))
        let tapGesture = UITapGestureRecognizer(target: inputHandler, action: #selector(InputHandler.handleTap(_:)))
        
        metalView.addGestureRecognizer(panGesture)
        metalView.addGestureRecognizer(pinchGesture)
        metalView.addGestureRecognizer(tapGesture)
    }
    
    private func setupUI() {
        // 렌더 모드 설정
        renderModeSegment.removeAllSegments()
        renderModeSegment.insertSegment(withTitle: "Solid", at: 0, animated: false)
        renderModeSegment.insertSegment(withTitle: "Wireframe", at: 1, animated: false)
        renderModeSegment.insertSegment(withTitle: "Shaded", at: 2, animated: false)
        renderModeSegment.selectedSegmentIndex = 2
        
        // 조명 강도 슬라이더
        lightingIntensitySlider.minimumValue = 0.0
        lightingIntensitySlider.maximumValue = 5.0
        lightingIntensitySlider.value = 1.0
    }
    
    private func startUIUpdateTimer() {
        uiUpdateTimer = Timer.scheduledTimer(withTimeInterval: 0.1, repeats: true) { [weak self] _ in
            self?.updatePerformanceDisplay()
        }
    }
    
    private func updatePerformanceDisplay() {
        let stats = renderer.frameStatistics
        
        let fpsText = String(format: "FPS: %.1f", stats.fps)
        let frameTimeText = String(format: "Frame: %.2fms", stats.frameTime * 1000)
        let triangleCountText = String(format: "Triangles: %d", stats.triangleCount)
        let drawCallsText = String(format: "Draw Calls: %d", stats.drawCalls)
        
        performanceLabel.text = "\(fpsText) | \(frameTimeText) | \(triangleCountText) | \(drawCallsText)"
    }
    
    private func loadDefaultScene() {
        // 기본 오브젝트들 로드
        loadCubeDemo()
        loadSphereDemo()
        loadTeapotModel()
    }
    
    private func loadCubeDemo() {
        let cubeObject = SceneObject(name: "Cube")
        cubeObject.transform.position = simd_float3(-2, 0, 0)
        
        renderer.resourceManager.loadMesh(name: "cube") { mesh in
            cubeObject.mesh = mesh
        }
        
        let metalMaterial = renderer.resourceManager.createMaterial(descriptor: MaterialDescriptor(
            albedo: simd_float3(0.7, 0.7, 0.7),
            metallic: 1.0,
            roughness: 0.1
        ))
        cubeObject.material = metalMaterial
        
        renderer.sceneManager.addObject(cubeObject)
    }
}

// MARK: - UI 이벤트 처리
extension SceneViewController {
    
    @IBAction func renderModeChanged(_ sender: UISegmentedControl) {
        let renderMode: RenderMode
        
        switch sender.selectedSegmentIndex {
        case 0: renderMode = .solid
        case 1: renderMode = .wireframe
        case 2: renderMode = .shaded
        default: renderMode = .shaded
        }
        
        renderer.setRenderMode(renderMode)
    }
    
    @IBAction func lightingIntensityChanged(_ sender: UISlider) {
        renderer.lightingSystem.setGlobalIntensity(sender.value)
    }
    
    @IBAction func resetCamera(_ sender: UIButton) {
        renderer.sceneManager.activeCamera?.resetToDefault()
    }
    
    @IBAction func toggleWireframe(_ sender: UIButton) {
        renderer.toggleWireframe()
    }
    
    @IBAction func exportScreenshot(_ sender: UIButton) {
        guard let image = metalView.currentDrawable?.texture.toUIImage() else { return }
        
        UIImageWriteToSavedPhotosAlbum(image, nil, nil, nil)
        
        // 사용자에게 알림
        let alert = UIAlertController(title: "Screenshot Saved", 
                                    message: "Screenshot has been saved to Photos", 
                                    preferredStyle: .alert)
        alert.addAction(UIAlertAction(title: "OK", style: .default))
        present(alert, animated: true)
    }
}

// MARK: - InputHandlerDelegate
extension SceneViewController: InputHandlerDelegate {
    
    func inputHandler(_ handler: InputHandler, didReceiveInput input: InputEvent) {
        renderer.sceneManager.handleInput(input)
    }
}
```

### 3.2 입력 처리 시스템

```swift
protocol InputHandlerDelegate: AnyObject {
    func inputHandler(_ handler: InputHandler, didReceiveInput input: InputEvent)
}

class InputHandler: NSObject {
    weak var delegate: InputHandlerDelegate?
    
    private var lastPanLocation: CGPoint = .zero
    private var initialPinchScale: Float = 1.0
    
    @objc func handlePan(_ gesture: UIPanGestureRecognizer) {
        let location = gesture.location(in: gesture.view)
        let velocity = gesture.velocity(in: gesture.view)
        
        switch gesture.state {
        case .began:
            lastPanLocation = location
            
        case .changed:
            let deltaX = Float(location.x - lastPanLocation.x)
            let deltaY = Float(location.y - lastPanLocation.y)
            
            let input = InputEvent.pan(
                deltaX: deltaX,
                deltaY: deltaY,
                velocity: simd_float2(Float(velocity.x), Float(velocity.y))
            )
            
            delegate?.inputHandler(self, didReceiveInput: input)
            lastPanLocation = location
            
        case .ended, .cancelled:
            let input = InputEvent.panEnded
            delegate?.inputHandler(self, didReceiveInput: input)
            
        default:
            break
        }
    }
    
    @objc func handlePinch(_ gesture: UIPinchGestureRecognizer) {
        switch gesture.state {
        case .began:
            initialPinchScale = Float(gesture.scale)
            
        case .changed:
            let currentScale = Float(gesture.scale)
            let deltaScale = currentScale - initialPinchScale
            
            let input = InputEvent.pinch(delta: deltaScale, velocity: Float(gesture.velocity))
            delegate?.inputHandler(self, didReceiveInput: input)
            
            initialPinchScale = currentScale
            
        case .ended, .cancelled:
            let input = InputEvent.pinchEnded
            delegate?.inputHandler(self, didReceiveInput: input)
            
        default:
            break
        }
    }
    
    @objc func handleTap(_ gesture: UITapGestureRecognizer) {
        let location = gesture.location(in: gesture.view!)
        let normalizedLocation = simd_float2(
            Float(location.x / gesture.view!.bounds.width),
            Float(location.y / gesture.view!.bounds.height)
        )
        
        let input = InputEvent.tap(location: normalizedLocation)
        delegate?.inputHandler(self, didReceiveInput: input)
    }
}

enum InputEvent {
    case pan(deltaX: Float, deltaY: Float, velocity: simd_float2)
    case panEnded
    case pinch(delta: Float, velocity: Float)
    case pinchEnded
    case tap(location: simd_float2)
}
```

---

## 4. 카메라 컨트롤러 시스템

### 4.1 베이스 카메라 컨트롤러

```swift
protocol CameraController {
    func setCamera(_ camera: PerspectiveCamera)
    func handleInput(_ input: InputEvent)
    func update(deltaTime: Float)
}

class OrbitCameraController: CameraController {
    private var camera: PerspectiveCamera?
    private var target: simd_float3 = simd_float3(0, 0, 0)
    private var distance: Float = 5.0
    private var azimuth: Float = 0.0
    private var elevation: Float = 0.0
    
    private let sensitivity: Float = 0.01
    private let zoomSensitivity: Float = 0.1
    private let minDistance: Float = 0.5
    private let maxDistance: Float = 50.0
    private let maxElevation: Float = Float.pi / 2 - 0.1
    
    func setCamera(_ camera: PerspectiveCamera) {
        self.camera = camera
        updateCameraPosition()
    }
    
    func handleInput(_ input: InputEvent) {
        switch input {
        case .pan(let deltaX, let deltaY, _):
            azimuth += deltaX * sensitivity
            elevation -= deltaY * sensitivity
            elevation = max(-maxElevation, min(maxElevation, elevation))
            updateCameraPosition()
            
        case .pinch(let delta, _):
            distance += delta * zoomSensitivity
            distance = max(minDistance, min(maxDistance, distance))
            updateCameraPosition()
            
        default:
            break
        }
    }
    
    func update(deltaTime: Float) {
        // 부드러운 카메라 이동을 위한 보간
    }
    
    private func updateCameraPosition() {
        guard let camera = camera else { return }
        
        let x = target.x + distance * cos(elevation) * cos(azimuth)
        let y = target.y + distance * sin(elevation)
        let z = target.z + distance * cos(elevation) * sin(azimuth)
        
        camera.transform.position = simd_float3(x, y, z)
        camera.lookAt(target: target)
    }
}

class FPSCameraController: CameraController {
    private var camera: PerspectiveCamera?
    private var yaw: Float = -Float.pi / 2
    private var pitch: Float = 0.0
    private var moveSpeed: Float = 5.0
    
    private let mouseSensitivity: Float = 0.005
    private let maxPitch: Float = Float.pi / 2 - 0.1
    
    func setCamera(_ camera: PerspectiveCamera) {
        self.camera = camera
    }
    
    func handleInput(_ input: InputEvent) {
        guard let camera = camera else { return }
        
        switch input {
        case .pan(let deltaX, let deltaY, _):
            yaw += deltaX * mouseSensitivity
            pitch -= deltaY * mouseSensitivity
            pitch = max(-maxPitch, min(maxPitch, pitch))
            
            updateCameraRotation()
            
        default:
            break
        }
    }
    
    func update(deltaTime: Float) {
        // 키보드 입력이 있다면 여기서 이동 처리
    }
    
    private func updateCameraRotation() {
        guard let camera = camera else { return }
        
        let direction = simd_float3(
            cos(yaw) * cos(pitch),
            sin(pitch),
            sin(yaw) * cos(pitch)
        )
        
        let target = camera.transform.position + direction
        camera.lookAt(target: target)
    }
}
```

---

## 5. 성능 모니터링 시스템

### 5.1 프레임 통계 수집

```swift
struct FrameStatistics {
    var fps: Float = 0.0
    var frameTime: Float = 0.0
    var triangleCount: Int = 0
    var drawCalls: Int = 0
    var vertexCount: Int = 0
    var memoryUsage: UInt64 = 0
    
    // 내부 계산용
    var frameCount: Int = 0
    var startTime: CFTimeInterval = 0.0
    var lastUpdateTime: CFTimeInterval = 0.0
    
    mutating func updateFrame(deltaTime: Float) {
        frameCount += 1
        frameTime = deltaTime
        
        let currentTime = CACurrentMediaTime()
        
        // 1초마다 FPS 계산
        if currentTime - lastUpdateTime >= 1.0 {
            let elapsedTime = currentTime - lastUpdateTime
            fps = Float(frameCount) / Float(elapsedTime)
            
            frameCount = 0
            lastUpdateTime = currentTime
        }
    }
    
    mutating func recordDrawCall(triangles: Int, vertices: Int) {
        drawCalls += 1
        triangleCount += triangles
        vertexCount += vertices
    }
    
    mutating func reset() {
        triangleCount = 0
        drawCalls = 0
        vertexCount = 0
    }
}

class PerformanceMonitor {
    private var statistics = FrameStatistics()
    private var memoryMonitor: MemoryMonitor
    
    init() {
        memoryMonitor = MemoryMonitor()
        statistics.startTime = CACurrentMediaTime()
        statistics.lastUpdateTime = statistics.startTime
    }
    
    func beginFrame() {
        statistics.reset()
    }
    
    func recordDrawCall(mesh: Mesh) {
        statistics.recordDrawCall(
            triangles: mesh.triangleCount,
            vertices: mesh.vertexCount
        )
    }
    
    func endFrame(deltaTime: Float) {
        statistics.updateFrame(deltaTime: deltaTime)
        statistics.memoryUsage = memoryMonitor.getCurrentUsage()
    }
    
    var currentStatistics: FrameStatistics {
        return statistics
    }
}

class MemoryMonitor {
    func getCurrentUsage() -> UInt64 {
        var info = mach_task_basic_info()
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
            return info.resident_size
        }
        
        return 0
    }
}
```

### 5.2 GPU 성능 측정

```swift
class GPUProfiler {
    private let device: MTLDevice
    private var currentFrameProfiler: MTLCommandBufferProfiler?
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func beginProfiling(commandBuffer: MTLCommandBuffer) {
        if #available(iOS 14.0, *) {
            currentFrameProfiler = MTLCommandBufferProfiler()
            commandBuffer.addProfiler(currentFrameProfiler!)
        }
    }
    
    func endProfiling() -> GPUProfilingResults? {
        if #available(iOS 14.0, *), 
           let profiler = currentFrameProfiler {
            
            let results = GPUProfilingResults(
                gpuTime: profiler.gpuTime,
                kernelTime: profiler.kernelTime,
                memoryBandwidth: profiler.memoryBandwidth
            )
            
            currentFrameProfiler = nil
            return results
        }
        
        return nil
    }
}

struct GPUProfilingResults {
    let gpuTime: TimeInterval
    let kernelTime: TimeInterval
    let memoryBandwidth: Double
}
```

---

## 6. 모델 로딩 시스템

### 6.1 OBJ 파일 로더

```swift
import ModelIO
import MetalKit

class ModelLoader {
    private let device: MTLDevice
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func loadMesh(named name: String) throws -> Mesh {
        guard let url = Bundle.main.url(forResource: name, withExtension: "obj") else {
            throw ModelLoadError.fileNotFound(name)
        }
        
        return try loadMesh(from: url)
    }
    
    func loadMesh(from url: URL) throws -> Mesh {
        let asset = MDLAsset(url: url)
        
        guard let modelIOObject = asset.object(at: 0) as? MDLMesh else {
            throw ModelLoadError.invalidFormat
        }
        
        // 버텍스 디스크립터 설정
        let vertexDescriptor = createVertexDescriptor()
        modelIOObject.vertexDescriptor = vertexDescriptor
        
        // Metal 메시로 변환
        let metalKitMesh: MTKMesh
        do {
            metalKitMesh = try MTKMesh(mesh: modelIOObject, device: device)
        } catch {
            throw ModelLoadError.conversionFailed(error)
        }
        
        return Mesh(metalKitMesh: metalKitMesh, device: device)
    }
    
    private func createVertexDescriptor() -> MDLVertexDescriptor {
        let vertexDescriptor = MDLVertexDescriptor()
        
        // Position
        vertexDescriptor.attributes[0] = MDLVertexAttribute(
            name: MDLVertexAttributePosition,
            format: .float3,
            offset: 0,
            bufferIndex: 0
        )
        
        // Normal
        vertexDescriptor.attributes[1] = MDLVertexAttribute(
            name: MDLVertexAttributeNormal,
            format: .float3,
            offset: MemoryLayout<simd_float3>.stride,
            bufferIndex: 0
        )
        
        // Texture Coordinate
        vertexDescriptor.attributes[2] = MDLVertexAttribute(
            name: MDLVertexAttributeTextureCoordinate,
            format: .float2,
            offset: MemoryLayout<simd_float3>.stride * 2,
            bufferIndex: 0
        )
        
        // Buffer Layout
        vertexDescriptor.layouts[0] = MDLVertexBufferLayout(
            stride: MemoryLayout<Vertex>.stride
        )
        
        return vertexDescriptor
    }
}

enum ModelLoadError: Error {
    case fileNotFound(String)
    case invalidFormat
    case conversionFailed(Error)
}

struct Vertex {
    var position: simd_float3
    var normal: simd_float3
    var texCoord: simd_float2
}
```

---

## 7. 설정과 환경설정

### 7.1 설정 관리자

```swift
class SceneViewerSettings: ObservableObject {
    static let shared = SceneViewerSettings()
    
    // 렌더링 설정
    @Published var enableMSAA: Bool = true
    @Published var msaaSampleCount: Int = 4
    @Published var enableShadows: Bool = true
    @Published var shadowMapSize: Int = 1024
    @Published var enablePostProcessing: Bool = true
    
    // 디버그 설정
    @Published var showDebugInfo: Bool = false
    @Published var showWireframe: Bool = false
    @Published var showBoundingBoxes: Bool = false
    @Published var showNormals: Bool = false
    
    // 카메라 설정
    @Published var cameraMode: String = "orbit"
    @Published var cameraMoveSpeed: Float = 5.0
    @Published var cameraMouseSensitivity: Float = 0.005
    
    // 조명 설정
    @Published var globalLightIntensity: Float = 1.0
    @Published var enableIBL: Bool = false
    @Published var enableSSAO: Bool = false
    
    private init() {
        loadSettings()
    }
    
    func saveSettings() {
        let defaults = UserDefaults.standard
        
        defaults.set(enableMSAA, forKey: "enableMSAA")
        defaults.set(msaaSampleCount, forKey: "msaaSampleCount")
        defaults.set(enableShadows, forKey: "enableShadows")
        defaults.set(shadowMapSize, forKey: "shadowMapSize")
        defaults.set(showDebugInfo, forKey: "showDebugInfo")
        defaults.set(cameraMode, forKey: "cameraMode")
        defaults.set(cameraMoveSpeed, forKey: "cameraMoveSpeed")
        defaults.set(globalLightIntensity, forKey: "globalLightIntensity")
    }
    
    func loadSettings() {
        let defaults = UserDefaults.standard
        
        enableMSAA = defaults.object(forKey: "enableMSAA") as? Bool ?? true
        msaaSampleCount = defaults.object(forKey: "msaaSampleCount") as? Int ?? 4
        enableShadows = defaults.object(forKey: "enableShadows") as? Bool ?? true
        shadowMapSize = defaults.object(forKey: "shadowMapSize") as? Int ?? 1024
        showDebugInfo = defaults.object(forKey: "showDebugInfo") as? Bool ?? false
        cameraMode = defaults.object(forKey: "cameraMode") as? String ?? "orbit"
        cameraMoveSpeed = defaults.object(forKey: "cameraMoveSpeed") as? Float ?? 5.0
        globalLightIntensity = defaults.object(forKey: "globalLightIntensity") as? Float ?? 1.0
    }
    
    func resetToDefaults() {
        enableMSAA = true
        msaaSampleCount = 4
        enableShadows = true
        shadowMapSize = 1024
        enablePostProcessing = true
        showDebugInfo = false
        showWireframe = false
        cameraMode = "orbit"
        cameraMoveSpeed = 5.0
        globalLightIntensity = 1.0
        
        saveSettings()
    }
}
```

---

## 8. 과제와 도전 과제

### 과제 1: 기능 확장 (난이도: 초급-중급)

다음 기능들 중 하나 이상을 구현하세요:
- 스카이박스 렌더링
- 파티클 시스템 기초
- 텍스트 렌더링
- 기본적인 애니메이션 시스템

### 과제 2: 최적화 개선 (난이도: 중급)

다음 최적화 기법들을 적용하세요:
- 인스턴스 렌더링
- LOD (Level of Detail) 시스템
- 오클루전 컬링
- 텍스처 아틀라싱

### 과제 3: 고급 기능 구현 (난이도: 고급)

다음 고급 기능들을 구현하세요:
- 지연 렌더링 (Deferred Rendering)
- 포스트 프로세싱 체인
- 고급 그림자 기법 (PCF, PCSS, VSM)
- 실시간 리플렉션

---

## 9. 성능 측정과 최적화

### 9.1 벤치마크 시스템

```swift
class BenchmarkSystem {
    private var scenarios: [BenchmarkScenario] = []
    private var results: [BenchmarkResult] = []
    
    func addScenario(_ scenario: BenchmarkScenario) {
        scenarios.append(scenario)
    }
    
    func runBenchmarks(completion: @escaping ([BenchmarkResult]) -> Void) {
        results.removeAll()
        
        Task {
            for scenario in scenarios {
                let result = await runScenario(scenario)
                results.append(result)
            }
            
            await MainActor.run {
                completion(results)
            }
        }
    }
    
    private func runScenario(_ scenario: BenchmarkScenario) async -> BenchmarkResult {
        let startTime = CACurrentMediaTime()
        
        // 시나리오 실행
        await scenario.run()
        
        let endTime = CACurrentMediaTime()
        let duration = endTime - startTime
        
        return BenchmarkResult(
            scenarioName: scenario.name,
            duration: duration,
            frameCount: scenario.frameCount,
            avgFPS: Float(scenario.frameCount) / Float(duration)
        )
    }
}

struct BenchmarkScenario {
    let name: String
    let frameCount: Int
    let setupBlock: () -> Void
    let renderBlock: () -> Void
    
    func run() async {
        setupBlock()
        
        for _ in 0..<frameCount {
            renderBlock()
            
            // 프레임 간 대기
            try? await Task.sleep(nanoseconds: 16_666_667) // ~60fps
        }
    }
}

struct BenchmarkResult {
    let scenarioName: String
    let duration: TimeInterval
    let frameCount: Int
    let avgFPS: Float
}
```

---

## 10. 결론과 다음 단계

### 10.1 Week 1 학습 성과

이번 주에 우리가 달성한 것들:

1. **Metal 기초**: 디바이스, 커맨드 큐, 버퍼 관리
2. **셰이더 프로그래밍**: MSL을 사용한 버텍스/프래그먼트 셰이더
3. **파이프라인 관리**: PSO와 렌더 패스 최적화
4. **3D 수학**: 변환 매트릭스와 공간 변환
5. **조명 시스템**: PBR과 그림자 매핑
6. **통합 프로젝트**: 완전한 3D 씬 뷰어

### 10.2 Week 2 준비

다음 주에 학습할 고급 주제들:
- 고급 셰이딩 기법
- 컴퓨트 셰이더와 GPU 컴퓨팅
- 포스트 프로세싱과 이미지 효과
- 성능 최적화와 프로파일링
- Metal Performance Shaders (MPS)

### 10.3 프로젝트 확장 아이디어

현재 프로젝트를 확장할 수 있는 방향들:
- VR/AR 지원
- 머신러닝 통합
- 실시간 레이 트레이싱
- 물리 시뮬레이션
- 네트워킹과 멀티플레이어

---

## 요약

Day 7에서는 Week 1의 모든 개념을 통합하여 완전한 3D 씬 뷰어를 구축했습니다:

1. **아키텍처 설계**: 확장 가능한 렌더링 엔진 구조
2. **시스템 통합**: 모든 Metal 컴포넌트들의 조화로운 동작
3. **사용자 인터페이스**: 직관적인 3D 뷰어 UI
4. **성능 최적화**: 실시간 렌더링을 위한 최적화
5. **확장성**: 미래 기능 추가를 위한 유연한 설계

이 프로젝트는 Metal 학습의 중요한 이정표이며, Week 2에서 더 고급 기능들을 추가해나갈 기반이 됩니다. 실제 애플리케이션 개발에 필요한 모든 핵심 요소들을 포함하고 있어, 상용 수준의 3D 애플리케이션 개발 경험을 제공합니다.