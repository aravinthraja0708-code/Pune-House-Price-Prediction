
# Pune House Price Prediction

## Project Overview
This project focuses on predicting house prices in Pune using Machine Learning regression techniques. It analyzes housing features and builds models to estimate property prices in lakh rupees.

## Dataset
The project uses the `house_prices_pune.csv` dataset.

The dataset contains housing information such as:
- Area in square feet
- Property age
- Distance to IT parks
- Locality
- Metro availability
- House price

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Machine Learning Models
Three models were used and compared:

1. Baseline Regression
2. Linear Regression
3. Random Forest Regression

## Project Workflow
1. Load and explore the dataset.
2. Clean and prepare the data.
3. Convert categorical features using one-hot encoding.
4. Split data into training and testing sets.
5. Train the regression models.
6. Perform 5-fold cross-validation.
7. Evaluate the final models using MAE, RMSE, and R² score.
8. Analyze feature importance.
9. Visualize predicted prices against actual prices.
10. Identify the biggest prediction errors.

## Key Findings
- Area in square feet was the most important feature in the Random Forest model.
- Distance to IT parks also influenced house prices.
- Metro availability contributed to price prediction.
- Model performance was compared using regression evaluation metrics.

## Project Files
- `Pune_House_Price_Prediction.ipynb` – Completed project notebook.
- `house_prices_pune.csv` – Dataset.
- `README.md` – Project documentation.

## Conclusion
This project demonstrates how Machine Learning regression models can be used to predict house prices. It also provides experience in data preprocessing, model training, cross-validation, evaluation, and data visualization.

## Author
Aravinthan