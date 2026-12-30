# Titanic Survival Prediction

## Problem
What factors affected passenger survival on the Titanic?
We predict whether a passenger survived, using data of 891 passengers.

## Data preparation
We filled missing Age and Embarked values, replaced Cabin with HasCabin,
and split the data 80/20 (stratified). For the models, missing values
were filled using the training data only.

## Models
Logistic Regression and Decision Tree, compared with a baseline
and tracked in MLflow. Test set results:

| Model | Accuracy | Precision | Recall |
|---|---|---|---|
| Baseline | 61.5% | 0% | 0% |
| Logistic Regression | 80.4% | 78.3% | 68.1% |
| Decision Tree | 78.2% | 84.1% | 53.6% |

## Best model
Logistic Regression. It was chosen by the highest cross-validation
ROC AUC (0.860 vs 0.842). On the test set it also has higher accuracy
and recall, and it overfits less. The Decision Tree has higher
precision.

## Key findings
Females, first class passengers and children had better chances
of survival.
