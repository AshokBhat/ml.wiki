## About
* FB (Facebook) + GEMM (General Matrix-Matrix Multiplication) 
* https://github.com/pytorch/FBGEMM

### Features
* Facebook is open-sourcing FBGEMM, a high-performance kernel library, optimized for server-side inference.
* Unlike other commonly available libraries, FBGEMM offers optimized on-CPU performance for reduced precision calculations used to accelerate deep learning models.
* The library has been deployed at Facebook, where it’s delivered greater than 2x performance gains with respect to our current production baseline.
* FBGEMM offers high performance on native tensor formats (unlike many other libraries that require repacking tensors for best performance).
* It offers substantial plug-and-play functionality and performance by generating high-performance shape- and size-specific kernels at runtime.