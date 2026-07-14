# Aerial Image Urban Clustering Using Texture-Based Features

An unsupervised machine learning project for clustering aerial images of urban land cover using texture-based feature extraction and classical clustering algorithms.

---

## Overview

This project investigates the effectiveness of texture-based image descriptors for clustering aerial images without labeled data. Local Binary Patterns (LBP) are used to extract texture features, while Gaussian Mixture Models (GMM) and KMeans are evaluated for unsupervised clustering.

The study demonstrates that texture features provide better clustering performance than combining texture and color features without dimensionality reduction.

---

## Objectives

- Perform unsupervised clustering of aerial images.
- Extract texture information using Local Binary Patterns (LBP).
- Compare Gaussian Mixture Models (GMM) and KMeans.
- Evaluate the impact of feature fusion.
- Analyze clustering quality using standard unsupervised metrics.

---

## Dataset

**Urban Land Cover Aerial Image Dataset**

- 7 land-cover classes
- Over 17,000 aerial images
- Balanced subset of 2,100 images used
- 300 images per class

Classes:

- Building
- Construction Site
- Cropland
- Railway & Road
- Structure
- Vegetation
- Water

> The dataset is not included in this repository due to licensing restrictions.

---

## Methodology

### Image Preprocessing

- Resize images to 128 × 128
- Bilateral filtering
- RGB to Grayscale conversion

### Feature Extraction

- Local Binary Patterns (LBP)
- Radius = 3
- 24 sampling points
- 26-bin normalized histogram

### Clustering Models

- Gaussian Mixture Model (GMM)
- KMeans

### Evaluation Metrics

- Silhouette Score
- Davies–Bouldin Index

---

## Experimental Results

### Baseline (LBP + GMM)

| Metric | Score |
|---------|------:|
| Silhouette Score | **0.2328** |
| Davies–Bouldin Index | **1.2871** |

### Feature Fusion

Adding RGB color histogram features reduced clustering quality because of increased feature dimensionality and noisy color information.

---

## Key Findings

- LBP texture features outperformed texture + color fusion.
- Gaussian Mixture Models achieved the best clustering performance.
- Texture is more informative than color for this dataset.
- More features do not necessarily improve unsupervised learning.

---

## Technologies

- Python
- OpenCV
- NumPy
- scikit-image
- Scikit-learn
- Matplotlib
- Google Colab
- Jupyter Notebook

---

## Repository Structure

```
Aerial-Image-Urban-Clustering/
│
├── Aerial_Image_Urban_Land_Cover_Segmentation_and_Clustering.ipynb
├── README.md
├── requirements.txt
└── images/
```

---

## Future Work

- Apply PCA for dimensionality reduction.
- Extract deep learning features using CNNs.
- Evaluate larger aerial image datasets.
- Explore semi-supervised learning methods.

---

## Author

**Abdullah AlSulami**

Master's Graduate in Data Science

Python • Computer Vision • Machine Learning • Image Processing • Remote Sensing
