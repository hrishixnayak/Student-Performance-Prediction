🎓 Student Performance Prediction (Machine Learning)
📌 Project Overview

This project predicts whether a student will pass or fail based on academic, personal, and social factors using Machine Learning.

The goal of this project is to practice a complete ML pipeline, including data preprocessing, feature encoding, model training, evaluation, and prediction on new unseen data.

🧠 Problem Statement

Educational institutions often want to identify students who may need early academic support.
Using historical student data, we build a model that predicts Pass (1) or Fail (0) based on various factors such as study time, previous grades, health, and lifestyle habits.

📂 Dataset

Dataset: Student Performance Dataset (UCI Repository)

Records: ~395 students

Target variable created:

pass = 1 if G3 >= 10

pass = 0 if G3 < 10

Key Features

Academic: G1, G2, studytime, failures

Personal: age, health

Social & Lifestyle: freetime, goout, Dalc, Walc

Family background: Medu, Fedu, famrel

⚙️ Tech Stack

Python

Pandas – data handling

Scikit-learn – model training & evaluation

🛠️ Approach

Loaded and explored the dataset

Created a binary target variable (pass) from final grade (G3)

Prevented data leakage by removing G3 from features

Encoded categorical variables using one-hot encoding

Split data into training and testing sets

Trained a Logistic Regression model

Evaluated performance using accuracy and classification metrics

Tested the model on new unseen student data

📊 Model Used

Logistic Regression

Reason:

Simple

Interpretable

Effective for binary classification

📈 Results

Model Accuracy: ~75–85%

Successfully predicts pass/fail outcomes on unseen data

Feature weights provide insight into important factors affecting performance

🧪 Example Prediction
Input: New student data
Output: PASS
Confidence: 78%

🚀 How to Run
pip install pandas scikit-learn


Run the notebook or Python script step by step to:

Train the model

Evaluate accuracy

Predict on new data

📌 Learning Outcomes

End-to-end ML workflow

Handling categorical variables

Avoiding data leakage

Model evaluation

Real-world inference on new data

🏁 Project Status

✅ Completed
📅 Part of 30 Days, 30 Machine Learning Projects – Day 20
