#  KNN Iris Classifier 

> **Data Classification Using Machine Learning** 

---

##  Project Overview

This project builds a complete **supervised machine learning pipeline** — from raw data to intelligent predictions — using the classic Iris dataset and the K-Nearest Neighbors (KNN) algorithm.

Built as part of the DecodeLabs AI Industrial Training Programme, it walks through every stage of a real-world classification workflow: data exploration, preprocessing, model training, hyperparameter tuning, and evaluation.

---

##  What This Project Covers

| Stage | Details |
|---|---|
| **Data Loading** | Iris dataset via scikit-learn |
| **Exploration** | Statistical summary, class balance, pairplots |
| **Preprocessing** | Feature scaling with `StandardScaler` |
| **Splitting** | 80/20 Train-Test split with shuffle |
| **Tuning** | Elbow Method to find optimal K |
| **Training** | K-Nearest Neighbors (KNN) classifier |
| **Evaluation** | Confusion Matrix, F1 Score, Classification Report |

---

##  The IPO Framework

```
INPUT   →   Load Iris Dataset + Feature Scaling
PROCESS →   Train-Test Split → KNN Algorithm
OUTPUT  →   Confusion Matrix + F1 Score
```

---

##  About the Dataset

The **Iris Dataset** is one of the most well-known datasets in machine learning.

- **150 samples** — 50 per class (perfectly balanced)
- **3 classes:** Setosa, Versicolor, Virginica
- **4 features:** Sepal Length, Sepal Width, Petal Length, Petal Width

**Goal:** Predict the species of an iris flower based on its 4 measurements.

---

##  Tech Stack

- **Python 3**
- **NumPy** — Numerical computing
- **Pandas** — Data manipulation
- **Matplotlib / Seaborn** — Visualization
- **Scikit-learn** — ML algorithms and utilities
- **Google Colab** — Development environment

---

##  How to Run

### Option 1: Open in Google Colab (Recommended)
Click the badge below or upload `Data_Classification.ipynb` directly to [colab.research.google.com](https://colab.research.google.com).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mwangi-kennedy/knn-iris-classifier/blob/main/Data_Classification.ipynb)

### Option 2: Run Locally
```bash
git clone https://github.com/mwangi-kennedy/knn-iris-classifier.git
cd knn-iris-classifier
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook Data_Classification.ipynb
```

---

##  Key Concepts Explained

**Why Feature Scaling?**  
KNN uses distance to compare data points. Without scaling, features with larger ranges dominate the calculation — scaling puts everything on equal footing.

**Why the Elbow Method?**  
A low K overfits (too sensitive to noise), a high K underfits (too generic). The elbow method tests K from 1–20 and picks the sweet spot where error stops dropping significantly.

**The Golden Rule of Scaling:**  
> Fit the scaler *only* on training data. Transform both train and test. Fitting on test data causes data leakage.

---

##  Repository Structure

```
knn-iris-classifier/
│
└── Data_Classification.ipynb   # Main project notebook
```


##  License

This project is part of the DecodeLabs Industrial Training Kit and is intended for educational purposes.
