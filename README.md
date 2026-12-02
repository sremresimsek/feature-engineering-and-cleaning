# Feature Engineering & Data Cleaning

**Python · pandas · NumPy · Jupyter Notebook**

These are the data-cleaning notebooks I worked on while practicing missing-value treatment and data consistency checks with pandas.

## Projects

### ☕ Cafe Sales

[View notebook](missing_data_study/cafe_sales/cafe_sales_cleaning.ipynb)

I worked with a deliberately messy cafe transaction dataset and practiced:
- Converting numeric columns with inconsistent text values
- Filling some missing fields using quantity, price and total relationships
- Checking invalid values and inconsistent totals
- Handling missing categorical values

### 🚢 Titanic

[View notebook](missing_data_study/titanic/titanic_cleaning.ipynb)

I compared different strategies for handling missing data, including row removal, mean/median age imputation and categorical imputation.

## Running the notebooks

```bash
python -m venv .venv
# Activate the environment
python -m pip install -r requirements.txt
python -m jupyter notebook
```

The CSV files are not included. Download the datasets and put them next to the notebooks using the filenames in [DATA_SOURCES.md](DATA_SOURCES.md). The Cafe Sales notebook can also export a cleaned CSV locally.

These are hands-on learning exercises rather than a packaged preprocessing application.
