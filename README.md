# Student Similarity Analysis Using Linear Algebra

## 📖 Overview

This project explores how machine learning systems compare data points using **only linear algebra**, without relying on any machine learning libraries.

Using a real-world student performance dataset, I implemented:

- Vector representations of students  
- Matrix-based datasets  
- L1 and L2 norms  
- Euclidean and Manhattan distances  
- Similarity ranking  
- Simple outlier detection  

The goal was to understand **how ML models think under the hood**, before training any model.



## 🧠 Core Idea

Each student is treated as a **vector** of numeric features such as:

- age  
- study time  
- health  
- absences  
- grades  

All students together form a **matrix**.

Similarity between students is measured using distance metrics:

- **Euclidean Distance (L2)**
- **Manhattan Distance (L1)**

Smaller distance means more similar behavior or performance.



## 📂 Dataset

**Source:**  
UCI Machine Learning Repository / Kaggle  

- Student Performance Dataset  
- Original paper: Cortez & Silva (2008)

**Dataset link:**  
https://archive.ics.uci.edu/ml/datasets/Student+Performance  

**Files used:**
- `Maths.csv`
- `Portuguese.csv`

**Structure:**
- Rows represent students  
- Columns represent features  
- `G1`, `G2`, `G3` represent grades  

Only numeric columns were used for vector and matrix operations.



## 🛠️ What I Implemented (From Scratch)

- Conversion of tabular data to matrices  
- Vector normalization using L2 norm  
- Euclidean distance computation  
- Manhattan distance computation  
- Similarity ranking for a reference student  
- Comparison of L1 vs L2 behavior  
- Visualization of distance differences  
- Detection of outlier students based on average distance  

No `sklearn`. No black boxes.



## 📊 Key Observations

- Euclidean distance captures overall profile similarity  
- Manhattan distance highlights feature-wise differences  
- High-dimensional data behaves differently under L1 and L2 norms  
- Some students consistently appear far from others, indicating outliers  



## 🚀 Why This Matters

This logic is the foundation of:

- k-Nearest Neighbors (kNN)  
- k-means clustering  
- Recommendation systems  
- Embedding similarity  
- Anomaly detection  

Understanding this makes ML models far less mysterious.



## 📚 References

Cortez, P., & Silva, A. (2008). Using Data Mining to Predict Secondary School Student Performance

UCI Machine Learning Repository
