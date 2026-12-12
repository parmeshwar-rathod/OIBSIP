# Car Price Prediction Using Machine Learning

## Objective
The objective of this project is to develop machine learning regression models to predict the selling price of used cars based on features such as brand, car age, kilometers driven, fuel type, seller type, transmission, and ownership.

## Dataset
- Source: YBI Foundation Car Price Dataset.
- Original records: 4,340
- Records after removing duplicates: 3,577
- Original features: 9
- Target variable: Selling_Price

## Steps Performed
1. Loaded the car price dataset using Pandas.
2. Explored the dataset structure, data types, and statistical summaries.
3. Checked missing values and duplicate records.
4. Removed duplicate records.
5. Performed exploratory data analysis using histograms, boxplots, scatterplots, and a correlation heatmap.
6. Created a new feature, Car_Age, using the year of manufacture.
7. Dropped the high-cardinality Model column and the original Year column.
8. Encoded categorical variables using OneHotEncoder.
9. Scaled numerical features using StandardScaler.
10. Split the dataset into 80% training and 20% testing data.
11. Trained and evaluated two regression models.
12. Compared predictions using regression evaluation metrics.
13. Visualized actual versus predicted prices and feature importance.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Models Used
- Linear Regression
- Random Forest Regressor

## Evaluation Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 179,642.89 | 384,722.66 | 0.54 |
| Random Forest Regressor | 159,303.18 | 368,691.69 | 0.58 |

Random Forest Regressor performed better across all three evaluation metrics and was selected as the preferred model.

## Key Findings
- Car age has an important relationship with selling price.
- Older cars generally have lower selling prices.
- Kilometers driven also influences car prices.
- Car age was the most important feature in the Random Forest model.

## Conclusion
This project demonstrates how machine learning regression algorithms can be used to estimate used car selling prices. The Random Forest Regressor achieved an R² score of 0.58, indicating moderate predictive performance and scope for further improvement.