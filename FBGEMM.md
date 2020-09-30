## About
* High-performance open-source kernel library, optimized for server-side inference
* FB (Facebook) + GEMM (General Matrix-Matrix Multiplication) 

### Features
* Low-precision, high-performance matrix-matrix multiplications, and convolution library
* High performance on native tensor formats (unlike many other libraries that require repacking tensors for best performance)
* Generates high-performance shape- and size-specific kernels at runtime

## Performance
* 2x performance gains with respect to FB production baseline.

## Deployment
* Deployed in FB

## Resources
* GitHub - https://github.com/pytorch/FBGEMM
* Launch blog - https://engineering.fb.com/ml-applications/fbgemm/

## Architecture support
* x86 - Optimized
* AArch64 - No support

## See also
* [[QNNPACK]]
* [[NNPACK]]