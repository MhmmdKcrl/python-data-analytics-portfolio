# Day 11 – Python Error Handling

This day focuses on handling errors and preventing programs from stopping unexpectedly when they receive invalid input or encounter runtime problems. The exercises cover common Python exceptions, structured exception handling, and raising custom errors.

## Topics Covered

- Using `try` and `except` to handle runtime errors.
- Handling `ValueError` when converting user input.
- Handling `ZeroDivisionError` during division.
- Handling `IndexError` when accessing list elements.
- Handling `KeyError` when accessing dictionary keys.
- Using `else` when no exception occurs.
- Using `finally` for code that should always execute.
- Raising exceptions manually with `raise`.
- Validating user input and checking conditions before continuing.
- Combining error handling with loops, strings, lists, and calculations.

## Notebooks

| Notebook | Contents |
|---|---|
| [Error Handling – Classwork](Notebooks/Day_11_Error_Handling_Classwork.ipynb) | 6 exercises covering input conversion, division, list indexing, dictionary keys, average calculation, and custom validation. |
| [Error Handling – Additional Exercises](Notebooks/Day_11_Error_Handling_Additional_Exercises.ipynb) | 2 additional exercises: password validation and perfect-number checking. |

## Practical Exercise Summary

### Classwork – 6 Exercises

1. Validate age input and handle `ValueError`.
2. Divide two numbers and handle `ValueError` and `ZeroDivisionError`.
3. Retrieve a fruit from a list by index and handle `ValueError` and `IndexError`.
4. Retrieve a student value from a dictionary and handle `KeyError`.
5. Calculate the average of three subject scores using `try`, `except`, `else`, and `finally`.
6. Validate a product quantity and raise `ValueError` if the entered quantity is negative.

### Additional Exercises – 2 Exercises

1. Validate a password based on uppercase letters, lowercase letters, digits, and a length between 8 and 16 characters.
2. Check whether a positive integer is a perfect number by summing its positive divisors, excluding itself.

## Review Notes

The notebooks are preserved as submitted. The following details are useful when reviewing the solutions:

1. **Negative list indexes in Classwork Task 3:** Python accepts negative indexes, so values such as `-1` return elements from the end of the list. If the task should accept only indexes from 0 to 3, add an explicit range check.
2. **Custom error message in Classwork Task 6:** The code raises `ValueError` without a message. The exception is handled correctly, but adding a message to `raise ValueError(...)` can make the reason clearer.
3. **Broad exception handling in the additional notebook:** Both additional exercises use `except Exception`. This catches many unrelated errors too. Prefer catching the expected exception types, such as `ValueError`, where possible.
4. **Password validation order:** The password checks length before checking character types. This is a valid approach and means the first failed condition determines the displayed error.
5. **Perfect-number validation:** The additional exercise correctly rejects non-positive input before checking divisors. The divisor loop excludes the number itself, as required by the definition of a perfect number.

## Skills Practiced

These exercises strengthen the ability to anticipate invalid input, handle common runtime exceptions, guide users with meaningful error messages, validate data, and keep programs running in a controlled way.
