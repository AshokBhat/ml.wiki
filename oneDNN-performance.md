# Parameters that control performance
### KMP_AFFINITY
* Applicable only when Intel libomp runtime is used
* Recommended settings with Hyperthreading - `export KMP_AFFINITY=granularity=fine,compact,1,0`
   * `Fine` causes each OpenMP thread to be bound to a single thread context. 
   * `Verbose` prints messages in runtime concerning the supported affinity, and this is optional. 
   * `Compact` is value of type, assigning the OpenMP thread <n>+1 to a free thread context as close as possible to the thread context where the <n> OpenMP thread was placed.
* Recommended settings without Hyperthreading - `export KMP_AFFINITY=granularity=fine,compact`
* Illustration of usage: https://cvw.cac.cornell.edu/Hybrid/kmpaffinity
### KMP_BLOCKTIME
* Applicable only when Intel libomp runtime is used
* Recommended settings for CNN: `export KMP_BLOCKTIME=0`
* Recommended settings for non-CNN: `export KMP_BLOCKTIME=1`

### OMP_NUM_THREADS
* Recommended settings for CNN: `export OMP_NUM_THREADS=<num physical cores>`

### KMP_SETTINGS
* Applicable only when Intel libomp runtime is used
* Recommended settings for verbose : `export KMP_SETTINGS=TRUE`
* Enables (TRUE) or disables (FALSE) the printing of OpenMP run-time library environment variables during program execution

Source: https://software.intel.com/content/www/us/en/develop/articles/maximize-tensorflow-performance-on-cpu-considerations-and-recommendations-for-inference.html

### MKL_NUM_THREADS=N
* Libraries invovled: MKL
* Enable MKL threading - use when you are sure that there are enough resources (physical cores) for MKL threading in addition to your own threads.
### MKL_DYNAMIC
* Libraries involved: Intel's libomp and MKL
* Enables Intel® MKL to dynamically change the number of threads
* When MKL_DYNAMIC is FALSE, MKL uses the suggested number of OpenMP threads whenever the underlying algorithms permit

# Performance metrics
### Inference throughput 
Source: https://software.intel.com/content/www/us/en/develop/articles/maximize-tensorflow-performance-on-cpu-considerations-and-recommendations-for-inference.html
![](https://software.intel.com/content/dam/develop/external/us/en/images/tensorflow-inference-training-performance-804042.png)
* INFERENCE using FP32 Batch Size Caffe* GoogleNet v1 128  AlexNet 256.
* Tested by Intel as of  6/7/2018: Platform: 2 socket Intel® Xeon® Platinum 8180 processor with 2.50GHz / 28 cores, 
  * Measured: 1449 imgs/sec 
  * HT[WE1] : on , Turbo: on, 
  * 4 instances of the framework
  * CentOS*, Linux* 7.3, 1611-Core, 
  * Deep Learning Framework: Caffe* version a3d5b022fe026e9092fc7abc7654b1162ab9940d, 
  * Topology: GoogLeNet v1, 
  * Intel MKL-DNN: version: 464c268e544bae26f9b85a2acb9122c766a4c396,  No Data Layer. 

* Tested by Intel as of 06/15/2018 Platform: 2S Intel® Xeon® processor E5-2699 v3 with 2.30GHz / 18 cores
  * HT: enabled, 
  * Turbo: disabled, scaling governor set to “performance” via intel_pstate driver, 
  * CentOS Linux-7.5.1804(Core) kernel 3.10.0-862.3.2.el7.x86_64, 
  * Framework Berkeley Vision and Learning Center (BVLC) 
  * Caffe: https://github.com/BVLC/caffe, inference & training measured with “caffe time” command.  
  * For “ConvNet” topologies, a dummy dataset was used. 
  * For other topologies, data was stored on local storage and cached in memory before training. 
  * BVLC Caffe (http://github.com/BVLC/caffe), revision 2a1c552b66f026c7508d390b526f2495ed3be594.

### Latency performance of TensorFlow inference (Batch size #1)
![](https://www.intel.com/content/dam/www/public/us/en/ai/posts/Figure-4-Latency-performance-of-TensorFlow-with-Intel-MKL-DNN--1024x630.png)
* Source: https://www.intel.com/content/www/us/en/artificial-intelligence/posts/improving-tensorflow-inference-performance-on-intel-xeon-processors.html
* Benchmarking: Intel testing as of February 20, 2019
* System configuration: Intel® Xeon® Platinum 8180 CPU @ 2.50GHz; OS: CentOS Linux 7 (Core); 
* TensorFlow Source Code: https://github.com/tensorflow/tensorflow; TensorFlow Commit ID: 355cc566efd2d86fe71fa9d755ceabe546d577a7.
* Dataset used in benchmarking: Inception V3: synthetic data. Resnet50: synthetic data. NCF: MovieLens 1M.Transformer-LT: English-German. Mask R-CNN: MS COCO 2014. SSD-Mobilenet: MS COCO 2017.
### Throughput performance of TensorFlow inference (Batch size > 1)
![](https://www.intel.com/content/dam/www/public/us/en/ai/posts/Figure-5-Throughput-performance-of-TensorFlow-with-Intel-MKL-DNN-.png)
* Source: https://www.intel.com/content/www/us/en/artificial-intelligence/posts/improving-tensorflow-inference-performance-on-intel-xeon-processors.html
* Benchmarking: Intel testing as of February 20, 2019
* System configuration: Intel® Xeon® Platinum 8180 CPU @ 2.50GHz; OS: CentOS Linux 7 (Core); 
* TensorFlow Source Code: https://github.com/tensorflow/tensorflow; TensorFlow Commit ID: 355cc566efd2d86fe71fa9d755ceabe546d577a7.
* Dataset used in benchmarking: Inception V3: synthetic data. Resnet50: synthetic data. NCF: MovieLens 1M.Transformer-LT: English-German. Mask R-CNN: MS COCO 2014. SSD-Mobilenet: MS COCO 2017.