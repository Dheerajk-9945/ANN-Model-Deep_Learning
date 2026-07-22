# Power Plant Energy Prediction using Artificial Neural Networks (PyTorch)

## Overview

This project implements an Artificial Neural Network (ANN) using PyTorch to predict the electrical energy output of a power plant based on environmental conditions. The model learns the relationship between multiple input features and the plant's power generation, enabling accurate energy output prediction.

The project demonstrates the complete deep learning workflow, including data preprocessing, feature scaling, model development, training, evaluation, and prediction using regression techniques.

## Problem Statement

Power plants operate under varying environmental conditions that directly affect electricity generation. Accurately predicting power output helps improve operational efficiency, optimize energy production, and support better resource planning.

The objective of this project is to develop a regression model capable of estimating the net hourly electrical energy output from environmental measurements.

## Project Workflow

- Collected and analyzed the power plant dataset.
- Performed data cleaning and preprocessing.
- Conducted Exploratory Data Analysis (EDA).
- Applied feature scaling.
- Split the dataset into training and testing sets.
- Built an Artificial Neural Network using PyTorch.
- Trained the model using backpropagation.
- Evaluated model performance using regression metrics.
- Predicted electrical energy output for unseen data.

## Features Used

- Ambient Temperature (AT)
- Exhaust Vacuum (V)
- Ambient Pressure (AP)
- Relative Humidity (RH)

**Target Variable**

- Net Hourly Electrical Energy Output (PE)

## Technologies Used

- Python
- PyTorch
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Deep Learning Techniques

- Artificial Neural Networks (ANN)
- Feedforward Neural Network
- ReLU Activation
- Mean Squared Error (MSE) Loss
- Adam Optimizer
- Regression

## Results

The ANN model successfully predicts the electrical energy output of the power plant based on environmental conditions, demonstrating the effectiveness of deep learning for regression problems.
