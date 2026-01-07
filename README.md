# Comparison of Logistic Regression, Support Vector Machine, and XGBoost Models in Classifying Student Depression
## Background
Mental health issues among students are a growing global concern. Untreated mental disorders can lead to long-term physical and psychological consequences, making early detection crucial. Machine learning offers effective tools for identifying individuals who may be at risk. **This project applies several machine learning methods to classify depression using secondary data sourced from [Kaggle](https://www.kaggle.com/datasets/hopesb/student-depression-dataset)**.

## Objective
To compare the performance of Logistic Regression, Support Vector Machine (SVM), and XGBoost in detecting depression among students and determine the most reliable model for real-world implementation.

## Methods
- Dataset: Student depression dataset from Kaggle
- Models Used:
  - Logistic Regression
  - Support Vector Machine (SVM)
  - XGBoost
- Evaluation Metrics: Accuracy, Recall, F1-score, Cross-Validation, Learning Curves
- Focus: Identifying a model that balances accuracy, stability, and generalization—especially with high recall to minimize false negatives.

## Key Results
**SVM Selected as Final Model**
Although its accuracy (84.499%) was slightly below XGBoost and Logistic Regression, SVM demonstrated the best performance consistency and generalization:
- Stable Training vs. Cross-Validation Accuracy:
    - Training: 84.66989%
    - CV: 84.66987%
    - Balanced F1-scores:
    - Negative class: 0.81
    - Positive class: 0.87
    - Weighted avg.: 0.85
- Highest Recall (90%), essential for identifying at-risk individuals and reducing false negatives.
- Learning Curve: Smooth convergence, minimal overfitting/underfitting.

## Conclusion
SVM offers the most optimal trade-off between accuracy, recall performance, and model stability. Its consistency and high recall make it well-suited for early detection of student depression, supporting timely and targeted mental health interventions.
