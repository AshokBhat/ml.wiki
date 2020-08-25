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
#### 8-way dot product per destination element
|Instruction| Description|
|-|-|
|smmla  |<code>[2x2 INT32] += [2x8 INT8]  * [8x2 INT8] </code>|
|ummla  |<code>[2x2 INT32] += [2x8 UINT8] * [8x2 UINT8]</code>|
|usmmla |<code>[2x2 INT32] += [2x8 UINT8] * [8x2 INT8] </code>|

#### 4-way dot product per destination element
|Instruction| Description|
|-|-|
|usdot |<code> [1x1 INT32]  += [1x4 UINT8] * [4x1 INT8] </code>|
|sudot |<code> [1x1 INT32]  += [1x4 INT8]  * [4x1 UINT8]</code>|

#### 4-way dot product (index form)
|Instruction| Description|
|-|-|
|usdot |<code> [1x1 INT32]  += [1x4 UINT8] * [4x1 INT8] </code>|
|sudot |<code> [1x1 INT32]  += [1x4 INT8]  * [4x1 UINT8]</code>|

## Bfloat16 
* [[Bfloat16-Arm]]

## See Also
* [[Intel]] | [[AMD]] | [[Arm]]