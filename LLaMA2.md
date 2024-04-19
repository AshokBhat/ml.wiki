## About
* By [[Meta]] and [[Microsoft]]
* Released in July 2023

### Details
* 7, 13, and 70 billion parameters.
* Trained on a dataset of 2 trillion tokens.

### License
* Commercial use permitted in products < 700 million monthly active users.
* A form needs to be filled.
* Model available from [[Hugging Face]]

## Variants
### Models
Model Name | Focus | Hugging Face Format
-- | -- | --
Llama2 | Base model (no specific focus) | No
Llama2-hf | Base model | Yes
Llama2-chat | Conversation | No
Llama2-chat-hf | Conversation | Yes

### LLaMA2.c
* https://github.com/karpathy/llama2.c
* Train the Llama 2 LLM architecture from scratch in PyTorch => Export the weights to a binary file => Load that into one ~simple 500-line C file that inferences the model.

### ONNX model
* https://github.com/microsoft/Llama-2-Onnx
* Needs a form to be filled to get access to submodules

## See also
* [[GPT-4]]
* [[LLaMA]] | [[LLaMA3]]