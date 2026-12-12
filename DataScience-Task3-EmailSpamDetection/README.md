# Email Spam Detection Using Machine Learning

## Objective
The objective of this project is to build machine learning classification models that identify whether a text message is Spam or Ham (legitimate message).

## Dataset
- Dataset: SMS Spam Collection
- Total original records: 5,572
- Records after removing duplicates: 5,169
- Ham messages: 4,516
- Spam messages: 653
- Features: Label and Message

## Steps Performed
1. Loaded the SMS Spam Collection dataset using Pandas.
2. Explored dataset structure, data types, and statistical summaries.
3. Checked missing values and duplicate records.
4. Removed duplicate messages.
5. Analyzed class distribution and message lengths.
6. Converted messages to lowercase and removed punctuation and stopwords.
7. Created a cleaned message column.
8. Converted text messages into numerical features using TF-IDF vectorization with a maximum of 5,000 features.
9. Split the dataset into 80% training and 20% testing data.
10. Trained and evaluated two classification models.
11. Compared model performance using accuracy, precision, recall, F1-score, and confusion matrices.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLTK
- Jupyter Notebook

## Models Used
- Multinomial Naive Bayes
- Logistic Regression

## Evaluation Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Multinomial Naive Bayes | 96.71% | 100.00% | 74.05% | 85.09% |
| Logistic Regression | 94.87% | 97.56% | 61.07% | 75.12% |

Multinomial Naive Bayes achieved better overall performance and was selected as the preferred model.

## Key Findings
- Spam messages were fewer than legitimate messages.
- Spam messages were generally longer than Ham messages in this dataset.
- TF-IDF helped convert text messages into numerical features.
- Recall is important because failing to identify spam messages allows unwanted messages to be classified as legitimate.

## Conclusion
This project demonstrates how natural language processing and machine learning can be used to detect spam messages. Multinomial Naive Bayes achieved 96.71% accuracy and was selected as the preferred model.