# MLDL Assignments (Assignment 1 and Assignment 2)

Python solutions for two Machine Learning / Deep Learning assignments (11 questions in total), written for **Google Colab**. The code is simple and well commented, and every question has observations and short viva questions with answers.

> **Name:** Rudransh Bhargava  
> **ERP No.:** 0241BTCS044  
> **Course:** Machine Learning and Deep Learning (MLDL)  
> **College:** Doon Business School

---

## 📂 Repository Structure

```
├── MLDL_Assignment_1.ipynb     # Assignment 1 (Q1 – Q5)
├── MLDL_Assignment_2.ipynb     # Assignment 2 (Q1 – Q6)
└── README.md
```

## 🚀 How to Run

1. Open [Google Colab](https://colab.research.google.com).
2. Choose **File → Open notebook → GitHub tab**, paste this repository's URL, and select a notebook.  
   (Or download the `.ipynb` file and use **File → Upload notebook**.)
3. Click **Runtime → Run all**.

**Open directly in Colab:**

| Notebook | Link |
|---|---|
| Assignment 1 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rudranshbhargava36-jpg/AI-ML-ASSIGNMENT/blob/main/MLDL_Assignment_1.ipynb) |
| Assignment 2 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rudranshbhargava36-jpg/AI-ML-ASSIGNMENT/blob/main/MLDL_Assignment_2.ipynb) |

> The Colab links work only if this repository is named exactly `AI-ML-ASSIGNMENT` and is **Public**.

---

## 📝 Assignment 1 – Exploratory Data Analysis and Machine Learning Fundamentals

| Q | Topic | Dataset | Key Concepts |
|:---:|---|---|---|
| 1 | EDA and Outlier Detection | California Housing | Histograms, box plots, IQR outlier rule, skewness |
| 2 | Correlation Analysis and Pairwise Visualization | California Housing | Correlation matrix, heatmap, pair plot |
| 3 | Dimensionality Reduction using PCA | Iris | Standardization, 4 → 2 features, explained variance ratio |
| 4 | Find-S Algorithm | EnjoySport (CSV file) | Most specific hypothesis, step-by-step updates |
| 5 | K-Nearest Neighbour | Random data (100 values) | KNN from scratch, K = 1, 2, 3, 4, 5, 20, 30 |

## 📝 Assignment 2 – Regression, Classification, Clustering and Neural Networks

| Q | Topic | Dataset | Key Concepts |
|:---:|---|---|---|
| 1 | Locally Weighted Regression | Synthetic noisy data | Non-parametric regression, effect of bandwidth (tau) |
| 2A | Linear Regression | Boston Housing | Train-test split, MAE, MSE, R² |
| 2B | Polynomial Regression | Auto MPG | Polynomial features, handling missing values |
| 3 | Decision Tree Classification | Breast Cancer | Tree visualization, confusion matrix, classification report |
| 4 | Naive Bayes Classification | Olivetti Faces | Gaussian Naive Bayes on face images |
| 5 | K-Means Clustering | Wisconsin Breast Cancer | Two clusters, centroids, PCA visualization, evaluation measures |
| 6 | Word Embeddings | Custom text corpus | Skip-gram neural network, cosine similarity, PCA visualization |

---

## 🛠️ Technologies Used

- **Language:** Python 3
- **Environment:** Google Colab
- **Data & Visualization:** NumPy, Pandas, Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Deep Learning:** TensorFlow / Keras (Word2Vec in Assignment 2, Q6)

## 📊 Datasets

All datasets load automatically, so you don't have to download anything:

- **California Housing**, **Iris**, **Breast Cancer**, **Olivetti Faces**: from `scikit-learn`
- **Boston Housing**: from OpenML (`fetch_openml`)
- **Auto MPG**: from `seaborn`
- **EnjoySport** (Find-S): created by the notebook as `training_data.csv`

## 🎯 Learning Outcomes

- Perform EDA, outlier detection and correlation analysis.
- Reduce dimensionality with PCA.
- Implement Find-S, KNN and Locally Weighted Regression from scratch.
- Build and evaluate regression, Decision Tree and Naive Bayes models.
- Cluster data with K-Means and compare clusters with real labels.
- Generate word embeddings with a neural network and find similar words using cosine similarity.

## 📝 Notes

- Results of random-based parts (KNN random data, Word2Vec) may vary slightly between runs.
- If the Boston Housing download fails, the notebook automatically falls back to California Housing and prints a message.

## 📜 License

This project is for educational purposes.

---

⭐ If you find this repository helpful, please give it a star!
