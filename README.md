# BCS 404 Project: Titanic Dataset — EDA, Statistical Analysis & Machine Learning

**Course:** BCS 404 — Introduction to Data Science with Python
**Institution:** Accra Technical University, Department of Computer Science
**Lecturer:** Dr. Joseph Dadzie
**Academic Year:** 2025/2026, Second Semester

## Project Overview

This project applies the data science workflow to the Kaggle Titanic dataset, covering:

1. **Data Acquisition** — loading and inspecting the dataset
2. **Data Cleaning** — handling missing values and duplicates
3. **Data Visualisation** — histograms, bar charts, boxplots, scatter plots, heatmap, pairplot
4. **Statistical Analysis** — descriptive statistics, frequency distributions, correlation analysis
5. **Machine Learning** — a Logistic Regression classifier predicting passenger survival
6. **Discussion & Conclusion** — findings, limitations, and recommendations

## Repository Structure

```
.
├── README.md
├── BCS404_Titanic_Project_Report.docx      # Full written report (also exported to PDF)
├── BCS404_Titanic_Project_Report.pdf
├── notebook/
│   └── Titanic_EDA_Project.ipynb           # Main Jupyter Notebook (all tasks, executed)
├── data/
│   └── train.csv                           # Titanic training dataset
└── figures/
    ├── 01_age_histogram.png
    ├── 02_pclass_bar.png
    ├── 03_age_by_class_boxplot.png
    ├── 04_age_fare_scatter.png
    ├── 05_correlation_heatmap.png
    ├── 06_pairplot.png
    ├── 07_confusion_matrix.png
    └── 08_feature_importance.png
```

## Dataset

The dataset is the Titanic training set from the Kaggle competition
[Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic/data),
containing 891 passenger records with 12 columns (survival status, class, name, sex, age,
family counts, ticket, fare, cabin, and port of embarkation).

## How to Run

1. Clone this repository.
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook notebook/Titanic_EDA_Project.ipynb
   ```
4. Run all cells (`Cell > Run All`). Generated figures are saved to the `figures/` folder.

## Key Results

- **Data cleaning:** Age imputed by Pclass/Sex median group; Embarked filled with mode;
  Cabin converted to a binary `HasCabin` flag due to ~77% missingness. No duplicate rows found.
- **Strongest correlations with survival:** `Pclass` (negative, ≈ -0.34), `HasCabin` (positive, ≈ 0.32),
  and `Fare` (positive, ≈ 0.26).
- **Machine learning model:** Logistic Regression achieved **81.0% accuracy** on the test set,
  with the model's coefficients confirming `Sex` and `Pclass` as the most influential predictors.

## Author

Kamal — Accra Technical University

## Academic Integrity

This project was completed independently as coursework for BCS 404. All external libraries and
the dataset source are credited in the report's References section.
