# README

## Project Overview

This project uses an e-commerce order dataset to build a machine learning model that predicts the status of an order (Delivered, Shipped, Cancelled, etc.).

## Workflow

1. Loaded and explored the dataset.
2. Handled missing values in `CouponCode`.
3. Extracted year, month, and day from the order date.
4. Encoded categorical features using `LabelEncoder`.
5. Trained a `RandomForestClassifier`.
6. Evaluated the model using accuracy and a classification report.

## Result

The model achieved an accuracy of approximately **21.7%** on the test set.

## Note

The dataset provided for Project 4 did not contain text reviews or sentiment labels required for NLP and sentiment analysis. Therefore, the project was adapted into an order-status prediction task using the available data.
