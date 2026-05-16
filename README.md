# amazon-product-recommendation-system

# Amazon Product Recommendation System

Machine Learning recommendation system built using Amazon Product Reviews data and collaborative filtering techniques with SVD.

---

## Project Overview

This project focuses on building a recommendation engine capable of predicting user preferences based on historical product ratings.

The system uses collaborative filtering and Singular Value Decomposition (SVD) to generate personalized product recommendations.

---

## Business Problem

E-commerce platforms need recommendation systems to:

- Improve customer experience
- Increase product discovery
- Boost cross-selling opportunities
- Increase conversion rates

This project simulates how companies like Amazon and Netflix recommend products to users based on historical interactions.

---

## Dataset

Dataset used:
Amazon Product Reviews Dataset

Source:
Kaggle

Dataset includes:
- User IDs
- Product IDs
- Product ratings
- Customer reviews

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Surprise
- Google Colab

---

## Machine Learning Approach

Recommendation Technique:
- Collaborative Filtering

Algorithm:
- Singular Value Decomposition (SVD)

Evaluation Metric:
- RMSE (Root Mean Squared Error)

---

## Project Workflow

1. Install dependencies
2. Load dataset
3. Data cleaning
4. Exploratory Data Analysis (EDA)
5. Data preprocessing
6. Train/Test split
7. Model training using SVD
8. Model evaluation
9. Recommendation generation

---

## Exploratory Data Analysis

The analysis includes:
- Rating distribution
- Most reviewed products
- User activity analysis
- Product popularity analysis

---

## Model Training

The recommendation model was trained using the Surprise library and SVD algorithm.

Example:

```python
model = SVD()
model.fit(trainset)
