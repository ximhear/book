# Day 13: Metal Performance Shaders (MPS)

## Learning Objectives

By the end of this lesson, you will be able to:

1. **Understand the Metal Performance Shaders framework** and its capabilities for high-performance computing
2. **Implement image processing operations** using MPS for computer vision and filtering
3. **Design neural network inference pipelines** with MPS CNN operations
4. **Master matrix operations and linear algebra** computations using MPS
5. **Integrate MPS with custom Metal shaders** for hybrid GPU computing solutions
6. **Optimize MPS performance** through proper resource management and pipeline design
7. **Debug and profile MPS operations** for maximum efficiency
8. **Apply MPS to real-world problems** in machine learning, image processing, and scientific computing

## Introduction to Metal Performance Shaders

Metal Performance Shaders (MPS) is Apple's framework for high-performance, GPU-accelerated compute operations. MPS provides optimized implementations of common algorithms in image processing, linear algebra, machine learning, and ray tracing, all designed to maximize GPU utilization on Apple hardware.

### MPS Architecture Overview

MPS is organized into several key components:

1. **MPS Core** - Base classes and resource management
2. **MPS Image** - Image processing and computer vision operations
3. **MPS Matrix** - Linear algebra and matrix operations
4. **MPS Neural Network** - Deep learning inference operations
5. **MPS Ray Intersector** - Ray tracing acceleration structures

### Advantages of Using MPS

1. **Highly Optimized**: Hand-tuned for Apple GPU architectures
2. **Easy Integration**: Seamless integration with Metal rendering pipelines
3. **Cross-Platform**: Works across iOS, macOS, and tvOS
4. **Memory Efficient**: Optimized memory usage patterns
5. **Performance**: Often outperforms custom implementations

## MPS Setup and Basic Operations

### MPS Command Buffer Integration

```swift
import MetalPerformanceShaders

class MPSManager {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    
    init(device: MTLDevice) {
        self.device = device
        self.commandQueue = device.makeCommandQueue()!
    }
    
    func executeOperation<T: MPSKernel>(_ operation: T, 
                                       source: MTLTexture, 
                                       destination: MTLTexture) {
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return }
        
        commandBuffer.label = "MPS Operation"
        
        operation.encode(commandBuffer: commandBuffer, 
                        sourceTexture: source, 
                        destinationTexture: destination)
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
    }
    
    func executeImageOperation(_ operation: MPSUnaryImageKernel,
                              source: MPSImage,
                              destination: MPSImage) {
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return }
        
        operation.encode(commandBuffer: commandBuffer, 
                        sourceImage: source, 
                        destinationImage: destination)
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
    }
}
```

### MPS Image and Texture Management

```swift
class MPSImageManager {
    private let device: MTLDevice
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func createMPSImage(width: Int, height: Int, 
                       featureChannels: Int = 4,
                       pixelFormat: MTLPixelFormat = .rgba8Unorm) -> MPSImage? {
        
        let descriptor = MPSImageDescriptor(channelFormat: .float16,
                                          width: width,
                                          height: height,
                                          featureChannels: featureChannels)
        
        return MPSImage(device: device, imageDescriptor: descriptor)
    }
    
    func createTemporaryImage(commandBuffer: MTLCommandBuffer,
                             descriptor: MPSImageDescriptor) -> MPSTemporaryImage {
        return MPSTemporaryImage(commandBuffer: commandBuffer, imageDescriptor: descriptor)
    }
    
    func convertTextureToMPSImage(_ texture: MTLTexture) -> MPSImage? {
        let descriptor = MPSImageDescriptor(channelFormat: .float16,
                                          width: texture.width,
                                          height: texture.height,
                                          featureChannels: 4)
        
        let mpsImage = MPSImage(device: device, imageDescriptor: descriptor)
        
        // Copy texture data to MPS image if needed
        guard let commandBuffer = device.makeCommandQueue()?.makeCommandBuffer() else {
            return mpsImage
        }
        
        let copyKernel = MPSImageCopy(device: device)
        copyKernel.encode(commandBuffer: commandBuffer, 
                         sourceTexture: texture, 
                         destinationImage: mpsImage)
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return mpsImage
    }
}
```

## Image Processing with MPS

### Basic Image Filtering Operations

```swift
class MPSImageProcessor {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    
    // Pre-created kernels for reuse
    private let gaussianBlur: MPSImageGaussianBlur
    private let sobelEdgeDetection: MPSImageSobel
    private let histogram: MPSImageHistogram
    private let thresholdBinary: MPSImageThresholdBinary
    
    init(device: MTLDevice) {
        self.device = device
        self.commandQueue = device.makeCommandQueue()!
        
        // Initialize kernels
        self.gaussianBlur = MPSImageGaussianBlur(device: device, sigma: 2.0)
        self.sobelEdgeDetection = MPSImageSobel(device: device)
        self.histogram = MPSImageHistogram(device: device, histogramInfo: nil)
        self.thresholdBinary = MPSImageThresholdBinary(device: device, 
                                                      thresholdValue: 0.5, 
                                                      maximumValue: 1.0, 
                                                      linearGrayColorTransform: nil)
    }
    
    func applyGaussianBlur(to image: MPSImage, sigma: Float = 2.0) -> MPSImage? {
        let blurKernel = MPSImageGaussianBlur(device: device, sigma: sigma)
        
        guard let commandBuffer = commandQueue.makeCommandBuffer(),
              let outputImage = createOutputImage(like: image) else { return nil }
        
        blurKernel.encode(commandBuffer: commandBuffer, 
                         sourceImage: image, 
                         destinationImage: outputImage)
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return outputImage
    }
    
    func detectEdges(in image: MPSImage) -> MPSImage? {
        guard let commandBuffer = commandQueue.makeCommandBuffer(),
              let outputImage = createOutputImage(like: image) else { return nil }
        
        sobelEdgeDetection.encode(commandBuffer: commandBuffer,
                                 sourceImage: image,
                                 destinationImage: outputImage)
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return outputImage
    }
    
    func computeHistogram(of image: MPSImage) -> MTLBuffer? {
        let histogramSize = 256 * 4 * MemoryLayout<UInt32>.stride // RGBA channels
        guard let histogramBuffer = device.makeBuffer(length: histogramSize, 
                                                     options: .storageModeShared),
              let commandBuffer = commandQueue.makeCommandBuffer() else { return nil }
        
        histogram.encode(to: commandBuffer,
                        sourceTexture: image.texture,
                        histogram: histogramBuffer,
                        histogramOffset: 0)
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return histogramBuffer
    }
    
    func applyThreshold(to image: MPSImage, threshold: Float = 0.5) -> MPSImage? {
        let thresholdKernel = MPSImageThresholdBinary(device: device,
                                                     thresholdValue: threshold,
                                                     maximumValue: 1.0,
                                                     linearGrayColorTransform: nil)
        
        guard let commandBuffer = commandQueue.makeCommandBuffer(),
              let outputImage = createOutputImage(like: image) else { return nil }
        
        thresholdKernel.encode(commandBuffer: commandBuffer,
                              sourceImage: image,
                              destinationImage: outputImage)
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return outputImage
    }
    
    private func createOutputImage(like inputImage: MPSImage) -> MPSImage? {
        let descriptor = MPSImageDescriptor(channelFormat: inputImage.featureChannelFormat,
                                          width: inputImage.width,
                                          height: inputImage.height,
                                          featureChannels: inputImage.featureChannels)
        
        return MPSImage(device: device, imageDescriptor: descriptor)
    }
}
```

### Advanced Image Processing Pipeline

```swift
class AdvancedImageProcessor {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    
    init(device: MTLDevice) {
        self.device = device
        self.commandQueue = device.makeCommandQueue()!
    }
    
    func processImagePipeline(input: MPSImage, 
                             operations: [ImageOperation]) -> MPSImage? {
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return nil }
        
        var currentImage = input
        
        for operation in operations {
            guard let nextImage = applyOperation(operation, 
                                               to: currentImage, 
                                               commandBuffer: commandBuffer) else { 
                return nil 
            }
            currentImage = nextImage
        }
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return currentImage
    }
    
    private func applyOperation(_ operation: ImageOperation, 
                               to image: MPSImage,
                               commandBuffer: MTLCommandBuffer) -> MPSImage? {
        
        let outputImage = createOutputImage(like: image)
        
        switch operation {
        case .gaussianBlur(let sigma):
            let kernel = MPSImageGaussianBlur(device: device, sigma: sigma)
            kernel.encode(commandBuffer: commandBuffer, 
                         sourceImage: image, 
                         destinationImage: outputImage)
            
        case .morphologyDilation(let radius):
            let kernel = MPSImageDilate(device: device, kernelWidth: radius, kernelHeight: radius)
            kernel.encode(commandBuffer: commandBuffer,
                         sourceImage: image,
                         destinationImage: outputImage)
            
        case .morphologyErosion(let radius):
            let kernel = MPSImageErode(device: device, kernelWidth: radius, kernelHeight: radius)
            kernel.encode(commandBuffer: commandBuffer,
                         sourceImage: image,
                         destinationImage: outputImage)
            
        case .convolution(let weights, let width, let height):
            let kernel = MPSImageConvolution(device: device,
                                           kernelWidth: width,
                                           kernelHeight: height,
                                           weights: weights)
            kernel.encode(commandBuffer: commandBuffer,
                         sourceImage: image,
                         destinationImage: outputImage)
            
        case .scale(let scaleX, let scaleY):
            let transform = MPSScaleTransform(scaleX: Double(scaleX), 
                                            scaleY: Double(scaleY), 
                                            translateX: 0, 
                                            translateY: 0)
            let kernel = MPSImageLanczosScale(device: device)
            withUnsafePointer(to: transform) { transformPtr in
                kernel.scaleTransform = transformPtr
                kernel.encode(commandBuffer: commandBuffer,
                             sourceImage: image,
                             destinationImage: outputImage)
            }
        }
        
        return outputImage
    }
    
    private func createOutputImage(like inputImage: MPSImage) -> MPSImage {
        let descriptor = MPSImageDescriptor(channelFormat: inputImage.featureChannelFormat,
                                          width: inputImage.width,
                                          height: inputImage.height,
                                          featureChannels: inputImage.featureChannels)
        
        return MPSImage(device: device, imageDescriptor: descriptor)
    }
}

enum ImageOperation {
    case gaussianBlur(sigma: Float)
    case morphologyDilation(radius: Int)
    case morphologyErosion(radius: Int)
    case convolution(weights: [Float], width: Int, height: Int)
    case scale(scaleX: Float, scaleY: Float)
}
```

## Neural Network Operations with MPS

### CNN Layer Implementation

```swift
class MPSNeuralNetwork {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    
    // Network layers
    private var convolutionLayers: [MPSCNNConvolution] = []
    private var poolingLayers: [MPSCNNPooling] = []
    private var fullyConnectedLayers: [MPSCNNFullyConnected] = []
    private var activationLayers: [MPSCNNNeuron] = []
    
    init(device: MTLDevice) {
        self.device = device
        self.commandQueue = device.makeCommandQueue()!
    }
    
    func setupSimpleClassificationNetwork() {
        // Convolution layer 1: 32 filters, 3x3 kernel
        if let conv1 = createConvolutionLayer(inputChannels: 3,
                                            outputChannels: 32,
                                            kernelWidth: 3,
                                            kernelHeight: 3) {
            convolutionLayers.append(conv1)
        }
        
        // ReLU activation
        let relu1 = MPSCNNNeuronReLU(device: device, a: 0.0)
        activationLayers.append(relu1)
        
        // Max pooling 2x2
        let pool1 = MPSCNNPoolingMax(device: device, kernelWidth: 2, kernelHeight: 2, strideInPixelsX: 2, strideInPixelsY: 2)
        poolingLayers.append(pool1)
        
        // Convolution layer 2: 64 filters, 3x3 kernel
        if let conv2 = createConvolutionLayer(inputChannels: 32,
                                            outputChannels: 64,
                                            kernelWidth: 3,
                                            kernelHeight: 3) {
            convolutionLayers.append(conv2)
        }
        
        // ReLU activation
        let relu2 = MPSCNNNeuronReLU(device: device, a: 0.0)
        activationLayers.append(relu2)
        
        // Max pooling 2x2
        let pool2 = MPSCNNPoolingMax(device: device, kernelWidth: 2, kernelHeight: 2, strideInPixelsX: 2, strideInPixelsY: 2)
        poolingLayers.append(pool2)
        
        // Fully connected layer: 128 neurons
        if let fc1 = createFullyConnectedLayer(inputChannels: 64 * 7 * 7, // Assuming 28x28 input -> 7x7 after pooling
                                              outputChannels: 128) {
            fullyConnectedLayers.append(fc1)
        }
        
        // ReLU activation
        let relu3 = MPSCNNNeuronReLU(device: device, a: 0.0)
        activationLayers.append(relu3)
        
        // Output layer: 10 classes
        if let fc2 = createFullyConnectedLayer(inputChannels: 128,
                                              outputChannels: 10) {
            fullyConnectedLayers.append(fc2)
        }
        
        // Softmax activation
        let softmax = MPSCNNSoftMax(device: device)
        activationLayers.append(softmax)
    }
    
    private func createConvolutionLayer(inputChannels: Int,
                                       outputChannels: Int,
                                       kernelWidth: Int,
                                       kernelHeight: Int) -> MPSCNNConvolution? {
        
        // Create convolution descriptor
        let descriptor = MPSCNNConvolutionDescriptor(kernelWidth: kernelWidth,
                                                   kernelHeight: kernelHeight,
                                                   inputFeatureChannels: inputChannels,
                                                   outputFeatureChannels: outputChannels)
        
        descriptor.strideInPixelsX = 1
        descriptor.strideInPixelsY = 1
        descriptor.groups = 1
        
        // Create random weights and biases for demonstration
        let weightsCount = kernelWidth * kernelHeight * inputChannels * outputChannels
        let weights = (0..<weightsCount).map { _ in Float.random(in: -0.1...0.1) }
        let biases = (0..<outputChannels).map { _ in Float.random(in: -0.1...0.1) }
        
        // Create data source
        let dataSource = ConvolutionDataSource(weights: weights, biases: biases, descriptor: descriptor)
        
        return MPSCNNConvolution(device: device, convolutionDescriptor: descriptor, kernelWeights: dataSource.weights, biasTerms: dataSource.biases, flags: .none)
    }
    
    private func createFullyConnectedLayer(inputChannels: Int,
                                          outputChannels: Int) -> MPSCNNFullyConnected? {
        
        // Create descriptor
        let descriptor = MPSCNNConvolutionDescriptor(kernelWidth: 1,
                                                   kernelHeight: 1,
                                                   inputFeatureChannels: inputChannels,
                                                   outputFeatureChannels: outputChannels)
        
        // Create random weights and biases
        let weightsCount = inputChannels * outputChannels
        let weights = (0..<weightsCount).map { _ in Float.random(in: -0.1...0.1) }
        let biases = (0..<outputChannels).map { _ in Float.random(in: -0.1...0.1) }
        
        return MPSCNNFullyConnected(device: device, convolutionDescriptor: descriptor, kernelWeights: weights, biasTerms: biases, flags: .none)
    }
    
    func runInference(input: MPSImage) -> MPSImage? {
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return nil }
        
        var currentImage = input
        var layerIndex = 0
        
        // Process convolution layers
        for (convIndex, convLayer) in convolutionLayers.enumerated() {
            let outputImage = createIntermediateImage(for: convLayer, input: currentImage)
            
            convLayer.encode(commandBuffer: commandBuffer,
                           sourceImage: currentImage,
                           destinationImage: outputImage)
            
            currentImage = outputImage
            
            // Apply activation if available
            if layerIndex < activationLayers.count {
                let activationOutput = createIntermediateImage(for: activationLayers[layerIndex], input: currentImage)
                activationLayers[layerIndex].encode(commandBuffer: commandBuffer,
                                                  sourceImage: currentImage,
                                                  destinationImage: activationOutput)
                currentImage = activationOutput
                layerIndex += 1
            }
            
            // Apply pooling if available
            if convIndex < poolingLayers.count {
                let poolingOutput = createIntermediateImage(for: poolingLayers[convIndex], input: currentImage)
                poolingLayers[convIndex].encode(commandBuffer: commandBuffer,
                                              sourceImage: currentImage,
                                              destinationImage: poolingOutput)
                currentImage = poolingOutput
            }
        }
        
        // Process fully connected layers
        for (fcIndex, fcLayer) in fullyConnectedLayers.enumerated() {
            let outputImage = createIntermediateImage(for: fcLayer, input: currentImage)
            
            fcLayer.encode(commandBuffer: commandBuffer,
                          sourceImage: currentImage,
                          destinationImage: outputImage)
            
            currentImage = outputImage
            
            // Apply activation if available
            if layerIndex < activationLayers.count {
                let activationOutput = createIntermediateImage(for: activationLayers[layerIndex], input: currentImage)
                activationLayers[layerIndex].encode(commandBuffer: commandBuffer,
                                                  sourceImage: currentImage,
                                                  destinationImage: activationOutput)
                currentImage = activationOutput
                layerIndex += 1
            }
        }
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return currentImage
    }
    
    private func createIntermediateImage(for layer: Any, input: MPSImage) -> MPSImage {
        // This would need proper implementation based on layer output dimensions
        let descriptor = MPSImageDescriptor(channelFormat: .float16,
                                          width: input.width,
                                          height: input.height,
                                          featureChannels: input.featureChannels)
        
        return MPSImage(device: device, imageDescriptor: descriptor)
    }
}

// Helper class for convolution data source
class ConvolutionDataSource {
    let weights: UnsafePointer<Float>
    let biases: UnsafePointer<Float>
    private let weightsArray: [Float]
    private let biasesArray: [Float]
    
    init(weights: [Float], biases: [Float], descriptor: MPSCNNConvolutionDescriptor) {
        self.weightsArray = weights
        self.biasesArray = biases
        self.weights = UnsafePointer(weightsArray)
        self.biases = UnsafePointer(biasesArray)
    }
}
```

### Pre-trained Model Loading

```swift
class MPSModelLoader {
    private let device: MTLDevice
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func loadModel(from url: URL) -> MPSNNGraph? {
        // Load a pre-trained model from Core ML or custom format
        // This is a simplified example
        
        do {
            let modelData = try Data(contentsOf: url)
            return parseModelData(modelData)
        } catch {
            print("Failed to load model: \(error)")
            return nil
        }
    }
    
    private func parseModelData(_ data: Data) -> MPSNNGraph? {
        // Parse model data and create MPS neural network graph
        // This would involve parsing layer definitions, weights, etc.
        
        let imageDescriptor = MPSImageDescriptor(channelFormat: .float16,
                                               width: 224,
                                               height: 224,
                                               featureChannels: 3)
        
        // Create input node
        let inputNode = MPSNNImageNode(handle: nil)
        
        // Build network graph
        var currentNode = inputNode
        
        // Add layers based on model definition
        // This is where you'd parse the actual model structure
        
        // Example: Add a convolution layer
        let convDescriptor = MPSCNNConvolutionDescriptor(kernelWidth: 3,
                                                       kernelHeight: 3,
                                                       inputFeatureChannels: 3,
                                                       outputFeatureChannels: 32)
        
        // In a real implementation, you'd load actual weights from the model file
        let weights = Array(repeating: Float(0.1), count: 3 * 3 * 3 * 32)
        let biases = Array(repeating: Float(0.0), count: 32)
        
        let convNode = MPSCNNConvolutionNode(source: currentNode,
                                           weights: MPSCNNConvolutionDataSource(weights: weights, biases: biases, descriptor: convDescriptor))
        
        currentNode = convNode
        
        // Add more layers...
        
        // Create the final graph
        guard let outputImage = currentNode.resultImage else { return nil }
        
        return MPSNNGraph(device: device,
                         resultImage: outputImage,
                         resultImageIsNeeded: true)
    }
}

// Custom data source implementation
class MPSCNNConvolutionDataSource: NSObject, MPSCNNConvolutionDataSource {
    private let weightsArray: [Float]
    private let biasesArray: [Float]
    private let descriptor: MPSCNNConvolutionDescriptor
    
    init(weights: [Float], biases: [Float], descriptor: MPSCNNConvolutionDescriptor) {
        self.weightsArray = weights
        self.biasesArray = biases
        self.descriptor = descriptor
        super.init()
    }
    
    func dataType() -> MPSDataType {
        return .float32
    }
    
    func descriptor() -> MPSCNNConvolutionDescriptor {
        return descriptor
    }
    
    func weights() -> UnsafeMutableRawPointer {
        return UnsafeMutableRawPointer(mutating: weightsArray)
    }
    
    func biasTerms() -> UnsafeMutablePointer<Float>? {
        return UnsafeMutablePointer(mutating: biasesArray)
    }
    
    func load() -> Bool {
        return true
    }
    
    func purge() {
        // Clean up resources if needed
    }
    
    func label() -> String? {
        return "Custom Convolution Data Source"
    }
}
```

## Matrix Operations with MPS

### Linear Algebra Operations

```swift
class MPSMatrixProcessor {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    
    init(device: MTLDevice) {
        self.device = device
        self.commandQueue = device.makeCommandQueue()!
    }
    
    func createMatrix(rows: Int, columns: Int, data: [Float]? = nil) -> MPSMatrix? {
        let descriptor = MPSMatrixDescriptor(rows: rows,
                                           columns: columns,
                                           rowBytes: columns * MemoryLayout<Float>.stride,
                                           dataType: .float32)
        
        let matrix = MPSMatrix(device: device, descriptor: descriptor)
        
        if let data = data {
            let buffer = matrix.data
            let pointer = buffer.contents().bindMemory(to: Float.self, capacity: data.count)
            for (index, value) in data.enumerated() {
                pointer[index] = value
            }
        }
        
        return matrix
    }
    
    func multiplyMatrices(_ matrixA: MPSMatrix, _ matrixB: MPSMatrix) -> MPSMatrix? {
        guard matrixA.columns == matrixB.rows else {
            print("Matrix dimensions incompatible for multiplication")
            return nil
        }
        
        let resultDescriptor = MPSMatrixDescriptor(rows: matrixA.rows,
                                                 columns: matrixB.columns,
                                                 rowBytes: matrixB.columns * MemoryLayout<Float>.stride,
                                                 dataType: .float32)
        
        let resultMatrix = MPSMatrix(device: device, descriptor: resultDescriptor)
        
        let multiplication = MPSMatrixMultiplication(device: device,
                                                   transposeLeft: false,
                                                   transposeRight: false,
                                                   resultRows: matrixA.rows,
                                                   resultColumns: matrixB.columns,
                                                   interiorColumns: matrixA.columns,
                                                   alpha: 1.0,
                                                   beta: 0.0)
        
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return nil }
        
        multiplication.encode(commandBuffer: commandBuffer,
                            leftMatrix: matrixA,
                            rightMatrix: matrixB,
                            resultMatrix: resultMatrix)
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return resultMatrix
    }
    
    func solveLinearSystem(_ matrixA: MPSMatrix, _ vectorB: MPSMatrix) -> MPSMatrix? {
        // Solve Ax = b using LU decomposition
        let decomposition = MPSMatrixDecompositionLU(device: device,
                                                   rows: matrixA.rows,
                                                   columns: matrixA.columns)
        
        let resultDescriptor = MPSMatrixDescriptor(rows: vectorB.rows,
                                                 columns: vectorB.columns,
                                                 rowBytes: vectorB.columns * MemoryLayout<Float>.stride,
                                                 dataType: .float32)
        
        let resultMatrix = MPSMatrix(device: device, descriptor: resultDescriptor)
        
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return nil }
        
        // Factorize A
        decomposition.encode(commandBuffer: commandBuffer, sourceMatrix: matrixA)
        
        // Solve the system
        let solve = MPSMatrixSolveLU(device: device,
                                   transpose: false,
                                   order: matrixA.rows,
                                   numberOfRightHandSides: vectorB.columns)
        
        solve.encode(commandBuffer: commandBuffer,
                    sourceMatrix: decomposition.resultMatrix,
                    rightHandSideMatrix: vectorB,
                    solutionMatrix: resultMatrix)
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return resultMatrix
    }
    
    func computeEigenvalues(of matrix: MPSMatrix) -> MPSVector? {
        // Compute eigenvalues using MPS
        let eigenSolver = MPSMatrixFindTopK(device: device,
                                          numberOfTopKValues: UInt(matrix.rows),
                                          indexType: .uint32)
        
        let eigenvalueDescriptor = MPSVectorDescriptor(length: matrix.rows, dataType: .float32)
        let eigenvalues = MPSVector(device: device, descriptor: eigenvalueDescriptor)
        
        let indexDescriptor = MPSVectorDescriptor(length: matrix.rows, dataType: .uint32)
        let indices = MPSVector(device: device, descriptor: indexDescriptor)
        
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return nil }
        
        eigenSolver.encode(commandBuffer: commandBuffer,
                          matrix: matrix,
                          resultIndexVector: indices,
                          resultValueVector: eigenvalues)
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return eigenvalues
    }
}
```

### Advanced Matrix Algorithms

```swift
class AdvancedMatrixOperations {
    private let device: MTLDevice
    private let matrixProcessor: MPSMatrixProcessor
    
    init(device: MTLDevice) {
        self.device = device
        self.matrixProcessor = MPSMatrixProcessor(device: device)
    }
    
    func performSVD(matrix: MPSMatrix) -> (U: MPSMatrix?, S: MPSVector?, V: MPSMatrix?)? {
        // Singular Value Decomposition using MPS
        let svd = MPSMatrixDecompositionCholesky(device: device, lower: true, order: matrix.rows)
        
        // This is a simplified example - actual SVD implementation would be more complex
        guard let commandBuffer = device.makeCommandQueue()?.makeCommandBuffer() else { return nil }
        
        svd.encode(commandBuffer: commandBuffer, sourceMatrix: matrix)
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        // Return decomposed matrices
        // In a real implementation, you'd properly construct U, S, and V matrices
        return (U: nil, S: nil, V: nil)
    }
    
    func performPCA(data: MPSMatrix, components: Int) -> (principal: MPSMatrix?, explained: MPSVector?)? {
        // Principal Component Analysis implementation
        
        // 1. Center the data (subtract mean)
        let meanVector = computeMean(of: data)
        guard let centeredData = subtractMean(from: data, mean: meanVector) else { return nil }
        
        // 2. Compute covariance matrix
        guard let covarianceMatrix = computeCovariance(of: centeredData) else { return nil }
        
        // 3. Compute eigenvalues and eigenvectors
        guard let eigenvalues = matrixProcessor.computeEigenvalues(of: covarianceMatrix) else { return nil }
        
        // 4. Select top components
        // This would involve sorting eigenvalues and selecting top components
        
        return (principal: nil, explained: eigenvalues)
    }
    
    private func computeMean(of matrix: MPSMatrix) -> MPSVector? {
        let meanDescriptor = MPSVectorDescriptor(length: matrix.columns, dataType: .float32)
        let meanVector = MPSVector(device: device, descriptor: meanDescriptor)
        
        let meanKernel = MPSMatrixSum(device: device,
                                     rows: matrix.rows,
                                     columns: matrix.columns,
                                     transpose: false)
        
        guard let commandBuffer = device.makeCommandQueue()?.makeCommandBuffer() else { return nil }
        
        meanKernel.encode(commandBuffer: commandBuffer,
                         sourceMatrix: matrix,
                         resultVector: meanVector)
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return meanVector
    }
    
    private func subtractMean(from matrix: MPSMatrix, mean: MPSVector) -> MPSMatrix? {
        // Create result matrix
        let resultDescriptor = MPSMatrixDescriptor(rows: matrix.rows,
                                                 columns: matrix.columns,
                                                 rowBytes: matrix.rowBytes,
                                                 dataType: matrix.dataType)
        
        let resultMatrix = MPSMatrix(device: device, descriptor: resultDescriptor)
        
        // Subtract mean from each row
        // This would require a custom kernel or multiple operations
        
        return resultMatrix
    }
    
    private func computeCovariance(of matrix: MPSMatrix) -> MPSMatrix? {
        // Compute covariance matrix: (1/n) * X^T * X
        let transposeDescriptor = MPSMatrixDescriptor(rows: matrix.columns,
                                                    columns: matrix.rows,
                                                    rowBytes: matrix.rows * MemoryLayout<Float>.stride,
                                                    dataType: matrix.dataType)
        
        let transposedMatrix = MPSMatrix(device: device, descriptor: transposeDescriptor)
        
        // Transpose operation would be implemented here
        // Then multiply transposed matrix with original
        
        return matrixProcessor.multiplyMatrices(transposedMatrix, matrix)
    }
}
```

## Integration with Custom Shaders

### Hybrid MPS-Custom Shader Pipeline

```swift
class HybridProcessor {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    private let customShaderLibrary: MTLLibrary
    private let mpsProcessor: MPSImageProcessor
    
    init(device: MTLDevice) throws {
        self.device = device
        self.commandQueue = device.makeCommandQueue()!
        self.customShaderLibrary = try device.makeDefaultLibrary()!
        self.mpsProcessor = MPSImageProcessor(device: device)
    }
    
    func processImageWithHybridPipeline(input: MPSImage) -> MPSImage? {
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return nil }
        
        // Step 1: MPS Gaussian blur
        guard let blurredImage = mpsProcessor.applyGaussianBlur(to: input, sigma: 2.0) else { return nil }
        
        // Step 2: Custom shader for artistic effect
        guard let artisticImage = applyCustomArtisticEffect(to: blurredImage, commandBuffer: commandBuffer) else { return nil }
        
        // Step 3: MPS edge detection
        guard let edgeImage = mpsProcessor.detectEdges(in: artisticImage) else { return nil }
        
        // Step 4: Custom shader for composition
        guard let finalImage = composeImages(original: input, processed: edgeImage, commandBuffer: commandBuffer) else { return nil }
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return finalImage
    }
    
    private func applyCustomArtisticEffect(to image: MPSImage, commandBuffer: MTLCommandBuffer) -> MPSImage? {
        guard let function = customShaderLibrary.makeFunction(name: "artisticEffectShader"),
              let pipelineState = try? device.makeComputePipelineState(function: function) else { return nil }
        
        let outputDescriptor = MPSImageDescriptor(channelFormat: image.featureChannelFormat,
                                                width: image.width,
                                                height: image.height,
                                                featureChannels: image.featureChannels)
        
        let outputImage = MPSImage(device: device, imageDescriptor: outputDescriptor)
        
        guard let computeEncoder = commandBuffer.makeComputeCommandEncoder() else { return nil }
        
        computeEncoder.setComputePipelineState(pipelineState)
        computeEncoder.setTexture(image.texture, index: 0)
        computeEncoder.setTexture(outputImage.texture, index: 1)
        
        let threadgroupSize = MTLSize(width: 16, height: 16, depth: 1)
        let threadgroupCount = MTLSize(width: (image.width + 15) / 16,
                                     height: (image.height + 15) / 16,
                                     depth: 1)
        
        computeEncoder.dispatchThreadgroups(threadgroupCount, threadsPerThreadgroup: threadgroupSize)
        computeEncoder.endEncoding()
        
        return outputImage
    }
    
    private func composeImages(original: MPSImage, processed: MPSImage, commandBuffer: MTLCommandBuffer) -> MPSImage? {
        guard let function = customShaderLibrary.makeFunction(name: "imageCompositionShader"),
              let pipelineState = try? device.makeComputePipelineState(function: function) else { return nil }
        
        let outputDescriptor = MPSImageDescriptor(channelFormat: original.featureChannelFormat,
                                                width: original.width,
                                                height: original.height,
                                                featureChannels: original.featureChannels)
        
        let outputImage = MPSImage(device: device, imageDescriptor: outputDescriptor)
        
        guard let computeEncoder = commandBuffer.makeComputeCommandEncoder() else { return nil }
        
        computeEncoder.setComputePipelineState(pipelineState)
        computeEncoder.setTexture(original.texture, index: 0)
        computeEncoder.setTexture(processed.texture, index: 1)
        computeEncoder.setTexture(outputImage.texture, index: 2)
        
        var compositionParams = CompositionParams(blendFactor: 0.7, threshold: 0.5)
        computeEncoder.setBytes(&compositionParams, length: MemoryLayout<CompositionParams>.stride, index: 0)
        
        let threadgroupSize = MTLSize(width: 16, height: 16, depth: 1)
        let threadgroupCount = MTLSize(width: (original.width + 15) / 16,
                                     height: (original.height + 15) / 16,
                                     depth: 1)
        
        computeEncoder.dispatchThreadgroups(threadgroupCount, threadsPerThreadgroup: threadgroupSize)
        computeEncoder.endEncoding()
        
        return outputImage
    }
}

struct CompositionParams {
    let blendFactor: Float
    let threshold: Float
}
```

### Custom Shader Implementations

```metal
// Custom artistic effect shader
#include <metal_stdlib>
using namespace metal;

kernel void artisticEffectShader(
    texture2d<float, access::read> inputTexture [[texture(0)]],
    texture2d<float, access::write> outputTexture [[texture(1)]],
    uint2 gid [[thread_position_in_grid]]
) {
    if (gid.x >= outputTexture.get_width() || gid.y >= outputTexture.get_height()) {
        return;
    }
    
    float2 uv = float2(gid) / float2(outputTexture.get_width(), outputTexture.get_height());
    
    // Sample original color
    float4 color = inputTexture.read(gid);
    
    // Apply artistic transformation
    float3 hsv = rgbToHsv(color.rgb);
    hsv.y *= 1.5; // Increase saturation
    hsv.z = pow(hsv.z, 0.8); // Adjust brightness curve
    
    float3 artisticColor = hsvToRgb(hsv);
    
    // Add some noise for texture
    float noise = fract(sin(dot(uv, float2(12.9898, 78.233))) * 43758.5453);
    artisticColor += (noise - 0.5) * 0.05;
    
    outputTexture.write(float4(artisticColor, color.a), gid);
}

// Image composition shader
kernel void imageCompositionShader(
    texture2d<float, access::read> originalTexture [[texture(0)]],
    texture2d<float, access::read> processedTexture [[texture(1)]],
    texture2d<float, access::write> outputTexture [[texture(2)]],
    constant CompositionParams& params [[buffer(0)]],
    uint2 gid [[thread_position_in_grid]]
) {
    if (gid.x >= outputTexture.get_width() || gid.y >= outputTexture.get_height()) {
        return;
    }
    
    float4 original = originalTexture.read(gid);
    float4 processed = processedTexture.read(gid);
    
    // Edge-aware blending
    float edgeStrength = length(processed.rgb);
    float blendAmount = (edgeStrength > params.threshold) ? params.blendFactor : 0.0;
    
    float4 result = mix(original, processed, blendAmount);
    outputTexture.write(result, gid);
}

// Helper functions
float3 rgbToHsv(float3 rgb) {
    float3 hsv;
    float minVal = min(min(rgb.r, rgb.g), rgb.b);
    float maxVal = max(max(rgb.r, rgb.g), rgb.b);
    float delta = maxVal - minVal;
    
    hsv.z = maxVal; // Value
    
    if (maxVal != 0.0) {
        hsv.y = delta / maxVal; // Saturation
    } else {
        hsv.y = 0.0;
    }
    
    if (delta == 0.0) {
        hsv.x = 0.0; // Hue
    } else {
        if (rgb.r == maxVal) {
            hsv.x = (rgb.g - rgb.b) / delta;
        } else if (rgb.g == maxVal) {
            hsv.x = 2.0 + (rgb.b - rgb.r) / delta;
        } else {
            hsv.x = 4.0 + (rgb.r - rgb.g) / delta;
        }
        
        hsv.x *= 60.0;
        if (hsv.x < 0.0) {
            hsv.x += 360.0;
        }
        hsv.x /= 360.0;
    }
    
    return hsv;
}

float3 hsvToRgb(float3 hsv) {
    float h = hsv.x * 360.0;
    float s = hsv.y;
    float v = hsv.z;
    
    float c = v * s;
    float x = c * (1.0 - abs(fmod(h / 60.0, 2.0) - 1.0));
    float m = v - c;
    
    float3 rgb;
    if (h < 60.0) {
        rgb = float3(c, x, 0.0);
    } else if (h < 120.0) {
        rgb = float3(x, c, 0.0);
    } else if (h < 180.0) {
        rgb = float3(0.0, c, x);
    } else if (h < 240.0) {
        rgb = float3(0.0, x, c);
    } else if (h < 300.0) {
        rgb = float3(x, 0.0, c);
    } else {
        rgb = float3(c, 0.0, x);
    }
    
    return rgb + m;
}
```

## Performance Optimization for MPS

### MPS Resource Management

```swift
class MPSResourceManager {
    private let device: MTLDevice
    private var imagePool: [String: [MPSImage]] = [:]
    private var matrixPool: [String: [MPSMatrix]] = [:]
    private let poolLock = NSLock()
    
    init(device: MTLDevice) {
        self.device = device
    }
    
    func acquireImage(width: Int, height: Int, channels: Int, format: MPSImageFeatureChannelFormat = .float16) -> MPSImage {
        let key = "\(width)x\(height)x\(channels)_\(format)"
        
        poolLock.lock()
        defer { poolLock.unlock() }
        
        if var images = imagePool[key], !images.isEmpty {
            return images.removeLast()
        }
        
        let descriptor = MPSImageDescriptor(channelFormat: format,
                                          width: width,
                                          height: height,
                                          featureChannels: channels)
        
        return MPSImage(device: device, imageDescriptor: descriptor)
    }
    
    func releaseImage(_ image: MPSImage) {
        let key = "\(image.width)x\(image.height)x\(image.featureChannels)_\(image.featureChannelFormat)"
        
        poolLock.lock()
        defer { poolLock.unlock() }
        
        if imagePool[key] == nil {
            imagePool[key] = []
        }
        
        // Limit pool size
        if imagePool[key]!.count < 10 {
            imagePool[key]!.append(image)
        }
    }
    
    func acquireMatrix(rows: Int, columns: Int) -> MPSMatrix {
        let key = "\(rows)x\(columns)"
        
        poolLock.lock()
        defer { poolLock.unlock() }
        
        if var matrices = matrixPool[key], !matrices.isEmpty {
            return matrices.removeLast()
        }
        
        let descriptor = MPSMatrixDescriptor(rows: rows,
                                           columns: columns,
                                           rowBytes: columns * MemoryLayout<Float>.stride,
                                           dataType: .float32)
        
        return MPSMatrix(device: device, descriptor: descriptor)
    }
    
    func releaseMatrix(_ matrix: MPSMatrix) {
        let key = "\(matrix.rows)x\(matrix.columns)"
        
        poolLock.lock()
        defer { poolLock.unlock() }
        
        if matrixPool[key] == nil {
            matrixPool[key] = []
        }
        
        if matrixPool[key]!.count < 10 {
            matrixPool[key]!.append(matrix)
        }
    }
    
    func clearPools() {
        poolLock.lock()
        defer { poolLock.unlock() }
        
        imagePool.removeAll()
        matrixPool.removeAll()
    }
}
```

### Batch Processing Optimization

```swift
class MPSBatchProcessor {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    private let resourceManager: MPSResourceManager
    
    init(device: MTLDevice) {
        self.device = device
        self.commandQueue = device.makeCommandQueue()!
        self.resourceManager = MPSResourceManager(device: device)
    }
    
    func processBatchOfImages<T: MPSUnaryImageKernel>(_ images: [MPSImage], 
                                                     with kernel: T) -> [MPSImage] {
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return [] }
        
        var results: [MPSImage] = []
        
        for image in images {
            let outputImage = resourceManager.acquireImage(width: image.width,
                                                         height: image.height,
                                                         channels: image.featureChannels,
                                                         format: image.featureChannelFormat)
            
            kernel.encode(commandBuffer: commandBuffer,
                         sourceImage: image,
                         destinationImage: outputImage)
            
            results.append(outputImage)
        }
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return results
    }
    
    func processBatchOfMatrices(_ matrices: [(MPSMatrix, MPSMatrix)]) -> [MPSMatrix] {
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return [] }
        
        var results: [MPSMatrix] = []
        
        for (matrixA, matrixB) in matrices {
            let resultMatrix = resourceManager.acquireMatrix(rows: matrixA.rows, 
                                                           columns: matrixB.columns)
            
            let multiplication = MPSMatrixMultiplication(device: device,
                                                       transposeLeft: false,
                                                       transposeRight: false,
                                                       resultRows: matrixA.rows,
                                                       resultColumns: matrixB.columns,
                                                       interiorColumns: matrixA.columns,
                                                       alpha: 1.0,
                                                       beta: 0.0)
            
            multiplication.encode(commandBuffer: commandBuffer,
                                leftMatrix: matrixA,
                                rightMatrix: matrixB,
                                resultMatrix: resultMatrix)
            
            results.append(resultMatrix)
        }
        
        commandBuffer.commit()
        commandBuffer.waitUntilCompleted()
        
        return results
    }
}
```

## Debugging and Profiling MPS

### MPS Performance Profiler

```swift
class MPSProfiler {
    private var operationTimes: [String: [TimeInterval]] = [:]
    private let signposter = OSSignposter(subsystem: "com.app.mps", category: "Performance")
    
    func profileOperation<T>(_ name: String, operation: () throws -> T) rethrows -> T {
        let startTime = CFAbsoluteTimeGetCurrent()
        let signpostID = signposter.makeSignpostID()
        
        signposter.emitEvent("MPS Operation Start", id: signpostID, "%{public}s", name)
        
        let result = try operation()
        
        let endTime = CFAbsoluteTimeGetCurrent()
        let duration = endTime - startTime
        
        signposter.emitEvent("MPS Operation End", id: signpostID, "%{public}s took %f seconds", name, duration)
        
        recordOperationTime(name, duration: duration)
        
        return result
    }
    
    private func recordOperationTime(_ operation: String, duration: TimeInterval) {
        if operationTimes[operation] == nil {
            operationTimes[operation] = []
        }
        
        operationTimes[operation]!.append(duration)
        
        // Keep only recent measurements
        if operationTimes[operation]!.count > 100 {
            operationTimes[operation]!.removeFirst()
        }
    }
    
    func getPerformanceReport() -> [String: PerformanceStats] {
        var report: [String: PerformanceStats] = [:]
        
        for (operation, times) in operationTimes {
            let average = times.reduce(0, +) / Double(times.count)
            let min = times.min() ?? 0
            let max = times.max() ?? 0
            
            report[operation] = PerformanceStats(
                averageTime: average,
                minTime: min,
                maxTime: max,
                sampleCount: times.count
            )
        }
        
        return report
    }
}

struct PerformanceStats {
    let averageTime: TimeInterval
    let minTime: TimeInterval
    let maxTime: TimeInterval
    let sampleCount: Int
}
```

## Real-World Applications

### Computer Vision Pipeline

```swift
class ComputerVisionPipeline {
    private let device: MTLDevice
    private let imageProcessor: MPSImageProcessor
    private let neuralNetwork: MPSNeuralNetwork
    
    init(device: MTLDevice) {
        self.device = device
        self.imageProcessor = MPSImageProcessor(device: device)
        self.neuralNetwork = MPSNeuralNetwork(device: device)
        neuralNetwork.setupSimpleClassificationNetwork()
    }
    
    func processImage(_ inputImage: MPSImage) -> ProcessingResult? {
        // Step 1: Preprocessing
        guard let preprocessedImage = preprocessImage(inputImage) else { return nil }
        
        // Step 2: Feature extraction
        guard let features = extractFeatures(from: preprocessedImage) else { return nil }
        
        // Step 3: Classification
        guard let classification = classify(features: features) else { return nil }
        
        // Step 4: Post-processing
        let result = postProcess(classification: classification, originalImage: inputImage)
        
        return result
    }
    
    private func preprocessImage(_ image: MPSImage) -> MPSImage? {
        let operations: [ImageOperation] = [
            .gaussianBlur(sigma: 1.0),
            .scale(scaleX: 224.0 / Float(image.width), scaleY: 224.0 / Float(image.height))
        ]
        
        let processor = AdvancedImageProcessor(device: device)
        return processor.processImagePipeline(input: image, operations: operations)
    }
    
    private func extractFeatures(from image: MPSImage) -> MPSImage? {
        // Apply edge detection and other feature extraction
        return imageProcessor.detectEdges(in: image)
    }
    
    private func classify(features: MPSImage) -> MPSImage? {
        return neuralNetwork.runInference(input: features)
    }
    
    private func postProcess(classification: MPSImage, originalImage: MPSImage) -> ProcessingResult {
        // Extract classification results and create final output
        return ProcessingResult(
            originalImage: originalImage,
            classification: classification,
            confidence: 0.95 // This would be computed from actual results
        )
    }
}

struct ProcessingResult {
    let originalImage: MPSImage
    let classification: MPSImage
    let confidence: Float
}
```

### Scientific Computing Example

```swift
class ScientificComputing {
    private let matrixProcessor: MPSMatrixProcessor
    private let advancedOperations: AdvancedMatrixOperations
    
    init(device: MTLDevice) {
        self.matrixProcessor = MPSMatrixProcessor(device: device)
        self.advancedOperations = AdvancedMatrixOperations(device: device)
    }
    
    func solveHeatEquation(initialConditions: MPSMatrix, 
                          timeSteps: Int, 
                          deltaTime: Float) -> [MPSMatrix] {
        
        var solutions: [MPSMatrix] = [initialConditions]
        var current = initialConditions
        
        // Create finite difference matrix for heat equation
        guard let diffusionMatrix = createDiffusionMatrix(size: initialConditions.rows) else {
            return solutions
        }
        
        for _ in 0..<timeSteps {
            // u_new = u + dt * D * u
            guard let diffusionTerm = matrixProcessor.multiplyMatrices(diffusionMatrix, current),
                  let nextSolution = addMatricesWithScaling(current, diffusionTerm, scale: deltaTime) else {
                break
            }
            
            solutions.append(nextSolution)
            current = nextSolution
        }
        
        return solutions
    }
    
    private func createDiffusionMatrix(size: Int) -> MPSMatrix? {
        // Create finite difference matrix for diffusion
        var data = Array(repeating: Float(0), count: size * size)
        
        for i in 0..<size {
            let idx = i * size + i
            data[idx] = -2.0 // Diagonal
            
            if i > 0 {
                data[idx - 1] = 1.0 // Left neighbor
            }
            if i < size - 1 {
                data[idx + 1] = 1.0 // Right neighbor
            }
        }
        
        return matrixProcessor.createMatrix(rows: size, columns: size, data: data)
    }
    
    private func addMatricesWithScaling(_ matrixA: MPSMatrix, 
                                       _ matrixB: MPSMatrix, 
                                       scale: Float) -> MPSMatrix? {
        // A + scale * B
        // This would require custom implementation or multiple MPS operations
        return nil // Simplified for example
    }
}
```

## Summary

This comprehensive lesson covered Metal Performance Shaders (MPS) and its applications:

1. **MPS Framework Overview** provides optimized GPU computing operations across multiple domains
2. **Image Processing** capabilities enable sophisticated computer vision and filtering operations
3. **Neural Network Operations** support deep learning inference with optimized CNN implementations
4. **Matrix Operations** provide high-performance linear algebra computations
5. **Integration with Custom Shaders** enables hybrid GPU computing solutions
6. **Performance Optimization** techniques maximize MPS efficiency through resource management
7. **Debugging and Profiling** tools ensure optimal MPS operation performance
8. **Real-world Applications** demonstrate practical usage in computer vision and scientific computing

MPS provides a powerful foundation for high-performance computing applications on Apple platforms, offering both convenience and performance optimization. The next lesson will focus on the final Week 2 integration project, combining all advanced concepts learned throughout this week.