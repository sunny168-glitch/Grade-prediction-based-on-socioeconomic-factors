# Grade Prediction Based on Socioeconomic Factors

This project analyzes how socioeconomic factors (family income, parental education, school type, digital access and more) relate to students' final grades, and builds regression models to predict the final grade. It also compares a model that uses **only socioeconomic data (Model A)** with a model that **adds academic behavior (Model B)**.

## Dataset Overview

- **Source:** [Grade Prediction Based on Socioeconomic Factors (Kaggle)](https://www.kaggle.com/datasets/chaitanyajamble/grade-prediction-based-on-socioeconomic-factors)
- **Size:** 12,025 records and 29 columns (synthetic data); 10,217 records and 19 columns after cleaning
- **Target Variable:** `final_grade_pct` (numerical, final grade in %)
- **Key Features:**
  - **Socioeconomic / Family:** `annual_family_income_inr`, `father_education_level`, `mother_education_level`, `single_parent_household`, `family_size`, `parental_involvement_score`, `scholarship_status`
  - **School / Environment:** `school_type`, `residence_type`, `distance_to_school_km`, `has_internet_access`, `has_computer_or_laptop`, `extra_tutoring`
  - **Academic Behavior:** `previous_year_grade_pct`, `study_hours_per_week`, `attendance_rate_pct`
  - **Personal:** `age`, `gender`

## Project Workflow

### 1. Data Preprocessing

- **Column Selection:** Dropped 10 columns that are not needed (IDs, dates, occupations, income bracket, and `grade_class` / `at_risk_flag`, which are made from the grade).
- **Missing Value Treatment:** Rows with missing values in 6 columns (each under 5%) were dropped. Family income (about 6% missing) was checked for randomness (MCAR) and filled with the **median**.
- **Duplicates:** Removed 22 duplicate rows.
- **Outlier Handling:** Used boxplots to find extreme values. Removed 3 incomes of ₹10 million or more and 32 records above 40 study hours per week; capped income and distance at the 99th percentile.
- **Feature Engineering:** Applied a `log1p` transform to income and distance, **ordinal encoding** for parental education, scholarship and residence, and **one-hot encoding** for gender and school type.
- **Result:** 12,025 rows reduced to 10,217 rows (85.0% kept), with 20 numeric predictors plus the target.

### 2. Exploratory Data Analysis (EDA)

- Analyzed the distribution of final grades (mean 66.88%, slightly left-skewed) and of the numeric and categorical features.
- Compared grades across **socioeconomic groups**: income quartiles, parental education, school type, residence, scholarship, digital access, household type, tutoring, parental involvement, distance and family size.
- Compared grades with academic behavior (previous-year grade, study hours, attendance).
- Performed outlier detection before and after cleaning to ensure data quality.

### 3. Correlation Analysis

- Used **Pearson** and **Spearman** correlation for numerical relationships and a Spearman heatmap of all encoded features.
- Applied **Chi-Square tests** with **Cramér's V** for categorical features against grade bands.
- Checked correlation between predictors (multicollinearity).

### 4. Predictive Modeling

Data was split 80/20 into training and test sets (`random_state=42`). The following regression models were trained on Model A (17 socioeconomic predictors) and Model B (20 predictors, with academic behavior added), and compared with a mean-prediction baseline:

- **Linear Regression:** Baseline model for interpretability.
- **Random Forest Regressor:** Non-linear ensemble model to capture complex interactions.
- **XGBoost Regressor:** Gradient boosting for improved prediction accuracy.

### 5. Evaluation Metrics

Models were evaluated on the test set using:

- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R-squared (R²) score
- Permutation feature importance for the best models

## Results

| Model | Features | Test MAE | Test RMSE | Test R² |
| --- | --- | --- | --- | --- |
| Linear Regression | A (socioeconomic) | [run] | [run] | [run] |
| Linear Regression | B (+ academic) | [run] | [run] | [run] |
| Random Forest | A (socioeconomic) | [run] | [run] | [run] |
| Random Forest | B (+ academic) | [run] | [run] | [run] |
| XGBoost | A (socioeconomic) | [run] | [run] | [run] |
| XGBoost | B (+ academic) | [run] | [run] | [run] |

**Note:** Fill the table with the output of `DA_Final_modeling_cells.ipynb`. Results may vary slightly depending on the train-test split.

## How to Run

1. Clone the repository:
   ```bash
   git clone [paste your repository link here]
   cd [your folder name]
   ```
2. Install dependencies: Ensure you have Python installed, then run:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy scikit-learn xgboost kagglehub
   ```
3. Run the Analysis: Open the Jupyter Notebook:
   ```bash
   jupyter notebook DA_Final.ipynb
   ```

## Key Findings

- **Family income and parental education** are the strongest socioeconomic factors: the top income quarter averages 72.5% vs. 62.3% for the lowest, and median grades rise from about 61% to about 77–78% from no formal education to doctorate.
- **Previous-year grade** is the strongest predictor overall (Spearman 0.54), followed by income (0.36), parental education (0.34–0.35) and study hours (0.23).
- **Internet and computer access** go with about 3–4 points higher median grades.
- **School type, residence, single-parent household and distance** show almost no link with grades on their own.
- Income, parental education, digital access and previous grades are linked to each other, so single-factor gaps should not be read as separate causes. These are associations, not causes, and the data is synthetic.

**Authors:** Huy and Nyza
**Course:** Data Analysis I - Final Project
