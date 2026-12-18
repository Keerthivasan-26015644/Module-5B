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
```
import os
os.environ["OPENBLAS_NUM_THREADS"]='1'

import numpy as np

a = np.array(eval(input("Enter array: ")))
b = np.array(eval(input("Enter new column: ")))

a = np.delete(a, 1, axis=1)
a = np.insert(a, 1, b, axis=1)

print(a)
```
## Output

<img width="505" height="192" alt="image" src="https://github.com/user-attachments/assets/f6024b65-4e28-4aff-b9e0-6ddc97989e48" />

## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
