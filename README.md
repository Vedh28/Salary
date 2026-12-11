# Salary Prediction Dashboard

A Flask dashboard that demonstrates salary prediction for six job roles using education, age, and years of experience. It compares regression models and shows evaluation metrics and prediction charts.

## How it works

The app generates a reproducible synthetic dataset when it starts and trains a Random Forest regressor. It also compares Linear Regression and Decision Tree models. The checked-in `salary_dataset.csv` is included as a separate sample file; the current app builds its training data in code.

This is a learning/demo project, not a source of real compensation estimates.

## Run locally

```bash
python -m venv .venv
# Activate the virtual environment, then:
pip install -r requirements.txt
python app.py
```

Open the local address printed by Flask. The dashboard is served at `/`; predictions are submitted to `/predict`.

## Stack

Python, Flask, pandas, NumPy, and scikit-learn.
