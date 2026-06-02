# Car Price Prediction Using Machine Learning 

An end-to-end data science project written in Python (Jupyter Notebook) that leverages regression-based machine learning models to estimate the valuation of used automobiles accurately. This project uncovers structural trends in vehicle depreciation and helps buyers and dealers identify optimal market values.

---

## Table of Contents
* [Project Overview](#-project-overview)
* [Key Features & Workflow](#-key-features--workflow)
* [Tech Stack](#%EF%B8%8F-tech-stack)
* [Dataset Description](#-dataset-description)
* [Future Scope](#-future-scope)

---

## Project Overview
Predicting the market value of a pre-owned vehicle is challenging due to the massive interplay of historical factors like usage, wear, brand identity, and engine configuration. This machine learning pipeline processes technical and mechanical car traits to build continuous predictive models that estimate actual market values.

---

## Key Features & Workflow

The Python code in the Jupyter Notebook handles the entire predictive development cycle:

### 1. Data Cleaning & Feature Transformation
* **Imputation Strategy:** Resolving missing values across categorical variables (like fuel types) and numerical specs (like engine size).
* **String Standardization:** Parsing and stripping text formats from technical fields (e.g., removing 'kmpl' or 'cc' units to convert data into clean, float-type metrics).
* **Categorical Encoding:** Utilizing techniques like One-Hot Encoding or Label Encoding to properly represent fuel variants, transmission formats, and seller classes for mathematical models.

### 2. Statistical Visualization (EDA)
* **Price Distribution:** Graphing the skewness and outlier presence in car prices using histograms and boxplots.
* **Depreciation Timelines:** Plotting the relationship between vehicle manufacturing age and corresponding value drops.
* **Usage Impact Analysis:** Mapping how kilometer usage scales alongside the final vehicle price across different fuel options.

### 3. Model Engineering & Optimization
* **Data Splitting:** Subdividing structural features into target attributes (`Price`) and explanatory variants via scikit-learn.
* **Algorithm Implementation:** Training regression architectures which typically include Linear Regression, Ridge/Lasso, and tree ensemble systems like Random Forests or Gradient Boosting.
* **Metric Testing:** Tracking the absolute mathematical performance using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and $R^2$ Variance Scores.

---

## Tech Stack

* **Language:** Python 3.x
* **Environment:** Jupyter Notebook / VS Code
* **Libraries Used:**
  * `pandas` & `numpy` - Vector calculations and dataset structuring
  * `matplotlib` & `seaborn` - Matrix plotting, scatter graphs, and data distributions
  * `scikit-learn` - Machine learning frameworks, splitting tools, and regression scoring metrics

---

## Dataset Description

The machine learning models evaluate the following critical attributes to generate valuations:
* **Vehicle Origin:** Brand/Make, Specific Model Variant, and Production Year.
* **Mechanical Specifications:** Engine displacement volume (CC), Maximum Horsepower (BHP), Transmission design (Manual/Automatic), and Seating Capacity.
* **Usage Records:** Kilometers previously driven, Fuel Type (Petrol, Diesel, CNG, Electric), and Total number of past owners.
* **Target Output:** Sale Price of the vehicle.



