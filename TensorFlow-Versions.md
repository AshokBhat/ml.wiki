## Versions
### Master 
|Version | Date | Notes| [[Eigen]] | [[Bazel]] |[[oneDNN]]| [[NumPy]]|
|-|-|-|-|-|-|-|
|Tip     | 10/Jul/23|-|?|6.1.0|2.7.3|>= 1.22|
|Tip     | 16/Jan/23|-|?|5.3.0|2.7.1|1.20, <1.24|
|Tip     | 17/Oct/22|-|?|5.3.0|2.7.0|>= 1.20|
|Tip     | 30/May/22|-|?|5.1.1|2.6.0|>= 1.20|
|Tip     | 02/Nov/21|-|Sep 27, 21|3.7.2|2.4.1|>= 1.14.5|
|Tip     | 17/Aug/21|-|Aug 04, 21|3.7.2|2.3.0|1.19.2|
|Tip     | 05/May/21|-|Apr 24, 21|3.7.2|2.2.0|1.19.2|
|Tip     | 30/Mar/21|-|Mar 15, 21|3.7.2|2.2.0|1.19.2|
|Tip     | 16/Dec/20|-|Dec 12, 20|3.1.0|1.6.4|>= 1.16.0, < 1.19.0|

### Future Releases
|Version | Date | Notes| [[Eigen]] | [[Bazel]] |[[oneDNN]]| [[NumPy]]|
|-|-|-|-|-|-|-|
|v2.15.0?| 11/23? ||||||
|v2.14.0?| 08/23? ||||||

### Past releases
|Version | Date | Notes| [[Eigen]] | [[Bazel]] |[[oneDNN]]| [[NumPy]]|
|-|-|-|-|-|-|-|
|v2.13.0 | 06/23 ||? |5.3.0|2.7.3|>= 1.22, <= 1.24.3|
|v2.12.0 | 03/23 ||? |5.3.0|2.7.3|>= 1.22, <= 1.24.3|
|v2.11.0 | 11/22 ||? |5.3.0|2.7.1|>= 1.20|
|v2.10.0 | 08/22 ||? |5.1.1|2.6.0|>= 1.20|
|v2.9.0  | 05/22 ||? |5.0.0|2.6.0|>= 1.20|
|v2.8.0  | 02/22 ||? |4.2.1|2.5.0|>= 1.20|
|v2.7.0  | 11/21 ||? |3.7.2|2.4.0|>= 1.14.5|
|v2.6.0  | 08/21 ||Aug 11, 21 |3.7.2|2.3.0|1.19.2|
|v2.5.0  | 05/21 ||Mar 15, 21 |3.7.2|2.2.0|1.19.2|
|v2.4.0  | 12/20 || Oct 14, 20|3.1.0|1.6.4|>= 1.16.0, < 1.19.0|
|v2.3.0  | 07/20 || June 20|3.1.0|1.4.0|>= 1.16.0, < 1.19.0|
|v2.2.0  | 05/20 |New Profiler & ...| Feb 20|2.0.0|1.2.0|>= 1.16.0 |
|v2.1.0  | 01/20|Last Python 2 release|Dec 19|0.21.2|1.0.0|>= 1.16.0|
|v2.0.0  | 09/19|Uses Keras API|Jul 19|0.26.1|1.0.0|>= 1.16.0|
|v1.15.0 | 10/19|Last 1.x release|Sep 19|0.25.1|NA|>= 1.16.0|

### TF releases history
|Version |   2.6     |   2.5     |   2.4     |   2.3    |   2.2    |
|--------|-----------|-----------|-----------|----------|----------|
|Release | 11 Aug 21 | 12 May 21 | 12 Dec 20 | 27 Jul 20| 05 May 20|
|rc4     |           |           | 02 Dec 20 | NA       | 29 Apr 20|
|rc3     |           | 05 May 21 | 24 Nov 20 | NA       | 10 Apr 20|
|rc2     | 03 Aug 21 | 24 Apr 21 | 17 Nov 20 | NA       | 26 Mar 20|
|rc1     | 09 Jul 21 | 12 Apr 21 | 07 Nov 20 | 08 Jul 20| 18 Mar 20|
|rc0     | 26 Jun 21 | 02 Apr 21 | 02 Nov 20 | 27 Jun 20| 10 Mar 20|
|Branch  | 26 Jun 21 | 26 Mar 21 | 21 Oct 20 | 27 Jun 20| 10 Mar 20|

### TensorFlow 2.x version
* Cleaned up interface, based on [[Keras]] API
* First version 2.0 released on 27 Sep 2019

### TensorFlow 1.x version
* Last major version - 1.15
* Security patches till late 2020.
* No features to be backported to 1.x branch

## Versions
* Packages - https://github.com/tensorflow/tensorflow/blob/master/tensorflow/tools/pip_package/setup.py
* Bazel version - https://github.com/tensorflow/tensorflow/blob/master/.bazelversion
* Other sources - https://github.com/tensorflow/tensorflow/blob/master/tensorflow/workspace2.bzl
* Eigen - https://github.com/tensorflow/tensorflow/blob/master/third_party/eigen3/workspace.bzl
* oneDNN - https://github.com/tensorflow/tensorflow/blob/master/third_party/mkl_dnn/mkldnn_v1.BUILD

##  See also
* Frameworks: [[TensorFlow]] | [[PyTorch]] | [[MXNET]] | [[Keras]] | [[ONNX]]
* [[Inference engine]]s: [[ArmNN]] | [[OpenVINO]] | [[TensorRT]] | [[TensorFlow Lite]] | [[Core ML]]
* [[Tensor Processing Unit|TPU]]