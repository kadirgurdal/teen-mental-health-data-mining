[Türkçe](README.md)

# Teen Mental Health & Social Media - Depression Classification

A group project developed by 6 students for the Data Mining course in the Management Information Systems department at Istanbul Nişantaşı University.

In this study, we worked on a binary classification problem to predict depression risk (`0`: no, `1`: yes) among adolescents aged 13-19 based on social media usage, sleep hours, academic performance, and stress/anxiety indicators.

## Files

- `analiz.Rmd`: R Markdown source file with preprocessing, visualizations, and models
- `index.html`: Knitted HTML report including all plots and outputs

## Dataset

We used the [Teen Mental Health & Social Media Dataset](https://www.kaggle.com/datasets/algozee/teenager-menthal-healy) from Kaggle.

- 1,200 observations, 13 variables
- Target variable (`depression_label`) is heavily imbalanced: 97.4% negative, 2.6% positive (31 cases)

## Workflow

Implemented in R / R Studio using `tidyverse`, `caret`, `e1071`, `corrplot`, and `ROSE`:

- Exploratory plots (bar charts, boxplots, histograms, correlation heatmap)
- Missing value, outlier (IQR), and consistency checks
- 70/30 train-test split
- ROSE resampling applied only to the training set to handle class imbalance
- Z-score standardization fitted on the training set and applied to test data
- Training and evaluation of 3 models: Logistic Regression, SVM (RBF), and KNN (`k = 5`)

## Test Set Results

Because of the class imbalance, we evaluated the models mainly on F1-score and Recall rather than Accuracy alone:

| Model | Accuracy | Precision | Recall | F1-Score | Specificity |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression | 0.9387 | 0.2759 | 0.8889 | 0.4211 | 0.9400 |
| SVM (RBF) | 0.9387 | 0.2903 | 1.0000 | 0.4500 | 0.9371 |
| KNN (k=5) | 0.8524 | 0.1452 | 1.0000 | 0.2535 | 0.8486 |

SVM (RBF) achieved the best F1-score (0.4500). Since the positive class is very small (31 observations), these models are intended strictly for coursework analysis rather than clinical use.

## How to Run

1. Download the dataset from Kaggle and place it as `Teen_Mental_Health_Dataset.csv` in the same folder as `analiz.Rmd`.
2. Open `analiz.Rmd` in R Studio and click Knit (missing packages are installed automatically).
