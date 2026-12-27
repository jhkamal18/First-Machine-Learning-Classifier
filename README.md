# First Machine Learning Classifier – Titanic Survival Prediction

## 📌 Project Overview
This project demonstrates a beginner-level Machine Learning classification workflow using the Titanic dataset.

The objective is to predict whether a passenger survived the Titanic disaster using a Decision Tree Classifier.

## 🎯 Project Objectives
- Understand a basic Machine Learning classification problem.
- Clean and prepare the dataset.
- Separate features and target variables.
- Split data into training and testing sets.
- Establish a baseline model.
- Train a Decision Tree Classifier.
- Evaluate model performance.
- Understand overfitting and feature importance.

## 🛠️ Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 📊 Dataset Information
Dataset: Titanic Dataset (Seaborn)

- Original records: 891
- Records after cleaning: 714
- Selected features: 4
- Test records: 143

### Features Used

| Feature | Description |
|---|---|
| pclass | Passenger class |
| sex | Gender (Female = 1, Male = 0) |
| age | Passenger age |
| fare | Ticket fare |

**Target Variable:** `survived`

- 0 = Did not survive
- 1 = Survived

Missing values were handled by dropping rows with missing values in the selected columns.

## ⚙️ Machine Learning Workflow

1. Imported required Python libraries.
2. Loaded the Titanic dataset.
3. Selected relevant columns.
4. Checked and handled missing values.
5. Encoded the gender column.
6. Separated features (X) and target (y).
7. Split the dataset into 80% training and 20% testing.
8. Created a baseline model.
9. Trained a Decision Tree Classifier.
10. Evaluated model accuracy.
11. Generated a confusion matrix.
12. Compared different tree depths.
13. Analyzed feature importance.

## 📈 Model Performance

| Model | Accuracy |
|---|---:|
| Baseline Model | 59.44% |
| Decision Tree (Depth 4) | 79.72% |

The Decision Tree improved accuracy by approximately 20.28 percentage points compared with the baseline.

### Confusion Matrix

```text
[[72 13]
 [16 42]]
```

- True Negatives: 72
- False Positives: 13
- False Negatives: 16
- True Positives: 42

## 🌳 Overfitting Analysis

Different Decision Tree depths were tested from 1 to 12.

- Highest testing accuracy: 81.1%
- Best depth in the experiment: 3
- Training accuracy increased with greater tree depth.
- Testing accuracy did not consistently improve, indicating overfitting at higher depths.

The main model uses `max_depth=4`, as specified in the project workflow.

## ⭐ Feature Importance

| Feature | Importance |
|---|---:|
| Sex | 54.51% |
| Pclass | 23.50% |
| Age | 13.76% |
| Fare | 8.24% |

The gender feature was the most influential feature in this trained Decision Tree model.

Feature importance describes the model's use of features; it does not establish causation.

## 📁 Project Files

- `Project_04_First_Machine_Learning_Classifier.ipynb` – Complete Jupyter Notebook.
- `Project_04_First_Machine_Learning_Classifier_Report.pdf` – Project report.
- `README.md` – Project documentation.

## 🎓 Key Learnings

- Basic Machine Learning classification.
- Data preprocessing and feature encoding.
- Training and testing data separation.
- Baseline model comparison.
- Decision Tree classification.
- Confusion matrix interpretation.
- Overfitting analysis.
- Feature importance.

## ⚠️ Limitations

- Rows with missing selected values were removed.
- Model evaluation used one train-test split.
- Further evaluation using cross-validation and additional metrics could provide a more complete performance assessment.

## 👨‍💻 Author

**Junaid Hasan Kamal**

BCA – Data Analytics

Interested in Data Analytics, Machine Learning, Python and AI.

---

⭐ This project is part of my practical journey in Data Science and Artificial Intelligence.
