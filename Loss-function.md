## Description
* A performance metric using during [[training]]
* Reflects quality of [[neural network]]
* Training goal is to minimize the loss function

### Example loss functions
|Function| Operation|
|-|-|
|MeanSquaredError | Mean of squares of errors between [[label]]s and predictions|
|MeanAbsoluteError| Mean of the absolute difference between [[label]]s and predictions|

## FAQ
- What is the loss function?
- How is the loss function used during [[training]]?
- Why does minimizing [[loss function]] help [[training]] algorithms to arrive at the best possible [[parameter]]s?
- What is the difference between [[loss function]] and [[cost function]]?

## [[Keras]] support
* `tf.keras.losses` provides many loss functions.

## See also
* [[Training]] 
* [[Cost function]]
