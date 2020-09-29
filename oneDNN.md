## About
* DNN performance primitives library for [[Intel]] hardware 
* `C` and `C++` APIs
* Open Source GitHub project, `Apache 2.0` license. 
* Detects ISA at runtime and uses JIT code-gen
* Renamed to [[DNNL]] and now [[oneDNN]]
* See [[oneDNN-AArch64]] for 64-bit Arm support

### Versions
|Version| Release date|Notes|
|-|-|-|
|0.21.x| 05/20| MKL-DNN series|
|-|-|-|
|1.0.x | 07/19| Removed dependency to MKL|
|1.1.x | 10/19 | Renamed to DNNL|
|1.2.x | 01/20||
|1.3.x | 04/20||
|1.4.x | 04/20||
|1.5.x | 06/20| AArch64 (experimental) support|
|1.6.x | 07/20| ArmPL CBLAS support|
|-|-|-|
|2.x   | 2020 | GPU support| 

### Upcoming releases
|Version | Release month | Target release date| Branch cutoff|
|-|-|-|-|
|v1.7 | 10/20 | 23 Oct 20| 23 Sep 20|
|v2.0 | 12/20 | 08 Dec 20| 21 Oct 20|
|v2.1 | 01/21 | 15 Jan 21| 23 Dec 20|

### Relationship with Intel MKL
* 0.21.x - Could use Intel MKL for faster GEMMs on older platforms.
* 1.x onwards - Does not use MKL anymore. 
    - `MKLDNN_USE_MKL` is not applicable anymore.

### Floating point support
* No support for [[FP16]]
* Supports [[Bfloat16]], [[FP32]] and [[INT8]]

### Prebuilt containers with frameworks and DNNL
* [AWS DL AMI images](https://github.com/aws/deep-learning-containers/blob/master/available_images.md) - TF 1.15.x and 2.3
* [Intel Docker Hub images](https://hub.docker.com/r/intel/intel-optimized-tensorflow) - TF 2.3.0 (with and without oneDNN)
* [Google DL containers](https://cloud.google.com/ai-platform/deep-learning-containers/docs/choosing-container) - TF 1.13 onwards

### Prebuilt versions
* Downloads in the GitHub - Linux/Windows/Mac, GNU/Visual Studio C/C++ Compiler/ICC/Clang, [[OpenMP]]/TBB

### Release contents (1.x series)
* Size - 10-15MB  
* Directory structure and contents
    - lib - `libmkldnn.so`..
    - include - `mkldnn.h`, `mkldnn.hpp`...
    - examples - RNN/CNN inference/training FP32/BF16/INT8
    - LICENSE, README.md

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
* When will mkl-dnn start supporting fp16 - https://github.com/intel/mkl-dnn/issues/417
* Intel MKL-DNN does not use Intel MKL anymore - https://intel.github.io/mkl-dnn/dev_guide_transition_to_v1.html
* Best performance flags for oneDNN - https://software.intel.com/content/www/us/en/develop/articles/maximize-tensorflow-performance-on-cpu-considerations-and-recommendations-for-inference.html