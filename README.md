# Heart Disease SVM Tutorial

This repository contains a machine learning tutorial comparing **Linear**, **Polynomial**, and **RBF** Support Vector Machine kernels on the **UCI Heart Disease** dataset.

## Repository contents

- `heart_disease_svm_tutorial.ipynb` — Google Colab / Jupyter notebook containing the full workflow
- `heart_disease_uci.csv` — dataset used in the tutorial
- `tutorial_report.docx` — formatted tutorial report
- `figures/` — exported figures used in the analysis
- `requirements.txt` — Python packages needed to run the notebook
- `LICENSE` — licence for reuse

## Topic focus

The tutorial investigates how kernel choice affects SVM performance for binary heart disease classification.

## How to run in Google Colab

1. Upload the notebook `heart_disease_svm_tutorial.ipynb` to Google Colab.
2. Upload `heart_disease_uci.csv` into the Colab runtime.
3. Make sure the dataset path in the notebook is:

```python
file_path = "/content/heart_disease_uci.csv"
```

4. Run all cells from top to bottom.

## Outputs produced

The notebook generates:

- target class distribution
- age distribution by target class
- maximum heart rate distribution by target class
- correlation heatmap
- confusion matrices for all SVM kernels
- ROC curves
- model comparison chart
- CSV results table

## Main evaluation metrics

The notebook reports:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC AUC
- Cross-validation mean accuracy
- Cross-validation standard deviation

## GitHub upload steps

1. Create a new repository on GitHub.
2. Upload all files from this folder.
3. Commit the files with a message such as `Initial upload of SVM heart disease tutorial`.
4. Copy the repository URL and place it in your report and submission files.

## Suggested citation

Use the UCI Heart Disease dataset and the cited academic sources listed in the report.
