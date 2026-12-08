## UNIT 4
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

```python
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


## notes

### [[Python Unit1 Fundamentals Notes.pdf]]
### [[Data Analysis Unit2 Introduction Notes.pdf]]
### [[NumPy Unit3 Notes.pdf]]
### [[Pandas Unit4 Notes.pdf]]
### [[Matplotlib Unit5 Notes.pdf]]
