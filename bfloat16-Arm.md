## New instructions in 8.6-A
* Four new instructions
* Available in SVE, Neon (AArch64 and AArch32)
* Accept BF16 inputs
* Do not generate BF16 results
* Accumulating an IEEE-FP32 intermediate result
  * Improve accuracy

### BFDOT
  * A [1×2] × [2×1] dot product of BF16 elements
  * Accumulating into each IEEE-FP32 element within a SIMD result.
### BFMMLA
  * Two BFDOT operations 
  * A [2×4] × [4×2] matrix multiplication of BF16 elements
  * Accumulating into each [2x2] matrix of IEEE-FP32 elements within a SIMD result.
### BFMLAL
  * A simple product of the even or odd BF16 elements
  * Accumulating into each IEEE-FP32 element within a SIMD result.
### BFCVT
  * Converts FP32 elements or scalar values to BF16 format.Q

## See also
* [[bfloat16 Intel]]
* [[bfloat16 TPU]]
* [[bfloat16 Arm]]