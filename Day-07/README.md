# Day 07 – Practical Python Exercises

This notebook contains 30 practical Python exercises reviewing the topics covered during the first six learning days. The tasks progress from basic calculations and conditional logic to loops, number problems, and everyday scenarios.

## Topics Covered

- Variables, data types, and type conversion
- User input and output with `input()` and `print()`
- Arithmetic and comparison operators
- Conditional statements: `if`, `elif`, and `else`
- `for` and `while` loops
- Loop control with `break`
- Counters and accumulator variables
- Strings, `split()`, and lists
- Finding values with `max()`
- Problem solving through practical scenarios

## Practical Exercises

| Exercise range | Main practice |
|---|---|
| 1–5 | Geometry, average speed, and age calculations |
| 6–9 | Even/odd checks, temperature classification, circle calculations, and exam grading |
| 10–12 | Summation, multiplication table, and finding the largest of five numbers |
| 13–20 | Countdown, number classification, calculator, prime check, password attempts, digit sum, Fibonacci sequence, and guessing game |
| 21–30 | Shopping discounts, taxi fares, ATM balance, pizza orders, electricity costs, step goals, cinema tickets, fuel costs, phone balance, and monthly savings |

## Notebook

- [Day_07_Practical_Exercises.ipynb](Notebooks/Day_07_Practical_Exercises.ipynb) – all 30 task descriptions, Python solutions, and sample outputs in a Google Colab notebook.

## Review Notes

The notebook contains the submitted practice solutions. The following edge cases are worth revisiting:

- **Task 9 – Exam grading:** The conditions use strict comparisons such as `> 90` and `> 70`, so boundary scores (90, 70, and 50) do not fall into the intended inclusive ranges.
- **Task 12 – Largest number:** The code takes up to the first five entered values. It does not verify that exactly five numbers were provided.
- **Task 14 – Positive, negative, and zero:** The code processes up to the first ten values but does not verify that exactly ten numbers were entered.
- **Task 16 – Prime number:** Values below 2, including 1, 0, and negative numbers, should be identified as not prime.
- **Task 23 – ATM:** A negative withdrawal amount is currently accepted and would increase the displayed balance.
- **Task 29 – Phone balance:** A negative call cost is currently accepted and would increase the balance. The input should also allow decimal amounts if costs can include qəpik.

Tasks 7 and 11 now match their stated requirements: the temperature condition uses the correct threshold, and the multiplication table is generated from 1 to 10.

## Tools

- Python
- Google Colab
- Jupyter Notebook
