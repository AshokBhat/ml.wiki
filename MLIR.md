## About 
* **M**ulti-**L**evel **I**ntermediate **R**epresentation
* An intermediate representation (IR) system 
* Between a language (like C) or library (like [[TensorFlow]]) and the compiler backend (like LLVM)
* Allows code reuse between compiler stack of different languages
* Can be used for any language in general

### MLIR Architecture
![MLIR Architecture](https://iq.opengenus.org/content/images/2019/09/mlir_architecture.jpg)
Source: iq.opengenus.org

### Dialects
<img src="https://user-images.githubusercontent.com/10148468/71177417-f78e4d80-2239-11ea-92ef-700f42ea503f.png">

### TensorFlow connection 
* Developed primarily to improve the support of [[TensorFlow]] on different backends 
* Used as part of [[TensorFlow Runtime|TFRT]]

### LLVM connection
* Originated by Chris Lattner while he was at [[Google]] 
* Part of LLVM family of projects

### See Also
* [[TensorFlow Runtime | TFRT]]
* [[TVM]]
* [[Torch-MLIR]]
* [[IREE]]