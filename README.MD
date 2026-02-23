# Vehicle Price Analysis
I analyzed a dataset of 426,880 vehicles to identify the key factors that influence market pricing.

# Data Preparation
To ensure data quality and model reliability, the following preprocessing steps were performed:

Feature Selection: Removed the VIN, size, and model columns. These were excluded due to low predictive value or high cardinality (too many unique values), which complicates analysis.

Handling Missing Values:
Removed rows where the price was missing.
Filtered out records with null values in title_status and cylinders.

Data Transformation: Converted the cylinders column into an integer format for numerical processing.

# Modeling
I performed Linear Regression on the following independent variables to predict vehicle prices:
Vehicle Specs: year, manufacturer, fuel, cylinders, condition, odometer, title_status, paint_color
For each feature, I calculated the Mean Squared Error (MSE) to evaluate its individual predictive power.

# Evaluation
Correlation: A Seaborn Heatmap revealed a strong positive correlation between year and price, while odometer showed a significant negative correlation.
Impact: The MSE line graph indicated that the manufacturer yielded the lowest error, suggesting it is a primary driver of vehicle valuation in this dataset.
