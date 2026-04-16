# Social Media Moderation System

## Overview
This project builds a two-stage system:
1. Hate speech classifier
2. Semantic similarity search

Dataset is generated using custom Python code.
---

## Dataset
- Synthetic dataset with 2000 rows
- Features: text, platform, language, topic, sentiment
- Target: hate_speech

Class imbalance exists (300 hate, 1700 normal)

---

## Steps

### 1. Data Analysis
- Checked class imbalance
- Important for choosing F1 score

---

### 2. CNN on MNIST
- 2 convolution layers
- Used for image understanding
- Learns edges and patterns

---

### 3. Text Classification
- TF-IDF vectorization
- Logistic Regression model
- Metric: F1 Score

---

### 4. Semantic Similarity
- Cosine similarity on TF-IDF vectors
- Finds similar posts

---

### 5. Two-Stage Pipeline
- Stage 1: Detect hate
- Stage 2: Retrieve similar posts

Improves detection of hidden harmful content

---

## Theory

### CNN 
Convolutional Neural Networks detect patterns in images using filters.

### TF-IDF
Converts text into numbers based on word importance.

### Cosine Similarity 
Measures similarity between text vectors.

### Class Imbalance
More normal posts than hate posts.
Accuracy is misleading, so F1 score is used.

### Two-Stage System
Combines classification and retrieval for better coverage.

---
