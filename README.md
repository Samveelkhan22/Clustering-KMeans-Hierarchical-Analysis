# 🔍 Clustering Analysis: K‑Means vs. Hierarchical Clustering

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![NumPy](https://img.shields.io/badge/NumPy-1.21+-green.svg)
![Pandas](https://img.shields.io/badge/Pandas-1.3+-orange.svg)
![Scikit‑learn](https://img.shields.io/badge/Scikit--learn-1.0+-red.svg)

This project explores and compares two fundamental unsupervised learning algorithms – **K‑Means** and **Hierarchical Clustering** – on two synthetic datasets. The analysis includes implementation from scratch for K‑Means (with random and K‑Means++ initialization) and dendrogram visualization for hierarchical clustering.

## 📁 Datasets

- `dataset1.csv` – 2‑dimensional data (can be visualized directly)
- `dataset2.csv` – higher‑dimensional data (used for clustering evaluation)

The datasets are loaded as NumPy arrays and used for all clustering experiments.

## 🧠 Methods Implemented

### K‑Means Clustering
- **Initialization strategies**:
  - Random initialization
  - K‑Means++ initialization
- **Core functions**:
  - `initialize_centroids()`
  - `assign_clusters()`
  - `update_centroids()`
  - `k_means()`
- **Evaluation metric** – inertia (sum of squared distances to nearest centroid)
- **Experiment** – run for `k = 2` to `9` and plot cost vs. number of clusters

### Hierarchical Clustering
- **Linkage methods**:
  - Single linkage
  - Average linkage
- **Distance metric** – Euclidean
- **Visualization** – Dendrograms (truncated to show first 20 leaves)

## 📊 Outputs

The notebook automatically generates and saves the following plots:

| Plot | Filename |
|------|----------|
| K‑Means cost vs. k (Dataset 1) | `kmeans_cost_Dataset 1.png` |
| K‑Means cost vs. k (Dataset 2) | `kmeans_cost_Dataset 2.png` |
| Hierarchical dendrogram (single linkage, Dataset 1) | `hierarchical_single_Dataset 1.png` |
| Hierarchical dendrogram (average linkage, Dataset 1) | `hierarchical_average_Dataset 1.png` |
| Hierarchical dendrogram (single linkage, Dataset 2) | `hierarchical_single_Dataset 2.png` |
| Hierarchical dendrogram (average linkage, Dataset 2) | `hierarchical_average_Dataset 2.png` |
| Cluster visualization (Dataset 1, k=4) | `cluster_visualization_Dataset 1.png` |

## 🧪 Results Summary
- K‑Means – the cost curves show an expected elbow shape. K‑Means++ initialization leads to lower or equal cost compared to random initialization, confirming its advantage.
- Hierarchical Clustering – dendrograms reveal natural grouping structures. The choice of linkage method (single vs. average) affects cluster formation, as visible in the tree structures.
- Dataset 1 is 2D, allowing a direct scatter plot of the final clusters (k=4) overlaid with centroids.

## 📌 Key Takeaways
- Implementing K‑Means from scratch helps understand centroid initialization and convergence.
- K‑Means++ provides a more stable and lower‑cost solution.
- Hierarchical clustering offers a tree‑based view of data relationships without pre‑specifying the number of clusters.
- Visual diagnostics (cost plot, dendrogram) are essential for selecting clustering parameters.

🛠️ Technologies Used
- Python 3.8+
- NumPy, Pandas
- Matplotlib, Seaborn
- SciPy (hierarchical clustering)
- Scikit‑learn (for pairwise distances)

## 📄 License
This project is licensed under the MIT License see the LICENSE file for details.
