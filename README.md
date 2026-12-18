# Diabetes Prediction

Jupyter notebook comparing classifiers to predict diabetes from Kaggle patient measurements.

**Status:** Notebook analysis | **Stack:** Python, Pandas, scikit learn

[What It Does](#what-it-does) · [Project Structure](#project-structure) · [Results In The Notebook](#results-in-the-notebook) · [How To Run](#how-to-run) · [Notes And Limits](#notes-and-limits)

## What It Does

This notebook works through a Kaggle diabetes dataset of 2000 patient records and compares classifiers that predict the diabetes outcome from eight measurements. The measurements are pregnancies, glucose, blood pressure, skin thickness, insulin, BMI, diabetes pedigree function, and age.

* **Exploration**: Distributions and the outcome balance are plotted, and zero values in five measurement columns are treated as missing for inspection
* **Model comparison**: Logistic regression, a decision tree, a random forest, and a support vector machine are tuned with grid search
* **Final model**: A random forest is trained on an 80 percent split and checked with a confusion matrix and classification report

## Project Structure

* **`Diabetes_ prediction.ipynb`**: The full analysis notebook with recorded outputs
* **`kaggle_diabetes.csv`**: The patient measurement dataset used by the notebook
* **`README.md`**: This file

## Results In The Notebook

The table below copies the grid search scores recorded in the notebook output. The random forest also records a test accuracy of 96.25 percent on 400 held out records in the same output.

| Model | Best score |
| --- | --- |
| Logistic regression | 0.763 |
| Decision tree | 0.899 |
| Random forest | 0.952 |
| Support vector machine | 0.869 |

## How To Run

Install the libraries the notebook imports.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Then open the notebook in Jupyter. The loading cell points at a local Downloads folder, so update that path to the `kaggle_diabetes.csv` file in this repository before running the cells.

## Notes And Limits

* **Recorded output only**: The scores above are copied from the notebook as saved and were not reproduced for this revision
* **Method caveats**: Grid search runs on the full dataset, the scaler is refit on the test split, and the cleaned copy of the data is explored but not used for training, so the scores read as optimistic
* **Research only**: This is a learning exercise and not a medical diagnostic tool

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
