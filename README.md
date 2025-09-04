# Machine-Learning Regression Modeling for Gene Expression Predicting logFC or B
Regression model for predicting a binary class (significant vs not), and predict a continuous value either logFC (fold change in gene expression) or B (log-odds of differential expression). Multiple regression models to predict these values from gene expression statistics.

🔬 Regression Pipeline for Gene Expression (Predicting logFC or B)
1. Objective

Instead of classifying genes as significant vs. not significant, we treat this as a regression problem.

Target: a continuous value (logFC = log fold change in gene expression OR B = log-odds of differential expression).

Goal: build and compare multiple regression models to predict these values from gene expression statistics.

2. Data Preparation

Dataset columns:

logFC, AveExpr, t, P.Value, adj.P.Val, B, name

Drop non-numeric identifiers (name).

Choose one target (logFC or B).

Remaining columns serve as predictors (features).

3. Train-Test Split

Data is split into 80% training and 20% testing.

Training set is used for fitting and cross-validation.

Test set is used for evaluating generalization.

4. Models Used

    "Linear Regression"
    "Random Forest"
    "Decision Tree"
    "Gradient Boosting" 
    "Support Vector Regressor"
    "KNN Regressor"





<img width="534" height="393" alt="image" src="https://github.com/user-attachments/assets/74cb38ba-a8b3-449f-bf20-b069ea4783aa" />


<img width="826" height="470" alt="image" src="https://github.com/user-attachments/assets/c661e61e-0ecf-495d-b7b9-82704ddaf404" />



Follow like, share, and subscribe https://www.youtube.com/@Bioinformatics_Made_Easy
