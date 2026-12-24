# CodeAlpha Data Science Tasks

This repository contains two completed CodeAlpha data science projects.

## Task 1 — Iris Flower Classification

The notebook trains and evaluates a Random Forest classifier using four flower measurements. The test accuracy was 90% on the stratified 80/20 split.

- [Notebook](CodeAlpha_Iris_Flower_Classification.ipynb)
- [Dataset](Iris.csv)
- [Trained model](models/iris_model.pkl)
- Plots — [species distribution](visualizations/species_distribution.png), [confusion matrix](visualizations/confusion_matrix.png), [feature importance](visualizations/feature_importance.png)

## Task 2 — Unemployment Analysis

The notebook cleans and explores monthly unemployment data by region, area and period. The unweighted mean of the available records is 11.79%.

- [Notebook](CodeAlpha_Unemployment_Analysis.ipynb)
- [Source data](data/Unemployment%20in%20India.csv)
- [Cleaned data](data/cleaned_unemployment_data.csv)
- [Visualizations](visualizations/)

## Run locally

Open a terminal in the repository root and run `python -m pip install -r requirements.txt`, then `python -m notebook`. Open either notebook and run all cells from top to bottom. Both notebooks save their plots in `visualizations/`.
