![Project Banner](Neon%20Handwritten%20Digit%20Recognition%20Banner.png)

# Handwritten Digit Recognition using Gaussian Naive Bayes

## About the Project

This project is a Machine Learning application that recognizes handwritten digits (0–9) using the Gaussian Naive Bayes classification algorithm.

The project is developed using Python and Scikit-learn. It uses the built-in Digits dataset to train a machine learning model that can identify handwritten numbers based on their pixel values.

Each digit image is represented by 64 numerical features corresponding to an 8×8 pixel image.

## Project Objective

The main objective of this project is to:

- Understand the fundamentals of Machine Learning classification.
- Apply the Gaussian Naive Bayes algorithm to a real dataset.
- Train a model to recognize handwritten digits from image data.
- Learn how to prepare data and evaluate a classification model.
- Explore how pixel values can be used as input features for prediction.

## Project Workflow

1. Load the Digits dataset using Scikit-learn.
2. Explore and prepare the dataset.
3. Split the data into 80% training and 20% testing.
4. Train Gaussian Naive Bayes and Logistic Regression models.
5. Predict handwritten digits using both models.
6. Evaluate and compare model performance using accuracy.

## Dataset

This project uses the **Digits Dataset** provided by Scikit-learn through the `load_digits()` function.

**Dataset Information:**

- **Number of Classes:** 10 (digits 0–9).
- **Image Dimensions:** 8 × 8 pixels.
- **Number of Features:** 64 pixel values.
- **Target:** The handwritten digit represented by each image.
- **Data Type:** Numerical pixel values.

Each image is converted into 64 numerical values that represent its pixel intensity. These values are used as input features to train the classification model.


## Algorithms Used

This project implements and compares two Machine Learning classification algorithms:

### 1. Gaussian Naive Bayes

Gaussian Naive Bayes is a probabilistic classification algorithm based on Bayes' Theorem. It assumes that numerical features follow a Gaussian (Normal) distribution.

### 2. Logistic Regression

Logistic Regression is a classification algorithm that estimates the probability of a sample belonging to a particular class.

Both algorithms were trained and evaluated using the same training and testing datasets to compare their performance.

## Technologies Used

The following tools and libraries are used in this project:

- **Python:** Main programming language.
- **Scikit-learn:** Loading the dataset and building the Machine Learning model.
- **NumPy:** Working with numerical data and arrays.
- **Matplotlib:** Visualizing digit images and data.
- **Jupyter Notebook:** Writing, running, and documenting the project.

## How to Run

Follow these steps to run the project on your computer.

**1. Clone the repository**

```bash
git clone https://github.com/reemhany447/Handwritten-Digit-Recognition-using-Gaussian-Naive-Bayes.git
```

**2. Navigate to the project folder**

```bash
cd Handwritten-Digit-Recognition-using-Gaussian-Naive-Bayes
```

**3. Install the required libraries**

```bash
pip install numpy matplotlib scikit-learn notebook
```

**4. Open Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open the project notebook**

Open `machine learning.ipynb` and run the notebook cells to explore the dataset, train the model, and make predictions.

## Results


## Results

Two Machine Learning models were trained and evaluated using the Digits dataset.

### Model Performance

| Model | Accuracy |
|---|---:|
| Gaussian Naive Bayes | 81.11% |
| Logistic Regression | 95.83% |

### Comparison

Logistic Regression achieved higher accuracy than Gaussian Naive Bayes on the test dataset.

These results demonstrate how different classification algorithms can perform differently on the same dataset.

### Conclusion

Through this project, I learned how to:

- Load and explore a real-world dataset.
- Prepare features and target variables.
- Split data into training and testing sets.
- Train Gaussian Naive Bayes and Logistic Regression models.
- Evaluate model performance using accuracy.
- Compare different Machine Learning algorithms.

## Author

**Reem Hany**

---

*This project was developed as part of my learning journey in Machine Learning and Artificial Intelligence.*
