## Description
* **Res**idual neural **net**work (ResNet)
* An [[artificial neural network]] of a kind that builds on constructs known from pyramidal cells in the cerebral cortex. 
* Residual neural networks do this by utilizing skip connections, or shortcuts to jump over some layers. 

## History
* Winner of 2015 [[ILSVRC]] classification
* Achieved a [[top-5|Top-5 accuracy]] error rate of 3.57% in 2015 which beats human-level performance on [[ImageNet]] dataset

### Variants
* Resnet-18 | Resnet-34 | [[Resnet-50]] | Resnet-101 | Resnet-152

## Paper
* Title - Deep Residual Learning for Image Recognition
* Link - https://arxiv.org/pdf/1512.03385v1.pdf

### Abstract
> Deeper [[neural network]]s are more difficult to train. **We present a residual learning framework to ease the [[training]] of networks that are substantially deeper than those used previously**. We explicitly reformulate the layers as learning residual functions with reference to the layer inputs, instead of learning unreferenced functions. **We provide comprehensive empirical evidence showing that these residual networks are easier to optimize, and can gain accuracy from considerably increased depth**. 

> On the [[ImageNet]] dataset we evaluate **residual nets with a depth of up to 152 layers---8x deeper than [[VGG]] nets but still having lower complexity**. An ensemble of these residual nets achieves a 3.57% error on the ImageNet test set. This result won the **1st place on the [[ILSVRC]] 2015 classification task**. We also present an analysis on [[CIFAR-10|CIFAR]] with 100 and 1000 layers.

> The depth of representations is of central importance for many visual recognition tasks. Solely due to our extremely deep representations, we obtain a 28% relative improvement on the [[COCO]] object detection dataset. 

> Deep residual nets are foundations of our submissions to ILSVRC & COCO 2015 competitions, where we also won the 1st place on the tasks of ImageNet detection, ImageNet localization, COCO detection, and COCO segmentation.

### ResNet architecture
![](https://miro.medium.com/max/960/1*aq0q7gCvuNUqnMHh4cpnIw.png)
### ResNet blocks
![](https://miro.medium.com/max/720/1*zS2ChIMwAqC5DQbL5yD9iQ.png)

## See also
* [[AlexNet]] | [[VGG]] | [[ResNet]] | [[Inception]] 
* [[MobileNet]] | [[DenseNet]] | [[ResNeXt]]
* [[ResNet-50]] | [[ResNet-50 Performance]]
