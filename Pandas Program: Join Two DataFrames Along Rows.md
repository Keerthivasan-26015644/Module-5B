# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```
import os
os.environ["OPENBLAS_NUM_THREADS"]='1'

import pandas as pd

student_data1 = {'Name': ['Ram', 'Sam'], 'Age': [20, 21]}
student_data2 = {'Name': ['Raj', 'Ravi'], 'Age': [22, 23]}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

df3 = pd.concat([df1, df2], axis=0)

print(df3)
```
## Output

<img width="135" height="147" alt="image" src="https://github.com/user-attachments/assets/74a51873-017a-4833-9ef0-06dfa1902f6f" />

## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
