## About
* Deep learning [[recommendation | recommender systems]] [[model]]
* Introduced by [[Facebook]] research
* https://ai.facebook.com/blog/dlrm-an-advanced-open-source-deep-learning-recommendation-model/

## DLRM v1 vs V2
| Feature/Aspect           | DLRMv1                                   | DLRMv2                                                      |
|-------------------------|------------------------------------------|-------------------------------------------------------------|
| **Use Case Representation** |  | More realistic large-scale recommender system benchmark      |
| **Model Architecture**  | Uses an interactions layer to combine features | Replaces interactions layer with a three-layer DCNv2 cross network |
| **Input Encoding**      | One-hot categorical inputs                | Multi-hot categorical inputs                                 |
| **Dataset**             | Smaller, less complex dataset              | Larger, more complex dataset |
| **Hardware Utilization**| Less demanding on memory bandwidth         | Requires higher memory bandwidth |




## MLPerf numbers (DLRMv2 99.99)
| Hardware | CPU | Cores | Offline(samples/s)|Server (samples/s)|
|-|-|-|-|-|
|1 Node, 2 socket, Granite Rapids|Xeon 6787P|86 |12397|11788|
|1 Node, 2 socket, Granite Rapids|Xeon 6980P|128 |18686|18117|

## See also
* [[Facebook]] 
