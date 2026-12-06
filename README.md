# 🛍️ Mall Customer Segmentation Using PCA

## 📌 Project Overview

This project focuses on Mall Customer Segmentation using Principal Component Analysis (PCA) and K-Means Clustering.

The main objective is to group mall customers based on their Annual Income and Spending Score.

PCA is used for dimensionality reduction, while K-Means Clustering is used to identify customer groups based on similar characteristics.

## 🎯 Project Objectives

- Understand Principal Component Analysis (PCA).
- Perform customer segmentation.
- Analyze customer annual income and spending score.
- Apply K-Means Clustering.
- Visualize customer clusters using a scatter plot.
- Understand Machine Learning pipelines.

## 🛠️ Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- PCA
- K-Means Clustering
- StandardScaler
- Pipeline

## 📂 Dataset Information

Dataset: Mall_Customers.csv

The project uses the following features:

| Feature | Description |
|---|---|
| Annual Income (k$) | Customer's annual income |
| Spending Score (1-100) | Customer spending score |
| Cluster | Assigned customer group |

## ⚙️ Project Workflow

1. Upload the Mall Customers dataset.
2. Import the required Python libraries.
3. Load the dataset using Pandas.
4. Select Annual Income and Spending Score features.
5. Apply StandardScaler for feature scaling.
6. Apply PCA with 2 components.
7. Apply K-Means Clustering with 5 clusters.
8. Create a Machine Learning Pipeline.
9. Assign cluster labels to customers.
10. Visualize the customer clusters using a scatter plot.

## 🤖 Machine Learning Algorithms

### 1. Principal Component Analysis (PCA)

PCA is a dimensionality reduction technique used to transform data into principal components.

In this project, PCA is configured with 2 components.

### 2. K-Means Clustering

K-Means is an unsupervised Machine Learning algorithm used to group similar customers into clusters.

In this project, the number of clusters is set to 5.

### 3. StandardScaler

StandardScaler is used to standardize the selected features before applying PCA and K-Means.

### 4. Pipeline

Scikit-learn Pipeline combines the preprocessing and clustering steps into a single workflow.

## 📊 Data Visualization

A scatter plot is created using:

- PC1 (Principal Component 1)
- PC2 (Principal Component 2)

Different colors represent different customer clusters.

<img width="565" height="455" alt="image" src="https://github.com/user-attachments/assets/43c542dd-c8cd-475d-90d8-88262ef2acfb" />


## 📚 What I Learned

- Data preprocessing using Pandas.
- Feature scaling using StandardScaler.
- Dimensionality reduction using PCA.
- Customer segmentation using K-Means.
- Creating Machine Learning pipelines.
- Data visualization using Matplotlib.
- Understanding unsupervised Machine Learning.

## 🚀 How to Run the Project

1. Clone the repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Install the required libraries:

   ```bash
   pip install pandas matplotlib scikit-learn jupyter
   ```

3. Download the Mall_Customers.csv dataset and keep it in the correct project location.

4. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open the project notebook and run all cells.

## 👩‍💻 Author

**Subasri**

https://github.com/subasrip0502-wq

Python | Machine Learning | Data Analytics
