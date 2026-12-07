# pyqs 

# **Unit III – NumPy**

### **Q1. What is NumPy ndarray? Explain its attributes and basic operations with examples.**

#### **Answer:**

**NumPy** stands for Numerical Python. It is a Python library used for numerical calculations and working with arrays.

**ndarray** stands for N-dimensional Array. It is used to store multiple elements of the same data type.

#### **1. Example of NumPy ndarray**

```
import numpy as npa = np.array([[1, 2, 3],              [4, 5, 6]])print(a)
```

**Output:**

```
[[1 2 3]
 [4 5 6]]
```

#### **2. Attributes of NumPy ndarray**

Attributes provide information about an array.

1. **ndim:** Returns the number of dimensions.
2. **shape:** Returns the number of rows and columns.
3. **size:** Returns the total number of elements.
4. **dtype:** Returns the data type of elements.
5. **itemsize:** Returns memory used by each element in bytes.
6. **nbytes:** Returns total memory used by the array.

#### **Example:**

```
import numpy as npa = np.array([[1, 2, 3],              [4, 5, 6]])print(a.ndim)print(a.shape)print(a.size)print(a.dtype)print(a.itemsize)print(a.nbytes)
```

**Output:**

```
2
(2, 3)
6
int64
8
48
```

#### **3. Basic Operations of NumPy**

**A. Arithmetic Operations**

Used to perform addition, subtraction, multiplication and division.

```
a = np.array([10, 20, 30])b = np.array([1, 2, 3])print(a + b)print(a - b)print(a * b)print(a / b)
```

**Output:**

```
[11 22 33]
[ 9 18 27]
[10 40 90]
[10. 10. 10.]
```

**B. Indexing**

Used to access a particular element from an array.

```
a = np.array([10, 20, 30])print(a[0])
```

**Output:** `10`

**C. Slicing**

Used to access a specific part of an array.

```
a = np.array([10, 20, 30, 40])print(a[0:2])
```

**Output:** `[10 20]`

**D. Reshaping**

Used to change the shape of an array.

```
a = np.array([1, 2, 3, 4])print(a.reshape(2, 2))
```

**Output:**

```
[[1 2]
 [3 4]]
```

**E. Aggregate Operations**

Used to calculate sum, average, maximum and minimum.

```
a = np.array([10, 20, 30, 40])print(np.sum(a))print(np.mean(a))print(np.max(a))print(np.min(a))
```

**Output:**

```
100
25.0
40
10
```

#### **Conclusion**

NumPy ndarray makes numerical calculations easy and fast. Its attributes provide array information, while its operations help in data manipulation.

### **Q2. Explain Indexing, Slicing and Iteration in NumPy arrays with examples.**

#### **Answer:**

NumPy provides different methods to access and process array elements. These methods are **Indexing, Slicing and Iteration**.

#### **1. Indexing**

Indexing is used to access a particular element from an array using its position.

- Indexing starts from 0.
- Negative indexing accesses elements from the end.
- It works with both 1D and 2D arrays.

**Example:**

```
import numpy as npa = np.array([10, 20, 30, 40])print(a[0])print(a[2])print(a[-1])
```

**Output:**

```
10
30
40
```

#### **2. Slicing**

Slicing is used to access a specific part of an array.

**Syntax:**

```
array[start : stop : step]
```

- Start: Starting position.
- Stop: Ending position (not included).
- Step: Gap between elements.

**Example:**

```
a = np.array([10, 20, 30, 40, 50])print(a[1:4])print(a[:3])print(a[::2])
```

**Output:**

```
[20 30 40]
[10 20 30]
[10 30 50]
```

#### **3. Iteration**

Iteration means accessing array elements one by one using a loop.

It is used to process all elements of an array.

**Example:**

```
a = np.array([10, 20, 30, 40])for x in a:    print(x)
```

**Output:**

```
10
20
30
40
```

#### **Iteration in 2D Array**

```
a = np.array([[1, 2, 3],              [4, 5, 6]])for row in a:    print(row)
```

**Output:**

```
[1 2 3]
[4 5 6]
```

#### **Conclusion**

Indexing accesses one element, slicing accesses a part of an array, and iteration processes array elements one by one.

### **Q3. Explain Vectorization and Broadcasting in NumPy with examples.**

#### **Answer:**

Vectorization and Broadcasting are important features of NumPy. They make mathematical calculations easy and reduce unnecessary loops.

#### **1. Vectorization**

Vectorization means performing operations on entire arrays without writing loops.

**Advantages:**

- It makes code shorter.
- It reduces the need for loops.
- It makes calculations faster in many cases.

**Example:**

```
import numpy as npa = np.array([1, 2, 3])b = np.array([4, 5, 6])print(a + b)
```

**Output:**

```
[5 7 9]
```

Here, addition is performed on all elements directly without using a loop.

#### **2. Broadcasting**

Broadcasting allows NumPy to perform operations between arrays of different but compatible shapes.

**Advantages:**

- It avoids manually repeating values.
- It makes calculations easier.
- It saves memory in many operations.

**Example:**

```
import numpy as npa = np.array([10, 20, 30])print(a + 5)
```

**Output:**

```
[15 25 35]
```

Here, 5 is automatically added to every element of the array.

#### **Another Example**

```
a = np.array([[1, 2, 3],              [4, 5, 6]])b = np.array([10, 20, 30])print(a + b)
```

**Output:**

```
[[11 22 33]
 [14 25 36]]
```

Here, the smaller array is applied to both rows.

#### **Difference between Vectorization and Broadcasting**

| Vectorization                         | Broadcasting                                      |
| ------------------------------------- | ------------------------------------------------- |
| Performs operations on entire arrays. | Allows operations on compatible different shapes. |
| Reduces the need for loops.           | Avoids manually repeating values.                 |
| Makes calculations simpler.           | Makes array calculations flexible.                |
| Example: `a + b`                      | Example: `a + 5`                                  |

#### **Conclusion**

Vectorization makes calculations faster and simpler, while broadcasting allows operations between arrays of different compatible shapes.

### **Q4. Explain Joining and Splitting of NumPy arrays with examples.**

#### **Answer:**

NumPy provides different functions to combine multiple arrays and divide one array into smaller arrays.

#### **1. Joining Arrays**

Joining means combining two or more arrays into one array.

**A. concatenate()**

It combines two or more arrays into a single array.

**Example:**

```
import numpy as npa = np.array([1, 2, 3])b = np.array([4, 5, 6])print(np.concatenate((a, b)))
```

**Output:**

```
[1 2 3 4 5 6]
```

**B. vstack()**

It joins arrays vertically (row-wise).

```
print(np.vstack((a, b)))
```

**Output:**

```
[[1 2 3]
 [4 5 6]]
```

**C. hstack()**

It joins arrays horizontally.

```
print(np.hstack((a, b)))
```

**Output:**

```
[1 2 3 4 5 6]
```

#### **2. Splitting Arrays**

Splitting means dividing one array into multiple smaller arrays.

**A. split()**

It divides an array into equal parts.

**Example:**

```
a = np.array([1, 2, 3, 4, 5, 6])print(np.split(a, 3))
```

**Output:**

```
[array([1, 2]), array([3, 4]), array([5, 6])]
```

**B. hsplit()**

It splits a 2D array horizontally (column-wise).

**C. vsplit()**

It splits a 2D array vertically (row-wise).

#### **Difference between Joining and Splitting**

| Joining                                 | Splitting                         |
| --------------------------------------- | --------------------------------- |
| Combines multiple arrays.               | Divides one array into parts.     |
| Creates a larger array.                 | Creates smaller arrays.           |
| Uses concatenate(), hstack(), vstack(). | Uses split(), hsplit(), vsplit(). |

#### **Conclusion**

Joining combines multiple arrays into one, while splitting divides one array into smaller parts for easy processing.

### **Q5. Explain Reshaping and Flattening of NumPy arrays with a program.**

#### **Answer:**

NumPy provides `reshape()` and `flatten()` functions to change the structure of an array.

#### **1. Reshaping**

Reshaping means changing the shape of an array without changing its elements.

**Important Points:**

- It converts a 1D array into 2D or 3D.
- The total number of elements must remain the same.
- It uses the `reshape()` function.

**Example: Convert 1D Array into 2D Array**

```
import numpy as npa = np.array([1, 2, 3, 4, 5, 6])print(a.reshape(2, 3))
```

**Output:**

```
[[1 2 3]
 [4 5 6]]
```

Here, a 1D array is converted into a 2D array with 2 rows and 3 columns.

#### **2. Flattening**

Flattening means converting a multidimensional array into a one-dimensional array.

**Important Points:**

- It converts 2D or 3D arrays into 1D.
- It uses the `flatten()` function.
- It returns a copy of the array.

**Example: Convert 2D Array into 1D Array**

```
a = np.array([[1, 2, 3],              [4, 5, 6]])print(a.flatten())
```

**Output:**

```
[1 2 3 4 5 6]
```

#### **3. Example of 3D Reshaping**

```
a = np.array([1, 2, 3, 4, 5, 6, 7, 8])print(a.reshape(2, 2, 2))
```

**Output:**

```
[[[1 2]
  [3 4]]

 [[5 6]
  [7 8]]]
```

#### **Difference between Reshaping and Flattening**

| Reshaping                       | Flattening                      |
| ------------------------------- | ------------------------------- |
| Changes array dimensions.       | Converts array into 1D.         |
| Uses reshape().                 | Uses flatten().                 |
| Can create 2D or 3D arrays.     | Always creates a 1D array.      |
| Total elements remain the same. | Total elements remain the same. |

#### **Conclusion**

Reshaping changes the dimensions of an array, while flattening converts a multidimensional array into a one-dimensional array.

# notes

### [[Python Unit1 Fundamentals Notes.pdf]]
### [[Data Analysis Unit2 Introduction Notes.pdf]]
### [[NumPy Unit3 Notes.pdf]]
### [[Pandas Unit4 Notes.pdf]]
### [[Matplotlib Unit5 Notes.pdf]]
