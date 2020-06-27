## About
* bfloat16 and its impact on inference.

### Different formats for inference and training.
* Same precision - Best practice - Use the same precision for training and inference.
* Mismatched precision - Possible to train using fp32 for activations, and then run an inference with bfloat16 (or vice versa). 
* Mismatched precision - Verify converged accuracy using the precision that is used for inference.

### Benefits
* Reduced memory footprint with [[bfloat16]]
  * Allows larger models to fit in the same amount of memory
  * Improves performance of memory-bandwidth limited operations

### Improvement in time-to-train with bfloat16

|Model| % Speedup|
|-|-|
|[[ResNet]] | 32|
|[[Inception]] v4 | 12|
|[[Inception]] v3 | 21|

Source: Internal experiments at Google (https://cloud.google.com/tpu/docs/bfloat16).

## See also
* [[bfloat16]]
