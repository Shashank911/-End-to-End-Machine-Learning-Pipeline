# End-to-End Machine Learning Pipeline
📌 Overview
This project demonstrates how to build a complete end-to-end machine learning pipeline using Scikit-learn.

The pipeline integrates:

Data preprocessing

Feature scaling

Model training

Evaluation

Model saving

All steps are combined into a single reusable workflow using Pipeline and ColumnTransformer.

🎯 Objective
The objective of this task is to:

Build a production-ready ML pipeline

Prevent data leakage

Automate preprocessing

Evaluate classification performance

Save the trained pipeline for future use

📊 Dataset Information
Dataset: Breast Cancer Dataset

Problem Type: Binary Classification

Target Variable:

1 → Malignant

0 → Benign

Features: Numerical tumor measurements

The dataset contains only numerical features, making it suitable for scaling and classification.

🛠 Tools & Libraries Used
Python

Pandas

NumPy

Scikit-learn

Joblib

⚙️ Workflow Steps
Loaded the Breast Cancer dataset

Separated features and target

Identified numerical columns

Applied feature scaling using StandardScaler

Created ColumnTransformer for preprocessing

Built a Pipeline combining:

Preprocessing step

Logistic Regression classifier

Split data into training (80%) and testing (20%)

Trained the pipeline

Evaluated performance using:

Accuracy

Precision

Recall

F1 Score

Saved the full pipeline as ml_pipeline_model.pkl

🧠 Why Use a Pipeline?
Using a Pipeline ensures:

Preprocessing and model training happen together

No data leakage occurs

Cleaner and more maintainable code

Easier deployment in real-world applications

📈 Evaluation Metrics
Metric	Description
Accuracy	Overall correct predictions
Precision	Correct positive predictions
Recall	Correct detection of actual positives
F1 Score	Balance between precision and recall

These metrics help measure model performance and reliability.

💾 Model Saving
The entire pipeline was saved using:

python
Copy code
joblib.dump(pipeline, "ml_pipeline_model.pkl")
This allows the model to be reused later without retraining.

To load the saved model:

python
Copy code
pipeline = joblib.load("ml_pipeline_model.pkl")
📁 Repository Structure
vbnet
Copy code
Task-15-End-to-End-ML-Pipeline/
│
├── Task_15_End_to_End_ML_Pipeline.ipynb
├── ml_pipeline_model.pkl
└── README.md
🚀 Key Concepts Demonstrated
End-to-end ML workflow

ColumnTransformer usage

Scikit-learn Pipeline

Model evaluation

Data leakage prevention

Model persistence

✅ Conclusion
An end-to-end machine learning pipeline was successfully implemented.

The pipeline integrates preprocessing and classification into a single automated workflow, making the model ready for real-world deployment.

