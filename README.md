# transformer-architecture-and-attention
# Transformer Architecture & Attention Mechanism

## Description
This project explores the working and architecture of Transformer models using pretrained Hugging Face models. It covers Attention Mechanisms, Encoder, Decoder, Tokenization, Text Generation, and Model Inference.

The project demonstrates Transformer concepts through practical implementations using Python, NumPy, PyTorch, and Hugging Face Transformers.

## Objectives
- Understand the history and evolution of Transformers.
- Explore tokenization and pretrained models.
- Implement Scaled Dot-Product Attention using NumPy.
- Understand Self-Attention and Cross-Attention.
- Explore Encoder-only, Decoder-only, and Encoder-Decoder architectures.
- Understand Positional Encoding and Causal Attention.
- Perform text generation, sentiment analysis, and translation.
- Evaluate pretrained models and understand their limitations.

## Models Used

| Model | Architecture | Application |
|---|---|---|
| DistilBERT | Encoder-only | Sentiment Analysis |
| BERT | Encoder-only | Tokenization concepts |
| GPT-2 | Decoder-only | Text Generation |
| T5-small | Encoder-Decoder | Translation & Summarization |

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- PyTorch
- Hugging Face Transformers
- Scikit-learn
- Jupyter Notebook

## Project Tasks
1. Introduction and History of Transformers
2. Self-Attention and Scaled Dot-Product Attention
3. Encoder and Decoder Architecture
4. Positional Encoding and Attention Mechanisms
5. Inference using Pretrained Transformer Models
6. Model Evaluation and Mini Application

## Mini Application
A text toolkit that performs:
- Sentiment Analysis
- Text Summarization
- English to French Translation
- Input Length Validation

## Model Evaluation
The project evaluates a pretrained sentiment analysis model on 200 IMDB test reviews using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

It also examines truncation effects, inference time, and hallucination in text generation.

## Installation

```bash
pip install "transformers>=4.55,<5" torch datasets sentencepiece protobuf matplotlib seaborn numpy pandas scikit-learn
```

## How to Run
1. Clone this repository.
2. Install the required libraries.
3. Open `DL_PR6.ipynb` in Jupyter Notebook or Google Colab.
4. Run the notebook cells sequentially.
5. Explore the outputs, attention visualizations, and model evaluations.

## Important Note
This project uses pretrained Hugging Face models. No model is trained or fine-tuned from scratch.

## Learning Outcomes
- Understanding Transformer architecture.
- Practical knowledge of attention mechanisms.
- Working with pretrained NLP models.
- Understanding model inference and evaluation.
- Identifying limitations such as computational cost and hallucination.

## Author
**Lakshay Berwa**

GitHub: [Lakshay-berwa](https://github.com/Lakshay-berwa)
