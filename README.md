# Student-Placement-Predictor-Simple-Linear-Regression-
This repository contains a Python-based machine learning project that predicts the salary package offered to students based on their CGPA using Simple Linear Regression.

##Project Overview
The goal of this project is to demonstrate the fundamental concepts of supervised learning.
By analyzing historical placement data, the model learns the relationship between academic performance (CGPA) and the resulting career outcome (Package in LPA).

##Repository Contents

    Linear_regression_cgpa.ipynb: The main Jupyter Notebook containing:
        Data exploration and cleaning.
        Data visualization using Matplotlib.
        Model training using Scikit-Learn.
        Model evaluation and coefficient extraction (y=mx+b).
    placement.csv: The dataset consisting of 200 student records with cgpa and package columns.
    requirements.txt: List of Python libraries required to run the code.

##Tech Stack

    Language: Python 3.x
    Libraries: * Pandas (Data manipulation)
        NumPy (Numerical operations)
        Matplotlib (Data visualization)
        Scikit-Learn (Machine Learning)

##Technical Summary

The model follows the linear equation: y=mx+b

Based on the training performed in the notebook, the derived coefficients are:
    Slope (m): 0.5579
    Intercept (b): −0.8961

Mathematical Formula: Package (LPA)=(0.5579×CGPA)−0.8961

Interpretation:

    For every 1 unit increase in CGPA, the predicted salary package increases by approximately 0.55 LPA.
    A student with a 9.0 CGPA is predicted to receive a package of approximately 4.12 LPA.

##Model Performance
The notebook includes a visualization of the Best Fit Line, showing how the model minimizes the residual sum of squares to provide the most accurate predictions possible for this linear relationshi
