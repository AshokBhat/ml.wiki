## About 
* Attention models, or attention mechanisms
* Allows models to focus on specific bits of the complex input before understanding the whole picture

### How do they work?
* Similar to humans, attention models focus on a specific bit of complex input before trying to understand the rest.
* Once a specific bit is reasonably understood, the focus shifts to the other parts to gain the big picture.

### Limitations
* Higher computational cost
* Interpretability:  Understanding how attention models arrive at their decisions can be difficult. 

### Steps involved in an attention mechanism
       +-----------------+
       |    Input Data   |
       |  (Sequence of   |
       |     Vectors)    |
       +-----------------+
                  |
                  |  Embedding
                  v
         +------------------+
         | Query, Key, Value|  
         |  Computation     |
         +------------------+
                  |
                  |  Similarity Scores
                  v
         +------------------+
         | Similarity Score | 
         |    Calculation   |
         +------------------+
                  |
                  |  Attention Weights
                  v
         +------------------+
         |  Softmax Function| 
         |   (Normalization)|
         +------------------+
                  |
                  |  Weighted Sum
                  v
         +------------------+
         |  Weighted Sum of | 
         |     Values       |
         +------------------+
                  |
                  |  Integration
                  v
         +------------------+
         |  Final Context   | 
         |    Vector        |
         +------------------+


## FAQ
* What is an attention model?
* How does attention work?
* What are the benefits of using attention models?
* What are the limitations of attention models?
* What are some applications of attention models?
* What are the future directions of attention models?

## See also
* [[RNN]]
* [[BERT]]

