# Medical Insurance Cost Predictor

Predict annual medical insurance charges from demographic and lifestyle inputs using a lightweight, interpretable machine learning workflow built in Python and scikit-learn.

## Elevator Pitch

This project turns raw insurance data into a practical cost-estimation workflow. It uses preprocessing, one-hot encoding, regression modeling, and simple inference to estimate annual charges from age, BMI, children, smoking status, gender, and region.

## Problem Statement

Healthcare pricing is often difficult to estimate from first principles, especially for individuals comparing plans or for teams building a basic underwriting benchmark. The goal of this project is to predict annual insurance charges from structured tabular data in a way that is fast, explainable, and easy to demo in a notebook environment.

## Solution

The notebook builds a full tabular ML pipeline:

1. Load and inspect the insurance dataset.
2. Preprocess categorical variables with one-hot encoding.
3. Train a baseline linear regression model.
4. Evaluate prediction quality with MAE and R2.
5. Improve the fit with polynomial features to capture non-linear relationships.
6. Run single-record inference through a simple quote function for interactive use.

## Key Features

- End-to-end regression workflow from raw CSV to inference.
- Clear preprocessing pipeline with one-hot encoding for categorical features.
- Baseline and improved model comparison for honest evaluation.
- Polynomial feature expansion to capture non-linear cost drivers.
- Interactive quote function for quick manual inference.
- Visualization of actual vs. predicted charges for model sanity checks.

## Tech Stack

- Python
- pandas
- scikit-learn
- matplotlib
- Jupyter Notebook
- CSV-based tabular dataset: insurance.csv

## Architecture / Workflow

```text
insurance.csv
  -> load and inspect
  -> one-hot encode categorical columns
  -> split into train/test sets
  -> train linear regression baseline
  -> evaluate with MAE and R2
  -> expand with polynomial features
  -> retrain improved model
  -> infer a quote for one person at a time
```

## Setup

### Prerequisites

- Python 3.10+ recommended
- pip
- Jupyter Notebook or VS Code with notebook support

### Install Dependencies

```bash
pip install -r requirements.txt
```

## Quick Start

1. Open the repository in VS Code.
2. Install the dependencies.
3. Open [nb.ipynb](nb.ipynb).
4. Run the notebook cells from top to bottom.
5. Review the MAE and R2 outputs, then try the quote function cell.

## Usage

### 1) Explore the data

Run the early notebook cells to inspect dataset shape, summary statistics, and category distributions.

### 2) Train the model

Execute the preprocessing and training cells to fit the baseline linear regression model and then the improved polynomial regression model.

### 3) Evaluate the output

Use the scatter plot and error metrics to compare actual vs. predicted insurance charges.

### 4) Generate a quote

Call the notebook helper function `get_insurance_quote(...)` with:

- age
- BMI
- number of children
- gender flag
- smoker flag
- region

## Measurable Outcomes

- Baseline linear model: MAE around $4,187 and R2 around 0.75.
- Improved polynomial model: MAE $3,068.80 and R2 0.8219.
- Inference is lightweight and suitable for quick notebook-based demos.

## Resume-Ready Bullets

- Built an end-to-end regression pipeline to predict annual medical insurance charges from structured customer inputs using Python, pandas, and scikit-learn.
- Improved model performance by applying one-hot encoding and degree-2 polynomial features, reducing MAE from about $4.2K to $3.1K and raising R2 to 0.8219.
- Delivered a simple inference workflow with a quote function and visualization to support explainable, recruiter-friendly model demos.

## Future Improvements

- Package the trained model and preprocessing steps for reproducible inference.
- Add a small UI layer with Streamlit or Flask for a polished quote generator.
- Try regularized regression variants such as Ridge and Lasso.
- Add cross-validation and a consistent train/test evaluation report.
- Add automated tests for preprocessing and inference helpers.

## Repository Notes

- The project intentionally stays lightweight and notebook-first.
- No deep learning stack is required for this version; the focus is on tabular preprocessing and regression inference.
