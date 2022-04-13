## About
* [[Python]] library for [[machine learning]] research
* API similar to [[NumPy]] and [[SciPy]]
* Uses [[XLA]] to compile and run your programs on [[GPU]]s and [[TPU]]s
* [[Google]] research project, not an official Google product.

## Positioning
* `NumPy on the CPU, GPU, and TPU`
* `with great automatic differentiation`
* `for high-performance machine learning research`

## Key functions
* `jit()` - for speeding up your code
* `grad()`- for taking derivatives
* `vmap()`- for automatic vectorization or batching

## JAX and XLA 
* Uses [[XLA]] to compile and run your [[NumPy]] code on accelerators, like GPUs and TPUs

## Arm support
|PyPi Package | arm64 (Apple M1) | aarch64 | Notes
|-|-|-|-|
|jaxlib|✔️|Missing|
|jax|NA|NA| Not architecture-specific 

## See also
* [[TensorFlow]]
* [[PyTorch]]


