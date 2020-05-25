## About
* If the target label is one of your top 5 predictions (the 5 ones with the highest probabilities).

## Example  
Let's say you're applying a machine learning algorithm for object recognition using a neural network. 
A picture of a cat is shown, and these are the outputs of your neural network:

* Tiger: 0.40
* Dog: 0.30
* Cat: 0.10
* Lynx: 0.09
* Lion: 0.08
* Bird: 0.02
* Bear: 0.01

In the above-mentioned probabilities:
* Using top-1 accuracy, you will count this output as wrong, because it predicted a tiger.
* Using top-5 accuracy, you count this output as correct, because the cat is among the top-5 guesses.

## Image classification  
* [[AlexNet]]: Top-5 Accuracy: 80.3%
* [[VGG]]16: Top-5 Accuracy: 90.0%
* [[ResNet-50]]: Top-5 Accuracy: 92.9%
* [[ResNeXt]]50_32x4d: Top-5 Accuracy: 93.7%


