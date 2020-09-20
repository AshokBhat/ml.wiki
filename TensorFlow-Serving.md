## Description
* Serving is how you apply the machine learning [[model]] after you've trained it. 
* [[TensorFlow Serving]] makes the process of taking a [[model]] into production easier and faster. 
* Allows you to safely deploy new models and run experiments while keeping the same server architecture and APIs
* [[TensorFlow Serving]] is a flexible, high-performance serving system for machine learning models, designed for production environments. 
* Deals with the [[inference]] aspect of machine learning, taking models after [[training]] and managing their lifetimes, providing clients with versioned access via a high-performance, reference-counted lookup table. 
* Provides out-of-the-box integration with [[TensorFlow]] models, but can be easily extended to serve other types of models and data.

## Features
* Can serve multiple models, or multiple versions of the same [[model]] simultaneously
* Exposes both gRPC as well as HTTP [[inference]] endpoints
* Allows deployment of new [[model]] versions without changing any client code
* Supports canarying new versions and A/B testing experimental models
* Adds minimal latency to [[inference]] time due to efficient, low-overhead implementation
* Features a scheduler that groups individual [[inference]] requests into batches for joint execution on GPU, with configurable latency controls
* Supports many servables: [[Tensorflow]] models, embeddings, vocabularies, [[feature]] transformations and even non-Tensorflow-based machine learning models

## FAQ
- What is [[TensorFlow]] Serving?
- When is [[TensorFlow Serving]] useful?
- How is related to the rest of TensorFlow?
- Can [[TensorFlow Serving]] serve the [[ONNX]] model?

## See also
* [[TensorFlow]] 
