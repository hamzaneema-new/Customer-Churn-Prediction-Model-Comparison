🏦 Customer Churn Prediction: Logistic Regression vs Random Forest vs Artificial Neural Network
📌 Project Overview

Customer churn prediction is a critical business problem in the banking industry. Identifying customers who are likely to leave enables organizations to take proactive retention measures and reduce revenue loss.

This project explores and compares three predictive modeling approaches:

Logistic Regression
Random Forest Classifier
Artificial Neural Network (ANN)

The objective is to determine which model performs best for predicting customer churn while understanding the strengths and limitations of traditional machine learning and deep learning techniques.

🎯 Business Problem

Customer attrition directly impacts profitability and customer lifetime value.

The goal of this project is to build predictive models that can accurately identify customers at risk of churning based on demographic, financial, and account-related information.

📊 Dataset Information

Dataset: Bank Customer Churn Dataset

Total Records: 10,000

Target Variable: churn

Value	Description
0	Customer Stayed
1	Customer Churned
Class Distribution
Stayed Customers: 7,963
Churned Customers: 2,037

The dataset exhibits moderate class imbalance, making churn prediction more challenging.

🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Scikit-Learn
TensorFlow
Keras
🔄 Data Preprocessing

The following preprocessing steps were performed:

Removed customer identifier column
Label encoded Gender feature
Applied One-Hot Encoding on Country feature
Performed Train-Test Split
Standardized numerical features using StandardScaler
🤖 Models Implemented
1️⃣ Logistic Regression

A linear classification model used as the baseline benchmark.

Advantages

Simple and interpretable
Fast training
Good baseline for binary classification
2️⃣ Random Forest

An ensemble learning algorithm based on multiple decision trees.

Advantages

Handles non-linear relationships
Robust against overfitting
Strong performance on structured/tabular data
3️⃣ Artificial Neural Network (ANN)

Deep learning model built using TensorFlow and Keras.

Architecture

Input Layer (11 Features)
        ↓
Dense Layer (16 Neurons, ReLU)
        ↓
Dense Layer (8 Neurons, ReLU)
        ↓
Output Layer (1 Neuron, Sigmoid)

Training Configuration

Optimizer: Adam
Loss Function: Binary Crossentropy
Epochs: 50
Batch Size: 32
Validation Split: 20%
📈 Model Performance Comparison
Model	Accuracy	Precision	Recall	F1 Score
Logistic Regression	81.1%	0.55	0.20	0.29
ANN	85.0%	0.68	0.47	0.55
Random Forest	86.7%	0.76	0.46	0.58

Metrics shown for the churned customer class (Class = 1).

🏆 Model Ranking
Rank	Model
🥇	Random Forest
🥈	Artificial Neural Network
🥉	Logistic Regression
🔍 Key Findings
Logistic Regression
Served as a strong baseline model.
Lowest predictive performance among all models.
Struggled to identify churned customers effectively.
Indicates that customer churn patterns are not purely linear.
Artificial Neural Network
Achieved strong predictive performance.
Demonstrated good generalization with minimal overfitting.
Successfully captured complex customer behavior patterns.
Random Forest
Delivered the highest overall accuracy.
Achieved the best precision and F1-score.
Most effective model for this structured customer dataset.
📉 ANN Training Analysis

Final ANN Metrics:

Metric	Value
Training Accuracy	86.98%
Validation Accuracy	85.25%
Training Loss	0.3163
Validation Loss	0.3542
Observation

The small gap between training and validation accuracy indicates:

✅ Good Generalization

✅ No Significant Overfitting

✅ Stable Learning Process

🔮 Prediction on New Customer Data

The trained ANN model was tested on unseen customer records.

Example Prediction:

Churn Probability: 4.20%
Prediction: Customer is likely to stay

This demonstrates the model's ability to make predictions on new customer data after training.

💡 Recommendations

Future improvements may include:

Applying SMOTE to address class imbalance
Using class weighting techniques
Hyperparameter optimization
Adding dropout layers to ANN
Performing feature engineering
Evaluating Gradient Boosting and XGBoost models
📚 Key Learnings

Through this project, I gained practical experience in:

Data preprocessing and feature engineering
Classification model development
Logistic Regression implementation
Random Forest implementation
Artificial Neural Networks (ANN)
Model evaluation and comparison
Precision, Recall, and F1-score analysis
Customer churn prediction
🎯 Conclusion

This project compared traditional machine learning and deep learning approaches for customer churn prediction.

Among the evaluated models, Random Forest achieved the best overall performance, making it the most suitable model for this structured banking dataset. While the ANN delivered competitive results and provided valuable exposure to deep learning techniques, the findings reinforce an important machine learning principle:

For structured tabular datasets, ensemble tree-based methods often outperform deep learning models while requiring less computational complexity.

This study highlights the importance of model comparison and selecting algorithms based on empirical performance rather than complexity alone.

👤 Author

Neema Hamza

Data Analytics | Machine Learning | Deep Learning

📧 Connect with me on LinkedIn and GitHub to explore more machine learning projects.
