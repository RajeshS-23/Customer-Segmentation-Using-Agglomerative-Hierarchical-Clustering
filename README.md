# Customer Segmentation Using Agglomerative Hierarchical Clustering

This project applies Agglomerative (Hierarchical) Clustering to segment mall
customers based on their annual income and spending score. The aim is to
group customers with similar purchasing behavior and visualize the
clustering results.

---

## Project Description

The mall customer dataset is analyzed using basic exploratory steps and
unsupervised learning techniques. Categorical data is encoded, and
Agglomerative Clustering is applied to identify meaningful customer segments.
A dendrogram is used to understand the hierarchical structure of the data,
followed by a scatter plot to visualize the final clusters.

---

## Dataset Information

- Dataset: Mall Customers Dataset
- Features used for clustering:
  - Annual Income (k$)
  - Spending Score (1–100)
- Additional feature:
  - Gender (encoded as numerical values)

---

## Tools and Libraries Used

- Python
- NumPy
- Pandas
- Scikit-learn
- SciPy
- Matplotlib

---

## Workflow

1. Load and inspect the dataset
2. Perform basic data analysis and checks
3. Encode categorical feature (Gender)
4. Select relevant features for clustering
5. Apply Agglomerative Clustering
6. Generate dendrogram for cluster analysis
7. Visualize customer clusters using scatter plot

---

## Clustering Model

- Algorithm: Agglomerative Clustering
- Linkage method: Complete
- Distance metric: Euclidean
- Number of clusters: 5
- Learning type: Unsupervised

---

## Visualization

- Dendrogram to show hierarchical cluster formation
- Scatter plot of Annual Income vs Spending Score with cluster labels

---

## How to Run the Project

1. Clone or download the repository
2. Install required libraries
   ```bash
   pip install pandas numpy scikit-learn scipy matplotlib
