# Problem Statement
You are a junior data analyst at a retail company. Your manager hands you a dataset of past customer orders and asks you to build a model that predicts whether a customer will make a repeat purchase within 30 days.
# Task 1
Identify which column in the dataset is the label, and which column, if included as a feature, would introduce data leakage. For each, write one sentence justifying your choice.
## Label Column
repeat_purchase_flag
Justification:
The repeat_purchase_flag column indicates whether a customer made a repeat purchase within 30 days, which is the outcome the model is intended to predict.
## Column Introducing Data Leakage
discount_used_on_repeat_order
Justification:
The discount_used_on_repeat_order column contains information that becomes available only after the repeat purchase occurs, so including it as a feature would introduce future information and cause data leakage.
# Task 2
Your manager skips straight to training a gradient boosting model. Suggest two steps from the complete ML workflow that should have been completed first, and briefly explain why each step matters before jumping to a complex model.
## Step 1: Data Exploration and Preprocessing
Explanation:
Before training a complex model, the dataset should be explored and cleaned by checking for missing values, understanding feature distributions, and removing unnecessary columns. Proper preprocessing ensures reliable and high-quality input data for the model.
## Step 2: Build a Baseline Model
Explanation:
A simple baseline model such as Logistic Regression should be trained first to establish a performance benchmark. This helps determine whether a complex model like Gradient Boosting actually provides meaningful improvement.
