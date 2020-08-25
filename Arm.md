## Arm

## ML relevant instructions in Arm Architecture
### Dot product extension
#### 4-way dot product per destination element
|Instruction| Description|
|-|-|
|sdot  |<code> [1x1 INT32]  += [1x4 INT8]  * [4x1 INT8] </code>|
|udot  |<code> [1x1 INT32]  += [1x4 UINT8] * [4x1 UINT8]</code>|

#### 4-way dot product (index form)
|Instruction| Description|
|-|-|
|sdot  |<code> [1x1 INT32]  += [1x4 INT8]  * [4x1 INT8] </code>|
|udot  |<code> [1x1 INT32]  += [1x4 UINT8] * [4x1 UINT8]</code>|

### Matmul extension
#### 8-way Int8 dot product per destination element (NEON)
|Instruction| Description|
|-|-|
|smmla  |<code>[2x2 INT32] += [2x8 INT8]  * [8x2 INT8] </code>|
|ummla  |<code>[2x2 INT32] += [2x8 UINT8] * [8x2 UINT8]</code>|
|usmmla |<code>[2x2 INT32] += [2x8 UINT8] * [8x2 INT8] </code>|

#### 4-way INT8 dot product  (NEON)
|Instruction| Description|
|-|-|
|usdot (vector)     |<code> [1x1 INT32]  += [1x4 UINT8] * [4x1 INT8] </code>|
|sudot (vector)     |<code> [1x1 INT32]  += [1x4 INT8]  * [4x1 UINT8]</code>|
|usdot (by-element) |<code> [1x1 INT32]  += [1x4 UINT8] * [4x1 INT8] </code>|
|sudot (by-element) |<code> [1x1 INT32]  += [1x4 INT8]  * [4x1 UINT8]</code>|

#### 2-way FP32 dot product  (SVE only)
|Instruction| Description|
|-|-|
|FMMLA |<code> [2x2 FP32]  += [2x2 FP32] * [2x2 FP32] </code>|

#### 2-way FP64 dot product  (SVE only, min-width 256-bit)
|Instruction| Description|
|-|-|
|FMMLA |<code> [2x2 FP64]  += [2x2 FP64] * [2x2 FP64] </code>|


### BF16 extension
#### Bfloat16  (NEON)
|Instruction| Description|
|-|-|
|BFDOT  |<code> [1x1 FP32]  += [1x2 BF16] * [2x1 BF16] </code>|

|BFMMLA |<code> [2x2 FP32]  += [2x4 BF16] * [4x2 BF16] </code>|

#### Bfloat16  (SVE)
|Instruction| Description|
|-|-|
|BFDOT  |<code> [1x1 FP32]  += [1x2 BF16] * [2x1 BF16] </code>|
|BFMMLA |<code> [2x2 FP32]  += [2x4 BF16] * [4x2 BF16] </code>|

More details in [[Bfloat16-Arm]]

## See Also
* [[Intel]] | [[AMD]] | [[Arm]]