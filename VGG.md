## About
* Deep convolutional network for object recognition 
* Trained by Oxford's renowned Visual Geometry Group (VGG)
* VGG models computationally very intensive

## VGG16 Accuracy
* [[Top-1 Accuracy]]: 70.5%
* [[Top-5 Accuracy]]: 90.0%

## VGG19
* Number of layers: 46 
* Parameter count: 143,667,240
* [[Top-1 Accuracy]]: 75.2%
* [[Top-5 Accuracy]]: 92.5%

## Application
* Given image, find object name in the image. 
* Can detect any one of 1000 images
* Takes input image of size 224 * 224 * 3 (RGB image)

##  Components
Built using:
* [[Convolutional layer]]s (used only 3*3 size )
* [[Max pooling]] layers (used only 2*2 size)
* [[Fully connected layer]]s at end
* Total 16 layers
## Architecture
![](https://miro.medium.com/max/720/0*6D4Lp74Md6PiRvI8.png)
##  See also 
* [[AlexNet]] | [[VGG]] | [[ResNet]] | [[Inception]] 
* [[MobileNets]] | [[DenseNet]] | [[ResNeXt]]

