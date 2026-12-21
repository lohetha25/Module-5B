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

*AI-assisted reference solution for learning and practice.*

```python
import pandas as pd

student_data1 = {"name": ["Student A", "Student B"], "marks": [80, 86]}
student_data2 = {"name": ["Student C", "Student D"], "marks": [91, 78]}
df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)
combined = pd.concat([df1, df2], axis=0, ignore_index=True)
print(combined)
```

## Output

```text
        name  marks
0  Student A     80
1  Student B     86
2  Student C     91
3  Student D     78
```

## Result

Concatenation stacks the rows of the second DataFrame below the first and resets the index. Requires the relevant NumPy or Pandas package.
