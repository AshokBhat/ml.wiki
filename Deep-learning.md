## About

### Neuron 
* Fundamental unit of Neural Network
* Receives an input, processes it and generates an output
* Output is either sent to other neurons for further processing or it is the final output.
![](https://pathmind.com/images/wiki/perceptron_node.png)

### Weights 
* When input enters the neuron, it is multiplied by a weight.
* Initialized to random values and updated during the model training process
* Higher weight - More significant input

### Bias
* Linear component - `input*weight + bias`
* Added to change the range of the weight multiplied input

### [[Activation function ]]
* Non-linear function that translates the input signals to output signals
* `output = f(a*W+b)` where `f()` is the activation function.
* Common functions - [[Sigmoid]], [[ReLU]] and [[softmax]]

### Neural network
* Many interconnected neurons
* They pass data between themselves
* They have associated weights which are tuned based upon the network’s "experience" 
* Activation thresholds which, if met by a combination of their associated weights and data passed to them, are fired
* Combinations of fired neurons result in "learning".

### Input / Output / Hidden Layer
* Input layer - Receives the input, first layer
* Output layer - Generates the output, final layer
* Hidden layers - Layers in between, who do processing and are hidden

### Forward propogation
* Movement of the input through the hidden layers to the output layers
* Information travels in a single direction FORWARD.

### Cost/Loss function
* Measures the accuracy of the network
* Goal of training - Minimize the cost function

### Gradient descent
* Optimization algorithm for minimizing the cost
* Move a little, recalculate cost function, continue till we reach the bottom - minimum cost point

### Stochastic Gradient Descent
* Random samples from the training data are chosen in each run to update parameter during optimisation within the framework of gradient descent.
* Converges much faster, but path is noiser

### Learning Rate
* Amount of minimization in the cost function in each iteration

### Epoch
* A full training pass over the entire dataset such that each example has been seen once

### Classification
* Process of predicting the class of given data points
* Classes are sometimes called as targets/ labels or categories

### Binary classification
* Classifying into two groups
* Example - Is this mail spam or not? Will it rain today or not?

### Multiclass classification 
* Classifying instances into one of three or more classes
* Example - Is this mail spam or important or promotion? Is this picture a cat or a dog or a tiger?

### Regression
- What is the response we expect? Continuous-response value
- Examples: What is the price of a house in a specific city? what is the value of the stock? 

### Max/Average pool
* Sample-based discretization process
* Down-sample an input representation
    - Reduce dimensions
    - Make assumptions about features contained in the sub-regions binned
    
![Pooling](https://www.researchgate.net/publication/333593451/figure/fig2/AS:765890261966848@1559613876098/Illustration-of-Max-Pooling-and-Average-Pooling-Figure-2-above-shows-an-example-of-max.png)


### Logistic function
* Common "S" shape (sigmoid curve)
* Useful in many fields including artificial nueral networks

### Perceptron
* Binary classifier
* ![Perceptron equation](https://wikimedia.org/api/rest_v1/media/math/render/svg/c27b30e07934b4fc8f346ec6fafd5b077d0d4efc)

### Sigmoid neuron
* Activation function is logisitic function as compared to step function for perceptron


### Parameter
* A variable of a model that the machine learning system trains on its own
* Example - weights are parameters whose values the machine learning system gradually learns through successive training iterations

### Hyperparameter
* The "knobs" that you tweak during successive runs of training a model.
* Example - learning rate

## See also
