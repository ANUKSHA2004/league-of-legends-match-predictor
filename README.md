# 🎮 League of Legends Match Predictor

## 📌 Project Overview

A machine learning project developed using PyTorch to predict League of Legends match outcomes (Win or Loss) based on in-game performance statistics.

This project demonstrates an end-to-end machine learning workflow, including data preprocessing, logistic regression, model training, performance evaluation, hyperparameter tuning, and feature importance analysis.

## 🛠️ Technologies Used

- Python
- PyTorch
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## 🚀 Project Workflow

1. Dataset Loading and Preprocessing
2. Logistic Regression Model Implementation
3. Model Training
4. Optimization and Performance Evaluation
5. Confusion Matrix Visualization
6. Model Saving and Loading
7. Hyperparameter Tuning
8. Feature Importance Analysis

## 📊 Model Architecture

The project implements a binary classification model using PyTorch.

- Input: Player performance statistics
- Model: Logistic Regression
- Activation Function: Sigmoid
- Optimizer: Stochastic Gradient Descent (SGD)
- Output: Win or Loss prediction

## 🎯 Model Performance

The model was evaluated using test accuracy and a confusion matrix.

### Hyperparameter Tuning Results

| Learning Rate | Test Accuracy |
|---|---|
| 0.01 | 50.00% |
| 0.05 | 49.00% |
| 0.1 | 49.50% |

**Best Learning Rate:** 0.01

The observed accuracy indicates that further feature engineering and model experimentation are needed to improve predictive performance.

## 📈 Feature Importance

The three most influential features identified by the trained model are:

| Feature | Importance |
|---|---:|
| Gold Earned | 0.169048 |
| Kills | 0.126360 |
| Wards Placed | 0.101743 |

## 💻 Installation

Install the required Python libraries:

```bash
pip install torch pandas numpy scikit-learn matplotlib jupyter
```

Open the project notebook using Jupyter Notebook and execute the cells sequentially.

## 🔮 Future Enhancements

- Implement advanced neural network architectures.
- Improve feature engineering and model accuracy.
- Experiment with additional optimization algorithms.
- Develop an interactive Streamlit prediction dashboard.
- Deploy the trained model through a REST API.

## 🎓 Academic Background

This project was completed as part of the IBM Introduction to Neural Networks and PyTorch course on Coursera.

## 👩‍💻 Author

**Anuksha K**

- B.Tech – Artificial Intelligence and Data Science
- M.Tech – Data Science
- Interests: Generative AI, Agentic AI, Machine Learning and LLM Engineering

---

⭐ Continuous learning, experimentation, and innovation in Artificial Intelligence.
