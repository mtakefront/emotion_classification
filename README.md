# Emotion Classification Project

This project focuses on **emotion classification from text** using multiple NLP approaches, ranging from traditional machine learning models to modern transformer-based architectures and large language models (LLMs).

---

## 📌 Project Overview

The goal of this project is to classify text into emotion categories such as:

- Joy
- Sadness
- Anger
- Fear
- Love
- Surprise

Different modeling approaches were explored and compared to understand their strengths and weaknesses.

---

## 🧠 Methods Used

### 1. LLM Prompting
- Zero-shot classification
- Few-shot prompting
- Analysis of model behavior and bias (e.g., overprediction of certain classes)

### 2. Embeddings + Classical ML
- Text embeddings generated using transformer models
- Logistic Regression used for classification

### 3. Transformer-Based Model
- Fine-tuned BERT model for emotion classification
- Training and evaluation on labeled dataset

---

## 📊 Evaluation

Models were evaluated using:
- Accuracy
- Confusion Matrix
- Error analysis

Key observations:
- Some classes (e.g., *joy*) tend to be over-predicted
- Certain emotions are harder to distinguish (e.g., *love vs joy*, *fear vs surprise*)

---

## 🏆 Results

- Transformer-based models (BERT) generally performed the best
- Embedding + Logistic Regression provided a strong baseline
- LLM prompting worked but showed inconsistency in classification

---

## ⚠️ Limitations

- Class imbalance affects predictions
- Some emotions are semantically close, leading to confusion
- LLM outputs are not always stable

---

## 🚀 Future Work

- Hyperparameter tuning for transformer models
- Better prompt engineering for LLMs
- Data augmentation to improve minority classes
- Trying more advanced models (e.g., RoBERTa, DistilBERT)

---

## 🛠️ Technologies Used

- Python
- Hugging Face Transformers
- Scikit-learn
- Pandas / NumPy
- Matplotlib / Seaborn

---

## 📁 Project Structure
