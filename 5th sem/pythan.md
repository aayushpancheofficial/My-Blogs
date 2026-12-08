## Unit III: NumPy — 8-Mark Exam Answers

Each answer is written in simple English, with definitions, important points, programs, outputs, and a short conclusion. In the exam, write the explanation first, then the code and output.

### 1. What is a NumPy ndarray? Explain its attributes and basic operations with examples.

#### Introduction and definition

NumPy (Numerical Python) is a Python library used for numerical and scientific calculations. Its most important object is the **ndarray**, which means *N-dimensional array*. An ndarray is a collection of elements of the same data type arranged in zero or more dimensions. A single value is 0-D, a list-like array is 1-D, a table is 2-D, and arrays can also have three or more dimensions.

NumPy arrays are useful because they support fast calculations on many values, use memory efficiently, and provide tools for operations such as indexing, sorting, reshaping, and mathematical calculations. Unlike a normal Python list, a standard NumPy ndarray generally stores elements of one common data type.

#### Creating ndarrays

The `np.array()` function converts a Python list into an ndarray. NumPy also provides functions to create arrays with common patterns.

```python
import numpy as np

a = np.array([10, 20, 30, 40])       # 1-D array
b = np.array([[1, 2, 3], [4, 5, 6]]) # 2-D array

print(a)
print(b)
```

Other common creation functions are:

```python
np.zeros((2, 3))       # array of zeros, shape (2, 3)
np.ones((2, 2))        # array of ones, shape (2, 2)
np.arange(1, 6)        # [1 2 3 4 5]
np.full((2, 2), 7)     # 2 x 2 array filled with 7
np.eye(3)              # 3 x 3 identity matrix
```

#### Main attributes of an ndarray

Suppose `b = np.array([[1, 2, 3], [4, 5, 6]])`. The following attributes describe the array:

| Attribute | What it tells us | Value for `b` |
|---|---|---|
| `ndim` | Number of dimensions or axes | `2` |
| `shape` | Number of elements along each axis | `(2, 3)` — 2 rows, 3 columns |
| `size` | Total number of elements | `6` |
| `dtype` | Data type of the array elements | An integer type, such as `int64` |
| `itemsize` | Bytes used by one element | Depends on the data type |

```python
print(b.ndim)      # 2
print(b.shape)     # (2, 3)
print(b.size)      # 6
print(b.dtype)     # for example, int64; may depend on the system
print(b.itemsize)  # bytes used by one element
```

The `shape` is especially useful because it tells us how the data is arranged. For example, `(2, 3)` means two rows and three columns.

#### Basic operations on arrays

NumPy supports element-wise arithmetic. This means that the same operation is applied to corresponding elements. For tweir so arrays, thhapes should be compatible.

```python
x = np.array([1, 2, 3])
y = np.array([10, 20, 30])

print(x + y)   # [11 22 33]
print(y - x)   # [ 9 18 27]
print(x * y)   # [10 40 90]
print(x / 10)  # [0.1 0.2 0.3]
print(x ** 2)  # [1 4 9]
```

NumPy also provides aggregate functions to find a result from the whole array:

```python
print(x.sum())  # 6: sum of elements
print(x.min())  # 1: smallest element
print(x.max())  # 3: largest element
print(x.mean()) # 2.0: average
```

For a 2-D array, an operation can be performed on the whole array or along an axis. In a 2-D array, `axis=0` works down the rows (column results), while `axis=1` works across columns (row results).

```python
print(b.sum())         # 21: sum of all elements
print(b.sum(axis=0))   # [5 7 9]: sum of each column
print(b.sum(axis=1))   # [ 6 15]: sum of each row
```

#### Conclusion

An ndarray is NumPy's central structure for storing numerical data in one or more dimensions. Its attributes describe its dimensions, shape, number of elements, and data type. Creation functions, element-wise arithmetic, and aggregate functions make it convenient for numerical work.

### 2. Explain indexing, slicing, and iteration in a NumPy array.

#### Introduction

An array may contain many values, so we need ways to access one value, select a range, or process values one by one. NumPy provides **indexing**, **slicing**, and **iteration** for these tasks. NumPy uses zero-based indexing: the first element has index `0`.

#### Indexing

Indexing accesses a particular element by its position. Negative indices count from the end: `-1` means the last element.

```python
import numpy as np

a = np.array([5, 10, 15, 20])
print(a[0])   # 5: first element
print(a[2])   # 15: third element
print(a[-1])  # 20: last element
```

For a 2-D array, give the row index and column index as `[row, column]`:

```python
m = np.array([[1, 2, 3],
              [4, 5, 6]])

print(m[0, 1])  # 2: first row, second column
print(m[1, 2])  # 6: second row, third column
print(m[1])     # [4 5 6]: second row
```

#### Slicing

Slicing selects a part of an array. Its general syntax is:

```text
array[start : stop : step]
```

The `start` position is included, but `stop` is excluded. If omitted, `start` defaults to the beginning, `stop` to the end, and `step` to `1`.

```python
a = np.array([5, 10, 15, 20, 25, 30])
print(a[1:4])  # [10 15 20]: indices 1, 2, 3
print(a[:3])   # [ 5 10 15]: from beginning up to index 3
print(a[3:])   # [20 25 30]: from index 3 to the end
print(a[::2])  # [ 5 15 25]: every second element
print(a[::-1]) # [30 25 20 15 10  5]: reversed order
```

In a 2-D array, write a slice for the rows and a slice for the columns, separated by a comma:

```python
m = np.array([[1, 2, 3],
              [4, 5, 6],
              [7, 8, 9]])
print(m[0:2, 1:3])
# [[2 3]
#  [5 6]]
```

Here, `0:2` selects rows at indices 0 and 1. `1:3` selects columns at indices 1 and 2. A basic slice usually refers to the original array's data, so changing a sliced value may also change the original array. Use `.copy()` if an independent copy is needed.

#### Iteration

Iteration means visiting array values using a loop. A loop over a 1-D array gives one value at a time. A loop over a 2-D array gives one row at a time.

```python
a = np.array([10, 20, 30])
for value in a:
    print(value)

m = np.array([[1, 2], [3, 4]])
for row in m:
    print(row)
```

To visit every element in a multi-dimensional array, use `flat`:

```python
for value in m.flat:
    print(value)  # prints 1, 2, 3, 4
```

For calculations, a direct NumPy operation is often shorter than manually iterating through every value. However, loops are useful when we need to perform a separate action for each element.

#### Conclusion

Indexing retrieves a selected element, slicing selects a range or subarray, and iteration visits values or rows one by one. In 2-D arrays, `[row, column]` is used for indexing and `[row_slice, column_slice]` is used for slicing.

### 3. Explain vectorization and broadcasting in NumPy with examples. Why are they needed?

#### Introduction

Vectorization and broadcasting make array calculations concise. **Vectorization** applies an operation to array values without writing an explicit Python loop. **Broadcasting** lets NumPy apply an operation to arrays with different but compatible shapes.

#### Vectorization

Suppose five students receive five extra marks. With a Python list, we might need a loop to add 5 to every value. With a NumPy array, one expression performs the operation on all elements:

```python
import numpy as np

marks = np.array([60, 70, 80, 75, 90])
updated_marks = marks + 5
print(updated_marks)
# [65 75 85 80 95]
```

The addition is **element-wise**: 5 is added to every mark. Other operators, such as `-`, `*`, `/`, and `**`, can also be used this way. NumPy functions such as `np.sqrt()` can operate on arrays too.

```python
numbers = np.array([1, 4, 9, 16])
print(np.sqrt(numbers))  # [1. 2. 3. 4.]
```

Vectorization usually makes numerical code shorter and easier to read. It can also be faster than a Python loop because NumPy performs many operations using optimized internal routines.

#### Broadcasting

Broadcasting is NumPy's way of performing element-wise operations on arrays of different shapes without explicitly repeating the smaller array. Dimensions are checked from right to left. Two dimensions are compatible when they are equal or when one of them is `1`. Missing dimensions are treated as if they were `1`. If a pair of dimensions does not meet this rule, the operation gives a shape error.

Example: add one row of three values to each row in a two-row array.

```python
a = np.array([[1, 2, 3],
              [4, 5, 6]])       # shape (2, 3)
b = np.array([10, 20, 30])     # shape (3,)

result = a + b
print(result)
# [[11 22 33]
#  [14 25 36]]
```

The shapes are `(2, 3)` and `(3,)`. NumPy treats the second shape as `(1, 3)` for comparison, then applies the values of `b` to each row. A scalar can also be broadcast to every element:

```python
print(a * 2)
# [[ 2  4  6]
#  [ 8 10 12]]
```

Broadcasting does not mean the programmer must manually create repeated copies. It is a rule NumPy uses to match compatible dimensions during the operation. For example, shapes `(2, 3)` and `(2,)` are incompatible: comparing from the right gives `3` and `2`, which are unequal and neither is `1`.

#### Why are they needed?

1. They reduce the need for long loops in numerical code.
2. They make formulas look similar to ordinary mathematical expressions.
3. They make it easy to apply a scalar or a row/column of values across an array.
4. They help NumPy perform calculations efficiently on large datasets.

#### Conclusion

Vectorization applies operations to whole arrays, while broadcasting allows compatible shapes to work together. Both features reduce repetitive code and make numerical calculations easier to express.

### 4. Explain functions used to join and split NumPy arrays with examples.

#### Introduction

Joining combines two or more arrays into a larger array. Splitting divides one array into smaller arrays. NumPy provides functions for joining along an existing axis, stacking arrays along a new axis, and splitting by rows, columns, or positions.

#### Joining arrays

`np.concatenate()` joins arrays along an existing axis. For 1-D arrays, it joins their values in sequence:

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])
print(np.concatenate((a, b)))
# [1 2 3 4 5 6]
```

For 2-D arrays, `axis=0` joins vertically (adds rows), while `axis=1` joins horizontally (adds columns). The other dimensions must have matching sizes.

```python
x = np.array([[1, 2], [3, 4]])
y = np.array([[5, 6], [7, 8]])

print(np.concatenate((x, y), axis=0))
# [[1 2]
#  [3 4]
#  [5 6]
#  [7 8]]

print(np.concatenate((x, y), axis=1))
# [[1 2 5 6]
#  [3 4 7 8]]
```

Other useful joining functions are `np.vstack()` (vertical stack), `np.hstack()` (horizontal stack), and `np.stack()` (joins arrays along a new axis). For example:

```python
print(np.stack((a, b)))
# [[1 2 3]
#  [4 5 6]]
```

Unlike `concatenate()`, `stack()` adds a new dimension, so the input arrays must have the same shape.

#### Splitting arrays

`np.split()` divides an array into a requested number of equal parts or at specified indices. When equal-sized parts are requested, the array length must divide evenly.

```python
values = np.array([10, 20, 30, 40, 50, 60])
left, right = np.split(values, 2)
print(left)   # [10 20 30]
print(right)  # [40 50 60]
```

To split at particular index positions, supply the positions in a list. These positions mark where each new part begins:

```python
parts = np.split(values, [2, 4])
# parts: [10 20], [30 40], [50 60]
```

If equal division is not possible, use `np.array_split()`. It allows sections to have different sizes.

For 2-D arrays, `np.vsplit()` splits vertically by rows and `np.hsplit()` splits horizontally by columns. The general `np.split()` can also use `axis=0` for rows or `axis=1` for columns.

```python
m = np.array([[1, 2, 3, 4],
              [5, 6, 7, 8]])
first, second = np.hsplit(m, 2)
print(first)
# [[1 2]
#  [5 6]]
print(second)
# [[3 4]
#  [7 8]]
```

#### Conclusion

Use `concatenate()`, `stack()`, `hstack()`, or `vstack()` to join arrays, depending on whether you need an existing or new axis. Use `split()`, `array_split()`, `hsplit()`, or `vsplit()` to divide arrays. Always check the axis and array shapes.

### 5. Write a program to reshape and flatten a NumPy array. Explain with a 1-D, 2-D, or 3-D example.

#### Reshaping an array

Reshaping changes how array elements are arranged into dimensions. It does not add or remove elements. Therefore, the total number of elements before and after reshaping must be the same. For example, 12 values can be arranged as 12, as 3 rows by 4 columns, or as 2 blocks of 2 rows by 3 columns.

The syntax is `array.reshape(new_shape)`. NumPy fills the new shape using the values in order. The original array is not changed into a different set of values.

#### Flattening an array

Flattening converts a multi-dimensional array into a one-dimensional array. `flatten()` returns a copy of the data. `ravel()` also returns a 1-D result and may return a view when possible.

#### Program with output

```python
import numpy as np

# Create a 1-D array containing 12 values
values = np.arange(1, 13)
print("Original 1-D array:")
print(values)

# Reshape it into 3 rows and 4 columns
matrix = values.reshape(3, 4)
print("\nReshaped 2-D array (3 x 4):")
print(matrix)

# Reshape the same values into a 3-D array
cube = values.reshape(2, 2, 3)
print("\nReshaped 3-D array (2 x 2 x 3):")
print(cube)

# Flatten the 2-D array into one dimension
flat = matrix.flatten()
print("\nFlattened array:")
print(flat)
```

Output:

```text
Original 1-D array:
[ 1  2  3  4  5  6  7  8  9 10 11 12]

Reshaped 2-D array (3 x 4):
[[ 1  2  3  4]
 [ 5  6  7  8]
 [ 9 10 11 12]]

Reshaped 3-D array (2 x 2 x 3):
[[[ 1  2  3]
  [ 4  5  6]]

 [[ 7  8  9]
  [10 11 12]]]

Flattened array:
[ 1  2  3  4  5  6  7  8  9 10 11 12]
```

The 2-D shape `(3, 4)` contains `3 × 4 = 12` elements, and the 3-D shape `(2, 2, 3)` contains `2 × 2 × 3 = 12` elements. Both therefore have the same number of elements as the original array. If the requested shape has a different total, NumPy raises a `ValueError`. One dimension may be written as `-1` to let NumPy calculate it automatically; for example, `values.reshape(3, -1)` gives shape `(3, 4)`.

#### Conclusion

`reshape()` changes the dimensions while preserving the values and total element count. `flatten()` converts a multi-dimensional array into a one-dimensional copy. These operations help arrange data for calculations and return it to a simple sequence when needed.
ing changes the dimensions of an array, while flattening converts a multidimensional array into a one-dimensional array.

## unit 4 


### Q3. What is Pandas Series? Explain its features with a suitable example. (8 Marks)

#### 1. Introduction

A **==Pandas Series==** is a ==one-dimensional labelled data structure== capable of holding data of any type (integers, strings, floating-point numbers, Python objects, etc.). It is conceptually similar to a ==single column in an Excel spreadsheet== or a 1D NumPy array with axis labels.

A Series consists of two core components:

* **Index:** Represents the ==axis labels== assigned to each data element (defaults to `0, 1, 2, ...` if not specified).
* **Values:** Represents the ==actual data elements== stored inside the Series.

---

#### 2. Creating a Pandas Series

The `pd.Series()` constructor is used to create a Series from lists, dictionaries, scalar values, or NumPy arrays.

##### Syntax

```python
pandas.Series(data, index=None, dtype=None)

```

##### Example 1: Default Indexing

```python
import pandas as pd

data = [10, 20, 30, 40]
s = pd.Series(data)
print(s)

```

**Output:**

```text
0    10
1    20
2    30
3    40
dtype: int64

```

* `0, 1, 2, 3` are ==default index labels==.
* `10, 20, 30, 40` are ==data values==.
* `int64` indicates the ==64-bit integer data type==.

##### Example 2: Custom Indexing

```python
import pandas as pd

marks = [85, 90, 75]
s = pd.Series(marks, index=['Maths', 'Physics', 'Chemistry'])
print(s)

```

**Output:**

```text
Maths        85
Physics      90
Chemistry    75
dtype: int64

```

---

#### 3. Key Features of Pandas Series

1. **One-Dimensional Structure:** Stores data in a ==single linear axis==, making it ideal for representing individual attributes or columns.
2. **Labelled Indexing:** Every element is mapped to an ==explicit index label==, allowing intuitive lookups instead of relying purely on numeric positions.
3. **Heterogeneous Data Support:** Can store ==mixed data types== (converted to `object` dtype) or homogeneous types efficiently.
4. **Value Mutability:** ==Data values can be modified== in-place after creation, though the size (length) of a Series is immutable.
5. **Automatic Alignment:** Arithmetic operations between two Series ==automatically align data based on index labels==, inserting `NaN` for unmatched labels.
6. **Vectorized Operations:** Supports ==element-wise mathematical and statistical operations== (`+`, `-`, `*`, `/`, `.sum()`, `.mean()`) without explicit loops.
7. **Missing Data Handling:** Built-in support for detecting and handling missing values (`NaN`) using methods like `.isnull()`, `.dropna()`, and `.fillna()`.

---

#### 4. Basic Operations & Attributes on Series

| Method / Attribute | Description |
| --- | --- |
| `s.head(n)` | Returns the ==first `n` elements== (default `5`). |
| `s.tail(n)` | Returns the ==last `n` elements== (default `5`). |
| `s.index` | Returns the ==index labels== of the Series. |
| `s.values` | Returns the data as a ==NumPy ndarray==. |
| `s.dtype` | Returns the ==data type== of the elements. |
| `s.shape` | Returns a tuple representing the ==dimensions== `(n,)`. |
| `s.sum()` / `s.mean()` | Computes the ==sum and average== of numeric values. |

##### Example: Accessing & Mathematical Operations

```python
import pandas as pd

s = pd.Series([10, 20, 30, 40], index=['A', 'B', 'C', 'D'])

print("Element at B:", s['B'])      # Label-based access
print("Sum:", s.sum())              # Aggregation
print("Doubled:\n", s * 2)          # Vectorized multiplication

```

**Output:**

```text
Element at B: 20
Sum: 100
Doubled:
 A    20
B    40
C    60
D    80
dtype: int64

```

---

#### 5. Applications of Pandas Series

* **Time-Series Analysis:** Representing ==date-indexed stock prices==, sensor logs, or weather records.
* **Academic & Business Records:** Storing ==student test scores==, employee salaries, or daily product sales.
* **Feature Engineering:** Acting as individual ==columns inside a Pandas DataFrame== during data preprocessing.

---

#### 6. Conclusion

A **==Pandas Series==** combines the speed of NumPy arrays with flexible ==label-based indexing== and vectorized operations, serving as the foundational 1D building block for data manipulation and analysis in Python.



## notes

### [[Python Unit1 Fundamentals Notes.pdf]]
### [[Data Analysis Unit2 Introduction Notes.pdf]]
### [[NumPy Unit3 Notes.pdf]]
### [[Pandas Unit4 Notes.pdf]]
### [[Matplotlib Unit5 Notes.pdf]]
