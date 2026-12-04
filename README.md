# Suicide Risk from Text on Online Media

## Overview
   An NLP and Machine Learning project that explores and evaluates LLM-based text embedding models to identify the most suitable model for suicide risk text classification. The generated embeddings are used with Support Vector Machine (SVM) to classify online media text into Suicide and Non-suicide categories.

## Objectives
1. To generate text embeddings for detecting suicide risk-related content using three embedding models: Qwen3-Embedding, IBM Granite Embedding, and multilingual-e5-large-instruct.
2. To evaluate the performance of the three embedding models in detecting suicide risk-related text.

## Dataset
- **Source:** Kaggle – Suicide Detection
- **Task:** Binary Text Classification
- **Classes:** Suicide and Non-suicide
- **Sampling:** Stratified Sampling

## Methodology

1. **Data Preparation** – Prepare and organize the dataset.
2. **Data Sampling** – Apply stratified sampling to select representative data from Suicide and Non-suicide classes.
3. **Text Cleaning** – Clean text using PySpellChecker and LanguageTool.
4. **Text Embedding** – Generate text embeddings using three models:
   - Qwen3-Embedding 0.6B and 4B
   - IBM Granite Embedding 97M and 311M
   - multilingual-e5-large-instruct
5. **Classification** – Train Support Vector Machine (SVM) using the generated embeddings.
6. **Model Evaluation** – Evaluate and compare model performance using Accuracy, Precision, Recall, F1-score, and Confusion Matrix.

## Text Cleaning Comparison

| Method | Accuracy |
|---|---:|
| PySpellChecker | 95.43% |
| LanguageTool | 95.24% |

**Best Text Cleaning Method:** PySpellChecker

## Embedding Models
- IBM Granite Embedding 97M and 311 M
- Qwen3 Embedding 0.6B and 4B
- Multilingual E5 Embedding

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Technologies
- Python
- Google Colab
- Hugging Face Transformers
- Sentence Transformers
- Scikit-learn
- PySpellChecker
- LanguageTool
- Pandas
- NumPy
- Matplotlib

## Disclaimer
This project is for research and educational purposes only. It is not intended to diagnose mental health conditions or replace professional assessment.
