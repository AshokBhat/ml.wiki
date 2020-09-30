## About
* NNPACK is an acceleration package for neural network computations
* https://github.com/Maratyszcza/NNPACK
* No longer actively developed.
* Originally developed by Marat Dukhan (GitHub id: Maratyszcza) of Georgia Tech, with extensive advice from Nicolas Vasilache and Soumith Chintala of Facebook Artificial Intelligence Research

## Features
* Multiple algorithms for convolutional layers:
  * Fast convolution based on Fourier transform (for kernels up to 16x16 without stride)
  * Fast convolution based on Winograd transform (for 3x3 kernels without stride)
  * Implicit matrix-matrix multiplication algorithm (no limitations)
  * Direct convolution algorithm (for 1x1 kernels without stride)
* Multi-threaded SIMD-aware implementations of neural network layers

## Usage
### Frameworks
* [[PyTorch]] supports NNPACK on mobile for inference in convolutional layers.
* [[TVM]] supports NNPACK for inference in convolutional layers
* [[MXNet]] supports NNPACK for inference in convolutional layers, fully-connected, and max-pooling layers. 

### End users
* Facebook uses NNPACK in production.
* Prisma uses NNPACK in the mobile app.

## See also
* [[QNNPACK]] 
* [[XNNPACK]]
