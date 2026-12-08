## Unit I: Python Fundamentals

### Q1. Explain the difference between List and Tuple in Python. Show how to access, update, and delete items with suitable examples. (8 Marks)

#### 1. Introduction

* **List** and **Tuple** are two built-in sequence data structures in Python used to store **multiple items** in a single variable.
* Both preserve **insertion order**, allow **duplicate values**, and support **indexing and slicing**.
* The biggest difference is **Mutability**: a **List can be changed** after creation, whereas a **Tuple cannot be changed**.

---

#### 2. Difference Between List and Tuple

| Basis | List (`[]`) | Tuple (`()`) |
| --- | --- | --- |
| **Mutability** | **Mutable** (can add, update, or delete items) | **Immutable** (cannot modify items once created) |
| **Syntax / Brackets** | Written inside **square brackets `[]**` | Written inside **round parentheses `()**` |
| **Performance / Speed** | **Slower** due to dynamic resizing | **Faster** because size is fixed |
| **Memory Usage** | Consumes **more memory** | Consumes **less memory** |
| **Built-in Methods** | Many methods (`append()`, `remove()`, `sort()`) | Very few methods (`count()`, `index()`) |
| **Use Case** | Used when data **changes frequently** | Used for **fixed/constant data** (e.g., coordinates, dates) |

---

#### 3. Operations on List (Access, Update, Delete)

##### 1. Creating & Accessing Items in a List

* Items are accessed using **index numbers** (`0` for first item, `-1` for last item).

```python
fruits = ['Apple', 'Banana', 'Mango', 'Orange']

print(fruits[0])      # First item -> Apple
print(fruits[-1])     # Last item  -> Orange
print(fruits[1:3])    # Slicing    -> ['Banana', 'Mango']

```

##### 2. Updating & Adding Items in a List

* Since Lists are **mutable**, we can change any item directly using its index or add new items using `.append()`.

```python
# Update existing item
fruits[1] = 'Grapes'
print(fruits)         # ['Apple', 'Grapes', 'Mango', 'Orange']

# Add new item at the end
fruits.append('Kiwi')
print(fruits)         # ['Apple', 'Grapes', 'Mango', 'Orange', 'Kiwi']

```

##### 3. Deleting Items from a List

* We can remove items using **`del`**, **`.remove()`**, or **`.pop()`**.

```python
# Delete by value
fruits.remove('Mango')

# Delete by index
del fruits[0]

print(fruits)         # ['Grapes', 'Orange', 'Kiwi']

```

---

#### 4. Operations on Tuple (Access, Update, Delete)

##### 1. Creating & Accessing Items in a Tuple

* Just like a List, Tuple items are accessed using **index numbers and slicing**.

```python
colors = ('Red', 'Green', 'Blue', 'Yellow')

print(colors[0])      # First item -> Red
print(colors[-1])     # Last item  -> Yellow
print(colors[1:3])    # Slicing    -> ('Green', 'Blue')

```

##### 2. Updating Items in a Tuple (Workaround)

* **Direct update is NOT allowed** (`colors[1] = 'Black'` gives **`TypeError`**).
* **Workaround:** Convert the Tuple into a **List**, update the item, and convert it back to a **Tuple**.

```python
temp_list = list(colors)      # Step 1: Convert to List
temp_list[1] = 'Black'        # Step 2: Update item
colors = tuple(temp_list)     # Step 3: Convert back to Tuple

print(colors)                 # ('Red', 'Black', 'Blue', 'Yellow')

```

##### 3. Deleting Items from a Tuple

* **Individual items cannot be deleted** (`del colors[0]` gives **`TypeError`**) because Tuples are immutable.
* However, we can **delete the entire Tuple** at once using the **`del` keyword**.

```python
del colors            # Deletes the whole tuple from memory

```

---

#### 5. Conclusion

* **Lists** are **mutable, flexible, and dynamic**, making them ideal for data collections that need frequent updates.
* **Tuples** are **immutable, faster, and memory-efficient**, making them best suited for storing fixed, read-only data safely.

---

### Q2. Write the difference between User-Defined and Built-in Functions in Python. Write a Python program using a `display_odd()` function to print odd numbers from 2 to 50. (8 Marks)

#### 1. Introduction to Functions

* A **Function** is a reusable block of code that performs a specific task only when it is called.
* Functions help break large programs into smaller parts, avoid repeating code, and make debugging easy.
* In Python, functions are mainly divided into **two types**:
1. **Built-in Functions**
2. **User-Defined Functions**



---

#### 2. Difference Between Built-in and User-Defined Functions

| Basis | Built-in Functions | User-Defined Functions |
| --- | --- | --- |
| **Definition** | Functions that are **already defined inside Python** and ready to use directly. | Functions **created by the programmer** to solve a specific problem. |
| **Creation** | Pre-written by Python developers; **no `def` keyword needed**. | Written by the user using the **`def` keyword**. |
| **Modification** | Internal code **cannot be changed** by the user. | Logic and parameters **can be freely edited** anytime. |
| **Purpose** | Used for **common general tasks** (input, output, length, type conversion). | Used for **custom application logic** (e.g., printing odd numbers, calculating tax). |
| **Examples** | `print()`, `len()`, `input()`, `type()`, `sum()`, `max()` | `display_odd()`, `calculate_bill()`, `check_even()` |

---

#### 3. Python Program: Print Odd Numbers from 2 to 50 using `display_odd()`

##### Logic Used

* Start a loop from **`2` to `50**` (`range(2, 51)`).
* Check if each number is **not divisible by 2** (`num % 2 != 0`).
* Print every number that satisfies the condition.

##### Program

```python
# Define the user-defined function
def display_odd():
    print("Odd numbers from 2 to 50 are:")
    for num in range(2, 51):
        if num % 2 != 0:
            print(num, end=" ")

# Call the function
display_odd()

```

##### Output

```text
Odd numbers from 2 to 50 are:
3 5 7 9 11 13 15 17 19 21 23 25 27 29 31 33 35 37 39 41 43 45 47 49

```

---

#### 4. Key Parts of the Program (Quick Explanation)

* **`def display_odd():`**: Declares the user-defined function named `display_odd`.
* **`range(2, 51)`**: Generates numbers starting from **`2` up to `50**` (since `51` is excluded).
* **`if num % 2 != 0:`**: Checks if the remainder when divided by `2` is not zero (condition for an **odd number**).
* **`display_odd()`**: Calls/executes the function to display the output.

---

#### 5. Conclusion

* **Built-in functions** provide ready-made tools for everyday programming tasks, while **user-defined functions** give programmers the flexibility to build custom, reusable logic using the **`def`** keyword.

---

### Q3. Explain File Handling in Python and list the commonly used file methods. (8 Marks)

#### 1. Introduction to File Handling

* **File Handling** in Python allows a program to **create, read, write, update, and delete files** stored permanently on a computer's disk.
* Normally, variables store data in **RAM (temporary memory)**, which disappears when the program ends. File handling saves data **permanently** in files like `.txt`, `.csv`, or `.json`.
* **4 Basic Steps of File Handling:**
1. **Open** the file (`open()`)
2. **Read / Write** data
3. **Process** the data
4. **Close** the file (`close()`)



---

#### 2. Opening a File (`open()` Function)

* Python uses the built-in **`open()`** function to open a file and return a **file object**.

##### Syntax

```python
file_object = open("filename.txt", "mode")

```

##### Common File Modes

| Mode | Name | Description |
| --- | --- | --- |
| **`"r"`** | **Read** (Default) | Opens an existing file for reading; gives an error if the file does not exist. |
| **`"w"`** | **Write** | Creates a new file or **overwrites** an existing file completely. |
| **`"a"`** | **Append** | Opens a file to **add new data at the end** without deleting old content. |
| **`"x"`** | **Create** | Creates a new file; gives an error if the file already exists. |
| **`"r+"`** | **Read & Write** | Opens an existing file for both reading and writing. |
| **`"b"`** | **Binary Mode** | Used with other modes (`"rb"`, `"wb"`) for non-text files like images or PDFs. |

---

#### 3. Commonly Used File Methods in Python

| Method | Description |
| --- | --- |
| **`read(size)`** | Reads and returns the **entire file content** (or specified number of characters). |
| **`readline()`** | Reads and returns **one single line** at a time from the file. |
| **`readlines()`** | Reads all lines and returns them as a **list of strings**. |
| **`write(string)`** | Writes a **single string** into the file. |
| **`writelines(list)`** | Writes a **list of strings** into the file at once. |
| **`close()`** | Closes the opened file and **frees system memory/resources**. |
| **`tell()`** | Returns the **current cursor (file pointer) position** in bytes. |
| **`seek(offset)`** | Moves the **file cursor to a specific position** (e.g., `seek(0)` goes to the start). |

---

#### 4. Practical Example (Writing, Appending, and Reading a File)

##### Program

```python
# 1. Writing to a file ('w' mode)
f = open("notes.txt", "w")
f.write("Hello Aayush!\n")
f.write("Python File Handling is easy.")
f.close()

# 2. Appending new data ('a' mode)
f = open("notes.txt", "a")
f.write("\nExam preparation is going great.")
f.close()

# 3. Reading from the file ('r' mode)
f = open("notes.txt", "r")
content = f.read()
print(content)
f.close()

```

##### Output

```text
Hello Aayush!
Python File Handling is easy.
Exam preparation is going great.

```

---

#### 5. Using the `with` Statement (Best Practice)

* Using the **`with` keyword** automatically closes the file after operations finish, even if an error occurs.

```python
with open("notes.txt", "r") as f:
    print(f.read())
# File closes automatically here!

```

---

#### 6. Conclusion

* **File Handling** in Python provides a simple and reliable way to store and retrieve data permanently using modes like **`"r"`**, **`"w"`**, and **`"a"`**.
* Built-in file methods such as **`read()`**, **`readline()`**, **`write()`**, **`seek()`**, and **`close()`** make file manipulation efficient and safe.

---

### Q4. Explain different types of Operators in Python with suitable examples. (8 Marks)

#### 1. Introduction

* **Operators** are special symbols in Python used to do **math, comparisons, or logical checks** on variables and values.
* The values used with operators are called **Operands** (e.g., in `10 + 5`, `+` is the **operator** and `10, 5` are **operands**).
* Python has **7 main types of operators**.

---

#### 2. Types of Python Operators (Simple Tables & Examples)

##### 1. Arithmetic Operators (For Math)

* Used for basic math calculations.

| Operator | Meaning | Example (`a = 10, b = 3`) | Output |
| --- | --- | --- | --- |
| **`+`** | Add | `a + b` | `13` |
| **`-`** | Subtract | `a - b` | `7` |
| **`*`** | Multiply | `a * b` | `30` |
| **`/`** | Divide | `a / b` | `3.33` |
| **`//`** | Floor Division (no decimal) | `a // b` | `3` |
| **`%`** | Modulus (remainder) | `a % b` | `1` |
| **`**`** | Power | `a ** b` | `1000` |

##### 2. Comparison Operators (For Comparing Values)

* Compares two values and always gives **`True`** or **`False`**.

| Operator | Meaning | Example (`a = 10, b = 20`) | Output |
| --- | --- | --- | --- |
| **`==`** | Equal to | `a == b` | `False` |
| **`!=`** | Not equal to | `a != b` | `True` |
| **`>`** | Greater than | `a > b` | `False` |
| **`<`** | Less than | `a < b` | `True` |
| **`>=`** | Greater or equal | `a >= 10` | `True` |
| **`<=`** | Less or equal | `b <= 15` | `False` |

##### 3. Logical Operators (For Combining Conditions)

* Used to join two or more conditions (`True` / `False`).

| Operator | Simple Meaning | Example (`x = True, y = False`) | Output |
| --- | --- | --- | --- |
| **`and`** | `True` only if **both** are `True` | `x and y` | `False` |
| **`or`** | `True` if **any one** is `True` | `x or y` | `True` |
| **`not`** | **Flips** `True` to `False` | `not x` | `False` |

##### 4. Assignment Operators (For Storing & Updating Values)

* Used to assign or update a variable's value.

| Operator | Example | Same As | Result (if `x = 10`) |
| --- | --- | --- | --- |
| **`=`** | `x = 10` | `x = 10` | `10` |
| **`+=`** | `x += 5` | `x = x + 5` | `15` |
| **`-=`** | `x -= 3` | `x = x - 3` | `7` |
| **`*=`** | `x *= 2` | `x = x * 2` | `20` |

##### 5. Bitwise Operators (For Binary `0` and `1`)

* Works directly on binary bits (`0` and `1`).

| Operator | Name | Example (`a = 5, b = 3`) | Output |
| --- | --- | --- | --- |
| **`&`** | Bitwise AND | `5 & 3` | `1` |
| **`|`** | Bitwise OR | `5 | 3` | `7` |
| **`^`** | Bitwise XOR | `5 ^ 3` | `6` |
| **`~`** | Bitwise NOT | `~5` | `-6` |

##### 6. Membership Operators (Check Inside List/String)

* Checks if an item is **present inside** a list, tuple, or string.

| Operator | Meaning | Example (`nums = [10, 20, 30]`) | Output |
| --- | --- | --- | --- |
| **`in`** | `True` if item is **found** | `20 in nums` | `True` |
| **`not in`** | `True` if item is **not found** | `50 not in nums` | `True` |

##### 7. Identity Operators (Check Same Memory Object)

* Checks if two variables point to the **exact same object** in memory.

| Operator | Meaning | Example (`a = [1, 2]`, `b = a`, `c = [1, 2]`) | Output |
| --- | --- | --- | --- |
| **`is`** | `True` if **same object** | `a is b` | `True` |
| **`is not`** | `True` if **different objects** | `a is not c` | `True` |

---

#### 3. Simple Python Program (All Main Operators Together)

##### Program

```python
a, b = 10, 3

# Arithmetic
print("Add:", a + b)
print("Remainder:", a % b)

# Comparison & Logical
print("Is a > b:", a > b)
print("Logical AND:", a > 5 and b < 5)

# Assignment
a += 5
print("New a:", a)

# Membership
nums = [5, 10, 15]
print("15 in nums:", 15 in nums)

```

##### Output

```text
Add: 13
Remainder: 1
Is a > b: True
Logical AND: True
New a: 15
15 in nums: True

```

---

#### 4. Conclusion

* **Python Operators** help perform **math (`+`, `-`), comparisons (`==`, `>`), logic (`and`, `or`), and membership checks (`in`)** easily.
* Knowing all **7 operator types** makes writing Python programs short and simple.

---

### Q5. Write a Python program to: (a) Check whether a positive integer is a palindrome or not, and (b) Sort a list in ascending order. (8 Marks)

---

#### Part A: Check Whether a Positive Integer is a Palindrome (4 Marks)

##### 1. Concept

* A **Palindrome Number** is a number that reads the **same forward and backward** (e.g., `121`, `1331`, `454`).
* **Simple Logic:** Reverse the digits of the number using a `while` loop (`% 10` and `// 10`), then compare the **reversed number** with the **original number**.

##### 2. Python Program

```python
num = int(input("Enter a positive integer: "))

original = num
rev = 0

while num > 0:
    digit = num % 10          # Extract last digit
    rev = rev * 10 + digit    # Build reversed number
    num = num // 10           # Remove last digit

if original == rev:
    print(original, "is a Palindrome number.")
else:
    print(original, "is NOT a Palindrome number.")

```

##### 3. Sample Output

```text
Enter a positive integer: 121
121 is a Palindrome number.

```

---

#### Part B: Sort a List in Ascending Order (4 Marks)

##### 1. Concept

* **Ascending Order** means arranging elements from **smallest to largest** (e.g., `[10, 25, 40, 85]`).
* We can sort a list using Python's built-in **`.sort()`** method or manually using **Bubble Sort** logic (writing the manual loop + built-in method guarantees full marks in university exams).

##### 2. Python Program (Using Loop / Bubble Sort)

```python
nums = [45, 12, 89, 5, 30]
n = len(nums)

# Sorting in ascending order
for i in range(n):
    for j in range(0, n - i - 1):
        if nums[j] > nums[j + 1]:
            # Swap elements
            nums[j], nums[j + 1] = nums[j + 1], nums[j]

print("Sorted list in ascending order:", nums)

```

##### 3. Sample Output

```text
Sorted list in ascending order: [5, 12, 30, 45, 89]

```

*(Note: Using built-in method, it can also be written in one line as **`nums.sort()`**.)*

---

#### 4. Conclusion

* Using basic **`while` loops** (`%`, `//`) for digit reversal and **nested `for` loops** (or `.sort()`) for element comparison, Python solves number and list manipulation problems cleanly and efficiently.

---

## UNIT 2 Data Analysis

### Q1. Compare Qualitative and Quantitative Analysis with suitable examples. (8 Marks)

#### 1. Introduction

* In **Data Analysis** and **Research**, data is broadly divided into **two main approaches** based on the nature of the data and how it is measured:
1. **Qualitative Analysis** (Non-numerical / Descriptive)
2. **Quantitative Analysis** (Numerical / Statistical)


* Both approaches complement each other to provide complete insights—**Quantitative** tells *"what"* or *"how much"*, while **Qualitative** explains *"why"* or *"how"*.

---

#### 2. Qualitative Analysis

* **Definition:** **Qualitative Analysis** deals with **non-numerical, descriptive, and categorical data** that captures qualities, opinions, behaviors, and experiences.
* **Nature of Data:** Text, audio, video, interview transcripts, images, and labels.
* **Goal:** To understand **underlying reasons, motivations, and patterns** (answers *"Why?"* and *"How?"*).

##### Data Collection Methods

* **Interviews & Focus Groups:** Open-ended discussions with users or customers.
* **Observations:** Watching real-world behavior and interactions.
* **Open-Ended Surveys:** Free-text feedback forms and reviews.

##### Analysis Techniques

* **Thematic Analysis:** Grouping text into common themes or topics.
* **Content & Sentiment Analysis:** Identifying positive, negative, or neutral emotions in reviews.

##### Real-World Examples

* Analyzing **customer product reviews** on Amazon to understand *why* users dislike a phone's battery life.
* Conducting **usability interviews** to see how students navigate a new college ERP portal.

---

#### 3. Quantitative Analysis

* **Definition:** **Quantitative Analysis** deals with **numerical and measurable data** that can be counted, quantified, and analyzed using **mathematical and statistical methods**.
* **Nature of Data:** Numbers, counts, percentages, measurements, ratings, and timestamps.
* **Goal:** To **measure, test hypotheses, and predict trends** (answers *"How many?"*, *"How much?"*, and *"How often?"*).

##### Data Collection Methods

* **Structured Surveys & Polls:** Multiple-choice questions and 1–5 star ratings.
* **Sensors & Logs:** Website traffic clicks, temperature sensors, financial transactions.
* **Experiments & Tests:** A/B testing, exam scores, sales records.

##### Analysis Techniques

* **Descriptive Statistics:** Mean, median, mode, standard deviation, and variance.
* **Inferential & Predictive Statistics:** Regression, correlation, hypothesis testing, and forecasting.

##### Real-World Examples

* Calculating the **average attendance percentage** and **pass rate** of CSE students across semesters.
* Analyzing **monthly sales revenue** (`₹5,00,000`) and website **conversion rate (`4.2%`)**.

---

#### 4. Comparison: Qualitative vs. Quantitative Analysis

| Basis of Comparison | Qualitative Analysis | Quantitative Analysis |
| --- | --- | --- |
| **Type of Data** | **Non-numerical / Descriptive** (words, text, labels) | **Numerical / Measurable** (numbers, counts, metrics) |
| **Primary Question** | Answers **"Why?"** and **"How?"** | Answers **"How many?"**, **"How much?"**, **"What?"** |
| **Objective** | Explores **ideas, opinions, and experiences** | **Measures variables**, tests hypotheses, predicts trends |
| **Sample Size** | **Small**, in-depth, focused groups | **Large**, representative populations |
| **Collection Tools** | Interviews, observations, open-ended questions | Surveys with ratings, sensors, logs, databases |
| **Analysis Method** | Thematic coding, content & sentiment analysis | Statistical formulas (mean, regression, correlation) |
| **Nature of Output** | **Subjective** (themes, summaries, narratives) | **Objective** (tables, charts, graphs, percentages) |
| **Python / Pandas Type** | `object`, `string`, `category` | `int64`, `float64` |

---

#### 5. Combined Example (How Both Work Together)

Suppose an e-commerce app notices a **drop in user retention**:

* **Quantitative Analysis** reveals: *"App uninstalls increased by **35%** within 3 days of signup, and average session time dropped from **8 mins to 2 mins**."*
* **Qualitative Analysis** reveals: *"User interviews and Play Store reviews show users find the **checkout payment page confusing and slow**."*

---

#### 6. Conclusion

* **Qualitative Analysis** provides **deep descriptive insights** into human behavior and reasons (*"Why"*), whereas **Quantitative Analysis** provides **objective numerical proof** and statistical trends (*"How much"*).
* Combining both approaches (**Mixed-Methods Analysis**) ensures accurate, data-driven decision-making in research and business.

---

### Q2. Explain the steps of the Data Analysis Process in sequential order. (8 Marks)

#### 1. Introduction

* **Data Analysis** means collecting raw data, cleaning it, and finding useful patterns to make smart decisions.
* It follows **6 simple steps** in a fixed order from start to finish.

---

#### 2. Diagram: Data Analysis Process

```text
          +---------------------------------------+
          |     1. Define Objective (Goal)        |
          +---------------------------------------+
                              |
                              v
          +---------------------------------------+
          |          2. Data Collection           |
          +---------------------------------------+
                              |
                              v
          +---------------------------------------+
          |           3. Data Cleaning            |  <---+
          +---------------------------------------+       |
                              |                           |
                              v                           | (Re-clean if
          +---------------------------------------+       |  needed)
          |     4. Data Exploration (EDA)         |  -----+
          +---------------------------------------+
                              |
                              v
          +---------------------------------------+
          |     5. Data Modeling & Analysis       |
          +---------------------------------------+
                              |
                              v
          +---------------------------------------+
          |    6. Visualization & Reporting       |
          +---------------------------------------+

```

---

#### 3. Step-by-Step Explanation

##### Step 1: Define Objective (Set the Goal)

* First, decide **what problem we want to solve** and what answers we need.
* **Example:** Finding out *"Why did product sales drop this month?"*

##### Step 2: Data Collection (Gather Data)

* Collect the required raw data from different sources.
* **Common Sources:** CSV/Excel files, databases, online surveys, sensors, or websites.

##### Step 3: Data Cleaning (Fix Messy Data)

* Raw data often has mistakes, blank spaces, or duplicate rows. Cleaning makes the data accurate.
* **Main Tasks:**
* **Fill or remove empty values** (`fillna()`, `dropna()`).
* **Delete duplicate rows** (`drop_duplicates()`).
* **Fix wrong formats** (like fixing wrong date or number formats).



##### Step 4: Data Exploration (EDA)

* Check the cleaned data to understand **patterns, averages, and trends**.
* **Main Tasks:**
* Find **mean, min, max, and count** using `df.describe()`.
* Group data using `groupby()` to compare categories.



##### Step 5: Data Modeling & Analysis

* Apply **math formulas, statistics, or Machine Learning models** to find answers or predict future results.
* **Example:** Predicting next month's sales using past sales data.

##### Step 6: Visualization & Reporting (Show Results)

* Present the final results using **easy-to-read charts and graphs** so anyone can understand them quickly.
* **Common Charts:** Bar charts, Line graphs, Pie charts (using **Matplotlib** or **Seaborn**).

---

#### 4. Quick Revision Table

| Step | Step Name | Simple Meaning | Example / Tool |
| --- | --- | --- | --- |
| **1** | **Define Objective** | Decide the main question/goal | *"Why are sales down?"* |
| **2** | **Data Collection** | Gather raw data | CSV files, SQL, Surveys |
| **3** | **Data Cleaning** | Remove errors & blank cells | `dropna()`, `fillna()` |
| **4** | **Data Exploration** | Find averages & patterns | `describe()`, `groupby()` |
| **5** | **Data Modeling** | Predict or test using math/ML | Regression, Statistics |
| **6** | **Visualization** | Show results via charts | Bar chart, Line graph |

---

#### 5. Conclusion

* The **Data Analysis Process** turns raw data into useful decisions through **6 clear steps**: **Goal $\rightarrow$ Collection $\rightarrow$ Cleaning $\rightarrow$ Exploration $\rightarrow$ Modeling $\rightarrow$ Visualization**.
* Following these steps in order gives **accurate and trustworthy results**.

---

### Q3. Explain the Knowledge Domains of a Data Analyst and their importance. (8 Marks)

#### 1. Introduction

* A **Data Analyst** is a professional who collects, cleans, analyzes, and visualizes data to help organizations make smart decisions.
* To work effectively, a Data Analyst needs skills across **multiple core areas (Knowledge Domains)**—combining **math, coding, business understanding, and communication**.

---

#### 2. Diagram: Core Knowledge Domains of a Data Analyst

```text
                    +-------------------------------+
                    |   1. Mathematics & Statistics |
                    +-------------------------------+
                                    |
     +------------------------------+------------------------------+
     |                                                             |
     v                                                             v
+-------------------------+                           +-------------------------+
| 2. Programming & Tools  | <----[ DATA ANALYST ]---> | 3. Data Management (SQL)|
+-------------------------+                           +-------------------------+
     |                                                             |
     +------------------------------+------------------------------+
                                    |
             +----------------------+----------------------+
             |                                             |
             v                                             v
+-------------------------+                   +-----------------------------+
| 4. Data Visualization   |                   | 5. Domain / Business Knowledge |
+-------------------------+                   +-----------------------------+

```

---

#### 3. Key Knowledge Domains & Their Importance

##### 1. Mathematics and Statistics

* **What it includes:** Probability, mean, median, standard deviation, correlation, regression, and hypothesis testing.
* **Why it is important:**
* Helps test whether patterns in data are **real or just random**.
* Forms the base for **forecasting trends** and measuring risk accurately.



##### 2. Programming and Data Analysis Tools

* **What it includes:** **Python** (NumPy, Pandas), **R**, and **Advanced MS Excel**.
* **Why it is important:**
* Automates repetitive tasks like **cleaning, filtering, and transforming** huge datasets.
* Handles millions of rows quickly where manual calculation is impossible.



##### 3. Data Management and Databases (SQL)

* **What it includes:** **SQL** (MySQL, PostgreSQL), data warehousing, ETL (Extract, Transform, Load), and NoSQL basics.
* **Why it is important:**
* Most company data lives inside databases—SQL is needed to **fetch, join, and filter** exact records.
* Ensures data is stored cleanly and accessed securely.



##### 4. Data Visualization and Reporting

* **What it includes:** **Matplotlib, Seaborn**, **Power BI**, **Tableau**, and dashboard design.
* **Why it is important:**
* Converts complex numbers and tables into **simple charts and graphs**.
* Helps managers understand insights in seconds without reading raw code.



##### 5. Business / Domain Knowledge

* **What it includes:** Understanding the specific industry (e.g., **Finance, Healthcare, E-commerce, Retail**) and its goals/KPIs.
* **Why it is important:**
* Helps ask the **right business questions** and spot which numbers actually matter.
* Prevents wrong conclusions when interpreting real-world data.



##### 6. Communication and Storytelling

* **What it includes:** Presentation skills, report writing, and explaining technical findings in plain language.
* **Why it is important:**
* Data analysis is useless if non-technical leaders cannot understand it.
* Turns raw insights into **clear action plans** for the company.



---

#### 4. Summary Table (Quick Exam Revision)

| Knowledge Domain | Key Skills / Tools | Main Importance |
| --- | --- | --- |
| **1. Math & Statistics** | Mean, Probability, Regression | Proves patterns & predicts trends |
| **2. Programming** | Python (Pandas, NumPy), R, Excel | Fast data cleaning & automation |
| **3. Databases (SQL)** | SQL Queries, Data Warehousing | Extracts & manages large data |
| **4. Visualization** | Matplotlib, Power BI, Tableau | Turns numbers into visual charts |
| **5. Domain Knowledge** | Industry rules, Business KPIs | Gives real-world context to data |
| **6. Communication** | Reports, Presentations | Explains findings to decision-makers |

---

#### 5. Conclusion

* A successful **Data Analyst** requires a balanced mix of **technical skills** (Statistics, Python, SQL, Visualization) and **soft/business skills** (Domain Knowledge and Communication).
* Together, these domains turn raw, complex data into **accurate and profitable business decisions**.

---

### Q4. Explain the Nature of Data with suitable examples. (8 Marks)

#### 1. Introduction

* **Data** means raw facts, numbers, or information collected for study and decision-making.
* **Nature of Data** tells us **what type of data we have** and **how it is organized**.
* It is divided into **2 simple groups**:
1. **By Value Type** (Words vs. Numbers)
2. **By Format / Structure** (Table vs. Non-table)



---

#### 2. Diagram: Nature of Data

```text
                                  +--------------------+
                                  |   NATURE OF DATA   |
                                  +--------------------+
                                             |
                   +-------------------------+-------------------------+
                   |                                                   |
                   v                                                   v
      +-------------------------+                         +-------------------------+
      |   1. By Value Type      |                         |   2. By Structure       |
      +-------------------------+                         +-------------------------+
           |               |                               |           |           |
           v               v                               v           v           v
     Qualitative      Quantitative                    Structured    Semi-      Unstructured
       (Words)         (Numbers)                                  Structured
      |       |         |       |
      v       v         v       v
   Nominal Ordinal  Discrete Continuous

```

---

#### 3. Type 1: Based on Value Type

##### A. Qualitative Data (Word / Category Data)

* Data in the form of **names, labels, or categories** (not numbers).
* **Two Types:**
1. **Nominal Data:** Names with **no order or rank**.
* *Examples:* Gender (`Male`, `Female`), City (`Raipur`, `Delhi`), Colors (`Red`, `Blue`).


2. **Ordinal Data:** Categories that have a **fixed order or rank**.
* *Examples:* Exam Grades (`A`, `B`, `C`), Rating (`Bad`, `Good`, `Best`).





##### B. Quantitative Data (Number Data)

* Data in the form of **numbers** where we can do math (`+`, `-`, `average`).
* **Two Types:**
1. **Discrete Data:** **Countable whole numbers** (no decimals).
* *Examples:* Number of students (`60`), number of cars (`2`).


2. **Continuous Data:** **Measurable numbers** that can have **decimals**.
* *Examples:* Height (`172.5 cm`), Weight (`64.8 kg`), Temperature (`36.6°C`).





---

#### 4. Type 2: Based on Structure (Format)

##### 1. Structured Data

* Data neatly arranged in **rows and columns (tables)**.
* Very easy to search and analyze.
* *Examples:* Excel sheet, CSV file, SQL table.

##### 2. Semi-Structured Data

* Not in a strict table, but uses **tags or key-value pairs** to organize data.
* *Examples:* **JSON** file, **XML** file, Emails.

##### 3. Unstructured Data

* Data with **no fixed shape, table, or format**.
* *Examples:* Photos (`.jpg`), Videos (`.mp4`), Voice recordings, PDFs.

---

#### 5. Quick Revision Table (Easy Memory)

| Group | Type | Simple Meaning | Example |
| --- | --- | --- | --- |
| **Qualitative** | **Nominal** | Names without rank | City (`Raipur`, `Mumbai`) |
| **Qualitative** | **Ordinal** | Names with rank/order | Grades (`A`, `B`, `C`) |
| **Quantitative** | **Discrete** | Whole numbers (countable) | `5` books, `40` students |
| **Quantitative** | **Continuous** | Decimal numbers (measurable) | `5.8 ft` height, `₹99.50` |
| **Structure** | **Structured** | Fixed rows & columns | Excel table, CSV |
| **Structure** | **Semi-Structured** | Uses tags / keys | JSON, XML, Email |
| **Structure** | **Unstructured** | No fixed format | Photos, Videos, Audio |

---

#### 6. Conclusion

* **Nature of Data** shows whether data is **words or numbers** (`Nominal`, `Ordinal`, `Discrete`, `Continuous`) and whether it is **organized in tables or not** (`Structured`, `Semi-Structured`, `Unstructured`).
* Knowing the nature of data helps us pick the **right tool and chart** for analysis.

---

### Q5. Define Data Analysis and explain its objectives. (8 Marks)

#### 1. Definition of Data Analysis

* **Data Analysis** is the process of **collecting, cleaning, transforming, and studying raw data** to find useful patterns, trends, and answers.
* In simple words, it turns **messy numbers and facts** into **clear, useful information** so people and businesses can make smart decisions.

---

#### 2. Diagram: Objectives of Data Analysis

```text
                       +---------------------------------+
                       |   OBJECTIVES OF DATA ANALYSIS   |
                       +---------------------------------+
                                        |
         +--------------+---------------+---------------+--------------+
         |              |               |               |              |
         v              v               v               v              v
  1. Better        2. Find         3. Solve        4. Predict     5. Improve
  Decision        Patterns &       Business         Future        Performance
   Making           Trends         Problems         Trends        & Efficiency

```

---

#### 3. Key Objectives of Data Analysis

##### 1. Better Decision-Making (Data-Driven Decisions)

* Replaces guesswork with **real facts and numbers**.
* Helps managers make confident choices about **products, pricing, and investments**.

##### 2. Discovering Hidden Patterns and Trends

* Finds **repeated behaviors, relationships, and trends** inside large datasets.
* **Example:** Noticing that cold drink sales always rise in May and June.

##### 3. Solving Business Problems (Root Cause Analysis)

* Identifies **why a problem is happening** by checking past records.
* **Example:** Finding out why website users leave the checkout page without paying.

##### 4. Predicting Future Outcomes (Forecasting)

* Uses past data and statistics to **estimate future demand, sales, or risks**.
* **Example:** Predicting how much stock a store will need during Diwali.

##### 5. Improving Performance and Efficiency

* Highlights **weak areas, wasted money, or slow processes** in an organization.
* Helps save time, cut extra costs, and boost productivity.

##### 6. Understanding Customer Needs

* Studies customer feedback, ratings, and buying habits to know **what customers like or dislike**.
* Helps companies build better products and increase customer satisfaction.

##### 7. Risk Detection and Fraud Prevention

* Spots **unusual activity or errors** in data early before big losses happen.
* **Example:** Banks detecting fake credit card transactions instantly.

---

#### 4. Quick Revision Table (Exam Memory)

| Objective | Simple Meaning | Real-World Example |
| --- | --- | --- |
| **1. Smart Decisions** | Decide using facts, not guesses | Launching a new feature based on user data |
| **2. Find Trends** | Spot patterns in numbers | High umbrella sales during monsoon |
| **3. Solve Problems** | Find the exact cause of a drop | Finding why app downloads fell |
| **4. Future Prediction** | Forecast upcoming sales/demand | Predicting next month's electricity usage |
| **5. Save Cost & Time** | Fix slow or wasteful steps | Reducing delivery delays using route data |
| **6. Customer Focus** | Know what users actually want | Improving app UI from user reviews |

---

#### 5. Conclusion

* **Data Analysis** converts raw data into **meaningful insights**.
* Its main objectives—**smart decision-making, pattern discovery, problem-solving, future forecasting, and efficiency improvement**—make it essential for every modern business and research field.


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

---

## Unit V: Matplotlib

### Q1 )

<img width="637" height="876" alt="image" src="https://github.com/user-attachments/assets/ac82c8ea-53b3-492c-964f-006c28cf76fa" />

### Q2) 
<img width="650" height="866" alt="image" src="https://github.com/user-attachments/assets/92939007-3bb4-4a5b-ae11-b8a4cdc41afd" />

### Q3)
<img width="645" height="873" alt="image" src="https://github.com/user-attachments/assets/d27e84c3-9258-494c-bbb7-9fcfbba37b1c" />

### Q4)
<img width="651" height="867" alt="image" src="https://github.com/user-attachments/assets/a413088b-2a0e-444f-ae04-ee3169361698" />

### Q5) 
<img width="616" height="896" alt="image" src="https://github.com/user-attachments/assets/8c1f6554-23ff-47ba-b320-6b7b8785f8d3" />


---

## notes

### [[Python Unit1 Fundamentals Notes.pdf]]
### [[Data Analysis Unit2 Introduction Notes.pdf]]
### [[NumPy Unit3 Notes.pdf]]
### [[Pandas Unit4 Notes.pdf]]
### [[Matplotlib Unit5 Notes.pdf]]
