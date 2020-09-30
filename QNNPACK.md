## About
* Mobile-optimized library for low-precision high-performance neural network [[inference]].
* Quantized Neural Network PACKage by [[Facebook]]


## Performance
* 2x better than [[state-of-the-art]] on phones for benchmarks such as quantized [[MobileNetV2|MobileNet]]

## Deployment
* In Facebook apps on billions of devices.

## Architecture support
* Fast kernels on ARM
* Takes the slow fallback path on x86

## Integration
* Caffe2 backend of [[PyTorch]] 1.0 natively integrates QNNPACK

## Benchmarking
* End-to-End benchmarking - https://github.com/pytorch/QNNPACK#end-to-end-benchmarking

## Sources
1. Launch blog - https://engineering.fb.com/ml-applications/qnnpack/
1. GitHub Repo - https://github.com/pytorch/QNNPACK

## See also
* [[Facebook]] 
* [[XNNPACK]]
* [[NNPACK]]
* [[FBGEMM]]
