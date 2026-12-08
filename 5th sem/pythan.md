## UNIT 4

### Q1. Define Pandas DataFrame and explain how to create it with suitable examples. (8 Marks)

#### 1. Definition

* A **Pandas DataFrame** is a **2-dimensional (2D), size-mutable, heterogeneous tabular data structure** with **labeled axes (rows and columns)**.
* It is similar to an **Excel spreadsheet**, a **SQL table**, or a **dictionary of Pandas Series objects** sharing the same row index.
* **Three Core Components of a DataFrame:**
1. **Data**: The actual values stored inside the cells (can hold different data types like `int`, `float`, `string`, `bool` in different columns).
2. **Rows (Index)**: Labeled row identifiers (`0, 1, 2...` by default, or custom labels).
3. **Columns**: Labeled column headers identifying each variable/feature.



---

#### 2. Syntax of `pd.DataFrame()`

```
pandas.DataFrame(data, index=None, columns=None, dtype=None)

```

* **`data`**: Input data (Dictionary, List of Lists, NumPy Array, Series, or another DataFrame).
* **`index`**: Custom labels for rows (optional).
* **`columns`**: Custom labels for columns (optional).
* **`dtype`**: Data type to force on columns (optional).

---

#### 3. Methods to Create a Pandas DataFrame

We can create a DataFrame in **four standard ways**:

##### Method 1: From a Dictionary of Lists (Most Common)

* Dictionary **keys** become **column names**, and **lists** become **column values** (all lists must have the same length).

###### Example

```python
import pandas as pd

data = {
    'Name': ['Aayush', 'Rahul', 'Priya'],
    'Dept': ['CSE', 'IT', 'CSE'],
    'Marks': [88, 82, 91]
}

df = pd.DataFrame(data)
print(df)

```

###### Output

```text
     Name Dept  Marks
0  Aayush  CSE     88
1   Rahul   IT     82
2   Priya  CSE     91

```

---

##### Method 2: From a List of Lists (2D List)

* Each inner list represents **one row** of the DataFrame; column names are passed via the `columns` parameter.

###### Example

```python
import pandas as pd

data = [
    ['Aayush', 'CSE', 88],
    ['Rahul', 'IT', 82],
    ['Priya', 'CSE', 91]
]

df = pd.DataFrame(data, columns=['Name', 'Dept', 'Marks'])
print(df)

```

###### Output

```text
     Name Dept  Marks
0  Aayush  CSE     88
1   Rahul   IT     82
2   Priya  CSE     91

```

---

##### Method 3: From a List of Dictionaries

* Each dictionary represents **one row**; keys automatically map to column names, and missing keys become **`NaN`**.

###### Example

```python
import pandas as pd

data = [
    {'Name': 'Aayush', 'Marks': 88},
    {'Name': 'Rahul', 'Dept': 'IT', 'Marks': 82}
]

df = pd.DataFrame(data)
print(df)

```

###### Output

```text
     Name  Marks Dept
0  Aayush     88  NaN
1   Rahul     82   IT

```

---

##### Method 4: From a NumPy 2D Array

* Converts numerical matrices directly into labeled tables for scientific and statistical analysis.

###### Example

```python
import pandas as pd
import numpy as np

arr = np.array([[10, 20], [30, 40], [50, 60]])
df = pd.DataFrame(arr, columns=['Col_A', 'Col_B'], index=['R1', 'R2', 'R3'])

print(df)

```

###### Output

```text
    Col_A  Col_B
R1     10     20
R2     30     40
R3     50     60

```

---

#### 4. Key Features of a DataFrame

* **Heterogeneous Columns:** Different columns can store different data types (`int`, `float`, `str`, `category`).
* **Size Mutable:** Rows and columns can be **inserted, updated, or deleted** dynamically.
* **Labeled Indexing:** Supports fast row/column access via **`.loc[]`** (label-based) and **`.iloc[]`** (position-based).
* **Built-in Missing Data Handling:** Automatically represents missing values as **`NaN`** and provides `.dropna()` / `.fillna()`.

---

#### 5. Conclusion

* A **Pandas DataFrame** is the foundational **2D labeled data structure** in Python for tabular data analysis.
* It can be easily constructed from **dictionaries**, **lists**, **NumPy arrays**, or external files (`read_csv()`), providing high flexibility for data cleaning, transformation, and statistical computation.

---
### Q2. Apply Functions on Pandas DataFrame (Element-wise, Row-wise, Column-wise) — Simple Exam Notes (8 Marks)

#### 1. What is Function Application in Pandas?

* Instead of writing slow `for` loops, Pandas lets us apply functions directly on a DataFrame in **3 ways**:
1. **Element-wise**: On **every single cell** (`map()` / `applymap()`).
2. **Column-wise (`axis=0`)**: Down **each column** vertically (`apply(..., axis=0)`).
3. **Row-wise (`axis=1`)**: Across **each row** horizontally (`apply(..., axis=1)`).



---

#### 2. Sample DataFrame (Used in All Examples)

```python
import pandas as pd

df = pd.DataFrame({
    'Math': [80, 90, 70],
    'Science': [85, 95, 75]
}, index=['Aayush', 'Rahul', 'Priya'])

print(df)

```

##### Output

```text
        Math  Science
Aayush    80       85
Rahul     90       95
Priya     70       75

```

---

#### 3. Element-Wise Function (`map()` / `applymap()`)

* Runs a function on **every single cell** one by one.
* **Note:** Use **`df.map()`** in new Pandas versions (`df.applymap()` in older versions).

##### Syntax

```python
df.map(function)

```

##### Example (Add 5 bonus marks to every cell)

```python
result = df.map(lambda x: x + 5)
print(result)

```

##### Output

```text
        Math  Science
Aayush    85       90
Rahul     95      100
Priya     75       80

```

---

#### 4. Column-Wise Function (`apply(..., axis=0)`)

* Passes **one full column at a time** to the function (moves **top to bottom**).
* **`axis=0`** is the **default** in `apply()`.

##### Syntax

```python
df.apply(function, axis=0)

```

##### Example (Find average marks of each subject)

```python
col_avg = df.apply(lambda col: col.mean(), axis=0)
print(col_avg)

```

##### Output

```text
Math       80.0
Science    85.0
dtype: float64

```

---

#### 5. Row-Wise Function (`apply(..., axis=1)`)

* Passes **one full row at a time** to the function (moves **left to right**).
* Used when we combine multiple columns of the **same row**.

##### Syntax

```python
df.apply(function, axis=1)

```

##### Example (Find Total marks of each student)

```python
df['Total'] = df.apply(lambda row: row['Math'] + row['Science'], axis=1)
print(df)

```

##### Output

```text
        Math  Science  Total
Aayush    80       85    165
Rahul     90       95    185
Priya     70       75    145

```

---

#### 6. Quick Memory Table (Last-Minute Revision)

| Type | Code | Direction | Best Use |
| --- | --- | --- | --- |
| **Element-wise** | **`df.map(func)`** | Cell by Cell | Change every value (e.g., `+5` marks) |
| **Column-wise** | **`df.apply(func, axis=0)`** | Top $\downarrow$ Bottom | Subject average, column max/min |
| **Row-wise** | **`df.apply(func, axis=1)`** | Left $\rightarrow$ Right | Student total, percentage |

---

#### 7. Conclusion

* Use **`map()`** for **single cells**, **`apply(axis=0)`** for **columns**, and **`apply(axis=1)`** for **rows**.
* This makes Pandas code **short, fast, and loop-free**.

 ---

 ### Q3. What is a Pandas Series? Explain its features with suitable examples. — Simple Exam Notes (8 Marks)

#### 1. What is a Pandas Series? (Definition)

* A **Pandas Series** is a **1-dimensional (1D) labeled list/array** that stores data of any type (`int`, `float`, `string`, `bool`).
* Think of it like **one single column of an Excel sheet**.
* **Two Main Parts:**
1. **Values**: The actual data (`[85, 90, 78]`).
2. **Index**: Labels given to each value (`['Math', 'Science', 'English']` or `0, 1, 2` by default).



---

#### 2. Syntax

```python
pd.Series(data, index=None)

```

---

#### 3. How to Create a Series (Simple Examples)

##### Example 1: From a List (With Custom Labels)

```python
import pandas as pd

marks = pd.Series([85, 90, 78], index=['Math', 'Science', 'English'])
print(marks)

```

##### Output

```text
Math       85
Science    90
English    78
dtype: int64

```

##### Example 2: From a Dictionary

* Dictionary **keys** become **Index**, and **values** become **Data**.

```python
data = {'Aayush': 88, 'Rahul': 82, 'Priya': 91}
s = pd.Series(data)
print(s)

```

##### Output

```text
Aayush    88
Rahul     82
Priya     91
dtype: int64

```

---

#### 4. Key Features of Pandas Series (Easy Points)

##### 1. Custom Index Labels

* We can access any item by its **label name** or **number position**.

```python
print(marks['Science'])   # Output: 90
print(marks[0])           # Output: 85

```

##### 2. Fast Math Without Loops (Vectorized Operations)

* Math operations apply to **all items at once** without using a `for` loop.

```python
print(marks + 5)          # Adds 5 bonus marks to all subjects

```

##### Output

```text
Math       90
Science    95
English    83
dtype: int64

```

##### 3. Auto Index Matching (Index Alignment)

* When adding two Series, Pandas automatically matches **same labels**; unmatched labels become **`NaN`**.

```python
s1 = pd.Series([10, 20], index=['A', 'B'])
s2 = pd.Series([30, 40], index=['B', 'C'])
print(s1 + s2)

```

##### Output

```text
A     NaN
B    50.0
C     NaN
dtype: float64

```

##### 4. Easy Missing Value Handling (`NaN`)

* Missing values are marked as **`NaN`** and can be fixed easily using **`.fillna()`**.

```python
s = pd.Series([10, None, 30])
print(s.fillna(0))        # Replaces None with 0

```

##### 5. Built-in Stats Functions

* Gives instant calculations like **`.mean()`**, **`.max()`**, **`.min()`**, and **`.sum()`**.

```python
print(marks.max())        # Output: 90
print(marks.mean())       # Output: 84.33

```

##### 6. Values Can Be Updated (Value Mutable)

* We can easily change any value inside a Series using its label.

```python
marks['Math'] = 95        # Updates Math marks to 95

```

---

#### 5. Quick Revision Table (Last-Minute Memory)

| Feature | Meaning in Simple Words | Example Code |
| --- | --- | --- |
| **1D Labeled Data** | Single column with custom names | `pd.Series([10, 20], index=['A', 'B'])` |
| **No-Loop Math** | Applies math to all items together | `s + 5` |
| **Auto Matching** | Matches labels while adding two Series | `s1 + s2` |
| **Missing Data** | Handles empty values (`NaN`) easily | `s.fillna(0)` |
| **Built-in Stats** | Instant max, min, average, sum | `s.mean()`, `s.max()` |

---

#### 6. Conclusion

* A **Pandas Series** is a **1D labeled column** that combines **custom labels**, **loop-free math**, and **easy data cleaning**.
* Multiple Series combine together to form a **Pandas DataFrame**.

### Q4. Explain Categorical Data in Pandas with a suitable example. (8 Marks)

#### 1. Introduction

* **Categorical Data** represents data grouped into **fixed categories** or **labels** instead of continuous numbers.
* It is best used when values repeat frequently in a dataset.
* In Pandas, it is handled using the **`category` data type**.
* **Common Examples:**
* **Gender:** Male, Female
* **Grades:** A, B, C
* **Colors:** Red, Blue, Green
* **Departments:** CSE, IT, Mechanical



---

#### 2. Creating Categorical Data (`pd.Categorical`)

* We create a categorical object directly using the **`pd.Categorical()`** function.

##### Syntax

```
pd.Categorical(data)

```

##### Example

```python
import pandas as pd

data = ['Red', 'Blue', 'Red', 'Green', 'Blue']
cat = pd.Categorical(data)

print(cat)

```

##### Output

```text
['Red', 'Blue', 'Red', 'Green', 'Blue']
Categories (3, object): ['Blue', 'Green', 'Red']

```

* Here, **`Blue`**, **`Green`**, and **`Red`** are stored as the **3 unique categories**.

---

#### 3. Categorical Data in a DataFrame (`astype`)

* We convert any existing DataFrame column into categorical data using **`astype('category')`**.

##### Example

```python
import pandas as pd

df = pd.DataFrame({
    'Name': ['Aayush', 'Rahul', 'Amit'],
    'Grade': ['A', 'B', 'A']
})

df['Grade'] = df['Grade'].astype('category')

print(df)
print(df['Grade'].dtype)

```

##### Output

```text
     Name Grade
0  Aayush     A
1   Rahul     B
2    Amit     A

category

```

---

#### 4. Ordered Categorical Data (`ordered=True`)

* Pandas allows categories to follow a **specific logical order** (e.g., Low < Medium < High) for sorting and comparison.

##### Example

```python
import pandas as pd

data = ['Low', 'High', 'Medium']

cat = pd.Categorical(
    data,
    categories=['Low', 'Medium', 'High'],
    ordered=True
)

print(cat)
print(cat.min())

```

##### Output

```text
['Low', 'High', 'Medium']
Categories (3, object): ['Low' < 'Medium' < 'High']

Low

```

---

#### 5. Important Categorical Properties (`.cat` Accessor)

* Pandas provides the **`.cat`** accessor to inspect internal category details:
* **`.cat.categories`**: Displays the list of unique categories.
* **`.cat.codes`**: Displays the **integer codes** (`0, 1, 2...`) assigned to each category internally.



##### Example

```python
print(df['Grade'].cat.categories)
print(df['Grade'].cat.codes)

```

---

#### 6. Advantages of Categorical Data

* **Memory Efficient:** Stores repeated strings as lightweight **integer codes** instead of heavy text objects.
* **Fast Execution:** Speeds up operations like **`groupby()`**, **sorting**, and **filtering**.
* **Data Validation:** Restricts values strictly to **predefined categories**, preventing invalid entries.
* **Logical Sorting:** Supports **custom order** (`ordered=True`) rather than default alphabetical sorting.

---

#### 7. Conclusion

* **Categorical Data** in Pandas organizes repeated values into **fixed groups** using the **`category`** dtype.
* It significantly **reduces memory usage**, **accelerates data analysis**, and supports **logical ordering**, making it essential for handling fields like grades, departments, and ratings.

---
### Q5. Explain Window Functions in Pandas with suitable examples. (8 Marks)

#### 1. Introduction

* **Window Functions** perform calculations across a **sliding or expanding subset (window)** of rows related to the current row.
* They are mainly used in ==yellow:time-series analysis==, ==yellow:financial trends==, and ==yellow:smoothing== noisy data== (e.g., moving averages).
* Unlike standard aggregations (which collapse data into a single value), window functions **return a value for every row** in the Series or DataFrame.

---

#### 2. Types of Window Functions in Pandas

Pandas provides **three main types** of window functions:

1. **Rolling Window (`.rolling()`)**: Fixed-size sliding window.
2. **Expanding Window (`.expanding()`)**: Cumulative window that grows from the start.
3. **Exponentially Weighted Window (`.ewm()`)**: Weighted window giving **more weight to recent values**.

---

#### 3. ndow FunctiRolling Wion (`.rolling()`)

* Computes statistics over a **fixed number of consecutive rows** (`window = k`).
* As the window slides down one row at a time, the oldest value drops out and the newest enters.

##### Syntax

```
df['col'].rolling(window=k).mean()

```

##### Example

```python
import pandas as pd

df = pd.DataFrame({'Sales': [10, 20, 30, 40, 50]})
df['Rolling_Mean'] = df['Sales'].rolling(window=3).mean()

print(df)

```

##### Output

```text
   Sales  Rolling_Mean
0     10           NaN
1     20           NaN
2     30          20.0
3     40          30.0
4     50          40.0

```

* Note: First `k - 1` rows return **`NaN`** because fewer than `3` values exist to fill the window.

---

#### 4. Expanding Window Function (`.expanding()`)

* Starts from the **first row** and **accumulates all previous rows** up to the current row (cumulative calculation).
* Useful for calculating **running totals** or **cumulative averages**.

##### Syntax

```
df['col'].expanding(min_periods=1).sum()

```

##### Example

```python
import pandas as pd

df = pd.DataFrame({'Sales': [10, 20, 30, 40]})
df['Cumulative_Sum'] = df['Sales'].expanding().sum()

print(df)

```

##### Output

```text
   Sales  Cumulative_Sum
0     10            10.0
1     20            30.0
2     30            60.0
3     40           100.0

```

---

#### 5. Exponentially Weighted Window (`.ewm()`)

* Assigns **higher weights to recent observations** and exponentially decreasing weights to older ones.
* Widely used in **stock price forecasting** and **signal smoothing**.

##### Syntax

```
df['col'].ewm(span=k).mean()
```

##### Example

```python
import pandas as pd

df = pd.DataFrame({'Price': [100, 110, 105, 120]})
df['EMA'] = df['Price'].ewm(span=2).mean()

print(df)

```

##### Output

```text
   Price         EMA
0    100  100.000000
1    110  107.500000
2    105  105.769231
3    120  115.375000

```

---

#### 6. Common Statistical Methods Used with Windows

All three window objects support standard statistical aggregations:

* **`.mean()`**: Moving / cumulative average
* **`.sum()`**: Rolling / running total
* **`.std()`** & **`.var()`**: Moving standard deviation and variance (volatility)
* **`.min()`** & **`.max()`**: Local minimum and maximum within the window
* **`.corr()`** & **`.cov()`**: Rolling correlation and covariance between two columns

---

#### 7. Quick Comparison (Exam Revision Table)

| Window Function | Window Size | Key Use Case |
| --- | --- | --- |
| **`.rolling(window=k)`** | **Fixed (`k` rows)** | Moving averages, short-term trends |
| **`.expanding()`** | **Growing (`1` to `i`)** | Cumulative sum, running average |
| **`.ewm(span=k)`** | **All rows (weighted)** | Stock prices, giving priority to recent data |

---

#### 8. Conclusion

* **Window Functions** in Pandas (**`.rolling()`**, **`.expanding()`**, and **`.ewm()`**) enable dynamic row-wise statistical calculations without collapsing the dataset.
* They are essential tools for **trend detection**, **noise smoothing**, and **time-series data analysis**.

---

### Q6. Explain how to load a CSV file into a Pandas DataFrame, add new columns, and use `groupby()` with suitable examples. (8 Marks)

#### 1. Introduction

* **Pandas** is the standard Python library for structured data manipulation using **DataFrames** (2D labeled tables).
* Real-world datasets are most commonly stored in **CSV (Comma-Separated Values)** files, which Pandas loads, transforms (by adding calculated columns), and summarizes (using `groupby()`).

---

#### 2. Loading a CSV File into a DataFrame (`pd.read_csv`)

* We load data from a `.csv` file into a DataFrame using the **`pd.read_csv()`** function.

##### Syntax

```python
df = pd.read_csv('file_path.csv', sep=',', header=0)

```

* **Important Parameters:**
* **`filepath_or_buffer`**: Path or URL of the CSV file.
* **`sep`**: Delimiter separating values (default is `','`).
* **`index_col`**: Column to set as row index.
* **`usecols`**: List of specific columns to load (saves memory).



##### Example

Suppose we have a file **`students.csv`**:

```text
Name,Dept,Marks
Aayush,CSE,85
Rahul,IT,78
Amit,CSE,92
Priya,IT,88

```

```python
import pandas as pd

# Load CSV into DataFrame
df = pd.read_csv('students.csv')

print(df)

```

##### Output

```text
     Name Dept  Marks
0  Aayush  CSE     85
1   Rahul   IT     78
2    Amit  CSE     92
3   Priya   IT     88

```

---

#### 3. Adding a New Column to a DataFrame

We can add new columns to an existing DataFrame in **three common ways**:

##### Method 1: Direct Assignment (Scalar or List)

* Assigns a single constant value or a list matching the row count.

```python
df['College'] = 'SSIPMT'

```

##### Method 2: Calculated Column (From Existing Columns)

* Performs vectorized arithmetic or conditional operations on existing columns.

```python
df['Percentage'] = (df['Marks'] / 100) * 100
df['Status'] = ['Pass' if m >= 80 else 'Average' for m in df['Marks']]

```

##### Method 3: Using `.insert()` (At a Specific Position)

* Inserts a column at an exact index position using **`df.insert(loc, column, value)`**.

```python
df.insert(1, 'Roll_No', [101, 102, 103, 104])
print(df)

```

##### Output

```text
     Name  Roll_No Dept  Marks College  Percentage   Status
0  Aayush      101  CSE     85  SSIPMT        85.0     Pass
1   Rahul      102   IT     78  SSIPMT        78.0  Average
2    Amit      103  CSE     92  SSIPMT        92.0     Pass
3   Priya      104   IT     88  SSIPMT        88.0     Pass

```

---

#### 4. Grouping Data using `groupby()`

* The **`groupby()`** function splits data into groups based on one or more column values and applies an aggregation function (`mean()`, `sum()`, `count()`, `max()`, `min()`).
* It follows the **Split – Apply – Combine** strategy:
1. **Split:** Divides the DataFrame into groups based on unique keys (e.g., `Dept`).
2. **Apply:** Computes a summary statistic independently for each group.
3. **Combine:** Merges the results into a clean summary table.



##### Syntax

```python
df.groupby('column_name')['target_column'].agg_function()

```

##### Example 1: Single Aggregation

```python
# Average marks per department
dept_avg = df.groupby('Dept')['Marks'].mean()
print(dept_avg)

```

##### Output

```text
Dept
CSE    88.5
IT     83.0
Name: Marks, dtype: float64

```

##### Example 2: Multiple Aggregations using `.agg()`

```python
summary = df.groupby('Dept')['Marks'].agg(['count', 'mean', 'max'])
print(summary)

```

##### Output

```text
      count  mean  max
Dept                  
CSE       2  88.5   92
IT        2  83.0   88

```

---

#### 5. Summary Table (Quick Exam Revision)

| Operation | Function / Syntax | Purpose |
| --- | --- | --- |
| **Load CSV** | **`pd.read_csv('file.csv')`** | Reads CSV data into a DataFrame |
| **Add Column** | **`df['New'] = ...`** or **`df.insert()`** | Appends or inserts new derived columns |
| **Group & Summarize** | **`df.groupby('Col').mean()`** | Splits data by category and aggregates |

---

#### 6. Conclusion

* **`pd.read_csv()`** provides fast ingestion of external tabular data, **column assignment / `.insert()**` enables feature creation, and **`groupby()`** simplifies category-wise statistical summarization using the **Split–Apply–Combine** workflow.

## notes

### [[Python Unit1 Fundamentals Notes.pdf]]
### [[Data Analysis Unit2 Introduction Notes.pdf]]
### [[NumPy Unit3 Notes.pdf]]
### [[Pandas Unit4 Notes.pdf]]
### [[Matplotlib Unit5 Notes.pdf]]
