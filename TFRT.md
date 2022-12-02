## Description
* New runtime aimed to replace the existing TensorFlow runtime. 
* Responsible for efficient execution of kernels – low-level device-specific primitives – on target hardware. 

### Device support (as of 2022)
* CPU - yes
* TPU - Yes
* Cloud TPU - In progress
* GPU - In progress 

### Usage (as of 2022)
* "Deployed broadly inside Google for training and inference"
* Pixel phones - Being explored.
* Vertex AI - Available as a preview (https://cloud.google.com/vertex-ai/docs/predictions/optimized-tensorflow-runtime)
* Waymo - Being integrated.

### Why?
* Efficient use of multithreaded host CPUs
* Supports fully asynchronous programming models
* Low-level efficiency
* Help hardware makers integrate edge and datacenter devices into TensorFlow in a modular way.

## Use-cases
### Async use-case
* TFRT has AsyncValue, a low-level abstraction
* Allows the host runtime to (1) asynchronously drive devices (2) invoke kernels

### Synchronous use-case
* Needed for small CPU models that are embedded in application servers.
* TFRT added a synchronous interpreter. Plus, an experimental memory planning optimization. 

#### Benchmark
* Executes a tiny CPU model, where a large number of small matmuls are executed sequentially. 
* Best possible number: 204 ns, hand-written C++ code
* TFRT number in 2022: 265 ns

## TFRT architecture and dependencies
### TFRT’s role in graph and eager execution within the TensorFlow training stack
![](https://1.bp.blogspot.com/-0m9v6oLvo70/XqhqxI8rAfI/AAAAAAAADDE/tvUuamxh7L4A2DTaG4LD99Eka3tEQBzxACLcBGAsYHQ/s1600/tfrtroleingraph.png)

### TFTR and MLIR
* TFRT utilizes [[MLIR]]’s compiler infrastructure to generate an optimized, target-specific representation of your computational graph that the runtime executes.
* TFRT uses MLIR’s extensible type system to support arbitrary C++ types in the runtime, which removes tensor-specific limitations.

### TFRT CPU kernels
* Where is it? 
* What does it use?
* Does it use [[Eigen]] or [[OneDNN]]?

## FAQ
* What is [[TFRT]]?
* When is TFRT going to be the default runtime?
* What main problems does TFRT solve?
* What are the main use-cases for TFRT?
* What does TFRT rely on for CPU kernels?
* How are TFRT and [[MLIR]] related?
* How are TFRT and [[TensorRT]] related? 
* How are TFRT and [[OneDNN]] related?
* How are TFRT and [[TensorFlow Lite]] related?

## Resources
* TFRT: A new TensorFlow runtime - https://blog.tensorflow.org/2020/04/tfrt-new-tensorflow-runtime.html
* TFRT: Progress update - https://blog.tensorflow.org/2022/02/tfrt-progress-update.html

## See also
* [[TensorFlow]] 
* [[TVM]]
* [[MLIR]]
* [[OneDNN]] | [[Eigen]]
* [[IREE]]
