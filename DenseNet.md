## About
* Dense Convolutional Network, a form of [[CNN]]
### Variants
* DenseNet-100 | DenseNet-190 | DenseNet-250
## Paper
* Title: Densely Connected Convolutional Networks
* Link: https://arxiv.org/pdf/1608.06993v3.pdf
* Date: 2016-18
### Abstract
> Recent work has shown that [[convolutional network|CNN]]s can be substantially deeper, more accurate, and efficient to train if they contain shorter connections between [[layer]]s close to the input and those close to the output. 

> In this paper, we embrace this observation and introduce the Dense Convolutional Network ([[DenseNet]]), which connects each layer to every other layer in a feed-forward fashion. 

> Whereas traditional [[convolutional network|CNN]]s with L [[layer]]s have L connections - one between each layer and its subsequent layer - our network has L(L+1)/2 direct connections. For each layer, the [[feature-map]]s of all preceding [[layer]]s are used as inputs, and its own [[feature-map]]s are used as inputs into all subsequent layers. 

> DenseNets have several compelling advantages: they alleviate the [[vanishing-gradient]] problem, strengthen [[feature propagation]], encourage feature reuse, and substantially reduce the number of [[parameter]]s. 

> We evaluate our proposed architecture on four highly competitive [[object recognition]] benchmark tasks ([[CIFAR]]-10, [[CIFAR]]-100, SVHN, and [[ImageNet]]). DenseNets obtain significant improvements over the [[state-of-the-art]] on most of them, whilst requiring less computation to achieve high performance.

### FAQ
* What is DenseNet?
* Is DenseNet better than ResNet?
## See also
* [[AlexNet]] | [[VGG]] | [[ResNet]] | [[Inception]] 
* [[MobileNet]] | [[DenseNet]] | [[ResNeXt]]
