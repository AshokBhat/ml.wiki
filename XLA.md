## XLA (Accelerated Linear Algebra)  
* Domain-specific compiler for [[linear algebra]]
* [[TensorFlow]] graph → Sequence of computation kernels
* Exploits [[model]]-specific information for optimization
* Target support - [[GPU]], CPU and [[TPU]]

## LLVM
* XLA compiler lowers to [[LLVM]] IR
* Relies on LLVM for low-level optimization and code generation

## Performance uplift as per Google
* Up to 3x on Google's internal models
* [[ResNet]]-50 trains 1.6x faster

## PyTorch/XLA
* A Python package - Enabling [[PyTorch]] on Google [[TPU]] via [[XLA]]
* https://github.com/pytorch/xla

## TensorFlow/XLA
![](https://cloud.google.com/tpu/docs/images/tpu--sys-arch2.png)


## See Also 
* [[MLIR]] 
* [[XLA]] | [[TVM]] | [[GLOW]]
