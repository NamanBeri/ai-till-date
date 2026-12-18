---
created: 2026-12-18
tags:
  - machine-learning
  - data-preprocessing
---
What is a feature? 
A feature is simply a measurable quantity or a characteristic of data. For example, height, age, income, and skin color are all features of a person. 

What is feature selection?
Feature selection is the process of determining which **features are most important and useful**, and removing the remaining features. 

Why do we need feature selection? 
1. It improves model performance 
2. reduces overfitting
3. decreases training time
4. reduces complexity
5. enhances interpretability. 



4 Major Types
## Filter Methods

Filter out the best features according to statistical techniques, without training a machine learning model.

### Variance Threshold
### Correlation

### Chi-Square test
### ANOVA test
### Mutual Information
### Information Gain
### Spearman Correlation 
## Wrapper Methods

Take multiple different subsets of data and train different models and find which subset performs best.

### Forward selection
### Backward elimination

### Recursive feature elimination
### Recursive feature elimination with cross validation

### Exhaustive Feature Selection


## Embedded Methods

Instead of removing some feature - we combine some features to reduce no. of features without removing the information they are providing to model.

### L1 Regression - Lasso
### L2 Regression - Ridge

### Elastic Net
### Feature Selection using models (Decision Tree, Random Forest, Gradient Boost, XGBoost)
## Hybrid Methods

### Filter + Wrapper
### Filter + Embedded