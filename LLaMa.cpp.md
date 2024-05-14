## About
* [[LLaMa]] inference code in C++.
* Allows running [[LLaMa]] locally on variety of hardware

## Performance
|Device| Model| Performance|
|-|-|-|
| Pixel 5 | 7B model | 1 token/second
| M2 Macbook Pro | 7B model | 16 token/second
| 4GB Raspberry Pi | 7B model | 0.1 token/second.

## vs [[Ollama]]
| Feature | Llama.cpp | Ollama |
|---------|-----------|--------|
| **Introduction** | An open-source, lightweight, and efficient implementation of the LLaMA language model developed by Meta | An optimized version of Llama.cpp, focusing on performance and efficiency |
| **Creator** | Georgi Gerganov | Jeffrey Morgan |
| **Release Date** | March 2023 | July 2023 |
| **Primary Goal** | To provide faster inference and lower memory usage compared to the original Python implementation | To further optimize the performance and efficiency of Llama.cpp |
| **Hardware Compatibility** | Runs on consumer-grade hardware without high-end GPUs or specialized hardware | Similar to Llama.cpp, with additional optimizations for consumer-grade hardware |
| **Optimization Techniques** | Uses quantization techniques to reduce model size and memory footprint | Improved matrix multiplication, better caching and memory management, optimized data structures and algorithms |
| **Model Support** | Initially started with Meta’s LLaMA, now supports 37 models | Built on Llama.cpp, maintains compatibility with it |
| **Unique Features** | Popular among developers for experimenting on resource-constrained devices | Introduces Modelfiles similar to Dockerfiles, automatic model loading/unloading |
| **Community and Contributions** | Grown by hundreds of contributors | Actively developed, inspired tools like localllm, lmstudio |

## vs PyTorch
| Feature | PyTorch | LLama.cpp |
|---------|---------|-----------|
| **Primary Use** | Deep learning framework offering tensors and dynamic neural networks with strong GPU acceleration | LLM inference in C/C++ focusing on efficiency and portability |
| **Language** | Python | C++ |
| **License** | BSD 1-Clause License | MIT License |
| **Core Architecture** | Dynamic computational graph | Efficient implementation of Meta’s LLaMa architecture |
| **Model Support** | Supports various model architectures | Focused on LLaMa models |
| **Optimization** | GPU acceleration, Autograd for automatic differentiation | Focused optimization for single model architecture, efficiency gains through formats like GGML and GGUF |
| **Community and Support** | Large community, extensive documentation, and support | Dynamic open-source community with substantial contributions |
| **Compatibility** | Broad compatibility with various tools and libraries | CPU-first design for universal compatibility |
| **Development Activity** | Highly active development with frequent updates | Actively developed with a focus on LLM inference |

## See also
* [[LLaMa]]











