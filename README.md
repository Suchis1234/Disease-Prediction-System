# Disease Prediction System

## Overview

This project predicts whether a patient is likely to have diabetes using Machine Learning techniques. A Flask web application allows users to enter patient information and receive predictions instantly.

## Features

- Predicts diabetes using patient medical data
- Interactive web interface built with Flask
- Trained using the Pima Indians Diabetes Dataset
- Compares multiple machine learning algorithms

## Machine Learning Algorithms Used

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest
- XGBoost

## Best Model

Support Vector Machine (SVM)

Accuracy: 76.62%

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Flask
- HTML
- CSS

## Dataset

Pima Indians Diabetes Dataset

## Project Structure

```
Disease-Prediction/
│
├── dataset/
├── models/
├── notebooks/
├── static/
├── templates/
├── app.py
├── requirements.txt
└── README.md
```

## How to Run

1. Install the required packages.
2. Run:

```
python app.py
```

3. Open:

```
http://127.0.0.1:5000
```

4. Enter patient details and click **Predict**.