# Naive_Bayes_Classification_on_the_Iris_Dataset
A machine learning project that implements and compares Gaussian Naive Bayes, Multinomial Naive Bayes, and Bernoulli Naive Bayes algorithms on the Iris dataset using Scikit-learn.
# Naive Bayes Classification on the Iris Dataset

## Overview

This project demonstrates the implementation and comparison of three Naive Bayes algorithms using the famous Iris dataset.

The objective of this project is to classify iris flowers into three species based on their physical characteristics and evaluate the performance of each model.

The project compares the following algorithms:

* Gaussian Naive Bayes (GaussianNB)
* Multinomial Naive Bayes (MultinomialNB)
* Bernoulli Naive Bayes (BernoulliNB)

---

## Dataset

This project uses the Iris dataset provided by Scikit-learn.

### Features

* Sepal length
* Sepal width
* Petal length
* Petal width

### Target classes

* Setosa (0)
* Versicolor (1)
* Virginica (2)

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

---

## Project Workflow

1. Import the required libraries.
2. Load the Iris dataset.
3. Split the dataset into training and testing sets.
4. Train the Naive Bayes models.
5. Make predictions.
6. Evaluate the models using accuracy score, confusion matrix, and classification report.
7. Compare the performance of all models.

---

## Model Performance

| Model         | Accuracy |
| ------------- | -------- |
| GaussianNB    | 1.00     |
| MultinomialNB | 0.90     |
| BernoulliNB   | 0.30     |

---

## Results

### GaussianNB

* Accuracy: 100%
* Best-performing model
* Ideal for continuous numerical data

### MultinomialNB

* Accuracy: 90%
* Suitable for count-based data

### BernoulliNB

* Accuracy: 30%
* Suitable for binary data

---

## Project Structure

```text
Naive-Bayes-Iris-Classification/
│
├── naive_bayes_iris.ipynb
├── README.md
└── requirements.txt
```

---

## Installation

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

---

## Run the project

```bash
python naive_bayes_iris.py
```

---

## Future Improvements

* Hyperparameter tuning
* Cross-validation
* Data visualization
* Deployment using Streamlit

---

## Author

Ikram Ullah
BS Telecommunications
Hazara University, Pakistan
