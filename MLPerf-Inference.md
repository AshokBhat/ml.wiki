## About  
* Inference Benchmark

## Components  
| Area | Task | Load | Reference Model | Parameters | GOPS per Input | Data Set | Quality Target | Metric |
| -- | -- | -- | -- | -- | -- | -- | -- | --|
| Vision | [[Image Classification]] | Heavy | [[ResNet-50]] v1.5 | 25.6 million | 7.8 | [[ImageNet]] (224x224) | 99% OF [[FP32]] (76.456%) | [[Top-1 Accuracy]] |
| Vision | [[Image Classification]] | Light | [[MobileNet-v1]] 224 | 4.2 million | 1.138 | [[ImageNet]] (224x224) | 98% OF FP32 (71.676%) | Top-1 Accuracy |
| Vision | [[Object detection]] | Heavy | [[SSD]]-ResNet34 | 36.3 million | 433 | [[COCO]] (1200x1200) | 99% OF FP32 | 0.20 MAP |
| Vision | [[Object detection]] | Light | [[SSD]]-MobileNet-V1 | 6.91 million | 2.47 | [[COCO]] (300x300) | 99% OF FP32 | 0.22 MAP |
| Language | [[Machine translation]] | ? | [[GNMT]] | 210 million | | WMT16 EN-DE | 99% OF FP32 | 23.9 SacreBleu |


## Scenarios and Metrics
|Scenario| Query Generation| Metric |Samples/Query| Examples|
| -- | -- | -- | -- | -- | 
|Single-Stream (SS) |Sequential| 90th-Percentile Latency| 1 | Typing Autocomplete, Real-Time AR|
|Multistream (MS) |Arrival Interval With Dropping|Number Of Streams, Subject To Latency Bound |N|Multicamera Driver Assistance, Large-Scale Automation|
|Server (S) |[[Poisson Distribution]]|Queries Per Second Subject To Latency Bound|1| Translation Website|
|Offline (O) |Batch| Throughput |At Least 24,576| Photo Categorization|

## Closed vs Open systems 
Closed division - For comparison of different systems
* Same models, data sets, and quality targets to ensure comparability across wildly different architectures. 

Open division - For fostering innovation
* Innovation in ML systems, algorithms, optimization, and hardware/software co-design. 
* Same ML task but can change the model architecture and the quality targets

## Timeline
|Version|Date|
|-|-|
|MLPerf Inference v0.5|November 6th, 2019|


## Further information  
* MLPerf Inference Benchmark Paper - https://edge.seas.harvard.edu/files/edge/files/mlperf_inference.pdf

## See also 
* [[MLPerf Training]]
* [[ResNet-50]] | [[MobileNets]] | [[SSD]]