## About 
* Optimizations: Using [[MKL-DNN]] is part of upstream TensorFlow.
* Enabled by default: No

## Availablity
* Intel published TensorFlow binaries
* Docker and Python Wheels

### Intel Docker Hub
* Docker Hub : intelaipg/intel-optimized-tensorflow
* [Link](https://hub.docker.com/r/intelaipg/intel-optimized-tensorflow/)

| Tag| Configuration |
|----|----|
|latest-mkl-py3|
|1.14.0-mkl-py3|
|2.0.0-mkl-py3|
|nightly-master-devel-mkl-py3|





### Google DL containers
* Google released Python3 DL containers for TensorFlow on CPU
* Format "tf-cpu.<framework version>"
* Starting version 1.14,  optimized with Intel MKL DNN by default. 
* [Link](https://cloud.google.com/ai-platform/deep-learning-containers/docs/choosing-container)

| Tag| Configuration |
|----|----|
|tf-cpu| Latest Tensorflow 1.x |
|tf-cpu.1-14| TF 1.14 |
|tf-cpu.1-15| TF 1.15|
|tf2-cpu| Latest TF 2.x|
|tf2-cpu.2-0| TF 2.0|

