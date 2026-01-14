**House Price Prediction**
**Objective**

The objective of this task is to predict house prices using property related features such as area, number of bedrooms, bathrooms, and location. A regression model is trained to learn the relationship between these features and house prices.

**Dataset**

**Source**: Kaggle

**Dataset Name**: House Price Prediction Dataset

**Downloaded Using**: kagglehub

**Link**: https://www.kaggle.com/datasets/zafarali27/house-price-prediction-dataset

The dataset contains both numerical and categorical features related to houses along with their prices.

**Tools and Libraries Used**

* Python
* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn
* kagglehub
 
**Steps Performed**

* Downloaded the dataset using KaggleHub
* Loaded and inspected the dataset
* Handled missing values
* Encoded categorical features
* Selected relevant features and target variable
* Split data into training and testing sets
* Applied feature scaling
* Trained a Linear Regression model
* Predicted house prices
* Evaluated the model using MAE and RMSE
* Visualized actual vs predicted house prices

**Model Used**

**Linear Regression**
This model was chosen due to its simplicity and interpretability for a beginner level regression task.

**Evaluation Metrics**

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)

These metrics were used to measure how close the predicted prices are to the actual prices.

**Results and Insights**

* The model captures the general trend of house prices.
* Predictions are mostly concentrated around an average range.
* The spread in the visualization shows that Linear Regression struggles with extreme price values.
* Performance can be improved using advanced models like Gradient Boosting or Random Forest and better feature engineering.

**Conclusion**

This task demonstrates a complete machine learning workflow for a regression problem, including data preprocessing, model training, evaluation, and visualization. It fulfills all the requirements of Task 6 and provides a solid foundation for more advanced real estate price prediction models.

**How to Run**

* Open the Jupyter Notebook
* Run cells in order
* Ensure kagglehub is installed
* The dataset will download automatically
* Results and plots will be generated
