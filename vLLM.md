## About
* LLM inference & serving engine
* Easy, Fast, and Open Source
* High throughput (Up to 24x)
* Efficient Memory Management: Uses PagedAttention
* Cross-Platform: GPUs and CPUs

## Offline API
* Python interface for offline batched inference

<pre>
from vllm import LLM

# Example prompts.
prompts = ["Hello, my name is", "The capital of France is"]

# Create an LLM with HF model name.
llm = LLM(model="meta-llama/Meta-Llama-3.1-8B")

# Generate texts from the prompts. 
outputs = llm.generate(prompts) # also llm.chat(messages)]
</pre>

## See also 
* [[PyTorch]]
* [[llama.cpp]]