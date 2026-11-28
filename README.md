# cifar10-model-compression
Lightweight CNN design and model compression for CIFAR-10. Starting from ResNet18, reducing the architecture from 11M to 87K parameters using depthwise separable convolutions, followed by 4-bit quantization, fine-tuning, and 50% unstructured pruning. Achieved 9× weight memory reduction (340 KiB → 38 KiB) while maintaining 90.4% accuracy.
