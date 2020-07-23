## About
* bfloat16 and its impact on inference.

### Different formats for inference and training.
* Same precision - Best practice - Use the same precision for [[training]] and [[inference]].
* Mismatched precision - Possible to train using [[fp32]] for activations, and then run an [[inference]] with [[bfloat16]] (or vice versa). 
* Mismatched precision - Verify converged [[accuracy]] using the precision that is used for [[inference]].

## See also
* [[bfloat16]]
* [[bfloat16 training]]
