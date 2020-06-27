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
#### Neon
```
BFDOT <Vd>.2S, <Vn>.4H, <Vm>.4H
BFDOT <Vd>.4S, <Vn>.8H, <Vm>.8H

Vd.S[0] = (Vn.H[0] x Vm.H[0]) + (Vn.H[1] x Vm.H[1])) 
Vd.S[1] = (Vn.H[2] x Vm.H[2]) + (Vn.H[3] x Vm.H[3])) 
...
```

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