# Customer Churn Estimation

A machine learning project focused on estimating customer churn in the telecommunications industry using a Decision Tree classifier.

## Overview

Customer churn is a major challenge for businesses that provide subscription-based services. Identifying customers who are likely to leave can help companies improve customer retention and reduce revenue loss.

This project explores customer behavior, service usage, contract types, and billing information to classify customers based on their likelihood of churn.

## Dataset

The project uses the IBM Telco Customer Churn dataset.

- **Records:** 7,043 customers
- **Original features:** 20 input features
- **Target variable:** Churn
- **Problem type:** Binary Classification

Target classes:

- `0` — Customer stayed
- `1` — Customer churned

[View Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Project Workflow

1. Exploratory Data Analysis
2. Data Cleaning
3. Data Preprocessing
4. Categorical Feature Encoding
5. Train-Test Splitting
6. Decision Tree Classification
7. Overfitting Reduction
8. Model Evaluation
9. Decision Tree Visualization

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Machine Learning Model

The project uses a Decision Tree Classifier to identify patterns in customer behavior and classify customers into churned and retained groups.

The initial model demonstrated significant overfitting. Tree depth restriction was applied to improve generalization.

## Model Performance

| Metric | Initial Model | Depth-Limited Model |
|---|---:|---:|
| Maximum Depth | 42 | 5 |
| Training Accuracy | 99.86% | 80.10% |
| Testing Accuracy | 77.43% | 80.06% |
| Generalization Gap | 22.43 pp | 0.04 pp |

Restricting the maximum tree depth improved test accuracy by **2.63 percentage points** while significantly reducing overfitting.

These results represent the initial experiment and may change after further preprocessing improvements.

## Visualization

Decision Tree visualization provides an interpretable representation of the model's decision-making process.

It helps identify how customer contracts, service usage, monthly charges, and subscription duration contribute to churn classification.

## Key Learnings

Through this project, I gained practical experience in:

- Binary classification
- Categorical data encoding
- Scikit-learn pipelines
- Decision Tree algorithms
- Overfitting and model generalization
- Model performance evaluation
- Machine learning visualization

## Future Improvements

- Improve numerical feature preprocessing
- Hyperparameter optimization
- Cross-validation
- Feature importance analysis
- Precision, Recall and F1-score evaluation
- Comparison with ensemble learning models

## Conclusion

This project demonstrates how machine learning can be applied to a real-world business problem and highlights the importance of balancing model complexity with generalization performance.

---

Developed by **Islomjon Nurmuhammadov** as part of my Machine Learning and Artificial Intelligence learning journey.
