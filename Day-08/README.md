# Day 08 – Python Lists and List Methods

This day introduces Python lists and common operations for creating, accessing, modifying, sorting, and analyzing collections of values. The practical work also combines lists with `for` loops and conditional statements.

## Topics Covered

- Creating lists and accessing elements by index, including negative indexing.
- List methods: `append()`, `extend()`, `insert()`, `remove()`, `pop()`, `sort()`, and `reverse()`.
- List slicing to retrieve selected ranges of elements.
- Using `len()`, `count()`, `max()`, `min()`, and `sum()`.
- Iterating through lists with `for`.
- Filtering values with `if` and `elif`.
- Creating new lists to separate or collect values.
- Removing duplicate values and sorting results.
- Calculating counts, totals, maximums, minimums, and averages.
- Combining list operations in practical, multi-step exercises.

## Notebooks

| Notebook | Contents |
|---|---|
| [List Operations and Methods](Notebooks/Day_08_List_Operations_and_Methods.ipynb) | 12 practical exercises covering list creation, indexing, adding/removing elements, sorting, reversing, slicing, and list length. |
| [List Homework Exercises](Notebooks/Day_08_List_Homework_Exercises.ipynb) | 15 exercises divided into easy, intermediate, and more challenging levels. Includes filtering, grouping, duplicate removal, sales analysis, salary averages, and social media metrics. |
| [List Exercises – Part 2](Notebooks/Day_08_List_Exercises_Part_2.ipynb) | Additional practice combining list operations, duplicate handling, filtering, sorting, and basic numerical analysis. |
| [Additional List Methods Tasks](Notebooks/Day_08_Additional_List_Methods_Tasks.ipynb) | 5 exercises using list methods in shopping lists, scores, followers, food orders, and movie collections. |

## Practical Exercise Summary

### Notebook 1 – List Operations and Methods

The 12 exercises practice:
- Creating and displaying fruit and student lists.
- Accessing the first and last elements.
- Adding one or multiple elements with `append()` and `extend()`.
- Inserting an item at a specified index.
- Removing an item with `remove()` and the last item with `pop()`.
- Sorting values in ascending and descending order.
- Reversing a list, counting its elements, and using slicing.
- Completing a small product-list exercise using several methods together.

### Notebook 2 – Homework

The 15 exercises are grouped by difficulty:

- **Easy:** positive numbers, separating even and odd values, filtering names by length, collecting values above a threshold, and removing zeros.
- **Intermediate:** pass/fail classification, grouping products by price, removing duplicate names, summing selected sales, and classifying positive, negative, and zero values.
- **More challenging:** filtering passwords by length, ranking high scores, analyzing a shopping basket, calculating salary averages, and examining social media views.

### Notebook 3 – Additional List Practice

The additional exercises reinforce:
- Removing repeated sales values.
- Reversing and analyzing a sales list.
- Filtering values below a threshold.
- Creating a list of even or positive numbers.
- Removing duplicate values with list methods.

### Notebook 4 – Additional List Methods Tasks

Five practical exercises cover:
- Updating a shopping list with `append()`, `extend()`, `remove()`, and `insert()`.
- Removing a score, adding a new score, sorting in both directions, and using `pop()` and slicing.
- Updating a followers list and extracting its first and last elements.
- Modifying a food-order list with several list methods.
- Adding, removing, inserting, sorting, reversing, and slicing a movie list.

## Review Notes

The notebooks are preserved as submitted. The following points are worth remembering when reviewing the solutions:

1. **Removing items while iterating:** Calling `remove()` on the same list inside a `for` loop can cause elements to be skipped because the list indexes shift. A safer beginner-friendly approach is to build a new list containing only the values that should remain.
2. **Strict versus inclusive conditions:** In Homework Exercise 7, the `else` branch groups every value that is not below 100, which means values equal to 100 would also be classified in that group. If the requirement is strictly greater than 100, use `elif i > 100`; if it means 100 or more, the current condition is appropriate.
3. **Social media views:** Homework Exercise 15 asks for values greater than 500, but the current `else` branch also includes values equal to 500. Use `i > 500` for the stated requirement.
4. **Duplicate removal:** In the first task of Part 2, two specific values are removed once each. This works for the supplied data, but it is not a general method for removing every duplicate from an arbitrary list.
5. **Reverse is not descending sort:** `reverse()` reverses the current order; it does not sort values from largest to smallest. Use `sort(reverse=True)` when numerical descending order is required.
6. **Top three values:** In Part 2, the list is sorted in ascending order before taking the last three elements. The selected values are the three largest, but they remain in ascending order in the displayed slice.
7. **Additional Task 2:** After sorting the scores in descending order, `pop()` removes the last (smallest) score. The subsequent `scores[:3]` therefore displays the three highest scores in descending order, as intended.
8. **Additional Task 5:** The notebook sorts the movie names alphabetically and then reverses the list. This produces reverse alphabetical order; `reverse()` itself does not perform sorting.

## Skills Practiced

By completing these exercises, I practiced managing collections of data, filtering and grouping values, applying list methods, and calculating simple metrics using Python. These are foundational skills for later work with data structures and data analysis libraries such as pandas.
