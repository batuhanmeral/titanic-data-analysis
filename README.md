# Titanic Dataset Analysis

This project is a comprehensive data analysis study based on the well-known **Titanic** dataset. It covers data preprocessing, exploratory data analysis (EDA), data visualization, and statistical hypothesis testing.

## About The Project

Using data from 891 passengers aboard the RMS Titanic, which sank on April 15, 1912, this study statistically investigates the factors that affected survival.

## Dataset

The `Titanic-Dataset.csv` file contains 12 variables for 891 passengers:

| Variable | Description |
|----------|-------------|
| PassengerId | Passenger identifier |
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Ticket class (1 = Upper, 2 = Middle, 3 = Lower) |
| Name | Passenger name |
| Sex | Gender |
| Age | Age |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Ticket | Ticket number |
| Fare | Ticket fare |
| Cabin | Cabin number |
| Embarked | Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton) |

## Libraries Used

- **pandas** - data manipulation
- **numpy** - numerical computations
- **matplotlib** and **seaborn** - data visualization
- **scipy.stats** - statistical tests
- **statsmodels** - post-hoc analysis (Tukey HSD)
- **jupyter** / **notebook** - interactive analysis environment

## Installation And Usage

### Requirements
- Python 3.9+
- pip

### 1. Create A Virtual Environment (Recommended)

Create an isolated environment to avoid package conflicts:

**Linux / macOS (bash/zsh):**
```bash
python -m venv venv
source venv/bin/activate
```

**Linux / macOS (fish shell):**
```fish
python -m venv venv
source venv/bin/activate.fish
```

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 2. Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Register Jupyter Kernel (Optional)

To make the virtual environment visible in Jupyter:
```bash
python -m ipykernel install --user --name=titanic-venv --display-name "Python (Titanic)"
```

### 4. Run The Notebook

```bash
jupyter notebook titanic_analysis.ipynb
```

Or open the notebook directly in VS Code and select the **Python (Titanic)** kernel.

### 5. Deactivate The Environment

```bash
deactivate
```

### Alternative: Conda Setup

```bash
conda create -n titanic python=3.11
conda activate titanic
pip install -r requirements.txt
```

## Analysis Steps

### 1. Data Preprocessing
- The `Cabin` column (about 77% missing) was removed.
- Missing values in `Age` were filled with the **median by passenger class**.
- Missing values in `Embarked` were filled with the **mode**.
- **Feature engineering** created: `FamilySize`, `IsAlone`, `AgeGroup`, `FareGroup`, and `Title`.

### 2. Data Visualization
- Survival rate charts (pie and bar)
- Breakdowns by gender, class, age, fare, and embarkation port
- Correlation matrix (heatmap)
- Multi-variable comparison with pair plots
- Missing-value heatmap

### 3. Statistical Hypothesis Tests (alpha = 0.05)

| Test | Purpose |
|------|---------|
| **Shapiro-Wilk** | Normality test (Age, Fare) |
| **Levene** | Variance homogeneity |
| **Chi-Square (chi2)** | Independence between categorical variables |
| **Mann-Whitney U** | Comparison of two independent groups (non-parametric) |
| **Independent Samples T-Test** | Mean difference between two groups (parametric) |
| **One-Way ANOVA** | Mean comparison across more than two groups |
| **Kruskal-Wallis** | Non-parametric alternative to ANOVA |
| **Tukey HSD** | Post-hoc multiple comparison |
| **Cramer's V** | Effect size for Chi-Square |

## Key Findings

1. **Gender is the strongest predictor of survival.** Female survival was about **74%**, while male survival was about **19%** (Chi-Square, p < 0.001).
2. **Ticket class strongly affected survival.** First-class passengers (~63%) had much higher survival than third-class passengers (~24%), showing clear class-based inequality.
3. **Fare had a significant relationship with survival.** The median fare paid by survivors was significantly higher than non-survivors (Mann-Whitney U, p < 0.001).
4. **Age had a moderate effect on survival.** Children had higher survival rates compared to other age groups.
5. **Family size showed a U-shaped effect.** Solo travelers and very large families were disadvantaged, while families of 2 to 4 performed better.
6. **Embarkation port was associated with survival.** Passengers embarking from Cherbourg (largely first class) had higher survival rates.

## Project Structure

```
titanic-data-analysis/
├── Titanic-Dataset.csv      # Raw dataset
├── titanic_analysis.ipynb   # Main analysis notebook
├── requirements.txt         # Python dependencies
├── .gitignore               # Files ignored by Git
├── README.md                # Project documentation
└── .venv/                   # Virtual environment (after setup)
```

## Notes

- Since Shapiro-Wilk indicated that `Age` and `Fare` are not normally distributed, **non-parametric tests** (Mann-Whitney U, Kruskal-Wallis) were prioritized for numeric comparisons.
- Parametric tests (t-test, ANOVA) were also used for robustness checks.
- Cramer's V effect sizes support that the relationships are not only statistically significant but also practically meaningful.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
