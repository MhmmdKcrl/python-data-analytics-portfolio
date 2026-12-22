# Day 10 – Python Functions

This day introduces user-defined functions and the role they play in organizing reusable Python code. The exercises focus on defining functions, passing arguments, returning results, and combining functions with conditions, loops, and lists.

## Topics Covered

- Defining functions with the 'def' keyword.
- Calling functions and passing arguments.
- Using parameters to receive input values.
- Returning values with 'return'.
- Understanding the difference between 'print()' and 'return'.
- Applying conditional statements inside functions.
- Iterating through strings and lists inside functions.
- Performing calculations and returning results.
- Understanding basic function concepts through a multiple-choice review test.

## Notebook

| Notebook | Contents |
|---|---|
| [Functions – Classwork and Review Test](Notebooks/Day_10_Python_Functions.ipynb) | 8 practical exercises and a 10-question multiple-choice test covering function fundamentals. |

## Practical Exercise Summary

The eight exercises practice:

1. Creating a greeting function that accepts a name.
2. Multiplying two numbers and returning the result.
3. Checking whether a person is an adult based on age.
4. Finding the smallest number in a list using iteration.
5. Counting the characters in a word.
6. Calculating the arithmetic mean of a list of numbers.
7. Classifying a number as positive, negative, or zero.
8. Calculating a product's discounted price from its original price and discount percentage.

The review test checks knowledge of function definition, function calls, parameters, arguments, return values, default parameters, and modules.

## Review Notes

The notebook is preserved as submitted. The following details are useful when reviewing the solutions:

1. **Empty list in Task 4:** The function starts by accessing 'ededler[0]'. This works for a non-empty list, but an empty list raises an 'IndexError'. Consider checking whether the list contains elements before accessing the first one.
2. **Empty list in Task 6:** The function divides the sum by the number of elements. An empty list makes the element count zero and raises a 'ZeroDivisionError'. A non-empty-list check would make the function more robust.
3. **Discount validation in Task 8:** The calculation is correct for ordinary prices and discount percentages. As an optional improvement, validate that the price is not negative and the discount is between 0 and 100.
4. **Character count in Task 5:** The loop counts every character, including spaces. This is appropriate for character length; if the intention is to count letters only, spaces would need to be excluded.

## Skills Practiced

These exercises build a foundation for writing reusable code, separating a problem into smaller tasks, passing data into functions, returning calculated results, and combining functions with basic Python logic and collections.
