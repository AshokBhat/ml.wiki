## About
* Common practice to overlap computation with memory accesses in order to conserve compute cycles
* Operator fusion optimizations look for operators of different types (such as compute-bound, memory-bound, I/O bound, etc) that follow in a sequence, and fuses them into a single operator.
## Illustration
![](https://www.intel.com/content/dam/www/public/us/en/ai/posts/Figure-1-Pad-Fusion-Optimization-Before-and-After-Fusion-.jpg)
## See also
* [[Pruning]]