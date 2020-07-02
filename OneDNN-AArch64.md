## AArch64 support in OneDNN
* Experimental support in 1.5.x 
* GCC compiler with OpenMP on Linux 

### Status
|Version| Release date|AArch64 notes|
|-|-|-|
|0.21.x| May 20| No support|
|-|-|-|
|<1.5.x | Jul 19| No support|
|1.5.x | Jun 20|Yes|
|1.6.x | Jul 20|CBLAS support|
|-|-|-|
|2.x   | 2020 | ?| 

### Build steps
* Prepare build space
> mkdir -p build && cd build

* Configure
> cmake .. -DCMAKE_SYSTEM_PROCESSOR=AARCH64 

### Benchmarking
* Run [[RESNET-50]] benchmark
> tests/benchdnn/benchdnn --conv --cfg=f32 --batch=../tests/benchdnn/inputs/conv/shapes_resnet_50


## See Also
* [[OneDNN]]
* [[ArmNN]]

