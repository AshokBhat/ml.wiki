## About
* ML Compiler for hardware accelerators
* Glow accepts a computation graph from deep learning frameworks, such as PyTorch, and generates highly optimized code for machine learning accelerators. It contains many machine learning and hardware optimizations like kernel fusion to accelerate model development.

## Paper
* https://arxiv.org/pdf/1805.00907.pdf
* Glow: Graph Lowering Compiler Techniques for Neural Networks 
* By [[Facebook]]

### Abstract
> This paper presents the design of Glow, a [[machine learning]] compiler for heterogeneous hardware. It is a pragmatic approach to compilation that enables the generation of highly optimized code for multiple targets. 

> Glow lowers the traditional neural network dataflow graph into a two-phase strongly-typed intermediate representation. The high-level intermediate representation allows the optimizer to perform domain-specific optimizations. The lower-level instruction-based address-only intermediate representation allows the compiler to perform memory-related optimizations, such as instruction scheduling, static memory allocation and copy elimination. At the lowest level, the optimizer performs machine-specific code generation to take advantage of specialized hardware features. 

> Glow features a lowering phase which enables the compiler to support a high number of input operators as well as a large number of hardware targets by eliminating the need to implement all operators on all targets. The lowering phase is designed to reduce the input space and allow new hardware backends to focus on a small number of [[linear algebra]] primitives.

### Motivation
> Frameworks such as PyTorch, Caffe, and TensorFlow have found success by providing a useful way for developers to create neural network models, and executing them on specific architectures. However, supporting new architectures and operators is not scalable, because adding a new operator requires it to be implemented on each supported architecture, and adding a new architecture requires all operators to be implemented for it. 

> Glow is designed to consume a neural network compute graph, optimize it, and code generated for it for a diverse set of backends in a more scalable way. This includes target-independent optimizations and analysis prior to efficiently targeting a specific backend.

### Comparison with other compiler code-gen
* No plans to use [[MLIR]]

## See also
* [[PyTorch]]
* [[TVM]]
* [[TensorFlow-XLA]] 
* [[MLIR]]