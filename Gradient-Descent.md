## Description
* An optimization algorithm 
* Used to minimize some function 
* by iteratively moving in the direction of steepest descent 
* Descent defined by the negative of the [[gradient]]

### Usage
* To update the parameters of the model

## FAQ
- **What is the algorithm**?
  - To minimize a function
  - Iterative 
- **How is it used in machine learning**?
  - During [[training]] to update the [[parameter]]s of the [[model]]
- **Why are the different ways of doing gradient descent**?
  - [[Batch gradient descent]] - During each pass, process all [[example]]s
  - [[Stochastic gradient descent]] - During each pass, process 1 random [[example]]
  - [[Mini-batch gradient descent]] - During each pass, process N random [[example]]s, with N << all the training examples.
## See also
* [[Learning rate]] 
