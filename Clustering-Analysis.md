# Clustering Analysis

This page provides a detailed overview of the clustering analysis performed in the Customer Journey Analyst project. Clustering is an unsupervised learning technique used to group similar data points together, helping to identify patterns and segments within the customer data.

## Overview

Clustering analysis allows us to identify distinct groups of customers based on their behavior and characteristics. By understanding these clusters, we can tailor marketing strategies and improve customer retention efforts.

## Clustering Methodology

### 1. Data Preparation for Clustering
- **Purpose:** Prepare the dataset specifically for clustering analysis.
- **Tasks:**
  - **Feature Scaling:** Ensuring all features contribute equally to the distance calculation.
  - **Feature Selection:** Selecting relevant features that are likely to distinguish between clusters.
- **Scripts Used:** `scaler.py`, `feature_selector.py`
- **Key Functions:**
  - `scale_features()`: Applies Min-Max scaling or standardization to ensure all features are on the same scale.
  - `select_features()`: Chooses features based on their relevance to clustering.

### 2. Choosing the Clustering Algorithm
- **Purpose:** Select the appropriate clustering algorithm based on the dataset and project goals.
- **Algorithms Considered:**
  - **K-Means Clustering:** Partitions the data into K clusters by minimizing the variance within each cluster.
  - **Hierarchical Clustering:** Builds a tree of clusters by either a bottom-up (agglomerative) or top-down (divisive) approach.
  - **DBSCAN (Density-Based Spatial Clustering of Applications with Noise):** Identifies clusters based on the density of data points.
- **Chosen Algorithm:** K-Means Clustering
- **Reasoning:** K-Means was chosen due to its simplicity, scalability, and effectiveness in identifying spherical clusters.

### 3. Determining the Optimal Number of Clusters
- **Purpose:** Identify the optimal number of clusters (K) for K-Means clustering.
- **Techniques Used:**
  - **Elbow Method:** Plots the explained variance as a function of the number of clusters and selects the elbow point where the explained variance diminishes.
  - **Silhouette Analysis:** Measures how similar an object is to its own cluster compared to other clusters. Higher silhouette scores indicate better-defined clusters.
- **Script Used:** `clustering_analysis.py`
- **Key Functions:**
  - `calculate_elbow()`: Implements the elbow method to plot variance against the number of clusters.
  - `silhouette_analysis()`: Computes the silhouette scores for different numbers of clusters.

### 4. Implementing K-Means Clustering
- **Purpose:** Perform K-Means clustering using the optimal number of clusters identified.
- **Steps:**
  - **Initialization:** Randomly initialize the centroids.
  - **Iteration:** Assign each data point to the nearest centroid and update the centroids iteratively.
  - **Convergence:** The algorithm stops when the centroids no longer change significantly.
- **Script Used:** `clustering_analysis.py`
- **Key Functions:**
  - `perform_kmeans()`: Runs the K-Means algorithm and assigns cluster labels to each data point.
  - `plot_clusters()`: Visualizes the clusters formed and the centroids.

### 5. Evaluating Clustering Results
- **Purpose:** Assess the quality and validity of the clusters formed.
- **Evaluation Metrics:**
  - **Within-Cluster Sum of Squares (WCSS):** Measures the compactness of the clusters.
  - **Between-Cluster Sum of Squares (BCSS):** Measures the separation between clusters.
  - **Silhouette Score:** Evaluates how similar points are within a cluster compared to other clusters.
- **Script Used:** `clustering_analysis.py`
- **Key Functions:**
  - `evaluate_clusters()`: Computes WCSS, BCSS, and silhouette scores for the clusters.
  - `plot_evaluation_metrics()`: Plots the evaluation metrics for visual inspection.

## Visualizing Clusters

### 1. 2D Visualization
- **Purpose:** Provide a 2D representation of the clusters for easy interpretation.
- **Techniques:**
  - **PCA (Principal Component Analysis):** Reduces the dimensionality of the data to two principal components for plotting.
  - **t-SNE (t-distributed Stochastic Neighbor Embedding):** Another dimensionality reduction technique that emphasizes preserving the local structure of the data.
- **Script Used:** `visualizations.py`
- **Key Functions:**
  - `plot_pca_clusters()`: Plots the clusters on the first two principal components.
  - `plot_tsne_clusters()`: Plots the clusters using t-SNE for better visual separation.

### 2. Cluster Profiling
- **Purpose:** Analyze and describe the characteristics of each cluster.
- **Tasks:**
  - **Centroid Analysis:** Examining the centroid of each cluster to understand the average behavior of customers within that cluster.
  - **Distribution Plots:** Visualizing the distribution of key features within each cluster.
- **Script Used:** `visualizations.py`
- **Key Functions:**
  - `plot_centroid_features()`: Plots the average feature values for each cluster centroid.
  - `plot_cluster_distributions()`: Shows the distribution of selected features across clusters.

## Summary

Clustering analysis in the Customer Journey Analyst project has provided valuable insights into the different segments of customers. By understanding these clusters, we can develop targeted strategies to improve customer retention and enhance the overall customer experience.

