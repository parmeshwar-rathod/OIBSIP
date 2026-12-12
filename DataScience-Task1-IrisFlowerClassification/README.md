# Iris Flower Classification

## Objective
The objective of this project is to build machine learning classification models that predict the species of an Iris flower based on its sepal and petal measurements.

## Dataset
- Source: Scikit-learn built-in Iris dataset.
- Total records: 150
- Features: Sepal Length, Sepal Width, Petal Length, Petal Width
- Target classes: Setosa, Versicolor, Virginica

## Steps Performed
1. Loaded the Iris dataset using Scikit-learn.
2. Performed exploratory data analysis (EDA).
3. Checked missing values and statistical summaries.
4. Created visualizations using histograms, pairplots, and boxplots.
5. Selected relevant features for classification.
6. Split the dataset into 80% training and 20% testing data.
7. Applied feature scaling using StandardScaler.
8. Trained and evaluated four classification models.
9. Compared model performance using accuracy, precision, recall, F1-score, and confusion matrices.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Models Used
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest

## Results
| Model | Accuracy |
|---|---:|
| Logistic Regression | 93.33% |
| K-Nearest Neighbors | 93.33% |
| Decision Tree | 93.33% |
| Random Forest | 90.00% |

Logistic Regression was selected as the preferred model based on its balanced performance and simplicity.

## Conclusion
This project demonstrates how machine learning classification algorithms can identify Iris flower species using numerical measurements. The models achieved promising classification performance, with Logistic Regression selected as the preferred model.