# naive-bayes-sentiment-analysis
Implementation of a Naive Bayes classifier from scratch for sentiment analysis on tweets. Includes data preprocessing, training, prediction, probability ratio computation, and error analysis.
# 🐦 Naive Bayes for Sentiment Analysis 🧠

This repository contains my implementation of a **Naive Bayes classifier** from scratch for **sentiment analysis** on tweets.  
The model predicts whether a tweet expresses a **positive** or **negative** sentiment by leveraging **conditional probabilities**.

---

## 🚀 Project Overview
In this project, I implemented the **Naive Bayes algorithm** step by step using **NumPy** to classify tweets.  
The workflow includes **data preprocessing**, **feature extraction**, **training**, **probability ratio calculations**, **prediction**, and **error analysis**.

This is a **Natural Language Processing (NLP)** project where we use word frequencies to classify sentiments.

---

## 📌 Key Features
- 🔹 Implements **Naive Bayes from scratch** without using libraries like Scikit-learn.
- 🔹 Performs **binary sentiment classification** (positive vs negative).
- 🔹 Computes **positive-to-negative word probability ratios**.
- 🔹 Handles **text preprocessing** and **feature extraction**.
- 🔹 Includes **error analysis** for performance improvement.
- 🔹 Predicts sentiment for **custom user-input tweets**.

---

## 🧩 Model Workflow

| Step                     | Description |
|------------------------|-------------|
| **Input**             | Tweets dataset with labeled sentiments |
| **Preprocessing**     | Clean text, remove stopwords, and tokenize |
| **Training**         | Use Naive Bayes to calculate word likelihoods |
| **Prediction**      | Classify tweets as positive or negative |
| **Evaluation**    | Accuracy, error analysis, and misclassified tweets |

---

## 📂 Project Structure

```bash
naive-bayes-sentiment-analysis/
│── data/                     # Dataset containing tweets & labels
│── notebooks/                # Jupyter notebook implementation
│── utils/                    # Helper functions for text processing & word counts
│── models/                   # Saved model parameters
│── results/                  # Performance metrics & visualizations
│── requirements.txt          # Project dependencies
└── README.md                # Documentation
