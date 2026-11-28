# Breast Tumor Classification Using Machine Learning

Classifies breast tumors as benign or malignant using the Wisconsin
Diagnostic Breast Cancer dataset (569 samples, 30 features).

## Models compared
- Logistic Regression (selected)
- PCA + Logistic Regression
- Linear Discriminant Analysis (LDA)

## Method
Stratified 80/20 split, StandardScaler inside pipelines, 5-fold stratified
cross-validation, evaluation with accuracy, precision, recall, F1 and
confusion matrices (malignant = positive class).

## Results (114 test samples)
| Model | Accuracy | Malignant recall |
|---|---|---|
| Logistic Regression | 98.25% | 97.62% |
| PCA + Logistic Regression | 97.37% | 97.62% |
| LDA | 95.61% | 90.48% |

## Files
- Breast_Tumor_Classification.ipynb: full code
- breast_cancer_wdbc.csv: dataset
- best_model.joblib: saved model
- model_results.csv: comparison results

Educational project, not a medical diagnostic tool.
