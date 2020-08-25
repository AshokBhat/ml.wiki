## Arm

## Matmul extension
### 8-way dot product per destination element
|Instruction| Description|
|-|-|
|vsmmla  |<code>[[2x2 INT32] += [2x8 INT8]  * [8x2 INT8] </code>|
|vummla  |<code>[[2x2 INT32] += [2x8 UINT8] * [8x2 UINT8]</code>|
|vusmmla |<code>[[2x2 INT32] += [2x8 UINT8] * [8x2 INT8] </code>|

### 4-way dot product per destination element
|Instruction| Description|
|-|-|
|vsdot  |<code> [[1x1 INT32]  += [1x4 INT8]  * [4x1 INT8] </code>|
|vudot  |<code> [[1x1 UINT32] += [1x4 UINT8] * [4x1 UINT8]</code>|
|vusdot |<code> [[1x1 INT32]  += [1x4 UINT8] * [4x1 UINT8]</code>|
|vsudot |<code> [[1x1 INT32]  += [1x4 INT8]  * [4x1 UINT8]</code>|

### 4-way dot product (index form)
|Instruction| Description|
|-|-|
|vsdot  | ? |
|vudot  | ?|

## Bfloat16 
* [[Bfloat16-Arm]]

## See Also
* [[Intel]] | [[AMD]] | [[Arm]]