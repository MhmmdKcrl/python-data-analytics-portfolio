# Day 09 – Python Tuples, Sets, and Dictionaries

This day introduces three important Python data structures: tuples, sets, and dictionaries. The exercises focus on storing collections, accessing and updating values, comparing groups, and working with nested data.

## Topics Covered

- Creating tuples and accessing elements using positive and negative indexing.
- Using tuple methods such as `count()`.
- Creating sets and removing duplicate values from collections.
- Adding elements to a set with `add()`.
- Comparing sets with intersection (`&` / `intersection()`), difference (`-`), and union (`|`).
- Finding unique values and counting distinct items.
- Creating dictionaries with key-value pairs.
- Accessing and updating dictionary values and adding new keys.
- Using `get()` to safely retrieve values with a default.
- Exploring dictionary views with `keys()`, `values()`, and `items()`.
- Iterating through dictionaries and filtering records with conditions.
- Creating and accessing nested dictionaries.
- Converting between Python dictionaries and JSON using `json.dumps()` and `json.loads()`.

## Notebook

| Notebook | Contents |
|---|---|
| [Tuple, Set, and Dictionary Classworks](Notebooks/Day_09_Tuple_Set_Dictionary_Classworks.ipynb) | 16 exercises: 8 tuple/set tasks and 8 dictionary tasks, from basic data access to nested dictionaries and JSON conversion. |

## Practical Exercise Summary

### Part 1 – Tuples and Sets

Eight exercises practice:
- Creating a tuple of weekdays and accessing its first and last elements.
- Counting occurrences of a value with `count()`.
- Removing duplicate city names using a set.
- Adding a new item to a set.
- Comparing student groups to find common, first-group-only, and all unique members.
- Removing duplicate sales codes and counting unique codes.
- Calculating minimum, maximum, sum, and occurrence counts for tuple values.
- Comparing event attendee email sets.

### Part 2 – Dictionaries

Eight exercises practice:
- Creating a personal profile dictionary and accessing values.
- Updating an existing value and adding a new key.
- Retrieving a missing key with `get()` and a default message.
- Displaying dictionary keys, values, and key-value pairs.
- Storing student records in a nested dictionary.
- Iterating through employee records and filtering by salary.
- Managing a store inventory with nested dictionaries.
- Filtering products by price and converting dictionary data to JSON and back.

## Review Notes

The notebook is preserved as submitted. The following details are useful when reviewing the solutions:

1. **Weekday tuple order:** The first task asks for five weekdays. The tuple contains five valid weekdays, but they are not in calendar order. Consider arranging them Monday through Friday for readability.
2. **Dictionary update value:** Task 2 asks to change the student's score from 85 to 95, but the submitted code changes it to 90. The update operation is correct; the assigned value does not match the instruction.
3. **Set ordering:** Converting a list to a set removes duplicates, but sets do not guarantee the original list order. If preserving order matters, a different approach is needed.
4. **Default message:** Task 3 specifies the default text `"Məlumat yoxdur"`, while the code uses `"Melumat tapilmadi"`. The use of `get()` is correct, but the message differs from the prompt.
5. **Employee listing:** Task 6 asks to display all employees and also show those earning more than 1000. The current code displays only employees whose salary is above 1000. A separate print statement can display every employee before applying the filter.
6. **Inventory update:** Task 7 asks to update a product's stock, but the code changes the Mouse price from 25 to 30. The nested dictionary access is valid; the field being updated should be `stock`.
7. **JSON filtering:** In Task 8, the code prints every product name and prints the price only when it exceeds 100. If the intention is to display only products above 100 AZN, put both the name and price output inside the condition.
8. **Dictionary variable name:** The variable name `dict` is used in Tasks 2–4. It works, but it shadows Python's built-in `dict` type. Names such as `student` or `product` are clearer.

## Skills Practiced

These exercises strengthen the ability to select appropriate data structures, compare and deduplicate collections, organize records with dictionaries, filter nested data, and exchange structured information using JSON.
