# ML Model Versioning and Evaluation

## Project Overview

This project demonstrates machine learning model versioning using
two Decision Tree classifiers trained on the Iris dataset.

The objective is to train, save, and evaluate different versions
of a machine learning model.

## Dataset

- Dataset: Iris
- Total samples: 150
- Features: 4
- Target classes: 3
- Training data: 80%
- Testing data: 20%

## Model Versions

### Model V1
- Algorithm: Decision Tree Classifier
- max_depth: 2
- Saved as: model_v1.pkl

### Model V2
- Algorithm: Decision Tree Classifier
- max_depth: 5
- Saved as: model_v2.pkl

## Technologies Used

- Python
- Scikit-learn
- Pandas
- Joblib
- Jupyter Notebook
- VS Code

## Model Evaluation

Both models were evaluated using the same test dataset.

Both versions achieved the same test accuracy.

## Conclusion

Increasing the maximum depth of a Decision Tree does not
always improve prediction accuracy.

Model versioning allows different model configurations to
be saved, compared, and reused.

## Project Files

- model_versioning.ipynb
- model_v1.pkl
- model_v2.pkl
- README.md