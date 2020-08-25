## Arm

## Matmul extension
### 8-way dot product per destination element
|Instruction| Description|
|-|-|
|vsmmla  |[[2x2 INT32] += [2x8 INT8]  * [8x2 INT8] |
|vummla  |[[2x2 INT32] += [2x8 UINT8] * [8x2 UINT8]|
|vusmmla |[[2x2 INT32] += [2x8 UINT8] * [8x2 INT8] |

### 4-way dot product per destination element
|Instruction| Description|
|-|-|
|vsdot  | [[1x1 INT32]  += [1x4 INT8]  * [4x1 INT8] |
|vudot  | [[1x1 UINT32] += [1x4 UINT8] * [4x1 UINT8]|
|vusdot | [[1x1 INT32]  += [1x4 UINT8] * [4x1 UINT8]|
|vsudot | [[1x1 INT32]  += [1x4 INT8]  * [4x1 UINT8]|

### 4-way dot product (index form)
|vsdot  | ? |
|vudot  | ?|


VUDOT (by element)
## Bfloat16 
* [[Bfloat16-Arm]]

## See Also
* [[Intel]] | [[AMD]] | [[Arm]]