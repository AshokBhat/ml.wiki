## Data formats
|Notation| Mapping|
|-|-|
|N|[[Batch]]|
|C|Channels / [[Feature Map]]|
|D|Depth|
|H|Height|
|W|Width|

## Common formats
|Format|Commonly used|
|-|-|
|NCHW| Optimal to use with [[cuDNN]]|
|NCHW(x)c | Blocking format used by [[oneDNN]] - NCHW16c for AV512 and NCHW8c for SSE4.1 |
|NHWC| Default format in [[TensorFlow]], sometimes faster on CPU|
|CHWN||

### NCHW16c and NCHW8c
* In order to achieve better vectorization and cache re-usage [[oneDNN]] introduces blocked layout that splits one or several dimensions into the blocks of fixed size. 
* nChw16c on AVX512+ systems - Block of channels and block size of 16
* nChw8c on SSE4.1+ systems - Block of channels and block size of 8
![](https://oneapi-src.github.io/oneDNN/mem_fmt_blk.png)
### See also
* [[oneDNN]] | [[TensorFlow]] | [[CuDNN]]
