# MLOPS-Hypertuning_using_MLFlow

This repository demonstrates how to perform **hyperparameter tuning**
using **GridSearchCV** and track all runs using **MLflow**, including
parent and child runs.

------------------------------------------------------------------------

## Project Structure

    .
    ├── sourcefiles/
    │   └── hypertune_mlflow.py
    └── README.md

------------------------------------------------------------------------

## hypertune_mlflow.py (Hyperparameter Tuning with MLflow)

This script performs:

### Dataset Preparation

-   Uses the **Breast Cancer** dataset.
-   Splits into train/test sets (80/20).

### Model & Parameter Grid

-   Uses `RandomForestClassifier`.
-   Parameter grid includes:
    -   `n_estimators`: \[10, 50, 100\]
    -   `max_depth`: \[None, 10, 20, 30\]

### Hyperparameter Tuning

-   Applies `GridSearchCV` with:
    -   5-fold cross-validation\
    -   Parallel processing\
    -   Verbose output

### MLflow Tracking

The script logs:

#### **Parent Run**

-   Best parameters\
-   Best score\
-   Training & testing datasets\
-   Final best model\
-   Source code\
-   Custom tags

#### **Child Runs (Nested Runs)**

Each parameter combination is logged as a child run: - Parameters used\
- Accuracy score

This makes comparison easy inside the MLflow UI.

------------------------------------------------------------------------

## How to Run

### 1. Start MLflow UI

``` bash
mlflow ui
```

Runs at:

    http://127.0.0.1:5000

### 2. Run the script

``` bash
python sourcefiles/hypertune_mlflow.py
```

### 3. View results in MLflow UI

You can explore:

-   Each GridSearch combination\
-   Nested runs\
-   Best model\
-   Logged datasets\
-   Metrics & parameters\
-   Complete experiment lineage

------------------------------------------------------------------------

## Purpose

This repository helps demonstrate:

-   How to perform **hyperparameter tuning** with GridSearchCV\
-   How to use **MLflow nested runs** for detailed experiment tracking\
-   How to log datasets, source code, metrics, and models for
    reproducible ML workflows

