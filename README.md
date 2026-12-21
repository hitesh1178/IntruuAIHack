# Food Delivery Time Prediction

**Applied machine learning · Regression · Streamlit**

[View developer profile](https://github.com/hitesh1178)

> An end-to-end regression project exploring how delivery partner, location and order attributes relate to delivery duration.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

## Project at a glance

| Input | Output |
| --- | --- |
| Partner, location and order attributes | Estimated delivery time in minutes |

**Workflow:** Dataset → preprocessing → exploratory analysis → regression training → evaluation → web app.

## Quick start

```bash
git clone https://github.com/hitesh1178/IntruuAIHack.git
cd IntruuAIHack
python -m venv .venv
```
Activate the virtual environment before installing dependencies.

ML-based solution for predicting food delivery times using regression models.

## Problem
Predict delivery time in minutes for food orders based on partner info, locations, and order details.

## Dataset Features
- Delivery Partner Age & Rating
- Restaurant Location (Lat/Long)
- Delivery Location (Lat/Long)
- Order Type, Vehicle Type
- Target: Delivery Time (minutes)

## Setup

Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Train models:
```bash
python run_complete_pipeline.py
```

Run web app:
```bash
streamlit run app.py
```

## Project Structure
```
├── Dataset.csv
├── src/
│   ├── preprocessing.py
│   ├── eda_analysis.py
│   ├── model_training.py
│   └── prediction.py
├── models/
├── visualizations/
├── app.py
└── requirements.txt
```

## Models Trained
- Linear Regression
- Ridge/Lasso
- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost

Best model selected based on RMSE/MAE metrics.

## Reproducibility and limitations

Model performance depends on the training data and evaluation procedure. Review the dataset and preprocessing before using predictions outside this project. No production accuracy or reliability guarantees are claimed.
