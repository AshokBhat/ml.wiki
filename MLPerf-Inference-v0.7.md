## CPU Inference 
* Intel(R) Xeon(R) Gold 6258R CPU @ 2.70GHz (Cascade Lake, 28-cores)
* ResNet-50

|Id|Software|Server (queries/s)| Offline (samples/s)|
|-|-|-|-|
|1-node-2S-CLX-MXNet-INT8	|MXNet		|1,798|	2,812|															
|1-node-2S-CLX-OpenVINO-INT8	|OpenVINO	|2,078|	2,811|
|1-node-2S-CLX-TensorFlow-INT8	|TensorFlow v2.3.0|1,728|2,714|
