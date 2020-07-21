## About  
* Built around smaller, [[depth-wise-separable convolution |depthwise convolution]]s
* Reduced [[model]] complexity and computational burden

### MobileNet v1 vs [[ResNet-50]] v1.5
* Reduces the [[parameter]]s by 6.1x 
* Reduces operations by 6.8x

## Paper
* MobileNets: Efficient Convolutional Neural Networks for Mobile Vision Applications
### Abstract
> We present a class of efficient models called [[MobileNet]] for mobile and embedded vision applications. MobileNets are based on a streamlined architecture that uses [[depth-wise separable convolution|Depthwise convolution]]s to build lightweight [[deep neural network]]s. 

> We introduce two simple global [[hyperparameter]]s that efficiently trade-off between latency and [[accuracy]]. These [[hyper-parameters|hyperparameter]] allow the [[model]] builder to choose the right sized model for their application based on the constraints of the problem. 

> We present extensive experiments on resource and [[accuracy]] tradeoffs and show strong performance compared to other popular models on [[ImageNet]] classification. We then demonstrate the effectiveness of [[MobileNet]]s across a wide range of applications and use cases including [[object detection]], fine-grain classification, face attributes, and large scale geo-localization

## See also
* [[MobileNet]] | [[MobileNet v1]] | [[MobileNet v2]]
* [[ResNet-50]]