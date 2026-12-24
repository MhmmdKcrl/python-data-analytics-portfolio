# Day 13 — NumPy and Python Practical Revision

This section contains two notebooks: focused NumPy exercises and a broader practical revision covering Python topics studied so far.

## Notebooks

### 1. NumPy Exercises
[Day 13 — NumPy Exercises](Notebooks/Day_13_NumPy_Exercises.ipynb)

Six exercises covering:
- Creating Boolean arrays and one-dimensional arrays with NumPy.
- Filtering values with Boolean indexing.
- Selecting and replacing array elements.
- Reshaping arrays and updating matrix elements.
- Generating random 2D arrays and selecting rows and columns with slicing.
- Writing a function to identify prime numbers and store them in a NumPy array.

### 2. Python — 15 Practical Exercises
[Day 13 — Python 15 Practical Exercises](Notebooks/Day_13_Python_15_Practical_Exercises.ipynb)

Fifteen practical tasks revisiting:
- Conditional statements and salary/exam-result classification.
- `for` and `while` loops, accumulation, and sales calculations.
- Functions, parameters, return values, and basic number checks.
- Exception handling with `ValueError`, `ZeroDivisionError`, and `IndexError`.
- NumPy aggregation, filtering, and vectorized calculations.
- A final supermarket sales analysis using a 2D NumPy array, loops, a function, and exception handling.

## Review Notes

The notebooks are preserved as submitted. The following points are worth revisiting while reviewing the solutions:

### NumPy notebook
1. **Task 3 — range:** `np.arange(1, 10)` generates values from 1 through 9; to include 10, use `np.arange(1, 11)`.
2. **Task 3 — independent arrays:** `numbers_b = numbers_a` does not create a separate array; both variables refer to the same array. Use `.copy()` if the original array should remain unchanged.
3. **Task 6 — return value:** the task asks the function to return an array, but the current function prints it. Returning the array with `return arr` makes it reusable.
4. **Task 6 — data type:** starting with `np.array([])` creates a floating-point array, so the prime numbers are displayed as floats. This does not change which numbers are found.

### 15 practical exercises
1. **Task 1 — salary boundaries:** the 500 AZN boundary is currently classified as low salary. Confirm whether the intended 500–1000 interval includes both endpoints.
2. **Task 2 — exam boundaries:** the conditions use `>` rather than inclusive lower bounds. As written, 90 is classified as “Yaxşı”, 70 as “Kafi”, and 50 as “Kəsildi”. The stated intervals imply checking 90, 70, and 50 as included boundaries.
3. **Task 11 — list indexes:** Python accepts negative indexes, so values such as `-1` select elements from the end instead of raising `IndexError`. Add an explicit range check if only indexes from 0 to 4 should be accepted.
4. **Task 15 — array dimensions:** `sales.ndim` returns the number of dimensions (2), not the shape or total number of elements. Use `sales.shape` for `(4, 3)` and `sales.size` for 12 elements.
5. **Task 15 — index validation:** as in Task 11, negative indexes are valid in NumPy too. Validate the index explicitly if negative indexes should be rejected.

## Topics and Tools

- Python: conditionals, loops, functions, lists, and exception handling
- NumPy: array creation, slicing, Boolean indexing, aggregation, and vectorized operations
- Google Colab / Jupyter Notebook
