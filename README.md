# Wine Dataset Classification and Pattern Analysis Using Support Vector Machine

## Project Overview
This project implements a **Support Vector Machine (SVM)** classifier to perform **classification and pattern analysis** on the **Wine Dataset** available in the `scikit-learn` library.

The Wine dataset contains chemical analysis results of wines derived from different cultivars grown in the same region. The objective of this project is to classify wine samples into different classes based on their chemical properties using SVM.

---

##  Objectives
- To understand supervised machine learning using SVM
- To classify wine samples using chemical composition data
- To analyze patterns in wine dataset features
- To evaluate model performance using standard classification metrics

---

##  Dataset Description
The **Wine Dataset** is a built-in dataset provided by `sklearn.datasets.load_wine`.

### Dataset Characteristics
- Source: `sklearn.datasets.load_wine`
- Type: Multiclass classification dataset
- Number of instances: 178
- Number of features: 13
- Number of target classes: 3

Each record represents a wine sample, and each feature represents a measured chemical property.

---

##  Column Names and Description

| Column Name | Description |
|------------|------------|
| `alcohol` | Alcohol content of the wine |
| `malic_acid` | Amount of malic acid present |
| `ash` | Ash content after combustion |
| `alcalinity_of_ash` | Alkalinity of ash |
| `magnesium` | Magnesium concentration |
| `total_phenols` | Total phenolic compounds |
| `flavanoids` | Flavanoid content |
| `nonflavanoid_phenols` | Non-flavanoid phenolic compounds |
| `proanthocyanins` | Proanthocyanin concentration |
| `color_intensity` | Intensity of wine color |
| `hue` | Hue value of the wine |
| `od280/od315_of_diluted_wines` | Optical density ratio (OD280/OD315) |
| `proline` | Proline amino acid concentration |
| `target` | Wine class label (0, 1, or 2) |

---

## Algorithm Used
### Support Vector Machine (SVM)
- Supervised learning algorithm
- Constructs optimal separating hyperplanes
- Effective for high-dimensional datasets
- Implemented using `sklearn.svm.SVC`

---

##  Tools & Technologies
- Python
- Jupyter Notebook
- NumPy
- Pandas
- Scikit-learn

---

## Installation
Install required libraries using:

```bash
pip install numpy pandas scikit-learn
