# Python Final Exam

A final practical exam covering the Python programming and data analysis topics studied throughout the module. The notebook contains 15 questions, progressing from Python fundamentals to NumPy and Pandas.

## Topics Covered

| Questions | Topic | Main Concepts |
|---|---|---|
| 1–6 | Python Fundamentals | Variables, data types, `type()`, `for` and `while` loops, conditions, counting, prime numbers, and factorials |
| 7–9 | List Operations | Iteration, filtering, adding and removing elements, sorting, reversing, and basic calculations |
| 10–11 | Functions and Error Handling | User-defined functions, parameters, return values, `try` / `except`, and handling common input errors |
| 12–13 | NumPy | Arrays, sum, mean, minimum and maximum values, Boolean indexing, array size, and standard deviation |
| 14 | Pandas | DataFrame inspection, descriptive statistics, column selection, filtering, sorting, `value_counts()`, and `groupby()` |
| 15 | Dictionaries and Loops | Dictionary iteration with `items()` and conditional filtering |

## Exam Questions

The notebook includes 15 questions:

1. Create variables and inspect their data types.
2. Find numbers divisible by 3 between 1 and 100.
3. Count even and odd numbers among 10 user inputs.
4. Determine whether an entered integer is prime.
5. Calculate a number's factorial using a `for` loop.
6. Calculate the sum of numbers from 1 to 50 using a `while` loop.
7. Create a new list containing values greater than 30.
8. Add, remove, sort, and reverse list elements.
9. Calculate the sum, average, maximum, and minimum of a list.
10. Create a function that returns the sum of two numbers.
11. Divide two user-provided numbers and handle possible errors.
12. Calculate aggregate statistics for a NumPy array.
13. Filter temperatures above 25 and calculate their count and standard deviation.
14. Perform multiple analysis operations on employee data using Pandas.
15. Display the names and scores of students scoring above 80 using a dictionary, `for`, and `if`.

## Files

- [Python Final Exam Notebook](Notebooks/Python_Final_Exam.ipynb)

## Notes

- The original exam notebook is preserved without changing its questions or submitted solutions.
- In Question 14, the prompt provides an inline Python dictionary, while the solution reads `/content/Pandas_Imtahan_Dataset.xlsx`. That Excel file is not included in this folder, so it must be available in the Google Colab session for the current solution to run.
- During review, Question 3's solution was found to check the loop counter rather than the entered number when counting even and odd values. Question 4 also needs explicit handling for values below 2 to classify prime numbers correctly. These observations are documented for review; the original exam answers remain unchanged.

## Tools

- Python
- NumPy
- Pandas
- Google Colab
- Jupyter Notebook

---

*This final exam summarizes the practical Python and data analysis skills developed during the training module.*
