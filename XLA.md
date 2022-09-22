## XLA (Accelerated Linear Algebra)  
* Domain-specific compiler for [[linear algebra]]
* [[TensorFlow]] graph → Sequence of computation kernels
* Exploits [[model]]-specific information for optimization
* Target support - [[GPU]], CPU and [[TPU]]

## Performance uplift as per Google
* Up to 3x on Google's internal models
* [[ResNet]]-50 trains 1.6x faster

## StableHLO
* https://github.com/openxla/stablehlo

## XLA Runtime
* https://github.com/tensorflow/tensorflow/tree/master/tensorflow/compiler/xla/runtime

## Framework support
|Framework | Description|
|-|-|
|[[PyTorch]]|https://github.com/pytorch/xla|
|[[TensorFlow]]||
|[[JAX]]|Python package `jaxlib` is the XLA library for JAX|

## Compilation process
<img width=320 src="https://www.tensorflow.org/xla/images/how-does-xla-work.png">

## See Also 
* [[MLIR]] 
* [[XLA]] | [[TVM]] | [[GLOW]] 
* [[TensorFlow]] | [[PyTorch]] | [[JAX]]
