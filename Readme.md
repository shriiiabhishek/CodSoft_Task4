# SMS Spam Detection Using Machine Learning

## Project Overview

This project is developed as part of the CodSoft Machine Learning Internship (Task 4).

The main objective of this project is to build a Machine Learning model that automatically classifies SMS messages into two categories:

- **Spam:** Unwanted or suspicious messages.
- **Ham:** Normal and legitimate messages.

The project uses Natural Language Processing techniques and Machine Learning classification algorithms to identify spam messages.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Machine Learning Algorithms

Three classification algorithms are implemented and compared:

1. Multinomial Naive Bayes
2. Logistic Regression
3. Linear Support Vector Machine (SVM)

The best-performing model is selected based on the highest F1-score.

## Project Workflow

1. Import required Python libraries.
2. Load and explore the SMS dataset.
3. Check missing values and duplicate records.
4. Clean and preprocess text messages.
5. Convert text into numerical features using TF-IDF Vectorization.
6. Split the dataset into training and testing sets.
7. Train three Machine Learning classification models.
8. Evaluate and compare model performance.
9. Select the best-performing model.
10. Generate a classification report and confusion matrix.
11. Test the model using new SMS messages.
12. Save the trained model and TF-IDF vectorizer using Joblib.

## Dataset

**Dataset:** SMS Spam Collection Dataset

Source: https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset

The dataset contains SMS messages labeled as Spam or Ham.

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report
- Confusion Matrix

Actual evaluation scores are available in the Jupyter Notebook after execution.

## Project Structure

```text
CODSOFT_TASK4/
│
├── spam.csv
├── spam_detection.ipynb
├── model.pkl
├── vectorizer.pkl
├── README.md
└── requirements.txt
```

## How to Run the Project

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the Project Folder

```bash
cd CODSOFT_TASK4
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Run the Jupyter Notebook

Open `spam_detection.ipynb` in VS Code or Jupyter Notebook and execute the cells in order.

## Model Output

The trained model predicts whether a given SMS message is:

- SPAM
- HAM (NORMAL MESSAGE)

The project also compares different Machine Learning algorithms and displays their evaluation results.

## Internship Information

**Organization:** CodSoft

**Internship Domain:** Machine Learning

**Task:** Task 4 – Spam SMS Detection

## Author

**Abhishek Shrivastava**

B.Tech – Computer Science and Engineering

GitHub: https://github.com/shriiiabhishek

---

This project demonstrates the practical application of Machine Learning and Natural Language Processing for SMS spam classification.
