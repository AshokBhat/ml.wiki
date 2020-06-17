## Description
* A performance metric using during [[training]]
* Reflects how well the [[neural network]] generates values that are close to the desired values
* Difference between the desired output and the actual output
* Training goal is to minimise the loss function

## Examples
|Function| Operation|
|-|-|
|MeanSquaredError | Computes the mean of squares of errors between [[labels]] and predictions|
|MeanAbsoluteError| Computes the mean of the absolute difference between [[label]]s and predictions|

## FAQ
- What is the loss function?
- How is the loss function used during [[training]]?
- Why does minimizing [[loss function]] help [[training]] algorithms to arrive at best possible [[parameters]]?

## Keras support
* `tf.keras.losses` provides many loss functions.

## See also
* [[Training]] 
