# Customer-Churn-Prediction-Deep-Learning
Customer Churn Prediction using Deep Learning (Artificial Neural Network) with TensorFlow and Keras. Predicts customer churn using banking customer data.

## Project Overview

This project focuses on predicting customer churn using Deep Learning techniques. Customer churn refers to customers leaving a company's services or discontinuing their relationship with the company.

In this project, an Artificial Neural Network (ANN) is developed using TensorFlow and Keras to predict whether a bank customer is likely to leave the bank based on customer-related information.

## Objectives

- Analyze customer banking data.
- Perform data preprocessing and feature preparation.
- Build an Artificial Neural Network using Deep Learning.
- Train and evaluate the model.
- Predict whether a customer will leave the bank or stay.
- Visualize training and validation performance.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow
- Keras
- Matplotlib
- Jupyter Notebook

## Dataset

The project uses the `Churn_Modelling.csv` dataset.

The dataset contains customer information such as:

- Credit Score
- Geography
- Gender
- Age
- Tenure
- Balance
- Number of Products
- Credit Card Status
- Active Membership
- Estimated Salary

**Target Variable:** `Exited`

- 0 = Customer stays with the bank.
- 1 = Customer leaves the bank.

## Deep Learning Model

An Artificial Neural Network (ANN) is implemented using TensorFlow/Keras.

### Model Architecture

| Layer | Neurons | Activation |
|---|---:|---|
| Input Layer | 11 | - |
| Hidden Layer 1 | 11 | ReLU |
| Hidden Layer 2 | 11 | ReLU |
| Output Layer | 1 | Sigmoid |

### Model Configuration

- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Evaluation Metric: Accuracy
- Epochs: 100
- Validation Split: 20%

## Model Performance

The model achieved the following test accuracy in the recorded experiment:

**Test Accuracy: 86.15%**

Training and validation loss and accuracy graphs are used to visualize model performance.

## Project Structure

```text
Customer-Churn-Prediction-Deep-Learning/
│
├── Churn_Modelling.csv
├── Customer_Churn_Prediction.ipynb
├── README.md
└── requirements.txt
```

## Installation and Execution

1. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Customer-Churn-Prediction-Deep-Learning.git
```

2. Navigate to the project folder:

```bash
cd Customer-Churn-Prediction-Deep-Learning
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Customer_Churn_Prediction.ipynb` and run the cells.

## Results

The trained ANN model predicts customer churn based on customer information. The model achieved approximately 86.15% test accuracy in the recorded experiment.

## Conclusion

This project demonstrates how Deep Learning and Artificial Neural Networks can be applied to customer churn prediction. It helps understand customer behavior and shows how machine learning techniques can support customer retention strategies.

## Author

Your Name

GitHub: https://github.com/YOUR-USERNAME

