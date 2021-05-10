## About
* DNN performance primitives library, with C/C++ API
* Optimized for [[Intel]] hardware, with runtime detection of ISA and JIT code-gen
* https://github.com/oneapi-src/oneDNN - `Apache 2.0` license. 
* Formerly [[MKL-DNN]] and [[DNNL]]
* See [[oneDNN-AArch64]] for 64-bit Arm support
### Version
* See [[oneDNN Versions]]

### Relationship with Intel MKL
* 0.21.x - Could use Intel MKL for faster GEMMs on older platforms.
* 1.x onwards - Does not use MKL anymore - `MKLDNN_USE_MKL` is not applicable anymore.

### Datatype support
|Usage mode| x86 CPU|	x86 GPU|
|-|-|-|
|Inference|f32, bf16, s8/u8|f32, bf16, f16, s8/u8|
|Training|f32, bf16|f32, bf16|

### Prebuilt containers with frameworks and DNNL
* [AWS DL AMI images](https://github.com/aws/deep-learning-containers/blob/master/available_images.md) - TF 1.15.x and 2.4.1
* [Intel Docker Hub images](https://hub.docker.com/r/intel/intel-optimized-tensorflow) - TF 2.4.0 (with and without oneDNN)
* [Google DL containers](https://cloud.google.com/ai-platform/deep-learning-containers/docs/choosing-container) - TF 1.15 and TF 2.3 onwards

### Prebuilt versions
* Downloads in the GitHub - Linux/Windows/Mac, GNU/Visual Studio C/C++ Compiler/ICC/Clang, [[OpenMP]]/TBB

### Why open source?
["As we introduced DNN extensions to Intel MKL 2017, we realized that the area was changing very rapidly...we would like to...launch of Intel MKL-DNN, an open-source performance library for deep learning..."](https://01.org/mkl-dnn/overview)

### Build and Test
*  Clone repo
`git clone https://github.com/intel/mkl-dnn.git`
* Create build directory
`cd mkl-dnn`
`mkdir -p build`
* Build
`cd build`
`cmake ..`
`make -j`
* Validate the build
`make test`

## See Also
* [[cuDNN]]
* [[ArmNN]]

## Resources
* Best performance flags for oneDNN - https://software.intel.com/content/www/us/en/develop/articles/maximize-tensorflow-performance-on-cpu-considerations-and-recommendations-for-inference.html