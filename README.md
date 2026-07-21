# Human Gene Disease Association Prediction using Machine Learning
## Overview
This project was completed as part of an MSc Bioinformatics coursework assignment. The objective was to develop a machine learning pipeline capable of predicting whether a set of human genes is functionally related by contributing to the same disease.

The project also includes a biological database analysis using UniProt and InterPro to summarize protein domain annotations.
## Objectives

### Machine Learning Challenge

Develop a binary classification model to predict whether a group of human genes is:
1 – Functionally related (associated with the same disease)
0 – Not functionally related

**The workflow includes:**
- Data preprocessing
- Feature selection
- Model training
- Hyperparameter tuning
- Model evaluation
- Prediction on an unseen test dataset

  ### Database Challenge
Using UniProt ID mapping and InterPro annotations, generate a summary of protein domain occurrences across a list of human proteins.

## Methods
Several machine learning models were explored and benchmarked, including:
- Logistic Regression
- Random Forest
- Gradient Boosting
Models were evaluated using standard classification metrics to identify the best-performing classifier for prediction on unseen data.
## Repository Contents
.
├── ml_pipeline.ipynb      # Machine learning workflow
├── ml_pipeline.pdf        # PDF export of the notebook
├── ml_results.csv         # Model predictions
├── db_results.csv         # InterPro protein counts
└── README.md

## Output Files
`ml_results.csv`

Contains predictions for the hidden test dataset.

| Column | Description |
|---------|-------------|
| ID | Sample identifier |
| PREDICTION | Binary prediction (1 = functionally related, 0 = unrelated) |

### `db_results.csv`

Contains the frequency of InterPro domain assignments.

| Column | Description |
|---------|-------------|
| INTERPRO | InterPro identifier |
| PROTEIN_COUNT | Number of proteins containing the InterPro assignment |

## Project Workflow

1. Load and preprocess the training data.
2. Train multiple machine learning classifiers.
3. Compare model performance using classification metrics.
4. Select the best-performing model.
5. Generate predictions for the hidden test dataset.
6. Perform UniProt ID mapping.
7. Summarize InterPro annotations into a CSV output.

## Skills Demonstrated

- Machine Learning
- Data Preprocessing
- Model Evaluation
- Binary Classification
- Bioinformatics
- Biological Database Analysis
- Python Programming
- Data Analysis

## Note

[This repository contains my original implementation completed for academic coursework. The datasets provided for assessment are not included in this repository]
