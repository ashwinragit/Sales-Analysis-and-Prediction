# Sales Analysis and Prediction

## Project Overview
This project focuses on analyzing sales data and predicting future sales using Python and Machine Learning.

The project uses the Sample Superstore dataset to explore sales and profit patterns across different categories, regions, products, and months.

## Objectives
- Analyze overall sales and profit.
- Identify top-performing categories and products.
- Compare sales across different regions.
- Understand monthly sales trends.
- Analyze the relationship between discounts and profit.
- Build Machine Learning models to predict future sales.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Data Analysis
- Category-wise Sales and Profit Analysis
- Region-wise Sales Analysis
- Monthly Sales Trend Analysis
- Top 10 Products and Customers
- Sub-category Profit Analysis
- Discount vs Profit Analysis
- Sales and Profit Correlation

## Machine Learning
Two regression models were trained and evaluated:

1. Linear Regression
2. Random Forest Regressor

## Model Results

| Model | MAE | R² Score |
|---|---:|---:|
| Linear Regression | 12368.63 | 0.469 |
| Random Forest | 15457.07 | 0.360 |

Linear Regression performed better than Random Forest on the test dataset.

## Future Sales Prediction
The Linear Regression model was used to estimate sales for January, February, and March 2027.

**Note:** These predictions are estimates and have limited reliability.

## Project Files
- `Sales_Analysis_and_Prediction.ipynb` – Jupyter Notebook containing analysis and model implementation.
- `Sales_Analysis_Project.xlsx` – Dataset used for the project.

## Conclusion
This project provided practical experience in data cleaning, exploratory data analysis, data visualization, Machine Learning model training, and model evaluation.
