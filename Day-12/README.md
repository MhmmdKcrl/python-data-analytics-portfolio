# Day 12 – NumPy: Sales Analysis

This day introduces **NumPy**, a Python library for numerical computing. The mini-project uses a store's daily sales data to practice creating and analysing arrays, performing calculations, filtering values, and reshaping data.

## Topics Covered

- Importing NumPy with the `np` alias.
- Creating NumPy arrays with `np.array()`.
- Calculating totals and averages with `np.sum()` and `np.mean()`.
- Finding the positions of minimum and maximum values with `np.argmin()` and `np.argmax()`.
- Filtering array elements with Boolean indexing.
- Applying vectorized arithmetic operations to increase values by a percentage.
- Reshaping arrays into matrices with `reshape()`.
- Inspecting array dimensions and shape with `ndim` and `shape`.
- Calculating the median with `np.median()`.
- Counting filtered elements with `size`.

## Notebook

| Notebook | Contents |
|---|---|
| [NumPy – Store Sales Analysis](Notebooks/Day_12_NumPy_Store_Sales_Analysis.ipynb) | A mini-project with 10 tasks and a bonus exercise using 10 days of store sales data. |

## Practical Exercise Summary

The notebook uses the following daily sales array:

```python
daily_sales = np.array([250, 320, 180, 450, 500, 275, 600, 150, 390, 700])
```

The exercises cover:

1. Creating and displaying the sales array.
2. Calculating total sales across 10 days.
3. Finding the average daily sales.
4. Identifying the indexes of the highest and lowest sales.
5. Selecting sales greater than 300.
6. Selecting sales equal to or below 250.
7. Calculating sales after a 15% increase.
8. Reshaping the array into a 2×5 matrix.
9. Checking the matrix shape and number of dimensions.
10. Calculating the median sales value.
11. **Bonus:** Selecting days above the average and counting them.

## Review Notes

The notebook is preserved as submitted. The following details are worth revisiting:

1. **Task 6 – Boundary condition:** The instruction asks for values equal to or below 250, but the submitted condition is `daily_sales < 250`. Use `daily_sales <= 250` to include the value 250.
2. **Task 9 – Matrix attributes:** The code displays `daily_sales.shape` and `daily_sales.ndim` before storing the reshaped array. These therefore describe the original one-dimensional array. To inspect the matrix, assign the reshaped result to a variable (for example, `sales_matrix`) and check `sales_matrix.shape` and `sales_matrix.ndim`.
3. **Task 4 – Index versus day number:** `np.argmax()` and `np.argmin()` return zero-based indexes. If reporting human-readable day numbers, add 1 to each index.

## Skills Practiced

This mini-project develops foundational numerical analysis skills with NumPy, including array creation, aggregation, filtering, vectorized calculations, reshaping, and basic statistical summaries.
