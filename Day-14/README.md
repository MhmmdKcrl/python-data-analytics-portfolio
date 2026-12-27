# Day 14 — Pandas Fundamentals and Data Analysis

This section introduces the Pandas library and applies it to structured data using Series and DataFrames.

## Notebook

[Day 14 — Pandas Classwork](Notebooks/Day_14_Pandas_Classwork.ipynb)

## Topics Covered

- Importing NumPy and Pandas.
- Reviewing NumPy array operations and descriptive statistics.
- Creating Pandas Series and assigning custom indexes.
- Calculating Series statistics with `.mean()`, `.max()`, and `.min()`.
- Creating DataFrames from dictionaries.
- Exploring datasets with `.head()`, `.tail()`, `.info()`, and `.describe()`.
- Selecting one or multiple columns.
- Filtering rows using comparison operators and Boolean conditions.
- Performing basic sales analysis with aggregation and filtering.

## Practical Work

The notebook contains four tasks:

1. **NumPy sales array:** calculate total, mean, minimum, maximum, median, filtered values, replacements, scaled values, and standard deviation.
2. **Pandas Series:** create a score Series with student names as its index, calculate summary statistics, and filter scores above 80.
3. **Pandas DataFrame:** create an employee dataset, inspect its structure, select columns, calculate salary statistics, and filter employees by department, age, and salary.
4. **Mini data analysis project:** analyze product sales by city, including summary statistics and filters based on sales and quantity.

## Review Notes

The notebook is preserved as submitted. The following points are worth revisiting:

1. **Task 1 — median:** the code uses `np.mean(sales)` for the median calculation. Use `np.median(sales)` to calculate the actual median.
2. **Task 1 — modified array:** `sales[sales > 300] = 0` changes the original array. The subsequent standard deviation is therefore calculated from the modified values. If the intention is to calculate it from the original sales, calculate it before replacing values or keep a copy.
3. **Task 4 — quantity condition:** the task asks for `Quantity > 2`, while the final filter uses `Quantity >= 2`. Use `>` if the task wording is the intended condition.

## Tools

- Python
- Pandas
- NumPy
- Google Colab / Jupyter Notebook
