## About
* bfloat16 and its impact on training.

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
* [[bfloat16 inference]]
