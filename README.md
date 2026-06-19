## Performance

| Metric | Score |
|----------|----------|
| Test Accuracy | 92.75% |
| Test F1 Score | 92.68% |
| Test Loss | 0.1768 |

## Note

The trained model weights are not included in this repository due to GitHub file size limitations. The repository contains the complete training, evaluation, and inference pipeline.
# Emotion Intelligence System using BERT

A transformer-based NLP application that classifies human emotions from text using a fine-tuned BERT model.

## Overview

This project uses **BERT (bert-base-uncased)** and the **Hugging Face Transformers** library to perform multiclass emotion classification. The model is fine-tuned on the `dair-ai/emotion` dataset and can predict emotions from user-provided text along with confidence scores and probability distributions.

## Features

* Emotion Classification using BERT
* Fine-tuning with Hugging Face Transformers
* Custom Inference Pipeline
* Softmax Probability Outputs
* Error Analysis and Misclassification Review
* Confusion Matrix Evaluation
* Model Saving and Reloading
* Deployment-Ready Architecture

## Dataset

Dataset: `dair-ai/emotion`

Emotion Classes:

* Sadness
* Joy
* Love
* Anger
* Fear
* Surprise

## Model Architecture

* Base Model: bert-base-uncased
* Framework: PyTorch
* Library: Hugging Face Transformers
* Task: Sequence Classification

## Results

| Metric        | Score  |
| ------------- | ------ |
| Test Accuracy | 92.75% |
| Test F1 Score | 92.68% |
| Test Loss     | 0.1768 |

## Project Structure

```text
Emotion-Intelligence-System-using-BERT/
│
├── notebooks/
│   ├── 01_dataset_understanding.ipynb
│   ├── 02_baseline_tfidf.ipynb
│   └── 03_emotionsense_bert.ipynb
│
├── models/
│   └── emotion_bert_model/
│
├── README.md
└── .gitignore
```

## Key Concepts Demonstrated

* WordPiece Tokenization
* CLS and SEP Tokens
* Input IDs
* Attention Masks
* Dynamic Padding
* BERT Fine-Tuning
* Trainer API
* Softmax Probabilities
* Model Evaluation
* Error Analysis

## Tech Stack

* Python
* PyTorch
* Hugging Face Transformers
* Scikit-learn
* NumPy
* Pandas
* Matplotlib
* Seaborn

## Future Improvements

* Streamlit Web Application
* Hugging Face Spaces Deployment
* FastAPI Inference Endpoint
* Docker Containerization
* ONNX Optimization