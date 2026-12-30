# Predictive Maintenance ML Foundations

A hands-on machine learning project using the AI4I 2020 dataset. The current phase builds and evaluates linear regression models to predict **Process Temperature**. The project is organized as a sequence of Jupyter notebooks, with the next phase planned for machine-failure classification.

> **Project status:** Regression foundations and model comparison are implemented. Machine-failure classification is planned work and is not yet part of the current results.

## Objectives

- Explore and understand the AI4I dataset.
- Implement Simple Linear Regression and Multiple Linear Regression.
- Study vectorization, gradient descent, and model evaluation.
- Compare regression models using RMSE and MAE.
- Build a documented foundation for later predictive-maintenance classification experiments.

## Dataset

The dataset file used by this project is expected at:

```text
data/ai4i2020.csv
```

For the current regression experiments, the target variable is **Process Temperature**. Simple Linear Regression uses one input feature, while Multiple Linear Regression uses four input features.

The current regression experiment is distinct from machine-failure classification. The presence of machine-failure information in the dataset does not mean that a failure-classification model has already been developed in this project.

## Project Structure

```text
predictive-maintenance-ml-foundations/
├── data/
│   └── ai4i2020.csv
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_simple_linear_regression.ipynb
│   ├── 03_gradient_descent.ipynb
│   ├── 04_multiple_linear_regression.ipynb
│   └── 05_model_comparison.ipynb
├── reports/
│   └── figures/
│       └── model_comparison.png
├── .gitignore
├── requirements.txt
└── README.md
```

## Methods and Evaluation

The notebooks cover:

1. Dataset understanding and exploratory analysis.
2. Simple Linear Regression.
3. Gradient Descent.
4. Multiple Linear Regression.
5. Model comparison and result interpretation.

The regression models are evaluated using:

- **RMSE (Root Mean Squared Error):** lower values indicate smaller squared-error-based prediction error.
- **MAE (Mean Absolute Error):** lower values indicate smaller average absolute prediction error.

## Current Test-Set Results

| Model | RMSE | MAE |
|---|---:|---:|
| Simple Linear Regression | 0.717677 | 0.587558 |
| Multiple Linear Regression | 0.717718 | 0.587951 |

In this experiment, Simple Linear Regression produced slightly lower RMSE and MAE values. The differences are very small: approximately **0.0056%** for RMSE and **0.0668%** for MAE, calculated relative to the Simple Linear Regression scores.

These results do not establish that a one-feature model is generally better. They describe this particular experiment and test split only. Further experiments are needed to assess feature contribution, model stability across different splits, and possible nonlinear relationships.

## Visualization

The model comparison chart is saved at:

```text
reports/figures/model_comparison.png
![Model Comparison](reports/figures/model_comparison.png)
```

## Setup

Create and activate a virtual environment (Windows PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Launch Jupyter:

```powershell
jupyter notebook
```

Open the notebooks in the order listed in the **Project Structure** section. Make sure the dataset is available at `data/ai4i2020.csv` before running the data-loading cells.

## Next Steps

- Complete the documentation and reproducibility checks for the regression notebooks.
- Verify that all notebooks run from top to bottom in a fresh environment.
- Begin machine-failure classification using an appropriate failure target.
- Evaluate classification models with a confusion matrix, precision, recall, F1-score, and ROC-AUC where appropriate.
- Explore tree-based models and neural networks as later experiments.

## Notes

- The `.venv/` directory should not be committed to Git.
- Do not commit credentials, local environment files, or temporary notebook checkpoints.
- Before redistributing the dataset in a public repository, check its source and applicable terms. If necessary, provide instructions for obtaining it instead of committing the CSV.

## Dataset Attribution

Dataset: AI4I 2020 Predictive Maintenance Dataset
Note: This is a synthetic dataset designed to reflect real-world predictive maintenance data.
Source: UCI Machine Learning Repository

DOI: https://doi.org/10.24432/C5HS5C

License: CC BY 4.0


