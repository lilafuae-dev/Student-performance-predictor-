Predicting Student Academic Performance Using Behavioral Indicators
A Machine Learning Approach Using Linear Regression
Abstract

This project investigates the relationship between student behavioral patterns and academic performance using a supervised machine learning approach. A Linear Regression model is developed to predict student grades based on three key lifestyle factors: study duration, sleep quality (hours), and phone usage. The objective is to demonstrate how simple behavioral data can be leveraged to build predictive models with educational relevance.

Problem Statement

Academic performance is influenced by multiple behavioral and environmental factors. However, quantifying these relationships is often non-trivial. This project aims to model and predict student performance using measurable daily habits, providing a data-driven perspective on academic success.

Dataset Description

A structured synthetic dataset was constructed to simulate student behavioral patterns. It contains the following variables:

Hours Studied (continuous numerical feature)
Sleep Duration (hours per night)
Phone Usage Time (hours per day)
Academic Grade (target variable)

The dataset is used to model relationships between lifestyle choices and academic outcomes.

Methodology
1. Data Preparation
Constructed dataset using pandas
Organized features and target variable
2. Feature Selection

Input variables:

Study hours
Sleep hours
Phone usage

Target variable:

Final grade
3. Model Development
Algorithm: Linear Regression
Library: scikit-learn
Train-test split applied for evaluation
4. Training Process

The model was trained to learn a linear relationship between behavioral features and academic performance.

Model Architecture

A multivariate linear regression model of the form:

Grade = f(Study Hours, Sleep Hours, Phone Usage)

The model estimates linear weights for each behavioral factor.

Experimental Results

The trained model was used to generate predictions under different behavioral scenarios:

Increased study time → higher predicted performance
Increased phone usage → lower predicted performance
Balanced sleep patterns → improved predicted outcomes
Sample Predictions
Predicted grade: 89.07
High phone usage scenario: 85.61
Low phone usage scenario: 89.93
Key Findings
Study time is positively correlated with academic performance
Phone usage demonstrates a negative relationship with grades
Sleep acts as a stabilizing factor in prediction outcomes
Even simple linear models can capture meaningful behavioral trends
Technologies Used
Python
Pandas
NumPy
Scikit-learn
Limitations
Dataset is synthetic and not derived from real-world observations
Linear model assumes linear relationships between variables
Limited feature space restricts model generalization
Future Work
Incorporate real-world educational datasets
Extend to nonlinear models (Random Forest, Gradient Boosting)
Perform feature importance analysis
Add visualization of correlations and residuals
Deploy as an interactive web application (Streamlit or Flask)
Conclusion

This project demonstrates that even simple behavioral indicators can be effectively modeled to estimate academic performance using machine learning. While the current implementation is limited in complexity, it provides a foundation for more advanced predictive educational analytics.

Author

A student exploring the intersection of Artificial Intelligence, data science, and educational analytics, with interest in predictive modeling and real-world AI applications.
