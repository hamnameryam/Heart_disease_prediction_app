# 🫀 HeartWise: Heart Disease Risk Prediction

A machine learning web app that estimates heart disease risk from 11 clinical inputs.

**🔗 Live demo:** https://heart-disease-prediction-app-omega.vercel.app
**⚙️ API docs:** https://heartdiseaseprediction-two.vercel.app/docs

## Features

- Three-step guided assessment form
- Risk prediction with a probability score
- English, Roman Urdu and Urdu support
- Printable reports
- Last five results saved in your browser
- REST API that works without a running notebook

## How It Works

`Web app (Vercel)` → `FastAPI (Vercel)` → `scikit-learn model` → `Result`

## Model

- **Dataset:** [Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction) by fedesoriano (918 records)
- **Training:** Google Colab
- **Preprocessing:** duplicate check, invalid zeros treated as missing, median and most-frequent imputation, scaling, one-hot encoding
- **Split:** 80/20 stratified train/test
- **Models compared:** Logistic Regression, Random Forest, Gradient Boosting (best chosen by 5-fold cross-validated ROC-AUC)

## Tech Stack

Python, pandas, scikit-learn, FastAPI, Google Colab, Google AI Studio, Vite, Vercel

## API Usage

`POST https://heartdiseaseprediction-two.vercel.app/predict`

```json
{
  "Age": 54,
  "Sex": "M",
  "ChestPainType": "ASY",
  "RestingBP": 140,
  "Cholesterol": 239,
  "FastingBS": 0,
  "RestingECG": "Normal",
  "MaxHR": 160,
  "ExerciseAngina": "N",
  "Oldpeak": 1.2,
  "ST_Slope": "Flat"
}
```

Response:

```json
{ "prediction": 1, "probability": 0.7 }
```

| Field | Allowed values |
|---|---|
| Sex | `M`, `F` |
| ChestPainType | `TA`, `ATA`, `NAP`, `ASY` |
| FastingBS | `0`, `1` |
| RestingECG | `Normal`, `ST`, `LVH` |
| ExerciseAngina | `Y`, `N` |
| ST_Slope | `Up`, `Flat`, `Down` |

`RestingBP` and `Cholesterol` can be `null` if unknown.

## Run the Web App Locally

```bash
git clone https://github.com/hamnameryam/Heart_disease_prediction_app.git
cd Heart_disease_prediction_app
npm install
npm run dev
```

## Acknowledgements

Built as part of the **PSEB x atomcamp Bootcamp**. Thanks to my trainer, **Imran Kazmi**.

## Disclaimer

This is an educational demo, **not a medical diagnosis**. Consult a qualified healthcare professional about your health.
