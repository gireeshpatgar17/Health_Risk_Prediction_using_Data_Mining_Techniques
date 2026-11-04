# Diabetes Risk Analysis with Data Mining

A notebook-based study of diabetes prediction, association patterns, and patient clustering.

## Overview

This project analyzes the Pima Indians Diabetes dataset using a sequence of data mining methods. The notebook preprocesses patient attributes, mines association rules, compares classification approaches, and explores clusters. It also demonstrates sample predictions with a trained decision tree.

## Key Features

- Exploratory analysis and preprocessing of diabetes health attributes
- Apriori association rule mining
- Decision Tree, Gaussian Naive Bayes, and k-Nearest Neighbors classification
- k-Means and hierarchical clustering with visual analysis
- Sample diabetes outcome predictions

## Tech Stack

Python, Jupyter Notebook / Google Colab, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, mlxtend, and SciPy.

## Workflow

```mermaid
flowchart TD
    A[Pima Indians Diabetes CSV] --> B[Explore and preprocess data]
    B --> C[Association rule mining with Apriori]
    B --> D[Train classification models]
    D --> E[Evaluate models and run sample predictions]
    B --> F[Cluster patient records]
    C --> G[Analyze results]
    E --> G
    F --> G
```

## Project Structure

```text
.
├── Health_Risk_Prediction_DM_Project.ipynb
└── README.md
```

## Installation and Execution

1. Install Python 3 and Jupyter, then install the notebook dependencies:

   ```bash
   python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn mlxtend scipy
   ```

2. Place the Pima Indians Diabetes dataset as `diabetes.csv` in the notebook's working directory. The notebook reads this file and writes `preprocessed_diabetes.csv`.

3. Start Jupyter and open the notebook:

   ```bash
   jupyter notebook Health_Risk_Prediction_DM_Project.ipynb
   ```

   The notebook can also be opened in Google Colab using the badge at its top.

## Author

**Gireesh Sadanand Patgar** · [GitHub](https://github.com/gireeshpatgar17)

> This is an educational data mining project, not a medical diagnostic tool.
