# CIFAR-10 ResNet Compression

**Lightweight CNN Design and Model Compression for Embedded AI**

## Overview

This project explores CNN architecture optimization and model compression to make deep learning models more suitable for resource-constrained and embedded systems.

Starting from ResNet18, the architecture was progressively simplified, reducing its size from approximately **11 million to 87,000 parameters**, while maintaining competitive classification accuracy on CIFAR-10.

The optimized network was then compressed using quantization and pruning to reduce weight memory without dropping below 90% accuracy.

## Objectives

- Reduce the computational and memory footprint of ResNet18.
- Maintain at least 90% classification accuracy on CIFAR-10.
- Apply low-bit quantization and fine-tuning.
- Combine quantization with unstructured pruning.
- Evaluate the trade-off between model size and accuracy.

## Methodology

### 1. CNN Architecture Optimization

Starting from ResNet18, the architecture was redesigned to reduce its complexity:

- Replaced standard convolutions with depthwise separable convolutions.
- Reduced network width and retained three main stages.
- Used parameter-free shortcut connections.
- Reduced the number of parameters from 11.2M to approximately 87K.

### 2. Quantization

Applied weight quantization to reduce memory consumption:

- Evaluated different quantization levels (2–8 bits).
- Used per-filter scaling.
- Applied quantization-aware fine-tuning using the Straight-Through Estimator (STE).
- Identified 4-bit quantization as the best configuration for maintaining accuracy above 90%.

### 3. Pruning

Combined quantization with global unstructured pruning:

- Removed 50% of the smallest-magnitude weights.
- Applied 4-bit quantization.
- Fine-tuned the compressed model.
- Evaluated sparse storage using a bitmap representation.

## Results

| Metric | Original / Reference | Compressed |
|---|---:|---:|
| Parameters | 11.2M (ResNet18) | 86,986 |
| Weight precision | 32-bit | 4-bit |
| Pruning ratio | 0% | 50% |
| Weight memory | 340 KiB | 38 KiB |
| Accuracy | 91.6% | 90.4% |

### Key Achievements

- Approximately **128× fewer parameters** than the original ResNet18.
- **9× reduction in weight memory** (340 KiB → 38 KiB).
- Maintained **90.4% classification accuracy** on CIFAR-10.
- Combined architecture optimization, quantization and pruning.

## Technologies

- Python
- PyTorch
- NumPy
- Matplotlib
- CIFAR-10

## Key Concepts

- Convolutional Neural Networks (CNNs)
- ResNet architectures
- Depthwise Separable Convolutions
- Model Compression
- Weight Quantization
- Quantization-Aware Fine-Tuning
- Straight-Through Estimator (STE)
- Unstructured Pruning
- Sparse Weight Representation

## Limitations

- Only weights were quantized; computations remained in floating point.
- No inference speedup was demonstrated.
- Sparse model sizes were calculated based on bitmap storage rather than measured on a deployed embedded device.
- The reported evaluation uses the CIFAR-10 test set for model-selection decisions.

## Conclusion

This project demonstrates how architectural optimization and compression techniques can significantly reduce the memory footprint of CNNs.

By combining a lightweight ResNet architecture, 4-bit quantization and 50% pruning, the model achieves a 9× reduction in weight memory while maintaining 90.4% accuracy on CIFAR-10.

**The objective is to move toward memory-efficient neural networks suitable for embedded AI applications.**
