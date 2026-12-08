## UNIT 3 NumPy 
### Q1. What is NumPy `ndarray`? Explain its attributes and basic operations with suitable examples. (8 Marks)

#### 1. Introduction to NumPy `ndarray`

* **NumPy** stands for **Numerical Python**; it is a Python library used for **mathematical and numerical calculations**.


* **`ndarray`** stands for **N-dimensional Array**. It is the main object of NumPy used to store **multiple elements of the same data type** in a single array.


* It is **faster and more memory-efficient** than Python lists for numerical operations.



##### Example

```python
import numpy as np

arr = np.array([10, 20, 30, 40])
print(arr)

```

##### Output

```text
[10 20 30 40]

```

---

#### 2. Attributes of `ndarray`

* **Attributes** are used to get **structural information** about an array.



| Attribute | Description |
| --- | --- |
| **`ndim`** | Returns the **number of dimensions** (axes) of the array.

 |
| **`shape`** | Returns the **size of each dimension** as a tuple `(rows, columns)`.

 |
| **`size`** | Returns the **total number of elements** in the array.

 |
| **`dtype`** | Returns the **data type** of elements (e.g., `int64`, `float64`).

 |
| **`itemsize`** | Returns the **size of each element in bytes**.

 |

##### Example

```python
import numpy as np

arr = np.array([[10, 20, 30], [40, 50, 60]])

print(arr.ndim)
print(arr.shape)
print(arr.size)
print(arr.dtype)
print(arr.itemsize)

```

##### Output

```text
2
(2, 3)
6
int64
8

```

---

#### 3. Basic Operations on `ndarray`

NumPy provides built-in operations to perform element-wise calculations and manipulations directly on arrays:

##### 1. Array Creation (`np.array()`)

* Used to create a NumPy array from a Python list or tuple.



```python
arr = np.array([10, 20, 30])
print(arr)

```

##### Output

```text
[10 20 30]

```

##### 2. Addition (`+`)

* Adds corresponding elements of two arrays.



```python
a = np.array([10, 20, 30])
b = np.array([1, 2, 3])
print(a + b)

```

##### Output

```text
[11 22 33]

```

##### 3. Subtraction (`-`)

* Subtracts corresponding elements of two arrays.



```python
print(a - b)

```

##### Output

```text
[ 9 18 27]

```

##### 4. Multiplication (`*`)

* Multiplies corresponding elements of two arrays.



```python
print(a * b)

```

##### Output

```text
[10 40 90]

```

##### 5. Indexing (`arr[index]`)

* Used to access a **particular element** of an array using its index position.



```python
arr = np.array([10, 20, 30, 40])
print(arr[0])

```

##### Output

```text
10

```

##### 6. Slicing (`arr[start:stop]`)

* Used to access a **specific part or range** of an array.



```python
print(arr[1:3])

```

##### Output

```text
[20 30]

```

##### 7. Reshaping (`.reshape()`)

* Used to **change the shape (dimensions)** of an array without changing its elements.



```python
arr = np.array([1, 2, 3, 4, 5, 6])
print(arr.reshape(2, 3))

```

##### Output

```text
[[1 2 3]
 [4 5 6]]

```

---

#### 4. Advantages of NumPy `ndarray`

* **Faster Execution:** Much faster than Python lists for numerical calculations.


* **Memory Efficient:** Uses less memory by storing homogeneous data in contiguous blocks.


* **Multi-Dimensional Support:** Easily handles 1D, 2D, and N-dimensional arrays.


* **Rich Math Functions:** Provides built-in mathematical, statistical, and linear algebra functions.


* **Simple Array Operations:** Makes element-wise calculations easy and loop-free.



---

#### 5. Conclusion

* **NumPy `ndarray**` is an essential data structure in Python used to store and process numerical data efficiently.
* Its **attributes** (`ndim`, `shape`, `size`, `dtype`, `itemsize`) provide quick structural details, while its **basic operations** make mathematical calculations fast and simple.

---

### Q2. Explain Indexing, Slicing, and Iteration in NumPy Array with suitable examples. (8 Marks)

#### 1. Introduction

* **NumPy** provides fast and flexible methods to **access, extract, and process** array elements without complex code.
* The **three main methods** are:
1. **Indexing**
2. **Slicing**
3. **Iteration**





---

#### 2. Indexing in NumPy Array

* **Indexing** is used to access a **particular (single) element** from an array using its index position.
* **Positive Indexing** starts from **`0`** (first element).
* **Negative Indexing** starts from **`-1`** (last element).

##### Example (1D Array Indexing)

```python
import numpy as np

arr = np.array([10, 20, 30, 40, 50])

print(arr[0])     # First element
print(arr[2])     # Third element
print(arr[-1])    # Last element

```

##### Output

```text
10
30
50

```

##### Example (2D Array Indexing)

* Accessed using **`arr[row_index, column_index]`**.

```python
arr2d = np.array([[10, 20, 30], [40, 50, 60]])
print(arr2d[1, 2])   # Row 1, Column 2 -> 60

```

---

#### 3. Slicing in NumPy Array

* **Slicing** is used to extract a **specific part or range of elements** from an array.

##### Syntax

```python
array[start : stop : step]

```

* **`start`**: Starting index (included; default is `0`).
* **`stop`**: Ending index (**excluded**; default is array length).
* **`step`**: Interval or jump between elements (default is `1`).

##### Example (1D Array Slicing)

```python
import numpy as np

arr = np.array([10, 20, 30, 40, 50])

print(arr[1:4])    # Index 1 to 3
print(arr[:3])     # Start to index 2
print(arr[::2])    # Every 2nd element

```

##### Output

```text
[20 30 40]
[10 20 30]
[10 30 50]

```

##### Example (2D Array Slicing)

```python
arr2d = np.array([[10, 20, 30], [40, 50, 60]])
print(arr2d[0:2, 1:3])   # Both rows, columns 1 and 2

```

##### Output

```text
[[20 30]
 [50 60]]

```

---

#### 4. Iteration in NumPy Array

* **Iteration** means accessing array elements **one by one** using a loop.
* In NumPy, we commonly use a **`for` loop** (or `np.nditer()`) to traverse through elements.

##### Example 1: Iteration in 1D Array

```python
import numpy as np

arr = np.array([10, 20, 30, 40])

for x in arr:
    print(x)

```

##### Output

```text
10
20
30
40

```

##### Example 2: Iteration in 2D Array

* Iterating over a 2D array with a `for` loop traverses **row by row**.

```python
arr = np.array([[1, 2, 3], [4, 5, 6]])

for row in arr:
    print(row)

```

##### Output

```text
[1 2 3]
[4 5 6]

```

* *(Note: To iterate through every scalar element in a multi-dimensional array directly, **`np.nditer(arr)`** can also be used.)*

---

#### 5. Difference Between Indexing, Slicing, and Iteration

| Feature | Indexing | Slicing | Iteration |
| --- | --- | --- | --- |
| **Purpose** | Accesses a **single element** | Accesses a **range of elements** | Accesses elements **one by one** |
| **Mechanism** | Uses **index position** (`0`, `-1`) | Uses **`start:stop:step`** | Uses a **loop** (`for`) |
| **Return Output** | Single value (scalar) | Sub-array (view) | Sequential values in each step |
| **Example** | `arr[0]` | `arr[1:4]` | `for x in arr:` |

---

#### 6. Conclusion

* **Indexing**, **slicing**, and **iteration** are fundamental operations for navigating and manipulating data in NumPy arrays.
* **Indexing** fetches individual values, **slicing** extracts sub-arrays efficiently, and **iteration** processes elements sequentially, making array handling clean and fast.

---

### Q3. Explain Vectorization and Broadcasting in NumPy with their need and working examples. (8 Marks)

#### 1. Introduction

* **Vectorization** and **Broadcasting** are two core features of NumPy that make mathematical calculations **faster, shorter, and cleaner** without writing explicit `for` loops.



---

#### 2. Vectorization in NumPy

* **Vectorization** means performing mathematical operations on an **entire array at once** instead of processing each element individually using loops.


* Internally, NumPy executes these operations in **pre-compiled C code**, making them drastically faster than standard Python loops.

##### Need for Vectorization

* **Fast Execution:** Speeds up numerical calculations significantly compared to Python loops.


* **Eliminates Loops:** Reduces or removes the need for `for` / `while` loops.


* **Clean & Concise Code:** Makes code shorter, readable, and less error-prone.


* **Better Performance:** Optimizes CPU and memory utilization on large datasets.



##### Working Example (Without vs With Vectorization)

**1. Without Vectorization (Using Python Loop):**

```python
a = [10, 20, 30]
b = [1, 2, 3]
result = []

for i in range(3):
    result.append(a[i] + b[i])

print(result)

```

##### Output

```text
[11, 22, 33]

```

**2. With Vectorization (Using NumPy):**

```python
import numpy as np

a = np.array([10, 20, 30])
b = np.array([1, 2, 3])

print(a + b)

```

##### Output

```text
[11 22 33]

```

* Here, NumPy adds all corresponding elements directly without writing any loop.



---

#### 3. Broadcasting in NumPy

* **Broadcasting** is a NumPy mechanism that allows arithmetic operations between **arrays of different shapes** without manually reshaping or copying data.


* NumPy automatically **stretches (expands) the smaller array** virtually to match the shape of the larger array when their shapes are compatible.



##### Need for Broadcasting

* **Different-Sized Arrays:** Allows direct operations between arrays of unequal shapes (e.g., 2D matrix + 1D array, or array + scalar).


* **Saves Memory:** Avoids creating duplicate copies of smaller arrays in memory.
* **No Manual Resizing:** Eliminates repetitive code to manually match dimensions.


* **Simpler Math:** Makes scaling, normalization, and bias-addition effortless.



##### Working Examples of Broadcasting

**Example 1: Adding a Scalar Value to a 1D Array**

```python
import numpy as np

arr = np.array([10, 20, 30])
print(arr + 5)

```

##### Output

```text
[15 25 35]

```

* Here, scalar `5` is automatically broadcast (`[5, 5, 5]`) and added to every element.



**Example 2: Adding a 2D Array and a 1D Array**

```python
import numpy as np

a = np.array([[1, 2, 3],
              [4, 5, 6]])
b = np.array([10, 20, 30])

print(a + b)

```

##### Output

```text
[[11 22 33]
 [14 25 36]]

```

* Here, the 1D array `[10, 20, 30]` is automatically broadcast across **both rows** of the 2D array.



---

#### 4. Rules of Broadcasting

When comparing dimensions of two arrays from **right to left**, two dimensions are compatible if:

1. **They are equal** (e.g., `3` and `3`), **OR**
2. **One of them is `1**` (e.g., `(2, 3)` and `(1, 3)` or `(3,)`).



* *(If neither condition holds, NumPy raises a `ValueError: operands could not be broadcast together`.)*

---

#### 5. Difference Between Vectorization and Broadcasting

| Feature | Vectorization | Broadcasting |
| --- | --- | --- |
| **Core Function** | Performs operations on **entire arrays at once**.

 | Performs operations on **arrays of different shapes**.

 |
| **Main Benefit** | **Eliminates explicit loops** and boosts speed.

 | **Avoids manual resizing** or copying of arrays.

 |
| **Shape Requirement** | Usually applied on **same-shape arrays**. | Works on **compatible different-shape arrays**.

 |
| **Example** | `a + b` (both shape `(3,)`)

 | `arr + 5` (shape `(3,)` and scalar)

 |

---

#### 6. Conclusion

* **Vectorization** and **Broadcasting** are foundational pillars of NumPy performance.


* **Vectorization** removes slow Python loops by executing array operations simultaneously, while **Broadcasting** enables seamless math across different-sized compatible arrays—making numerical computing fast, clean, and memory-efficient.

---

### Q4. Explain Joining and Splitting of NumPy Arrays with functions and suitable examples. (8 Marks)

#### 1. Introduction

* **NumPy** provides built-in functions to **combine** and **divide** arrays easily:
* **Joining:** Combining **two or more arrays** into a single array.
* **Splitting:** Dividing **one single array** into multiple smaller arrays.





---

#### 2. Joining Arrays in NumPy

* **Joining** merges multiple arrays along an existing or new axis.


* NumPy provides **four main functions** for joining arrays:

##### 1. `np.concatenate()`

* Joins two or more arrays along an **existing axis** (`axis=0` by default).



```python
import numpy as np

a = np.array([10, 20, 30])
b = np.array([40, 50, 60])

result = np.concatenate((a, b))
print(result)

```

##### Output

```text
[10 20 30 40 50 60]

```

##### 2. `np.stack()`

* Joins arrays along a **new axis** (increases dimension by 1).



```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

result = np.stack((a, b))
print(result)

```

##### Output

```text
[[1 2 3]
 [4 5 6]]

```

##### 3. `np.hstack()` (Horizontal Stack)

* Joins arrays **horizontally (column-wise)**.



```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

result = np.hstack((a, b))
print(result)

```

##### Output

```text
[1 2 3 4 5 6]

```

##### 4. `np.vstack()` (Vertical Stack)

* Joins arrays **vertically (row-wise)**.



```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

result = np.vstack((a, b))
print(result)

```

##### Output

```text
[[1 2 3]
 [4 5 6]]

```

---

#### 3. Splitting Arrays in NumPy

* **Splitting** is the reverse of joining—it breaks one array into multiple sub-arrays.


* NumPy provides **three main functions** for splitting arrays:

##### 1. `np.split()` (or `np.array_split()`)

* Divides an array into **equal-sized parts** (`np.array_split()` also handles unequal sizes without error).



```python
arr = np.array([10, 20, 30, 40, 50, 60])

result = np.split(arr, 3)
print(result)

```

##### Output

```text
[array([10, 20]), array([30, 40]), array([50, 60])]

```

##### 2. `np.hsplit()` (Horizontal Split)

* Splits a 2D array **horizontally (column-wise)**.



```python
arr = np.array([[1, 2, 3, 4],
                [5, 6, 7, 8]])

result = np.hsplit(arr, 2)
print(result)

```

##### Output

```text
[array([[1, 2],
        [5, 6]]), array([[3, 4],
        [7, 8]])]

```

##### 3. `np.vsplit()` (Vertical Split)

* Splits a 2D array **vertically (row-wise)**.



```python
arr = np.array([[1, 2],
                [3, 4],
                [5, 6],
                [7, 8]])

result = np.vsplit(arr, 2)
print(result)

```

##### Output

```text
[array([[1, 2],
        [3, 4]]), array([[5, 6],
        [7, 8]])]

```

---

#### 4. Difference Between Joining and Splitting

| Feature | Joining | Splitting |
| --- | --- | --- |
| **Operation** | **Combines multiple arrays** into one | **Divides one array** into smaller arrays |
| **Output** | Creates a **single combined array** | Creates a **list of multiple smaller arrays** |
| **Main Functions** | `concatenate()`, `stack()`, `hstack()`, `vstack()` | `split()`, `hsplit()`, `vsplit()` |

---

#### 5. Advantages

* **Easy Array Management:** Simplifies restructuring and organizing array data.
* **Dataset Merging:** Helps combine multiple datasets into one unified array.
* **Batch Processing:** Divides large datasets into smaller parts for faster analysis.



---

#### 6. Conclusion

* **Joining** and **splitting** are essential data manipulation operations in NumPy.
* **Joining** merges multiple arrays into one using functions like **`concatenate()`**, **`stack()`**, **`hstack()`**, and **`vstack()`**, while **splitting** divides an array into smaller sub-arrays using **`split()`**, **`hsplit()`**, and **`vsplit()`**, making array handling easy and efficient.

---

### Q5. Explain Reshaping and Flattening in NumPy with a program showing 1D, 2D, and 3D examples. (8 Marks)

#### 1. Introduction

* **NumPy** allows changing the dimensions (shape) of an existing array without altering its underlying data values.
* **Two Key Shape Operations:**
1. **Reshaping (`.reshape()`):** Converts an array from one shape/dimension to another (e.g., 1D $\rightarrow$ 2D or 3D).
2. **Flattening (`.flatten()` / `.ravel()`):** Converts any multi-dimensional array (2D or 3D) back into a **single 1D array**.



---

#### 2. Reshaping a NumPy Array (`.reshape()`)

* **`.reshape(new_shape)`** changes the rows, columns, or depth of an array **without changing its elements**.
* **Golden Rule:** Total number of elements before and after reshaping **must remain equal** (e.g., 12 elements can become `(3, 4)`, `(4, 3)`, or `(2, 2, 3)`).
* **Using `-1` (Auto-Dimension):** Passing `-1` tells NumPy to automatically calculate that dimension size.

##### Syntax

```python
array.reshape(dim1, dim2, ...)

```

##### Example 1: 1D to 2D Array

```python
import numpy as np

# 1D array with 6 elements
arr_1d = np.array([1, 2, 3, 4, 5, 6])

# Reshape 1D -> 2D (2 rows, 3 columns)
arr_2d = arr_1d.reshape(2, 3)

print("2D Array:\n", arr_2d)

```

##### Output

```text
2D Array:
 [[1 2 3]
  [4 5 6]]

```

##### Example 2: 1D to 3D Array

```python
# 1D array with 8 elements
arr = np.array([10, 20, 30, 40, 50, 60, 70, 80])

# Reshape 1D -> 3D (2 blocks, 2 rows, 2 columns)
arr_3d = arr.reshape(2, 2, 2)

print("3D Array:\n", arr_3d)

```

##### Output

```text
3D Array:
 [[[10 20]
   [30 40]]

  [[50 60]
   [70 80]]]

```

---

#### 3. Flattening a NumPy Array (`.flatten()` & `.ravel()`)

* **Flattening** collapses a multi-dimensional array (2D, 3D, or N-D) into a **1D flat array**.
* **Two Methods in NumPy:**
1. **`.flatten()`**: Always returns a **new independent copy** in memory (changes to flattened array do **not** affect the original).
2. **`.ravel()`**: Returns a **memory view** whenever possible (faster, but modifying it can change the original array).



##### Syntax

```python
array.flatten()
array.ravel()

```

##### Example: 2D and 3D to 1D Array

```python
import numpy as np

# 2D Array
arr_2d = np.array([[1, 2, 3],
                   [4, 5, 6]])
flat_from_2d = arr_2d.flatten()
print("Flattened 2D:", flat_from_2d)

# 3D Array
arr_3d = np.array([[[1, 2], [3, 4]],
                   [[5, 6], [7, 8]]])
flat_from_3d = arr_3d.flatten()
print("Flattened 3D:", flat_from_3d)

```

##### Output

```text
Flattened 2D: [1 2 3 4 5 6]
Flattened 3D: [1 2 3 4 5 6 7 8]

```

---

#### 4. Complete Combined Python Program (1D $\rightarrow$ 2D $\rightarrow$ 3D $\rightarrow$ 1D)

```python
import numpy as np

# Step 1: Create 1D Array (12 elements)
arr1d = np.arange(1, 13)
print("1D Array:", arr1d)

# Step 2: Reshape 1D to 2D (3x4)
arr2d = arr1d.reshape(3, 4)
print("\n2D Array (3x4):\n", arr2d)

# Step 3: Reshape 1D to 3D (2x2x3)
arr3d = arr1d.reshape(2, 2, 3)
print("\n3D Array (2x2x3):\n", arr3d)

# Step 4: Flatten 3D back to 1D
flat_arr = arr3d.flatten()
print("\nFlattened back to 1D:", flat_arr)

```

---

#### 5. Difference Between Reshaping and Flattening

| Feature | Reshaping (`.reshape()`) | Flattening (`.flatten()`) |
| --- | --- | --- |
| **Purpose** | Converts array into **any valid target shape** (`2D`, `3D`, etc.) | Converts multi-dimensional array strictly into **1D** |
| **Argument Needed** | Requires target dimensions (e.g., `.reshape(2, 3)`) | Takes **no shape arguments** (`.flatten()`) |
| **Memory Behavior** | Usually returns a **view** (shares memory) | Always returns a **new copy** in memory |
| **Example** | `arr.reshape(2, 3)` | `arr.flatten()` |

---

#### 6. Conclusion

* **Reshaping (`.reshape()`)** restructures 1D arrays into **2D matrices or 3D tensors** for mathematical modeling, while **Flattening (`.flatten()`)** collapses multi-dimensional arrays back into **1D vectors**—essential for feeding data into Machine Learning algorithms.

---




## UNIT 4 Pandas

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
