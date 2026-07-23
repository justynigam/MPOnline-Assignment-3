# Salary Prediction using Polynomial Regression

**Author:** Nigam Prasad Lenka

## Objective
To develop a Polynomial Regression model to estimate the salary of employees based on their position level, addressing the non-linear relationship between position level and salary[cite: 1].

## Dataset Link
* **Kaggle Link:** [Position Salaries Dataset](https://www.kaggle.com/datasets/akram24/position-salaries)[cite: 1]
*(Note: As per assignment instructions, the dataset is not uploaded directly to this repository.

## Libraries Used
* **Pandas**: For loading the dataset and basic data manipulation[cite: 1].
* **Scikit-Learn**: For dataset splitting, polynomial feature transformation, model training, and calculating evaluation metrics[cite: 1].
* **Matplotlib**: For creating the scatter plot and polynomial regression curve visualizations[cite: 1].
* **NumPy**: For array manipulations and generating grid points for smooth curve plotting.

## Methodology
1. **Data Understanding:** Loaded the dataset using Pandas, identified the input feature (Position Level) and target variable (Salary), and reviewed summary statistics[cite: 1].
2. **Data Preprocessing:** Checked for missing values, selected appropriate features, and split the dataset into 80% training and 20% testing sets[cite: 1].
3. **Model Development:** Transformed the input feature using Polynomial Features with a degree of 3, trained a Polynomial Regression model, and predicted salaries for the test dataset[cite: 1].
4. **Model Evaluation:** Evaluated the model using Mean Absolute Error (MAE), Mean Squared Error (MSE), and R² Score[cite: 1]. Created visual scatter plots of the original data alongside the polynomial regression curve to analyze the fit visually[cite: 1].

## Results
The model performance metrics (MAE, MSE, and R² Score) indicate that the 3rd-degree polynomial curve fits the data significantly better than a simple linear model[cite: 1]. The visualizations confirm that the model accurately tracks the exponential curve of the salaries across higher position levels[cite: 1].

## Conclusion
* **Key Findings:** The salary data exhibits an exponential growth pattern rather than a straight line. The Polynomial Regression model successfully captures this non-linear progression[cite: 1].
* **Linear vs. Polynomial Regression:** Linear Regression maps a straight line and would heavily underfit this curved dataset. Polynomial Regression introduces higher-degree features, allowing the regression line to curve and map complex, non-linear relationships[cite: 1].
* **Advantage:** One major advantage of Polynomial Regression for this specific dataset is its ability to accurately model the massive salary jumps at the highest executive levels without distorting the baseline salaries of entry-level positions[cite: 1].
