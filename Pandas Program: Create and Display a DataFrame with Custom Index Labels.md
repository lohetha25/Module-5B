# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

---

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

---

## 💻 Program

*AI-assisted reference solution for learning and practice.*

```python
import pandas as pd
import numpy as np

exam_data = {
    "name": ["Student A", "Student B", "Student C"],
    "score": [14.0, np.nan, 18.0],
    "attempts": [1, 2, 1],
    "qualify": ["yes", "no", "yes"]
}
labels = ["p", "q", "r"]
df = pd.DataFrame(exam_data, index=labels)
print(df)
```

## Output

```text
        name  score  attempts qualify
p  Student A   14.0         1     yes
q  Student B    NaN         2      no
r  Student C   18.0         1     yes
```

## Result

Custom labels identify rows; NaN is used for a missing score. Requires the relevant NumPy or Pandas package.
