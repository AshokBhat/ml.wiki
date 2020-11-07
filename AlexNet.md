## About 
* A [[convolutional neural network|CNN]]
* Winner - 2012 [[ILSVRC]] [[classification]] 
* Used [[Convolutional Layer]], [[Pooling Layer]] and [[Fully Connected Layer]]
* Used [[ReLU]] [[activation function]]s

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
* ImageNet Classification with Deep Convolutional Neural Networks
* https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf

> We trained a large, deep [[convolutional neural network|CNN]] to classify the 1.2 million high-resolution images in the [[ImageNet]] LSVRC-2010 contest into the 1000 different classes. 

> On the test data, we achieved [[top-1|Top-1 Accuracy]] and [[top-5|Top-5 Accuracy]] error rates of 37.5% and 17.0% which is considerably better than the previous [[state-of-the-art]]. 

> The neural network, which has 60 million parameters and 650,000 neurons, consists of five [[convolutional layer]]s, some of which are followed by [[max-pooling]] layers, and three [[fully-connected layer]]s with a final 1000-way [[softmax]]. 

> To make training faster, we used non-saturating neurons and a very efficient GPU implementation of the convolution operation. 

> To reduce [[overfitting]] in the fully-connected layers we employed a recently-developed [[regularization]] method called "[[dropout]]" that proved to be very effective. 

> We also entered a variant of this model **in the ILSVRC-2012 competition and achieved a winning top-5 test error rate of 15.3%, compared to 26.2% achieved by the second-best entry**.

### FAQ
* What is [[AlexNet]] used for?
* What is [[AlexNet]] [[model]]?
* How many convolutional layers are there in [[AlexNet]]?
* How long does it take to train [[AlexNet]]?
* How many parameters does [[AlexNet]] have?

### PyTorch model
* https://github.com/pytorch/vision/blob/master/torchvision/models/alexnet.py
```
class AlexNet(nn.Module):

    def __init__(self, num_classes: int = 1000) -> None:
        super(AlexNet, self).__init__()
        self.features = nn.Sequential(
            nn.Conv2d(3, 64, kernel_size=11, stride=4, padding=2),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(kernel_size=3, stride=2),
            nn.Conv2d(64, 192, kernel_size=5, padding=2),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(kernel_size=3, stride=2),
            nn.Conv2d(192, 384, kernel_size=3, padding=1),
            nn.ReLU(inplace=True),
            nn.Conv2d(384, 256, kernel_size=3, padding=1),
            nn.ReLU(inplace=True),
            nn.Conv2d(256, 256, kernel_size=3, padding=1),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(kernel_size=3, stride=2),
        )
        self.avgpool = nn.AdaptiveAvgPool2d((6, 6))
        self.classifier = nn.Sequential(
            nn.Dropout(),
            nn.Linear(256 * 6 * 6, 4096),
            nn.ReLU(inplace=True),
            nn.Dropout(),
            nn.Linear(4096, 4096),
            nn.ReLU(inplace=True),
            nn.Linear(4096, num_classes),
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        x = self.features(x)
        x = self.avgpool(x)
        x = torch.flatten(x, 1)
        x = self.classifier(x)
        return x
```

## See also
* [[State-of-the-art]] : [[AlexNet]] | [[VGG]] | [[ResNet]] | [[Inception]] | [[EfficientNet]]
* Others: [[DenseNet]] | [[MobileNet]] | [[ResNext]]
