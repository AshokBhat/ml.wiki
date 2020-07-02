## About
* An optimization technique
* To overlap computation with memory accesses in order to conserve compute cycles
## Mechanism
* Look for operators of different types that follow in a sequence
  * Compute-bound, memory-bound, I/O bound, etc) 
* Fuse them into a single operator.
## Illustration
![](https://www.intel.com/content/dam/www/public/us/en/ai/posts/Figure-1-Pad-Fusion-Optimization-Before-and-After-Fusion-.jpg)
## See also
* [[Pruning]]