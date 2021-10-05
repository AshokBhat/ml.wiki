## About
* Open-source inference serving software
* To deploy AI models 
  * from TensorFlow, NVIDIA TensorRT, PyTorch, ONNX Runtime
  * from local storage or cloud platform
  * on CPU and CPU+GPU based
  * on server or edge

### Hardware support
* README says `Triton is optimized to provide the best inferencing performance by using GPUs, but it can also work on CPU-only systems` 

### Supported backends
#### TensorRT
#### PyTorch
#### ONNX
* Supports [[OpenVINO]] and [[TensorRT]] execution providers.
#### TensorFlow

### Other backends
#### OpenVINO 
* As per https://github.com/triton-inference-server/openvino_backend, it is of BETA quality.


### Block diagram
![](https://developer.nvidia.com/sites/default/files/akamai/ai-for-enterprise-print-update-to-triton-diagram-1339418-final-r3.jpg)

## See also
* [[NVIDIA]]