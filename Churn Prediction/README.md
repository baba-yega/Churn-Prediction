# Customer Churn Prediction

A classification project using scikit-learn to predict whether a telecom customer will leave the service.

## What this project does

I loaded a dataset of 2,000 customers, explored it with some basic plots, and trained a Random Forest model to predict churn.

## Libraries used

- `pandas` — loading and exploring the data
- `matplotlib` — basic plots
- `scikit-learn` — train/test split, Random Forest, evaluation metrics

## Results

- **Model:** Random Forest (100 trees)
- **Accuracy:** ~87%
- Most important features: `tenure`, `monthly_charges`, `contract_type`

## Files

```
├── project1_churn_prediction.ipynb
├── churn_dataset.csv
└── README.md
```
