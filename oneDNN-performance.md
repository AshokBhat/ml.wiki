# Parameters that control performance
### KMP_AFFINITY
* Applicable only when Intel libomp runtime is used
* Recommended settings with Hyperthreading - `export KMP_AFFINITY=granularity=fine,compact,1,0`
   * `Fine` causes each OpenMP thread to be bound to a single thread context. 
   * `Verbose` prints messages in runtime concerning the supported affinity, and this is optional. 
   * `Compact` is value of type, assigning the OpenMP thread <n>+1 to a free thread context as close as possible to the thread context where the <n> OpenMP thread was placed.
* Recommended settings without Hyperthreading - `export KMP_AFFINITY=granularity=fine,compact`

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

# Performance metrics
* Performance metrics available publically for oneDNN
### Inference performance 
![](https://software.intel.com/content/dam/develop/external/us/en/images/tensorflow-inference-training-performance-804042.png)
* INFERENCE using FP32 Batch Size Caffe* GoogleNet v1 128  AlexNet 256.
* Tested by Intel as of  6/7/2018: Platform: 2 socket Intel® Xeon® Platinum 8180 processor with 2.50GHz / 28 cores, 
  * HT[WE1] : on , 
  * Turbo: on, 
  * Total memory 376.28GB (12slots / 32 GB / 2666 MHz)
  * 4 instances of the framework
  * CentOS*, Linux* 7.3, 1611-Core, 
  * SSD: sda RS3WC080, 
  * HDD: 744.1GB, sdb RS3WC080, HDD: 1.5TB,sdc RS3WC080, HDD: 5.5TB, 
  * Deep Learning Framework: Caffe* version a3d5b022fe026e9092fc7abc7654b1162ab9940d, 
  * Topology: GoogLeNet v1, 
  * BIOS:SE5C620.86B.00.01.0004.071220170215, 
  * Intel MKL-DNN: version: 464c268e544bae26f9b85a2acb9122c766a4c396,  No Data Layer. 
  * Measured: 1449 imgs/sec 

* Tested by Intel as of 06/15/2018 Platform: 2S Intel® Xeon® processor E5-2699 v3 with 2.30GHz / 18 cores
  * HT: enabled, 
  * Turbo: disabled, scaling governor set to “performance” via intel_pstate driver, 
  * 64GB DDR4-2133 ECC RAM. 
  * BIOS: SE5C610.86B.01.01.0024.021320181901
  * CentOS Linux-7.5.1804(Core) kernel 3.10.0-862.3.2.el7.x86_64, 
  * SSD sdb INTEL SSDSC2BW24 SSD 223.6GB. 
  * Framework Berkeley Vision and Learning Center (BVLC) 
  * Caffe: https://github.com/BVLC/caffe, inference & training measured with “caffe time” command.  
  * For “ConvNet” topologies, a dummy dataset was used. 
  * For other topologies, data was stored on local storage and cached in memory before training. 
  * BVLC Caffe (http://github.com/BVLC/caffe), revision 2a1c552b66f026c7508d390b526f2495ed3be594.

### Latency performance of TensorFlow inference (Batch size #1)
![](https://www.intel.com/content/dam/www/public/us/en/ai/posts/Figure-4-Latency-performance-of-TensorFlow-with-Intel-MKL-DNN--1024x630.png)
* Source: https://www.intel.com/content/www/us/en/artificial-intelligence/posts/improving-tensorflow-inference-performance-on-intel-xeon-processors.html
* Benchmarking: Intel testing as of February 20, 2019
### Throughput performance of TensorFlow inference (Batch size > 1)
![](https://www.intel.com/content/dam/www/public/us/en/ai/posts/Figure-5-Throughput-performance-of-TensorFlow-with-Intel-MKL-DNN-.png)
* Source: https://www.intel.com/content/www/us/en/artificial-intelligence/posts/improving-tensorflow-inference-performance-on-intel-xeon-processors.html
* Benchmarking: Intel testing as of February 20, 2019