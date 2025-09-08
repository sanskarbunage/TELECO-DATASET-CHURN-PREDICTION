📞 Telecom Churn Prediction
👋 Introduction
This is a small project I worked on during my internship.
The goal was to predict customer churn — basically, whether a customer will leave the telecom company or not.
I didn’t just build a model, I also cleaned the data, encoded the categorical features, and evaluated the results properly.

📂 Dataset
The dataset had 2000+ customer records.
Each record had details like state, area code, service plans, call usage, etc.
The target column was Churn (Yes/No).

🛠️ What I Did
Cleaned and prepared the data.
Encoded categorical features:
Used Label Encoding for yes/no type columns like International Plan and Voice Mail Plan.
Used One-Hot Encoding for multi-category columns like State and Area Code.
Scaled the numerical columns.
Split the dataset into train and test sets.
Trained a Logistic Regression model.
Evaluated the model with accuracy, precision, recall, and F1-score.

📊 Results
Accuracy: ~77–78%
Precision: ~0.37
Recall: ~0.52
F1-Score: ~0.43
