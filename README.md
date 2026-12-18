# Customer Segmentation Using Machine Learning

An unsupervised learning project exploring customer segmentation using clustering algorithms. The aim is to identify groups of customers with similar characteristics or behaviours to support more targeted business analysis.

## Project Overview

This project compares three clustering approaches:

- **K-Means Clustering**
- **Hierarchical Clustering**
- **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**

The clustering quality was evaluated using the **silhouette score**.

## Project Workflow

1. Explore and understand the customer dataset.
2. Clean and prepare the data for clustering.
3. Select and scale relevant customer features as appropriate.
4. Apply K-Means, Hierarchical Clustering, and DBSCAN.
5. Evaluate and compare clusters using silhouette scores.
6. Interpret the patterns and visualise the resulting customer groups.

## Results

The approximate silhouette scores recorded during the project were:

| Algorithm | Silhouette Score (approx.) |
|---|---:|
| K-Means | 0.616 |
| Hierarchical Clustering | 0.607 |
| DBSCAN | 0.839 |

**Observation:** DBSCAN achieved the highest reported silhouette score in this comparison. Silhouette scores alone do not establish the best business segmentation: cluster sizes, noise points, parameter settings, and practical interpretability should also be evaluated.

## Tools and Technologies

- Python
- pandas and NumPy
- scikit-learn
- Data visualisation libraries used in the project

## How to Explore This Project

1. Open the notebook or Python script uploaded to this repository.
2. Review the data-preparation and clustering sections.
3. Examine the model comparisons and visualisations.
4. If you want to reproduce the analysis, obtain the dataset from its permitted source and update the data path in the code.

> **Repository note:** Add your actual notebook/script, dataset source, library requirements, and sample visualisations to complete this portfolio entry. The dataset and code have not been included in this README file.

## What I Learned

- How different clustering algorithms identify customer groups.
- How to compare clustering results using silhouette scores.
- Why cluster interpretation matters alongside numerical evaluation.


## Created by
**Bhoomika**  
Data Science & AI enthusiast with a postgraduate background in Zoology.
