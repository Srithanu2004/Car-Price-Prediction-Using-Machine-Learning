# Used Car Price Prediction Using Machine Learning

## Overview

This project focuses on preparing data and building a machine learning model to predict used car prices. The primary goal is to estimate a car's selling price based on features such as age, kilometers driven, engine capacity, power, fuel type, and transmission.

## Project Description

In this project, I explored the process of preparing used car data for machine learning and building a Linear Regression model for price prediction. I performed data splitting, created a baseline model, applied One-Hot Encoding to categorical features, and used StandardScaler for numerical feature scaling. I also implemented Scikit-Learn Pipelines to prevent data leakage and evaluated model performance using Mean Absolute Error (MAE).

## Key Steps

1. **Data Import and Initial Exploration**
   - Imported necessary libraries: Pandas and NumPy.
   - Loaded the used car dataset.
   - Explored the dataset and understood its features.
   - Identified input features (X) and target variable (y).

2. **Data Splitting**
   - Split the dataset into training, validation, and testing sets.
   - Used a 60% training, 20% validation, and 20% testing ratio.
   - Used `random_state=42` to ensure reproducible data splitting.

3. **Baseline Model**
   - Created a baseline model using the average training price.
   - Calculated the Mean Absolute Error (MAE) on validation data.
   - Used the baseline as a reference to evaluate model performance.

4. **Linear Regression Model**
   - Implemented Linear Regression using Scikit-Learn.
   - Trained the model using numerical features such as age, kilometers driven, engine capacity, and power.
   - Generated predictions on validation data.
   - Compared model performance with the baseline.

5. **Categorical Data Encoding**
   - Identified categorical features such as fuel type and gear.
   - Applied One-Hot Encoding to convert text categories into numerical values.
   - Included encoded features in the model training process.

6. **Feature Scaling**
   - Applied StandardScaler to numerical features.
   - Learned scaling parameters using training data only.
   - Applied the same transformation to validation and testing data.

7. **Data Leakage Prevention**
   - Ensured that validation and testing data were not used during model training.
   - Avoided fitting the scaler on the complete dataset.
   - Used Scikit-Learn Pipelines to combine preprocessing and model training.

8. **Model Evaluation and Prediction**
   - Evaluated model performance using Mean Absolute Error (MAE).
   - Compared baseline and Linear Regression results.
   - Used the trained pipeline to predict the price of a new car.

## Libraries Used

- **Pandas:** For data manipulation and analysis.
- **NumPy:** For numerical computations.
- **Scikit-Learn:** For data splitting, Linear Regression, preprocessing, scaling, and pipelines.

## Results and Insights

- The baseline model achieved an average validation error of approximately 4 lakh.
- Linear Regression using numerical features reduced the error to approximately 2.83 lakh.
- Applying One-Hot Encoding further reduced the validation error to approximately 2.78 lakh.
- The final model achieved a test error of approximately 2.81 lakh.
- Used Scikit-Learn Pipelines to combine preprocessing and model training while preventing data leakage.

*Note: The above performance values are the approximate results stated for the full dataset in the learning material. The runnable example also uses a small 10-car sample dataset.*

## Usage

To run this project, ensure you have the required libraries installed. You can install them using the following command:

```bash
pip install pandas numpy scikit-learn
```

Load the Jupyter Notebook containing the data preparation and Linear Regression implementation to explore the complete workflow.

## Conclusion

This project demonstrates the use of machine learning techniques for used car price prediction. It covers important data preparation concepts such as data splitting, One-Hot Encoding, feature scaling, and data leakage prevention. By implementing Linear Regression and evaluating its performance using MAE, the project provides a practical introduction to building reliable machine learning models.
