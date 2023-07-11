## About
* Bidirectional Encoder Representations from [[Transformer]]s (BERT)
* for [[Natural Language Processing]] (NLP) pre-training
* Open-sourced in 2018 by [[Google]]

## Quote
> 'BERT is a substantial breakthrough and has helped researchers and data engineers across the industry achieve state-of-art results in many NLP tasks' - AWS blog

## Deployments
|Company|Deployment|
|-|-|
|[[Google]] | BERT powers almost every single English based query done on Google Search - 2020|
|[[Microsoft]] | In `Bing` to improve the quality of search results since April 2019|

## Applications
* Text Classification: for tasks such as sentiment analysis, topic classification, intent recognition, and spam detection
* Named Entity Recognition (NER): Identify and classify named entities like names of people, organizations, locations, and more within a given text. 
* Question Answering
* Text Summarization
* Language Generation
* Machine Reading Comprehension

## MobileBERT 
* BERT has high latency and a large number of model parameters
* MobileBERT is a thin version of BERT_LARGE

## DistilBERT
* Small, fast, cheap, and light Transformer model
* 40% fewer parameters than bert-base-uncased
* Runs 60% faster while preserving over 95% of BERT's performances as measured on the GLUE language understanding benchmark.

| Aspect          | BERT                                     | DistilBERT                                     |
|-----------------|------------------------------------------|------------------------------------------------|
| Model Size      | Larger (e.g., BERT-base has 110M params) | Smaller (e.g., around 66M params)              |
| Training Process| Pre-training + Fine-tuning                | Pre-training + Distillation                    |
| Performance     | High performance on NLP tasks            | Slightly lower performance compared to BERT    |
| Inference Speed | Slower due to larger model size           | Faster due to smaller model size               |

## FAQ
* What is [[BERT]] useful for?
* Why is it so quoted and important?
* How is DistilBERT different than BERT?
* Is DistilBERT better than BERT?

## See more 
* [[Google]] Research [[BERT]] Repo - https://github.com/google-research/bert
* [[GPT]]
