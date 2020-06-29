## Description
* TensorFlow Eigen backend
* Supports FP32. No support for FP16 and INT8 as of TF 2.3

## FP32 support
* Uses Tensor Contraction kernel in tensorflow/core/kernels/eigen_contraction_kernel.h
* Used as a fallback on x86 when MKL_DNN is used.
* Default on other platforms.

## INT8 support
* No fall back tensor contraction kernel 
* A comment in eigen_contraction_kernel.h says "Currently not all data types are supported by Eigen data packing and default gebp_kernel".



## FAQ
- **Q1**?
  - A1
## See also
* [[Template]] 
