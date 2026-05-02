# Healthcare Cost Analytics with Multivariate Methods

## Overview

This project applies multivariate statistical methods to annual medical insurance cost analysis. It studies demographic, clinical, lifestyle, policy and cost-related variables using dimensionality reduction, categorical data analysis, clustering and supervised classification techniques.

## Dataset/Source

The analysis is based on the Kaggle Medical Insurance Cost Prediction dataset:

https://www.kaggle.com/datasets/mohankrishnathalla/medical-insurance-cost-prediction

The raw dataset is not included in this standalone repository.

## Methodology

- Exploratory data analysis and preprocessing.
- PCA to synthesize economic, contractual and clinical information.
- PCA combined with regression modeling.
- MCA to explore categorical associations.
- Clustering on MCA coordinates.
- LDA classification into low, medium and high annual cost groups.

## Main Outputs

- Analysis notebooks in `notebooks/`.
- Final coursework report in `report/`.
- Multivariate interpretation and modeling workflow.

## Tools

Python, pandas, NumPy, scikit-learn, prince, Matplotlib, Seaborn, SciPy and statsmodels.

## Repository Structure

```text
.
|-- data/
|   `-- README.md
|-- notebooks/
|   |-- mca_analysis.ipynb
|   |-- mca_clustering.ipynb
|   `-- pca_regression_lda.ipynb
|-- report/
|   `-- healthcare_cost_multivariate_analysis.pdf
|-- results/
|-- .gitignore
|-- README.md
`-- requirements.txt
```

## Data Availability Note

The raw Kaggle dataset is intentionally excluded. Download it from Kaggle and place it locally in `data/` to reproduce the notebooks.

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in `notebooks/` after placing the dataset locally.

