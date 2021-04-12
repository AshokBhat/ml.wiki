## About
* Highly optimized library of floating-point [[neural network]] [[inference]] operators 
* For [[ARM]], WebAssembly, and x86 platforms
* Provides low-level performance primitives to accelerate high-level [[machine learning]] frameworks
   * such as [[TensorFlow Lite]], [[TensorFlow.js]], [[PyTorch]], and MediaPipe.
* Based on [[QNNPACK]]
* Unlike [[QNNPACK]], XNNPACK focuses entirely on floating-point operators.

### Primary developers
* [Marat Dukhan](https://github.com/Maratyszcza), [[Google]]
* [F Barchard](https://github.com/fbarchard), [[Google]]

### Repo
* https://github.com/google/XNNPACK

### Usage
#### TF 2.3 
* Add a runtime Android flag for enabling XNNPACK for optimized CPU performance.
* Add a runtime iOS flag for enabling XNNPACK for optimized CPU performance.
* Add a compiler flag to enable building a TFLite library that applies XNNPACK delegate automatically when the model has an fp32 operation.

## See also
* [[QNNPACK]] 
