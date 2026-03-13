# IBM HR Attrition EDA

Exploratory Data Analysis on the IBM HR Analytics Employee Attrition dataset using Python and Pandas.

## Objective
Identify the key factors driving employee attrition across departments, roles, and working conditions.

## Dataset
- Source: [IBM HR Analytics - Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
- 1,470 employee records, 35 features

## Tools Used
- Python, Pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook

## Key Findings
- **Dataset is imbalanced** — ~84% of employees did not leave
- **Sales Representatives** had the highest attrition rate by job role
- **Sales department** led attrition across all departments
- **Overtime workers** earn less on average and leave significantly faster
- **Monthly Income, Job Level, and Total Working Years** are strongly correlated — seniority drives pay
- **Job Satisfaction** showed no strong correlation with attrition
- **Work-life balance** reduces attrition up to a point, but reverses at the highest level
- **Distance from home** has a mild positive relationship with attrition — longer commutes compound burnout

## Main Insight
Attrition is not driven by a single factor. Employees most likely to leave share a profile: **low pay + mandatory overtime + long commute**, particularly concentrated in Sales roles.

## Project Structure
```
hr-attrition-eda/
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── notebooks/
│   └── hr_attrition_eda.ipynb
└── README.md
```

## How to Run
1. Clone the repo
2. Install dependencies: `pip install pandas numpy matplotlib seaborn jupyter`
3. Open `notebooks/hr_attrition_eda.ipynb` in Jupyter
