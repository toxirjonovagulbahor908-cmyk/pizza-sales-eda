# Pizza Sales: Exploratory Data Analysis and Statistics

Exploratory data analysis and statistical testing of a public pizza sales dataset
(Maven Analytics, January–December 2015).

## Dataset

Pizza Place Sales is a public fictional dataset provided by Maven Analytics:
https://mavenanalytics.io/data-playground/pizza-place-sales

The notebook uses the merged single-file version (`pizza_sales.csv`):
48,620 rows and 12 columns (order, pizza, size, category, quantity, unit and total price).

## What the notebook covers

- Data checks: shape, data types, missing values, duplicates
- Summary statistics and outlier check (IQR)
- Distribution of order prices and a normality test (Shapiro–Wilk)
- Correlation between quantity, unit price and total price
- 95% confidence interval for the mean total price
- Comparison of pizza categories (count, mean total price, mean unit price)

## Key observations

- The dataset has no missing values and no duplicate rows.
- Mean total price is 16.8 USD (95% CI: 16.78–16.86).
- Total price is strongly correlated with unit price (0.84) and moderately with quantity (0.54),
  as expected because total price = unit price × quantity. Quantity and unit price are
  not correlated (0.007).
- Among categories, Chicken has the highest mean total price (18.1 USD)
  and Classic the lowest (15.1 USD).

## How to run

1. Download `pizza_sales.csv` (see the Dataset section) and place it in `/content` (Google Colab)
   or in the same folder as the notebook.
2. Open `pizza-sales-eda.ipynb` in Google Colab or Jupyter and run all cells.

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, SciPy
