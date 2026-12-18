# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import os
os.environ["OPENBLAS_NUM_THREADS"]='1'

import numpy as np

a = np.array(eval(input("Enter array: ")))

b = np.sort(a, axis=0)

print("Original array:")
print(a)

print("Sorted array:")
print(b)
```
## Output

<img width="387" height="285" alt="image" src="https://github.com/user-attachments/assets/3a3d5e08-6760-4f52-afb4-9338651989ee" />

## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
