# Predicting Product Popularity in Online Innerwear Retail (Amazon US)

## Project Overview
This project is an MSc Data Analytics assignment. It analyses an Amazon US innerwear product dataset and builds a predictive model to estimate product popularity.

## Dataset
The dataset contains product-level attributes such as price, brand, category, ratings, review counts, and size availability.

## Business Problem
The goal is to predict product popularity. Since sales data is not available, popularity is approximated using `review_count`.

## Predictive Task
A supervised regression task is used:
- Target: `review_count`
- Features: price, discounts, rating, size availability (and related derived features)

## Methodology
The CRISP-DM framework is followed:
Business Understanding → Data Understanding → Data Preparation → Modeling → Evaluation → Documentation

## Models and Results (Test Set)
- Linear Regression (baseline): MAE = 214.19, RMSE = 328.34
- Random Forest (final): MAE = 4.46, RMSE = 15.88

## Repository Structure
- `data/raw/` : dataset (amazon_com.csv)
- `notebooks/` : analysis and modeling notebook
- `figures/` : exported plots used in the report
- `reports/` : final PDF report
- `requirements.txt` : Python dependencies