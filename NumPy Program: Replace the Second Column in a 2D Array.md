# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program

*AI-assisted reference solution for learning and practice.*

```python
import numpy as np

rows = int(input("Number of rows: "))
cols = int(input("Number of columns: "))
values = list(map(int, input("Enter elements: ").split()))
array = np.array(values).reshape(rows, cols)
new_column = np.array(list(map(int, input("New column: ").split())))
reduced = np.delete(array, 1, axis=1)
updated = np.insert(reduced, 1, new_column, axis=1)
print("Updated array:")
print(updated)
```

## Output

```text
Number of rows: 3
Number of columns: 3
Enter elements: 1 2 3 4 5 6 7 8 9
New column: 20 50 80
Updated array:
[[ 1 20  3]
 [ 4 50  6]
 [ 7 80  9]]
```

## Result

Deleting and then inserting at column index 1 replaces the second column while preserving the others. Requires the relevant NumPy or Pandas package. The example assumes valid integer input and matching dimensions. The input must contain at least two columns and the replacement must contain one value per row.
