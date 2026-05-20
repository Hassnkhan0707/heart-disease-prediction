# Heart Disease Prediction System

## Project Overview
This project predicts whether a patient has heart disease based on 13 medical parameters using Machine Learning.

## Dataset
- Source: Cleveland Heart Disease Dataset (UCI)
- Records: 303 patients
- Features: 13 medical parameters
- Target: 0 = No Disease, 1 = Disease

## Features
- age: Age in years
- sex: Gender (0=female, 1=male)
- cp: Chest pain type
- trestbps: Resting blood pressure
- chol: Cholesterol
- fbs: Fasting blood sugar
- restecg: Resting ECG
- thalach: Maximum heart rate
- exang: Exercise induced angina
- oldpeak: ST depression
- slope: Slope of ST segment
- ca: Number of major vessels
- thal: Thalassemia

## Model Performance
- Algorithm: Random Forest Classifier
- Accuracy: 85%
- Best Features: Chest pain type, Maximum heart rate, ST depression

## Installation

```bash
git clone https://github.com/Hassnkhan0707/heart-disease-prediction.git
cd heart-disease-prediction
pip install -r requirements.txt