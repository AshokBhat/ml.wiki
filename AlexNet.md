## About 
* A [[convolutional neural network|CNN]]
* Winner - 2012 [[ILSVRC]] [[classification]] 
* Used [[Convolutional Layer]], [[Pooling Layer]] and [[Fully Connected Layer]]
* Used [[ReLU]] activation functions

### Significance
Showed that
* [[Depth]] of the [[model]] was essential for its high performance
* Computationally expensive
* Feasible due to the utilization of [[GPU]]s during [[training]]

### [[Accuracy]]
* [[Top-1 Accuracy]]: 57.0%
* [[Top-5 Accuracy]]: 80.3%

### Network
![AlexNet CNN layers](http://jeremyjordan.me/content/images/2018/04/AlexNet-CNN-architecture-layers.png)

## Paper
* [[ImageNet]] [[Classification]] with Deep Convolutional Neural Networks
* https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf

> We trained a large, deep [[convolutional neural network|CNN]] to classify the 1.2 million high-resolution images in the [[ImageNet]] LSVRC-2010 contest into the 1000 different classes. On the test data, we achieved [[top-1|Top-1 Accuracy]] and [[top-5|Top-5 Accuracy]] error rates of 37.5% and 17.0% which is considerably better than the previous [[state-of-the-art]]. 

> The [[neural network]], which has 60 million [[parameter]]s and 650,000 [[neuron]]s, consists of five [[convolutional layer]]s, some of which are followed by [[max-pooling]] layers, and three [[fully-connected layer]]s with a final 1000-way [[softmax]]. To make [[training]] faster, we used non-saturating neurons and a very efficient [[GPU]] implementation of the [[convolution]] operation. To reduce [[overfitting]] in the [[fully-connected layer]]s we employed a recently-developed [[regularization]] method called "[[dropout]]" that proved to be very effective. 

> We also entered a variant of this [[model]] **in the [[ILSVRC]]-2012 competition and achieved a winning top-5 test error rate of 15.3%, compared to 26.2% achieved by the second-best entry**.

### FAQ
* What is [[AlexNet]] used for?
* What is [[AlexNet]] [[model]]?
* How many convolutional layers are there in [[AlexNet]]?
* How long does it take to train [[AlexNet]]?
* How many parameters does [[AlexNet]] have?

## See also
* [[State-of-the-art]] : [[AlexNet]]| [[VGG]] | [[ResNet]] | [[Inception]] | [[EfficientNet]]
* Others: [[DenseNet]] | [[MobileNet]] | [[ResNext]]
