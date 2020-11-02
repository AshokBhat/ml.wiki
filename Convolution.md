![](https://www.semanti.ca/blog/assets/Glossary-of-Machine-Learning-Terms/convolution.gif)
## Description
* The term convolution refers to the mathematical combination of two functions to produce a third function. It merges two sets of information. 
* In the case of a [[CNN]], the convolution is performed on the input data with the use of a filter/kernel to then produce a [[feature map]]

## Implementation methods
* Direct convolution - No usage of [[GEMM]]s or [[FFT]]s
* Indirect convolution - Using [[GEMM]] (via [[im2col]]), [[Winograd]] or [[FFT]].

## FAQ
- What is convolution?
- Why is it used in [[machine learning]]?

## See also
* [[Image classification]] 
* [[CNN]] | [[Convolutional Layer]] | [[1x1 Convolution]]
* [[Convolutional Filter]]
* [[GEMM]] | [[Winograd]] | [[FFT]]
