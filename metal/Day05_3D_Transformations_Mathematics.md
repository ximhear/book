# Day 5: 3D 변환과 수학

## 학습 목표
- 3D 그래픽스의 기본 수학적 개념 이해
- 벡터와 행렬 연산의 실제 응용
- 모델-뷰-프로젝션 변환 파이프라인 구현
- 좌표계 변환과 공간 변환 마스터
- 카메라 시스템과 뷰포트 변환 구현

---

## 1. 3D 수학 기초

### 1.1 벡터 (Vector) 기초

벡터는 3D 그래픽스의 핵심 요소로, 방향과 크기를 나타냅니다.

```swift
import simd

// 3D 벡터 생성과 기본 연산
let position = simd_float3(1.0, 2.0, 3.0)
let velocity = simd_float3(0.1, 0.0, 0.2)
let acceleration = simd_float3(0.0, -9.8, 0.0)  // 중력

// 벡터 연산
let newPosition = position + velocity
let scaledVelocity = velocity * 2.0
let force = acceleration * 10.0  // 질량 * 가속도

// 벡터의 크기 (길이)
let speed = length(velocity)  // sqrt(vx² + vy² + vz²)

// 벡터 정규화 (단위벡터 만들기)
let direction = normalize(velocity)

// 내적 (Dot Product) - 벡터 간 각도 관련
let dotProduct = dot(position, velocity)
let angle = acos(dotProduct / (length(position) * length(velocity)))

// 외적 (Cross Product) - 수직 벡터 생성
let perpendicular = cross(position, velocity)
```

### 1.2 벡터의 실제 응용

```swift
class VectorMath {
    
    // 두 점 사이의 거리
    static func distance(_ a: simd_float3, _ b: simd_float3) -> Float {
        let diff = a - b
        return length(diff)
    }
    
    // 벡터 간 각도 (라디안)
    static func angleBetween(_ a: simd_float3, _ b: simd_float3) -> Float {
        let dotProd = dot(normalize(a), normalize(b))
        return acos(max(-1.0, min(1.0, dotProd)))  // clamp to avoid NaN
    }
    
    // 벡터 반사 (광선 추적, 물리 시뮬레이션)
    static func reflect(_ incident: simd_float3, normal: simd_float3) -> simd_float3 {
        return incident - 2.0 * dot(incident, normal) * normal
    }
    
    // 벡터 굴절 (스넬의 법칙)
    static func refract(_ incident: simd_float3, normal: simd_float3, eta: Float) -> simd_float3? {
        let i = normalize(incident)
        let n = normalize(normal)
        let cosI = -dot(n, i)
        let sinT2 = eta * eta * (1.0 - cosI * cosI)
        
        if sinT2 > 1.0 { return nil }  // 전반사
        
        let cosT = sqrt(1.0 - sinT2)
        return eta * i + (eta * cosI - cosT) * n
    }
    
    // 선형 보간 (Linear Interpolation)
    static func lerp(_ a: simd_float3, _ b: simd_float3, t: Float) -> simd_float3 {
        return a + t * (b - a)
    }
    
    // 구면 선형 보간 (Spherical Linear Interpolation)
    static func slerp(_ a: simd_float3, _ b: simd_float3, t: Float) -> simd_float3 {
        let theta = angleBetween(a, b)
        let sinTheta = sin(theta)
        
        if abs(sinTheta) < 0.001 {
            return lerp(a, b, t: t)  // 벡터가 거의 평행할 때
        }
        
        let wa = sin((1.0 - t) * theta) / sinTheta
        let wb = sin(t * theta) / sinTheta
        
        return wa * a + wb * b
    }
}
```

### 1.3 행렬 (Matrix) 이해

행렬은 변환을 나타내는 핵심 도구입니다.

```swift
// 4x4 동차 변환 행렬
typealias Matrix4x4 = simd_float4x4

class MatrixMath {
    
    // 단위 행렬 (Identity Matrix)
    static let identity = matrix_identity_float4x4
    
    // 이동 변환 행렬 (Translation)
    static func makeTranslation(_ translation: simd_float3) -> Matrix4x4 {
        var matrix = matrix_identity_float4x4
        matrix.columns.3 = simd_float4(translation, 1.0)
        return matrix
    }
    
    // 크기 변환 행렬 (Scale)
    static func makeScale(_ scale: simd_float3) -> Matrix4x4 {
        return Matrix4x4(
            simd_float4(scale.x, 0, 0, 0),
            simd_float4(0, scale.y, 0, 0),
            simd_float4(0, 0, scale.z, 0),
            simd_float4(0, 0, 0, 1)
        )
    }
    
    // 균등 크기 변환
    static func makeScale(_ scale: Float) -> Matrix4x4 {
        return makeScale(simd_float3(scale, scale, scale))
    }
    
    // X축 회전 행렬
    static func makeRotationX(_ radians: Float) -> Matrix4x4 {
        let cos = cosf(radians)
        let sin = sinf(radians)
        
        return Matrix4x4(
            simd_float4(1, 0, 0, 0),
            simd_float4(0, cos, sin, 0),
            simd_float4(0, -sin, cos, 0),
            simd_float4(0, 0, 0, 1)
        )
    }
    
    // Y축 회전 행렬
    static func makeRotationY(_ radians: Float) -> Matrix4x4 {
        let cos = cosf(radians)
        let sin = sinf(radians)
        
        return Matrix4x4(
            simd_float4(cos, 0, -sin, 0),
            simd_float4(0, 1, 0, 0),
            simd_float4(sin, 0, cos, 0),
            simd_float4(0, 0, 0, 1)
        )
    }
    
    // Z축 회전 행렬
    static func makeRotationZ(_ radians: Float) -> Matrix4x4 {
        let cos = cosf(radians)
        let sin = sinf(radians)
        
        return Matrix4x4(
            simd_float4(cos, sin, 0, 0),
            simd_float4(-sin, cos, 0, 0),
            simd_float4(0, 0, 1, 0),
            simd_float4(0, 0, 0, 1)
        )
    }
    
    // 임의 축 회전 행렬 (Rodrigues' rotation formula)
    static func makeRotation(angle: Float, axis: simd_float3) -> Matrix4x4 {
        let normalizedAxis = normalize(axis)
        let x = normalizedAxis.x
        let y = normalizedAxis.y
        let z = normalizedAxis.z
        let c = cosf(angle)
        let s = sinf(angle)
        let t = 1.0 - c
        
        return Matrix4x4(
            simd_float4(t*x*x + c,   t*x*y + z*s, t*x*z - y*s, 0),
            simd_float4(t*x*y - z*s, t*y*y + c,   t*y*z + x*s, 0),
            simd_float4(t*x*z + y*s, t*y*z - x*s, t*z*z + c,   0),
            simd_float4(0,           0,           0,           1)
        )
    }
}
```

---

## 2. 좌표계와 공간 변환

### 2.1 좌표계 이해

3D 그래픽스에서는 여러 좌표계를 사용합니다:

```
오브젝트 공간 (Object/Model Space)
    ↓ [모델 변환]
월드 공간 (World Space)
    ↓ [뷰 변환]
뷰 공간 (View/Eye Space)
    ↓ [프로젝션 변환]
클립 공간 (Clip Space)
    ↓ [원근 나눗셈]
정규화된 디바이스 좌표 (NDC)
    ↓ [뷰포트 변환]
스크린 공간 (Screen Space)
```

### 2.2 변환 파이프라인 구현

```swift
class TransformPipeline {
    
    struct Transform {
        var translation: simd_float3 = simd_float3(0, 0, 0)
        var rotation: simd_float3 = simd_float3(0, 0, 0)  // 오일러 각도
        var scale: simd_float3 = simd_float3(1, 1, 1)
        
        var matrix: Matrix4x4 {
            // TRS 순서: 크기 → 회전 → 이동
            let T = MatrixMath.makeTranslation(translation)
            let Rx = MatrixMath.makeRotationX(rotation.x)
            let Ry = MatrixMath.makeRotationY(rotation.y)
            let Rz = MatrixMath.makeRotationZ(rotation.z)
            let S = MatrixMath.makeScale(scale)
            
            return T * Ry * Rx * Rz * S
        }
    }
    
    // 모델 변환 (오브젝트 → 월드)
    static func modelMatrix(for transform: Transform) -> Matrix4x4 {
        return transform.matrix
    }
    
    // 뷰 변환 (월드 → 뷰)
    static func viewMatrix(eye: simd_float3, center: simd_float3, up: simd_float3) -> Matrix4x4 {
        let f = normalize(center - eye)  // 전방 벡터
        let s = normalize(cross(f, up))  // 오른쪽 벡터
        let u = cross(s, f)              // 위쪽 벡터
        
        let viewMatrix = Matrix4x4(
            simd_float4(s.x, u.x, -f.x, 0),
            simd_float4(s.y, u.y, -f.y, 0),
            simd_float4(s.z, u.z, -f.z, 0),
            simd_float4(-dot(s, eye), -dot(u, eye), dot(f, eye), 1)
        )
        
        return viewMatrix
    }
    
    // 원근 프로젝션 (뷰 → 클립)
    static func perspectiveProjection(fovY: Float, aspect: Float, near: Float, far: Float) -> Matrix4x4 {
        let yScale = 1.0 / tanf(fovY * 0.5)
        let xScale = yScale / aspect
        let zRange = far - near
        let zScale = -(far + near) / zRange
        let wzScale = -2.0 * far * near / zRange
        
        return Matrix4x4(
            simd_float4(xScale, 0, 0, 0),
            simd_float4(0, yScale, 0, 0),
            simd_float4(0, 0, zScale, -1),
            simd_float4(0, 0, wzScale, 0)
        )
    }
    
    // 직교 프로젝션
    static func orthographicProjection(left: Float, right: Float, bottom: Float, top: Float, near: Float, far: Float) -> Matrix4x4 {
        let xScale = 2.0 / (right - left)
        let yScale = 2.0 / (top - bottom)
        let zScale = -2.0 / (far - near)
        
        let xOffset = -(right + left) / (right - left)
        let yOffset = -(top + bottom) / (top - bottom)
        let zOffset = -(far + near) / (far - near)
        
        return Matrix4x4(
            simd_float4(xScale, 0, 0, 0),
            simd_float4(0, yScale, 0, 0),
            simd_float4(0, 0, zScale, 0),
            simd_float4(xOffset, yOffset, zOffset, 1)
        )
    }
}
```

### 2.3 좌표계 변환 유틸리티

```swift
extension TransformPipeline {
    
    // 점을 한 공간에서 다른 공간으로 변환
    static func transformPoint(_ point: simd_float3, by matrix: Matrix4x4) -> simd_float3 {
        let homogeneousPoint = simd_float4(point, 1.0)
        let transformedPoint = matrix * homogeneousPoint
        
        // 동차 좌표에서 3D 좌표로 변환 (원근 나눗셈)
        if transformedPoint.w != 0 {
            return simd_float3(transformedPoint.x / transformedPoint.w,
                              transformedPoint.y / transformedPoint.w,
                              transformedPoint.z / transformedPoint.w)
        }
        
        return simd_float3(transformedPoint.x, transformedPoint.y, transformedPoint.z)
    }
    
    // 방향 벡터 변환 (이동은 무시)
    static func transformDirection(_ direction: simd_float3, by matrix: Matrix4x4) -> simd_float3 {
        let homogeneousDirection = simd_float4(direction, 0.0)
        let transformedDirection = matrix * homogeneousDirection
        return simd_float3(transformedDirection.x, transformedDirection.y, transformedDirection.z)
    }
    
    // 법선 벡터 변환 (역전치 행렬 사용)
    static func transformNormal(_ normal: simd_float3, by normalMatrix: simd_float3x3) -> simd_float3 {
        return normalize(normalMatrix * normal)
    }
    
    // 법선 변환용 행렬 생성 (모델 행렬의 역전치)
    static func normalMatrix(from modelMatrix: Matrix4x4) -> simd_float3x3 {
        let upperLeft3x3 = simd_float3x3(
            simd_float3(modelMatrix.columns.0.x, modelMatrix.columns.0.y, modelMatrix.columns.0.z),
            simd_float3(modelMatrix.columns.1.x, modelMatrix.columns.1.y, modelMatrix.columns.1.z),
            simd_float3(modelMatrix.columns.2.x, modelMatrix.columns.2.y, modelMatrix.columns.2.z)
        )
        
        return upperLeft3x3.inverse.transpose
    }
}
```

---

## 3. 쿼터니언 (Quaternion)

### 3.1 쿼터니언 기초

쿼터니언은 3D 회전을 표현하는 강력한 방법입니다.

```swift
class QuaternionMath {
    
    // 쿼터니언 생성 (축-각도에서)
    static func quaternion(angle: Float, axis: simd_float3) -> simd_quatf {
        let normalizedAxis = normalize(axis)
        let halfAngle = angle * 0.5
        let sinHalf = sin(halfAngle)
        let cosHalf = cos(halfAngle)
        
        return simd_quatf(
            ix: normalizedAxis.x * sinHalf,
            iy: normalizedAxis.y * sinHalf,
            iz: normalizedAxis.z * sinHalf,
            r: cosHalf
        )
    }
    
    // 오일러 각도에서 쿼터니언 생성
    static func quaternion(eulerAngles: simd_float3) -> simd_quatf {
        let roll = eulerAngles.z * 0.5
        let pitch = eulerAngles.x * 0.5
        let yaw = eulerAngles.y * 0.5
        
        let sinRoll = sin(roll)
        let cosRoll = cos(roll)
        let sinPitch = sin(pitch)
        let cosPitch = cos(pitch)
        let sinYaw = sin(yaw)
        let cosYaw = cos(yaw)
        
        return simd_quatf(
            ix: sinRoll * cosPitch * cosYaw - cosRoll * sinPitch * sinYaw,
            iy: cosRoll * sinPitch * cosYaw + sinRoll * cosPitch * sinYaw,
            iz: cosRoll * cosPitch * sinYaw - sinRoll * sinPitch * cosYaw,
            r: cosRoll * cosPitch * cosYaw + sinRoll * sinPitch * sinYaw
        )
    }
    
    // 쿼터니언에서 오일러 각도 추출
    static func eulerAngles(from quaternion: simd_quatf) -> simd_float3 {
        let q = quaternion
        
        // Roll (x-axis rotation)
        let sinRollCosPitch = 2 * (q.real * q.imag.x + q.imag.y * q.imag.z)
        let cosRollCosPitch = 1 - 2 * (q.imag.x * q.imag.x + q.imag.y * q.imag.y)
        let roll = atan2(sinRollCosPitch, cosRollCosPitch)
        
        // Pitch (y-axis rotation)
        let sinPitch = 2 * (q.real * q.imag.y - q.imag.z * q.imag.x)
        let pitch = abs(sinPitch) >= 1 ? copysign(.pi / 2, sinPitch) : asin(sinPitch)
        
        // Yaw (z-axis rotation)
        let sinYawCosPitch = 2 * (q.real * q.imag.z + q.imag.x * q.imag.y)
        let cosYawCosPitch = 1 - 2 * (q.imag.y * q.imag.y + q.imag.z * q.imag.z)
        let yaw = atan2(sinYawCosPitch, cosYawCosPitch)
        
        return simd_float3(pitch, yaw, roll)
    }
    
    // 쿼터니언을 행렬로 변환
    static func matrix4x4(from quaternion: simd_quatf) -> Matrix4x4 {
        let q = quaternion
        let xx = q.imag.x * q.imag.x
        let yy = q.imag.y * q.imag.y
        let zz = q.imag.z * q.imag.z
        let xy = q.imag.x * q.imag.y
        let xz = q.imag.x * q.imag.z
        let yz = q.imag.y * q.imag.z
        let wx = q.real * q.imag.x
        let wy = q.real * q.imag.y
        let wz = q.real * q.imag.z
        
        return Matrix4x4(
            simd_float4(1 - 2 * (yy + zz), 2 * (xy + wz), 2 * (xz - wy), 0),
            simd_float4(2 * (xy - wz), 1 - 2 * (xx + zz), 2 * (yz + wx), 0),
            simd_float4(2 * (xz + wy), 2 * (yz - wx), 1 - 2 * (xx + yy), 0),
            simd_float4(0, 0, 0, 1)
        )
    }
    
    // 구면 선형 보간 (SLERP)
    static func slerp(from q1: simd_quatf, to q2: simd_quatf, t: Float) -> simd_quatf {
        return simd_slerp(q1, q2, t)
    }
    
    // 쿼터니언 곱셈 (회전 합성)
    static func multiply(_ q1: simd_quatf, _ q2: simd_quatf) -> simd_quatf {
        return q1 * q2
    }
    
    // 벡터를 쿼터니언으로 회전
    static func rotate(_ vector: simd_float3, by quaternion: simd_quatf) -> simd_float3 {
        return quaternion.act(vector)
    }
}
```

### 3.2 쿼터니언 기반 변환 클래스

```swift
class QuaternionTransform {
    var position: simd_float3 = simd_float3(0, 0, 0)
    var rotation: simd_quatf = simd_quatf(angle: 0, axis: simd_float3(0, 1, 0))
    var scale: simd_float3 = simd_float3(1, 1, 1)
    
    var matrix: Matrix4x4 {
        let T = MatrixMath.makeTranslation(position)
        let R = QuaternionMath.matrix4x4(from: rotation)
        let S = MatrixMath.makeScale(scale)
        
        return T * R * S
    }
    
    // 축 중심 회전
    func rotate(angle: Float, axis: simd_float3) {
        let deltaRotation = QuaternionMath.quaternion(angle: angle, axis: axis)
        rotation = rotation * deltaRotation
    }
    
    // 로컬 축 회전
    func rotateLocal(angle: Float, axis: simd_float3) {
        let localAxis = rotation.act(axis)
        rotate(angle: angle, axis: localAxis)
    }
    
    // 특정 방향을 향하도록 회전
    func lookAt(target: simd_float3, up: simd_float3 = simd_float3(0, 1, 0)) {
        let forward = normalize(target - position)
        let right = normalize(cross(forward, up))
        let newUp = cross(right, forward)
        
        // 회전 행렬에서 쿼터니언 생성
        let rotationMatrix = simd_float3x3(right, newUp, -forward)
        rotation = simd_quatf(rotationMatrix)
    }
    
    // 부드러운 회전 (SLERP)
    func smoothRotateTo(_ targetRotation: simd_quatf, speed: Float) {
        rotation = QuaternionMath.slerp(from: rotation, to: targetRotation, t: speed)
    }
}
```

---

## 4. 카메라 시스템

### 4.1 기본 카메라 구현

```swift
class Camera {
    var position: simd_float3 = simd_float3(0, 0, 5)
    var target: simd_float3 = simd_float3(0, 0, 0)
    var up: simd_float3 = simd_float3(0, 1, 0)
    
    // 프로젝션 설정
    var fovY: Float = Float.pi / 4  // 45도
    var aspectRatio: Float = 16.0 / 9.0
    var nearPlane: Float = 0.1
    var farPlane: Float = 1000.0
    
    var viewMatrix: Matrix4x4 {
        return TransformPipeline.viewMatrix(eye: position, center: target, up: up)
    }
    
    var projectionMatrix: Matrix4x4 {
        return TransformPipeline.perspectiveProjection(
            fovY: fovY,
            aspect: aspectRatio,
            near: nearPlane,
            far: farPlane
        )
    }
    
    var viewProjectionMatrix: Matrix4x4 {
        return projectionMatrix * viewMatrix
    }
    
    // 카메라 방향 벡터들
    var forward: simd_float3 {
        return normalize(target - position)
    }
    
    var right: simd_float3 {
        return normalize(cross(forward, up))
    }
    
    var actualUp: simd_float3 {
        return cross(right, forward)
    }
}
```

### 4.2 FPS 스타일 카메라

```swift
class FPSCamera: Camera {
    var yaw: Float = -Float.pi / 2  // -90도
    var pitch: Float = 0.0
    
    private let maxPitch: Float = Float.pi / 2 - 0.1  // 거의 수직
    
    override var target: simd_float3 {
        get {
            let direction = simd_float3(
                cos(yaw) * cos(pitch),
                sin(pitch),
                sin(yaw) * cos(pitch)
            )
            return position + direction
        }
        set {
            let direction = normalize(newValue - position)
            yaw = atan2(direction.z, direction.x)
            pitch = asin(direction.y)
        }
    }
    
    func rotate(deltaYaw: Float, deltaPitch: Float) {
        yaw += deltaYaw
        pitch += deltaPitch
        
        // Pitch 제한
        pitch = max(-maxPitch, min(maxPitch, pitch))
    }
    
    func moveForward(_ distance: Float) {
        let direction = forward
        position += direction * distance
    }
    
    func moveBackward(_ distance: Float) {
        moveForward(-distance)
    }
    
    func moveRight(_ distance: Float) {
        let direction = right
        position += direction * distance
    }
    
    func moveLeft(_ distance: Float) {
        moveRight(-distance)
    }
    
    func moveUp(_ distance: Float) {
        position.y += distance
    }
    
    func moveDown(_ distance: Float) {
        moveUp(-distance)
    }
}
```

### 4.3 궤도 카메라 (Orbit Camera)

```swift
class OrbitCamera: Camera {
    var center: simd_float3 = simd_float3(0, 0, 0)
    var distance: Float = 5.0
    var azimuth: Float = 0.0    // 수평 각도
    var elevation: Float = 0.0  // 수직 각도
    
    private let minDistance: Float = 0.1
    private let maxDistance: Float = 100.0
    private let maxElevation: Float = Float.pi / 2 - 0.1
    
    override var position: simd_float3 {
        get {
            let x = center.x + distance * cos(elevation) * cos(azimuth)
            let y = center.y + distance * sin(elevation)
            let z = center.z + distance * cos(elevation) * sin(azimuth)
            return simd_float3(x, y, z)
        }
        set {
            let offset = newValue - center
            distance = length(offset)
            azimuth = atan2(offset.z, offset.x)
            elevation = asin(offset.y / distance)
        }
    }
    
    override var target: simd_float3 {
        get { return center }
        set { center = newValue }
    }
    
    func orbit(deltaAzimuth: Float, deltaElevation: Float) {
        azimuth += deltaAzimuth
        elevation += deltaElevation
        
        // Elevation 제한
        elevation = max(-maxElevation, min(maxElevation, elevation))
        
        // Azimuth 정규화
        while azimuth > Float.pi { azimuth -= 2 * Float.pi }
        while azimuth < -Float.pi { azimuth += 2 * Float.pi }
    }
    
    func zoom(_ delta: Float) {
        distance += delta
        distance = max(minDistance, min(maxDistance, distance))
    }
    
    func pan(_ deltaX: Float, _ deltaY: Float) {
        let rightVector = right
        let upVector = actualUp
        
        center += rightVector * deltaX + upVector * deltaY
    }
}
```

---

## 5. 고급 변환 기법

### 5.1 스키닝과 본 변환

```swift
struct Bone {
    var transform: QuaternionTransform
    var inverseBindPose: Matrix4x4
    var parent: Int? = nil
    var children: [Int] = []
    
    var finalTransform: Matrix4x4 {
        return transform.matrix * inverseBindPose
    }
}

class Skeleton {
    private var bones: [Bone] = []
    private var boneMatrices: [Matrix4x4] = []
    
    func addBone(_ bone: Bone) -> Int {
        bones.append(bone)
        boneMatrices.append(Matrix4x4())
        return bones.count - 1
    }
    
    func updateBoneMatrices() {
        // 루트 본부터 계층적으로 업데이트
        for i in 0..<bones.count {
            if bones[i].parent == nil {
                updateBoneRecursive(boneIndex: i, parentMatrix: MatrixMath.identity)
            }
        }
    }
    
    private func updateBoneRecursive(boneIndex: Int, parentMatrix: Matrix4x4) {
        let bone = bones[boneIndex]
        let worldMatrix = parentMatrix * bone.transform.matrix
        boneMatrices[boneIndex] = worldMatrix * bone.inverseBindPose
        
        // 자식 본들 업데이트
        for childIndex in bone.children {
            updateBoneRecursive(boneIndex: childIndex, parentMatrix: worldMatrix)
        }
    }
    
    func getBoneMatrices() -> [Matrix4x4] {
        return boneMatrices
    }
}
```

### 5.2 인스턴싱을 위한 변환 매트릭스

```swift
class InstancedTransforms {
    private var transforms: [TransformPipeline.Transform] = []
    private var matrices: [Matrix4x4] = []
    private var dirty: Bool = true
    
    func addInstance(_ transform: TransformPipeline.Transform) {
        transforms.append(transform)
        dirty = true
    }
    
    func updateInstance(at index: Int, transform: TransformPipeline.Transform) {
        guard index < transforms.count else { return }
        transforms[index] = transform
        dirty = true
    }
    
    func getMatrices() -> [Matrix4x4] {
        if dirty {
            updateMatrices()
        }
        return matrices
    }
    
    private func updateMatrices() {
        matrices = transforms.map { $0.matrix }
        dirty = false
    }
    
    // GPU 버퍼로 복사하기 위한 데이터 준비
    func getMatrixData() -> Data {
        let matrices = getMatrices()
        return matrices.withUnsafeBufferPointer { buffer in
            Data(buffer: buffer)
        }
    }
    
    // 특정 패턴으로 인스턴스 생성 (예: 격자)
    func createGridInstances(rows: Int, columns: Int, spacing: Float) {
        transforms.removeAll()
        
        let offsetX = Float(columns - 1) * spacing * 0.5
        let offsetZ = Float(rows - 1) * spacing * 0.5
        
        for row in 0..<rows {
            for col in 0..<columns {
                var transform = TransformPipeline.Transform()
                transform.translation = simd_float3(
                    Float(col) * spacing - offsetX,
                    0,
                    Float(row) * spacing - offsetZ
                )
                transforms.append(transform)
            }
        }
        
        dirty = true
    }
    
    // 원형 패턴으로 인스턴스 생성
    func createCircleInstances(count: Int, radius: Float) {
        transforms.removeAll()
        
        let angleStep = 2.0 * Float.pi / Float(count)
        
        for i in 0..<count {
            let angle = Float(i) * angleStep
            var transform = TransformPipeline.Transform()
            transform.translation = simd_float3(
                cos(angle) * radius,
                0,
                sin(angle) * radius
            )
            transform.rotation.y = angle + Float.pi  // 중심을 향하도록
            transforms.append(transform)
        }
        
        dirty = true
    }
}
```

---

## 6. 공간 분할과 최적화

### 6.1 프러스텀 컬링

```swift
struct Frustum {
    private var planes: [simd_float4] = Array(repeating: simd_float4(), count: 6)
    
    mutating func update(viewProjection: Matrix4x4) {
        let m = viewProjection
        
        // 왼쪽 면
        planes[0] = simd_float4(m[0][3] + m[0][0], m[1][3] + m[1][0], m[2][3] + m[2][0], m[3][3] + m[3][0])
        // 오른쪽 면
        planes[1] = simd_float4(m[0][3] - m[0][0], m[1][3] - m[1][0], m[2][3] - m[2][0], m[3][3] - m[3][0])
        // 아래쪽 면
        planes[2] = simd_float4(m[0][3] + m[0][1], m[1][3] + m[1][1], m[2][3] + m[2][1], m[3][3] + m[3][1])
        // 위쪽 면
        planes[3] = simd_float4(m[0][3] - m[0][1], m[1][3] - m[1][1], m[2][3] - m[2][1], m[3][3] - m[3][1])
        // 근거리 면
        planes[4] = simd_float4(m[0][3] + m[0][2], m[1][3] + m[1][2], m[2][3] + m[2][2], m[3][3] + m[3][2])
        // 원거리 면
        planes[5] = simd_float4(m[0][3] - m[0][2], m[1][3] - m[1][2], m[2][3] - m[2][2], m[3][3] - m[3][2])
        
        // 평면 정규화
        for i in 0..<6 {
            let length = length(simd_float3(planes[i].x, planes[i].y, planes[i].z))
            planes[i] /= length
        }
    }
    
    func contains(point: simd_float3) -> Bool {
        for plane in planes {
            if dot(simd_float3(plane.x, plane.y, plane.z), point) + plane.w < 0 {
                return false
            }
        }
        return true
    }
    
    func intersects(sphere: (center: simd_float3, radius: Float)) -> Bool {
        for plane in planes {
            let distance = dot(simd_float3(plane.x, plane.y, plane.z), sphere.center) + plane.w
            if distance < -sphere.radius {
                return false
            }
        }
        return true
    }
    
    func intersects(aabb: AABB) -> Bool {
        for plane in planes {
            let normal = simd_float3(plane.x, plane.y, plane.z)
            let positive = simd_float3(
                normal.x > 0 ? aabb.max.x : aabb.min.x,
                normal.y > 0 ? aabb.max.y : aabb.min.y,
                normal.z > 0 ? aabb.max.z : aabb.min.z
            )
            
            if dot(normal, positive) + plane.w < 0 {
                return false
            }
        }
        return true
    }
}

struct AABB {
    var min: simd_float3
    var max: simd_float3
    
    var center: simd_float3 {
        return (min + max) * 0.5
    }
    
    var size: simd_float3 {
        return max - min
    }
    
    func contains(_ point: simd_float3) -> Bool {
        return point.x >= min.x && point.x <= max.x &&
               point.y >= min.y && point.y <= max.y &&
               point.z >= min.z && point.z <= max.z
    }
    
    func intersects(_ other: AABB) -> Bool {
        return min.x <= other.max.x && max.x >= other.min.x &&
               min.y <= other.max.y && max.y >= other.min.y &&
               min.z <= other.max.z && max.z >= other.min.z
    }
}
```

---

## 7. 실습 프로젝트: 3D 씬 뷰어

### 7.1 씬 그래프 구현

```swift
class SceneNode {
    var transform: QuaternionTransform = QuaternionTransform()
    var parent: SceneNode?
    var children: [SceneNode] = []
    var meshes: [Mesh] = []
    
    private var worldMatrixCache: Matrix4x4?
    private var worldMatrixDirty: Bool = true
    
    var localMatrix: Matrix4x4 {
        return transform.matrix
    }
    
    var worldMatrix: Matrix4x4 {
        if worldMatrixDirty {
            if let parent = parent {
                worldMatrixCache = parent.worldMatrix * localMatrix
            } else {
                worldMatrixCache = localMatrix
            }
            worldMatrixDirty = false
        }
        return worldMatrixCache ?? localMatrix
    }
    
    func addChild(_ child: SceneNode) {
        child.parent = self
        children.append(child)
        markWorldMatrixDirty()
    }
    
    func removeFromParent() {
        parent?.children.removeAll { $0 === self }
        parent = nil
    }
    
    func markWorldMatrixDirty() {
        worldMatrixDirty = true
        worldMatrixCache = nil
        
        // 자식들도 더티 표시
        for child in children {
            child.markWorldMatrixDirty()
        }
    }
    
    // 변환 함수들
    func translate(_ translation: simd_float3) {
        transform.position += translation
        markWorldMatrixDirty()
    }
    
    func rotate(angle: Float, axis: simd_float3) {
        transform.rotate(angle: angle, axis: axis)
        markWorldMatrixDirty()
    }
    
    func scale(_ scale: simd_float3) {
        transform.scale = scale
        markWorldMatrixDirty()
    }
}

class Scene {
    var rootNode: SceneNode = SceneNode()
    var camera: Camera = Camera()
    var lights: [Light] = []
    
    func update(deltaTime: Float) {
        // 씬 업데이트 로직
        updateNodes(node: rootNode, deltaTime: deltaTime)
    }
    
    private func updateNodes(node: SceneNode, deltaTime: Float) {
        // 노드별 업데이트 로직 (애니메이션 등)
        
        for child in node.children {
            updateNodes(node: child, deltaTime: deltaTime)
        }
    }
    
    func render(encoder: MTLRenderCommandEncoder) {
        let viewMatrix = camera.viewMatrix
        let projectionMatrix = camera.projectionMatrix
        let viewProjectionMatrix = projectionMatrix * viewMatrix
        
        // 프러스텀 컬링
        var frustum = Frustum()
        frustum.update(viewProjection: viewProjectionMatrix)
        
        renderNode(node: rootNode, encoder: encoder, 
                  viewMatrix: viewMatrix, 
                  projectionMatrix: projectionMatrix,
                  frustum: frustum)
    }
    
    private func renderNode(node: SceneNode, 
                           encoder: MTLRenderCommandEncoder,
                           viewMatrix: Matrix4x4,
                           projectionMatrix: Matrix4x4,
                           frustum: Frustum) {
        
        let modelMatrix = node.worldMatrix
        let mvpMatrix = projectionMatrix * viewMatrix * modelMatrix
        
        // 컬링 체크 (메시가 있는 경우)
        if !node.meshes.isEmpty {
            // AABB 체크 (실제로는 메시의 바운딩 박스 사용)
            let boundingBox = AABB(min: simd_float3(-1, -1, -1), max: simd_float3(1, 1, 1))
            
            if frustum.intersects(aabb: boundingBox) {
                // 유니폼 설정
                var uniforms = Uniforms(
                    modelMatrix: modelMatrix,
                    viewMatrix: viewMatrix,
                    projectionMatrix: projectionMatrix,
                    mvpMatrix: mvpMatrix
                )
                
                encoder.setVertexBytes(&uniforms, length: MemoryLayout<Uniforms>.size, index: 1)
                
                // 메시 렌더링
                for mesh in node.meshes {
                    mesh.render(encoder: encoder)
                }
            }
        }
        
        // 자식 노드들 재귀적 렌더링
        for child in node.children {
            renderNode(node: child, encoder: encoder, 
                      viewMatrix: viewMatrix, 
                      projectionMatrix: projectionMatrix,
                      frustum: frustum)
        }
    }
}

struct Uniforms {
    var modelMatrix: Matrix4x4
    var viewMatrix: Matrix4x4
    var projectionMatrix: Matrix4x4
    var mvpMatrix: Matrix4x4
}
```

---

## 8. 과제와 연습문제

### 과제 1: 태양계 시뮬레이션 (난이도: 초급)

다음을 구현하세요:
- 태양을 중심으로 공전하는 행성들
- 각 행성의 자전과 공전
- 달과 같은 위성 시스템
- 시간 배속 조절 기능

### 과제 2: 3D 모델 뷰어 (난이도: 중급)

다음 기능을 포함한 3D 모델 뷰어를 만드세요:
- 마우스로 카메라 조작 (궤도, 팬, 줌)
- 여러 조명 모드
- 와이어프레임/솔리드 전환
- 애니메이션 재생

### 과제 3: 물리 기반 변환 시스템 (난이도: 고급)

다음을 구현하세요:
- 관성과 각운동량을 고려한 회전
- 스프링 기반 부드러운 이동
- 충돌 감지와 반응
- IK(Inverse Kinematics) 체인

---

## 9. 성능 최적화

### 9.1 행렬 연산 최적화

```swift
class OptimizedTransforms {
    
    // 자주 사용되는 변환들을 캐시
    private static var identityMatrix = matrix_identity_float4x4
    private static var cachedTranslations: [simd_float3: Matrix4x4] = [:]
    private static var cachedRotations: [(Float, simd_float3): Matrix4x4] = [:]
    
    // 변환 순서 최적화 (가장 저렴한 변환부터)
    static func optimizedTransform(translation: simd_float3?, 
                                  rotation: simd_quatf?, 
                                  scale: simd_float3?) -> Matrix4x4 {
        var result = identityMatrix
        
        // 크기 변환 (가장 저렴)
        if let scale = scale, scale != simd_float3(1, 1, 1) {
            result = MatrixMath.makeScale(scale)
        }
        
        // 회전 (중간 비용)
        if let rotation = rotation, rotation != simd_quatf(angle: 0, axis: simd_float3(0, 1, 0)) {
            result = QuaternionMath.matrix4x4(from: rotation) * result
        }
        
        // 이동 (가장 저렴)
        if let translation = translation, translation != simd_float3(0, 0, 0) {
            result = MatrixMath.makeTranslation(translation) * result
        }
        
        return result
    }
    
    // 배치 행렬 연산
    static func batchMatrixMultiply(_ matrices: [Matrix4x4], by transform: Matrix4x4) -> [Matrix4x4] {
        return matrices.map { transform * $0 }
    }
}
```

---

## 10. 다음 단계 준비

### 10.1 Day 6 예고

다음 강의에서 다룰 내용:
- 조명 모델 (Lambert, Blinn-Phong, PBR)
- 그림자 기법 (Shadow Mapping)
- 고급 셰이딩 기법
- 재질과 텍스처 시스템

### 10.2 추가 학습 자료

**수학 참고서:**
- "3D Math Primer for Graphics and Game Development"
- "Real-Time Rendering" - 수학 부분
- "Linear Algebra Done Right"

**온라인 리소스:**
- Khan Academy - Linear Algebra
- 3Blue1Brown - Essence of Linear Algebra
- Immersive Math

---

## 요약

Day 5에서는 3D 그래픽스의 수학적 기초를 학습했습니다:

1. **벡터와 행렬**: 3D 공간에서의 기본 연산
2. **변환 파이프라인**: 모델-뷰-프로젝션 변환
3. **쿼터니언**: 효율적인 3D 회전 표현
4. **카메라 시스템**: FPS와 궤도 카메라 구현
5. **공간 최적화**: 프러스텀 컬링과 바운딩 볼륨
6. **실습**: 씬 그래프와 3D 뷰어 구현

3D 수학은 그래픽스 프로그래밍의 핵심입니다. 이러한 개념들을 확실히 이해하고 실습을 통해 익숙해지는 것이 중요합니다. 다음 강의에서는 이러한 기하학적 변환 위에 현실적인 조명과 셰이딩을 구현해보겠습니다.