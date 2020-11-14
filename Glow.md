## About
* ML Compiler for hardware accelerators
* FB uses ML specific ASICs, which require a specialized compiler to translate the graph to instructions that execute on these accelerators.
* https://github.com/pytorch/glow
* No plans to use [[MLIR]]

## Features
* Input - Computational graph of PyTorch and other frameworks
* Output - Highly optimized code for machine learning accelerators. 
* Optimizations - Domain and hardware-specific optimizations like kernel fusion

## Illustration
![](https://engineering.fb.com/wp-content/uploads/2019/03/Accelerator51.jpg?resize=800,400)

## Paper
* Glow: Graph Lowering Compiler Techniques for Neural Networks 
* https://arxiv.org/pdf/1805.00907.pdf

## See also
* [[PyTorch]]
* [[TVM]] | [[XLA]] | [[GLOW]]
* [[MLIR]]
