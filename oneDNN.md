## About
* DNN performance primitives library, with C/C++ API
* Optimized for [[Intel]] hardware, with runtime detection of ISA and JIT code-gen
* https://github.com/oneapi-src/oneDNN 
* `Apache 2.0` license. 
* Formerly [[MKL-DNN]] and [[DNNL]]
* See [[oneDNN-AArch64]] for 64-bit Arm support

### Version
* See [[oneDNN Versions]]

### Relationship with Intel MKL
|Version|Relevance|
|-|-|
|0.21.x| Could use Intel MKL for faster GEMMs on older platforms.
|1.x| Onwards - Does not use MKL anymore - `MKLDNN_USE_MKL` is not applicable anymore.

### Prebuilt containers with frameworks and DNNL
| Containers| Versions|
|-|-|
|[AWS DL AMI images](https://github.com/aws/deep-learning-containers/blob/master/available_images.md) | TF 1.15.x and 2.6.0
|[Intel Docker Hub images](https://hub.docker.com/r/intel/intel-optimized-tensorflow) | TF 2.6.0
|[Google DL containers](https://cloud.google.com/ai-platform/deep-learning-containers/docs/choosing-container) | TF 2.1, 2.3, 2.6, 2.7

## See Also
* [[cuDNN]]

## Resources
* Best performance flags for oneDNN - https://software.intel.com/content/www/us/en/develop/articles/maximize-tensorflow-performance-on-cpu-considerations-and-recommendations-for-inference.html