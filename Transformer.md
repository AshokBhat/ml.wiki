## About
* [[Deep learning]] [[model]]
* For handling sequential data
* Introduced in 2017 in the field of [[NLP]]

### vs [[RNN]]
* Does not require in-order processing of sequential data
* Higher parallelization than RNNs
* Reduced training time

### Adoption
* Adopted widely in [[NLP]], replacing older [[RNN]] models such as the [[LSTM]]
* Enabled training on larger [[dataset]]s

### Pretrained Transformer Models - BERT, GPT
* Led to the development of [[pre-trained]] systems such as [[BERT]] and [[GPT]]
* They were trained with huge general language datasets and can be fine-tuned to specific language tasks.

## Types of transformers
* Vision - [[Vision Transformer]]
* NLP - [[BERT]], [[GPT]]

## Comparative Analysis: BERT vs T5 vs GPT-3 vs PaLM vs Bard
Here's the modified table without the "PaLM" column:

| Feature               | BERT (2018)                   | T5 (2019)                          | GPT-3 (2020)                       | Bard (2023)                       |
|-----------------------|-------------------------------|-----------------------------------|------------------------------------|-----------------------------------|
| Company               | Google AI                     | Google AI                         | OpenAI                             | Google AI                         |
| Architecture          | Bidirectional **Transformer** | Text-to-Text **Transformer**      | Generative Pre-trained **Transformer**  3 | Conversational **Transformer**-based AI model |
| Encoder               | Bidirectional                 | Bidirectional                    | Unidirectional                    | Bidirectional                    |
| Decoder               | None                          | Autoregressive                   | Autoregressive                    | Autoregressive                   |
| Attention Mechanism   | Bidirectional self-attention  | Bidirectional self-attention     | Autoregressive self-attention    | Bidirectional self-attention with enhanced contextual understanding |
| Pre-trained           | Masked Language Model (MLM)   | Text-to-Text (Unified)           | Diverse datasets, large-scale    | Conversational datasets, extensive training data |
| Fine-tunable          | Yes                           | Yes                               | Yes                                | Yes                               |
| Contextual Understanding | Captures bidirectional context | Processes input and output as a sequence | Contextual understanding through autoregressive training | Enhanced contextual understanding for dynamic conversations |
| Use of Pre-training   | Pre-trained for various NLP tasks | Pre-trained for diverse NLP tasks | Pre-trained for a wide range of tasks | Pre-trained for conversational AI and various language tasks |
| Model Size            | Varied sizes                  | Varied sizes                      | Extremely large-scale model       | Large-scale model for versatile applications |
| Notable Achievements  | Introduced bidirectional context in pre-training | Unified approach to NLP tasks      | Massive scale and versatility     | Conversational AI capabilities and dynamic context handling |

## FAQ
1. How are transformers different?
1. In which areas, have transformers achieved [[state-of-the-art]] performance?

## See also
* [[RNN]] 
* [[GPT]]
