# Codec-Artificial-Intelligence-Internship

Welcome to my machine learning portfolio repository, developed during my internship at Codec. This repository showcases two complete, functional NLP and Recommender System projects built from scratch using Python and standard data science libraries.

---

## 📑 Table of Contents
- [Overview](#-overview)
- [Project 1: Movie Recommendation System](#1-movie-recommendation-system)
- [Project 2: Spam Email Classifier](#2-spam-email-classifier)
- [Tech Stack](#-tech-stack)
- [Repository Structure](#-repository-structure)
- [Installation & Usage](#-installation--usage)

---

## 🌐 Overview
During this internship, I focused on applying core machine learning concepts to real-world problems. The two projects in this repository demonstrate my ability to handle text data, extract features, and build predictive algorithms without relying on heavy, pre-built deep learning frameworks. 

---

## 🎬 1. Movie Recommendation System
A **Content-Based Filtering** recommendation engine that suggests similar movies based on textual genre descriptions. 

### How it Works:
1. **Feature Extraction:** Uses `TfidfVectorizer` (Term Frequency-Inverse Document Frequency) to convert text genres into numerical vectors. This mathematical representation gives more weight to unique genres and less weight to common ones.
2. **Similarity Computation:** Calculates the **Cosine Similarity** between the vectors to determine the multidimensional angle between movies.
3. **Recommendation:** Ranks the dataset based on the highest similarity scores to a user-selected target movie.

---

## 📧 2. Spam Email Classifier
An **Intelligent Text Classification** model designed to identify malicious or unsolicited messages (Spam) versus safe messages (Ham).

### How it Works:
1. **Bag of Words:** Uses `CountVectorizer` to break down sentences into individual tokens and build a frequency matrix of vocabulary words.
2. **Probabilistic Modeling:** Employs the **Multinomial Naive Bayes** algorithm, which uses Bayes' theorem to predict the probability of a message being spam based on the presence and frequency of specific trigger words (e.g., "urgent", "win", "free").
3. **Evaluation:** The model undergoes an 75/25 Train-Test split and is evaluated using accuracy scoring.

---

## 🛠 Tech Stack
- **Language:** Python 3.x
- **Data Manipulation:** `pandas`
- **Machine Learning Algorithms:** `scikit-learn` (Naive Bayes, Cosine Similarity)
- **Feature Extraction:** TF-IDF, Count Vectorization

---

## 📁 Repository Structure
```text
Codec-Artificial-Intelligence-Internship/
├── README.md                           # Project documentation (You are here)
│
├── movie_recommender/
│   ├── movie_recommender.py            # Main script for similarity matrix & logic
│   └── requirements.txt                # Dependencies for project 1
│
└── spam_classifier/
    ├── spam_classifier.py              # Main script for NLP training & testing
    └── requirements.txt                # Dependencies for project 2
