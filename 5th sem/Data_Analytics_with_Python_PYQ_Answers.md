# Data Analytics with Python: Unit-wise PYQ Questions & Answers (8 Marks)

---

## Unit I: Python Fundamentals

### 1. Lists and Tuples: Explain the difference between list and tuple with examples of accessing, updating, and deleting items.

A ==yellow:List== in Python is an ==yellow:ordered and mutable== collection of elements enclosed inside square brackets `[]`. Mutable means we can modify, add, or remove items after the list is created.

A ==yellow:Tuple== in Python is an ==yellow:ordered and immutable== collection of elements enclosed inside parentheses `()`. Immutable means once a tuple is created, its elements cannot be changed, added, or removed directly.

Comparison between List and Tuple:

| Feature | List | Tuple |
|---|---|---|
| Syntax | Enclosed in square brackets `[]` | Enclosed in parentheses `()` |
| Mutability | ==yellow:Mutable== (can be changed) | ==yellow:Immutable== (cannot be changed) |
| Performance | Slightly slower due to dynamic size | ==yellow:Faster== than lists |
| Memory Usage | Takes more memory | Takes ==yellow:less memory== |
| Built-in Methods | Many methods like `append()`, `remove()`, `sort()` | Very few methods: `count()` and `index()` |
| Use Case | When data changes frequently | When data should remain constant and safe |

1. Accessing Items (Works in both List and Tuple):
Items are accessed using ==yellow:indexing== (starts from `0` for the first element and `-1` for the last element) or ==yellow:slicing==.

```python
my_list = ["apple", "banana", "cherry", "mango"]
my_tuple = (10, 20, 30, 40)

print(my_list[0])      # apple
print(my_list[-1])     # mango
print(my_tuple[1:3])   # (20, 30)
```

2. Updating Items:
In a list, elements can be updated directly by assigning a new value at an index. In a tuple, direct updating raises a `TypeError`, so we must convert it into a list, update it, and convert it back to a tuple.

```python
# Updating a list
my_list[1] = "orange"
print(my_list)         # ['apple', 'orange', 'cherry', 'mango']

# Updating a tuple indirectly
temp = list(my_tuple)
temp[1] = 25
my_tuple = tuple(temp)
print(my_tuple)        # (10, 25, 30, 40)
```

3. Deleting Items:
In a list, items can be deleted using `del`, `remove()`, or `pop()`. In a tuple, individual elements cannot be deleted, though the entire tuple can be deleted using `del`.

```python
# Deleting from a list
my_list.remove("cherry")
del my_list[0]
print(my_list)         # ['orange', 'mango']

# Deleting the whole tuple
del my_tuple
```

Summary: Lists are flexible for changing collections, while tuples protect fixed data and run faster.

---

### 2. Functions: Write the difference between user-defined and built-in functions. Write a program using `display_odd()` to print odd numbers from 2 to 50.

A ==yellow:Function== is a reusable block of code designed to perform a specific task. Functions make programs modular, clean, and easy to debug.

1. ==yellow:Built-in Functions==:
These are pre-defined functions already available in Python's standard library. We can call them directly without writing their definition. Examples: `print()`, `len()`, `sum()`, `max()`, `type()`, `range()`.

2. ==yellow:User-defined Functions==:
These are functions created by the programmer using the ==yellow:`def` keyword== to perform a custom task as per program requirements.

Comparison between Built-in and User-defined Functions:

| Basis | Built-in Functions | User-defined Functions |
|---|---|---|
| Definition | Already defined in Python | Created by the user using `def` |
| Purpose | Common general-purpose tasks | Specific custom logic in a program |
| Customization | Cannot easily alter internal code | Fully customizable parameters and logic |
| Examples | `len()`, `input()`, `sorted()` | `display_odd()`, `calculate_tax()` |

Program using `display_odd()` to print odd numbers from 2 to 50:

```python
def display_odd():
    print("Odd numbers from 2 to 50:")
    for num in range(2, 51):
        if num % 2 != 0:
            print(num, end=" ")

# Calling the user-defined function
display_odd()
```

Output:
```text
Odd numbers from 2 to 50:
3 5 7 9 11 13 15 17 19 21 23 25 27 29 31 33 35 37 39 41 43 45 47 49
```

Explanation:
Here `display_odd()` is a ==yellow:user-defined function==, whereas `range()` and `print()` inside it are ==yellow:built-in functions==. The modulo operator `%` checks whether the remainder after dividing by 2 is non-zero.

---

### 3. File Handling: Explain Python file handling and list commonly used file methods.

==yellow:File Handling== in Python refers to creating, reading, updating, and deleting files stored permanently on disk. Unlike variables in RAM, files keep data safe even after the program ends.

Python uses the built-in ==yellow:`open(filename, mode)`== function to open a file and returns a file object.

Common File Opening Modes:
- `r`: ==yellow:Read mode== (default). Opens an existing file for reading; gives an error if the file does not exist.
- `w`: ==yellow:Write mode==. Creates a new file or overwrites existing content.
- `a`: ==yellow:Append mode==. Adds new content at the end of the file without erasing old data.
- `x`: ==yellow:Exclusive creation==. Creates a new file and raises an error if it already exists.
- `r+`: Opens file for both reading and writing.
- `b` / `t`: Binary mode (e.g., images) or text mode (default).

Commonly Used File Methods:
1. `read(n)`: Reads the entire file content or the first `n` characters.
2. `readline()`: Reads one single line at a time from the file.
3. `readlines()`: Reads all lines and returns them as a ==yellow:list of strings==.
4. `write(str)`: Writes a single string to the file.
5. `writelines(list)`: Writes a list of strings to the file.
6. `close()`: Closes the file and frees system resources.
7. `seek(offset)`: Moves the file cursor to a specific byte position.
8. `tell()`: Returns the current position of the file cursor.

Example using `with` Statement (Recommended Practice):
Using `with open(...)` automatically closes the file even if an error occurs.

```python
# Writing to a file
with open("notes.txt", "w") as file:
    file.write("Hello Python!\n")
    file.writelines(["Line 1\n", "Line 2\n"])

# Reading from a file
with open("notes.txt", "r") as file:
    content = file.read()
    print(content)
```

---

### 4. Python Operators: Explain different Python operators with examples.

==yellow:Operators== are special symbols or keywords in Python used to perform operations on variables and values (called operands).

Python classifies operators into seven main categories:

1. ==yellow:Arithmetic Operators== (Mathematical calculations):
Used for addition (`+`), subtraction (`-`), multiplication (`*`), division (`/`), floor division (`//`), modulus (`%`), and exponentiation (`**`).

```python
a, b = 10, 3
print(a + b)   # 13
print(a // b)  # 3 (integer division)
print(a % b)   # 1 (remainder)
print(a ** b)  # 1000 (10 power 3)
```

2. ==yellow:Relational / Comparison Operators== (Compare values and return `True` or `False`):
Includes `==` (equal), `!=` (not equal), `>`, `<`, `>=`, `<=`.

```python
print(10 > 5)   # True
print(10 == 5)  # False
```

3. ==yellow:Assignment Operators== (Assign and update values):
Includes `=`, `+=`, `-=`, `*=`, `/=`.

```python
x = 5
x += 3   # same as x = x + 3 -> 8
```

4. ==yellow:Logical Operators== (Combine conditional statements):
Includes `and`, `or`, `not`.

```python
print(10 > 5 and 8 > 3)  # True
print(not(10 > 5))       # False
```

5. ==yellow:Membership Operators== (Check presence in a sequence):
Includes `in` and `not in`.

```python
fruits = ["apple", "mango"]
print("apple" in fruits)     # True
print("grape" not in fruits) # True
```

6. ==yellow:Identity Operators== (Compare memory location of objects):
Includes `is` and `is not`.

```python
a = [1, 2]
b = a
print(a is b)  # True
```

7. ==yellow:Bitwise Operators== (Operate on binary bits):
Includes `&` (AND), `|` (OR), `^` (XOR), `~` (NOT), `<<` (left shift), `>>` (right shift).

```python
print(5 & 3)   # 1 (0101 & 0011 = 0001)
```

---

### 5. Programming Problems: Check whether a positive integer is a palindrome; write a program to sort a list in ascending order.

Part A: Check Positive Integer Palindrome

A ==yellow:Palindrome Number== is a number that reads the same backward and forward (for example, `121`, `1331`, `454`).

Logic:
We extract digits from the end using `% 10`, build the reversed number by multiplying the reversed variable by `10` and adding the digit, and reduce the original number using `// 10`. Finally, we compare the reversed number with the original number.

```python
num = int(input("Enter a positive integer: "))

if num <= 0:
    print("Please enter a positive integer.")
else:
    original = num
    rev = 0
    while num > 0:
        digit = num % 10
        rev = rev * 10 + digit
        num = num // 10

    if original == rev:
        print(original, "is a Palindrome number.")
    else:
        print(original, "is NOT a Palindrome number.")
```

Sample Output:
```text
Enter a positive integer: 121
121 is a Palindrome number.
```

Part B: Sort a List in Ascending Order

Method 1: Without using built-in `sort()` (using ==yellow:Bubble Sort== logic, preferred in exams):

```python
nums = [45, 12, 89, 23, 7]
n = len(nums)

for i in range(n):
    for j in range(0, n - i - 1):
        if nums[j] > nums[j + 1]:
            nums[j], nums[j + 1] = nums[j + 1], nums[j]

print("Sorted list in ascending order:", nums)
```

Method 2: Using built-in `sort()` method:

```python
nums = [45, 12, 89, 23, 7]
nums.sort()
print("Sorted list:", nums)
```

Output:
```text
Sorted list in ascending order: [7, 12, 23, 45, 89]
```

---

## Unit II: Data Analysis

### 1. Qualitative and Quantitative Analysis: Compare both approaches with examples.

In data analytics, data and analysis approaches are broadly divided into two categories: ==yellow:Qualitative Analysis== and ==yellow:Quantitative Analysis==. Understanding both helps an analyst choose the right tools and answer different kinds of business questions.

1. ==yellow:Qualitative Analysis==:
It deals with ==yellow:non-numerical, descriptive data== such as text, opinions, interviews, images, audio, and observations. It focuses on understanding "why" and "how" something happens by identifying patterns, themes, and sentiments.

Examples:
- Reading customer product reviews to understand why users are unhappy with delivery speed.
- Analyzing employee feedback surveys or interview transcripts.

2. ==yellow:Quantitative Analysis==:
It deals with ==yellow:numerical and measurable data== that can be counted, calculated, and analyzed using mathematics and statistics. It focuses on answering "how much", "how many", or "how often".

Examples:
- Calculating monthly sales revenue, average marks of students, or website conversion rates.
- Measuring daily website traffic or product defect percentages.

Comparison Table:

| Feature | Qualitative Analysis | Quantitative Analysis |
|---|---|---|
| Type of Data | Non-numerical (text, words, categories) | Numerical (numbers, counts, percentages) |
| Focus | Meanings, opinions, reasons ("Why?") | Measurements, counts, trends ("How much?") |
| Data Collection | Interviews, open-ended surveys, reviews | Sensors, databases, transactions, polls |
| Analysis Methods | Thematic coding, sentiment analysis | Mean, median, regression, charts |
| Tools Used | NVivo, NLP libraries, manual coding | Python (NumPy, Pandas), Excel, SQL |
| Result Format | Descriptive summaries and insights | Tables, numbers, graphs, statistical models |

Conclusion:
Both approaches complement each other. For example, quantitative analysis tells a company that sales dropped by 15%, while qualitative analysis of reviews explains that customers disliked the new packaging.

---

### 2. Data Analysis Process: Explain the steps of data analysis in order.

The ==yellow:Data Analysis Process== is a structured, step-by-step workflow used to convert raw data into meaningful insights for decision-making.

Steps in Proper Order:

1. ==yellow:Defining the Problem / Objective==:
First, clearly identify the business question or goal. For example: "Why did customer churn increase last quarter?" Without a clear goal, analysis becomes unfocused.

2. ==yellow:Data Collection==:
Gather relevant raw data from multiple sources such as CSV files, SQL databases, APIs, surveys, web logs, or company records.

3. ==yellow:Data Cleaning (Data Wrangling)==:
Raw data is often messy. In this step, we remove ==yellow:duplicate records==, handle ==yellow:missing values== (`NaN`), fix formatting errors, and correct wrong data types. This takes the largest share of an analyst's time.

4. ==yellow:Data Exploration (EDA - Exploratory Data Analysis)==:
Analyze the cleaned data using summary statistics (mean, median, min, max) and basic charts to understand data distribution, patterns, correlations, and outliers.

5. ==yellow:Data Modeling and Analysis==:
Apply statistical techniques, grouping, filtering, or machine learning models (like regression or clustering) to test hypotheses and extract deeper insights.

6. ==yellow:Data Visualization==:
Represent findings visually using ==yellow:charts and dashboards== (bar charts, line graphs, scatter plots, pie charts) so trends are easy to spot.

7. ==yellow:Interpretation and Reporting (Communication)==:
Translate technical results into clear, actionable business recommendations and present them to stakeholders through reports or presentations.

Summary: Following these seven ordered steps ensures accuracy, reduces bias, and leads to reliable data-driven decisions.

---

### 3. Data Analyst’s Knowledge Domains: Explain the knowledge domains of a data analyst and their importance.

A ==yellow:Data Analyst== needs a balanced combination of technical, mathematical, business, and communication skills. These areas are called the ==yellow:Knowledge Domains== of a data analyst.

Key Knowledge Domains:

1. ==yellow:Programming and Technical Skills==:
Knowledge of tools like ==yellow:Python== (NumPy, Pandas, Matplotlib), ==yellow:SQL==, and Excel is essential for loading, cleaning, querying, and automating tasks on large datasets.

2. ==yellow:Mathematics and Statistics==:
Concepts like mean, median, standard deviation, probability, hypothesis testing, and correlation allow analysts to verify whether observed trends are real or just random noise.

3. ==yellow:Domain / Business Knowledge==:
Understanding the specific industry (healthcare, finance, e-commerce, education) helps the analyst ask the right questions and know which metrics actually matter to the organization.

4. ==yellow:Data Visualization and Storytelling==:
Knowing how to build clear charts, graphs, and dashboards (using Matplotlib, Seaborn, Power BI, or Tableau) turns complex tables into easy-to-understand visuals.

5. ==yellow:Data Management and Wrangling==:
Understanding databases, file formats (CSV, JSON, Excel), data cleaning rules, and privacy principles ensures reliable and ethical data handling.

6. ==yellow:Communication and Critical Thinking==:
An analyst must think logically to detect anomalies and clearly explain technical insights to non-technical managers in simple language.

Importance of Knowledge Domains:
- Prevents misinterpretation of numbers and wrong business decisions.
- Bridges the gap between raw technical data and real-world business strategy.
- Increases efficiency, accuracy, and credibility of insights delivered to leadership.

---

### 4. Nature of Data: Explain the nature of data with examples.

The ==yellow:Nature of Data== describes the characteristics, structure, format, and measurement type of collected information. Recognizing the nature of data helps decide how to store, clean, and analyze it.

1. Based on ==yellow:Structure==:
- ==yellow:Structured Data==: Organized neatly into rows and columns inside tables or databases. Easy to search and analyze. Example: Student marks table, bank transactions.
- ==yellow:Unstructured Data==: Has no predefined table format. Requires special processing before analysis. Example: Emails, PDFs, social media posts, images, videos.
- ==yellow:Semi-Structured Data==: Does not fit in strict relational tables but contains tags or key-value markers to separate fields. Example: JSON files, XML files, HTML pages.

2. Based on ==yellow:Type / Measurability==:
- ==yellow:Qualitative (Categorical) Data==: Represents qualities or labels.
  - Nominal Data: Labels without natural order (e.g., Red, Blue, Green; Cities).
  - Ordinal Data: Labels with meaningful rank or order (e.g., Low, Medium, High; Grades A, B, C).
- ==yellow:Quantitative (Numerical) Data==: Represents numbers.
  - Discrete Data: Countable whole numbers (e.g., number of students in a class = 45).
  - Continuous Data: Measurable values that can take decimals (e.g., height = 172.5 cm, temperature = 36.6 C).

3. Based on ==yellow:Time Dimension==:
- ==yellow:Cross-Sectional Data==: Data collected at a single point in time (e.g., exam scores of 2026 batch).
- ==yellow:Time-Series Data==: Data recorded sequentially over regular time intervals (e.g., daily stock prices or monthly temperature).

Importance: Choosing the wrong chart or statistic for a data type produces meaningless results; for instance, calculating the average of city names makes no sense.

---

### 5. Data Analysis Objectives: Define data analysis and write its main objectives.

Definition:
==yellow:Data Analysis== is the systematic process of inspecting, cleaning, transforming, and modeling raw data in order to discover useful information, identify patterns, draw conclusions, and support informed decision-making.

Main Objectives of Data Analysis:

1. ==yellow:Decision Making==:
To replace guesswork with solid, evidence-based facts so organizations make smarter strategic choices.

2. ==yellow:Identifying Trends and Patterns==:
To uncover hidden patterns, seasonal changes, and long-term growth or decline across sales, traffic, or performance data.

3. ==yellow:Problem Solving and Root Cause Discovery==:
To diagnose why an issue occurred (e.g., finding out which branch or product caused a profit drop).

4. ==yellow:Predicting Future Outcomes==:
To forecast future demand, revenue, customer behavior, or equipment failure using historical data trends.

5. ==yellow:Improving Efficiency and Reducing Cost==:
To detect waste, delays, and operational bottlenecks so businesses can optimize resources and save money.

6. ==yellow:Understanding Customer Behavior==:
To know customer preferences, buying habits, and satisfaction levels for building better products and personalized marketing.

7. ==yellow:Risk Detection and Fraud Prevention==:
To spot unusual outliers or suspicious transactions early (such as banking fraud or system errors).

Conclusion: Overall, the main purpose of data analysis is to convert raw numbers into clear knowledge that creates measurable value.

---

## Unit III: NumPy

### 1. NumPy ndarray: What is NumPy ndarray? Explain its attributes and basic operations with examples.

==yellow:NumPy== (Numerical Python) is a core Python library used for fast scientific and numerical computing. Its central data structure is the ==yellow:`ndarray`== (N-dimensional array).

An `ndarray` is a ==yellow:homogeneous, fixed-size multidimensional grid== of values of the same data type. Unlike Python lists, NumPy arrays store data in contiguous memory blocks, making mathematical operations up to 50x faster.

Important Attributes of `ndarray`:
1. `ndim`: Returns the number of dimensions (axes) of the array.
2. `shape`: Returns a tuple showing the size along each dimension `(rows, columns)`.
3. `size`: Returns the total number of elements in the array.
4. `dtype`: Returns the data type of elements (e.g., `int64`, `float64`).
5. `itemsize`: Returns the memory size (in bytes) of each individual element.

Example of Attributes and Basic Operations:

```python
import numpy as np

arr = np.array([[10, 20, 30], [40, 50, 60]])

# Attributes
print("Dimensions:", arr.ndim)       # 2
print("Shape:", arr.shape)           # (2, 3)
print("Total Elements:", arr.size)   # 6
print("Data Type:", arr.dtype)       # int64
print("Item Size:", arr.itemsize)    # 8 bytes

# Basic Operations
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print("Addition:", a + b)            # [5 7 9]
print("Multiply by 2:", a * 2)       # [2 4 6]
print("Sum:", np.sum(arr))           # 210
print("Mean:", np.mean(arr))         # 35.0
```

Advantages of `ndarray`: Fast execution, compact memory usage, vectorized math without loops, and rich built-in functions.

---

### 2. Indexing and Slicing: Explain indexing, slicing, and iteration in a NumPy array with examples.

NumPy provides clean ways to access specific elements, extract sub-arrays, and loop through array values.

1. ==yellow:Indexing==:
Indexing accesses a single element using its position (`0`-based index). Negative indexing accesses elements from the end (`-1` is the last element). In 2D arrays, we use `[row, column]`.

```python
import numpy as np

arr1d = np.array([10, 20, 30, 40, 50])
print(arr1d[0])     # 10
print(arr1d[-1])    # 50

arr2d = np.array([[1, 2, 3], [4, 5, 6]])
print(arr2d[1, 2])  # 6 (row 1, col 2)
```

2. ==yellow:Slicing==:
Slicing extracts a range of elements using the syntax `start:stop:step` (where `stop` is excluded). Note that a NumPy slice returns a ==yellow:view== of the original array, not a copy.

```python
print(arr1d[1:4])     # [20 30 40]
print(arr1d[::2])     # [10 30 50]

# Slicing a 2D array: all rows, columns 0 to 1
print(arr2d[:, 0:2])
# Output:
# [[1 2]
#  [4 5]]
```

3. ==yellow:Iteration==:
Iteration means traversing elements one by one.
- Using normal `for` loop: iterates over the first axis (rows in 2D).
- Using ==yellow:`np.nditer()`==: iterates over every scalar element regardless of array dimensions.

```python
# Iterating 2D array row by row
for row in arr2d:
    print("Row:", row)

# Iterating each element using np.nditer()
for val in np.nditer(arr2d):
    print(val, end=" ")   # 1 2 3 4 5 6
```

Summary: Indexing picks single items, slicing extracts subsets cleanly, and `np.nditer()` simplifies element-by-element looping in multidimensional arrays.

---

### 3. Vectorization and Broadcasting: Explain the need and working examples for both concepts.

1. ==yellow:Vectorization==:
Vectorization means performing mathematical operations on entire arrays at once ==yellow:without writing explicit Python `for` loops==.

Need for Vectorization:
- Standard Python loops run slowly element by element because of dynamic type checking on each iteration.
- Vectorized NumPy operations execute compiled C code internally, making execution ==yellow:much faster== and the code shorter and cleaner.

Example of Vectorization:

```python
import numpy as np

a = np.array([1, 2, 3, 4])
b = np.array([10, 20, 30, 40])

# Vectorized addition (no loop needed)
result = a + b
print("Vectorized sum:", result)   # [11 22 33 44]
print("Squared:", a ** 2)          # [1 4 9 16]
```

2. ==yellow:Broadcasting==:
Broadcasting is a NumPy mechanism that allows arithmetic operations between ==yellow:arrays of different shapes== by automatically expanding the smaller array across the larger one without copying data in memory.

Need for Broadcasting:
- Often we need to add a single scalar or a 1D array to every row/column of a 2D matrix.
- Without broadcasting, we would have to manually duplicate the smaller array, wasting memory and effort.

Rules of Broadcasting:
Two dimensions are compatible when they are ==yellow:equal== OR one of them is ==yellow:`1`== (checked from right to left).

Example of Broadcasting:

```python
import numpy as np

matrix = np.array([[1, 2, 3], [4, 5, 6]])
scalar = 10
row_vec = np.array([100, 200, 300])

# Scalar broadcasting
print(matrix + scalar)
# [[11 12 13]
#  [14 15 16]]

# 1D array added to 2D matrix
print(matrix + row_vec)
# [[101 202 303]
#  [104 205 306]]
```

---

### 4. Joining and Splitting Arrays: Explain functions to join and split NumPy arrays with examples.

NumPy provides dedicated functions to combine multiple arrays into one (==yellow:Joining==) and break one array into smaller parts (==yellow:Splitting==).

Part A: Joining Arrays

1. ==yellow:`np.concatenate()`==: Joins arrays along an existing axis (`axis=0` for rows, `axis=1` for columns).
2. ==yellow:`np.vstack()`== (Vertical Stack): Stacks arrays row-wise (vertically).
3. ==yellow:`np.hstack()`== (Horizontal Stack): Stacks arrays column-wise (horizontally).

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

# Join 1D arrays
print("Concatenate:", np.concatenate((a, b)))  # [1 2 3 4 5 6]
print("Horizontal Stack:", np.hstack((a, b)))  # [1 2 3 4 5 6]
print("Vertical Stack:\n", np.vstack((a, b)))
# [[1 2 3]
#  [4 5 6]]
```

Part B: Splitting Arrays

1. ==yellow:`np.split()`==: Splits an array into equal-sized sub-arrays (raises an error if equal division is not possible).
2. ==yellow:`np.array_split()`==: Splits an array into `N` parts even when the length is not evenly divisible.
3. ==yellow:`np.vsplit()`== and ==yellow:`np.hsplit()`==: Split 2D arrays vertically (by rows) or horizontally (by columns).

```python
import numpy as np

arr = np.array([10, 20, 30, 40, 50, 60])

# Split into 3 equal parts
parts = np.split(arr, 3)
print("Equal split:", parts)  # [array([10, 20]), array([30, 40]), array([50, 60])]

# Unequal split into 4 parts
unequal = np.array_split(arr, 4)
print("Array split:", unequal)

# 2D horizontal split
mat = np.array([[1, 2, 3, 4], [5, 6, 7, 8]])
print("Horizontal split:", np.hsplit(mat, 2))
```

---

### 5. Reshaping and Flattening: Write a program to reshape and flatten a NumPy array with 1D, 2D, and 3D examples.

==yellow:Reshaping== means changing the shape (number of dimensions or size along each axis) of an array without changing its actual data. The total number of elements before and after reshaping must remain the same. We use the `reshape()` function.

==yellow:Flattening== means converting a multidimensional array (2D, 3D, etc.) back into a single 1D array using `flatten()` (returns a copy) or `ravel()` (returns a view) or `reshape(-1)`.

Program showing 1D, 2D, and 3D Reshaping and Flattening:

```python
import numpy as np

# 1. Start with a 1D array of 12 elements
arr1d = np.arange(1, 13)
print("1D Array:\n", arr1d)
print("Shape:", arr1d.shape)

# 2. Reshape 1D into 2D (3 rows, 4 columns)
arr2d = arr1d.reshape(3, 4)
print("\n2D Reshaped Array (3x4):\n", arr2d)

# 3. Reshape 1D into 3D (2 blocks, 2 rows, 3 columns)
arr3d = arr1d.reshape(2, 2, 3)
print("\n3D Reshaped Array (2x2x3):\n", arr3d)

# 4. Flattening 3D array back into 1D
flat_copy = arr3d.flatten()
print("\nFlattened 1D Array using flatten():\n", flat_copy)

# Using reshape(-1)
flat_view = arr2d.reshape(-1)
print("\nFlattened 1D Array using reshape(-1):\n", flat_view)
```

Output:
```text
1D Array:
 [ 1  2  3  4  5  6  7  8  9 10 11 12]
Shape: (12,)

2D Reshaped Array (3x4):
 [[ 1  2  3  4]
  [ 5  6  7  8]
  [ 9 10 11 12]]

3D Reshaped Array (2x2x3):
 [[[ 1  2  3]
   [ 4  5  6]]

  [[ 7  8  9]
   [10 11 12]]]

Flattened 1D Array using flatten():
 [ 1  2  3  4  5  6  7  8  9 10 11 12]
```

---

## Unit IV: Pandas

### 1. DataFrame: Define Pandas DataFrame and explain how to create it with examples.

A ==yellow:Pandas DataFrame== is a ==yellow:two-dimensional (2D), size-mutable, labeled data structure== with rows and columns, similar to an Excel spreadsheet or an SQL table. Unlike NumPy arrays, different columns in a DataFrame can store different data types (integers, strings, floats, booleans).

Key Characteristics of a DataFrame:
- Labeled axes: both rows (index) and columns have names/labels.
- Supports heterogeneous column types.
- Easy handling of missing data (`NaN`), filtering, sorting, and grouping.

Ways to Create a DataFrame:

1. From a ==yellow:Dictionary of Lists== (Most Common):

```python
import pandas as pd

data = {
    "Name": ["Aayush", "Riya", "Kabir"],
    "Age": [20, 21, 19],
    "Marks": [88, 92, 85]
}

df = pd.DataFrame(data)
print(df)
```

Output:
```text
     Name  Age  Marks
0  Aayush   20     88
1    Riya   21     92
2   Kabir   19     85
```

2. From a ==yellow:List of Dictionaries==:

```python
records = [
    {"Name": "Aayush", "Marks": 88},
    {"Name": "Riya", "Marks": 92}
]
df2 = pd.DataFrame(records, index=["S1", "S2"])
print(df2)
```

3. From a ==yellow:2D NumPy Array or List of Lists==:

```python
import numpy as np

arr = np.array([[1, 2], [3, 4]])
df3 = pd.DataFrame(arr, columns=["ColA", "ColB"])
print(df3)
```

4. From a ==yellow:Dictionary of Pandas Series== or reading external files (`pd.read_csv("file.csv")`).

Summary: DataFrame is the primary data structure in Pandas for organizing, inspecting, and transforming tabular datasets.

---

### 2. Row and Column Functions: How are functions applied element-wise, row-wise, and column-wise on a DataFrame?

Pandas allows applying custom or built-in functions across a DataFrame at three levels: ==yellow:element-wise==, ==yellow:column-wise==, and ==yellow:row-wise==.

1. ==yellow:Column-wise Function Application== (`apply()` with `axis=0`):
By default, `df.apply(func, axis=0)` passes each entire column as a Series to the function. This is useful for finding column totals, averages, or ranges.

2. ==yellow:Row-wise Function Application== (`apply()` with `axis=1`):
When we set `axis=1`, `df.apply(func, axis=1)` passes each row as a Series to the function. This is useful for calculating row totals, percentages across subjects, or combining multiple columns.

3. ==yellow:Element-wise Function Application== (`map()` / `applymap()`):
`df.map(func)` (called `applymap()` in older Pandas versions) applies a function independently to every single cell in the DataFrame. On a single column (Series), `df["Col"].map(func)` works element-wise.

Complete Working Example:

```python
import pandas as pd

df = pd.DataFrame({
    "Math": [80, 90, 70],
    "Science": [85, 95, 75]
})

# 1. Column-wise (axis=0): mean of each subject
col_avg = df.apply(lambda col: col.mean(), axis=0)
print("Column-wise Mean:\n", col_avg)

# 2. Row-wise (axis=1): total marks of each student
row_total = df.apply(lambda row: row["Math"] + row["Science"], axis=1)
print("\nRow-wise Total:\n", row_total)

# 3. Element-wise: add 5 grace marks to every single cell
grace_df = df.map(lambda x: x + 5)
print("\nElement-wise (+5 Grace):\n", grace_df)
```

Output:
```text
Column-wise Mean:
 Math       80.0
Science    85.0
dtype: float64

Row-wise Total:
 0    165
1    185
2    145
dtype: int64

Element-wise (+5 Grace):
    Math  Science
0    85       90
1    95      100
2    75       80
```

---

### 3. Series: What is Pandas Series? Explain its features with a suitable example.

A ==yellow:Pandas Series== is a ==yellow:one-dimensional (1D) labeled array== capable of holding data of any type (integers, strings, floats, Python objects). It can be thought of as a single column in an Excel sheet or a DataFrame.

Key Features of Pandas Series:
1. ==yellow:Labeled Index==: Every element has an associated label (index). By default it is `0, 1, 2...`, or we can assign custom labels like `"Jan"`, `"Feb"`, `"Mar"`.
2. ==yellow:Homogeneous Data==: All elements in a Series generally share a common data type (`dtype`).
3. ==yellow:Vectorized Operations==: Supports fast element-wise arithmetic (`s * 2`, `s1 + s2`) without explicit loops.
4. ==yellow:Index Alignment==: When adding two Series, Pandas automatically aligns values based on matching index labels.
5. ==yellow:Size Immutable==: Once created, the size cannot be changed directly (modifying length creates a new Series), though values inside can be modified.
6. ==yellow:Missing Data Support==: Handles missing values cleanly using `NaN` and methods like `isnull()`, `fillna()`.

Example of Creating and Using a Series:

```python
import pandas as pd

# Creating a Series with custom index
marks = pd.Series([85, 92, 78, 90], index=["Math", "Python", "Physics", "DBMS"])

print("Series:\n", marks)
print("\nPython Marks:", marks["Python"])     # 92
print("Subjects > 80:\n", marks[marks > 80])  # Filtering
print("\nAverage Marks:", marks.mean())       # 86.25
```

Output:
```text
Series:
 Math       85
Python     92
Physics    78
DBMS       90
dtype: int64

Python Marks: 92
Subjects > 80:
 Math      85
Python    92
DBMS      90
dtype: int64

Average Marks: 86.25
```

---

### 4. Categorical Data: Explain categorical data in Pandas with an example.

==yellow:Categorical Data== in Pandas represents variables that take on a ==yellow:limited, fixed number of possible values== (called categories). Examples include gender (`Male`, `Female`), grades (`A`, `B`, `C`), days of the week, or sizes (`Small`, `Medium`, `Large`).

Why Use Categorical Data in Pandas?
1. ==yellow:Saves Memory==: Instead of repeating long string values thousands of times, Pandas stores integer codes pointing to unique category strings.
2. ==yellow:Faster Performance==: Sorting, grouping, and comparisons execute much faster.
3. ==yellow:Logical Ordering==: Supports custom ordinal sorting (e.g., `Low < Medium < High`) rather than alphabetical sorting (`High, Low, Medium`).

Creating and Using Categorical Data:

```python
import pandas as pd

# Creating an ordered Categorical Series
sizes = pd.Series(["Medium", "Small", "Large", "Small"])
cat_sizes = pd.Categorical(
    sizes,
    categories=["Small", "Medium", "Large"],
    ordered=True
)

df = pd.DataFrame({"Item": ["Shirt", "Cap", "Jacket", "Socks"], "Size": cat_sizes})

print("DataFrame sorted by logical Size:\n", df.sort_values("Size"))
print("\nCategories:", df["Size"].cat.categories)
print("Value Counts:\n", df["Size"].value_counts())
```

Output:
```text
DataFrame sorted by logical Size:
      Item    Size
1     Cap   Small
3   Socks   Small
0   Shirt  Medium
2  Jacket   Large

Categories: Index(['Small', 'Medium', 'Large'], dtype='object')
Value Counts:
 Size
Small     2
Medium    1
Large     1
Name: count, dtype: int64
```

Explanation: Because `ordered=True` is set with `["Small", "Medium", "Large"]`, sorting places `Small` before `Medium` and `Medium` before `Large`.

---

### 5. Window Functions: Explain Pandas window and statistical functions with examples.

==yellow:Window Functions== in Pandas perform calculations over a ==yellow:sliding or expanding subset (window) of rows== rather than a single row. They are widely used in time-series data, stock prices, weather analysis, and smoothing noisy signals.

Common Statistical Functions in Pandas:
`mean()`, `sum()`, `min()`, `max()`, `median()`, `std()` (standard deviation), `var()` (variance), `count()`, and `describe()`.

Types of Window Functions in Pandas:

1. ==yellow:Rolling Window== (`rolling(window=n)`):
Takes a fixed-size window of `n` consecutive rows and slides it down step by step to compute statistics such as moving averages.

2. ==yellow:Expanding Window== (`expanding()`):
Starts from the first row and gradually expands to include all preceding rows up to the current row (useful for cumulative mean or running total).

3. ==yellow:Exponentially Weighted Window== (`ewm()`):
Assigns higher weight to more recent observations and exponentially decreasing weights to older values.

Example Program:

```python
import pandas as pd

sales = pd.Series([100, 120, 140, 160, 200])

# Basic statistical summary
print("Overall Mean:", sales.mean())
print("Standard Deviation:", round(sales.std(), 2))

# 1. Rolling Window (3-day Moving Average)
rolling_avg = sales.rolling(window=3).mean()
print("\n3-Period Rolling Mean:\n", rolling_avg)

# 2. Expanding Window (Cumulative Mean)
expanding_avg = sales.expanding().mean()
print("\nExpanding Mean:\n", expanding_avg)
```

Output:
```text
Overall Mean: 144.0
Standard Deviation: 38.47

3-Period Rolling Mean:
 0      NaN
1      NaN
2    120.0
3    140.0
4    166.666667
dtype: float64

Expanding Mean:
 0    100.0
1    110.0
2    120.0
3    130.0
4    144.0
dtype: float64
```

Note: The first two rows of a 3-period rolling window are `NaN` because 3 values are not yet available.

---

### 6. CSV and GroupBy: Load a DataFrame from a CSV file; explain `groupby()` and adding a column to a DataFrame with examples.

1. ==yellow:Loading a DataFrame from a CSV File==:
A CSV (Comma-Separated Values) file stores tabular text data separated by commas. Pandas loads it into a DataFrame using ==yellow:`pd.read_csv()`==.

```python
import pandas as pd

# Loading data from CSV file
df = pd.read_csv("students.csv")
print(df.head())   # Displays first 5 rows
```

2. ==yellow:Adding a New Column to a DataFrame==:
We can add a new column directly by assigning a list, scalar, or calculation from existing columns using `df["NewCol"] = ...`.

3. ==yellow:Grouping Data with `groupby()`==:
The ==yellow:`groupby()`== function follows the ==yellow:Split-Apply-Combine== strategy:
- Split the data into groups based on column values (e.g., by Department).
- Apply an aggregation function (`sum()`, `mean()`, `count()`, `max()`).
- Combine the results into a summary table.

Complete Working Example:

```python
import pandas as pd

# Example DataFrame (like data loaded from students.csv)
df = pd.DataFrame({
    "Name": ["Aayush", "Riya", "Aman", "Neha"],
    "Dept": ["CSE", "IT", "CSE", "IT"],
    "Marks": [85, 90, 75, 80]
})

# Adding a new column based on existing column
df["Result"] = ["Pass" if m >= 40 else "Fail" for m in df["Marks"]]
df["Bonus_Marks"] = df["Marks"] + 5
print("DataFrame with New Columns:\n", df)

# Using groupby() to calculate average marks per department
dept_avg = df.groupby("Dept")["Marks"].mean()
print("\nDepartment-wise Average Marks:\n", dept_avg)
```

Output:
```text
DataFrame with New Columns:
      Name Dept  Marks Result  Bonus_Marks
0  Aayush  CSE     85   Pass           90
1    Riya   IT     90   Pass           95
2    Aman  CSE     75   Pass           80
3    Neha   IT     80   Pass           85

Department-wise Average Marks:
 Dept
CSE    80.0
IT     85.0
Name: Marks, dtype: float64
```

---

## Unit V: Matplotlib

### 1. Histogram: What is a histogram, explain its purpose, and write Matplotlib code.

A ==yellow:Histogram== is a graphical chart used to display the ==yellow:frequency distribution of continuous numerical data==. It looks similar to a bar chart, but there are no gaps between bars because the x-axis represents continuous intervals called ==yellow:bins==.

Purpose of a Histogram:
1. Shows how numerical values are spread (shape of distribution: normal, skewed left, skewed right).
2. Identifies where most data values are concentrated.
3. Helps spot ==yellow:outliers== and unusual gaps in data.
4. Useful for analyzing student exam marks, age groups, salaries, and sensor measurements.

Matplotlib Code (`plt.hist()`):

```python
import matplotlib.pyplot as plt

marks = [42, 55, 58, 62, 65, 68, 70, 72, 75, 78, 82, 85, 88, 92, 95]

plt.hist(marks, bins=5, color="skyblue", edgecolor="black")
plt.title("Distribution of Student Marks")
plt.xlabel("Marks Range")
plt.ylabel("Number of Students (Frequency)")
plt.grid(axis="y", linestyle="--", alpha=0.6)
plt.show()
```

Key Parameters:
- `bins`: Number of intervals (or custom list of bin boundaries).
- `color`: Fill color of bars.
- `edgecolor`: Border color around each bar to keep intervals clear.

---

### 2. Pie Chart: Write Matplotlib code to create a pie chart with labels, legend, and an exploded wedge.

A ==yellow:Pie Chart== is a circular statistical chart divided into slices (wedges) to show the ==yellow:percentage or proportional share== of each category out of 100%.

Important Options in `plt.pie()`:
- `labels`: Names of each slice.
- `autopct`: Displays percentage values inside slices (e.g., `"%1.1f%%"`).
- `explode`: Pulls a specific slice outward to highlight it.
- `legend()`: Displays a color key outside/beside the chart.

Matplotlib Code:

```python
import matplotlib.pyplot as plt

languages = ["Python", "JavaScript", "Java", "C++"]
usage = [40, 30, 20, 10]
explode_slice = [0.1, 0, 0, 0]   # Explode the Python slice outward

plt.pie(
    usage,
    labels=languages,
    explode=explode_slice,
    autopct="%1.1f%%",
    startangle=90,
    shadow=True
)

plt.title("Programming Language Popularity")
plt.legend(languages, title="Languages", loc="best")
plt.axis("equal")   # Keeps pie chart perfectly circular
plt.show()
```

Explanation:
Here `explode=[0.1, 0, 0, 0]` pushes the first wedge (`Python`) outward by 10% of the radius, making it stand out clearly, while `plt.legend()` lists all categories neatly.

---

### 3. Scatter Plot: How is a scatter plot created? Explain with a suitable example and uses.

A ==yellow:Scatter Plot== uses dots on a 2D coordinate plane to show the ==yellow:relationship or correlation between two numerical variables== (one on the x-axis and one on the y-axis).

How to Create a Scatter Plot:
We use Matplotlib's ==yellow:`plt.scatter(x, y)`== function, where `x` and `y` are arrays or lists of equal length. We can also customize dot size (`s`), dot color (`c`), marker style (`marker`), and transparency (`alpha`).

Example Program (Study Hours vs Exam Score):

```python
import matplotlib.pyplot as plt

study_hours = [1, 2, 3, 4, 5, 6, 7, 8]
exam_scores = [35, 45, 50, 60, 68, 78, 85, 94]

plt.scatter(study_hours, exam_scores, color="green", s=80, marker="o")
plt.title("Study Hours vs Exam Score")
plt.xlabel("Hours Studied")
plt.ylabel("Exam Score (%)")
plt.grid(True, linestyle="--", alpha=0.5)
plt.show()
```

Uses of Scatter Plot:
1. ==yellow:Correlation Detection==: Shows whether two variables have positive, negative, or zero correlation.
2. ==yellow:Outlier Identification==: Data points far away from the main cluster are immediately visible.
3. ==yellow:Cluster Discovery==: Helps visualize natural groupings before applying clustering algorithms.
4. ==yellow:Trend Analysis==: Useful in regression modeling (e.g., height vs weight, advertising spend vs sales).

---

### 4. Bar Charts: Write Matplotlib code to create vertical and horizontal bar charts.

A ==yellow:Bar Chart== compares ==yellow:categorical data== using rectangular bars whose lengths or heights are proportional to their values.

- ==yellow:Vertical Bar Chart==: Created using `plt.bar(x, height)`. Categories are placed along the x-axis.
- ==yellow:Horizontal Bar Chart==: Created using `plt.barh(y, width)`. Categories are placed along the y-axis (useful when category names are long).

Matplotlib Code for Vertical and Horizontal Bar Charts:

```python
import matplotlib.pyplot as plt

subjects = ["Python", "DBMS", "DSA", "OS"]
scores = [92, 85, 78, 88]

# 1. Vertical Bar Chart
plt.figure(figsize=(10, 4))

plt.subplot(1, 2, 1)
plt.bar(subjects, scores, color="steelblue", width=0.5)
plt.title("Vertical Bar Chart")
plt.xlabel("Subjects")
plt.ylabel("Marks")

# 2. Horizontal Bar Chart
plt.subplot(1, 2, 2)
plt.barh(subjects, scores, color="orange", height=0.5)
plt.title("Horizontal Bar Chart")
plt.xlabel("Marks")
plt.ylabel("Subjects")

plt.tight_layout()
plt.show()
```

Explanation:
In `plt.bar()`, `width` controls bar thickness, whereas in `plt.barh()`, `height` controls bar thickness. `plt.tight_layout()` prevents text from overlapping between the two plots.

---

### 5. Line Chart: Create a line chart and set title, labels, color, line style, and markers.

A ==yellow:Line Chart== connects individual data points with straight line segments. It is mainly used to show ==yellow:continuous trends or changes over time== (such as daily temperature or monthly sales).

Customization Options in `plt.plot()`:
- `plt.title()`: Adds a heading to the chart.
- `plt.xlabel()` and `plt.ylabel()`: Labels horizontal and vertical axes.
- `color`: Sets line color (`"red"`, `"#1f77b4"`, etc.).
- `linestyle`: Sets line style (`"-"` solid, `"--"` dashed, `":"` dotted, `"-."` dash-dot).
- `marker`: Highlights each data point (`"o"` circle, `"s"` square, `"^"` triangle, `"*"` star).
- `linewidth` and `markersize`: Adjust thickness and marker size.

Matplotlib Code:

```python
import matplotlib.pyplot as plt

days = ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat"]
visitors = [120, 150, 135, 180, 210, 250]

plt.plot(
    days,
    visitors,
    color="purple",
    linestyle="--",
    linewidth=2,
    marker="o",
    markersize=8,
    label="Website Visitors"
)

plt.title("Daily Website Visitors")
plt.xlabel("Day of Week")
plt.ylabel("Number of Visitors")
plt.legend()
plt.grid(True, alpha=0.4)
plt.show()
```

---

### 6. Matplotlib Architecture: Explain the layers of Matplotlib architecture.

Matplotlib is structured into a ==yellow:three-layer architecture==. Separating responsibilities across layers makes Matplotlib flexible enough to run inside scripts, Jupyter notebooks, web servers, and GUI apps.

The Three Layers (Bottom to Top):

1. ==yellow:Backend Layer== (Bottom Layer):
This layer handles the low-level communication with the output device or user interface (screen, PNG file, PDF, SVG). It consists of three main components:
- `FigureCanvas`: The drawing area (paper) on which the plot is rendered.
- `Renderer`: The paintbrush that actually draws lines, shapes, and text onto the canvas.
- `Event`: Handles user mouse clicks and keyboard actions for interactive windows.

2. ==yellow:Artist Layer== (Middle Layer):
Everything visible on a plot (Figure, Axes, Title, Line, Text, Legend, Ticks) is an ==yellow:Artist object==. The Artist layer controls styling, placement, colors, and shapes, and tells the Renderer how to draw them.
- Container Artists: `Figure`, `Axes`, `Axis`.
- Primitive Artists: `Line2D`, `Rectangle`, `Text`.

3. ==yellow:Scripting Layer== (`pyplot` - Top Layer):
This is the high-level user-friendly interface (`import matplotlib.pyplot as plt`). Designed for data analysts and scientists, it provides simple commands like `plt.plot()`, `plt.bar()`, `plt.title()`, and automatically creates the underlying Figure, Axes, and Backend objects behind the scenes.

Summary:
Scripting Layer (`pyplot`) makes plotting easy, Artist Layer designs every chart component, and Backend Layer renders the final output on screen or image files.

---

### 7. Multiple Figures and Axes: How are multiple figures and axes created? Give a program.

In Matplotlib, a ==yellow:Figure== is the overall window or canvas (`plt.figure()`), while an ==yellow:Axes== is a single individual plot inside that figure (containing x-axis, y-axis, title, and data). A single Figure can contain multiple Axes (subplots), and a program can also open multiple separate Figures.

Ways to Create Multiple Figures and Axes:
1. ==yellow:Multiple Figures==: Call `plt.figure(1)`, `plt.figure(2)` to open separate chart windows.
2. ==yellow:Multiple Axes inside One Figure==:
   - `plt.subplots(rows, cols)`: Creates a grid of Axes objects (`fig, axes = plt.subplots(1, 2)`).
   - `plt.subplot(rows, cols, index)`: Adds plots sequentially into grid cells.

Working Program:

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4]
y1 = [2, 4, 6, 8]
y2 = [1, 4, 9, 16]

# Figure 1 containing Two Axes (1 row, 2 columns)
fig, ax = plt.subplots(1, 2, figsize=(9, 4))

ax[0].plot(x, y1, color="blue", marker="o")
ax[0].set_title("Axes 1: Linear Growth")
ax[0].set_xlabel("X")
ax[0].set_ylabel("2X")

ax[1].bar(x, y2, color="teal")
ax[1].set_title("Axes 2: Squared Values")
ax[1].set_xlabel("X")
ax[1].set_ylabel("X^2")

fig.suptitle("Figure 1: Multiple Axes Example")
plt.tight_layout()

# Figure 2 (Separate Window)
plt.figure(2, figsize=(5, 3))
plt.plot(x, [10, 8, 6, 4], color="red", marker="s")
plt.title("Figure 2: Separate Chart")

plt.show()
```

---

### 8. Monthly Temperature Plots: Plot a line plot of monthly temperatures and a bar plot of quarterly averages.

To solve this problem cleanly, we store the 12 monthly temperatures, compute the ==yellow:average of every 3 months== (Q1 = Jan-Mar, Q2 = Apr-Jun, Q3 = Jul-Sep, Q4 = Oct-Dec), and display both charts together using `plt.subplots()`.

Complete Python Program:

```python
import matplotlib.pyplot as plt
import numpy as np

# 12 Monthly average temperatures (in Celsius)
months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun",
          "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"]
temps = [18, 21, 27, 34, 39, 36, 31, 30, 29, 27, 22, 18]

# Calculate Quarterly Averages (3 months per quarter)
q1 = np.mean(temps[0:3])    # Jan - Mar
q2 = np.mean(temps[3:6])    # Apr - Jun
q3 = np.mean(temps[6:9])    # Jul - Sep
q4 = np.mean(temps[9:12])   # Oct - Dec

quarters = ["Q1 (Jan-Mar)", "Q2 (Apr-Jun)", "Q3 (Jul-Sep)", "Q4 (Oct-Dec)"]
quarterly_avg = [q1, q2, q3, q4]

# Create side-by-side subplots
fig, ax = plt.subplots(1, 2, figsize=(12, 4))

# 1. Line Plot of Monthly Temperatures
ax[0].plot(months, temps, color="crimson", marker="o", linewidth=2)
ax[0].set_title("Monthly Temperature Trend")
ax[0].set_xlabel("Month")
ax[0].set_ylabel("Temperature (C)")
ax[0].grid(True, linestyle="--", alpha=0.5)

# 2. Bar Plot of Quarterly Averages
ax[1].bar(quarters, quarterly_avg, color=["#38bdf8", "#fb923c", "#34d399", "#a78bfa"])
ax[1].set_title("Quarterly Average Temperatures")
ax[1].set_xlabel("Quarter")
ax[1].set_ylabel("Average Temperature (C)")

plt.tight_layout()
plt.show()
```

Output Explanation:
- The left subplot shows a ==yellow:line plot== tracking temperature rise toward summer (`May = 39 C`) and drop in winter (`Jan/Dec = 18 C`).
- The right subplot shows a ==yellow:bar plot== comparing the 4 quarterly averages (`Q1 = 22.0`, `Q2 = 36.3`, `Q3 = 30.0`, `Q4 = 22.3`).
