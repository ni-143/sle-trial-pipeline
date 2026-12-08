# Clinical Trial Intelligence Pipeline

ML-driven three-model pipeline for SLE drug trial decision support.

## Models
- **Model 1** — Trial Success Prediction (Gradient Boosting, AUC-ROC: 0.837)
- **Model 2** — Patient Eligibility Classification (Logistic Regression, Recall: 0.90)
- **Model 3** — Side Effect Risk Prediction (RF+XGB+GBM Ensemble, Macro F1: 0.787)

## Datasets
- ClinicalTrials.gov registry (1,396 SLE trials)
- Synthea synthetic SLE patients (2,622 patients)
- FDA MedWatch FAERS 2025 Q1-Q4 (~12,000 SLE adverse event reports)

## Deployment
Live at: https://lighthearted-pixie-9f5470.netlify.app/

## Tech Stack
Python, Scikit-learn, XGBoost, Pandas, NumPy, SMOTE, FastAPI, Streamlit, Power BI, Netlify, AWS