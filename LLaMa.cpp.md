## About
* [[LLaMa]] inference code in C++.
* Allows running [[LLaMa]] locally on variety of hardware

## Performance
|Device| Model| Performance|
|-|-|-|
| Pixel 5 | 7B model | 1 token/second
| M2 Macbook Pro | 7B model | 16 token/second
| 4GB Raspberry Pi | 7B model | 0.1 token/second.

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











