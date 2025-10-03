
# **Credit Card Fraud Detection using Machine Learning**

This project focuses on detecting fraudulent credit card transactions using a highly imbalanced dataset. It leverages various machine learning algorithms and advanced data balancing techniques to build an effective and reliable fraud detection model.

## **Objective**

The primary goal of this project is to build and evaluate several machine learning models to accurately identify fraudulent credit card transactions. A key challenge is the highly imbalanced nature of the dataset, where fraudulent transactions are extremely rare. Therefore, the project places a strong emphasis on evaluation metrics like **Recall** to ensure that the model can effectively identify the minority (fraud) class.

## **Dataset**

The dataset contains credit card transactions made over a period of two days. It is highly imbalanced, with fraudulent transactions accounting for a very small fraction of all transactions. Due to confidentiality, the original features have been transformed via **Principal Component Analysis (PCA)**. The only features that have not been transformed are 'Time' and 'Amount'. The 'Class' column serves as the target variable, where `1` indicates a fraudulent transaction and `0` indicates a legitimate one.

## **Methodology**

The project is structured around the following key steps:

1.  **Exploratory Data Analysis (EDA)**: The dataset is analyzed to understand the distribution of the 'Amount' and 'Time' features, as well as the severe class imbalance.
2.  **Data Preprocessing**:
    * The 'Amount' and 'Time' features are scaled using `StandardScaler` to normalize their range and prevent them from dominating the model training process.
3.  **Handling Class Imbalance**:
    * The **Synthetic Minority Over-sampling Technique (SMOTE)** is applied to the training data. SMOTE creates synthetic samples of the minority class (fraudulent transactions) to balance the dataset, allowing the models to learn the characteristics of fraud more effectively.
4.  **Model Building and Training**:
    * The dataset is split into training and testing sets.
    * Six different machine learning models are trained on the balanced training data.
5.  **Model Evaluation**:
    * Each model's performance is evaluated on the unseen test data.
    * The evaluation is based on a confusion matrix and key metrics like Accuracy, Precision, Recall, and ROC AUC Score.

## **Models Used**

The following models were implemented and compared:

* **Logistic Regression**
* **Decision Tree**
* **Random Forest**
* **AdaBoost**
* **XGBoost**
* **Neural Network**

## **Results**

The performance of each model on the test data is summarized below. The results highlight the trade-offs between different metrics, with a focus on **Recall** for the fraud class.

| Model | Accuracy | Recall (Fraud) | Precision (Fraud) | ROC AUC Score |
| :--- | :--- | :--- | :--- | :--- |
| **Logistic Regression** | **98%** | **91%** | **6%** | **94%** |
| Decision Tree | 99% | 70% | 77% | 85% |
| Random Forest | 99% | 77% | 95% | 88% |
| AdaBoost | 99% | 86% | 18% | 93% |
| XGBoost | 99% | 87% | 27% | 93% |
| Neural Network | 99% | 86% | 25% | 93% |

## **Conclusion**

While most models achieved a high accuracy of 99%, this metric is misleading due to the class imbalance. The most critical metric for fraud detection is **Recall**, as the primary goal is to identify as many fraudulent transactions as possible.

Based on the results, **Logistic Regression** is the best-performing model for this task. It achieves the highest **Recall of 91%**, meaning it successfully identified 91% of all fraudulent transactions in the test set. Although its precision is low, in fraud detection, a higher number of false positives is often an acceptable trade-off for minimizing the number of missed fraudulent transactions.