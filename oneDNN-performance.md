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

### Latency performance of TensorFlow inference (Batch size #1)
![](https://www.intel.com/content/dam/www/public/us/en/ai/posts/Figure-4-Latency-performance-of-TensorFlow-with-Intel-MKL-DNN--1024x630.png)
* Source: https://www.intel.com/content/www/us/en/artificial-intelligence/posts/improving-tensorflow-inference-performance-on-intel-xeon-processors.html
* Benchmarking: Intel testing as of February 20, 2019
### Throughput performance of TensorFlow inference (Batch size > 1)
![](https://www.intel.com/content/dam/www/public/us/en/ai/posts/Figure-5-Throughput-performance-of-TensorFlow-with-Intel-MKL-DNN-.png)
* Source: https://www.intel.com/content/www/us/en/artificial-intelligence/posts/improving-tensorflow-inference-performance-on-intel-xeon-processors.html
* Benchmarking: Intel testing as of February 20, 2019