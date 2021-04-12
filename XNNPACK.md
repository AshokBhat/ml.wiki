## About
* Highly optimized library of floating-point [[neural network]] [[inference]] operators 
* For [[ARM]], WebAssembly, and x86 platforms
* Provides low-level performance primitives to accelerate high-level [[machine learning]] frameworks
   * such as [[TensorFlow Lite]], [[TensorFlow.js]], [[PyTorch]], and MediaPipe.
* Based on [[QNNPACK]]

### Primary developers
* [Marat Dukhan](https://github.com/Maratyszcza), [[Google]]
* [F Barchard](https://github.com/fbarchard), [[Google]]
### Data type support
* FP32 - Yes
* FP16 - Work-in-progress
* Quantized operators - QS8 - Work-in-progress - Focus area
* Quantized operators - QU8 - Work-in-progress - Not as efficient as [[QNNPACK]] 

### Repo
* https://github.com/google/XNNPACK

### Usage
#### TensorFlow Lite Integration
* All operators were optimized for ARM NEON. 
* Critical operators (convolution, depthwise convolution, transposed convolution, fully-connected) handcoded
  * For commonly-used ARM cores in mobile phones
  * Cortex-A53/A73 in Pixel 2 
  * Cortex-A55/A75 in Pixel 3
* Operator fusion -Looks at the whole computational graph and optimizes it through operator fusion

##### TFLite 2.3 
* Runtime opt-in in Android and iOS
* Build-time opt-in on Windows, Linux, and Mac

##### TFLite 2.4
* ?

##### TFLite 2.5
* ?

## See also
* [[QNNPACK]] 
