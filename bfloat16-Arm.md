## New instructions in 8.6-A
* Four new instructions
* Available in `SVE`, `Neon` (`AArch64` and `AArch32`)
* Accept `BF16` inputs, Does not generate `BF16` results
* Accumulating an `FP32` intermediate result, for better accuracy

## Instruction table
### Conversion instruction
|Instruction| Description| `NEON` syntax|
|-|-|-|
|`BFCVT`  | `FP32` to `bfloat16` (scalar) | `BFCVT    <Hd>, <Sn> `    |
|`BFCVTN` | `FP32` to `bfloat16` (vector) <br> `Write to lower half and clear upper` | `BFCVTN   <Vd>.4H, <Vn>.4S `  <br>  `BFCVTN   <Vd>.8H, <Vn>.4S`  |
|`BFCVTN2`| `FP32` to `bfloat16` (vector) <br> `Write to upper half` | `BFCVTN2   <Vd>.4H, <Vn>.4S `  <br>  `BFCVTN2   <Vd>.8H, <Vn>.4S`  |

### Multiply and accumulate instruction
|Instruction| Description| `NEON` syntax|
|-|-|-|
|`BFDOT`  | `bfloat16` dot.product        | `BFDOT <Vd>.2S, <Vn>.4H, <Vm>.4H` <br> `BFDOT <Vd>.4S, <Vn>.8H, <Vm>.8H` |
|`BFMMLA` | `[2×4]` × `[4×2]` dot.product      | `BFMMLA <Vd>.4S, <Vn>.8H, <Vm>.8H` |
|`BFMLALB`| Product of the even `bfloat16` elements | `BFMLALB <Vd>.4S, <Vn>.8H, <Vm>.8H` |
|`BFMLALT`| Product of the odd `bfloat16` elements  | `BFMLALT <Vd>.4S, <Vn>.8H, <Vm>.8H` |

## Instruction details
### BFDOT
  * A `[1×2]` × `[2×1]` dot product of `BF16` elements
  * Accumulating into each `FP32` element within a SIMD result.
#### Neon
```
BFDOT <Vd>.2S, <Vn>.4H, <Vm>.4H    // f32 in Vd <= [2x1] in Vn x [1x2] in Vm ; 2 ops
BFDOT <Vd>.4S, <Vn>.8H, <Vm>.8H    // f32 in Vd <= [2x1] in Vn x [1x2] in Vm ; 4 ops

Vd.S[0] = (Vn.H[0] x Vm.H[0]) + (Vn.H[1] x Vm.H[1])) 
Vd.S[1] = (Vn.H[2] x Vm.H[2]) + (Vn.H[3] x Vm.H[3])) 
...
```

### BFMMLA
  * Two `BFDOT` operations 
  * A `[2×4]` × `[4×2]` matrix multiplication of BF16 elements
  * Accumulating into each `[2x2]` matrix of FP32 elements within a SIMD result.
#### Neon
```
BFMMLA <Vd>.4S, <Vn>.8H, <Vm>.8H // V[d] = BFMatMulAdd(V[d], V[n], V[m]);
```

### BFMLAL
  * A simple product of the even or odd `BF16` elements
  * Accumulating into each `FP32` element within a SIMD result.
#### Neon
```
BFMLALB <Vd>.4S, <Vn>.8H, <Vm>.8H // V[d] += FP32(V[n].even) x FP32(V[m].even) ; 4 ops
BFMLALT <Vd>.4S, <Vn>.8H, <Vm>.8H // V[d] += FP32(V[n].odd) x FP32(V[m].odd) ; 4 ops
```

### BFCVT
* BFCVT 
  * `FP32` to `bfloat16` (scalar)
* BFCVTN
  * `FP32` to `bfloat16` (vector) 
  * Write to lower half of the destination vector
  * Clear the upper half to zero
* BFCVTN2
  * `FP32` to `bfloat16` (vector)
  * Write to upper half of the destination vector
  * Do not modify the lower part
#### Neon
```
BFCVT    <Hd>, <Sn>          // Vd.H[0] = BF16(Vn.S[0]) 

BFCVTN   <Vd>.4H, <Vn>.4S    // bf16 <= fp32, clear upper ; 4 ops
BFCVTN   <Vd>.8H, <Vn>.4S    // bf16 <= fp32, clear upper ; 8 ops

BFCVTN2  <Vd>.4H, <Vn>.4S    // bf16 <= fp32, write upper ; 4 ops
BFCVTN2  <Vd>.8H, <Vn>.4S    // bf16 <= fp32, write upper ; 8 ops
```
## Reference - NEON register map
![](https://developer.arm.com/-/media/developer/Other%20Images/Neon-lanes-and-elements.png)
## See also
* [[bfloat16 Intel]]
* [[bfloat16 TPU]]
* [[bfloat16 Arm]]