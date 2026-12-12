# Iris Flower Classification

## Objective
Classify Iris flowers into Setosa, Versicolor or Virginica using their sepal and petal measurements.

## Dataset
Built-in Iris dataset from scikit-learn (150 samples, 4 features, 3 classes). One duplicate record was removed, leaving 149 samples.

## Tools Used
Python, pandas, NumPy, matplotlib, seaborn, scikit-learn, Jupyter Notebook

## Project Workflow
1. Data loading and inspection
2. Data cleaning (missing values, duplicates)
3. Exploratory data analysis (histograms, box plots, pairplot, correlation heatmap)
4. Feature analysis
5. Stratified 80/20 train-test split
6. Model training: Logistic Regression and Decision Tree
7. Evaluation: accuracy, confusion matrix, classification report, 5-fold cross-validation
8. Model comparison

## Key Results
| Model | Test Accuracy | 5-Fold CV Accuracy |
|---|---|---|
| Logistic Regression | 96.67% | 96.67% (± 2.11) |
| Decision Tree | 93.33% | 95.33% (± 3.40) |

**Best model:** Logistic Regression.
**Most important features:** petal length and petal width.

## Screenshots

### Pairplot
![Pairplot](screenshots/03_pairplot.png)

### Confusion Matrix - Logistic Regression
![Confusion Matrix - Logistic Regression](screenshots/05_confusion_matrix_logistic_regression.png)

### Confusion Matrix - Decision Tree
![Confusion Matrix - Decision Tree](screenshots/06_confusion_matrix_decision_tree.png)

## How to Run
1. Clone the repository
2. Install requirements: `pip install pandas numpy matplotlib seaborn scikit-learn jupyter`
3. Open `Iris_Classification.ipynb` and run all cells

## Author
Sindhu S - Data Science Intern, Oasis Infobyte