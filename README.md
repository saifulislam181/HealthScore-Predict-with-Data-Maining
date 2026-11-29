[README (1).md](https://github.com/user-attachments/files/35584738/README.1.md)
# Health Score Prediction (Data Mining)

Supervised regression project that predicts a person's **health score** from personal and lifestyle attributes. Built as a coursework project for a Data Mining and Classification module (MSc Computer Science, University of South Wales).

## Data
Two CSV inputs were used: a health-scores dataset (`HelathScoresv2.csv`) and a population dataset (`Polpulation.csv`).
Features: age, weight (lbs), height (in), IQ, units of alcohol per day, cigarettes per day, additional people in household, salary, sex, marital status, activity, plus a derived **BMI**.

## Method
1. EDA: `info()`, `describe()`, missing-value check and visualisation.
2. Cleaning: missing numeric values (height, health score) filled with mean; missing categorical values (sex, marital status) filled with mode.
3. Feature engineering: `BMI = weight_lbs / height_in² × 703`.
4. Label encoding of categorical columns.
5. 80/20 train/test split (`random_state=42`).
6. Models: Linear Regression (baseline), Decision Tree, Random Forest.
7. Random Forest tuned with Grid Search and 5-fold cross-validation.

## Results (test set, from the project report)
| Model | R² | RMSE |
|---|---|---|
| Linear Regression | 0.4794 | 49.28 |
| Decision Tree | 0.8512 | 26.35 |
| Random Forest (tuned) | **0.9196** | **19.37** |

Tuned Random Forest performed best.

## Files
- `Health_Score_Predict_Report.pdf` – full written report
- notebook / script and data files in this repository

## Run
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
jupyter notebook
```

## Author
Md. Saiful Islam
