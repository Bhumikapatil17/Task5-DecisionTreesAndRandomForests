🧠 Task 5: Decision Trees & Random Forests

Machine Learning Mini-Project | AIML | Engineering

This task focuses on understanding and implementing tree-based machine learning models:

Decision Trees

Random Forests

You will train models, analyze their performance, visualize decision trees, study overfitting, and evaluate using cross-validation.

🔧 Objective

Learn classification using Decision Trees & Random Forests

Visualize decision trees

Understand overfitting & tune hyperparameters (max_depth)

Interpret feature importance

Compare model accuracies

Use cross-validation for reliable evaluation

📦 Tools & Libraries

Python

Scikit-learn

Pandas

Matplotlib

Graphviz (for advanced tree visualization)

Install requirements:

pip install scikit-learn matplotlib pandas graphviz

📘 Dataset

Any classification dataset can be used (e.g., Heart Disease dataset).
The provided code uses the Breast Cancer dataset from Scikit-learn to avoid file errors.

🚀 Steps Performed
1. Load Dataset

Load built-in Breast Cancer dataset and store features & labels using pandas.

2. Train-Test Split

Divide dataset into 80% training & 20% testing.

3. Train a Decision Tree

Fit classifier

Predict on test data

Evaluate accuracy

4. Visualize the Tree

Plot the structure using plot_tree() from sklearn.

5. Control Overfitting

Train a new tree with:

max_depth = 4


Compare accuracy with the full-depth tree.

6. Train a Random Forest

Fit ensemble of decision trees

Predict & evaluate accuracy

Extract feature importances

7. Cross-Validation

Use 5-fold cross-validation for reliable performance metrics.

📊 Results You Can Expect

Decision Tree accuracy

Decision Tree (max_depth=4) accuracy

Random Forest accuracy

Top 10 most important features

Cross-validation score (mean & fold-wise)

📝 Files Included

task5_decision_trees_random_forest.py (main code)

README.md (this file)

Outputs & visualizations (tree plots)

🌱 Conclusion

This task helps you understand:

How tree-based models make decisions

Why Random Forest reduces overfitting

How feature importance explains model behavior

How cross-validation improves evaluation reliability
