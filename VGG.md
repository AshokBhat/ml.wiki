## About
* Deep convolutional network for object recognition 
* Trained by Oxford's renowned Visual Geometry Group (VGG)
* VGG models computationally very intensive

### Variants
|Model|Weight Layers|Params|[[Top-1 Accuracy]]|[[Top-5 Accuracy]]|
|-|-|-|-|-|
|VGG16|16|138M|70.5%|90.0%|
|VGG19|19|143M|75.2%|92.5%|

### Application
* Given image, find object name in the image. 
* Can detect any one of 1000 images
* Takes input image of size 224 * 224 * 3 (RGB image)

### Architecture
![](https://miro.medium.com/max/720/0*6D4Lp74Md6PiRvI8.png)

Built using:
* [[Convolutional layer]]s (used only 3*3 size )
* [[Max pooling]] layers (used only 2*2 size)
* [[Fully connected layer]]s at end
* Total 16 layers

## Paper
* https://arxiv.org/pdf/1409.1556.pdf
* Title: Very deep convolutional networks for large-scale image recognition
* Abstract

> In this work we investigate the effect of the [[convolutional network|CNN]] depth on its [[accuracy]] in the large-scale image recognition setting. 

> **Our main contribution is a thorough evaluation of networks of increasing depth using an architecture with very small (3×3) [[convolution]] filters, which shows that a significant improvement on the prior-art configurations can be achieved by pushing the depth to 16–19 weight [[layer]]s.**

> These findings were the basis of our [[ImageNet]] Challenge 2014 submission, where our team secured the first and the second places in the localisation and classification tracks respectively. 

> We also show that our representations generalise well to other datasets, where they achieve state-of-the-art results. 

> We have made our two best-performing ConvNet models publicly available to facilitate further research on the use of deep visual representations in computer vision.

##  See also 
* [[AlexNet]] | [[VGG]] | [[ResNet]] | [[Inception]] 
* [[MobileNet]] | [[DenseNet]] | [[ResNeXt]]

