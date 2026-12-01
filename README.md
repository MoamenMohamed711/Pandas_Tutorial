<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:150458,50:4C2A92,100:E70488&height=260&section=header&text=Pandas&fontSize=65&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Python%20Data%20Analysis%20Library&descSize=24&descAlignY=58" alt="Pandas - Python Data Analysis Library" width="100%">

<br>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=800&color=E70488&center=true&vCenter=true&width=600&lines=import+pandas+as+pd;df+%3D+pd.read_csv%28%27data.csv%27%29;Cleaning+and+transforming+data;Grouping%2C+merging+and+reshaping;Turning+raw+data+into+insights" alt="Typing animation">

<br>

<a href="https://pypi.org/project/pandas/"><img src="https://img.shields.io/pypi/v/pandas?style=flat&color=150458&label=PyPI&logo=pypi&logoColor=white" alt="PyPI Version"></a>
<a href="https://pypi.org/project/pandas/"><img src="https://img.shields.io/pypi/dm/pandas?style=flat&color=2EC4B6&label=Downloads" alt="Monthly Downloads"></a>
<a href="https://pandas.pydata.org/docs/"><img src="https://img.shields.io/badge/Docs-Read_Now-E70488?style=flat&logo=pandas&logoColor=white" alt="Documentation"></a>
<a href="https://github.com/pandas-dev/pandas"><img src="https://img.shields.io/badge/GitHub-Source_Code-0B1F3A?style=flat&logo=github&logoColor=white" alt="Source Code"></a>

</div> 

<div align="center">
  <img src="./panda.svg" alt="Animated panda waving" width="500">
</div>


# Pandas Complete Notes


> Reading Data from Different Sources & Data Overview

***Resources***

- Instant Software Solutions by Eng-Ismail Mostafa
- [Learn Pandas in 1-hour](https://youtu.be/VXtjG_GzO7Q?si=4CV1EwcKKFjz9Erl)
- [Python for Data Analytics - Full Course for Beginners](https://youtu.be/wUSDVGivd-8?si=iV8tdMe6mB2po3GV)
- [4 Best Pandas GitHub repos. Exercises and Projects](https://medium.com/@DoaaA/4-best-pandas-github-repos-a3627a3c5a89)
- [pandas documentation](https://pandas.pydata.org/docs/reference/frame.html)
- [Luke Barousse pandas Github](https://github.com/lukebarousse/Python_Data_Analytics_Course/blob/main/1_Basics/23_Pandas_Intro.ipynb)
- [Pandas with Alex The Analyst](https://youtu.be/Mdq1WWSdUtw?si=TNk741OW1vXzA9y4)
- [W3school pandas](https://www.w3schools.com/python/pandas/)

## Table of Contents

- [1. Introduction to Pandas](#1-introduction-to-pandas)
- [2. Loading Data Luke Barousse](#2-loading-data-luke-barousse)
- [3. Series and DataFrame](#3-series-and-dataframe)
    - [3.1 Create a Series](#31-create-a-series)
    - [3.2 Create DataFrame (Table of values)](#32-create-dataframe-table-of-values)
    - [3.3 Series vs DataFrame](#33-series-vs-dataframe)
    - [3.4 Creating DataFrames Using Dictionaries](#34-creating-dataframes-using-dictionaries)
    - [3.5 Practices on Series](#35-practices-on-series)
    - [3.6 Practices on DataFrame](#36-practices-on-dataframe)
- [4. Creating Dummy Dataset](#4-creating-dummy-dataset)
    - [4.1 Saving the Dummy Dataset](#41-saving-the-dummy-dataset)
- [5. Reading/Importing Data from differenet sources](#5-readingimporting-data-from-differenet-sources)
    - [5.1 Reading CSV Files — `pd.read_csv("file_name")`](#51-reading-csv-files--pdread_csvfile_name)
    - [5.2 Reading Excel Files — `pd.read_excel()`](#52-reading-excel-files--pdread_excel)
    - [5.3 Reading JSON Files — `pd.read_json()`](#53-reading-json-files--pdread_json)
    - [5.4 Reading Text Files with Different Separators](#54-reading-text-files-with-different-separators)
    - [5.5 Reading Data from a URL](#55-reading-data-from-a-url)
    - [5.6 Reading Data from SQL Server](#56-reading-data-from-sql-server)
- [6. Important .read_csv() parameters](#6-important-read_csv-parameters)
- [7. Data Overview](#7-data-overview)
    - [7.1 Understanding DataFrame Structure](#71-understanding-dataframe-structure)
- [8. DataFrame Information](#8-dataframe-information)
- [9. Selection](#9-selection)
    - [9.1 Selection By Column  -> return a series](#91-selection-by-column----return-a-series)
    - [9.2 Selection by row/Multiple rows](#92-selection-by-rowmultiple-rows)
- [10. Filtering](#10-filtering)
- [11. Loading `Data.csv` & Initial Exploration](#11-loading-datacsv--initial-exploration)
- [12. Pandas Cleaning](#12-pandas-cleaning)
    - [12.1 Date and Time — Handling Dates](#121-date-and-time--handling-dates)
    - [12.2 Missing Values](#122-missing-values)
    - [12.3 Exploring Duplicated](#123-exploring-duplicated)
    - [12.4 Sorting Values](#124-sorting-values)
    - [12.5 Add new column](#125-add-new-column)
    - [12.6 Dropping Data](#126-dropping-data)
- [13. Aggregate Functions](#13-aggregate-functions)
    - [13.1 Whole DataFrame (table)](#131-whole-dataframe-table)
    - [13.2 Single Column](#132-single-column)
    - [13.3 value_counts()](#133-value_counts)
- [14. GroupBy](#14-groupby)
    - [14.1 Group DataFrame](#141-group-dataframe)
    - [14.2 Create a Revenue Column](#142-create-a-revenue-column)
    - [14.3 Group by One Column](#143-group-by-one-column)
    - [14.4 Group by Multiple Columns](#144-group-by-multiple-columns)
    - [14.5 Common Aggregation Functions](#145-common-aggregation-functions)
    - [14.6 Agg()](#146-agg)
    - [14.7 Reset the Index](#147-reset-the-index)
- [15. Pivot Table vs GroupBy](#15-pivot-table-vs-groupby)
    - [15.1 Create a Basic Pivot Table](#151-create-a-basic-pivot-table)
    - [15.2 Use `fill_value`](#152-use-fill_value)
    - [15.3 Use Multiple Aggregation Functions](#153-use-multiple-aggregation-functions)
    - [15.4 Add Grand Totals with `margins`](#154-add-grand-totals-with-margins)
    - [15.5 Pivot Table vs GroupBy](#155-pivot-table-vs-groupby)
- [16. Practical Data Exploration](#16-practical-data-exploration)
- [17. Summary & Final Review](#17-summary--final-review)
    - [17.1 Key Takeaways — Pandas Basics](#171-key-takeaways--pandas-basics)
    - [17.2 Key Takeaways — Data Preparation & Aggregation](#172-key-takeaways--data-preparation--aggregation)
    - [17.3 Final Review Questions](#173-final-review-questions)
- [18. DataFrame Reference](#18-dataframe-reference)
- [19. Combining DataFrames — Concat & Merge](#19-combining-dataframes--concat--merge)
    - [19.1 Introduction to Combining DataFrames](#191-introduction-to-combining-dataframes)
    - [19.2 Concatenating DataFrames — `pd.concat()`](#192-concatenating-dataframes--pdconcat)
    - [19.3 Understanding Merge — `pd.merge()`](#193-understanding-merge--pdmerge)
    - [19.4 Types of Joins](#194-types-of-joins)
    - [19.5 Practical Project — Build an Integrated Sales Dataset](#195-practical-project--build-an-integrated-sales-dataset)
    - [19.6 Concat & Merge — Summary & Final Review](#196-concat--merge--summary--final-review)
- [20. Correlation in Pandas](#20-correlation-in-pandas)
    - [20.1 `corr()` Basics](#201-corr-basics)
    - [20.2 Shopping Tasks — Load the Data](#202-shopping-tasks--load-the-data)
    - [20.3 Shopping Tasks — Data Cleaning](#203-shopping-tasks--data-cleaning)
    - [20.4 Purchase Amount & Review Rating by Category](#204-purchase-amount--review-rating-by-category)
    - [20.5 Overall Purchasing Performance](#205-overall-purchasing-performance)
    - [20.6 Top 10 States by Revenue](#206-top-10-states-by-revenue)
    - [20.7 Subscription Status — Pivot Table vs Correlation](#207-subscription-status--pivot-table-vs-correlation)
    - [20.8 Previous Purchases, Age & Correlation](#208-previous-purchases-age--correlation)
    - [20.9 Discounts & Promo Codes — Correlation](#209-discounts--promo-codes--correlation)
    - [20.10 Spending Across Seasons](#2010-spending-across-seasons)


## 1. Introduction to Pandas

**Pandas** is a Python library used to work with structured data. It provides tools to load, explore, select, and analyze data.

Import Pandas using the common alias `pd`.

Install pandas

```python
# !pip install pandas
```

Import pandas

```python
import pandas as pd
import numpy as np
```

get version of pandas

```python
print(pd.__version__)
```

**Output:**

```text
2.2.3
```

## 2. Loading Data Luke Barousse

```python
!pip install -U datasets
```

**Output:**

<details>
<summary>Output log</summary>

```text
Requirement already satisfied: datasets in /usr/local/lib/python3.13/dist-packages (4.8.5)
Collecting datasets
  Downloading datasets-5.2.0-py3-none-any.whl.metadata (24 kB)
Requirement already satisfied: filelock in /usr/local/lib/python3.13/dist-packages (from datasets) (4.2.7)
Requirement already satisfied: numpy>=1.17 in /usr/local/lib/python3.13/dist-packages (from datasets) (2.4.6)
Collecting pyarrow>=24.0.0 (from datasets)
  Downloading pyarrow-26.0.1-cp313-cp313-manylinux_2_28_x86_64.whl.metadata (3.0 kB)
Requirement already satisfied: dill<0.4.2,>=0.3.0 in /usr/local/lib/python3.13/dist-packages (from datasets) (0.4.1)
Requirement already satisfied: pandas in /usr/local/lib/python3.13/dist-packages (from datasets) (2.2.3)
Requirement already satisfied: tqdm>=4.66.3 in /usr/local/lib/python3.13/dist-packages (from datasets) (4.67.3)
Requirement already satisfied: xxhash in /usr/local/lib/python3.13/dist-packages (from datasets) (4.0.2)
Requirement already satisfied: multiprocess<0.70.20 in /usr/local/lib/python3.13/dist-packages (from datasets) (0.70.19)
Requirement already satisfied: fsspec<=2026.9.0,>=2023.1.0 in /usr/local/lib/python3.13/dist-packages (from datasets) (2025.12.0)
Requirement already satisfied: huggingface-hub<3.0,>=1.31.0 in /usr/local/lib/python3.13/dist-packages (from datasets) (1.33.0)
Requirement already satisfied: packaging in /usr/local/lib/python3.13/dist-packages (from datasets) (26.3)
Requirement already satisfied: pyyaml>=5.1 in /usr/local/lib/python3.13/dist-packages (from datasets) (6.0.3)
Requirement already satisfied: click<9.0.0,>=8.4.2 in /usr/local/lib/python3.13/dist-packages (from huggingface-hub<3.0,>=1.31.0->datasets) (8.5.0)
Requirement already satisfied: hf-xet<2.0.0,>=1.6.0 in /usr/local/lib/python3.13/dist-packages (from huggingface-hub<3.0,>=1.31.0->datasets) (1.8.0)
Requirement already satisfied: httpx<1,>=0.23.0 in /usr/local/lib/python3.13/dist-packages (from huggingface-hub<3.0,>=1.31.0->datasets) (0.28.1)
Requirement already satisfied: typing-extensions>=4.1.0 in /usr/local/lib/python3.13/dist-packages (from huggingface-hub<3.0,>=1.31.0->datasets) (4.16.0)
Requirement already satisfied: anyio in /usr/local/lib/python3.13/dist-packages (from httpx<1,>=0.23.0->huggingface-hub<3.0,>=1.31.0->datasets) (4.16.0)
Requirement already satisfied: certifi in /usr/local/lib/python3.13/dist-packages (from httpx<1,>=0.23.0->huggingface-hub<3.0,>=1.31.0->datasets) (2026.10.23)
Requirement already satisfied: httpcore==1.* in /usr/local/lib/python3.13/dist-packages (from httpx<1,>=0.23.0->huggingface-hub<3.0,>=1.31.0->datasets) (1.0.9)
Requirement already satisfied: idna in /usr/local/lib/python3.13/dist-packages (from httpx<1,>=0.23.0->huggingface-hub<3.0,>=1.31.0->datasets) (3.20)
Requirement already satisfied: h11>=0.16 in /usr/local/lib/python3.13/dist-packages (from httpcore==1.*->httpx<1,>=0.23.0->huggingface-hub<3.0,>=1.31.0->datasets) (0.16.0)
Requirement already satisfied: python-dateutil>=2.8.2 in /usr/local/lib/python3.13/dist-packages (from pandas->datasets) (2.9.0.post0)
Requirement already satisfied: pytz>=2020.1 in /usr/local/lib/python3.13/dist-packages (from pandas->datasets) (2025.2)
Requirement already satisfied: tzdata>=2022.7 in /usr/local/lib/python3.13/dist-packages (from pandas->datasets) (2026.6)
Requirement already satisfied: six>=1.5 in /usr/local/lib/python3.13/dist-packages (from python-dateutil>=2.8.2->pandas->datasets) (1.17.0)
Downloading datasets-5.2.0-py3-none-any.whl (608 kB)
[2K   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 608.3/608.3 kB 13.7 MB/s  0:00:00
[?25hDownloading pyarrow-26.0.1-cp313-cp313-manylinux_2_28_x86_64.whl (55.0 MB)
[2K   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 55.0/55.0 MB 72.9 MB/s  0:00:00
[?25hInstalling collected packages: pyarrow, datasets
[2K  Attempting uninstall: pyarrow
[2K    Found existing installation: pyarrow 23.0.1
[2K    Uninstalling pyarrow-23.0.1:
[2K      Successfully uninstalled pyarrow-23.0.1
[2K  Attempting uninstall: datasets
[2K    Found existing installation: datasets 4.8.5
[2K    Uninstalling datasets-4.8.5:
[2K      Successfully uninstalled datasets-4.8.5
[2K   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2/2 [datasets]
[1A[2KSuccessfully installed datasets-5.2.0 pyarrow-26.0.1
```

</details>

```python
from datasets import load_dataset
```

```python
# Loading Data
dataset = load_dataset('lukebarousse/data_jobs')
df_Luke = dataset['train'].to_pandas()
```

**Output:**

```text
Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
WARNING:huggingface_hub.utils._http:Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
```

## 3. Series and DataFrame

- A **Series** is a one-dimensional labeled structure, similar to a single column.
- A **DataFrame** is a two-dimensional table with rows and columns.

A DataFrame can contain columns with different data types.

```python
arr = np.array([1,2,3,4])
arr
```

**Output:**

```text
array([1, 2, 3, 4])
```

```python
dic = {
    "Name": ["Ali", "Mohamed", "Hossam"],
    "Age" : [20, 25, 30]
}
dic
```

**Output:**

```text
{'Name': ['Ali', 'Mohamed', 'Hossam'], 'Age': [20, 25, 30]}
```

#### 3.1 Create a Series



```
pd.Series(data)
```

```python
ages = pd.Series([21, 24, 22], name="Age")
ages
```

**Output:**

<table><thead><tr><th></th><th>Age</th></tr></thead><tbody><tr><th>0</th><td>21</td></tr><tr><th>1</th><td>24</td></tr><tr><th>2</th><td>22</td></tr></tbody></table>

Practice :-

```python
name = []
age = []

while True :
    Name = input("Enter Your name")
    Age = input("Enter Your age:")
    close = int(input("Enter 0 to Close"))

    name.append(Name)
    age.append(Age)

    if close == 0:
        break

df = pd.DataFrame({"Name": name ,
                  "Age": age})

df
```

**Output:**

```text
Enter Your nameMoamen
Enter Your age:21
Enter 0 to Close5
Enter Your nameHassan
Enter Your age:21
Enter 0 to Close4
Enter Your nameZeyad
Enter Your age:20
Enter 0 to Close1
Enter Your nameHossam
Enter Your age:21
Enter 0 to Close1
Enter Your nameAhmed
Enter Your age:17
Enter 0 to Close2
Enter Your nameMohamed
Enter Your age:65
Enter 0 to Close0
```

<table><thead><tr><th></th><th>Name</th><th>Age</th></tr></thead><tbody><tr><th>0</th><td>Moamen</td><td>21</td></tr><tr><th>1</th><td>Hassan</td><td>21</td></tr><tr><th>2</th><td>Zeyad</td><td>20</td></tr><tr><th>3</th><td>Hossam</td><td>21</td></tr><tr><th>4</th><td>Ahmed</td><td>17</td></tr><tr><th>5</th><td>Mohamed</td><td>65</td></tr></tbody></table>

#### 3.2 Create DataFrame (Table of values)


```
pd.DataFrame(data)
```

```python
students = pd.DataFrame({
    "Name": ["Ali", "Mona", "Omar",np.nan],
    "Age": [21, 24, 22, 36]
})

students
```

**Output:**

<table><thead><tr><th></th><th>Name</th><th>Age</th></tr></thead><tbody><tr><th>0</th><td>Ali</td><td>21</td></tr><tr><th>1</th><td>Mona</td><td>24</td></tr><tr><th>2</th><td>Omar</td><td>22</td></tr><tr><th>3</th><td>NaN</td><td>36</td></tr></tbody></table>

#### 3.3 Series vs DataFrame

| Feature | Series | DataFrame |
|---|---|---|
| Dimensions | 1D | 2D |
| Structure | One labeled sequence | Rows and columns |
| Example | One column | Complete table |

##### Practice — Section 1

Create a Series containing the names of three products. Then create a DataFrame containing product names and prices.

```python
series = pd.Series(["Laptop", "Mobile", "Camera"], name="Products")
print(series)

df = pd.DataFrame({
    "Product": ["Laptop", "Mobile", "Camera"],
    "Price": [1000, 500, 300]
})

df
```

**Output:**

```text
0    Laptop
1    Mobile
2    Camera
Name: Products, dtype: object
```

<table><thead><tr><th></th><th>Product</th><th>Price</th></tr></thead><tbody><tr><th>0</th><td>Laptop</td><td>1000</td></tr><tr><th>1</th><td>Mobile</td><td>500</td></tr><tr><th>2</th><td>Camera</td><td>300</td></tr></tbody></table>

#### 3.4 Creating DataFrames Using Dictionaries

A Python dictionary stores data as **key-value pairs**. When we create a DataFrame from a dictionary:
- Dictionary keys become column names.
- Dictionary values become the column data.
- Each list should normally contain the same number of values.

```python
# A simple dictionary
student_data = {
    "Name": ["Ahmed", "Mona", "Omar"],
    "Age": [22, 21, 23],
    "City": ["Cairo", "Giza", "Alexandria"]
}

students_df = pd.DataFrame(student_data)
students_df
```

**Output:**

<table><thead><tr><th></th><th>Name</th><th>Age</th><th>City</th></tr></thead><tbody><tr><th>0</th><td>Ahmed</td><td>22</td><td>Cairo</td></tr><tr><th>1</th><td>Mona</td><td>21</td><td>Giza</td></tr><tr><th>2</th><td>Omar</td><td>23</td><td>Alexandria</td></tr></tbody></table>

#### 3.5 Practices on Series

```python
data1 = [100, 102, 104]
data2 = ["A", "B", "C"]
data3 = [True, False, True]
```

```python
series1 = pd.Series(data1, name="Data")  # change name of series
series2 = pd.Series(data2, index=["appartment #1","appartment #2","appartment #3"]) # change index
series3 = pd.Series(data3)
```

```python
print(series1)
```

**Output:**

```text
0    100
1    102
2    104
Name: Data, dtype: int64
```

```python
print(series2)
print(series2.loc["appartment #1"])  # location by label = return data located in appartment #1  == A
series2.loc["appartment #3"] = "DDD"
print(series2)
```

**Output:**

```text
appartment #1    A
appartment #2    B
appartment #3    C
dtype: object
A
appartment #1      A
appartment #2      B
appartment #3    DDD
dtype: object
```

```python
print(series3)
print(series3.iloc[0])          # integer location = getting value if data using iloc[zero-index]
```

**Output:**

```text
0     True
1    False
2     True
dtype: bool
True
```

```python
data4 = [100,120,104,200,202]
series4 = pd.Series(data4)

print(series4[series4 >= 200])
```

**Output:**

```text
3    200
4    202
dtype: int64
```

##### Dictionary + series

```python
calories = {"Day1": 1750, "Day2": 2100, "Day3": 1700}

series5 = pd.Series(calories)  #  indecies will be the keys
```

```python
print(series5)
```

**Output:**

```text
Day1    1750
Day2    2100
Day3    1700
dtype: int64
```

```python
print(series5.loc["Day1"])
print(series5.loc["Day2"])
print(series5.loc["Day3"])
```

**Output:**

```text
1750
2100
1700
```

```python
series5.loc["Day3"] += 500
print(series5)
```

**Output:**

```text
Day1    1750
Day2    2100
Day3    2200
dtype: int64
```

```python
print(series5[series5 < 2000])
```

**Output:**

```text
Day1    1750
dtype: int64
```

#### 3.6 Practices on DataFrame

```python
data = {
        "Name":["Spongebob", "Patrick", "Squidward"],
        "Age": [30, 35, 50]
}
```

```python
df = pd.DataFrame(data, index=["Emp1","Emp2","Emp3"])        # custome index
print(df)
```

**Output:**

```text
           Name  Age
Emp1  Spongebob   30
Emp2    Patrick   35
Emp3  Squidward   50
```

```python
print(df.loc["Emp1"])                             # access data by location by label
```

**Output:**

```text
Name    Spongebob
Age            30
Name: Emp1, dtype: object
```

```python
print(df.iloc[1])                                 # access data by integer location
```

**Output:**

```text
Name    Patrick
Age          35
Name: Emp2, dtype: object
```

##### Add a new column

```python
df["Job"] = ["Engineer", "Data Analyst", "N/A"]
print(df)
```

**Output:**

```text
           Name  Age           Job
Emp1  Spongebob   30      Engineer
Emp2    Patrick   35  Data Analyst
Emp3  Squidward   50           N/A
```

##### Add a new row = create a new df then concate to the original df

```python
new_row = pd.DataFrame([{"Name":"Sandy" , "Age": 28 , "Job": "Cooker"}], index=["Emp4"])
df = pd.concat([df, new_row])
```

##### Add new rows

```python
new_rows = pd.DataFrame([{"Name":"Samy" , "Age": 30 , "Job": "Data Science"},
                        {"Name":"Mohamed" , "Age": 18 , "Job": "Software Engineer"},
                        {"Name":"Ali" , "Age": 20 , "Job": "N/A"}]
                        , index=["Emp5", "Emp6", "Emp7"])

df = pd.concat([df,new_rows])

print(df)
```

**Output:**

```text
           Name  Age                Job
Emp1  Spongebob   30           Engineer
Emp2    Patrick   35       Data Analyst
Emp3  Squidward   50                N/A
Emp4      Sandy   28             Cooker
Emp5       Samy   30       Data Science
Emp6    Mohamed   18  Software Engineer
Emp7        Ali   20                N/A
```

## 4. Creating Dummy Dataset

The following dataset is created directly from a dictionary. It contains 20 records and a few intentional data-quality issues, such as missing values, repeated records, and inconsistent capitalization.

We will identify these issues later, but we will not fix them in this notebook.

<details>
<summary>Show the <code>sales_data</code> dataset code</summary>

```python
sales_data = {
    "Order_ID": [1001, 1002, 1003, 1004, 1005, 1006, 1007, 1008, 1009, 1010,
                 1011, 1012, 1013, 1014, 1015, 1016, 1017, 1018, 1019, 1020],
    "Customer": ["Ahmed", "Mona", "Omar", "Sara", "Youssef", "Nour", "Ali", "Salma",
                 "Hana", "Karim", "Laila", "Adam", "Farah", "Ziad", "Mariam", "Omar",
                 "Rana", "Mostafa", "Nadia", "Ahmed"],
    "City": ["Cairo", "Alexandria", "Giza", "Cairo", "Tanta", "Mansoura", "Cairo",
             "Giza", "Alexandria", "Tanta", "Cairo", "Giza", None, "Mansoura",
             "Cairo", "Giza", "cairo", "Alexandria", "Tanta", "Cairo"],
    "Product": ["Laptop", "Mouse", "Keyboard", "Monitor", "USB Cable", "Phone",
                "Headphones", "Tablet", "Mouse", "Laptop", "Monitor", "USB Cable",
                "Phone", "Keyboard", "Tablet", "Keyboard", "Headphones", "Laptop",
                "Mouse", "Laptop"],
    "Category": ["Electronics", "Accessories", "Accessories", "Electronics", "Accessories",
                 "Electronics", "Accessories", "Electronics", "Accessories", "Electronics",
                 "Electronics", "Accessories", "Electronics", "Accessories", "Electronics",
                 "Accessories", "accessories", "Electronics", "Accessories", "Electronics"],
    "Quantity": [1, 2, 1, 2, 3, 1, 2, 1, None, 1, 1, 4, 1, 2, 1, 1, 1, 1, 2, 1],
    "Unit_Price": [25000, 350, 900, 6200, 120, 18000, 1500, 12000, 350, 25500,
                   6100, 100, 17500, 850, 11800, 900, 1450, None, 350, 25000],
    "Order_Date": ["2025-01-03", "2025-01-04", "2025-01-05", "2025-01-06", "2025-01-07",
                   "2025-01-08", "2025-01-09", "2025-01-10", "2025-01-11", "2025-01-12",
                   "2025-01-13", "2025-01-14", "2025-01-15", "2025-01-16", "2025-01-17",
                   "2025-01-05", "2025-01-18", "2025-01-19", "2025-01-20", "2025-01-03"],
    "Payment_Method": ["Card", "Cash", "Card", "Wallet", "Cash", "Card", "Wallet", "Card",
                       "Cash", "Card", "Cash", "Wallet", "Card", "Cash", "Card", "Card",
                       "Wallet", "Card", "Cash", "Card"]
}

sales_df = pd.DataFrame(sales_data)
sales_df
```

</details>

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr><tr><th>1</th><td>1002</td><td>Mona</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-04</td><td>Cash</td></tr><tr><th>2</th><td>1003</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>3</th><td>1004</td><td>Sara</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>2.0</td><td>6200.0</td><td>2025-01-06</td><td>Wallet</td></tr><tr><th>4</th><td>1005</td><td>Youssef</td><td>Tanta</td><td>USB Cable</td><td>Accessories</td><td>3.0</td><td>120.0</td><td>2025-01-07</td><td>Cash</td></tr><tr><th>5</th><td>1006</td><td>Nour</td><td>Mansoura</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>18000.0</td><td>2025-01-08</td><td>Card</td></tr><tr><th>6</th><td>1007</td><td>Ali</td><td>Cairo</td><td>Headphones</td><td>Accessories</td><td>2.0</td><td>1500.0</td><td>2025-01-09</td><td>Wallet</td></tr><tr><th>7</th><td>1008</td><td>Salma</td><td>Giza</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>12000.0</td><td>2025-01-10</td><td>Card</td></tr><tr><th>8</th><td>1009</td><td>Hana</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>NaN</td><td>350.0</td><td>2025-01-11</td><td>Cash</td></tr><tr><th>9</th><td>1010</td><td>Karim</td><td>Tanta</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25500.0</td><td>2025-01-12</td><td>Card</td></tr><tr><th>10</th><td>1011</td><td>Laila</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>1.0</td><td>6100.0</td><td>2025-01-13</td><td>Cash</td></tr><tr><th>11</th><td>1012</td><td>Adam</td><td>Giza</td><td>USB Cable</td><td>Accessories</td><td>4.0</td><td>100.0</td><td>2025-01-14</td><td>Wallet</td></tr><tr><th>12</th><td>1013</td><td>Farah</td><td>None</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>17500.0</td><td>2025-01-15</td><td>Card</td></tr><tr><th>13</th><td>1014</td><td>Ziad</td><td>Mansoura</td><td>Keyboard</td><td>Accessories</td><td>2.0</td><td>850.0</td><td>2025-01-16</td><td>Cash</td></tr><tr><th>14</th><td>1015</td><td>Mariam</td><td>Cairo</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>11800.0</td><td>2025-01-17</td><td>Card</td></tr><tr><th>15</th><td>1016</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>16</th><td>1017</td><td>Rana</td><td>cairo</td><td>Headphones</td><td>accessories</td><td>1.0</td><td>1450.0</td><td>2025-01-18</td><td>Wallet</td></tr><tr><th>17</th><td>1018</td><td>Mostafa</td><td>Alexandria</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>NaN</td><td>2025-01-19</td><td>Card</td></tr><tr><th>18</th><td>1019</td><td>Nadia</td><td>Tanta</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-20</td><td>Cash</td></tr><tr><th>19</th><td>1020</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr></tbody></table>

</details>

<details>
<summary>Show the <code>football_data</code> dataset code</summary>

```python
football_data = {
    "Player_ID": [2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008, 2009, 2010,
                  2011, 2012, 2013, 2014, 2015, 2016, 2017, 2018, 2019, 2020],

    "Player_Name": ["Mohamed Salah", "Lionel Messi", "Cristiano Ronaldo", "Kylian Mbappe",
                    "Erling Haaland", "Kevin De Bruyne", "Jude Bellingham", "Vinicius Jr",
                    "Harry Kane", "Neymar", "Sadio Mane", "Luka Modric", "Karim Benzema",
                    "Bukayo Saka", "Phil Foden", "Robert Lewandowski", "Pedri",
                    "Ousmane Dembele", "Riyad Mahrez", "Achraf Hakimi"],

    "Nationality": ["Egypt", "Argentina", "Portugal", "France", "Norway",
                    "Belgium", "England", "Brazil", "England", "Brazil",
                    "Senegal", "Croatia", "France", "England", "England",
                    "Poland", "Spain", "France", "Algeria", "Morocco"],

    "Club": ["Liverpool", "Inter Miami", "Al Nassr", "Real Madrid", "Manchester City",
             "Manchester City", "Real Madrid", "Real Madrid", "Bayern Munich",
             "Santos", "Al Nassr", "Real Madrid", "Al Ittihad", "Arsenal",
             "Manchester City", "Barcelona", "Barcelona", "PSG", "Al Ahli", "PSG"],

    "Position": ["Forward", "Forward", "Forward", "Forward", "Forward",
                 "Midfielder", "Midfielder", "Forward", "Forward", "Forward",
                 "Forward", "Midfielder", "Forward", "Forward", "Midfielder",
                 "Forward", "Midfielder", "Forward", "Midfielder", "Defender"],

    "Age": [33, 39, 41, 27, 26, 35, 23, 26, 32, 34,
            34, 40, 37, 24, 26, 37, 23, 29, None, 27],

    "Goals": [25, 20, 18, 35, 30, 8, 15, 22, 28, 12,
              10, 5, 15, 19, 12, 26, 4, 10, 8, 3],

    "Assists": [15, 12, 5, 7, 5, 18, 8, 10, 6, 9,
                7, 12, 4, 11, 8, 3, 7, None, 6, 9],

    "Market_Value": [55000000, 25000000, 12000000, 180000000, 170000000,
                     35000000, 140000000, 150000000, 65000000, 30000000,
                     15000000, 5000000, 8000000, 120000000, 110000000,
                     15000000, 80000000, 90000000, 20000000, 60000000],

    "Matches_Played": [38, 35, 32, 40, 35, 30, 36, 37, 34, 25,
                       30, 28, 26, 38, 35, 33, 29, 31, None, 36],

    "League": ["Premier League", "MLS", "Saudi League", "La Liga", "Premier League",
               "Premier League", "La Liga", "La Liga", "Bundesliga", "Brazilian League",
               "Saudi League", "La Liga", "Saudi League", "Premier League",
               "Premier League", "La Liga", "La Liga", "Ligue 1",
               "Saudi League", "Ligue 1"],

    "Foot": ["Left", "Left", "Right", "Right", "Left",
             "Right", "Right", "Right", "Right", "Right",
             "Right", "Right", "Right", "Left", "Left",
             "Right", "Right", "Right", "Left", "Right"],

    "Performance_Level": ["Excellent", "Excellent", "Good", "Excellent", "Excellent",
                          "Very Good", "Excellent", "Excellent", "Very Good", "Good",
                          "Good", "Average", "Good", "Very Good", "Very Good",
                          "Excellent", "Good", "Very Good", "good", "Excellent"]
}

df = pd.DataFrame(football_data)
df
```

</details>

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Player_ID</th><th>Player_Name</th><th>Nationality</th><th>Club</th><th>Position</th><th>Age</th><th>Goals</th><th>Assists</th><th>Market_Value</th><th>Matches_Played</th><th>League</th><th>Foot</th><th>Performance_Level</th></tr></thead><tbody><tr><th>0</th><td>2001</td><td>Mohamed Salah</td><td>Egypt</td><td>Liverpool</td><td>Forward</td><td>33.0</td><td>25</td><td>15.0</td><td>55000000</td><td>38.0</td><td>Premier League</td><td>Left</td><td>Excellent</td></tr><tr><th>1</th><td>2002</td><td>Lionel Messi</td><td>Argentina</td><td>Inter Miami</td><td>Forward</td><td>39.0</td><td>20</td><td>12.0</td><td>25000000</td><td>35.0</td><td>MLS</td><td>Left</td><td>Excellent</td></tr><tr><th>2</th><td>2003</td><td>Cristiano Ronaldo</td><td>Portugal</td><td>Al Nassr</td><td>Forward</td><td>41.0</td><td>18</td><td>5.0</td><td>12000000</td><td>32.0</td><td>Saudi League</td><td>Right</td><td>Good</td></tr><tr><th>3</th><td>2004</td><td>Kylian Mbappe</td><td>France</td><td>Real Madrid</td><td>Forward</td><td>27.0</td><td>35</td><td>7.0</td><td>180000000</td><td>40.0</td><td>La Liga</td><td>Right</td><td>Excellent</td></tr><tr><th>4</th><td>2005</td><td>Erling Haaland</td><td>Norway</td><td>Manchester City</td><td>Forward</td><td>26.0</td><td>30</td><td>5.0</td><td>170000000</td><td>35.0</td><td>Premier League</td><td>Left</td><td>Excellent</td></tr><tr><th>5</th><td>2006</td><td>Kevin De Bruyne</td><td>Belgium</td><td>Manchester City</td><td>Midfielder</td><td>35.0</td><td>8</td><td>18.0</td><td>35000000</td><td>30.0</td><td>Premier League</td><td>Right</td><td>Very Good</td></tr><tr><th>6</th><td>2007</td><td>Jude Bellingham</td><td>England</td><td>Real Madrid</td><td>Midfielder</td><td>23.0</td><td>15</td><td>8.0</td><td>140000000</td><td>36.0</td><td>La Liga</td><td>Right</td><td>Excellent</td></tr><tr><th>7</th><td>2008</td><td>Vinicius Jr</td><td>Brazil</td><td>Real Madrid</td><td>Forward</td><td>26.0</td><td>22</td><td>10.0</td><td>150000000</td><td>37.0</td><td>La Liga</td><td>Right</td><td>Excellent</td></tr><tr><th>8</th><td>2009</td><td>Harry Kane</td><td>England</td><td>Bayern Munich</td><td>Forward</td><td>32.0</td><td>28</td><td>6.0</td><td>65000000</td><td>34.0</td><td>Bundesliga</td><td>Right</td><td>Very Good</td></tr><tr><th>9</th><td>2010</td><td>Neymar</td><td>Brazil</td><td>Santos</td><td>Forward</td><td>34.0</td><td>12</td><td>9.0</td><td>30000000</td><td>25.0</td><td>Brazilian League</td><td>Right</td><td>Good</td></tr><tr><th>10</th><td>2011</td><td>Sadio Mane</td><td>Senegal</td><td>Al Nassr</td><td>Forward</td><td>34.0</td><td>10</td><td>7.0</td><td>15000000</td><td>30.0</td><td>Saudi League</td><td>Right</td><td>Good</td></tr><tr><th>11</th><td>2012</td><td>Luka Modric</td><td>Croatia</td><td>Real Madrid</td><td>Midfielder</td><td>40.0</td><td>5</td><td>12.0</td><td>5000000</td><td>28.0</td><td>La Liga</td><td>Right</td><td>Average</td></tr><tr><th>12</th><td>2013</td><td>Karim Benzema</td><td>France</td><td>Al Ittihad</td><td>Forward</td><td>37.0</td><td>15</td><td>4.0</td><td>8000000</td><td>26.0</td><td>Saudi League</td><td>Right</td><td>Good</td></tr><tr><th>13</th><td>2014</td><td>Bukayo Saka</td><td>England</td><td>Arsenal</td><td>Forward</td><td>24.0</td><td>19</td><td>11.0</td><td>120000000</td><td>38.0</td><td>Premier League</td><td>Left</td><td>Very Good</td></tr><tr><th>14</th><td>2015</td><td>Phil Foden</td><td>England</td><td>Manchester City</td><td>Midfielder</td><td>26.0</td><td>12</td><td>8.0</td><td>110000000</td><td>35.0</td><td>Premier League</td><td>Left</td><td>Very Good</td></tr><tr><th>15</th><td>2016</td><td>Robert Lewandowski</td><td>Poland</td><td>Barcelona</td><td>Forward</td><td>37.0</td><td>26</td><td>3.0</td><td>15000000</td><td>33.0</td><td>La Liga</td><td>Right</td><td>Excellent</td></tr><tr><th>16</th><td>2017</td><td>Pedri</td><td>Spain</td><td>Barcelona</td><td>Midfielder</td><td>23.0</td><td>4</td><td>7.0</td><td>80000000</td><td>29.0</td><td>La Liga</td><td>Right</td><td>Good</td></tr><tr><th>17</th><td>2018</td><td>Ousmane Dembele</td><td>France</td><td>PSG</td><td>Forward</td><td>29.0</td><td>10</td><td>NaN</td><td>90000000</td><td>31.0</td><td>Ligue 1</td><td>Right</td><td>Very Good</td></tr><tr><th>18</th><td>2019</td><td>Riyad Mahrez</td><td>Algeria</td><td>Al Ahli</td><td>Midfielder</td><td>NaN</td><td>8</td><td>6.0</td><td>20000000</td><td>NaN</td><td>Saudi League</td><td>Left</td><td>good</td></tr><tr><th>19</th><td>2020</td><td>Achraf Hakimi</td><td>Morocco</td><td>PSG</td><td>Defender</td><td>27.0</td><td>3</td><td>9.0</td><td>60000000</td><td>36.0</td><td>Ligue 1</td><td>Right</td><td>Excellent</td></tr></tbody></table>

</details>

#### 4.1 Saving the Dummy Dataset

We can save a DataFrame to a file and read it later. The `index=False` argument prevents Pandas from writing the DataFrame index as an extra column.

```python
sales_df.to_csv("sales_data.csv", index=False)
sales_df.to_excel("sales_data.xlsx", index=False, sheet_name="Sales")
sales_df.to_json("sales_data.json", orient="records", indent=4)
sales_df.to_csv("sales_data.txt", sep="|", index=False)
```

```python
df.to_excel("sales_data.xlsx", index=False, sheet_name="shopping_trends.csv")
```

## 5. Reading/Importing Data from differenet sources

Pandas provides different functions for reading data. The examples below use the sample files included with this notebook.

> Run the notebook from its main folder so that the relative `data/` paths work.

#### 5.1 Reading CSV Files — `pd.read_csv("file_name")`

CSV files store tabular data as text, usually separated by commas.

```python
df_csv = pd.read_csv("sales_data.csv")
df_csv.head()
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr><tr><th>1</th><td>1002</td><td>Mona</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-04</td><td>Cash</td></tr><tr><th>2</th><td>1003</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>3</th><td>1004</td><td>Sara</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>2.0</td><td>6200.0</td><td>2025-01-06</td><td>Wallet</td></tr><tr><th>4</th><td>1005</td><td>Youssef</td><td>Tanta</td><td>USB Cable</td><td>Accessories</td><td>3.0</td><td>120.0</td><td>2025-01-07</td><td>Cash</td></tr></tbody></table>

#### 5.2 Reading Excel Files — `pd.read_excel()`

Use `pd.read_excel()` to read data from an Excel worksheet. Reading Excel files may require an engine such as `openpyxl`.

```python
df_excel = pd.read_excel("sales_data.xlsx", sheet_name="Sales")
df_excel.head()
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr><tr><th>1</th><td>1002</td><td>Mona</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-04</td><td>Cash</td></tr><tr><th>2</th><td>1003</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>3</th><td>1004</td><td>Sara</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>2.0</td><td>6200.0</td><td>2025-01-06</td><td>Wallet</td></tr><tr><th>4</th><td>1005</td><td>Youssef</td><td>Tanta</td><td>USB Cable</td><td>Accessories</td><td>3.0</td><td>120.0</td><td>2025-01-07</td><td>Cash</td></tr></tbody></table>

#### 5.3 Reading JSON Files — `pd.read_json()`

JSON is a common format for exchanging structured data, especially in web applications and APIs.

```python
df_json = pd.read_json("sales_data.json")
df_json
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr><tr><th>1</th><td>1002</td><td>Mona</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-04</td><td>Cash</td></tr><tr><th>2</th><td>1003</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>3</th><td>1004</td><td>Sara</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>2.0</td><td>6200.0</td><td>2025-01-06</td><td>Wallet</td></tr><tr><th>4</th><td>1005</td><td>Youssef</td><td>Tanta</td><td>USB Cable</td><td>Accessories</td><td>3.0</td><td>120.0</td><td>2025-01-07</td><td>Cash</td></tr><tr><th>5</th><td>1006</td><td>Nour</td><td>Mansoura</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>18000.0</td><td>2025-01-08</td><td>Card</td></tr><tr><th>6</th><td>1007</td><td>Ali</td><td>Cairo</td><td>Headphones</td><td>Accessories</td><td>2.0</td><td>1500.0</td><td>2025-01-09</td><td>Wallet</td></tr><tr><th>7</th><td>1008</td><td>Salma</td><td>Giza</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>12000.0</td><td>2025-01-10</td><td>Card</td></tr><tr><th>8</th><td>1009</td><td>Hana</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>NaN</td><td>350.0</td><td>2025-01-11</td><td>Cash</td></tr><tr><th>9</th><td>1010</td><td>Karim</td><td>Tanta</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25500.0</td><td>2025-01-12</td><td>Card</td></tr><tr><th>10</th><td>1011</td><td>Laila</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>1.0</td><td>6100.0</td><td>2025-01-13</td><td>Cash</td></tr><tr><th>11</th><td>1012</td><td>Adam</td><td>Giza</td><td>USB Cable</td><td>Accessories</td><td>4.0</td><td>100.0</td><td>2025-01-14</td><td>Wallet</td></tr><tr><th>12</th><td>1013</td><td>Farah</td><td>None</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>17500.0</td><td>2025-01-15</td><td>Card</td></tr><tr><th>13</th><td>1014</td><td>Ziad</td><td>Mansoura</td><td>Keyboard</td><td>Accessories</td><td>2.0</td><td>850.0</td><td>2025-01-16</td><td>Cash</td></tr><tr><th>14</th><td>1015</td><td>Mariam</td><td>Cairo</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>11800.0</td><td>2025-01-17</td><td>Card</td></tr><tr><th>15</th><td>1016</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>16</th><td>1017</td><td>Rana</td><td>cairo</td><td>Headphones</td><td>accessories</td><td>1.0</td><td>1450.0</td><td>2025-01-18</td><td>Wallet</td></tr><tr><th>17</th><td>1018</td><td>Mostafa</td><td>Alexandria</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>NaN</td><td>2025-01-19</td><td>Card</td></tr><tr><th>18</th><td>1019</td><td>Nadia</td><td>Tanta</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-20</td><td>Cash</td></tr><tr><th>19</th><td>1020</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr></tbody></table>

</details>

#### 5.4 Reading Text Files with Different Separators

Text files may use separators other than commas. Use the `sep` parameter to specify the delimiter.

```python
df_txt = pd.read_csv("sales_data.txt", sep="|")
df_txt
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr><tr><th>1</th><td>1002</td><td>Mona</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-04</td><td>Cash</td></tr><tr><th>2</th><td>1003</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>3</th><td>1004</td><td>Sara</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>2.0</td><td>6200.0</td><td>2025-01-06</td><td>Wallet</td></tr><tr><th>4</th><td>1005</td><td>Youssef</td><td>Tanta</td><td>USB Cable</td><td>Accessories</td><td>3.0</td><td>120.0</td><td>2025-01-07</td><td>Cash</td></tr><tr><th>5</th><td>1006</td><td>Nour</td><td>Mansoura</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>18000.0</td><td>2025-01-08</td><td>Card</td></tr><tr><th>6</th><td>1007</td><td>Ali</td><td>Cairo</td><td>Headphones</td><td>Accessories</td><td>2.0</td><td>1500.0</td><td>2025-01-09</td><td>Wallet</td></tr><tr><th>7</th><td>1008</td><td>Salma</td><td>Giza</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>12000.0</td><td>2025-01-10</td><td>Card</td></tr><tr><th>8</th><td>1009</td><td>Hana</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>NaN</td><td>350.0</td><td>2025-01-11</td><td>Cash</td></tr><tr><th>9</th><td>1010</td><td>Karim</td><td>Tanta</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25500.0</td><td>2025-01-12</td><td>Card</td></tr><tr><th>10</th><td>1011</td><td>Laila</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>1.0</td><td>6100.0</td><td>2025-01-13</td><td>Cash</td></tr><tr><th>11</th><td>1012</td><td>Adam</td><td>Giza</td><td>USB Cable</td><td>Accessories</td><td>4.0</td><td>100.0</td><td>2025-01-14</td><td>Wallet</td></tr><tr><th>12</th><td>1013</td><td>Farah</td><td>NaN</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>17500.0</td><td>2025-01-15</td><td>Card</td></tr><tr><th>13</th><td>1014</td><td>Ziad</td><td>Mansoura</td><td>Keyboard</td><td>Accessories</td><td>2.0</td><td>850.0</td><td>2025-01-16</td><td>Cash</td></tr><tr><th>14</th><td>1015</td><td>Mariam</td><td>Cairo</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>11800.0</td><td>2025-01-17</td><td>Card</td></tr><tr><th>15</th><td>1016</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>16</th><td>1017</td><td>Rana</td><td>cairo</td><td>Headphones</td><td>accessories</td><td>1.0</td><td>1450.0</td><td>2025-01-18</td><td>Wallet</td></tr><tr><th>17</th><td>1018</td><td>Mostafa</td><td>Alexandria</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>NaN</td><td>2025-01-19</td><td>Card</td></tr><tr><th>18</th><td>1019</td><td>Nadia</td><td>Tanta</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-20</td><td>Cash</td></tr><tr><th>19</th><td>1020</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr></tbody></table>

</details>

#### 5.5 Reading Data from a URL

`read_csv()` can read a CSV file directly from a URL, provided the file is publicly accessible and the environment has internet access.

The example uses a public sample CSV.

```python
# Requires an internet connection.
df_url = pd.read_csv("https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv")
df_url
```

**Output:**

<table><thead><tr><th></th><th>sepal_length</th><th>sepal_width</th><th>petal_length</th><th>petal_width</th><th>species</th></tr></thead><tbody><tr><th>0</th><td>5.1</td><td>3.5</td><td>1.4</td><td>0.2</td><td>setosa</td></tr><tr><th>1</th><td>4.9</td><td>3.0</td><td>1.4</td><td>0.2</td><td>setosa</td></tr><tr><th>2</th><td>4.7</td><td>3.2</td><td>1.3</td><td>0.2</td><td>setosa</td></tr><tr><th>3</th><td>4.6</td><td>3.1</td><td>1.5</td><td>0.2</td><td>setosa</td></tr><tr><th>4</th><td>5.0</td><td>3.6</td><td>1.4</td><td>0.2</td><td>setosa</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>145</th><td>6.7</td><td>3.0</td><td>5.2</td><td>2.3</td><td>virginica</td></tr><tr><th>146</th><td>6.3</td><td>2.5</td><td>5.0</td><td>1.9</td><td>virginica</td></tr><tr><th>147</th><td>6.5</td><td>3.0</td><td>5.2</td><td>2.0</td><td>virginica</td></tr><tr><th>148</th><td>6.2</td><td>3.4</td><td>5.4</td><td>2.3</td><td>virginica</td></tr><tr><th>149</th><td>5.9</td><td>3.0</td><td>5.1</td><td>1.8</td><td>virginica</td></tr></tbody></table>
<p>150 rows × 5 columns</p>

#### 5.6 Reading Data from SQL Server

`pd.read_sql()` executes a SQL query and returns the result as a DataFrame.

The following is a SQL Server example. It assumes that:
- SQL Server is installed and running.
- A database and a `Customers` table already exist.
- The connection details are changed to match your own environment.
- Required packages such as `pyodbc` and `SQLAlchemy` are installed.

Example table:

| Customer_ID | Customer_Name | City | Age |
|---:|---|---|---:|
| 1 | Ahmed | Cairo | 25 |
| 2 | Mona | Giza | 28 |
| 3 | Omar | Alexandria | 22 |

Example SQL query:

```sql
SELECT * FROM Customers;
```

## 6. Important .read_csv() parameters

| Parameter | Purpose |
|---|---|
| `sep` | Defines the separator between values. |
| `header` | Defines which row contains column names. |
| `names` | Provides column names manually. |
| `index_col` | Sets a column as the DataFrame index. |
| `usecols` | Reads selected columns only. |
| `nrows` | Reads a limited number of rows. |
| `skiprows` | Skips selected rows. |
| `encoding` | Defines how text is decoded. |
| `na_values` | Defines additional values to treat as missing. |

```python
sales_df
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr><tr><th>1</th><td>1002</td><td>Mona</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-04</td><td>Cash</td></tr><tr><th>2</th><td>1003</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>3</th><td>1004</td><td>Sara</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>2.0</td><td>6200.0</td><td>2025-01-06</td><td>Wallet</td></tr><tr><th>4</th><td>1005</td><td>Youssef</td><td>Tanta</td><td>USB Cable</td><td>Accessories</td><td>3.0</td><td>120.0</td><td>2025-01-07</td><td>Cash</td></tr><tr><th>5</th><td>1006</td><td>Nour</td><td>Mansoura</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>18000.0</td><td>2025-01-08</td><td>Card</td></tr><tr><th>6</th><td>1007</td><td>Ali</td><td>Cairo</td><td>Headphones</td><td>Accessories</td><td>2.0</td><td>1500.0</td><td>2025-01-09</td><td>Wallet</td></tr><tr><th>7</th><td>1008</td><td>Salma</td><td>Giza</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>12000.0</td><td>2025-01-10</td><td>Card</td></tr><tr><th>8</th><td>1009</td><td>Hana</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>NaN</td><td>350.0</td><td>2025-01-11</td><td>Cash</td></tr><tr><th>9</th><td>1010</td><td>Karim</td><td>Tanta</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25500.0</td><td>2025-01-12</td><td>Card</td></tr><tr><th>10</th><td>1011</td><td>Laila</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>1.0</td><td>6100.0</td><td>2025-01-13</td><td>Cash</td></tr><tr><th>11</th><td>1012</td><td>Adam</td><td>Giza</td><td>USB Cable</td><td>Accessories</td><td>4.0</td><td>100.0</td><td>2025-01-14</td><td>Wallet</td></tr><tr><th>12</th><td>1013</td><td>Farah</td><td>None</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>17500.0</td><td>2025-01-15</td><td>Card</td></tr><tr><th>13</th><td>1014</td><td>Ziad</td><td>Mansoura</td><td>Keyboard</td><td>Accessories</td><td>2.0</td><td>850.0</td><td>2025-01-16</td><td>Cash</td></tr><tr><th>14</th><td>1015</td><td>Mariam</td><td>Cairo</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>11800.0</td><td>2025-01-17</td><td>Card</td></tr><tr><th>15</th><td>1016</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>16</th><td>1017</td><td>Rana</td><td>cairo</td><td>Headphones</td><td>accessories</td><td>1.0</td><td>1450.0</td><td>2025-01-18</td><td>Wallet</td></tr><tr><th>17</th><td>1018</td><td>Mostafa</td><td>Alexandria</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>NaN</td><td>2025-01-19</td><td>Card</td></tr><tr><th>18</th><td>1019</td><td>Nadia</td><td>Tanta</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-20</td><td>Cash</td></tr><tr><th>19</th><td>1020</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr></tbody></table>

</details>

```python
# Read a file using a different separator
df_sep = pd.read_csv("sales_data.csv", sep="|")
df_sep
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Order_ID,Customer,City,Product,Category,Quantity,Unit_Price,Order_Date,Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001,Ahmed,Cairo,Laptop,Electronics,1.0,25000....</td></tr><tr><th>1</th><td>1002,Mona,Alexandria,Mouse,Accessories,2.0,350...</td></tr><tr><th>2</th><td>1003,Omar,Giza,Keyboard,Accessories,1.0,900.0,...</td></tr><tr><th>3</th><td>1004,Sara,Cairo,Monitor,Electronics,2.0,6200.0...</td></tr><tr><th>4</th><td>1005,Youssef,Tanta,USB Cable,Accessories,3.0,1...</td></tr><tr><th>5</th><td>1006,Nour,Mansoura,Phone,Electronics,1.0,18000...</td></tr><tr><th>6</th><td>1007,Ali,Cairo,Headphones,Accessories,2.0,1500...</td></tr><tr><th>7</th><td>1008,Salma,Giza,Tablet,Electronics,1.0,12000.0...</td></tr><tr><th>8</th><td>1009,Hana,Alexandria,Mouse,Accessories,,350.0,...</td></tr><tr><th>9</th><td>1010,Karim,Tanta,Laptop,Electronics,1.0,25500....</td></tr><tr><th>10</th><td>1011,Laila,Cairo,Monitor,Electronics,1.0,6100....</td></tr><tr><th>11</th><td>1012,Adam,Giza,USB Cable,Accessories,4.0,100.0...</td></tr><tr><th>12</th><td>1013,Farah,,Phone,Electronics,1.0,17500.0,2025...</td></tr><tr><th>13</th><td>1014,Ziad,Mansoura,Keyboard,Accessories,2.0,85...</td></tr><tr><th>14</th><td>1015,Mariam,Cairo,Tablet,Electronics,1.0,11800...</td></tr><tr><th>15</th><td>1016,Omar,Giza,Keyboard,Accessories,1.0,900.0,...</td></tr><tr><th>16</th><td>1017,Rana,cairo,Headphones,accessories,1.0,145...</td></tr><tr><th>17</th><td>1018,Mostafa,Alexandria,Laptop,Electronics,1.0...</td></tr><tr><th>18</th><td>1019,Nadia,Tanta,Mouse,Accessories,2.0,350.0,2...</td></tr><tr><th>19</th><td>1020,Ahmed,Cairo,Laptop,Electronics,1.0,25000....</td></tr></tbody></table>

</details>

```python
# Read only selected columns
df_cols = pd.read_csv("sales_data.csv", usecols=["Order_ID", "Customer", "City"])
df_cols
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td></tr><tr><th>1</th><td>1002</td><td>Mona</td><td>Alexandria</td></tr><tr><th>2</th><td>1003</td><td>Omar</td><td>Giza</td></tr><tr><th>3</th><td>1004</td><td>Sara</td><td>Cairo</td></tr><tr><th>4</th><td>1005</td><td>Youssef</td><td>Tanta</td></tr><tr><th>5</th><td>1006</td><td>Nour</td><td>Mansoura</td></tr><tr><th>6</th><td>1007</td><td>Ali</td><td>Cairo</td></tr><tr><th>7</th><td>1008</td><td>Salma</td><td>Giza</td></tr><tr><th>8</th><td>1009</td><td>Hana</td><td>Alexandria</td></tr><tr><th>9</th><td>1010</td><td>Karim</td><td>Tanta</td></tr><tr><th>10</th><td>1011</td><td>Laila</td><td>Cairo</td></tr><tr><th>11</th><td>1012</td><td>Adam</td><td>Giza</td></tr><tr><th>12</th><td>1013</td><td>Farah</td><td>NaN</td></tr><tr><th>13</th><td>1014</td><td>Ziad</td><td>Mansoura</td></tr><tr><th>14</th><td>1015</td><td>Mariam</td><td>Cairo</td></tr><tr><th>15</th><td>1016</td><td>Omar</td><td>Giza</td></tr><tr><th>16</th><td>1017</td><td>Rana</td><td>cairo</td></tr><tr><th>17</th><td>1018</td><td>Mostafa</td><td>Alexandria</td></tr><tr><th>18</th><td>1019</td><td>Nadia</td><td>Tanta</td></tr><tr><th>19</th><td>1020</td><td>Ahmed</td><td>Cairo</td></tr></tbody></table>

</details>

```python
# Read only the first 5 rows
df_nrows = pd.read_csv("sales_data.csv", nrows=5)
df_nrows
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr><tr><th>1</th><td>1002</td><td>Mona</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-04</td><td>Cash</td></tr><tr><th>2</th><td>1003</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>3</th><td>1004</td><td>Sara</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>2.0</td><td>6200.0</td><td>2025-01-06</td><td>Wallet</td></tr><tr><th>4</th><td>1005</td><td>Youssef</td><td>Tanta</td><td>USB Cable</td><td>Accessories</td><td>3.0</td><td>120.0</td><td>2025-01-07</td><td>Cash</td></tr></tbody></table>

```python
# Treat "Unknown" as a missing value
df_na = pd.read_csv("sales_data.csv", na_values=["Unknown"])
df_na
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr><tr><th>1</th><td>1002</td><td>Mona</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-04</td><td>Cash</td></tr><tr><th>2</th><td>1003</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>3</th><td>1004</td><td>Sara</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>2.0</td><td>6200.0</td><td>2025-01-06</td><td>Wallet</td></tr><tr><th>4</th><td>1005</td><td>Youssef</td><td>Tanta</td><td>USB Cable</td><td>Accessories</td><td>3.0</td><td>120.0</td><td>2025-01-07</td><td>Cash</td></tr><tr><th>5</th><td>1006</td><td>Nour</td><td>Mansoura</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>18000.0</td><td>2025-01-08</td><td>Card</td></tr><tr><th>6</th><td>1007</td><td>Ali</td><td>Cairo</td><td>Headphones</td><td>Accessories</td><td>2.0</td><td>1500.0</td><td>2025-01-09</td><td>Wallet</td></tr><tr><th>7</th><td>1008</td><td>Salma</td><td>Giza</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>12000.0</td><td>2025-01-10</td><td>Card</td></tr><tr><th>8</th><td>1009</td><td>Hana</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>NaN</td><td>350.0</td><td>2025-01-11</td><td>Cash</td></tr><tr><th>9</th><td>1010</td><td>Karim</td><td>Tanta</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25500.0</td><td>2025-01-12</td><td>Card</td></tr><tr><th>10</th><td>1011</td><td>Laila</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>1.0</td><td>6100.0</td><td>2025-01-13</td><td>Cash</td></tr><tr><th>11</th><td>1012</td><td>Adam</td><td>Giza</td><td>USB Cable</td><td>Accessories</td><td>4.0</td><td>100.0</td><td>2025-01-14</td><td>Wallet</td></tr><tr><th>12</th><td>1013</td><td>Farah</td><td>NaN</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>17500.0</td><td>2025-01-15</td><td>Card</td></tr><tr><th>13</th><td>1014</td><td>Ziad</td><td>Mansoura</td><td>Keyboard</td><td>Accessories</td><td>2.0</td><td>850.0</td><td>2025-01-16</td><td>Cash</td></tr><tr><th>14</th><td>1015</td><td>Mariam</td><td>Cairo</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>11800.0</td><td>2025-01-17</td><td>Card</td></tr><tr><th>15</th><td>1016</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>16</th><td>1017</td><td>Rana</td><td>cairo</td><td>Headphones</td><td>accessories</td><td>1.0</td><td>1450.0</td><td>2025-01-18</td><td>Wallet</td></tr><tr><th>17</th><td>1018</td><td>Mostafa</td><td>Alexandria</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>NaN</td><td>2025-01-19</td><td>Card</td></tr><tr><th>18</th><td>1019</td><td>Nadia</td><td>Tanta</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-20</td><td>Cash</td></tr><tr><th>19</th><td>1020</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr></tbody></table>

</details>

## 7. Data Overview

After loading data, the first step is to understand its structure and contents before starting analysis or cleaning.

#### 7.1 Understanding DataFrame Structure

| method | Purpose |
|---|---|
| `head()` | displays the first rows.|
| `tail()` | displays the last rows.|
| `sample()`| displays random rows.|
| `shape` |returns the number of rows and columns.|
| `columns`| returns column names.|
| `index` |describes the row index.|
| `dtypes` |shows each column's data type.|

```python
sales_df.head()
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr><tr><th>1</th><td>1002</td><td>Mona</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-04</td><td>Cash</td></tr><tr><th>2</th><td>1003</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>3</th><td>1004</td><td>Sara</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>2.0</td><td>6200.0</td><td>2025-01-06</td><td>Wallet</td></tr><tr><th>4</th><td>1005</td><td>Youssef</td><td>Tanta</td><td>USB Cable</td><td>Accessories</td><td>3.0</td><td>120.0</td><td>2025-01-07</td><td>Cash</td></tr></tbody></table>

```python
sales_df.head(10)
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr><tr><th>1</th><td>1002</td><td>Mona</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-04</td><td>Cash</td></tr><tr><th>2</th><td>1003</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>3</th><td>1004</td><td>Sara</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>2.0</td><td>6200.0</td><td>2025-01-06</td><td>Wallet</td></tr><tr><th>4</th><td>1005</td><td>Youssef</td><td>Tanta</td><td>USB Cable</td><td>Accessories</td><td>3.0</td><td>120.0</td><td>2025-01-07</td><td>Cash</td></tr><tr><th>5</th><td>1006</td><td>Nour</td><td>Mansoura</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>18000.0</td><td>2025-01-08</td><td>Card</td></tr><tr><th>6</th><td>1007</td><td>Ali</td><td>Cairo</td><td>Headphones</td><td>Accessories</td><td>2.0</td><td>1500.0</td><td>2025-01-09</td><td>Wallet</td></tr><tr><th>7</th><td>1008</td><td>Salma</td><td>Giza</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>12000.0</td><td>2025-01-10</td><td>Card</td></tr><tr><th>8</th><td>1009</td><td>Hana</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>NaN</td><td>350.0</td><td>2025-01-11</td><td>Cash</td></tr><tr><th>9</th><td>1010</td><td>Karim</td><td>Tanta</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25500.0</td><td>2025-01-12</td><td>Card</td></tr></tbody></table>

```python
sales_df.tail()
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>15</th><td>1016</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>16</th><td>1017</td><td>Rana</td><td>cairo</td><td>Headphones</td><td>accessories</td><td>1.0</td><td>1450.0</td><td>2025-01-18</td><td>Wallet</td></tr><tr><th>17</th><td>1018</td><td>Mostafa</td><td>Alexandria</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>NaN</td><td>2025-01-19</td><td>Card</td></tr><tr><th>18</th><td>1019</td><td>Nadia</td><td>Tanta</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-20</td><td>Cash</td></tr><tr><th>19</th><td>1020</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr></tbody></table>

```python
sales_df.tail(10)
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>10</th><td>1011</td><td>Laila</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>1.0</td><td>6100.0</td><td>2025-01-13</td><td>Cash</td></tr><tr><th>11</th><td>1012</td><td>Adam</td><td>Giza</td><td>USB Cable</td><td>Accessories</td><td>4.0</td><td>100.0</td><td>2025-01-14</td><td>Wallet</td></tr><tr><th>12</th><td>1013</td><td>Farah</td><td>None</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>17500.0</td><td>2025-01-15</td><td>Card</td></tr><tr><th>13</th><td>1014</td><td>Ziad</td><td>Mansoura</td><td>Keyboard</td><td>Accessories</td><td>2.0</td><td>850.0</td><td>2025-01-16</td><td>Cash</td></tr><tr><th>14</th><td>1015</td><td>Mariam</td><td>Cairo</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>11800.0</td><td>2025-01-17</td><td>Card</td></tr><tr><th>15</th><td>1016</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>16</th><td>1017</td><td>Rana</td><td>cairo</td><td>Headphones</td><td>accessories</td><td>1.0</td><td>1450.0</td><td>2025-01-18</td><td>Wallet</td></tr><tr><th>17</th><td>1018</td><td>Mostafa</td><td>Alexandria</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>NaN</td><td>2025-01-19</td><td>Card</td></tr><tr><th>18</th><td>1019</td><td>Nadia</td><td>Tanta</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-20</td><td>Cash</td></tr><tr><th>19</th><td>1020</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr></tbody></table>

```python
sales_df.sample()       # return random data
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>16</th><td>1017</td><td>Rana</td><td>cairo</td><td>Headphones</td><td>accessories</td><td>1.0</td><td>1450.0</td><td>2025-01-18</td><td>Wallet</td></tr></tbody></table>

```python
sales_df.shape
```

**Output:**

```text
(20, 9)
```

```python
sales_df.index
```

**Output:**

```text
RangeIndex(start=0, stop=20, step=1)
```

```python
sales_df.dtypes
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>Order_ID</th><td>int64</td></tr><tr><th>Customer</th><td>object</td></tr><tr><th>City</th><td>object</td></tr><tr><th>Product</th><td>object</td></tr><tr><th>Category</th><td>object</td></tr><tr><th>Quantity</th><td>float64</td></tr><tr><th>Unit_Price</th><td>float64</td></tr><tr><th>Order_Date</th><td>object</td></tr><tr><th>Payment_Method</th><td>object</td></tr></tbody></table>

```python
sales_df.columns
```

**Output:**

```text
Index(['Order_ID', 'Customer', 'City', 'Product', 'Category', 'Quantity',
       'Unit_Price', 'Order_Date', 'Payment_Method'],
      dtype='object')
```

## 8. DataFrame Information

- `df.info()` gives a concise summary, including non-null counts and data types.
- `df.describe()` summarizes numerical columns by default. (number and date)
- `df.describe(include='number')` summaries for numerical columns (number only)
- `df.describe(include='O')` summarizes Categorical columns
- `df.describe(include='all')` includes summaries for categorical columns too.

Numerical columns contain measurable numbers, while categorical columns represent groups or labels.

```python
df_Luke
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>0</th><td>Senior Data Engineer</td><td>Senior Clinical Data Engineer / Principal Clin...</td><td>Watertown, CT</td><td>via Work Nearby</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-06-16 13:44:15</td><td>False</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>NaN</td><td>Boehringer Ingelheim</td><td>None</td><td>None</td></tr><tr><th>1</th><td>Data Analyst</td><td>Data Analyst</td><td>Guadalajara, Jalisco, Mexico</td><td>via BeBee México</td><td>Full-time</td><td>False</td><td>Mexico</td><td>2023-01-14 13:18:07</td><td>False</td><td>False</td><td>Mexico</td><td>None</td><td>NaN</td><td>NaN</td><td>Hewlett Packard Enterprise</td><td>['r', 'python', 'sql', 'nosql', 'power bi', 't...</td><td>{'analyst_tools': ['power bi', 'tableau'], 'pr...</td></tr><tr><th>2</th><td>Data Engineer</td><td>Data Engineer/Scientist/Analyst, Mid or Senior...</td><td>Berlin, Germany</td><td>via LinkedIn</td><td>Full-time</td><td>False</td><td>Germany</td><td>2023-10-10 13:14:55</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>NaN</td><td>ALPHA Augmented Services</td><td>['python', 'sql', 'c#', 'azure', 'airflow', 'd...</td><td>{'analyst_tools': ['dax'], 'cloud': ['azure'],...</td></tr><tr><th>3</th><td>Data Engineer</td><td>LEAD ENGINEER - PRINCIPAL ANALYST - PRINCIPAL ...</td><td>San Antonio, TX</td><td>via Diversity.com</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-07-04 13:01:41</td><td>True</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>NaN</td><td>Southwest Research Institute</td><td>['python', 'c++', 'java', 'matlab', 'aws', 'te...</td><td>{'cloud': ['aws'], 'libraries': ['tensorflow',...</td></tr><tr><th>4</th><td>Data Engineer</td><td>Data Engineer- Sr Jobs</td><td>Washington, DC</td><td>via Clearance Jobs</td><td>Full-time</td><td>False</td><td>Sudan</td><td>2023-08-07 14:29:36</td><td>False</td><td>False</td><td>Sudan</td><td>None</td><td>NaN</td><td>NaN</td><td>Kristina Daniel</td><td>['bash', 'python', 'oracle', 'aws', 'ansible',...</td><td>{'cloud': ['oracle', 'aws'], 'other': ['ansibl...</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>785736</th><td>Software Engineer</td><td>DevOps Engineer</td><td>Singapura</td><td>melalui Trabajo.org</td><td>Pekerjaan tetap</td><td>False</td><td>Singapore</td><td>2023-03-13 06:16:16</td><td>False</td><td>False</td><td>Singapore</td><td>None</td><td>NaN</td><td>NaN</td><td>CAREERSTAR INTERNATIONAL PTE. LTD.</td><td>['bash', 'python', 'perl', 'linux', 'unix', 'k...</td><td>{'os': ['linux', 'unix'], 'other': ['kubernete...</td></tr><tr><th>785737</th><td>Data Analyst</td><td>CRM Data Analyst</td><td>Bad Rodach, Jerman</td><td>melalui BeBee Deutschland</td><td>Pekerjaan tetap</td><td>False</td><td>Germany</td><td>2023-03-12 06:18:18</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>NaN</td><td>HABA FAMILYGROUP</td><td>['sas', 'sas', 'sql', 'excel']</td><td>{'analyst_tools': ['sas', 'excel'], 'programmi...</td></tr><tr><th>785738</th><td>Business Analyst</td><td>Commercial Analyst - Start Now</td><td>Malaysia</td><td>melalui Ricebowl</td><td>Pekerjaan tetap</td><td>False</td><td>Malaysia</td><td>2023-03-12 06:32:36</td><td>False</td><td>False</td><td>Malaysia</td><td>None</td><td>NaN</td><td>NaN</td><td>Lendlease Corporation</td><td>['powerpoint', 'excel']</td><td>{'analyst_tools': ['powerpoint', 'excel']}</td></tr><tr><th>785739</th><td>Data Engineer</td><td>Principal Associate, Data Engineer (Remote-Eli...</td><td>Newark, New Jersey, Amerika Serikat</td><td>melalui Recruit.net</td><td>Pekerjaan tetap</td><td>False</td><td>Sudan</td><td>2023-03-12 06:32:15</td><td>False</td><td>False</td><td>Sudan</td><td>None</td><td>NaN</td><td>NaN</td><td>Capital One</td><td>['python', 'go', 'nosql', 'sql', 'mongo', 'she...</td><td>{'cloud': ['aws', 'snowflake', 'azure', 'redsh...</td></tr><tr><th>785740</th><td>Software Engineer</td><td>AWS System Analyst</td><td>India</td><td>melalui Trigyn</td><td>Pekerjaan tetap</td><td>False</td><td>India</td><td>2023-03-13 06:16:31</td><td>False</td><td>False</td><td>India</td><td>None</td><td>NaN</td><td>NaN</td><td>Trigyn</td><td>['aws', 'flow']</td><td>{'cloud': ['aws'], 'other': ['flow']}</td></tr></tbody></table>
<p>785741 rows × 17 columns</p>

`df.info`

This gives us:

- Total number of entries
- Number of columns
- Column name
- Count of non-null items in each column
- Data type of each column

```python
df_Luke.info()
```

```python
df_Luke.describe()
```

**Output:**

<table><thead><tr><th></th><th>salary_year_avg</th><th>salary_hour_avg</th></tr></thead><tbody><tr><th>count</th><td>22003.000000</td><td>10662.000000</td></tr><tr><th>mean</th><td>123286.274072</td><td>47.016598</td></tr><tr><th>std</th><td>48312.449482</td><td>21.890738</td></tr><tr><th>min</th><td>15000.000000</td><td>8.000000</td></tr><tr><th>25%</th><td>90000.000000</td><td>27.500000</td></tr><tr><th>50%</th><td>115000.000000</td><td>45.980000</td></tr><tr><th>75%</th><td>150000.000000</td><td>61.159996</td></tr><tr><th>max</th><td>960000.000000</td><td>391.000000</td></tr></tbody></table>

```python
df_Luke.describe(include='number')
```

**Output:**

<table><thead><tr><th></th><th>salary_year_avg</th><th>salary_hour_avg</th></tr></thead><tbody><tr><th>count</th><td>22003.000000</td><td>10662.000000</td></tr><tr><th>mean</th><td>123286.274072</td><td>47.016598</td></tr><tr><th>std</th><td>48312.449482</td><td>21.890738</td></tr><tr><th>min</th><td>15000.000000</td><td>8.000000</td></tr><tr><th>25%</th><td>90000.000000</td><td>27.500000</td></tr><tr><th>50%</th><td>115000.000000</td><td>45.980000</td></tr><tr><th>75%</th><td>150000.000000</td><td>61.159996</td></tr><tr><th>max</th><td>960000.000000</td><td>391.000000</td></tr></tbody></table>

```python
df_Luke.describe(include='O')
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>search_location</th><th>job_posted_date</th><th>job_country</th><th>salary_rate</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>count</th><td>785741</td><td>785740</td><td>784696</td><td>785733</td><td>773074</td><td>785741</td><td>785741</td><td>785692</td><td>33067</td><td>785723</td><td>668704</td><td>668704</td></tr><tr><th>unique</th><td>10</td><td>234673</td><td>17217</td><td>7903</td><td>47</td><td>173</td><td>607192</td><td>160</td><td>5</td><td>139982</td><td>177562</td><td>177562</td></tr><tr><th>top</th><td>Data Analyst</td><td>Data Engineer</td><td>Anywhere</td><td>via LinkedIn</td><td>Full-time</td><td>India</td><td>2023-08-24 11:35:33</td><td>United States</td><td>year</td><td>Emprego</td><td>['excel']</td><td>{'analyst_tools': ['excel']}</td></tr><tr><th>freq</th><td>196075</td><td>53908</td><td>69552</td><td>186679</td><td>701727</td><td>51088</td><td>10</td><td>206292</td><td>22004</td><td>6664</td><td>13238</td><td>13238</td></tr></tbody></table>

```python
df_Luke.describe(include='object')
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>search_location</th><th>job_posted_date</th><th>job_country</th><th>salary_rate</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>count</th><td>785741</td><td>785740</td><td>784696</td><td>785733</td><td>773074</td><td>785741</td><td>785741</td><td>785692</td><td>33067</td><td>785723</td><td>668704</td><td>668704</td></tr><tr><th>unique</th><td>10</td><td>234673</td><td>17217</td><td>7903</td><td>47</td><td>173</td><td>607192</td><td>160</td><td>5</td><td>139982</td><td>177562</td><td>177562</td></tr><tr><th>top</th><td>Data Analyst</td><td>Data Engineer</td><td>Anywhere</td><td>via LinkedIn</td><td>Full-time</td><td>India</td><td>2023-08-24 11:35:33</td><td>United States</td><td>year</td><td>Emprego</td><td>['excel']</td><td>{'analyst_tools': ['excel']}</td></tr><tr><th>freq</th><td>196075</td><td>53908</td><td>69552</td><td>186679</td><td>701727</td><td>51088</td><td>10</td><td>206292</td><td>22004</td><td>6664</td><td>13238</td><td>13238</td></tr></tbody></table>

```python
df_Luke.describe(include='all')
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>count</th><td>785741</td><td>785740</td><td>784696</td><td>785733</td><td>773074</td><td>785741</td><td>785741</td><td>785741</td><td>785741</td><td>785741</td><td>785692</td><td>33067</td><td>22003.000000</td><td>10662.000000</td><td>785723</td><td>668704</td><td>668704</td></tr><tr><th>unique</th><td>10</td><td>234673</td><td>17217</td><td>7903</td><td>47</td><td>2</td><td>173</td><td>607192</td><td>2</td><td>2</td><td>160</td><td>5</td><td>NaN</td><td>NaN</td><td>139982</td><td>177562</td><td>177562</td></tr><tr><th>top</th><td>Data Analyst</td><td>Data Engineer</td><td>Anywhere</td><td>via LinkedIn</td><td>Full-time</td><td>False</td><td>India</td><td>2023-08-24 11:35:33</td><td>False</td><td>False</td><td>United States</td><td>year</td><td>NaN</td><td>NaN</td><td>Emprego</td><td>['excel']</td><td>{'analyst_tools': ['excel']}</td></tr><tr><th>freq</th><td>196075</td><td>53908</td><td>69552</td><td>186679</td><td>701727</td><td>716189</td><td>51088</td><td>10</td><td>544965</td><td>699244</td><td>206292</td><td>22004</td><td>NaN</td><td>NaN</td><td>6664</td><td>13238</td><td>13238</td></tr><tr><th>mean</th><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>123286.274072</td><td>47.016598</td><td>NaN</td><td>NaN</td><td>NaN</td></tr><tr><th>std</th><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>48312.449482</td><td>21.890738</td><td>NaN</td><td>NaN</td><td>NaN</td></tr><tr><th>min</th><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>15000.000000</td><td>8.000000</td><td>NaN</td><td>NaN</td><td>NaN</td></tr><tr><th>25%</th><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>90000.000000</td><td>27.500000</td><td>NaN</td><td>NaN</td><td>NaN</td></tr><tr><th>50%</th><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>115000.000000</td><td>45.980000</td><td>NaN</td><td>NaN</td><td>NaN</td></tr><tr><th>75%</th><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>150000.000000</td><td>61.159996</td><td>NaN</td><td>NaN</td><td>NaN</td></tr><tr><th>max</th><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>960000.000000</td><td>391.000000</td><td>NaN</td><td>NaN</td><td>NaN</td></tr></tbody></table>

## 9. Selection

#### 9.1 Selection By Column  -> return a series

```python
df_Luke
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>0</th><td>Senior Data Engineer</td><td>Senior Clinical Data Engineer / Principal Clin...</td><td>Watertown, CT</td><td>via Work Nearby</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-06-16 13:44:15</td><td>False</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>NaN</td><td>Boehringer Ingelheim</td><td>None</td><td>None</td></tr><tr><th>1</th><td>Data Analyst</td><td>Data Analyst</td><td>Guadalajara, Jalisco, Mexico</td><td>via BeBee México</td><td>Full-time</td><td>False</td><td>Mexico</td><td>2023-01-14 13:18:07</td><td>False</td><td>False</td><td>Mexico</td><td>None</td><td>NaN</td><td>NaN</td><td>Hewlett Packard Enterprise</td><td>['r', 'python', 'sql', 'nosql', 'power bi', 't...</td><td>{'analyst_tools': ['power bi', 'tableau'], 'pr...</td></tr><tr><th>2</th><td>Data Engineer</td><td>Data Engineer/Scientist/Analyst, Mid or Senior...</td><td>Berlin, Germany</td><td>via LinkedIn</td><td>Full-time</td><td>False</td><td>Germany</td><td>2023-10-10 13:14:55</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>NaN</td><td>ALPHA Augmented Services</td><td>['python', 'sql', 'c#', 'azure', 'airflow', 'd...</td><td>{'analyst_tools': ['dax'], 'cloud': ['azure'],...</td></tr><tr><th>3</th><td>Data Engineer</td><td>LEAD ENGINEER - PRINCIPAL ANALYST - PRINCIPAL ...</td><td>San Antonio, TX</td><td>via Diversity.com</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-07-04 13:01:41</td><td>True</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>NaN</td><td>Southwest Research Institute</td><td>['python', 'c++', 'java', 'matlab', 'aws', 'te...</td><td>{'cloud': ['aws'], 'libraries': ['tensorflow',...</td></tr><tr><th>4</th><td>Data Engineer</td><td>Data Engineer- Sr Jobs</td><td>Washington, DC</td><td>via Clearance Jobs</td><td>Full-time</td><td>False</td><td>Sudan</td><td>2023-08-07 14:29:36</td><td>False</td><td>False</td><td>Sudan</td><td>None</td><td>NaN</td><td>NaN</td><td>Kristina Daniel</td><td>['bash', 'python', 'oracle', 'aws', 'ansible',...</td><td>{'cloud': ['oracle', 'aws'], 'other': ['ansibl...</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>785736</th><td>Software Engineer</td><td>DevOps Engineer</td><td>Singapura</td><td>melalui Trabajo.org</td><td>Pekerjaan tetap</td><td>False</td><td>Singapore</td><td>2023-03-13 06:16:16</td><td>False</td><td>False</td><td>Singapore</td><td>None</td><td>NaN</td><td>NaN</td><td>CAREERSTAR INTERNATIONAL PTE. LTD.</td><td>['bash', 'python', 'perl', 'linux', 'unix', 'k...</td><td>{'os': ['linux', 'unix'], 'other': ['kubernete...</td></tr><tr><th>785737</th><td>Data Analyst</td><td>CRM Data Analyst</td><td>Bad Rodach, Jerman</td><td>melalui BeBee Deutschland</td><td>Pekerjaan tetap</td><td>False</td><td>Germany</td><td>2023-03-12 06:18:18</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>NaN</td><td>HABA FAMILYGROUP</td><td>['sas', 'sas', 'sql', 'excel']</td><td>{'analyst_tools': ['sas', 'excel'], 'programmi...</td></tr><tr><th>785738</th><td>Business Analyst</td><td>Commercial Analyst - Start Now</td><td>Malaysia</td><td>melalui Ricebowl</td><td>Pekerjaan tetap</td><td>False</td><td>Malaysia</td><td>2023-03-12 06:32:36</td><td>False</td><td>False</td><td>Malaysia</td><td>None</td><td>NaN</td><td>NaN</td><td>Lendlease Corporation</td><td>['powerpoint', 'excel']</td><td>{'analyst_tools': ['powerpoint', 'excel']}</td></tr><tr><th>785739</th><td>Data Engineer</td><td>Principal Associate, Data Engineer (Remote-Eli...</td><td>Newark, New Jersey, Amerika Serikat</td><td>melalui Recruit.net</td><td>Pekerjaan tetap</td><td>False</td><td>Sudan</td><td>2023-03-12 06:32:15</td><td>False</td><td>False</td><td>Sudan</td><td>None</td><td>NaN</td><td>NaN</td><td>Capital One</td><td>['python', 'go', 'nosql', 'sql', 'mongo', 'she...</td><td>{'cloud': ['aws', 'snowflake', 'azure', 'redsh...</td></tr><tr><th>785740</th><td>Software Engineer</td><td>AWS System Analyst</td><td>India</td><td>melalui Trigyn</td><td>Pekerjaan tetap</td><td>False</td><td>India</td><td>2023-03-13 06:16:31</td><td>False</td><td>False</td><td>India</td><td>None</td><td>NaN</td><td>NaN</td><td>Trigyn</td><td>['aws', 'flow']</td><td>{'cloud': ['aws'], 'other': ['flow']}</td></tr></tbody></table>
<p>785741 rows × 17 columns</p>

```python
df_Luke.job_title_short
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th></tr></thead><tbody><tr><th>0</th><td>Senior Data Engineer</td></tr><tr><th>1</th><td>Data Analyst</td></tr><tr><th>2</th><td>Data Engineer</td></tr><tr><th>3</th><td>Data Engineer</td></tr><tr><th>4</th><td>Data Engineer</td></tr><tr><th>...</th><td>...</td></tr><tr><th>785736</th><td>Software Engineer</td></tr><tr><th>785737</th><td>Data Analyst</td></tr><tr><th>785738</th><td>Business Analyst</td></tr><tr><th>785739</th><td>Data Engineer</td></tr><tr><th>785740</th><td>Software Engineer</td></tr></tbody></table>
<p>785741 rows × 1 columns</p>

```python
df_Luke['job_title_short']
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th></tr></thead><tbody><tr><th>0</th><td>Senior Data Engineer</td></tr><tr><th>1</th><td>Data Analyst</td></tr><tr><th>2</th><td>Data Engineer</td></tr><tr><th>3</th><td>Data Engineer</td></tr><tr><th>4</th><td>Data Engineer</td></tr><tr><th>...</th><td>...</td></tr><tr><th>785736</th><td>Software Engineer</td></tr><tr><th>785737</th><td>Data Analyst</td></tr><tr><th>785738</th><td>Business Analyst</td></tr><tr><th>785739</th><td>Data Engineer</td></tr><tr><th>785740</th><td>Software Engineer</td></tr></tbody></table>
<p>785741 rows × 1 columns</p>

```python
df_Luke[['job_title_short', 'job_skills']]
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_skills</th></tr></thead><tbody><tr><th>0</th><td>Senior Data Engineer</td><td>None</td></tr><tr><th>1</th><td>Data Analyst</td><td>['r', 'python', 'sql', 'nosql', 'power bi', 't...</td></tr><tr><th>2</th><td>Data Engineer</td><td>['python', 'sql', 'c#', 'azure', 'airflow', 'd...</td></tr><tr><th>3</th><td>Data Engineer</td><td>['python', 'c++', 'java', 'matlab', 'aws', 'te...</td></tr><tr><th>4</th><td>Data Engineer</td><td>['bash', 'python', 'oracle', 'aws', 'ansible',...</td></tr><tr><th>...</th><td>...</td><td>...</td></tr><tr><th>785736</th><td>Software Engineer</td><td>['bash', 'python', 'perl', 'linux', 'unix', 'k...</td></tr><tr><th>785737</th><td>Data Analyst</td><td>['sas', 'sas', 'sql', 'excel']</td></tr><tr><th>785738</th><td>Business Analyst</td><td>['powerpoint', 'excel']</td></tr><tr><th>785739</th><td>Data Engineer</td><td>['python', 'go', 'nosql', 'sql', 'mongo', 'she...</td></tr><tr><th>785740</th><td>Software Engineer</td><td>['aws', 'flow']</td></tr></tbody></table>
<p>785741 rows × 2 columns</p>

```python
df_Luke[['job_title_short', 'job_skills']].head()
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_skills</th></tr></thead><tbody><tr><th>0</th><td>Senior Data Engineer</td><td>None</td></tr><tr><th>1</th><td>Data Analyst</td><td>['r', 'python', 'sql', 'nosql', 'power bi', 't...</td></tr><tr><th>2</th><td>Data Engineer</td><td>['python', 'sql', 'c#', 'azure', 'airflow', 'd...</td></tr><tr><th>3</th><td>Data Engineer</td><td>['python', 'c++', 'java', 'matlab', 'aws', 'te...</td></tr><tr><th>4</th><td>Data Engineer</td><td>['bash', 'python', 'oracle', 'aws', 'ansible',...</td></tr></tbody></table>

```python
df_Luke[['job_title_short', 'job_skills']].tail()
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_skills</th></tr></thead><tbody><tr><th>785736</th><td>Software Engineer</td><td>['bash', 'python', 'perl', 'linux', 'unix', 'k...</td></tr><tr><th>785737</th><td>Data Analyst</td><td>['sas', 'sas', 'sql', 'excel']</td></tr><tr><th>785738</th><td>Business Analyst</td><td>['powerpoint', 'excel']</td></tr><tr><th>785739</th><td>Data Engineer</td><td>['python', 'go', 'nosql', 'sql', 'mongo', 'she...</td></tr><tr><th>785740</th><td>Software Engineer</td><td>['aws', 'flow']</td></tr></tbody></table>

```python
df_Luke[['job_title_short', 'job_skills']].sample(2)
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_skills</th></tr></thead><tbody><tr><th>10896</th><td>Data Engineer</td><td>['python', 'go', 'azure', 'spark', 'gdpr', 'ka...</td></tr><tr><th>374949</th><td>Data Engineer</td><td>['sql', 'snowflake', 'aws', 'airflow']</td></tr></tbody></table>

#### 9.2 Selection by row/Multiple rows

- `loc[]` selects data using row and column labels.
- `iloc[]` selects data using integer positions.

Remember: `loc` is label-based, while `iloc` is position-based.

- loc: label-based selection

- iloc: position-based selection

```python
df_Luke.loc[0, ['job_title', 'job_location']]
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>job_title</th><td>Senior Clinical Data Engineer / Principal Clin...</td></tr><tr><th>job_location</th><td>Watertown, CT</td></tr></tbody></table>

```python
df_Luke.loc[0:9, ['job_title_short', 'job_skills']]
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_skills</th></tr></thead><tbody><tr><th>0</th><td>Senior Data Engineer</td><td>None</td></tr><tr><th>1</th><td>Data Analyst</td><td>['r', 'python', 'sql', 'nosql', 'power bi', 't...</td></tr><tr><th>2</th><td>Data Engineer</td><td>['python', 'sql', 'c#', 'azure', 'airflow', 'd...</td></tr><tr><th>3</th><td>Data Engineer</td><td>['python', 'c++', 'java', 'matlab', 'aws', 'te...</td></tr><tr><th>4</th><td>Data Engineer</td><td>['bash', 'python', 'oracle', 'aws', 'ansible',...</td></tr><tr><th>5</th><td>Data Engineer</td><td>['python', 'sql', 'gcp']</td></tr><tr><th>6</th><td>Senior Data Engineer</td><td>['sql', 'python', 'java', 'sql server', 'gcp',...</td></tr><tr><th>7</th><td>Data Engineer</td><td>['sql', 'nosql', 'gcp', 'azure', 'aws', 'bigqu...</td></tr><tr><th>8</th><td>Business Analyst</td><td>['excel', 'powerpoint', 'power bi']</td></tr><tr><th>9</th><td>Data Scientist</td><td>['sql', 'python', 'r', 'mongodb', 'mongodb', '...</td></tr></tbody></table>

```python
df_Luke.iloc[0]
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>job_title_short</th><td>Senior Data Engineer</td></tr><tr><th>job_title</th><td>Senior Clinical Data Engineer / Principal Clin...</td></tr><tr><th>job_location</th><td>Watertown, CT</td></tr><tr><th>job_via</th><td>via Work Nearby</td></tr><tr><th>job_schedule_type</th><td>Full-time</td></tr><tr><th>job_work_from_home</th><td>False</td></tr><tr><th>search_location</th><td>Texas, United States</td></tr><tr><th>job_posted_date</th><td>2023-06-16 13:44:15</td></tr><tr><th>job_no_degree_mention</th><td>False</td></tr><tr><th>job_health_insurance</th><td>False</td></tr><tr><th>job_country</th><td>United States</td></tr><tr><th>salary_rate</th><td>None</td></tr><tr><th>salary_year_avg</th><td>NaN</td></tr><tr><th>salary_hour_avg</th><td>NaN</td></tr><tr><th>company_name</th><td>Boehringer Ingelheim</td></tr><tr><th>job_skills</th><td>None</td></tr><tr><th>job_type_skills</th><td>None</td></tr></tbody></table>

```python
df_Luke.iloc[0:6, 0:3]
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th></tr></thead><tbody><tr><th>0</th><td>Senior Data Engineer</td><td>Senior Clinical Data Engineer / Principal Clin...</td><td>Watertown, CT</td></tr><tr><th>1</th><td>Data Analyst</td><td>Data Analyst</td><td>Guadalajara, Jalisco, Mexico</td></tr><tr><th>2</th><td>Data Engineer</td><td>Data Engineer/Scientist/Analyst, Mid or Senior...</td><td>Berlin, Germany</td></tr><tr><th>3</th><td>Data Engineer</td><td>LEAD ENGINEER - PRINCIPAL ANALYST - PRINCIPAL ...</td><td>San Antonio, TX</td></tr><tr><th>4</th><td>Data Engineer</td><td>Data Engineer- Sr Jobs</td><td>Washington, DC</td></tr><tr><th>5</th><td>Data Engineer</td><td>GCP Data Engineer</td><td>Anywhere</td></tr></tbody></table>

## 10. Filtering

Filtering  -> keeping the rows that match the condition

```python
df
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr><tr><th>1</th><td>1002</td><td>Mona</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-04</td><td>Cash</td></tr><tr><th>2</th><td>1003</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>3</th><td>1004</td><td>Sara</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>2.0</td><td>6200.0</td><td>2025-01-06</td><td>Wallet</td></tr><tr><th>4</th><td>1005</td><td>Youssef</td><td>Tanta</td><td>USB Cable</td><td>Accessories</td><td>3.0</td><td>120.0</td><td>2025-01-07</td><td>Cash</td></tr><tr><th>5</th><td>1006</td><td>Nour</td><td>Mansoura</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>18000.0</td><td>2025-01-08</td><td>Card</td></tr><tr><th>6</th><td>1007</td><td>Ali</td><td>Cairo</td><td>Headphones</td><td>Accessories</td><td>2.0</td><td>1500.0</td><td>2025-01-09</td><td>Wallet</td></tr><tr><th>7</th><td>1008</td><td>Salma</td><td>Giza</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>12000.0</td><td>2025-01-10</td><td>Card</td></tr><tr><th>8</th><td>1009</td><td>Hana</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>NaN</td><td>350.0</td><td>2025-01-11</td><td>Cash</td></tr><tr><th>9</th><td>1010</td><td>Karim</td><td>Tanta</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25500.0</td><td>2025-01-12</td><td>Card</td></tr><tr><th>10</th><td>1011</td><td>Laila</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>1.0</td><td>6100.0</td><td>2025-01-13</td><td>Cash</td></tr><tr><th>11</th><td>1012</td><td>Adam</td><td>Giza</td><td>USB Cable</td><td>Accessories</td><td>4.0</td><td>100.0</td><td>2025-01-14</td><td>Wallet</td></tr><tr><th>12</th><td>1013</td><td>Farah</td><td>NaN</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>17500.0</td><td>2025-01-15</td><td>Card</td></tr><tr><th>13</th><td>1014</td><td>Ziad</td><td>Mansoura</td><td>Keyboard</td><td>Accessories</td><td>2.0</td><td>850.0</td><td>2025-01-16</td><td>Cash</td></tr><tr><th>14</th><td>1015</td><td>Mariam</td><td>Cairo</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>11800.0</td><td>2025-01-17</td><td>Card</td></tr><tr><th>15</th><td>1016</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>16</th><td>1017</td><td>Rana</td><td>cairo</td><td>Headphones</td><td>accessories</td><td>1.0</td><td>1450.0</td><td>2025-01-18</td><td>Wallet</td></tr><tr><th>17</th><td>1018</td><td>Mostafa</td><td>Alexandria</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>NaN</td><td>2025-01-19</td><td>Card</td></tr><tr><th>18</th><td>1019</td><td>Nadia</td><td>Tanta</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-20</td><td>Cash</td></tr><tr><th>19</th><td>1020</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr></tbody></table>

</details>

```python
df[df['Payment_Method'] == "Cash"]
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>1</th><td>1002</td><td>Mona</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-04</td><td>Cash</td></tr><tr><th>4</th><td>1005</td><td>Youssef</td><td>Tanta</td><td>USB Cable</td><td>Accessories</td><td>3.0</td><td>120.0</td><td>2025-01-07</td><td>Cash</td></tr><tr><th>8</th><td>1009</td><td>Hana</td><td>Alexandria</td><td>Mouse</td><td>Accessories</td><td>NaN</td><td>350.0</td><td>2025-01-11</td><td>Cash</td></tr><tr><th>10</th><td>1011</td><td>Laila</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>1.0</td><td>6100.0</td><td>2025-01-13</td><td>Cash</td></tr><tr><th>13</th><td>1014</td><td>Ziad</td><td>Mansoura</td><td>Keyboard</td><td>Accessories</td><td>2.0</td><td>850.0</td><td>2025-01-16</td><td>Cash</td></tr><tr><th>18</th><td>1019</td><td>Nadia</td><td>Tanta</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-20</td><td>Cash</td></tr></tbody></table>

```python
df[df['City'] == "Cairo"]
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr><tr><th>3</th><td>1004</td><td>Sara</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>2.0</td><td>6200.0</td><td>2025-01-06</td><td>Wallet</td></tr><tr><th>6</th><td>1007</td><td>Ali</td><td>Cairo</td><td>Headphones</td><td>Accessories</td><td>2.0</td><td>1500.0</td><td>2025-01-09</td><td>Wallet</td></tr><tr><th>10</th><td>1011</td><td>Laila</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>1.0</td><td>6100.0</td><td>2025-01-13</td><td>Cash</td></tr><tr><th>14</th><td>1015</td><td>Mariam</td><td>Cairo</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>11800.0</td><td>2025-01-17</td><td>Card</td></tr><tr><th>19</th><td>1020</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr></tbody></table>

```python
df[df['Quantity'] >= 4]
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>11</th><td>1012</td><td>Adam</td><td>Giza</td><td>USB Cable</td><td>Accessories</td><td>4.0</td><td>100.0</td><td>2025-01-14</td><td>Wallet</td></tr></tbody></table>

```python
df[(df['City'] == "Cairo")  &  (df['Payment_Method'] == "Card")]
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr><tr><th>14</th><td>1015</td><td>Mariam</td><td>Cairo</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>11800.0</td><td>2025-01-17</td><td>Card</td></tr><tr><th>19</th><td>1020</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr></tbody></table>

```python
df[(df['City'] == "Cairo")  |  (df['Payment_Method'] == "Card")]
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>1001</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr><tr><th>2</th><td>1003</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>3</th><td>1004</td><td>Sara</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>2.0</td><td>6200.0</td><td>2025-01-06</td><td>Wallet</td></tr><tr><th>5</th><td>1006</td><td>Nour</td><td>Mansoura</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>18000.0</td><td>2025-01-08</td><td>Card</td></tr><tr><th>6</th><td>1007</td><td>Ali</td><td>Cairo</td><td>Headphones</td><td>Accessories</td><td>2.0</td><td>1500.0</td><td>2025-01-09</td><td>Wallet</td></tr><tr><th>7</th><td>1008</td><td>Salma</td><td>Giza</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>12000.0</td><td>2025-01-10</td><td>Card</td></tr><tr><th>9</th><td>1010</td><td>Karim</td><td>Tanta</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25500.0</td><td>2025-01-12</td><td>Card</td></tr><tr><th>10</th><td>1011</td><td>Laila</td><td>Cairo</td><td>Monitor</td><td>Electronics</td><td>1.0</td><td>6100.0</td><td>2025-01-13</td><td>Cash</td></tr><tr><th>12</th><td>1013</td><td>Farah</td><td>NaN</td><td>Phone</td><td>Electronics</td><td>1.0</td><td>17500.0</td><td>2025-01-15</td><td>Card</td></tr><tr><th>14</th><td>1015</td><td>Mariam</td><td>Cairo</td><td>Tablet</td><td>Electronics</td><td>1.0</td><td>11800.0</td><td>2025-01-17</td><td>Card</td></tr><tr><th>15</th><td>1016</td><td>Omar</td><td>Giza</td><td>Keyboard</td><td>Accessories</td><td>1.0</td><td>900.0</td><td>2025-01-05</td><td>Card</td></tr><tr><th>17</th><td>1018</td><td>Mostafa</td><td>Alexandria</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>NaN</td><td>2025-01-19</td><td>Card</td></tr><tr><th>19</th><td>1020</td><td>Ahmed</td><td>Cairo</td><td>Laptop</td><td>Electronics</td><td>1.0</td><td>25000.0</td><td>2025-01-03</td><td>Card</td></tr></tbody></table>

```python
df[df['Order_Date'] >= "2025-01-20"]
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Order_Date</th><th>Payment_Method</th></tr></thead><tbody><tr><th>18</th><td>1019</td><td>Nadia</td><td>Tanta</td><td>Mouse</td><td>Accessories</td><td>2.0</td><td>350.0</td><td>2025-01-20</td><td>Cash</td></tr></tbody></table>

## 11. Loading `Data.csv` & Initial Exploration

```python
import pandas as pd
import numpy as np

# df = pd.read_csv("Data.csv", parse_dates=["Order_Date"])
df = pd.read_csv("/Data.csv")
df
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.00</td><td>2025-01-04</td><td>Debit Card</td><td>Mobile App</td></tr><tr><th>1</th><td>ORD-1002</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Sneakers</td><td>Fashion</td><td>2.0</td><td>65.0</td><td>0.00</td><td>2025-01-06</td><td>Cash on Delivery</td><td>Marketplace</td></tr><tr><th>2</th><td>ORD-1003</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Vacuum Cleaner</td><td>Home &amp; Kitchen</td><td>5.0</td><td>130.0</td><td>0.10</td><td>2025-01-10</td><td>Debit Card</td><td>Mobile App</td></tr><tr><th>3</th><td>ORD-1004</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Blender</td><td>Home &amp; Kitchen</td><td>3.0</td><td>45.0</td><td>0.15</td><td>2025-01-10</td><td>Mobile Wallet</td><td>Website</td></tr><tr><th>4</th><td>ORD-1005</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Blender</td><td>Home &amp; Kitchen</td><td>2.0</td><td>45.0</td><td>0.00</td><td>2025-01-10</td><td>Debit Card</td><td>Website</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>175</th><td>ORD-1176</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Sneakers</td><td>Fashion</td><td>4.0</td><td>65.0</td><td>0.00</td><td>2025-12-23</td><td>Credit Card</td><td>Website</td></tr><tr><th>176</th><td>ORD-1177</td><td>CUST-010</td><td>Karim Salah</td><td>Alexandria</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.15</td><td>2025-12-23</td><td>NaN</td><td>Mobile App</td></tr><tr><th>177</th><td>ORD-1178</td><td>CUST-011</td><td>Mariam Ezz</td><td>Alexandria</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>3.0</td><td>110.0</td><td>0.00</td><td>2025-12-25</td><td>Debit Card</td><td>Website</td></tr><tr><th>178</th><td>ORD-1179</td><td>CUST-003</td><td>Omar Khaled</td><td>Aswan</td><td>T-Shirt</td><td>Fashion</td><td>1.0</td><td>18.0</td><td>0.05</td><td>2025-12-25</td><td>Credit Card</td><td>Marketplace</td></tr><tr><th>179</th><td>ORD-1180</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>T-Shirt</td><td>Fashion</td><td>5.0</td><td>18.0</td><td>0.00</td><td>2025-12-30</td><td>Debit Card</td><td>Website</td></tr></tbody></table>
<p>180 rows × 12 columns</p>

```python
df.info()
```

**Output:**

```text
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 180 entries, 0 to 179
Data columns (total 12 columns):
 #   Column          Non-Null Count  Dtype  
---  ------          --------------  -----  
 0   Order_ID        180 non-null    object 
 1   Customer_ID     180 non-null    object 
 2   Customer_Name   180 non-null    object 
 3   City            171 non-null    object 
 4   Product         180 non-null    object 
 5   Category        180 non-null    object 
 6   Quantity        171 non-null    float64
 7   Unit_Price      180 non-null    float64
 8   Discount        169 non-null    float64
 9   Order_Date      174 non-null    object 
 10  Payment_Method  172 non-null    object 
 11  Sales_Channel   180 non-null    object 
dtypes: float64(3), object(9)
memory usage: 17.0+ KB
```

```python
df.duplicated().sum()
```

**Output:**

```text
np.int64(0)
```

```python
df.isna().sum()
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>Order_ID</th><td>0</td></tr><tr><th>Customer_ID</th><td>0</td></tr><tr><th>Customer_Name</th><td>0</td></tr><tr><th>City</th><td>9</td></tr><tr><th>Product</th><td>0</td></tr><tr><th>Category</th><td>0</td></tr><tr><th>Quantity</th><td>9</td></tr><tr><th>Unit_Price</th><td>0</td></tr><tr><th>Discount</th><td>11</td></tr><tr><th>Order_Date</th><td>6</td></tr><tr><th>Payment_Method</th><td>8</td></tr><tr><th>Sales_Channel</th><td>0</td></tr></tbody></table>

```python
df.describe()
```

**Output:**

<table><thead><tr><th></th><th>Quantity</th><th>Unit_Price</th><th>Discount</th></tr></thead><tbody><tr><th>count</th><td>171.000000</td><td>180.000000</td><td>169.000000</td></tr><tr><th>mean</th><td>2.029240</td><td>74.672222</td><td>0.055917</td></tr><tr><th>std</th><td>1.200132</td><td>121.978377</td><td>0.067219</td></tr><tr><th>min</th><td>1.000000</td><td>12.000000</td><td>0.000000</td></tr><tr><th>25%</th><td>1.000000</td><td>18.000000</td><td>0.000000</td></tr><tr><th>50%</th><td>2.000000</td><td>42.500000</td><td>0.000000</td></tr><tr><th>75%</th><td>3.000000</td><td>75.000000</td><td>0.100000</td></tr><tr><th>max</th><td>5.000000</td><td>850.000000</td><td>0.200000</td></tr></tbody></table>

```python
df[df["Unit_Price"] == 850 ]
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th></tr></thead><tbody><tr><th>84</th><td>ORD-1085</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Laptop</td><td>Electronics</td><td>2.0</td><td>850.0</td><td>0.1</td><td>2025-07-14</td><td>Mobile Wallet</td><td>Website</td></tr><tr><th>112</th><td>ORD-1113</td><td>CUST-034</td><td>Ziad Farouk</td><td>Alexandria</td><td>Laptop</td><td>Electronics</td><td>2.0</td><td>850.0</td><td>0.0</td><td>2025-09-09</td><td>Cash on Delivery</td><td>Website</td></tr></tbody></table>

```python
df["Product"].value_counts()
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>count</th></tr><tr><th>Product</th><th></th></tr></thead><tbody><tr><th>T-Shirt</th><td>28</td></tr><tr><th>Headphones</th><td>19</td></tr><tr><th>Novel</th><td>18</td></tr><tr><th>Sneakers</th><td>14</td></tr><tr><th>Yoga Mat</th><td>14</td></tr><tr><th>Coffee Maker</th><td>11</td></tr><tr><th>Blender</th><td>8</td></tr><tr><th>Jeans</th><td>8</td></tr><tr><th>Cookbook</th><td>8</td></tr><tr><th>Football</th><td>8</td></tr><tr><th>Smartwatch</th><td>7</td></tr><tr><th>Air Fryer</th><td>6</td></tr><tr><th>Dumbbell Set</th><td>6</td></tr><tr><th>Textbook</th><td>6</td></tr><tr><th>Jacket</th><td>6</td></tr><tr><th>Tablet</th><td>5</td></tr><tr><th>Vacuum Cleaner</th><td>3</td></tr><tr><th>Smartphone</th><td>3</td></tr><tr><th>Laptop</th><td>2</td></tr></tbody></table>

</details>

```python
df["Category"].value_counts()
```

**Output:**

<table><thead><tr><th></th><th>count</th></tr><tr><th>Category</th><th></th></tr></thead><tbody><tr><th>Fashion</th><td>56</td></tr><tr><th>Electronics</th><td>36</td></tr><tr><th>Books</th><td>32</td></tr><tr><th>Home &amp; Kitchen</th><td>28</td></tr><tr><th>Sports</th><td>28</td></tr></tbody></table>

## 12. Pandas Cleaning

#### 12.1 Date and Time — Handling Dates

Dates are often stored as text when data is imported. Before analyzing dates, convert the column to Pandas datetime format.

##### 12.1.1 Convert a Column to Datetime

```text
Excel ===> 26/11/2026 --- 11/26/2026
Pandas ====> 26-11-2026
```

```text
11/26/2026
26-11/2026
11-26-2026
```

pd.to_datetime(): Convert argument to datetime.

```python
# df["Order_Date"] = pd.to_datetime(df["Order_Date"], format="%m/%d/%y")
df["Order_Date"] = pd.to_datetime(df["Order_Date"])
```

```python
df.dtypes
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>Order_ID</th><td>object</td></tr><tr><th>Customer_ID</th><td>object</td></tr><tr><th>Customer_Name</th><td>object</td></tr><tr><th>City</th><td>object</td></tr><tr><th>Product</th><td>object</td></tr><tr><th>Category</th><td>object</td></tr><tr><th>Quantity</th><td>float64</td></tr><tr><th>Unit_Price</th><td>float64</td></tr><tr><th>Discount</th><td>float64</td></tr><tr><th>Order_Date</th><td>datetime64[ns]</td></tr><tr><th>Payment_Method</th><td>object</td></tr><tr><th>Sales_Channel</th><td>object</td></tr></tbody></table>

```python
# # Convert Order_Date to datetime
df["Order_Date"] = pd.to_datetime(df["Order_Date"], errors="coerce")
```

`pd.to_datetime()` converts values into Pandas datetime objects.

- `errors="raise"` (default): raises an error if a value cannot be converted.
- `errors="coerce"`: converts invalid or missing date values to `NaT` (Not a Time).

##### 12.1.2 Specify a Date Format

```python
# Example: convert dates that follow the YYYY-MM-DD format
date_example = pd.Series(["2025-01-15", "2025-06-20", "2025-12-05"])

pd.to_datetime(date_example, format="%Y-%m-%d")
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>0</th><td>2025-01-15</td></tr><tr><th>1</th><td>2025-06-20</td></tr><tr><th>2</th><td>2025-12-05</td></tr></tbody></table>

Common format codes:

| Code | Meaning | Example |
|---|---|---|
| `%Y` | Four-digit year | 2025 |
| `%m` | Month number | 03 |
| `%d` | Day of month | 09 |
| `%b` | Abbreviated month name | Jan |
| `%B` | Full month name | January |

##### 12.1.3 Extract Date Components with `.dt`

```python
df["Year"] = df["Order_Date"].dt.year
df
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th><th>Year</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.00</td><td>2025-01-04</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td></tr><tr><th>1</th><td>ORD-1002</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Sneakers</td><td>Fashion</td><td>2.0</td><td>65.0</td><td>0.00</td><td>2025-01-06</td><td>Cash on Delivery</td><td>Marketplace</td><td>2025.0</td></tr><tr><th>2</th><td>ORD-1003</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Vacuum Cleaner</td><td>Home &amp; Kitchen</td><td>5.0</td><td>130.0</td><td>0.10</td><td>2025-01-10</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td></tr><tr><th>3</th><td>ORD-1004</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Blender</td><td>Home &amp; Kitchen</td><td>3.0</td><td>45.0</td><td>0.15</td><td>2025-01-10</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td></tr><tr><th>4</th><td>ORD-1005</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Blender</td><td>Home &amp; Kitchen</td><td>2.0</td><td>45.0</td><td>0.00</td><td>2025-01-10</td><td>Debit Card</td><td>Website</td><td>2025.0</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>175</th><td>ORD-1176</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Sneakers</td><td>Fashion</td><td>4.0</td><td>65.0</td><td>0.00</td><td>2025-12-23</td><td>Credit Card</td><td>Website</td><td>2025.0</td></tr><tr><th>176</th><td>ORD-1177</td><td>CUST-010</td><td>Karim Salah</td><td>Alexandria</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.15</td><td>2025-12-23</td><td>NaN</td><td>Mobile App</td><td>2025.0</td></tr><tr><th>177</th><td>ORD-1178</td><td>CUST-011</td><td>Mariam Ezz</td><td>Alexandria</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>3.0</td><td>110.0</td><td>0.00</td><td>2025-12-25</td><td>Debit Card</td><td>Website</td><td>2025.0</td></tr><tr><th>178</th><td>ORD-1179</td><td>CUST-003</td><td>Omar Khaled</td><td>Aswan</td><td>T-Shirt</td><td>Fashion</td><td>1.0</td><td>18.0</td><td>0.05</td><td>2025-12-25</td><td>Credit Card</td><td>Marketplace</td><td>2025.0</td></tr><tr><th>179</th><td>ORD-1180</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>T-Shirt</td><td>Fashion</td><td>5.0</td><td>18.0</td><td>0.00</td><td>2025-12-30</td><td>Debit Card</td><td>Website</td><td>2025.0</td></tr></tbody></table>
<p>180 rows × 13 columns</p>

```python
df["Order_Year"] = df["Order_Date"].dt.year
df["Order_Month"] = df["Order_Date"].dt.month
df["Order_Day"] = df["Order_Date"].dt.day
df["Month_Name"] = df["Order_Date"].dt.month_name()
df["Day_Name"] = df["Order_Date"].dt.day_name()

df[["Order_Date", "Order_Year", "Order_Month", "Order_Day",
    "Month_Name", "Day_Name"]].head()
```

**Output:**

<table><thead><tr><th></th><th>Order_Date</th><th>Order_Year</th><th>Order_Month</th><th>Order_Day</th><th>Month_Name</th><th>Day_Name</th></tr></thead><tbody><tr><th>0</th><td>2025-01-04</td><td>2025.0</td><td>1.0</td><td>4.0</td><td>January</td><td>Saturday</td></tr><tr><th>1</th><td>2025-01-06</td><td>2025.0</td><td>1.0</td><td>6.0</td><td>January</td><td>Monday</td></tr><tr><th>2</th><td>2025-01-10</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>3</th><td>2025-01-10</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>4</th><td>2025-01-10</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr></tbody></table>

##### 12.1.4 Example on `df_Luke` — `to_datetime()` & `dt.date`

Notes

dt: accessor that provides a way to access specialized methods and properties we use to work with datatime data within a pandas series.

date: extract the date component from the datetime object in the series.

Use together dt.date on our series.

```python
# Convert 'job_posted_date' to datetime without specifying the exact format
df_Luke['job_posted_date'] = pd.to_datetime(df_Luke['job_posted_date'], errors='coerce')

df_Luke.info()
```

**Output:**

```text
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 785741 entries, 0 to 785740
Data columns (total 17 columns):
 #   Column                 Non-Null Count   Dtype         
---  ------                 --------------   -----         
 0   job_title_short        785741 non-null  object        
 1   job_title              785740 non-null  object        
 2   job_location           784696 non-null  object        
 3   job_via                785733 non-null  object        
 4   job_schedule_type      773074 non-null  object        
 5   job_work_from_home     785741 non-null  bool          
 6   search_location        785741 non-null  object        
 7   job_posted_date        785741 non-null  datetime64[ns]
 8   job_no_degree_mention  785741 non-null  bool          
 9   job_health_insurance   785741 non-null  bool          
 10  job_country            785692 non-null  object        
 11  salary_rate            33067 non-null   object        
 12  salary_year_avg        22003 non-null   float64       
 13  company_name           785723 non-null  object        
 14  job_skills             668704 non-null  object        
 15  job_type_skills        668704 non-null  object        
 16  Is Data Analyst        785741 non-null  bool          
dtypes: bool(4), datetime64[ns](1), float64(1), object(11)
memory usage: 80.9+ MB
```

Example

Now let's turn it from a datetime to a date using dt.date.

```python
df_Luke["job_posted_date"]= df_Luke["job_posted_date"].dt.date
df_Luke.head(5)
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>0</th><td>Senior Data Engineer</td><td>Senior Clinical Data Engineer / Principal Clin...</td><td>Watertown, CT</td><td>via Work Nearby</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-06-16</td><td>False</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>NaN</td><td>Boehringer Ingelheim</td><td>None</td><td>None</td></tr><tr><th>1</th><td>Data Analyst</td><td>Data Analyst</td><td>Guadalajara, Jalisco, Mexico</td><td>via BeBee México</td><td>Full-time</td><td>False</td><td>Mexico</td><td>2023-01-14</td><td>False</td><td>False</td><td>Mexico</td><td>None</td><td>NaN</td><td>NaN</td><td>Hewlett Packard Enterprise</td><td>['r', 'python', 'sql', 'nosql', 'power bi', 't...</td><td>{'analyst_tools': ['power bi', 'tableau'], 'pr...</td></tr><tr><th>2</th><td>Data Engineer</td><td>Data Engineer/Scientist/Analyst, Mid or Senior...</td><td>Berlin, Germany</td><td>via LinkedIn</td><td>Full-time</td><td>False</td><td>Germany</td><td>2023-10-10</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>NaN</td><td>ALPHA Augmented Services</td><td>['python', 'sql', 'c#', 'azure', 'airflow', 'd...</td><td>{'analyst_tools': ['dax'], 'cloud': ['azure'],...</td></tr><tr><th>3</th><td>Data Engineer</td><td>LEAD ENGINEER - PRINCIPAL ANALYST - PRINCIPAL ...</td><td>San Antonio, TX</td><td>via Diversity.com</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-07-04</td><td>True</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>NaN</td><td>Southwest Research Institute</td><td>['python', 'c++', 'java', 'matlab', 'aws', 'te...</td><td>{'cloud': ['aws'], 'libraries': ['tensorflow',...</td></tr><tr><th>4</th><td>Data Engineer</td><td>Data Engineer- Sr Jobs</td><td>Washington, DC</td><td>via Clearance Jobs</td><td>Full-time</td><td>False</td><td>Sudan</td><td>2023-08-07</td><td>False</td><td>False</td><td>Sudan</td><td>None</td><td>NaN</td><td>NaN</td><td>Kristina Daniel</td><td>['bash', 'python', 'oracle', 'aws', 'ansible',...</td><td>{'cloud': ['oracle', 'aws'], 'other': ['ansibl...</td></tr></tbody></table>

##### 12.1.5 Filter and Sort by Date

```python
# Orders placed during the first quarter of 2025

df_First_Q = df[ (df["Order_Date"] >= "2025-01-01" ) & (df["Order_Date"] <= "2025-03-31") ]
df_First_Q
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th><th>Year</th><th>Order_Year</th><th>Order_Month</th><th>Order_Day</th><th>Month_Name</th><th>Day_Name</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.00</td><td>2025-01-04</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>4.0</td><td>January</td><td>Saturday</td></tr><tr><th>1</th><td>ORD-1002</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Sneakers</td><td>Fashion</td><td>2.0</td><td>65.0</td><td>0.00</td><td>2025-01-06</td><td>Cash on Delivery</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>6.0</td><td>January</td><td>Monday</td></tr><tr><th>2</th><td>ORD-1003</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Vacuum Cleaner</td><td>Home &amp; Kitchen</td><td>5.0</td><td>130.0</td><td>0.10</td><td>2025-01-10</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>3</th><td>ORD-1004</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Blender</td><td>Home &amp; Kitchen</td><td>3.0</td><td>45.0</td><td>0.15</td><td>2025-01-10</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>4</th><td>ORD-1005</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Blender</td><td>Home &amp; Kitchen</td><td>2.0</td><td>45.0</td><td>0.00</td><td>2025-01-10</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>5</th><td>ORD-1006</td><td>CUST-027</td><td>Nada Kamal</td><td>Alexandria</td><td>Blender</td><td>Home &amp; Kitchen</td><td>1.0</td><td>45.0</td><td>0.00</td><td>2025-01-14</td><td>Cash on Delivery</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>14.0</td><td>January</td><td>Tuesday</td></tr><tr><th>6</th><td>ORD-1007</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Jacket</td><td>Fashion</td><td>4.0</td><td>90.0</td><td>0.05</td><td>2025-01-16</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>16.0</td><td>January</td><td>Thursday</td></tr><tr><th>7</th><td>ORD-1008</td><td>CUST-039</td><td>Rawan Taha</td><td>Cairo</td><td>Textbook</td><td>Books</td><td>2.0</td><td>35.0</td><td>0.10</td><td>2025-01-18</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>18.0</td><td>January</td><td>Saturday</td></tr><tr><th>8</th><td>ORD-1009</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Coffee Maker</td><td>Home &amp; Kitchen</td><td>1.0</td><td>70.0</td><td>0.00</td><td>2025-01-20</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>20.0</td><td>January</td><td>Monday</td></tr><tr><th>9</th><td>ORD-1010</td><td>CUST-012</td><td>Tamer Wael</td><td>Luxor</td><td>Yoga Mat</td><td>Sports</td><td>1.0</td><td>20.0</td><td>0.00</td><td>2025-01-25</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>25.0</td><td>January</td><td>Saturday</td></tr><tr><th>10</th><td>ORD-1011</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Football</td><td>Sports</td><td>1.0</td><td>25.0</td><td>0.05</td><td>2025-02-05</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>5.0</td><td>February</td><td>Wednesday</td></tr><tr><th>11</th><td>ORD-1012</td><td>CUST-037</td><td>Lina Abdallah</td><td>Cairo</td><td>Jeans</td><td>Fashion</td><td>1.0</td><td>40.0</td><td>NaN</td><td>2025-02-05</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>5.0</td><td>February</td><td>Wednesday</td></tr><tr><th>12</th><td>ORD-1013</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Blender</td><td>Home &amp; Kitchen</td><td>1.0</td><td>45.0</td><td>0.10</td><td>2025-02-07</td><td>Cash on Delivery</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>7.0</td><td>February</td><td>Friday</td></tr><tr><th>13</th><td>ORD-1014</td><td>CUST-001</td><td>Ahmed Hassan</td><td>Tanta</td><td>Jeans</td><td>Fashion</td><td>2.0</td><td>40.0</td><td>0.05</td><td>2025-02-08</td><td>Cash on Delivery</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>8.0</td><td>February</td><td>Saturday</td></tr><tr><th>14</th><td>ORD-1015</td><td>CUST-024</td><td>Amr Lotfy</td><td>Luxor</td><td>Dumbbell Set</td><td>Sports</td><td>2.0</td><td>55.0</td><td>0.00</td><td>2025-02-10</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>10.0</td><td>February</td><td>Monday</td></tr><tr><th>15</th><td>ORD-1016</td><td>CUST-023</td><td>Farida Magdy</td><td>Port Said</td><td>T-Shirt</td><td>Fashion</td><td>1.0</td><td>18.0</td><td>0.15</td><td>2025-02-11</td><td>Credit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>11.0</td><td>February</td><td>Tuesday</td></tr><tr><th>16</th><td>ORD-1017</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Novel</td><td>Books</td><td>2.0</td><td>12.0</td><td>0.10</td><td>2025-02-14</td><td>Credit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>14.0</td><td>February</td><td>Friday</td></tr><tr><th>17</th><td>ORD-1018</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Jeans</td><td>Fashion</td><td>5.0</td><td>40.0</td><td>0.10</td><td>2025-02-15</td><td>Cash on Delivery</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>15.0</td><td>February</td><td>Saturday</td></tr><tr><th>18</th><td>ORD-1019</td><td>CUST-034</td><td>Ziad Farouk</td><td>Alexandria</td><td>T-Shirt</td><td>Fashion</td><td>3.0</td><td>18.0</td><td>0.00</td><td>2025-02-16</td><td>Mobile Wallet</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>16.0</td><td>February</td><td>Sunday</td></tr><tr><th>19</th><td>ORD-1020</td><td>CUST-005</td><td>Youssef Adel</td><td>Cairo</td><td>Coffee Maker</td><td>Home &amp; Kitchen</td><td>2.0</td><td>70.0</td><td>0.00</td><td>2025-02-18</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>18.0</td><td>February</td><td>Tuesday</td></tr><tr><th>20</th><td>ORD-1021</td><td>CUST-029</td><td>Reem Hamdy</td><td>NaN</td><td>Cookbook</td><td>Books</td><td>NaN</td><td>22.0</td><td>0.05</td><td>2025-02-20</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>20.0</td><td>February</td><td>Thursday</td></tr><tr><th>21</th><td>ORD-1022</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>4.0</td><td>110.0</td><td>0.00</td><td>2025-02-21</td><td>Credit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>21.0</td><td>February</td><td>Friday</td></tr><tr><th>22</th><td>ORD-1023</td><td>CUST-030</td><td>Walid Anwar</td><td>Mansoura</td><td>Textbook</td><td>Books</td><td>1.0</td><td>35.0</td><td>0.20</td><td>2025-02-22</td><td>NaN</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>22.0</td><td>February</td><td>Saturday</td></tr><tr><th>23</th><td>ORD-1024</td><td>CUST-017</td><td>Heba Mansour</td><td>Giza</td><td>Dumbbell Set</td><td>Sports</td><td>1.0</td><td>55.0</td><td>0.00</td><td>2025-02-22</td><td>Credit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>22.0</td><td>February</td><td>Saturday</td></tr><tr><th>24</th><td>ORD-1025</td><td>CUST-001</td><td>Ahmed Hassan</td><td>Tanta</td><td>Headphones</td><td>Electronics</td><td>4.0</td><td>75.0</td><td>0.05</td><td>2025-02-25</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>25.0</td><td>February</td><td>Tuesday</td></tr><tr><th>25</th><td>ORD-1026</td><td>CUST-039</td><td>Rawan Taha</td><td>Cairo</td><td>T-Shirt</td><td>Fashion</td><td>2.0</td><td>18.0</td><td>0.15</td><td>2025-02-26</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>26.0</td><td>February</td><td>Wednesday</td></tr><tr><th>26</th><td>ORD-1027</td><td>CUST-007</td><td>Hany Mostafa</td><td>Tanta</td><td>Smartwatch</td><td>Electronics</td><td>3.0</td><td>150.0</td><td>0.00</td><td>2025-03-01</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>1.0</td><td>March</td><td>Saturday</td></tr><tr><th>27</th><td>ORD-1028</td><td>CUST-024</td><td>Amr Lotfy</td><td>Luxor</td><td>Cookbook</td><td>Books</td><td>2.0</td><td>22.0</td><td>0.00</td><td>2025-03-01</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>1.0</td><td>March</td><td>Saturday</td></tr><tr><th>28</th><td>ORD-1029</td><td>CUST-008</td><td>Nour Tarek</td><td>Tanta</td><td>Smartwatch</td><td>Electronics</td><td>2.0</td><td>150.0</td><td>0.05</td><td>2025-03-01</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>1.0</td><td>March</td><td>Saturday</td></tr><tr><th>29</th><td>ORD-1030</td><td>CUST-038</td><td>Adel Sobhy</td><td>Alexandria</td><td>Yoga Mat</td><td>Sports</td><td>1.0</td><td>20.0</td><td>0.05</td><td>2025-03-03</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>3.0</td><td>March</td><td>Monday</td></tr><tr><th>30</th><td>ORD-1031</td><td>CUST-030</td><td>Walid Anwar</td><td>Mansoura</td><td>Headphones</td><td>Electronics</td><td>1.0</td><td>75.0</td><td>NaN</td><td>2025-03-03</td><td>Mobile Wallet</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>3.0</td><td>March</td><td>Monday</td></tr><tr><th>31</th><td>ORD-1032</td><td>CUST-033</td><td>Menna Wahba</td><td>Alexandria</td><td>Yoga Mat</td><td>Sports</td><td>1.0</td><td>20.0</td><td>0.05</td><td>2025-03-06</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>6.0</td><td>March</td><td>Thursday</td></tr><tr><th>32</th><td>ORD-1033</td><td>CUST-018</td><td>Ali Zaki</td><td>Cairo</td><td>Novel</td><td>Books</td><td>1.0</td><td>12.0</td><td>0.15</td><td>2025-03-07</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>7.0</td><td>March</td><td>Friday</td></tr><tr><th>33</th><td>ORD-1034</td><td>CUST-019</td><td>Noha Sherif</td><td>Tanta</td><td>T-Shirt</td><td>Fashion</td><td>4.0</td><td>18.0</td><td>0.00</td><td>2025-03-10</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>10.0</td><td>March</td><td>Monday</td></tr><tr><th>34</th><td>ORD-1035</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Novel</td><td>Books</td><td>NaN</td><td>12.0</td><td>0.00</td><td>2025-03-12</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>12.0</td><td>March</td><td>Wednesday</td></tr><tr><th>35</th><td>ORD-1036</td><td>CUST-032</td><td>Sherif Ramadan</td><td>Port Said</td><td>Novel</td><td>Books</td><td>2.0</td><td>12.0</td><td>0.00</td><td>2025-03-13</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>13.0</td><td>March</td><td>Thursday</td></tr><tr><th>36</th><td>ORD-1037</td><td>CUST-034</td><td>Ziad Farouk</td><td>Alexandria</td><td>Yoga Mat</td><td>Sports</td><td>3.0</td><td>20.0</td><td>0.00</td><td>2025-03-14</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>14.0</td><td>March</td><td>Friday</td></tr><tr><th>37</th><td>ORD-1038</td><td>CUST-001</td><td>Ahmed Hassan</td><td>Tanta</td><td>Coffee Maker</td><td>Home &amp; Kitchen</td><td>3.0</td><td>70.0</td><td>0.00</td><td>2025-03-17</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>17.0</td><td>March</td><td>Monday</td></tr><tr><th>39</th><td>ORD-1040</td><td>CUST-005</td><td>Youssef Adel</td><td>Cairo</td><td>Smartwatch</td><td>Electronics</td><td>2.0</td><td>150.0</td><td>0.05</td><td>2025-03-25</td><td>Debit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>25.0</td><td>March</td><td>Tuesday</td></tr><tr><th>40</th><td>ORD-1041</td><td>CUST-012</td><td>Tamer Wael</td><td>Luxor</td><td>T-Shirt</td><td>Fashion</td><td>5.0</td><td>18.0</td><td>0.00</td><td>2025-03-27</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>27.0</td><td>March</td><td>Thursday</td></tr><tr><th>41</th><td>ORD-1042</td><td>CUST-034</td><td>Ziad Farouk</td><td>Alexandria</td><td>Headphones</td><td>Electronics</td><td>2.0</td><td>75.0</td><td>0.15</td><td>2025-03-27</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>27.0</td><td>March</td><td>Thursday</td></tr><tr><th>42</th><td>ORD-1043</td><td>CUST-011</td><td>Mariam Ezz</td><td>Alexandria</td><td>T-Shirt</td><td>Fashion</td><td>3.0</td><td>18.0</td><td>0.00</td><td>2025-03-28</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>28.0</td><td>March</td><td>Friday</td></tr></tbody></table>

</details>

```python
# Orders placed during the first quarter of 2025
q1_orders = df[ (df["Order_Date"] >= "2025-01-01") & (df["Order_Date"] < "2025-04-01") ]

q1_orders
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th><th>Year</th><th>Order_Year</th><th>Order_Month</th><th>Order_Day</th><th>Month_Name</th><th>Day_Name</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.00</td><td>2025-01-04</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>4.0</td><td>January</td><td>Saturday</td></tr><tr><th>1</th><td>ORD-1002</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Sneakers</td><td>Fashion</td><td>2.0</td><td>65.0</td><td>0.00</td><td>2025-01-06</td><td>Cash on Delivery</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>6.0</td><td>January</td><td>Monday</td></tr><tr><th>2</th><td>ORD-1003</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Vacuum Cleaner</td><td>Home &amp; Kitchen</td><td>5.0</td><td>130.0</td><td>0.10</td><td>2025-01-10</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>3</th><td>ORD-1004</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Blender</td><td>Home &amp; Kitchen</td><td>3.0</td><td>45.0</td><td>0.15</td><td>2025-01-10</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>4</th><td>ORD-1005</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Blender</td><td>Home &amp; Kitchen</td><td>2.0</td><td>45.0</td><td>0.00</td><td>2025-01-10</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>5</th><td>ORD-1006</td><td>CUST-027</td><td>Nada Kamal</td><td>Alexandria</td><td>Blender</td><td>Home &amp; Kitchen</td><td>1.0</td><td>45.0</td><td>0.00</td><td>2025-01-14</td><td>Cash on Delivery</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>14.0</td><td>January</td><td>Tuesday</td></tr><tr><th>6</th><td>ORD-1007</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Jacket</td><td>Fashion</td><td>4.0</td><td>90.0</td><td>0.05</td><td>2025-01-16</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>16.0</td><td>January</td><td>Thursday</td></tr><tr><th>7</th><td>ORD-1008</td><td>CUST-039</td><td>Rawan Taha</td><td>Cairo</td><td>Textbook</td><td>Books</td><td>2.0</td><td>35.0</td><td>0.10</td><td>2025-01-18</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>18.0</td><td>January</td><td>Saturday</td></tr><tr><th>8</th><td>ORD-1009</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Coffee Maker</td><td>Home &amp; Kitchen</td><td>1.0</td><td>70.0</td><td>0.00</td><td>2025-01-20</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>20.0</td><td>January</td><td>Monday</td></tr><tr><th>9</th><td>ORD-1010</td><td>CUST-012</td><td>Tamer Wael</td><td>Luxor</td><td>Yoga Mat</td><td>Sports</td><td>1.0</td><td>20.0</td><td>0.00</td><td>2025-01-25</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>25.0</td><td>January</td><td>Saturday</td></tr><tr><th>10</th><td>ORD-1011</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Football</td><td>Sports</td><td>1.0</td><td>25.0</td><td>0.05</td><td>2025-02-05</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>5.0</td><td>February</td><td>Wednesday</td></tr><tr><th>11</th><td>ORD-1012</td><td>CUST-037</td><td>Lina Abdallah</td><td>Cairo</td><td>Jeans</td><td>Fashion</td><td>1.0</td><td>40.0</td><td>NaN</td><td>2025-02-05</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>5.0</td><td>February</td><td>Wednesday</td></tr><tr><th>12</th><td>ORD-1013</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Blender</td><td>Home &amp; Kitchen</td><td>1.0</td><td>45.0</td><td>0.10</td><td>2025-02-07</td><td>Cash on Delivery</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>7.0</td><td>February</td><td>Friday</td></tr><tr><th>13</th><td>ORD-1014</td><td>CUST-001</td><td>Ahmed Hassan</td><td>Tanta</td><td>Jeans</td><td>Fashion</td><td>2.0</td><td>40.0</td><td>0.05</td><td>2025-02-08</td><td>Cash on Delivery</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>8.0</td><td>February</td><td>Saturday</td></tr><tr><th>14</th><td>ORD-1015</td><td>CUST-024</td><td>Amr Lotfy</td><td>Luxor</td><td>Dumbbell Set</td><td>Sports</td><td>2.0</td><td>55.0</td><td>0.00</td><td>2025-02-10</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>10.0</td><td>February</td><td>Monday</td></tr><tr><th>15</th><td>ORD-1016</td><td>CUST-023</td><td>Farida Magdy</td><td>Port Said</td><td>T-Shirt</td><td>Fashion</td><td>1.0</td><td>18.0</td><td>0.15</td><td>2025-02-11</td><td>Credit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>11.0</td><td>February</td><td>Tuesday</td></tr><tr><th>16</th><td>ORD-1017</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Novel</td><td>Books</td><td>2.0</td><td>12.0</td><td>0.10</td><td>2025-02-14</td><td>Credit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>14.0</td><td>February</td><td>Friday</td></tr><tr><th>17</th><td>ORD-1018</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Jeans</td><td>Fashion</td><td>5.0</td><td>40.0</td><td>0.10</td><td>2025-02-15</td><td>Cash on Delivery</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>15.0</td><td>February</td><td>Saturday</td></tr><tr><th>18</th><td>ORD-1019</td><td>CUST-034</td><td>Ziad Farouk</td><td>Alexandria</td><td>T-Shirt</td><td>Fashion</td><td>3.0</td><td>18.0</td><td>0.00</td><td>2025-02-16</td><td>Mobile Wallet</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>16.0</td><td>February</td><td>Sunday</td></tr><tr><th>19</th><td>ORD-1020</td><td>CUST-005</td><td>Youssef Adel</td><td>Cairo</td><td>Coffee Maker</td><td>Home &amp; Kitchen</td><td>2.0</td><td>70.0</td><td>0.00</td><td>2025-02-18</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>18.0</td><td>February</td><td>Tuesday</td></tr><tr><th>20</th><td>ORD-1021</td><td>CUST-029</td><td>Reem Hamdy</td><td>NaN</td><td>Cookbook</td><td>Books</td><td>NaN</td><td>22.0</td><td>0.05</td><td>2025-02-20</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>20.0</td><td>February</td><td>Thursday</td></tr><tr><th>21</th><td>ORD-1022</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>4.0</td><td>110.0</td><td>0.00</td><td>2025-02-21</td><td>Credit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>21.0</td><td>February</td><td>Friday</td></tr><tr><th>22</th><td>ORD-1023</td><td>CUST-030</td><td>Walid Anwar</td><td>Mansoura</td><td>Textbook</td><td>Books</td><td>1.0</td><td>35.0</td><td>0.20</td><td>2025-02-22</td><td>NaN</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>22.0</td><td>February</td><td>Saturday</td></tr><tr><th>23</th><td>ORD-1024</td><td>CUST-017</td><td>Heba Mansour</td><td>Giza</td><td>Dumbbell Set</td><td>Sports</td><td>1.0</td><td>55.0</td><td>0.00</td><td>2025-02-22</td><td>Credit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>22.0</td><td>February</td><td>Saturday</td></tr><tr><th>24</th><td>ORD-1025</td><td>CUST-001</td><td>Ahmed Hassan</td><td>Tanta</td><td>Headphones</td><td>Electronics</td><td>4.0</td><td>75.0</td><td>0.05</td><td>2025-02-25</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>25.0</td><td>February</td><td>Tuesday</td></tr><tr><th>25</th><td>ORD-1026</td><td>CUST-039</td><td>Rawan Taha</td><td>Cairo</td><td>T-Shirt</td><td>Fashion</td><td>2.0</td><td>18.0</td><td>0.15</td><td>2025-02-26</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>26.0</td><td>February</td><td>Wednesday</td></tr><tr><th>26</th><td>ORD-1027</td><td>CUST-007</td><td>Hany Mostafa</td><td>Tanta</td><td>Smartwatch</td><td>Electronics</td><td>3.0</td><td>150.0</td><td>0.00</td><td>2025-03-01</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>1.0</td><td>March</td><td>Saturday</td></tr><tr><th>27</th><td>ORD-1028</td><td>CUST-024</td><td>Amr Lotfy</td><td>Luxor</td><td>Cookbook</td><td>Books</td><td>2.0</td><td>22.0</td><td>0.00</td><td>2025-03-01</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>1.0</td><td>March</td><td>Saturday</td></tr><tr><th>28</th><td>ORD-1029</td><td>CUST-008</td><td>Nour Tarek</td><td>Tanta</td><td>Smartwatch</td><td>Electronics</td><td>2.0</td><td>150.0</td><td>0.05</td><td>2025-03-01</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>1.0</td><td>March</td><td>Saturday</td></tr><tr><th>29</th><td>ORD-1030</td><td>CUST-038</td><td>Adel Sobhy</td><td>Alexandria</td><td>Yoga Mat</td><td>Sports</td><td>1.0</td><td>20.0</td><td>0.05</td><td>2025-03-03</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>3.0</td><td>March</td><td>Monday</td></tr><tr><th>30</th><td>ORD-1031</td><td>CUST-030</td><td>Walid Anwar</td><td>Mansoura</td><td>Headphones</td><td>Electronics</td><td>1.0</td><td>75.0</td><td>NaN</td><td>2025-03-03</td><td>Mobile Wallet</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>3.0</td><td>March</td><td>Monday</td></tr><tr><th>31</th><td>ORD-1032</td><td>CUST-033</td><td>Menna Wahba</td><td>Alexandria</td><td>Yoga Mat</td><td>Sports</td><td>1.0</td><td>20.0</td><td>0.05</td><td>2025-03-06</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>6.0</td><td>March</td><td>Thursday</td></tr><tr><th>32</th><td>ORD-1033</td><td>CUST-018</td><td>Ali Zaki</td><td>Cairo</td><td>Novel</td><td>Books</td><td>1.0</td><td>12.0</td><td>0.15</td><td>2025-03-07</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>7.0</td><td>March</td><td>Friday</td></tr><tr><th>33</th><td>ORD-1034</td><td>CUST-019</td><td>Noha Sherif</td><td>Tanta</td><td>T-Shirt</td><td>Fashion</td><td>4.0</td><td>18.0</td><td>0.00</td><td>2025-03-10</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>10.0</td><td>March</td><td>Monday</td></tr><tr><th>34</th><td>ORD-1035</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Novel</td><td>Books</td><td>NaN</td><td>12.0</td><td>0.00</td><td>2025-03-12</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>12.0</td><td>March</td><td>Wednesday</td></tr><tr><th>35</th><td>ORD-1036</td><td>CUST-032</td><td>Sherif Ramadan</td><td>Port Said</td><td>Novel</td><td>Books</td><td>2.0</td><td>12.0</td><td>0.00</td><td>2025-03-13</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>13.0</td><td>March</td><td>Thursday</td></tr><tr><th>36</th><td>ORD-1037</td><td>CUST-034</td><td>Ziad Farouk</td><td>Alexandria</td><td>Yoga Mat</td><td>Sports</td><td>3.0</td><td>20.0</td><td>0.00</td><td>2025-03-14</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>14.0</td><td>March</td><td>Friday</td></tr><tr><th>37</th><td>ORD-1038</td><td>CUST-001</td><td>Ahmed Hassan</td><td>Tanta</td><td>Coffee Maker</td><td>Home &amp; Kitchen</td><td>3.0</td><td>70.0</td><td>0.00</td><td>2025-03-17</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>17.0</td><td>March</td><td>Monday</td></tr><tr><th>39</th><td>ORD-1040</td><td>CUST-005</td><td>Youssef Adel</td><td>Cairo</td><td>Smartwatch</td><td>Electronics</td><td>2.0</td><td>150.0</td><td>0.05</td><td>2025-03-25</td><td>Debit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>25.0</td><td>March</td><td>Tuesday</td></tr><tr><th>40</th><td>ORD-1041</td><td>CUST-012</td><td>Tamer Wael</td><td>Luxor</td><td>T-Shirt</td><td>Fashion</td><td>5.0</td><td>18.0</td><td>0.00</td><td>2025-03-27</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>27.0</td><td>March</td><td>Thursday</td></tr><tr><th>41</th><td>ORD-1042</td><td>CUST-034</td><td>Ziad Farouk</td><td>Alexandria</td><td>Headphones</td><td>Electronics</td><td>2.0</td><td>75.0</td><td>0.15</td><td>2025-03-27</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>27.0</td><td>March</td><td>Thursday</td></tr><tr><th>42</th><td>ORD-1043</td><td>CUST-011</td><td>Mariam Ezz</td><td>Alexandria</td><td>T-Shirt</td><td>Fashion</td><td>3.0</td><td>18.0</td><td>0.00</td><td>2025-03-28</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>28.0</td><td>March</td><td>Friday</td></tr></tbody></table>

</details>

```python
# Sort orders from the oldest to the newest
df.sort_values("Order_Date",ascending=False)
# df.set_index("Order_Date") #  Set index to spec. Column
df.reset_index() # Reset The index
```

**Output:**

<table><thead><tr><th></th><th>index</th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th><th>Year</th><th>Order_Year</th><th>Order_Month</th><th>Order_Day</th><th>Month_Name</th><th>Day_Name</th></tr></thead><tbody><tr><th>0</th><td>0</td><td>ORD-1001</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.00</td><td>2025-01-04</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>4.0</td><td>January</td><td>Saturday</td></tr><tr><th>1</th><td>1</td><td>ORD-1002</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Sneakers</td><td>Fashion</td><td>2.0</td><td>65.0</td><td>0.00</td><td>2025-01-06</td><td>Cash on Delivery</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>6.0</td><td>January</td><td>Monday</td></tr><tr><th>2</th><td>2</td><td>ORD-1003</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Vacuum Cleaner</td><td>Home &amp; Kitchen</td><td>5.0</td><td>130.0</td><td>0.10</td><td>2025-01-10</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>3</th><td>3</td><td>ORD-1004</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Blender</td><td>Home &amp; Kitchen</td><td>3.0</td><td>45.0</td><td>0.15</td><td>2025-01-10</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>4</th><td>4</td><td>ORD-1005</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Blender</td><td>Home &amp; Kitchen</td><td>2.0</td><td>45.0</td><td>0.00</td><td>2025-01-10</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>175</th><td>175</td><td>ORD-1176</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Sneakers</td><td>Fashion</td><td>4.0</td><td>65.0</td><td>0.00</td><td>2025-12-23</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>23.0</td><td>December</td><td>Tuesday</td></tr><tr><th>176</th><td>176</td><td>ORD-1177</td><td>CUST-010</td><td>Karim Salah</td><td>Alexandria</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.15</td><td>2025-12-23</td><td>NaN</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>23.0</td><td>December</td><td>Tuesday</td></tr><tr><th>177</th><td>177</td><td>ORD-1178</td><td>CUST-011</td><td>Mariam Ezz</td><td>Alexandria</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>3.0</td><td>110.0</td><td>0.00</td><td>2025-12-25</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>25.0</td><td>December</td><td>Thursday</td></tr><tr><th>178</th><td>178</td><td>ORD-1179</td><td>CUST-003</td><td>Omar Khaled</td><td>Aswan</td><td>T-Shirt</td><td>Fashion</td><td>1.0</td><td>18.0</td><td>0.05</td><td>2025-12-25</td><td>Credit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>25.0</td><td>December</td><td>Thursday</td></tr><tr><th>179</th><td>179</td><td>ORD-1180</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>T-Shirt</td><td>Fashion</td><td>5.0</td><td>18.0</td><td>0.00</td><td>2025-12-30</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>30.0</td><td>December</td><td>Tuesday</td></tr></tbody></table>
<p>180 rows × 19 columns</p>

```python
# df.drop(columns="index", inplace=True)
df
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th><th>Year</th><th>Order_Year</th><th>Order_Month</th><th>Order_Day</th><th>Month_Name</th><th>Day_Name</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.00</td><td>2025-01-04</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>4.0</td><td>January</td><td>Saturday</td></tr><tr><th>1</th><td>ORD-1002</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Sneakers</td><td>Fashion</td><td>2.0</td><td>65.0</td><td>0.00</td><td>2025-01-06</td><td>Cash on Delivery</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>6.0</td><td>January</td><td>Monday</td></tr><tr><th>2</th><td>ORD-1003</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Vacuum Cleaner</td><td>Home &amp; Kitchen</td><td>5.0</td><td>130.0</td><td>0.10</td><td>2025-01-10</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>3</th><td>ORD-1004</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Blender</td><td>Home &amp; Kitchen</td><td>3.0</td><td>45.0</td><td>0.15</td><td>2025-01-10</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>4</th><td>ORD-1005</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Blender</td><td>Home &amp; Kitchen</td><td>2.0</td><td>45.0</td><td>0.00</td><td>2025-01-10</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>175</th><td>ORD-1176</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Sneakers</td><td>Fashion</td><td>4.0</td><td>65.0</td><td>0.00</td><td>2025-12-23</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>23.0</td><td>December</td><td>Tuesday</td></tr><tr><th>176</th><td>ORD-1177</td><td>CUST-010</td><td>Karim Salah</td><td>Alexandria</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.15</td><td>2025-12-23</td><td>NaN</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>23.0</td><td>December</td><td>Tuesday</td></tr><tr><th>177</th><td>ORD-1178</td><td>CUST-011</td><td>Mariam Ezz</td><td>Alexandria</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>3.0</td><td>110.0</td><td>0.00</td><td>2025-12-25</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>25.0</td><td>December</td><td>Thursday</td></tr><tr><th>178</th><td>ORD-1179</td><td>CUST-003</td><td>Omar Khaled</td><td>Aswan</td><td>T-Shirt</td><td>Fashion</td><td>1.0</td><td>18.0</td><td>0.05</td><td>2025-12-25</td><td>Credit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>25.0</td><td>December</td><td>Thursday</td></tr><tr><th>179</th><td>ORD-1180</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>T-Shirt</td><td>Fashion</td><td>5.0</td><td>18.0</td><td>0.00</td><td>2025-12-30</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>30.0</td><td>December</td><td>Tuesday</td></tr></tbody></table>
<p>180 rows × 18 columns</p>

##### Practice — Handling Dates

```python
# =====================================
# Handling Dates - Q1
# =====================================
#
# Question:
# Display all orders placed during July 2025, sorted from newest
# to oldest.
#
# Expected Output:
# A DataFrame containing July 2025 orders in descending date order.
```

```python
df["Order_Date"] = pd.to_datetime(df["Order_Date"], errors="coerce")
date_July_2025 = df[ (df["Order_Date"] >= "2025-07-01") & (df["Order_Date"] <= "2025-07-31") ]
date_July_2025.sort_values("Order_Date", ascending=False)
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th><th>Year</th><th>Order_Year</th><th>Order_Month</th><th>Order_Day</th><th>Month_Name</th><th>Day_Name</th></tr></thead><tbody><tr><th>92</th><td>ORD-1093</td><td>CUST-007</td><td>Hany Mostafa</td><td>Tanta</td><td>Novel</td><td>Books</td><td>1.0</td><td>12.0</td><td>0.00</td><td>2025-07-30</td><td>Cash on Delivery</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>30.0</td><td>July</td><td>Wednesday</td></tr><tr><th>91</th><td>ORD-1092</td><td>CUST-007</td><td>Hany Mostafa</td><td>Tanta</td><td>Football</td><td>Sports</td><td>1.0</td><td>25.0</td><td>0.10</td><td>2025-07-29</td><td>Credit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>29.0</td><td>July</td><td>Tuesday</td></tr><tr><th>90</th><td>ORD-1091</td><td>CUST-024</td><td>Amr Lotfy</td><td>Luxor</td><td>Coffee Maker</td><td>Home &amp; Kitchen</td><td>3.0</td><td>70.0</td><td>0.00</td><td>2025-07-27</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>27.0</td><td>July</td><td>Sunday</td></tr><tr><th>89</th><td>ORD-1090</td><td>CUST-037</td><td>Lina Abdallah</td><td>Cairo</td><td>Sneakers</td><td>Fashion</td><td>2.0</td><td>65.0</td><td>0.00</td><td>2025-07-25</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>25.0</td><td>July</td><td>Friday</td></tr><tr><th>88</th><td>ORD-1089</td><td>CUST-037</td><td>Lina Abdallah</td><td>Cairo</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.15</td><td>2025-07-21</td><td>Credit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>21.0</td><td>July</td><td>Monday</td></tr><tr><th>87</th><td>ORD-1088</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Coffee Maker</td><td>Home &amp; Kitchen</td><td>4.0</td><td>70.0</td><td>0.00</td><td>2025-07-20</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>20.0</td><td>July</td><td>Sunday</td></tr><tr><th>86</th><td>ORD-1087</td><td>CUST-037</td><td>Lina Abdallah</td><td>Cairo</td><td>Novel</td><td>Books</td><td>1.0</td><td>12.0</td><td>0.15</td><td>2025-07-16</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>16.0</td><td>July</td><td>Wednesday</td></tr><tr><th>85</th><td>ORD-1086</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.00</td><td>2025-07-15</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>15.0</td><td>July</td><td>Tuesday</td></tr><tr><th>84</th><td>ORD-1085</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Laptop</td><td>Electronics</td><td>2.0</td><td>850.0</td><td>0.10</td><td>2025-07-14</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>14.0</td><td>July</td><td>Monday</td></tr><tr><th>83</th><td>ORD-1084</td><td>CUST-033</td><td>Menna Wahba</td><td>Alexandria</td><td>Textbook</td><td>Books</td><td>2.0</td><td>35.0</td><td>0.10</td><td>2025-07-11</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>11.0</td><td>July</td><td>Friday</td></tr><tr><th>82</th><td>ORD-1083</td><td>CUST-008</td><td>Nour Tarek</td><td>Tanta</td><td>T-Shirt</td><td>Fashion</td><td>1.0</td><td>18.0</td><td>0.00</td><td>2025-07-10</td><td>Cash on Delivery</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>10.0</td><td>July</td><td>Thursday</td></tr><tr><th>79</th><td>ORD-1080</td><td>CUST-024</td><td>Amr Lotfy</td><td>Luxor</td><td>Dumbbell Set</td><td>Sports</td><td>4.0</td><td>55.0</td><td>0.05</td><td>2025-07-06</td><td>Credit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>6.0</td><td>July</td><td>Sunday</td></tr><tr><th>80</th><td>ORD-1081</td><td>CUST-015</td><td>Salma Ashraf</td><td>Alexandria</td><td>T-Shirt</td><td>Fashion</td><td>1.0</td><td>18.0</td><td>0.00</td><td>2025-07-06</td><td>Credit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>6.0</td><td>July</td><td>Sunday</td></tr><tr><th>81</th><td>ORD-1082</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Headphones</td><td>Electronics</td><td>1.0</td><td>75.0</td><td>0.00</td><td>2025-07-06</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>6.0</td><td>July</td><td>Sunday</td></tr><tr><th>78</th><td>ORD-1079</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Headphones</td><td>Electronics</td><td>NaN</td><td>75.0</td><td>0.05</td><td>2025-07-05</td><td>Mobile Wallet</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>5.0</td><td>July</td><td>Saturday</td></tr><tr><th>77</th><td>ORD-1078</td><td>CUST-003</td><td>Omar Khaled</td><td>Aswan</td><td>Yoga Mat</td><td>Sports</td><td>2.0</td><td>20.0</td><td>NaN</td><td>2025-07-04</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>4.0</td><td>July</td><td>Friday</td></tr></tbody></table>

#### 12.2 Missing Values

**Handling Missing Values**

Missing values can affect calculations and analysis. Pandas provides methods to detect, replace, and fill missing values.

##### 12.2.1 Exploring Missing Values

Missing values represent data that is unavailable or not recorded.

- `isnull()` and `isna()` identify missing values.
- `notnull()` identifies non-missing values.
- `isnull().sum()` counts missing values in each column.

In this notebook, we only identify missing values; we do not fill or remove them.

```python
df_Luke.isnull()
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>0</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>True</td><td>True</td></tr><tr><th>1</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>2</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>3</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>4</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>785736</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>785737</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>785738</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>785739</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>785740</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr></tbody></table>
<p>785741 rows × 17 columns</p>

```python
df_Luke.isnull().sum()
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>job_title_short</th><td>0</td></tr><tr><th>job_title</th><td>1</td></tr><tr><th>job_location</th><td>1045</td></tr><tr><th>job_via</th><td>8</td></tr><tr><th>job_schedule_type</th><td>12667</td></tr><tr><th>job_work_from_home</th><td>0</td></tr><tr><th>search_location</th><td>0</td></tr><tr><th>job_posted_date</th><td>0</td></tr><tr><th>job_no_degree_mention</th><td>0</td></tr><tr><th>job_health_insurance</th><td>0</td></tr><tr><th>job_country</th><td>49</td></tr><tr><th>salary_rate</th><td>752674</td></tr><tr><th>salary_year_avg</th><td>763738</td></tr><tr><th>salary_hour_avg</th><td>775079</td></tr><tr><th>company_name</th><td>18</td></tr><tr><th>job_skills</th><td>117037</td></tr><tr><th>job_type_skills</th><td>117037</td></tr></tbody></table>

```python
df_Luke.notnull()
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>0</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>False</td><td>False</td></tr><tr><th>1</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>2</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>3</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>4</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>785736</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>785737</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>785738</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>785739</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>785740</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr></tbody></table>
<p>785741 rows × 17 columns</p>

```python
df_Luke.notnull().sum()
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>job_title_short</th><td>785741</td></tr><tr><th>job_title</th><td>785740</td></tr><tr><th>job_location</th><td>784696</td></tr><tr><th>job_via</th><td>785733</td></tr><tr><th>job_schedule_type</th><td>773074</td></tr><tr><th>job_work_from_home</th><td>785741</td></tr><tr><th>search_location</th><td>785741</td></tr><tr><th>job_posted_date</th><td>785741</td></tr><tr><th>job_no_degree_mention</th><td>785741</td></tr><tr><th>job_health_insurance</th><td>785741</td></tr><tr><th>job_country</th><td>785692</td></tr><tr><th>salary_rate</th><td>33067</td></tr><tr><th>salary_year_avg</th><td>22003</td></tr><tr><th>salary_hour_avg</th><td>10662</td></tr><tr><th>company_name</th><td>785723</td></tr><tr><th>job_skills</th><td>668704</td></tr><tr><th>job_type_skills</th><td>668704</td></tr></tbody></table>

```python
df_Luke.isna()
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>0</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>True</td><td>True</td></tr><tr><th>1</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>2</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>3</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>4</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>785736</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>785737</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>785738</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>785739</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr><tr><th>785740</th><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td></tr></tbody></table>
<p>785741 rows × 17 columns</p>

```python
df_Luke.isna().sum()
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>job_title_short</th><td>0</td></tr><tr><th>job_title</th><td>1</td></tr><tr><th>job_location</th><td>1045</td></tr><tr><th>job_via</th><td>8</td></tr><tr><th>job_schedule_type</th><td>12667</td></tr><tr><th>job_work_from_home</th><td>0</td></tr><tr><th>search_location</th><td>0</td></tr><tr><th>job_posted_date</th><td>0</td></tr><tr><th>job_no_degree_mention</th><td>0</td></tr><tr><th>job_health_insurance</th><td>0</td></tr><tr><th>job_country</th><td>49</td></tr><tr><th>salary_rate</th><td>752674</td></tr><tr><th>salary_year_avg</th><td>763738</td></tr><tr><th>salary_hour_avg</th><td>775079</td></tr><tr><th>company_name</th><td>18</td></tr><tr><th>job_skills</th><td>117037</td></tr><tr><th>job_type_skills</th><td>117037</td></tr></tbody></table>

```python
df_Luke.notna()
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>0</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>False</td><td>False</td></tr><tr><th>1</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>2</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>3</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>4</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>785736</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>785737</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>785738</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>785739</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr><tr><th>785740</th><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>True</td><td>False</td><td>False</td><td>False</td><td>True</td><td>True</td><td>True</td></tr></tbody></table>
<p>785741 rows × 17 columns</p>

```python
df_Luke.notna().sum()
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>job_title_short</th><td>785741</td></tr><tr><th>job_title</th><td>785740</td></tr><tr><th>job_location</th><td>784696</td></tr><tr><th>job_via</th><td>785733</td></tr><tr><th>job_schedule_type</th><td>773074</td></tr><tr><th>job_work_from_home</th><td>785741</td></tr><tr><th>search_location</th><td>785741</td></tr><tr><th>job_posted_date</th><td>785741</td></tr><tr><th>job_no_degree_mention</th><td>785741</td></tr><tr><th>job_health_insurance</th><td>785741</td></tr><tr><th>job_country</th><td>785692</td></tr><tr><th>salary_rate</th><td>33067</td></tr><tr><th>salary_year_avg</th><td>22003</td></tr><tr><th>salary_hour_avg</th><td>10662</td></tr><tr><th>company_name</th><td>785723</td></tr><tr><th>job_skills</th><td>668704</td></tr><tr><th>job_type_skills</th><td>668704</td></tr></tbody></table>

##### 12.2.2 Detect Missing Values

```python
# Number of missing values in each column
df.isna().sum()
```

**Output:**

```text
Order_ID           0
Customer_ID        0
Customer_Name      0
City               9
Product            0
Category           0
Quantity           9
Unit_Price         0
Discount          11
Order_Date         6
Payment_Method     8
Sales_Channel      0
Year               6
Order_Year         6
Order_Month        6
Order_Day          6
Month_Name         6
Day_Name           6
dtype: int64
```

- `isna()` / `isnull()` returns `True` for missing values.
- `notna()` / `notnull()` returns `True` for non-missing values.

```python
# Show rows where City is missing
df[df["City"].isna()]
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th><th>Year</th><th>Order_Year</th><th>Order_Month</th><th>Order_Day</th><th>Month_Name</th><th>Day_Name</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.00</td><td>2025-01-04</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>4.0</td><td>January</td><td>Saturday</td></tr><tr><th>10</th><td>ORD-1011</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Football</td><td>Sports</td><td>1.0</td><td>25.0</td><td>0.05</td><td>2025-02-05</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>5.0</td><td>February</td><td>Wednesday</td></tr><tr><th>20</th><td>ORD-1021</td><td>CUST-029</td><td>Reem Hamdy</td><td>NaN</td><td>Cookbook</td><td>Books</td><td>NaN</td><td>22.0</td><td>0.05</td><td>2025-02-20</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>20.0</td><td>February</td><td>Thursday</td></tr><tr><th>50</th><td>ORD-1051</td><td>CUST-038</td><td>Adel Sobhy</td><td>NaN</td><td>Football</td><td>Sports</td><td>2.0</td><td>25.0</td><td>0.00</td><td>2025-04-24</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>4.0</td><td>24.0</td><td>April</td><td>Thursday</td></tr><tr><th>53</th><td>ORD-1054</td><td>CUST-025</td><td>Yasmin Badr</td><td>NaN</td><td>Smartwatch</td><td>Electronics</td><td>5.0</td><td>150.0</td><td>0.00</td><td>2025-04-30</td><td>Cash on Delivery</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>4.0</td><td>30.0</td><td>April</td><td>Wednesday</td></tr><tr><th>132</th><td>ORD-1133</td><td>CUST-012</td><td>Tamer Wael</td><td>NaN</td><td>Cookbook</td><td>Books</td><td>4.0</td><td>22.0</td><td>0.15</td><td>2025-11-01</td><td>Cash on Delivery</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>11.0</td><td>1.0</td><td>November</td><td>Saturday</td></tr><tr><th>146</th><td>ORD-1147</td><td>CUST-028</td><td>Ibrahim Saad</td><td>NaN</td><td>Yoga Mat</td><td>Sports</td><td>4.0</td><td>20.0</td><td>0.15</td><td>2025-11-15</td><td>NaN</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>11.0</td><td>15.0</td><td>November</td><td>Saturday</td></tr><tr><th>160</th><td>ORD-1161</td><td>CUST-025</td><td>Yasmin Badr</td><td>NaN</td><td>Jacket</td><td>Fashion</td><td>2.0</td><td>90.0</td><td>0.05</td><td>NaT</td><td>Debit Card</td><td>Website</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td></tr><tr><th>161</th><td>ORD-1162</td><td>CUST-032</td><td>Sherif Ramadan</td><td>NaN</td><td>Sneakers</td><td>Fashion</td><td>2.0</td><td>65.0</td><td>0.05</td><td>2025-12-05</td><td>Debit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>5.0</td><td>December</td><td>Friday</td></tr></tbody></table>

##### 12.2.3 Fill Missing Values with a Constant

```python
df
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th><th>Year</th><th>Order_Year</th><th>Order_Month</th><th>Order_Day</th><th>Month_Name</th><th>Day_Name</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.00</td><td>2025-01-04</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>4.0</td><td>January</td><td>Saturday</td></tr><tr><th>1</th><td>ORD-1002</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Sneakers</td><td>Fashion</td><td>2.0</td><td>65.0</td><td>0.00</td><td>2025-01-06</td><td>Cash on Delivery</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>6.0</td><td>January</td><td>Monday</td></tr><tr><th>2</th><td>ORD-1003</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Vacuum Cleaner</td><td>Home &amp; Kitchen</td><td>5.0</td><td>130.0</td><td>0.10</td><td>2025-01-10</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>3</th><td>ORD-1004</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Blender</td><td>Home &amp; Kitchen</td><td>3.0</td><td>45.0</td><td>0.15</td><td>2025-01-10</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>4</th><td>ORD-1005</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Blender</td><td>Home &amp; Kitchen</td><td>2.0</td><td>45.0</td><td>0.00</td><td>2025-01-10</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>175</th><td>ORD-1176</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Sneakers</td><td>Fashion</td><td>4.0</td><td>65.0</td><td>0.00</td><td>2025-12-23</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>23.0</td><td>December</td><td>Tuesday</td></tr><tr><th>176</th><td>ORD-1177</td><td>CUST-010</td><td>Karim Salah</td><td>Alexandria</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.15</td><td>2025-12-23</td><td>NaN</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>23.0</td><td>December</td><td>Tuesday</td></tr><tr><th>177</th><td>ORD-1178</td><td>CUST-011</td><td>Mariam Ezz</td><td>Alexandria</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>3.0</td><td>110.0</td><td>0.00</td><td>2025-12-25</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>25.0</td><td>December</td><td>Thursday</td></tr><tr><th>178</th><td>ORD-1179</td><td>CUST-003</td><td>Omar Khaled</td><td>Aswan</td><td>T-Shirt</td><td>Fashion</td><td>1.0</td><td>18.0</td><td>0.05</td><td>2025-12-25</td><td>Credit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>25.0</td><td>December</td><td>Thursday</td></tr><tr><th>179</th><td>ORD-1180</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>T-Shirt</td><td>Fashion</td><td>5.0</td><td>18.0</td><td>0.00</td><td>2025-12-30</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>30.0</td><td>December</td><td>Tuesday</td></tr></tbody></table>
<p>180 rows × 18 columns</p>

```python
df_constant = df.copy()

df_constant["City"] = df_constant["City"].fillna("Unknown")
```

```python
df_constant
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th><th>Year</th><th>Order_Year</th><th>Order_Month</th><th>Order_Day</th><th>Month_Name</th><th>Day_Name</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>CUST-039</td><td>Rawan Taha</td><td>Unknown</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.00</td><td>2025-01-04</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>4.0</td><td>January</td><td>Saturday</td></tr><tr><th>1</th><td>ORD-1002</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Sneakers</td><td>Fashion</td><td>2.0</td><td>65.0</td><td>0.00</td><td>2025-01-06</td><td>Cash on Delivery</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>6.0</td><td>January</td><td>Monday</td></tr><tr><th>2</th><td>ORD-1003</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Vacuum Cleaner</td><td>Home &amp; Kitchen</td><td>5.0</td><td>130.0</td><td>0.10</td><td>2025-01-10</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>3</th><td>ORD-1004</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Blender</td><td>Home &amp; Kitchen</td><td>3.0</td><td>45.0</td><td>0.15</td><td>2025-01-10</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>4</th><td>ORD-1005</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Blender</td><td>Home &amp; Kitchen</td><td>2.0</td><td>45.0</td><td>0.00</td><td>2025-01-10</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>175</th><td>ORD-1176</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Sneakers</td><td>Fashion</td><td>4.0</td><td>65.0</td><td>0.00</td><td>2025-12-23</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>23.0</td><td>December</td><td>Tuesday</td></tr><tr><th>176</th><td>ORD-1177</td><td>CUST-010</td><td>Karim Salah</td><td>Alexandria</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.15</td><td>2025-12-23</td><td>NaN</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>23.0</td><td>December</td><td>Tuesday</td></tr><tr><th>177</th><td>ORD-1178</td><td>CUST-011</td><td>Mariam Ezz</td><td>Alexandria</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>3.0</td><td>110.0</td><td>0.00</td><td>2025-12-25</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>25.0</td><td>December</td><td>Thursday</td></tr><tr><th>178</th><td>ORD-1179</td><td>CUST-003</td><td>Omar Khaled</td><td>Aswan</td><td>T-Shirt</td><td>Fashion</td><td>1.0</td><td>18.0</td><td>0.05</td><td>2025-12-25</td><td>Credit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>25.0</td><td>December</td><td>Thursday</td></tr><tr><th>179</th><td>ORD-1180</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>T-Shirt</td><td>Fashion</td><td>5.0</td><td>18.0</td><td>0.00</td><td>2025-12-30</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>30.0</td><td>December</td><td>Tuesday</td></tr></tbody></table>
<p>180 rows × 18 columns</p>

```python
df_constant = df.copy()
df_constant["City"] = df_constant["City"].fillna("Unknown")
df_constant["Payment_Method"] = df_constant["Payment_Method"].fillna("Unknown")
df_constant[["City", "Payment_Method"]]
```

**Output:**

<table><thead><tr><th></th><th>City</th><th>Payment_Method</th></tr></thead><tbody><tr><th>0</th><td>Unknown</td><td>Debit Card</td></tr><tr><th>1</th><td>Giza</td><td>Cash on Delivery</td></tr><tr><th>2</th><td>Port Said</td><td>Debit Card</td></tr><tr><th>3</th><td>Giza</td><td>Mobile Wallet</td></tr><tr><th>4</th><td>Mansoura</td><td>Debit Card</td></tr><tr><th>...</th><td>...</td><td>...</td></tr><tr><th>175</th><td>Cairo</td><td>Credit Card</td></tr><tr><th>176</th><td>Alexandria</td><td>Unknown</td></tr><tr><th>177</th><td>Alexandria</td><td>Debit Card</td></tr><tr><th>178</th><td>Aswan</td><td>Credit Card</td></tr><tr><th>179</th><td>Port Said</td><td>Debit Card</td></tr></tbody></table>
<p>180 rows × 2 columns</p>

Use a constant when the missing value has a meaningful label, or when you want to preserve the fact that the original value was not provided.

##### 12.2.4 Fill Missing Values with Mean, Median, or Mode

```python
df["Category"].value_counts()
```

**Output:**

<table><thead><tr><th></th><th>count</th></tr><tr><th>Category</th><th></th></tr></thead><tbody><tr><th>Fashion</th><td>56</td></tr><tr><th>Electronics</th><td>36</td></tr><tr><th>Books</th><td>32</td></tr><tr><th>Home &amp; Kitchen</th><td>28</td></tr><tr><th>Sports</th><td>28</td></tr></tbody></table>

```python
df_statistics = df.copy()

df_statistics["Quantity"].median()
```

**Output:**

```text
2.0
```

```python
df_statistics = df.copy()

# Median is often more robust than mean when values are skewed
df_statistics["Quantity"] = df_statistics["Quantity"].fillna(df_statistics["Quantity"].median())

# Mode is useful for categorical columns
city_mode = df_statistics["City"].mode()[0]
df_statistics["City"] = df_statistics["City"].fillna(city_mode)
```

- **Mean:** useful for numerical data without strong outliers.
- **Median:** useful for numerical data when outliers or skewness may affect the mean.
- **Mode:** useful for categorical data or the most frequent value.

Choose a method based on the business meaning of the column; do not fill every column using the same method automatically.

##### 12.2.5 Forward Fill and Backward Fill

```python
df
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th><th>Year</th><th>Order_Year</th><th>Order_Month</th><th>Order_Day</th><th>Month_Name</th><th>Day_Name</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.00</td><td>2025-01-04</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>4.0</td><td>January</td><td>Saturday</td></tr><tr><th>1</th><td>ORD-1002</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Sneakers</td><td>Fashion</td><td>2.0</td><td>65.0</td><td>0.00</td><td>2025-01-06</td><td>Cash on Delivery</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>6.0</td><td>January</td><td>Monday</td></tr><tr><th>2</th><td>ORD-1003</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Vacuum Cleaner</td><td>Home &amp; Kitchen</td><td>5.0</td><td>130.0</td><td>0.10</td><td>2025-01-10</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>3</th><td>ORD-1004</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Blender</td><td>Home &amp; Kitchen</td><td>3.0</td><td>45.0</td><td>0.15</td><td>2025-01-10</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>4</th><td>ORD-1005</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Blender</td><td>Home &amp; Kitchen</td><td>2.0</td><td>45.0</td><td>0.00</td><td>2025-01-10</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>175</th><td>ORD-1176</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Sneakers</td><td>Fashion</td><td>4.0</td><td>65.0</td><td>0.00</td><td>2025-12-23</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>23.0</td><td>December</td><td>Tuesday</td></tr><tr><th>176</th><td>ORD-1177</td><td>CUST-010</td><td>Karim Salah</td><td>Alexandria</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.15</td><td>2025-12-23</td><td>NaN</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>23.0</td><td>December</td><td>Tuesday</td></tr><tr><th>177</th><td>ORD-1178</td><td>CUST-011</td><td>Mariam Ezz</td><td>Alexandria</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>3.0</td><td>110.0</td><td>0.00</td><td>2025-12-25</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>25.0</td><td>December</td><td>Thursday</td></tr><tr><th>178</th><td>ORD-1179</td><td>CUST-003</td><td>Omar Khaled</td><td>Aswan</td><td>T-Shirt</td><td>Fashion</td><td>1.0</td><td>18.0</td><td>0.05</td><td>2025-12-25</td><td>Credit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>25.0</td><td>December</td><td>Thursday</td></tr><tr><th>179</th><td>ORD-1180</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>T-Shirt</td><td>Fashion</td><td>5.0</td><td>18.0</td><td>0.00</td><td>2025-12-30</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>30.0</td><td>December</td><td>Tuesday</td></tr></tbody></table>
<p>180 rows × 18 columns</p>

```python
df_fill = df.copy()

# Forward fill: use the previous valid value
df_fill["Payment_Method_FFILL"] = df_fill["Payment_Method"].ffill()

# Backward fill: use the next valid value
df_fill["Payment_Method_BFILL"] = df_fill["Payment_Method"].bfill()

df_fill[["Payment_Method", "Payment_Method_FFILL", "Payment_Method_BFILL"]].head(12)
```

**Output:**

<table><thead><tr><th></th><th>Payment_Method</th><th>Payment_Method_FFILL</th><th>Payment_Method_BFILL</th></tr></thead><tbody><tr><th>0</th><td>Debit Card</td><td>Debit Card</td><td>Debit Card</td></tr><tr><th>1</th><td>Cash on Delivery</td><td>Cash on Delivery</td><td>Cash on Delivery</td></tr><tr><th>2</th><td>Debit Card</td><td>Debit Card</td><td>Debit Card</td></tr><tr><th>3</th><td>Mobile Wallet</td><td>Mobile Wallet</td><td>Mobile Wallet</td></tr><tr><th>4</th><td>Debit Card</td><td>Debit Card</td><td>Debit Card</td></tr><tr><th>5</th><td>Cash on Delivery</td><td>Cash on Delivery</td><td>Cash on Delivery</td></tr><tr><th>6</th><td>Credit Card</td><td>Credit Card</td><td>Credit Card</td></tr><tr><th>7</th><td>Debit Card</td><td>Debit Card</td><td>Debit Card</td></tr><tr><th>8</th><td>Debit Card</td><td>Debit Card</td><td>Debit Card</td></tr><tr><th>9</th><td>Credit Card</td><td>Credit Card</td><td>Credit Card</td></tr><tr><th>10</th><td>Credit Card</td><td>Credit Card</td><td>Credit Card</td></tr><tr><th>11</th><td>Cash on Delivery</td><td>Cash on Delivery</td><td>Cash on Delivery</td></tr></tbody></table>

- `ffill()` propagates the last valid value forward.
- `bfill()` uses the next valid value to fill a gap.

These methods are most appropriate when row order has meaning, such as time-series data. Sort by the relevant date first when necessary. They may not be suitable for unrelated transactions.

##### 12.2.6 Replace Specific Values

```python
df_replace = df.copy()

df_replace["Sales_Channel"] = df_replace["Sales_Channel"].replace({"Mobile App" : "App"})
# df_replace["Sales_Channel"] = df_replace["Sales_Channel"].map({"Mobile App" : "App"})  # متستخدمهااااااش
df_replace[["Sales_Channel"]]
```

**Output:**

<table><thead><tr><th></th><th>Sales_Channel</th></tr></thead><tbody><tr><th>0</th><td>App</td></tr><tr><th>1</th><td>Marketplace</td></tr><tr><th>2</th><td>App</td></tr><tr><th>3</th><td>Website</td></tr><tr><th>4</th><td>Website</td></tr><tr><th>...</th><td>...</td></tr><tr><th>175</th><td>Website</td></tr><tr><th>176</th><td>App</td></tr><tr><th>177</th><td>Website</td></tr><tr><th>178</th><td>Marketplace</td></tr><tr><th>179</th><td>Website</td></tr></tbody></table>
<p>180 rows × 1 columns</p>

```python
df_replace = df.copy()

# Replace a specific category label
df_replace["Sales_Channel"] = df_replace["Sales_Channel"].replace({
    "Mobile App": "App"
})

df_replace.head()

# df_replace["Sales_Channel"].value_counts()
```

**Output:**

<table><thead><tr><th></th><th>count</th></tr><tr><th>Sales_Channel</th><th></th></tr></thead><tbody><tr><th>Website</th><td>85</td></tr><tr><th>App</th><td>57</td></tr><tr><th>Marketplace</th><td>38</td></tr></tbody></table>

`replace()` substitutes specified values with new values. It can replace one value or several values using a dictionary.

##### 12.2.7 Drop NA

To remove rows that contain empty cells use dropna().

By default dropna() will return a new DataFrame, and won't change the original.

```python
df_Luke.dropna(subset=["salary_year_avg"], inplace=False)          # will return a new DataFrame, and won't change the original.
# df_Luke.dropna(subset=["salary_year_avg"], inplace=True)           # will change the original.
df_Luke.head()            # original won't change
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th><th>Is Data Analyst</th></tr></thead><tbody><tr><th>0</th><td>Senior Data Engineer</td><td>Senior Clinical Data Engineer / Principal Clin...</td><td>Watertown, CT</td><td>via Work Nearby</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-06-16</td><td>False</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>Boehringer Ingelheim</td><td>None</td><td>None</td><td>False</td></tr><tr><th>1</th><td>Data Analyst</td><td>Data Analyst</td><td>Guadalajara, Jalisco, Mexico</td><td>via BeBee México</td><td>Full-time</td><td>False</td><td>Mexico</td><td>2023-01-14</td><td>False</td><td>False</td><td>Mexico</td><td>None</td><td>NaN</td><td>Hewlett Packard Enterprise</td><td>['r', 'python', 'sql', 'nosql', 'power bi', 't...</td><td>{'analyst_tools': ['power bi', 'tableau'], 'pr...</td><td>True</td></tr><tr><th>2</th><td>Data Engineer</td><td>Data Engineer/Scientist/Analyst, Mid or Senior...</td><td>Berlin, Germany</td><td>via LinkedIn</td><td>Full-time</td><td>False</td><td>Germany</td><td>2023-10-10</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>ALPHA Augmented Services</td><td>['python', 'sql', 'c#', 'azure', 'airflow', 'd...</td><td>{'analyst_tools': ['dax'], 'cloud': ['azure'],...</td><td>False</td></tr><tr><th>3</th><td>Data Engineer</td><td>LEAD ENGINEER - PRINCIPAL ANALYST - PRINCIPAL ...</td><td>San Antonio, TX</td><td>via Diversity.com</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-07-04</td><td>True</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>Southwest Research Institute</td><td>['python', 'c++', 'java', 'matlab', 'aws', 'te...</td><td>{'cloud': ['aws'], 'libraries': ['tensorflow',...</td><td>False</td></tr><tr><th>4</th><td>Data Engineer</td><td>Data Engineer- Sr Jobs</td><td>Washington, DC</td><td>via Clearance Jobs</td><td>Full-time</td><td>False</td><td>Sudan</td><td>2023-08-07</td><td>False</td><td>False</td><td>Sudan</td><td>None</td><td>NaN</td><td>Kristina Daniel</td><td>['bash', 'python', 'oracle', 'aws', 'ansible',...</td><td>{'cloud': ['oracle', 'aws'], 'other': ['ansibl...</td><td>False</td></tr></tbody></table>

##### 12.2.8 Compare Missing-Value Handling Methods

| **Method** | **Typical Use** | **Description** |
|---:|---|---|
| **0** | `fillna(constant)` | Unknown or not provided categories |
| **1** | `fillna(median)` | Numerical values with possible outliers |
| **2** | `fillna(mode)` | Most frequent category |
| **3** | `ffill()` | Carry previous valid value forward |
| **4** | `bfill()` | Use next valid value |

**Important:** The original `df` is kept unchanged in the examples above. Each method uses a copy so you can compare approaches without losing the original missing values.

##### Practice — Handling Missing Values

```python
# =====================================
# Handling Missing Values - Q1
# =====================================
#
# Question:
# Create a copy of df and fill missing Discount values with 0.
# Store the result in a new DataFrame named df_discount.
#
# Expected Output:
# df_discount with no missing values in Discount.
```

```python
copy = df.copy()
copy["Discount"] = copy["Discount"].fillna(0)
df_discount = copy
df_discount
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th><th>Year</th><th>Order_Year</th><th>Order_Month</th><th>Order_Day</th><th>Month_Name</th><th>Day_Name</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.00</td><td>2025-01-04</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>4.0</td><td>January</td><td>Saturday</td></tr><tr><th>1</th><td>ORD-1002</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Sneakers</td><td>Fashion</td><td>2.0</td><td>65.0</td><td>0.00</td><td>2025-01-06</td><td>Cash on Delivery</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>6.0</td><td>January</td><td>Monday</td></tr><tr><th>2</th><td>ORD-1003</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Vacuum Cleaner</td><td>Home &amp; Kitchen</td><td>5.0</td><td>130.0</td><td>0.10</td><td>2025-01-10</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>3</th><td>ORD-1004</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Blender</td><td>Home &amp; Kitchen</td><td>3.0</td><td>45.0</td><td>0.15</td><td>2025-01-10</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>4</th><td>ORD-1005</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Blender</td><td>Home &amp; Kitchen</td><td>2.0</td><td>45.0</td><td>0.00</td><td>2025-01-10</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>10.0</td><td>January</td><td>Friday</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>175</th><td>ORD-1176</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Sneakers</td><td>Fashion</td><td>4.0</td><td>65.0</td><td>0.00</td><td>2025-12-23</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>23.0</td><td>December</td><td>Tuesday</td></tr><tr><th>176</th><td>ORD-1177</td><td>CUST-010</td><td>Karim Salah</td><td>Alexandria</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.15</td><td>2025-12-23</td><td>NaN</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>23.0</td><td>December</td><td>Tuesday</td></tr><tr><th>177</th><td>ORD-1178</td><td>CUST-011</td><td>Mariam Ezz</td><td>Alexandria</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>3.0</td><td>110.0</td><td>0.00</td><td>2025-12-25</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>25.0</td><td>December</td><td>Thursday</td></tr><tr><th>178</th><td>ORD-1179</td><td>CUST-003</td><td>Omar Khaled</td><td>Aswan</td><td>T-Shirt</td><td>Fashion</td><td>1.0</td><td>18.0</td><td>0.05</td><td>2025-12-25</td><td>Credit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>25.0</td><td>December</td><td>Thursday</td></tr><tr><th>179</th><td>ORD-1180</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>T-Shirt</td><td>Fashion</td><td>5.0</td><td>18.0</td><td>0.00</td><td>2025-12-30</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>12.0</td><td>30.0</td><td>December</td><td>Tuesday</td></tr></tbody></table>
<p>180 rows × 18 columns</p>

```python
# =====================================
# Handling Missing Values - Q2
# =====================================
#
# Question:
# Create a copy of df and replace missing Payment_Method values
# with "Unknown". Then display the value counts.
#
# Expected Output:
# Payment method counts including the "Unknown" category.
```

```python
copy_replace = df.copy()
copy_replace["Payment_Method"] = copy_replace["Payment_Method"].replace({np.nan : "Unknown"})
copy_replace["Payment_Method"].value_counts()
```

**Output:**

<table><thead><tr><th></th><th>count</th></tr><tr><th>Payment_Method</th><th></th></tr></thead><tbody><tr><th>Credit Card</th><td>60</td></tr><tr><th>Cash on Delivery</th><td>50</td></tr><tr><th>Debit Card</th><td>36</td></tr><tr><th>Mobile Wallet</th><td>26</td></tr><tr><th>Unknown</th><td>8</td></tr></tbody></table>

#### 12.3 Exploring Duplicated

A duplicate is a row that repeats another row according to the columns being checked.

- `duplicated()` marks repeated rows.
- `duplicated().sum()` counts the rows marked as duplicates.
- By default, Pandas compares all columns and marks later occurrences as duplicates.

```python
df_Luke.duplicated()
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>0</th><td>False</td></tr><tr><th>1</th><td>False</td></tr><tr><th>2</th><td>False</td></tr><tr><th>3</th><td>False</td></tr><tr><th>4</th><td>False</td></tr><tr><th>...</th><td>...</td></tr><tr><th>785736</th><td>False</td></tr><tr><th>785737</th><td>False</td></tr><tr><th>785738</th><td>False</td></tr><tr><th>785739</th><td>False</td></tr><tr><th>785740</th><td>False</td></tr></tbody></table>
<p>785741 rows × 1 columns</p>

```python
df_Luke.duplicated().sum()
```

**Output:**

```text
np.int64(101)
```

```python
df_Luke.duplicated(subset=['job_title_short'])
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>0</th><td>False</td></tr><tr><th>1</th><td>False</td></tr><tr><th>2</th><td>False</td></tr><tr><th>3</th><td>True</td></tr><tr><th>4</th><td>True</td></tr><tr><th>...</th><td>...</td></tr><tr><th>785736</th><td>True</td></tr><tr><th>785737</th><td>True</td></tr><tr><th>785738</th><td>True</td></tr><tr><th>785739</th><td>True</td></tr><tr><th>785740</th><td>True</td></tr></tbody></table>
<p>785741 rows × 1 columns</p>

```python
df_Luke.duplicated(subset=['job_title_short']).sum()
```

**Output:**

```text
np.int64(785731)
```

#### 12.4 Sorting Values

- sort_values() sorts a DataFrame or a specific column in ascending or descending order based on one or more columns.

- Typically this is used to sort by a specific column/s.

- Parameters:
- - by - column name or list of column names to sort by
- - ascending - boolean or list of booleans, default True, to sort by descending you would use False
- - inplace - whether to modify the DataFrame in place or return a new one

```python
df_Luke.sort_values(by='salary_year_avg')  # view هنا لما تيجي تشوف الداتا فريم الاصلية هتلاقيها متغيرتش لان دا يعتبر
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>665729</th><td>Data Engineer</td><td>Data Engineer - Hadoop</td><td>Brazil</td><td>via LinkedIn</td><td>Full-time</td><td>False</td><td>Brazil</td><td>2023-12-09</td><td>True</td><td>False</td><td>Brazil</td><td>year</td><td>15000.0</td><td>NaN</td><td>Net2Source Inc.</td><td>['java', 'python', 'oracle', 'aws', 'hadoop', ...</td><td>{'cloud': ['oracle', 'aws'], 'libraries': ['ha...</td></tr><tr><th>380187</th><td>Business Analyst</td><td>Operations Analyst</td><td>Anywhere</td><td>via Wellfound</td><td>Full-time</td><td>True</td><td>Bangladesh</td><td>2023-05-16</td><td>False</td><td>False</td><td>Bangladesh</td><td>year</td><td>16500.0</td><td>NaN</td><td>Forward</td><td>None</td><td>None</td></tr><tr><th>130855</th><td>Data Engineer</td><td>Showwcase Elite - Data Engineer</td><td>Anywhere</td><td>via Wellfound</td><td>Full-time</td><td>True</td><td>Australia</td><td>2023-07-07</td><td>False</td><td>False</td><td>Australia</td><td>year</td><td>20000.0</td><td>NaN</td><td>Showwcase</td><td>['go', 'sql', 'python', 'react', 'flutter', 'a...</td><td>{'libraries': ['react', 'flutter', 'airflow'],...</td></tr><tr><th>535260</th><td>Data Engineer</td><td>Lead Data Engineer</td><td>Kansas City, MO</td><td>via Adzuna</td><td>Full-time</td><td>False</td><td>Florida, United States</td><td>2023-02-11</td><td>False</td><td>False</td><td>United States</td><td>year</td><td>23496.0</td><td>NaN</td><td>American Century Investments</td><td>['python', 'java', 'r', 'sas', 'sas', 'mysql',...</td><td>{'analyst_tools': ['sas', 'ssis', 'tableau'], ...</td></tr><tr><th>213687</th><td>Data Engineer</td><td>Data Engineer Jobs In Flipdish for Engineering...</td><td>Karachi, Pakistan</td><td>via Get Daily Fresh Jobs Opportunity</td><td>Full-time</td><td>False</td><td>Pakistan</td><td>2023-09-23</td><td>False</td><td>False</td><td>Pakistan</td><td>year</td><td>24000.0</td><td>NaN</td><td>Flipdish</td><td>['python', 'java', 'scala', 'sql', 'nosql', 'h...</td><td>{'analyst_tools': ['excel'], 'libraries': ['ha...</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>785736</th><td>Software Engineer</td><td>DevOps Engineer</td><td>Singapura</td><td>melalui Trabajo.org</td><td>Pekerjaan tetap</td><td>False</td><td>Singapore</td><td>2023-03-13</td><td>False</td><td>False</td><td>Singapore</td><td>None</td><td>NaN</td><td>NaN</td><td>CAREERSTAR INTERNATIONAL PTE. LTD.</td><td>['bash', 'python', 'perl', 'linux', 'unix', 'k...</td><td>{'os': ['linux', 'unix'], 'other': ['kubernete...</td></tr><tr><th>785737</th><td>Data Analyst</td><td>CRM Data Analyst</td><td>Bad Rodach, Jerman</td><td>melalui BeBee Deutschland</td><td>Pekerjaan tetap</td><td>False</td><td>Germany</td><td>2023-03-12</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>NaN</td><td>HABA FAMILYGROUP</td><td>['sas', 'sas', 'sql', 'excel']</td><td>{'analyst_tools': ['sas', 'excel'], 'programmi...</td></tr><tr><th>785738</th><td>Business Analyst</td><td>Commercial Analyst - Start Now</td><td>Malaysia</td><td>melalui Ricebowl</td><td>Pekerjaan tetap</td><td>False</td><td>Malaysia</td><td>2023-03-12</td><td>False</td><td>False</td><td>Malaysia</td><td>None</td><td>NaN</td><td>NaN</td><td>Lendlease Corporation</td><td>['powerpoint', 'excel']</td><td>{'analyst_tools': ['powerpoint', 'excel']}</td></tr><tr><th>785739</th><td>Data Engineer</td><td>Principal Associate, Data Engineer (Remote-Eli...</td><td>Newark, New Jersey, Amerika Serikat</td><td>melalui Recruit.net</td><td>Pekerjaan tetap</td><td>False</td><td>Sudan</td><td>2023-03-12</td><td>False</td><td>False</td><td>Sudan</td><td>None</td><td>NaN</td><td>NaN</td><td>Capital One</td><td>['python', 'go', 'nosql', 'sql', 'mongo', 'she...</td><td>{'cloud': ['aws', 'snowflake', 'azure', 'redsh...</td></tr><tr><th>785740</th><td>Software Engineer</td><td>AWS System Analyst</td><td>India</td><td>melalui Trigyn</td><td>Pekerjaan tetap</td><td>False</td><td>India</td><td>2023-03-13</td><td>False</td><td>False</td><td>India</td><td>None</td><td>NaN</td><td>NaN</td><td>Trigyn</td><td>['aws', 'flow']</td><td>{'cloud': ['aws'], 'other': ['flow']}</td></tr></tbody></table>
<p>785741 rows × 17 columns</p>

sort descending

```python
df_Luke.sort_values(by='salary_year_avg', ascending=False)   # this is equal DESC
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>554784</th><td>Data Scientist</td><td>Data Scientist</td><td>Madison, SD</td><td>via Cooperative Career Center</td><td>Full-time</td><td>False</td><td>Illinois, United States</td><td>2023-05-04</td><td>False</td><td>True</td><td>United States</td><td>year</td><td>960000.0</td><td>NaN</td><td>East River Electric Power Cooperative, Inc.</td><td>['java', 'c++', 'python', 'r']</td><td>{'programming': ['java', 'c++', 'python', 'r']}</td></tr><tr><th>665811</th><td>Senior Data Scientist</td><td>Senior Data Scientist</td><td>Pretoria, South Africa</td><td>via Adzuna</td><td>Full-time</td><td>False</td><td>South Africa</td><td>2023-11-02</td><td>False</td><td>False</td><td>South Africa</td><td>year</td><td>890000.0</td><td>NaN</td><td>MSP Staffing  LTD</td><td>['python', 'sql', 'java', 'c#', 'databricks', ...</td><td>{'cloud': ['databricks', 'azure'], 'libraries'...</td></tr><tr><th>168402</th><td>Data Analyst</td><td>Data Analyst</td><td>Anywhere</td><td>via Y Combinator</td><td>Full-time</td><td>True</td><td>India</td><td>2023-02-20</td><td>True</td><td>False</td><td>India</td><td>year</td><td>650000.0</td><td>NaN</td><td>Mantys</td><td>None</td><td>None</td></tr><tr><th>387378</th><td>Data Scientist</td><td>Geographic Information Systems Analyst - GIS A...</td><td>New York, NY</td><td>via ZipRecruiter</td><td>Full-time</td><td>False</td><td>New York, United States</td><td>2023-12-27</td><td>False</td><td>False</td><td>United States</td><td>year</td><td>585000.0</td><td>NaN</td><td>ReServe</td><td>['excel']</td><td>{'analyst_tools': ['excel']}</td></tr><tr><th>160521</th><td>Data Scientist</td><td>Staff Data Scientist/Quant Researcher</td><td>Anywhere</td><td>via LinkedIn</td><td>Full-time</td><td>True</td><td>Sudan</td><td>2023-08-16</td><td>False</td><td>False</td><td>Sudan</td><td>year</td><td>550000.0</td><td>NaN</td><td>Selby Jennings</td><td>['python', 'sql']</td><td>{'programming': ['python', 'sql']}</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>785736</th><td>Software Engineer</td><td>DevOps Engineer</td><td>Singapura</td><td>melalui Trabajo.org</td><td>Pekerjaan tetap</td><td>False</td><td>Singapore</td><td>2023-03-13</td><td>False</td><td>False</td><td>Singapore</td><td>None</td><td>NaN</td><td>NaN</td><td>CAREERSTAR INTERNATIONAL PTE. LTD.</td><td>['bash', 'python', 'perl', 'linux', 'unix', 'k...</td><td>{'os': ['linux', 'unix'], 'other': ['kubernete...</td></tr><tr><th>785737</th><td>Data Analyst</td><td>CRM Data Analyst</td><td>Bad Rodach, Jerman</td><td>melalui BeBee Deutschland</td><td>Pekerjaan tetap</td><td>False</td><td>Germany</td><td>2023-03-12</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>NaN</td><td>HABA FAMILYGROUP</td><td>['sas', 'sas', 'sql', 'excel']</td><td>{'analyst_tools': ['sas', 'excel'], 'programmi...</td></tr><tr><th>785738</th><td>Business Analyst</td><td>Commercial Analyst - Start Now</td><td>Malaysia</td><td>melalui Ricebowl</td><td>Pekerjaan tetap</td><td>False</td><td>Malaysia</td><td>2023-03-12</td><td>False</td><td>False</td><td>Malaysia</td><td>None</td><td>NaN</td><td>NaN</td><td>Lendlease Corporation</td><td>['powerpoint', 'excel']</td><td>{'analyst_tools': ['powerpoint', 'excel']}</td></tr><tr><th>785739</th><td>Data Engineer</td><td>Principal Associate, Data Engineer (Remote-Eli...</td><td>Newark, New Jersey, Amerika Serikat</td><td>melalui Recruit.net</td><td>Pekerjaan tetap</td><td>False</td><td>Sudan</td><td>2023-03-12</td><td>False</td><td>False</td><td>Sudan</td><td>None</td><td>NaN</td><td>NaN</td><td>Capital One</td><td>['python', 'go', 'nosql', 'sql', 'mongo', 'she...</td><td>{'cloud': ['aws', 'snowflake', 'azure', 'redsh...</td></tr><tr><th>785740</th><td>Software Engineer</td><td>AWS System Analyst</td><td>India</td><td>melalui Trigyn</td><td>Pekerjaan tetap</td><td>False</td><td>India</td><td>2023-03-13</td><td>False</td><td>False</td><td>India</td><td>None</td><td>NaN</td><td>NaN</td><td>Trigyn</td><td>['aws', 'flow']</td><td>{'cloud': ['aws'], 'other': ['flow']}</td></tr></tbody></table>
<p>785741 rows × 17 columns</p>

sort by multiple columns

```python
df_Luke.sort_values(by=['salary_year_avg', 'job_title_short'], ascending=[True, False])
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>665729</th><td>Data Engineer</td><td>Data Engineer - Hadoop</td><td>Brazil</td><td>via LinkedIn</td><td>Full-time</td><td>False</td><td>Brazil</td><td>2023-12-09 10:05:30</td><td>True</td><td>False</td><td>Brazil</td><td>year</td><td>15000.0</td><td>NaN</td><td>Net2Source Inc.</td><td>['java', 'python', 'oracle', 'aws', 'hadoop', ...</td><td>{'cloud': ['oracle', 'aws'], 'libraries': ['ha...</td></tr><tr><th>380187</th><td>Business Analyst</td><td>Operations Analyst</td><td>Anywhere</td><td>via Wellfound</td><td>Full-time</td><td>True</td><td>Bangladesh</td><td>2023-05-16 18:39:05</td><td>False</td><td>False</td><td>Bangladesh</td><td>year</td><td>16500.0</td><td>NaN</td><td>Forward</td><td>None</td><td>None</td></tr><tr><th>130855</th><td>Data Engineer</td><td>Showwcase Elite - Data Engineer</td><td>Anywhere</td><td>via Wellfound</td><td>Full-time</td><td>True</td><td>Australia</td><td>2023-07-07 08:20:46</td><td>False</td><td>False</td><td>Australia</td><td>year</td><td>20000.0</td><td>NaN</td><td>Showwcase</td><td>['go', 'sql', 'python', 'react', 'flutter', 'a...</td><td>{'libraries': ['react', 'flutter', 'airflow'],...</td></tr><tr><th>535260</th><td>Data Engineer</td><td>Lead Data Engineer</td><td>Kansas City, MO</td><td>via Adzuna</td><td>Full-time</td><td>False</td><td>Florida, United States</td><td>2023-02-11 19:12:33</td><td>False</td><td>False</td><td>United States</td><td>year</td><td>23496.0</td><td>NaN</td><td>American Century Investments</td><td>['python', 'java', 'r', 'sas', 'sas', 'mysql',...</td><td>{'analyst_tools': ['sas', 'ssis', 'tableau'], ...</td></tr><tr><th>213687</th><td>Data Engineer</td><td>Data Engineer Jobs In Flipdish for Engineering...</td><td>Karachi, Pakistan</td><td>via Get Daily Fresh Jobs Opportunity</td><td>Full-time</td><td>False</td><td>Pakistan</td><td>2023-09-23 22:28:39</td><td>False</td><td>False</td><td>Pakistan</td><td>year</td><td>24000.0</td><td>NaN</td><td>Flipdish</td><td>['python', 'java', 'scala', 'sql', 'nosql', 'h...</td><td>{'analyst_tools': ['excel'], 'libraries': ['ha...</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>785720</th><td>Business Analyst</td><td>Senior Sales Engineer</td><td>Jenewa, Swiss</td><td>melalui BeBee Schweiz</td><td>Pekerjaan tetap</td><td>False</td><td>Switzerland</td><td>2023-03-12 06:37:25</td><td>False</td><td>False</td><td>Switzerland</td><td>None</td><td>NaN</td><td>NaN</td><td>Snowflake</td><td>['sql', 'snowflake', 'excel']</td><td>{'analyst_tools': ['excel'], 'cloud': ['snowfl...</td></tr><tr><th>785721</th><td>Business Analyst</td><td>IT Business Analyst Data</td><td>Jerman</td><td>melalui Indeed</td><td>Pekerjaan tetap</td><td>False</td><td>Germany</td><td>2023-03-12 06:18:18</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>NaN</td><td>Raisin</td><td>['sql', 'python', 'aws', 'looker', 'tableau', ...</td><td>{'analyst_tools': ['looker', 'tableau', 'splun...</td></tr><tr><th>785722</th><td>Business Analyst</td><td>Business Analytics Training and Internship</td><td>Jerman</td><td>melalui LinkedIn</td><td>None</td><td>False</td><td>Germany</td><td>2023-03-12 06:18:18</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>NaN</td><td>OESON</td><td>['python']</td><td>{'programming': ['python']}</td></tr><tr><th>785734</th><td>Business Analyst</td><td>PreSales Engineer</td><td>Almaty, Kazakhstan</td><td>melalui Melga</td><td>Pekerjaan tetap</td><td>False</td><td>Kazakhstan</td><td>2023-03-12 06:31:13</td><td>False</td><td>False</td><td>Kazakhstan</td><td>None</td><td>NaN</td><td>NaN</td><td>Staff-UP Consulting Group</td><td>['windows']</td><td>{'os': ['windows']}</td></tr><tr><th>785738</th><td>Business Analyst</td><td>Commercial Analyst - Start Now</td><td>Malaysia</td><td>melalui Ricebowl</td><td>Pekerjaan tetap</td><td>False</td><td>Malaysia</td><td>2023-03-12 06:32:36</td><td>False</td><td>False</td><td>Malaysia</td><td>None</td><td>NaN</td><td>NaN</td><td>Lendlease Corporation</td><td>['powerpoint', 'excel']</td><td>{'analyst_tools': ['powerpoint', 'excel']}</td></tr></tbody></table>
<p>785741 rows × 17 columns</p>

```python
df_Luke.sort_values(by=['salary_year_avg', 'job_title_short'], ascending=[False, True])
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>554784</th><td>Data Scientist</td><td>Data Scientist</td><td>Madison, SD</td><td>via Cooperative Career Center</td><td>Full-time</td><td>False</td><td>Illinois, United States</td><td>2023-05-04 19:06:06</td><td>False</td><td>True</td><td>United States</td><td>year</td><td>960000.0</td><td>NaN</td><td>East River Electric Power Cooperative, Inc.</td><td>['java', 'c++', 'python', 'r']</td><td>{'programming': ['java', 'c++', 'python', 'r']}</td></tr><tr><th>665811</th><td>Senior Data Scientist</td><td>Senior Data Scientist</td><td>Pretoria, South Africa</td><td>via Adzuna</td><td>Full-time</td><td>False</td><td>South Africa</td><td>2023-11-02 10:31:43</td><td>False</td><td>False</td><td>South Africa</td><td>year</td><td>890000.0</td><td>NaN</td><td>MSP Staffing  LTD</td><td>['python', 'sql', 'java', 'c#', 'databricks', ...</td><td>{'cloud': ['databricks', 'azure'], 'libraries'...</td></tr><tr><th>168402</th><td>Data Analyst</td><td>Data Analyst</td><td>Anywhere</td><td>via Y Combinator</td><td>Full-time</td><td>True</td><td>India</td><td>2023-02-20 15:13:44</td><td>True</td><td>False</td><td>India</td><td>year</td><td>650000.0</td><td>NaN</td><td>Mantys</td><td>None</td><td>None</td></tr><tr><th>387378</th><td>Data Scientist</td><td>Geographic Information Systems Analyst - GIS A...</td><td>New York, NY</td><td>via ZipRecruiter</td><td>Full-time</td><td>False</td><td>New York, United States</td><td>2023-12-27 18:00:12</td><td>False</td><td>False</td><td>United States</td><td>year</td><td>585000.0</td><td>NaN</td><td>ReServe</td><td>['excel']</td><td>{'analyst_tools': ['excel']}</td></tr><tr><th>160521</th><td>Data Scientist</td><td>Staff Data Scientist/Quant Researcher</td><td>Anywhere</td><td>via LinkedIn</td><td>Full-time</td><td>True</td><td>Sudan</td><td>2023-08-16 16:11:58</td><td>False</td><td>False</td><td>Sudan</td><td>year</td><td>550000.0</td><td>NaN</td><td>Selby Jennings</td><td>['python', 'sql']</td><td>{'programming': ['python', 'sql']}</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>785699</th><td>Software Engineer</td><td>Simulation Engineer</td><td>Prague, Czechia</td><td>via Trabajo.org</td><td>Full-time</td><td>False</td><td>Czechia</td><td>2023-01-16 06:35:30</td><td>False</td><td>False</td><td>Czechia</td><td>None</td><td>NaN</td><td>NaN</td><td>Ricardo Prague s.r.o.</td><td>['powerpoint', 'excel']</td><td>{'analyst_tools': ['powerpoint', 'excel']}</td></tr><tr><th>785716</th><td>Software Engineer</td><td>Application Support Analyst</td><td>India</td><td>melalui BeBee India</td><td>Pekerjaan tetap</td><td>False</td><td>India</td><td>2023-03-13 06:16:31</td><td>False</td><td>False</td><td>India</td><td>None</td><td>NaN</td><td>NaN</td><td>CompuGroup Medical</td><td>['c#', 'sql']</td><td>{'programming': ['c#', 'sql']}</td></tr><tr><th>785733</th><td>Software Engineer</td><td>DevOps Engineer</td><td>Singapura</td><td>melalui Trabajo.org</td><td>Pekerjaan tetap</td><td>False</td><td>Singapore</td><td>2023-03-13 06:16:17</td><td>False</td><td>False</td><td>Singapore</td><td>None</td><td>NaN</td><td>NaN</td><td>Hydra X Pte. Ltd.</td><td>['docker', 'kubernetes']</td><td>{'other': ['docker', 'kubernetes']}</td></tr><tr><th>785736</th><td>Software Engineer</td><td>DevOps Engineer</td><td>Singapura</td><td>melalui Trabajo.org</td><td>Pekerjaan tetap</td><td>False</td><td>Singapore</td><td>2023-03-13 06:16:16</td><td>False</td><td>False</td><td>Singapore</td><td>None</td><td>NaN</td><td>NaN</td><td>CAREERSTAR INTERNATIONAL PTE. LTD.</td><td>['bash', 'python', 'perl', 'linux', 'unix', 'k...</td><td>{'os': ['linux', 'unix'], 'other': ['kubernete...</td></tr><tr><th>785740</th><td>Software Engineer</td><td>AWS System Analyst</td><td>India</td><td>melalui Trigyn</td><td>Pekerjaan tetap</td><td>False</td><td>India</td><td>2023-03-13 06:16:31</td><td>False</td><td>False</td><td>India</td><td>None</td><td>NaN</td><td>NaN</td><td>Trigyn</td><td>['aws', 'flow']</td><td>{'cloud': ['aws'], 'other': ['flow']}</td></tr></tbody></table>
<p>785741 rows × 17 columns</p>

#### 12.5 Add new column

If you want to create a column you'll need to use the df['column_name'] syntax.

Here we are creating a new column called 'Is Data Analyst' and saying if the column job_title_short is equal to 'Data Analyst' then then return 1 if not, return 0. It does this by using astype(int).

```python
df_Luke["Is Data Analyst"] = (df_Luke["job_title_short"] == "Data Analyst").astype(bool)
df_Luke
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th><th>Is Data Analyst</th></tr></thead><tbody><tr><th>0</th><td>Senior Data Engineer</td><td>Senior Clinical Data Engineer / Principal Clin...</td><td>Watertown, CT</td><td>via Work Nearby</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-06-16</td><td>False</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>NaN</td><td>Boehringer Ingelheim</td><td>None</td><td>None</td><td>False</td></tr><tr><th>1</th><td>Data Analyst</td><td>Data Analyst</td><td>Guadalajara, Jalisco, Mexico</td><td>via BeBee México</td><td>Full-time</td><td>False</td><td>Mexico</td><td>2023-01-14</td><td>False</td><td>False</td><td>Mexico</td><td>None</td><td>NaN</td><td>NaN</td><td>Hewlett Packard Enterprise</td><td>['r', 'python', 'sql', 'nosql', 'power bi', 't...</td><td>{'analyst_tools': ['power bi', 'tableau'], 'pr...</td><td>True</td></tr><tr><th>2</th><td>Data Engineer</td><td>Data Engineer/Scientist/Analyst, Mid or Senior...</td><td>Berlin, Germany</td><td>via LinkedIn</td><td>Full-time</td><td>False</td><td>Germany</td><td>2023-10-10</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>NaN</td><td>ALPHA Augmented Services</td><td>['python', 'sql', 'c#', 'azure', 'airflow', 'd...</td><td>{'analyst_tools': ['dax'], 'cloud': ['azure'],...</td><td>False</td></tr><tr><th>3</th><td>Data Engineer</td><td>LEAD ENGINEER - PRINCIPAL ANALYST - PRINCIPAL ...</td><td>San Antonio, TX</td><td>via Diversity.com</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-07-04</td><td>True</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>NaN</td><td>Southwest Research Institute</td><td>['python', 'c++', 'java', 'matlab', 'aws', 'te...</td><td>{'cloud': ['aws'], 'libraries': ['tensorflow',...</td><td>False</td></tr><tr><th>4</th><td>Data Engineer</td><td>Data Engineer- Sr Jobs</td><td>Washington, DC</td><td>via Clearance Jobs</td><td>Full-time</td><td>False</td><td>Sudan</td><td>2023-08-07</td><td>False</td><td>False</td><td>Sudan</td><td>None</td><td>NaN</td><td>NaN</td><td>Kristina Daniel</td><td>['bash', 'python', 'oracle', 'aws', 'ansible',...</td><td>{'cloud': ['oracle', 'aws'], 'other': ['ansibl...</td><td>False</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>785736</th><td>Software Engineer</td><td>DevOps Engineer</td><td>Singapura</td><td>melalui Trabajo.org</td><td>Pekerjaan tetap</td><td>False</td><td>Singapore</td><td>2023-03-13</td><td>False</td><td>False</td><td>Singapore</td><td>None</td><td>NaN</td><td>NaN</td><td>CAREERSTAR INTERNATIONAL PTE. LTD.</td><td>['bash', 'python', 'perl', 'linux', 'unix', 'k...</td><td>{'os': ['linux', 'unix'], 'other': ['kubernete...</td><td>False</td></tr><tr><th>785737</th><td>Data Analyst</td><td>CRM Data Analyst</td><td>Bad Rodach, Jerman</td><td>melalui BeBee Deutschland</td><td>Pekerjaan tetap</td><td>False</td><td>Germany</td><td>2023-03-12</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>NaN</td><td>HABA FAMILYGROUP</td><td>['sas', 'sas', 'sql', 'excel']</td><td>{'analyst_tools': ['sas', 'excel'], 'programmi...</td><td>True</td></tr><tr><th>785738</th><td>Business Analyst</td><td>Commercial Analyst - Start Now</td><td>Malaysia</td><td>melalui Ricebowl</td><td>Pekerjaan tetap</td><td>False</td><td>Malaysia</td><td>2023-03-12</td><td>False</td><td>False</td><td>Malaysia</td><td>None</td><td>NaN</td><td>NaN</td><td>Lendlease Corporation</td><td>['powerpoint', 'excel']</td><td>{'analyst_tools': ['powerpoint', 'excel']}</td><td>False</td></tr><tr><th>785739</th><td>Data Engineer</td><td>Principal Associate, Data Engineer (Remote-Eli...</td><td>Newark, New Jersey, Amerika Serikat</td><td>melalui Recruit.net</td><td>Pekerjaan tetap</td><td>False</td><td>Sudan</td><td>2023-03-12</td><td>False</td><td>False</td><td>Sudan</td><td>None</td><td>NaN</td><td>NaN</td><td>Capital One</td><td>['python', 'go', 'nosql', 'sql', 'mongo', 'she...</td><td>{'cloud': ['aws', 'snowflake', 'azure', 'redsh...</td><td>False</td></tr><tr><th>785740</th><td>Software Engineer</td><td>AWS System Analyst</td><td>India</td><td>melalui Trigyn</td><td>Pekerjaan tetap</td><td>False</td><td>India</td><td>2023-03-13</td><td>False</td><td>False</td><td>India</td><td>None</td><td>NaN</td><td>NaN</td><td>Trigyn</td><td>['aws', 'flow']</td><td>{'cloud': ['aws'], 'other': ['flow']}</td><td>False</td></tr></tbody></table>
<p>785741 rows × 18 columns</p>

##### Add new column — `Data.csv`

```python
df["Category2"] = df["Category"] +  " - " +df["Product"]
```

```python
df
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th><th>Category2</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.00</td><td>2025-01-04</td><td>Debit Card</td><td>Mobile App</td><td>Fashion - Sneakers</td></tr><tr><th>1</th><td>ORD-1002</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Sneakers</td><td>Fashion</td><td>2.0</td><td>65.0</td><td>0.00</td><td>2025-01-06</td><td>Cash on Delivery</td><td>Marketplace</td><td>Fashion - Sneakers</td></tr><tr><th>2</th><td>ORD-1003</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Vacuum Cleaner</td><td>Home &amp; Kitchen</td><td>5.0</td><td>130.0</td><td>0.10</td><td>2025-01-10</td><td>Debit Card</td><td>Mobile App</td><td>Home &amp; Kitchen - Vacuum Cleaner</td></tr><tr><th>3</th><td>ORD-1004</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Blender</td><td>Home &amp; Kitchen</td><td>3.0</td><td>45.0</td><td>0.15</td><td>2025-01-10</td><td>Mobile Wallet</td><td>Website</td><td>Home &amp; Kitchen - Blender</td></tr><tr><th>4</th><td>ORD-1005</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Blender</td><td>Home &amp; Kitchen</td><td>2.0</td><td>45.0</td><td>0.00</td><td>2025-01-10</td><td>Debit Card</td><td>Website</td><td>Home &amp; Kitchen - Blender</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>175</th><td>ORD-1176</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Sneakers</td><td>Fashion</td><td>4.0</td><td>65.0</td><td>0.00</td><td>2025-12-23</td><td>Credit Card</td><td>Website</td><td>Fashion - Sneakers</td></tr><tr><th>176</th><td>ORD-1177</td><td>CUST-010</td><td>Karim Salah</td><td>Alexandria</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.15</td><td>2025-12-23</td><td>NaN</td><td>Mobile App</td><td>Fashion - Sneakers</td></tr><tr><th>177</th><td>ORD-1178</td><td>CUST-011</td><td>Mariam Ezz</td><td>Alexandria</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>3.0</td><td>110.0</td><td>0.00</td><td>2025-12-25</td><td>Debit Card</td><td>Website</td><td>Home &amp; Kitchen - Air Fryer</td></tr><tr><th>178</th><td>ORD-1179</td><td>CUST-003</td><td>Omar Khaled</td><td>Aswan</td><td>T-Shirt</td><td>Fashion</td><td>1.0</td><td>18.0</td><td>0.05</td><td>2025-12-25</td><td>Credit Card</td><td>Marketplace</td><td>Fashion - T-Shirt</td></tr><tr><th>179</th><td>ORD-1180</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>T-Shirt</td><td>Fashion</td><td>5.0</td><td>18.0</td><td>0.00</td><td>2025-12-30</td><td>Debit Card</td><td>Website</td><td>Fashion - T-Shirt</td></tr></tbody></table>
<p>180 rows × 13 columns</p>

#### 12.6 Dropping Data

- Use drop() if you want to drop (delete) either a column or row in your database.

The syntax is:

- Drop column: df.drop('column_name, axis = 1)
- Drop row: df.drop(index_name, axis = 0)

If you wanted to drop multiple rows you would have the syntax:

- Drop multiple columns: df.drop(['column_name1', 'column_name2'], axis=1)
- Drop multiple rows: df.drop([index_name1, index_name2], axis=0)

```python
df_Luke.drop("Is Data Analyst", axis=1)                 # remove column
df_Luke.head()
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th><th>Is Data Analyst</th></tr></thead><tbody><tr><th>0</th><td>Senior Data Engineer</td><td>Senior Clinical Data Engineer / Principal Clin...</td><td>Watertown, CT</td><td>via Work Nearby</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-06-16</td><td>False</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>NaN</td><td>Boehringer Ingelheim</td><td>None</td><td>None</td><td>False</td></tr><tr><th>1</th><td>Data Analyst</td><td>Data Analyst</td><td>Guadalajara, Jalisco, Mexico</td><td>via BeBee México</td><td>Full-time</td><td>False</td><td>Mexico</td><td>2023-01-14</td><td>False</td><td>False</td><td>Mexico</td><td>None</td><td>NaN</td><td>NaN</td><td>Hewlett Packard Enterprise</td><td>['r', 'python', 'sql', 'nosql', 'power bi', 't...</td><td>{'analyst_tools': ['power bi', 'tableau'], 'pr...</td><td>True</td></tr><tr><th>2</th><td>Data Engineer</td><td>Data Engineer/Scientist/Analyst, Mid or Senior...</td><td>Berlin, Germany</td><td>via LinkedIn</td><td>Full-time</td><td>False</td><td>Germany</td><td>2023-10-10</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>NaN</td><td>ALPHA Augmented Services</td><td>['python', 'sql', 'c#', 'azure', 'airflow', 'd...</td><td>{'analyst_tools': ['dax'], 'cloud': ['azure'],...</td><td>False</td></tr><tr><th>3</th><td>Data Engineer</td><td>LEAD ENGINEER - PRINCIPAL ANALYST - PRINCIPAL ...</td><td>San Antonio, TX</td><td>via Diversity.com</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-07-04</td><td>True</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>NaN</td><td>Southwest Research Institute</td><td>['python', 'c++', 'java', 'matlab', 'aws', 'te...</td><td>{'cloud': ['aws'], 'libraries': ['tensorflow',...</td><td>False</td></tr><tr><th>4</th><td>Data Engineer</td><td>Data Engineer- Sr Jobs</td><td>Washington, DC</td><td>via Clearance Jobs</td><td>Full-time</td><td>False</td><td>Sudan</td><td>2023-08-07</td><td>False</td><td>False</td><td>Sudan</td><td>None</td><td>NaN</td><td>NaN</td><td>Kristina Daniel</td><td>['bash', 'python', 'oracle', 'aws', 'ansible',...</td><td>{'cloud': ['oracle', 'aws'], 'other': ['ansibl...</td><td>False</td></tr></tbody></table>

```python
# df_Luke.drop(0, axis=0)                             # remove row
# df_Luke.head()
```

```python
df_Luke.drop("salary_hour_avg", axis=1, inplace=True)
df_Luke.head()
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th><th>Is Data Analyst</th></tr></thead><tbody><tr><th>0</th><td>Senior Data Engineer</td><td>Senior Clinical Data Engineer / Principal Clin...</td><td>Watertown, CT</td><td>via Work Nearby</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-06-16</td><td>False</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>Boehringer Ingelheim</td><td>None</td><td>None</td><td>False</td></tr><tr><th>1</th><td>Data Analyst</td><td>Data Analyst</td><td>Guadalajara, Jalisco, Mexico</td><td>via BeBee México</td><td>Full-time</td><td>False</td><td>Mexico</td><td>2023-01-14</td><td>False</td><td>False</td><td>Mexico</td><td>None</td><td>NaN</td><td>Hewlett Packard Enterprise</td><td>['r', 'python', 'sql', 'nosql', 'power bi', 't...</td><td>{'analyst_tools': ['power bi', 'tableau'], 'pr...</td><td>True</td></tr><tr><th>2</th><td>Data Engineer</td><td>Data Engineer/Scientist/Analyst, Mid or Senior...</td><td>Berlin, Germany</td><td>via LinkedIn</td><td>Full-time</td><td>False</td><td>Germany</td><td>2023-10-10</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>ALPHA Augmented Services</td><td>['python', 'sql', 'c#', 'azure', 'airflow', 'd...</td><td>{'analyst_tools': ['dax'], 'cloud': ['azure'],...</td><td>False</td></tr><tr><th>3</th><td>Data Engineer</td><td>LEAD ENGINEER - PRINCIPAL ANALYST - PRINCIPAL ...</td><td>San Antonio, TX</td><td>via Diversity.com</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-07-04</td><td>True</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>Southwest Research Institute</td><td>['python', 'c++', 'java', 'matlab', 'aws', 'te...</td><td>{'cloud': ['aws'], 'libraries': ['tensorflow',...</td><td>False</td></tr><tr><th>4</th><td>Data Engineer</td><td>Data Engineer- Sr Jobs</td><td>Washington, DC</td><td>via Clearance Jobs</td><td>Full-time</td><td>False</td><td>Sudan</td><td>2023-08-07</td><td>False</td><td>False</td><td>Sudan</td><td>None</td><td>NaN</td><td>Kristina Daniel</td><td>['bash', 'python', 'oracle', 'aws', 'ansible',...</td><td>{'cloud': ['oracle', 'aws'], 'other': ['ansibl...</td><td>False</td></tr></tbody></table>

```python
df_Luke.info()
```

**Output:**

```text
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 785741 entries, 0 to 785740
Data columns (total 17 columns):
 #   Column                 Non-Null Count   Dtype         
---  ------                 --------------   -----         
 0   job_title_short        785741 non-null  object        
 1   job_title              785740 non-null  object        
 2   job_location           784696 non-null  object        
 3   job_via                785733 non-null  object        
 4   job_schedule_type      773074 non-null  object        
 5   job_work_from_home     785741 non-null  bool          
 6   search_location        785741 non-null  object        
 7   job_posted_date        785741 non-null  datetime64[ns]
 8   job_no_degree_mention  785741 non-null  bool          
 9   job_health_insurance   785741 non-null  bool          
 10  job_country            785692 non-null  object        
 11  salary_rate            33067 non-null   object        
 12  salary_year_avg        22003 non-null   float64       
 13  company_name           785723 non-null  object        
 14  job_skills             668704 non-null  object        
 15  job_type_skills        668704 non-null  object        
 16  Is Data Analyst        785741 non-null  bool          
dtypes: bool(4), datetime64[ns](1), float64(1), object(11)
memory usage: 80.9+ MB
```

##### Dropping Data — `Data.csv`

```python
df.drop(columns=["Category2"], inplace=True)
```

```python
df
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>CUST-039</td><td>Rawan Taha</td><td>NaN</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.00</td><td>2025-01-04</td><td>Debit Card</td><td>Mobile App</td></tr><tr><th>1</th><td>ORD-1002</td><td>CUST-013</td><td>Rana Gamal</td><td>Giza</td><td>Sneakers</td><td>Fashion</td><td>2.0</td><td>65.0</td><td>0.00</td><td>2025-01-06</td><td>Cash on Delivery</td><td>Marketplace</td></tr><tr><th>2</th><td>ORD-1003</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Vacuum Cleaner</td><td>Home &amp; Kitchen</td><td>5.0</td><td>130.0</td><td>0.10</td><td>2025-01-10</td><td>Debit Card</td><td>Mobile App</td></tr><tr><th>3</th><td>ORD-1004</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Blender</td><td>Home &amp; Kitchen</td><td>3.0</td><td>45.0</td><td>0.15</td><td>2025-01-10</td><td>Mobile Wallet</td><td>Website</td></tr><tr><th>4</th><td>ORD-1005</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Blender</td><td>Home &amp; Kitchen</td><td>2.0</td><td>45.0</td><td>0.00</td><td>2025-01-10</td><td>Debit Card</td><td>Website</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>175</th><td>ORD-1176</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Sneakers</td><td>Fashion</td><td>4.0</td><td>65.0</td><td>0.00</td><td>2025-12-23</td><td>Credit Card</td><td>Website</td></tr><tr><th>176</th><td>ORD-1177</td><td>CUST-010</td><td>Karim Salah</td><td>Alexandria</td><td>Sneakers</td><td>Fashion</td><td>1.0</td><td>65.0</td><td>0.15</td><td>2025-12-23</td><td>NaN</td><td>Mobile App</td></tr><tr><th>177</th><td>ORD-1178</td><td>CUST-011</td><td>Mariam Ezz</td><td>Alexandria</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>3.0</td><td>110.0</td><td>0.00</td><td>2025-12-25</td><td>Debit Card</td><td>Website</td></tr><tr><th>178</th><td>ORD-1179</td><td>CUST-003</td><td>Omar Khaled</td><td>Aswan</td><td>T-Shirt</td><td>Fashion</td><td>1.0</td><td>18.0</td><td>0.05</td><td>2025-12-25</td><td>Credit Card</td><td>Marketplace</td></tr><tr><th>179</th><td>ORD-1180</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>T-Shirt</td><td>Fashion</td><td>5.0</td><td>18.0</td><td>0.00</td><td>2025-12-30</td><td>Debit Card</td><td>Website</td></tr></tbody></table>
<p>180 rows × 12 columns</p>

```python
# df = df.drop(columns=["Category2"])
df.drop(columns=["Category2"], inplace=True)
```

## 13. Aggregate Functions

Aggregate functions :-

 Reduce a set of values into a single summary value used to summarize and analyze data often
 used with the groupby() function

#### 13.1 Whole DataFrame (table)

|Function| Purpose| note |
|---|-------|----------
|.mean() | average  | used only with numeric values|
|.median() | Median of values | used  with all data types |
|.mode() | Mode of the values | used  with all data types |
|.sum()  | sum values | used only with numeric values|
|.min()  | minimum value | used only with numeric values|
|.max()  | maximum value | used only with numeric values|
|.count()| count rows | used  with all data types|
|.idxmin() - idxmax() | Indexes of minimum/Maximum value|only with numeric values|

```python
print(df_Luke.mean(numeric_only=True))
print("\n")
print(df_Luke.sum(numeric_only=True))
print("\n")
print(df_Luke.min(numeric_only=True))
print("\n")
print(df_Luke.max(numeric_only=True))
print("\n")
print(df_Luke.count())
print("\n")
print(df_Luke.idxmin(numeric_only=True))
print("\n")
print(df_Luke.idxmax(numeric_only=True))
```

**Output:**

<details open>
<summary>Output log</summary>

```text
job_work_from_home            0.088518
job_no_degree_mention         0.306432
job_health_insurance          0.110083
salary_year_avg          123286.274072
salary_hour_avg              47.016598
dtype: float64


job_work_from_home       6.955200e+04
job_no_degree_mention    2.407760e+05
job_health_insurance     8.649700e+04
salary_year_avg          2.712668e+09
salary_hour_avg          5.012910e+05
dtype: float64


job_work_from_home         False
job_no_degree_mention      False
job_health_insurance       False
salary_year_avg          15000.0
salary_hour_avg              8.0
dtype: object


job_work_from_home           True
job_no_degree_mention        True
job_health_insurance         True
salary_year_avg          960000.0
salary_hour_avg             391.0
dtype: object


job_title_short          785741
job_title                785740
job_location             784696
job_via                  785733
job_schedule_type        773074
job_work_from_home       785741
search_location          785741
job_posted_date          785741
job_no_degree_mention    785741
job_health_insurance     785741
job_country              785692
salary_rate               33067
salary_year_avg           22003
salary_hour_avg           10662
company_name             785723
job_skills               668704
job_type_skills          668704
dtype: int64


job_work_from_home            0
job_no_degree_mention         0
job_health_insurance          0
salary_year_avg          665729
salary_hour_avg           88185
dtype: int64


job_work_from_home            5
job_no_degree_mention         3
job_health_insurance         11
salary_year_avg          554784
salary_hour_avg          704828
dtype: int64
```

</details>

#### 13.2 Single Column

```
df[column].func()
```

  

-> return a single value from the selected column

df['column'].mean()

df['column'].min()

df['column'].max()

df['column'].sum()

df['column'].count()

df['column'].idxmin()

df['column'].idxmax()

df['column'].median()

df['column'].mode()

```python
print(df_Luke['salary_year_avg'].mean())
```

**Output:**

```text
123286.27407182401
```

```python
print(df_Luke['salary_year_avg'].median())
```

**Output:**

```text
115000.0
```

```python
print(df_Luke['salary_year_avg'].mode())
```

**Output:**

```text
0    90000.0
Name: salary_year_avg, dtype: float64
```

```python
print(df_Luke['salary_year_avg'].sum())
```

**Output:**

```text
2712667888.4023438
```

```python
print(df_Luke['salary_year_avg'].min())
```

**Output:**

```text
15000.0
```

```python
print(df_Luke['salary_year_avg'].max())
```

**Output:**

```text
960000.0
```

```python
print(df_Luke['salary_year_avg'].count())
```

**Output:**

```text
22003
```

```python
print(df_Luke['salary_year_avg'].idxmin())
```

**Output:**

```text
665729
```

```python
print(df_Luke['salary_year_avg'].idxmax())
```

**Output:**

```text
554784
```

#### 13.3 value_counts()

series.value_counts()

- Counts of unique values for a Series (aka a column)
Typically used for counting unique occurrences within a single column.
It's not applicable to an entire DataFrame without specifying a column.
Depending on the method, you can apply it directly to a DataFrame or a Series.

```python
df_Luke['job_title_short'].value_counts()
```

**Output:**

<table><thead><tr><th></th><th>count</th></tr><tr><th>job_title_short</th><th></th></tr></thead><tbody><tr><th>Data Analyst</th><td>196075</td></tr><tr><th>Data Engineer</th><td>186241</td></tr><tr><th>Data Scientist</th><td>172286</td></tr><tr><th>Business Analyst</th><td>49063</td></tr><tr><th>Software Engineer</th><td>44929</td></tr><tr><th>Senior Data Engineer</th><td>44563</td></tr><tr><th>Senior Data Scientist</th><td>36957</td></tr><tr><th>Senior Data Analyst</th><td>29216</td></tr><tr><th>Machine Learning Engineer</th><td>14080</td></tr><tr><th>Cloud Engineer</th><td>12331</td></tr></tbody></table>

```python
df_Luke['job_country'].value_counts()
```

**Output:**

<table><thead><tr><th></th><th>count</th></tr><tr><th>job_country</th><th></th></tr></thead><tbody><tr><th>United States</th><td>206292</td></tr><tr><th>India</th><td>51088</td></tr><tr><th>United Kingdom</th><td>40375</td></tr><tr><th>France</th><td>39922</td></tr><tr><th>Germany</th><td>27694</td></tr><tr><th>...</th><td>...</td></tr><tr><th>Guinea</th><td>4</td></tr><tr><th>Lesotho</th><td>3</td></tr><tr><th>Mauritania</th><td>3</td></tr><tr><th>Bhutan</th><td>3</td></tr><tr><th>Maldives</th><td>2</td></tr></tbody></table>
<p>160 rows × 1 columns</p>

## 14. GroupBy

`groupby()` is used to split data into groups, apply calculations to each group, and combine the results.

This process is known as **Split – Apply – Combine**.

#### 14.1 Group DataFrame

```python
df_Luke
```

**Output:**

<table><thead><tr><th></th><th>job_title_short</th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr></thead><tbody><tr><th>0</th><td>Senior Data Engineer</td><td>Senior Clinical Data Engineer / Principal Clin...</td><td>Watertown, CT</td><td>via Work Nearby</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-06-16 13:44:15</td><td>False</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>NaN</td><td>Boehringer Ingelheim</td><td>None</td><td>None</td></tr><tr><th>1</th><td>Data Analyst</td><td>Data Analyst</td><td>Guadalajara, Jalisco, Mexico</td><td>via BeBee México</td><td>Full-time</td><td>False</td><td>Mexico</td><td>2023-01-14 13:18:07</td><td>False</td><td>False</td><td>Mexico</td><td>None</td><td>NaN</td><td>NaN</td><td>Hewlett Packard Enterprise</td><td>['r', 'python', 'sql', 'nosql', 'power bi', 't...</td><td>{'analyst_tools': ['power bi', 'tableau'], 'pr...</td></tr><tr><th>2</th><td>Data Engineer</td><td>Data Engineer/Scientist/Analyst, Mid or Senior...</td><td>Berlin, Germany</td><td>via LinkedIn</td><td>Full-time</td><td>False</td><td>Germany</td><td>2023-10-10 13:14:55</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>NaN</td><td>ALPHA Augmented Services</td><td>['python', 'sql', 'c#', 'azure', 'airflow', 'd...</td><td>{'analyst_tools': ['dax'], 'cloud': ['azure'],...</td></tr><tr><th>3</th><td>Data Engineer</td><td>LEAD ENGINEER - PRINCIPAL ANALYST - PRINCIPAL ...</td><td>San Antonio, TX</td><td>via Diversity.com</td><td>Full-time</td><td>False</td><td>Texas, United States</td><td>2023-07-04 13:01:41</td><td>True</td><td>False</td><td>United States</td><td>None</td><td>NaN</td><td>NaN</td><td>Southwest Research Institute</td><td>['python', 'c++', 'java', 'matlab', 'aws', 'te...</td><td>{'cloud': ['aws'], 'libraries': ['tensorflow',...</td></tr><tr><th>4</th><td>Data Engineer</td><td>Data Engineer- Sr Jobs</td><td>Washington, DC</td><td>via Clearance Jobs</td><td>Full-time</td><td>False</td><td>Sudan</td><td>2023-08-07 14:29:36</td><td>False</td><td>False</td><td>Sudan</td><td>None</td><td>NaN</td><td>NaN</td><td>Kristina Daniel</td><td>['bash', 'python', 'oracle', 'aws', 'ansible',...</td><td>{'cloud': ['oracle', 'aws'], 'other': ['ansibl...</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>785736</th><td>Software Engineer</td><td>DevOps Engineer</td><td>Singapura</td><td>melalui Trabajo.org</td><td>Pekerjaan tetap</td><td>False</td><td>Singapore</td><td>2023-03-13 06:16:16</td><td>False</td><td>False</td><td>Singapore</td><td>None</td><td>NaN</td><td>NaN</td><td>CAREERSTAR INTERNATIONAL PTE. LTD.</td><td>['bash', 'python', 'perl', 'linux', 'unix', 'k...</td><td>{'os': ['linux', 'unix'], 'other': ['kubernete...</td></tr><tr><th>785737</th><td>Data Analyst</td><td>CRM Data Analyst</td><td>Bad Rodach, Jerman</td><td>melalui BeBee Deutschland</td><td>Pekerjaan tetap</td><td>False</td><td>Germany</td><td>2023-03-12 06:18:18</td><td>False</td><td>False</td><td>Germany</td><td>None</td><td>NaN</td><td>NaN</td><td>HABA FAMILYGROUP</td><td>['sas', 'sas', 'sql', 'excel']</td><td>{'analyst_tools': ['sas', 'excel'], 'programmi...</td></tr><tr><th>785738</th><td>Business Analyst</td><td>Commercial Analyst - Start Now</td><td>Malaysia</td><td>melalui Ricebowl</td><td>Pekerjaan tetap</td><td>False</td><td>Malaysia</td><td>2023-03-12 06:32:36</td><td>False</td><td>False</td><td>Malaysia</td><td>None</td><td>NaN</td><td>NaN</td><td>Lendlease Corporation</td><td>['powerpoint', 'excel']</td><td>{'analyst_tools': ['powerpoint', 'excel']}</td></tr><tr><th>785739</th><td>Data Engineer</td><td>Principal Associate, Data Engineer (Remote-Eli...</td><td>Newark, New Jersey, Amerika Serikat</td><td>melalui Recruit.net</td><td>Pekerjaan tetap</td><td>False</td><td>Sudan</td><td>2023-03-12 06:32:15</td><td>False</td><td>False</td><td>Sudan</td><td>None</td><td>NaN</td><td>NaN</td><td>Capital One</td><td>['python', 'go', 'nosql', 'sql', 'mongo', 'she...</td><td>{'cloud': ['aws', 'snowflake', 'azure', 'redsh...</td></tr><tr><th>785740</th><td>Software Engineer</td><td>AWS System Analyst</td><td>India</td><td>melalui Trigyn</td><td>Pekerjaan tetap</td><td>False</td><td>India</td><td>2023-03-13 06:16:31</td><td>False</td><td>False</td><td>India</td><td>None</td><td>NaN</td><td>NaN</td><td>Trigyn</td><td>['aws', 'flow']</td><td>{'cloud': ['aws'], 'other': ['flow']}</td></tr></tbody></table>
<p>785741 rows × 17 columns</p>

```python
df_Luke.columns
```

**Output:**

```text
Index(['job_title_short', 'job_title', 'job_location', 'job_via',
       'job_schedule_type', 'job_work_from_home', 'search_location',
       'job_posted_date', 'job_no_degree_mention', 'job_health_insurance',
       'job_country', 'salary_rate', 'salary_year_avg', 'salary_hour_avg',
       'company_name', 'job_skills', 'job_type_skills'],
      dtype='object')
```

```python
df_Luke.groupby('job_title_short').count()
```

**Output:**

<table><thead><tr><th></th><th>job_title</th><th>job_location</th><th>job_via</th><th>job_schedule_type</th><th>job_work_from_home</th><th>search_location</th><th>job_posted_date</th><th>job_no_degree_mention</th><th>job_health_insurance</th><th>job_country</th><th>salary_rate</th><th>salary_year_avg</th><th>salary_hour_avg</th><th>company_name</th><th>job_skills</th><th>job_type_skills</th></tr><tr><th>job_title_short</th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><th>Business Analyst</th><td>49063</td><td>48991</td><td>49063</td><td>47812</td><td>49063</td><td>49063</td><td>49063</td><td>49063</td><td>49063</td><td>49057</td><td>1024</td><td>610</td><td>388</td><td>49063</td><td>36755</td><td>36755</td></tr><tr><th>Cloud Engineer</th><td>12331</td><td>12322</td><td>12331</td><td>12180</td><td>12331</td><td>12331</td><td>12331</td><td>12331</td><td>12331</td><td>12329</td><td>91</td><td>65</td><td>21</td><td>12331</td><td>8969</td><td>8969</td></tr><tr><th>Data Analyst</th><td>196075</td><td>195801</td><td>196067</td><td>191475</td><td>196075</td><td>196075</td><td>196075</td><td>196075</td><td>196075</td><td>196067</td><td>9746</td><td>5451</td><td>4138</td><td>196070</td><td>159394</td><td>159394</td></tr><tr><th>Data Engineer</th><td>186240</td><td>186005</td><td>186241</td><td>183591</td><td>186241</td><td>186241</td><td>186241</td><td>186241</td><td>186241</td><td>186237</td><td>6847</td><td>4500</td><td>2277</td><td>186236</td><td>169362</td><td>169362</td></tr><tr><th>Data Scientist</th><td>172286</td><td>172072</td><td>172286</td><td>170158</td><td>172286</td><td>172286</td><td>172286</td><td>172286</td><td>172286</td><td>172281</td><td>8589</td><td>5922</td><td>2581</td><td>172281</td><td>145807</td><td>145807</td></tr><tr><th>Machine Learning Engineer</th><td>14080</td><td>14061</td><td>14080</td><td>13890</td><td>14080</td><td>14080</td><td>14080</td><td>14080</td><td>14080</td><td>14078</td><td>637</td><td>576</td><td>46</td><td>14080</td><td>12171</td><td>12171</td></tr><tr><th>Senior Data Analyst</th><td>29216</td><td>29169</td><td>29216</td><td>28708</td><td>29216</td><td>29216</td><td>29216</td><td>29216</td><td>29216</td><td>29214</td><td>1492</td><td>1131</td><td>353</td><td>29216</td><td>24870</td><td>24870</td></tr><tr><th>Senior Data Engineer</th><td>44563</td><td>44483</td><td>44563</td><td>44098</td><td>44563</td><td>44563</td><td>44563</td><td>44563</td><td>44563</td><td>44561</td><td>2033</td><td>1591</td><td>429</td><td>44563</td><td>41632</td><td>41632</td></tr><tr><th>Senior Data Scientist</th><td>36957</td><td>36901</td><td>36957</td><td>36700</td><td>36957</td><td>36957</td><td>36957</td><td>36957</td><td>36957</td><td>36956</td><td>2021</td><td>1690</td><td>325</td><td>36957</td><td>32076</td><td>32076</td></tr><tr><th>Software Engineer</th><td>44929</td><td>44891</td><td>44929</td><td>44462</td><td>44929</td><td>44929</td><td>44929</td><td>44929</td><td>44929</td><td>44912</td><td>587</td><td>467</td><td>104</td><td>44926</td><td>37668</td><td>37668</td></tr></tbody></table>

```python
df_Luke.groupby('job_country')['salary_year_avg'].max()
```

**Output:**

<table><thead><tr><th></th><th>salary_year_avg</th></tr><tr><th>job_country</th><th></th></tr></thead><tbody><tr><th>Afghanistan</th><td>NaN</td></tr><tr><th>Albania</th><td>157500.0</td></tr><tr><th>Algeria</th><td>45000.0</td></tr><tr><th>Angola</th><td>NaN</td></tr><tr><th>Argentina</th><td>222000.0</td></tr><tr><th>...</th><td>...</td></tr><tr><th>Venezuela</th><td>NaN</td></tr><tr><th>Vietnam</th><td>200000.0</td></tr><tr><th>Yemen</th><td>NaN</td></tr><tr><th>Zambia</th><td>90670.0</td></tr><tr><th>Zimbabwe</th><td>90670.0</td></tr></tbody></table>
<p>160 rows × 1 columns</p>

```python
df_Luke.groupby('job_title_short')['salary_year_avg'].median()
```

**Output:**

<table><thead><tr><th></th><th>salary_year_avg</th></tr><tr><th>job_title_short</th><th></th></tr></thead><tbody><tr><th>Business Analyst</th><td>85000.0</td></tr><tr><th>Cloud Engineer</th><td>90000.0</td></tr><tr><th>Data Analyst</th><td>90000.0</td></tr><tr><th>Data Engineer</th><td>125000.0</td></tr><tr><th>Data Scientist</th><td>127500.0</td></tr><tr><th>Machine Learning Engineer</th><td>106415.0</td></tr><tr><th>Senior Data Analyst</th><td>111175.0</td></tr><tr><th>Senior Data Engineer</th><td>147500.0</td></tr><tr><th>Senior Data Scientist</th><td>155500.0</td></tr><tr><th>Software Engineer</th><td>99150.0</td></tr></tbody></table>

#### 14.2 Create a Revenue Column

```python
g = df.groupby("Category")
g
```

**Output:**

```text
<pandas.core.groupby.generic.DataFrameGroupBy object at 0x7e95a1d06fd0>
```

```python
g.get_group("Books")
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Order_Date</th><th>Payment_Method</th><th>Sales_Channel</th><th>Year</th><th>Order_Year</th><th>Order_Month</th><th>Order_Day</th><th>Month_Name</th><th>Day_Name</th></tr></thead><tbody><tr><th>7</th><td>ORD-1008</td><td>CUST-039</td><td>Rawan Taha</td><td>Cairo</td><td>Textbook</td><td>Books</td><td>2.0</td><td>35.0</td><td>0.10</td><td>2025-01-18</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>1.0</td><td>18.0</td><td>January</td><td>Saturday</td></tr><tr><th>16</th><td>ORD-1017</td><td>CUST-006</td><td>Laila Nabil</td><td>Port Said</td><td>Novel</td><td>Books</td><td>2.0</td><td>12.0</td><td>0.10</td><td>2025-02-14</td><td>Credit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>14.0</td><td>February</td><td>Friday</td></tr><tr><th>20</th><td>ORD-1021</td><td>CUST-029</td><td>Reem Hamdy</td><td>NaN</td><td>Cookbook</td><td>Books</td><td>NaN</td><td>22.0</td><td>0.05</td><td>2025-02-20</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>20.0</td><td>February</td><td>Thursday</td></tr><tr><th>22</th><td>ORD-1023</td><td>CUST-030</td><td>Walid Anwar</td><td>Mansoura</td><td>Textbook</td><td>Books</td><td>1.0</td><td>35.0</td><td>0.20</td><td>2025-02-22</td><td>NaN</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>2.0</td><td>22.0</td><td>February</td><td>Saturday</td></tr><tr><th>27</th><td>ORD-1028</td><td>CUST-024</td><td>Amr Lotfy</td><td>Luxor</td><td>Cookbook</td><td>Books</td><td>2.0</td><td>22.0</td><td>0.00</td><td>2025-03-01</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>1.0</td><td>March</td><td>Saturday</td></tr><tr><th>32</th><td>ORD-1033</td><td>CUST-018</td><td>Ali Zaki</td><td>Cairo</td><td>Novel</td><td>Books</td><td>1.0</td><td>12.0</td><td>0.15</td><td>2025-03-07</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>7.0</td><td>March</td><td>Friday</td></tr><tr><th>34</th><td>ORD-1035</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Novel</td><td>Books</td><td>NaN</td><td>12.0</td><td>0.00</td><td>2025-03-12</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>12.0</td><td>March</td><td>Wednesday</td></tr><tr><th>35</th><td>ORD-1036</td><td>CUST-032</td><td>Sherif Ramadan</td><td>Port Said</td><td>Novel</td><td>Books</td><td>2.0</td><td>12.0</td><td>0.00</td><td>2025-03-13</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>3.0</td><td>13.0</td><td>March</td><td>Thursday</td></tr><tr><th>46</th><td>ORD-1047</td><td>CUST-014</td><td>Mahmoud Fouad</td><td>Tanta</td><td>Novel</td><td>Books</td><td>2.0</td><td>12.0</td><td>0.00</td><td>2025-04-10</td><td>Debit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>4.0</td><td>10.0</td><td>April</td><td>Thursday</td></tr><tr><th>47</th><td>ORD-1048</td><td>CUST-022</td><td>Tarek Nasser</td><td>Alexandria</td><td>Novel</td><td>Books</td><td>1.0</td><td>12.0</td><td>0.00</td><td>2025-04-13</td><td>Debit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>4.0</td><td>13.0</td><td>April</td><td>Sunday</td></tr><tr><th>56</th><td>ORD-1057</td><td>CUST-005</td><td>Youssef Adel</td><td>Cairo</td><td>Novel</td><td>Books</td><td>1.0</td><td>12.0</td><td>0.00</td><td>2025-05-04</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>5.0</td><td>4.0</td><td>May</td><td>Sunday</td></tr><tr><th>57</th><td>ORD-1058</td><td>CUST-015</td><td>Salma Ashraf</td><td>Alexandria</td><td>Textbook</td><td>Books</td><td>1.0</td><td>35.0</td><td>0.00</td><td>2025-05-06</td><td>Cash on Delivery</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>5.0</td><td>6.0</td><td>May</td><td>Tuesday</td></tr><tr><th>60</th><td>ORD-1061</td><td>CUST-005</td><td>Youssef Adel</td><td>Cairo</td><td>Novel</td><td>Books</td><td>1.0</td><td>12.0</td><td>0.10</td><td>2025-05-11</td><td>Credit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>5.0</td><td>11.0</td><td>May</td><td>Sunday</td></tr><tr><th>69</th><td>ORD-1070</td><td>CUST-010</td><td>Karim Salah</td><td>Alexandria</td><td>Cookbook</td><td>Books</td><td>2.0</td><td>22.0</td><td>0.05</td><td>2025-06-08</td><td>Credit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>6.0</td><td>8.0</td><td>June</td><td>Sunday</td></tr><tr><th>72</th><td>ORD-1073</td><td>CUST-034</td><td>Ziad Farouk</td><td>Alexandria</td><td>Novel</td><td>Books</td><td>4.0</td><td>12.0</td><td>0.05</td><td>2025-06-15</td><td>Cash on Delivery</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>6.0</td><td>15.0</td><td>June</td><td>Sunday</td></tr><tr><th>76</th><td>ORD-1077</td><td>CUST-036</td><td>Bassem Yassin</td><td>Cairo</td><td>Cookbook</td><td>Books</td><td>1.0</td><td>22.0</td><td>0.00</td><td>2025-06-27</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>6.0</td><td>27.0</td><td>June</td><td>Friday</td></tr><tr><th>83</th><td>ORD-1084</td><td>CUST-033</td><td>Menna Wahba</td><td>Alexandria</td><td>Textbook</td><td>Books</td><td>2.0</td><td>35.0</td><td>0.10</td><td>2025-07-11</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>11.0</td><td>July</td><td>Friday</td></tr><tr><th>86</th><td>ORD-1087</td><td>CUST-037</td><td>Lina Abdallah</td><td>Cairo</td><td>Novel</td><td>Books</td><td>1.0</td><td>12.0</td><td>0.15</td><td>2025-07-16</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>16.0</td><td>July</td><td>Wednesday</td></tr><tr><th>92</th><td>ORD-1093</td><td>CUST-007</td><td>Hany Mostafa</td><td>Tanta</td><td>Novel</td><td>Books</td><td>1.0</td><td>12.0</td><td>0.00</td><td>2025-07-30</td><td>Cash on Delivery</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>7.0</td><td>30.0</td><td>July</td><td>Wednesday</td></tr><tr><th>97</th><td>ORD-1098</td><td>CUST-005</td><td>Youssef Adel</td><td>Cairo</td><td>Novel</td><td>Books</td><td>1.0</td><td>12.0</td><td>0.10</td><td>2025-08-10</td><td>Cash on Delivery</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>8.0</td><td>10.0</td><td>August</td><td>Sunday</td></tr><tr><th>107</th><td>ORD-1108</td><td>CUST-024</td><td>Amr Lotfy</td><td>Luxor</td><td>Novel</td><td>Books</td><td>1.0</td><td>12.0</td><td>0.00</td><td>2025-09-04</td><td>Debit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>9.0</td><td>4.0</td><td>September</td><td>Thursday</td></tr><tr><th>115</th><td>ORD-1116</td><td>CUST-021</td><td>Aya Hussein</td><td>Mansoura</td><td>Novel</td><td>Books</td><td>1.0</td><td>12.0</td><td>0.00</td><td>2025-09-26</td><td>Credit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>9.0</td><td>26.0</td><td>September</td><td>Friday</td></tr><tr><th>119</th><td>ORD-1120</td><td>CUST-035</td><td>Hana Metwally</td><td>Alexandria</td><td>Novel</td><td>Books</td><td>2.0</td><td>12.0</td><td>0.00</td><td>2025-10-09</td><td>Mobile Wallet</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>10.0</td><td>9.0</td><td>October</td><td>Thursday</td></tr><tr><th>121</th><td>ORD-1122</td><td>CUST-002</td><td>Mona Samir</td><td>Alexandria</td><td>Novel</td><td>Books</td><td>2.0</td><td>12.0</td><td>NaN</td><td>2025-10-10</td><td>Mobile Wallet</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>10.0</td><td>10.0</td><td>October</td><td>Friday</td></tr><tr><th>122</th><td>ORD-1123</td><td>CUST-020</td><td>Mostafa Reda</td><td>Giza</td><td>Textbook</td><td>Books</td><td>1.0</td><td>35.0</td><td>0.00</td><td>2025-10-11</td><td>Credit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>10.0</td><td>11.0</td><td>October</td><td>Saturday</td></tr><tr><th>123</th><td>ORD-1124</td><td>CUST-008</td><td>Nour Tarek</td><td>Tanta</td><td>Novel</td><td>Books</td><td>1.0</td><td>12.0</td><td>0.15</td><td>2025-10-12</td><td>NaN</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>10.0</td><td>12.0</td><td>October</td><td>Sunday</td></tr><tr><th>128</th><td>ORD-1129</td><td>CUST-026</td><td>Hossam Fawzy</td><td>Cairo</td><td>Cookbook</td><td>Books</td><td>3.0</td><td>22.0</td><td>0.00</td><td>2025-10-24</td><td>Debit Card</td><td>Marketplace</td><td>2025.0</td><td>2025.0</td><td>10.0</td><td>24.0</td><td>October</td><td>Friday</td></tr><tr><th>132</th><td>ORD-1133</td><td>CUST-012</td><td>Tamer Wael</td><td>NaN</td><td>Cookbook</td><td>Books</td><td>4.0</td><td>22.0</td><td>0.15</td><td>2025-11-01</td><td>Cash on Delivery</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>11.0</td><td>1.0</td><td>November</td><td>Saturday</td></tr><tr><th>135</th><td>ORD-1136</td><td>CUST-015</td><td>Salma Ashraf</td><td>Alexandria</td><td>Cookbook</td><td>Books</td><td>1.0</td><td>22.0</td><td>0.20</td><td>2025-11-02</td><td>Mobile Wallet</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>11.0</td><td>2.0</td><td>November</td><td>Sunday</td></tr><tr><th>142</th><td>ORD-1143</td><td>CUST-005</td><td>Youssef Adel</td><td>Cairo</td><td>Cookbook</td><td>Books</td><td>5.0</td><td>22.0</td><td>0.20</td><td>2025-11-12</td><td>Credit Card</td><td>Website</td><td>2025.0</td><td>2025.0</td><td>11.0</td><td>12.0</td><td>November</td><td>Wednesday</td></tr><tr><th>148</th><td>ORD-1149</td><td>CUST-034</td><td>Ziad Farouk</td><td>Alexandria</td><td>Novel</td><td>Books</td><td>2.0</td><td>12.0</td><td>0.20</td><td>2025-11-15</td><td>Credit Card</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>11.0</td><td>15.0</td><td>November</td><td>Saturday</td></tr><tr><th>155</th><td>ORD-1156</td><td>CUST-033</td><td>Menna Wahba</td><td>Alexandria</td><td>Textbook</td><td>Books</td><td>1.0</td><td>35.0</td><td>0.10</td><td>2025-11-25</td><td>Cash on Delivery</td><td>Mobile App</td><td>2025.0</td><td>2025.0</td><td>11.0</td><td>25.0</td><td>November</td><td>Tuesday</td></tr></tbody></table>

</details>

```python
# Work on a prepared copy for analysis
sales = df.copy()

# Fill missing values needed for this calculation
sales["Quantity"] = sales["Quantity"].fillna(sales["Quantity"].median())
sales["Discount"] = sales["Discount"].fillna(0)

sales["Revenue"] = (
    sales["Quantity"] * sales["Unit_Price"] * (1 - sales["Discount"])
)

sales[["Order_ID", "Quantity", "Unit_Price", "Discount", "Revenue"]].head()
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Quantity</th><th>Unit_Price</th><th>Discount</th><th>Revenue</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>1.0</td><td>65.0</td><td>0.00</td><td>65.00</td></tr><tr><th>1</th><td>ORD-1002</td><td>2.0</td><td>65.0</td><td>0.00</td><td>130.00</td></tr><tr><th>2</th><td>ORD-1003</td><td>5.0</td><td>130.0</td><td>0.10</td><td>585.00</td></tr><tr><th>3</th><td>ORD-1004</td><td>3.0</td><td>45.0</td><td>0.15</td><td>114.75</td></tr><tr><th>4</th><td>ORD-1005</td><td>2.0</td><td>45.0</td><td>0.00</td><td>90.00</td></tr></tbody></table>

`Revenue` is calculated after handling missing `Quantity` and `Discount` values.

Formula:

`Revenue = Quantity × Unit_Price × (1 - Discount)`

The `Discount` values are stored as decimal proportions (for example, `0.10` means 10%).

#### 14.3 Group by One Column

```python
# Total revenue by city
sales.groupby("City")["Revenue"].sum()
```

**Output:**

<table><thead><tr><th></th><th>Revenue</th></tr><tr><th>City</th><th></th></tr></thead><tbody><tr><th>Alexandria</th><td>5620.55</td></tr><tr><th>Aswan</th><td>677.60</td></tr><tr><th>Cairo</th><td>4726.10</td></tr><tr><th>Giza</th><td>3554.90</td></tr><tr><th>Luxor</th><td>894.10</td></tr><tr><th>Mansoura</th><td>1957.50</td></tr><tr><th>Port Said</th><td>2142.40</td></tr><tr><th>Tanta</th><td>2815.95</td></tr></tbody></table>

```python
# Average quantity by product category
sales.groupby("Category")["Quantity"].mean()
```

**Output:**

<table><thead><tr><th></th><th>Quantity</th></tr><tr><th>Category</th><th></th></tr></thead><tbody><tr><th>Books</th><td>1.750000</td></tr><tr><th>Electronics</th><td>1.861111</td></tr><tr><th>Fashion</th><td>2.196429</td></tr><tr><th>Home &amp; Kitchen</th><td>2.285714</td></tr><tr><th>Sports</th><td>1.964286</td></tr></tbody></table>

#### 14.4 Group by Multiple Columns

```python
# Total revenue for each city and category combination
sales.groupby(["City", "Category"])["Revenue"].sum()
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th></th><th>Revenue</th></tr><tr><th>City</th><th>Category</th><th></th></tr></thead><tbody><tr><th>Alexandria</th><th>Books</th><td>313.70</td></tr><tr><th>Electronics</th><td>2817.50</td></tr><tr><th>Fashion</th><td>903.85</td></tr><tr><th>Home &amp; Kitchen</th><td>1216.50</td></tr><tr><th>Sports</th><td>369.00</td></tr><tr><th>Aswan</th><th>Electronics</th><td>142.50</td></tr><tr><th>Fashion</th><td>53.10</td></tr><tr><th>Home &amp; Kitchen</th><td>442.00</td></tr><tr><th>Sports</th><td>40.00</td></tr><tr><th>Cairo</th><th>Books</th><td>317.00</td></tr><tr><th>Electronics</th><td>2858.00</td></tr><tr><th>Fashion</th><td>1037.85</td></tr><tr><th>Home &amp; Kitchen</th><td>268.25</td></tr><tr><th>Sports</th><td>245.00</td></tr><tr><th>Giza</th><th>Books</th><td>35.00</td></tr><tr><th>Electronics</th><td>2180.00</td></tr><tr><th>Fashion</th><td>989.65</td></tr><tr><th>Home &amp; Kitchen</th><td>295.25</td></tr><tr><th>Sports</th><td>55.00</td></tr><tr><th>Luxor</th><th>Books</th><td>56.00</td></tr><tr><th>Electronics</th><td>75.00</td></tr><tr><th>Fashion</th><td>134.10</td></tr><tr><th>Home &amp; Kitchen</th><td>210.00</td></tr><tr><th>Sports</th><td>419.00</td></tr><tr><th>Mansoura</th><th>Books</th><td>40.00</td></tr><tr><th>Electronics</th><td>769.00</td></tr><tr><th>Fashion</th><td>309.00</td></tr><tr><th>Home &amp; Kitchen</th><td>821.50</td></tr><tr><th>Sports</th><td>18.00</td></tr><tr><th>Port Said</th><th>Books</th><td>45.60</td></tr><tr><th>Electronics</th><td>506.50</td></tr><tr><th>Fashion</th><td>267.30</td></tr><tr><th>Home &amp; Kitchen</th><td>1305.00</td></tr><tr><th>Sports</th><td>18.00</td></tr><tr><th>Tanta</th><th>Books</th><td>46.20</td></tr><tr><th>Electronics</th><td>1511.25</td></tr><tr><th>Fashion</th><td>377.50</td></tr><tr><th>Home &amp; Kitchen</th><td>663.50</td></tr><tr><th>Sports</th><td>217.50</td></tr></tbody></table>

</details>

#### 14.5 Common Aggregation Functions

```python
# Explore common aggregation functions
sales.groupby("Category")["Revenue"].agg(["sum", "mean", "min", "max", "count"])
```

**Output:**

<table><thead><tr><th></th><th>sum</th><th>mean</th><th>min</th><th>max</th><th>count</th></tr><tr><th>Category</th><th></th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><th>Books</th><td>970.10</td><td>30.315625</td><td>10.2</td><td>88.0</td><td>32</td></tr><tr><th>Electronics</th><td>11609.75</td><td>322.493056</td><td>67.5</td><td>1700.0</td><td>36</td></tr><tr><th>Fashion</th><td>4431.85</td><td>79.140179</td><td>15.3</td><td>342.0</td><td>56</td></tr><tr><th>Home &amp; Kitchen</th><td>5222.00</td><td>186.500000</td><td>36.0</td><td>585.0</td><td>28</td></tr><tr><th>Sports</th><td>1523.25</td><td>54.401786</td><td>18.0</td><td>209.0</td><td>28</td></tr></tbody></table>

Common aggregation functions:

| Function | Purpose |
|---|---|
| `sum()` | Total |
| `mean()` | Average |
| `count()` | Number of non-missing values |
| `min()` | Minimum |
| `max()` | Maximum |

#### 14.6 Agg()

agg() lets you apply multiple functions at once.

You can pass a list of functions to agg() to apply them all to the grouped data, or a dictionary to apply specific functions to specific columns.

Example

For each job title (job_title_short) let's get the minimum and maximum values for the salary.

```python
df_Luke.groupby('job_title_short')['salary_year_avg'].agg(['max','min','mean'])
```

**Output:**

<table><thead><tr><th></th><th>max</th><th>min</th><th>mean</th></tr><tr><th>job_title_short</th><th></th><th></th><th></th></tr></thead><tbody><tr><th>Business Analyst</th><td>387460.0</td><td>16500.0</td><td>91082.612833</td></tr><tr><th>Cloud Engineer</th><td>280000.0</td><td>42000.0</td><td>111268.453846</td></tr><tr><th>Data Analyst</th><td>650000.0</td><td>25000.0</td><td>93841.907854</td></tr><tr><th>Data Engineer</th><td>525000.0</td><td>15000.0</td><td>130125.604250</td></tr><tr><th>Data Scientist</th><td>960000.0</td><td>27000.0</td><td>135988.837171</td></tr><tr><th>Machine Learning Engineer</th><td>325000.0</td><td>30000.0</td><td>126774.315972</td></tr><tr><th>Senior Data Analyst</th><td>425000.0</td><td>30000.0</td><td>113911.363665</td></tr><tr><th>Senior Data Engineer</th><td>425000.0</td><td>35000.0</td><td>145840.611624</td></tr><tr><th>Senior Data Scientist</th><td>890000.0</td><td>45000.0</td><td>154206.292996</td></tr><tr><th>Software Engineer</th><td>375000.0</td><td>28000.0</td><td>113393.760054</td></tr></tbody></table>

##### Use `agg()` for Multiple Calculations

```python
category_summary = sales.groupby("Category").agg(
    Total_Revenue = ("Revenue", "sum"),
    Average_Revenue = ("Revenue", "mean"),
    Min_Revenue = ("Revenue", "min"),
    Max_Revenue = ("Revenue", "max")
)
category_summary
```

**Output:**

<table><thead><tr><th></th><th>Total_Revenue</th><th>Average_Revenue</th><th>Min_Revenue</th><th>Max_Revenue</th></tr><tr><th>Category</th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><th>Books</th><td>970.10</td><td>30.315625</td><td>10.2</td><td>88.0</td></tr><tr><th>Electronics</th><td>11609.75</td><td>322.493056</td><td>67.5</td><td>1700.0</td></tr><tr><th>Fashion</th><td>4431.85</td><td>79.140179</td><td>15.3</td><td>342.0</td></tr><tr><th>Home &amp; Kitchen</th><td>5222.00</td><td>186.500000</td><td>36.0</td><td>585.0</td></tr><tr><th>Sports</th><td>1523.25</td><td>54.401786</td><td>18.0</td><td>209.0</td></tr></tbody></table>

#### 14.7 Reset the Index

```python
category_summary_reset = category_summary.reset_index()
category_summary_reset
```

**Output:**

<table><thead><tr><th></th><th>Category</th><th>Total_Revenue</th><th>Average_Revenue</th><th>Min_Revenue</th><th>Max_Revenue</th></tr></thead><tbody><tr><th>0</th><td>Books</td><td>970.10</td><td>30.315625</td><td>10.2</td><td>88.0</td></tr><tr><th>1</th><td>Electronics</td><td>11609.75</td><td>322.493056</td><td>67.5</td><td>1700.0</td></tr><tr><th>2</th><td>Fashion</td><td>4431.85</td><td>79.140179</td><td>15.3</td><td>342.0</td></tr><tr><th>3</th><td>Home &amp; Kitchen</td><td>5222.00</td><td>186.500000</td><td>36.0</td><td>585.0</td></tr><tr><th>4</th><td>Sports</td><td>1523.25</td><td>54.401786</td><td>18.0</td><td>209.0</td></tr></tbody></table>

By default, the grouped column becomes the index. `reset_index()` converts it back into a regular column, which can make the result easier to work with.

#### Practice — GroupBy

```python
# =====================================
# GroupBy - Q1
# =====================================
#
# Question:
# Calculate the total Quantity sold for each Product.
#
# Expected Output:
# A grouped result showing Product and total Quantity.
```

```python
sales=df.copy()
sales.groupby("Product")["Quantity"].sum()
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Quantity</th></tr><tr><th>Product</th><th></th></tr></thead><tbody><tr><th>Air Fryer</th><td>16.0</td></tr><tr><th>Blender</th><td>13.0</td></tr><tr><th>Coffee Maker</th><td>23.0</td></tr><tr><th>Cookbook</th><td>18.0</td></tr><tr><th>Dumbbell Set</th><td>12.0</td></tr><tr><th>Football</th><td>16.0</td></tr><tr><th>Headphones</th><td>34.0</td></tr><tr><th>Jacket</th><td>12.0</td></tr><tr><th>Jeans</th><td>13.0</td></tr><tr><th>Laptop</th><td>4.0</td></tr><tr><th>Novel</th><td>26.0</td></tr><tr><th>Smartphone</th><td>3.0</td></tr><tr><th>Smartwatch</th><td>16.0</td></tr><tr><th>Sneakers</th><td>24.0</td></tr><tr><th>T-Shirt</th><td>64.0</td></tr><tr><th>Tablet</th><td>6.0</td></tr><tr><th>Textbook</th><td>8.0</td></tr><tr><th>Vacuum Cleaner</th><td>12.0</td></tr><tr><th>Yoga Mat</th><td>27.0</td></tr></tbody></table>

</details>

## 15. Pivot Table vs GroupBy

Both `groupby()` and `pivot_table()` summarize data, but they present results differently.

- `groupby()` is flexible for grouping and applying calculations.
- `pivot_table()` is useful for arranging summarized values across **rows and columns**.

#### 15.1 Create a Basic Pivot Table

```python
pt = pd.pivot_table(df,index="Product",values="Unit_Price",aggfunc="sum")
pt
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Unit_Price</th></tr><tr><th>Product</th><th></th></tr></thead><tbody><tr><th>Air Fryer</th><td>660.0</td></tr><tr><th>Blender</th><td>360.0</td></tr><tr><th>Coffee Maker</th><td>770.0</td></tr><tr><th>Cookbook</th><td>176.0</td></tr><tr><th>Dumbbell Set</th><td>330.0</td></tr><tr><th>Football</th><td>200.0</td></tr><tr><th>Headphones</th><td>1425.0</td></tr><tr><th>Jacket</th><td>540.0</td></tr><tr><th>Jeans</th><td>320.0</td></tr><tr><th>Laptop</th><td>1700.0</td></tr><tr><th>Novel</th><td>216.0</td></tr><tr><th>Smartphone</th><td>1800.0</td></tr><tr><th>Smartwatch</th><td>1050.0</td></tr><tr><th>Sneakers</th><td>910.0</td></tr><tr><th>T-Shirt</th><td>504.0</td></tr><tr><th>Tablet</th><td>1600.0</td></tr><tr><th>Textbook</th><td>210.0</td></tr><tr><th>Vacuum Cleaner</th><td>390.0</td></tr><tr><th>Yoga Mat</th><td>280.0</td></tr></tbody></table>

</details>

```python
sales = df.copy()
revenue_by_city_category = pd.pivot_table(
    sales,
    values="Revenue",
    index="City",
    columns="Category",
    aggfunc="sum"
)

revenue_by_city_category
```

**Output:**

```text
KeyError: 'Revenue'
```

Parameters:
- `values`: the column to calculate.
- `index`: the row groups.
- `columns`: categories displayed as columns.
- `aggfunc`: the aggregation function, such as `sum` or `mean`.

#### 15.2 Use `fill_value`

```python
revenue_by_city_category_filled = pd.pivot_table(
    sales,
    values="Revenue",
    index="City",
    columns="Category",
    aggfunc="sum",
    fill_value=0
)

revenue_by_city_category_filled
```

**Output:**

```text
KeyError: 'Revenue'
```

```python
revenue_by_city_category_filled = pd.pivot_table(
    sales,
    values="Revenue",
    index="City",
    columns="Category",
    aggfunc=["sum", "mean"],
    fill_value=0
)

revenue_by_city_category_filled
```

**Output:**

<table><thead><tr><th></th><th>sum</th><th>mean</th></tr><tr><th>Category</th><th>Books</th><th>Electronics</th><th>Fashion</th><th>Home &amp; Kitchen</th><th>Sports</th><th>Books</th><th>Electronics</th><th>Fashion</th><th>Home &amp; Kitchen</th><th>Sports</th></tr><tr><th>City</th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><th>Alexandria</th><td>313.7</td><td>2817.50</td><td>903.85</td><td>1216.50</td><td>369.0</td><td>31.37</td><td>402.500000</td><td>60.256667</td><td>135.166667</td><td>41.000</td></tr><tr><th>Aswan</th><td>0.0</td><td>142.50</td><td>53.10</td><td>442.00</td><td>40.0</td><td>0.00</td><td>142.500000</td><td>26.550000</td><td>442.000000</td><td>40.000</td></tr><tr><th>Cairo</th><td>317.0</td><td>2858.00</td><td>1037.85</td><td>268.25</td><td>245.0</td><td>31.70</td><td>317.555556</td><td>94.350000</td><td>89.416667</td><td>61.250</td></tr><tr><th>Giza</th><td>35.0</td><td>2180.00</td><td>989.65</td><td>295.25</td><td>55.0</td><td>35.00</td><td>436.000000</td><td>123.706250</td><td>98.416667</td><td>55.000</td></tr><tr><th>Luxor</th><td>56.0</td><td>75.00</td><td>134.10</td><td>210.00</td><td>419.0</td><td>28.00</td><td>75.000000</td><td>44.700000</td><td>210.000000</td><td>104.750</td></tr><tr><th>Mansoura</th><td>40.0</td><td>769.00</td><td>309.00</td><td>821.50</td><td>18.0</td><td>20.00</td><td>192.250000</td><td>77.250000</td><td>205.375000</td><td>18.000</td></tr><tr><th>Port Said</th><td>45.6</td><td>506.50</td><td>267.30</td><td>1305.00</td><td>18.0</td><td>22.80</td><td>168.833333</td><td>53.460000</td><td>435.000000</td><td>18.000</td></tr><tr><th>Tanta</th><td>46.2</td><td>1511.25</td><td>377.50</td><td>663.50</td><td>217.5</td><td>15.40</td><td>302.250000</td><td>75.500000</td><td>165.875000</td><td>54.375</td></tr></tbody></table>

`fill_value=0` replaces missing cells in the resulting pivot table with zero. It does not fill missing values in the original dataset.

#### 15.3 Use Multiple Aggregation Functions

```python
pd.pivot_table(
    sales,
    values=["Revenue", "Quantity"],
    index="City",
    columns="Category",
    aggfunc={"Revenue": "sum", "Quantity": "mean"},
    fill_value=0
)
```

**Output:**

<table><thead><tr><th></th><th>Quantity</th><th>Revenue</th></tr><tr><th>Category</th><th>Books</th><th>Electronics</th><th>Fashion</th><th>Home &amp; Kitchen</th><th>Sports</th><th>Books</th><th>Electronics</th><th>Fashion</th><th>Home &amp; Kitchen</th><th>Sports</th></tr><tr><th>City</th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><th>Alexandria</th><td>1.800000</td><td>1.571429</td><td>1.533333</td><td>1.777778</td><td>1.666667</td><td>313.7</td><td>2817.50</td><td>903.85</td><td>1216.50</td><td>369.0</td></tr><tr><th>Aswan</th><td>0.000000</td><td>2.000000</td><td>1.500000</td><td>4.000000</td><td>2.000000</td><td>0.0</td><td>142.50</td><td>53.10</td><td>442.00</td><td>40.0</td></tr><tr><th>Cairo</th><td>1.800000</td><td>2.000000</td><td>2.363636</td><td>1.666667</td><td>2.250000</td><td>317.0</td><td>2858.00</td><td>1037.85</td><td>268.25</td><td>245.0</td></tr><tr><th>Giza</th><td>1.000000</td><td>1.400000</td><td>2.625000</td><td>2.000000</td><td>1.000000</td><td>35.0</td><td>2180.00</td><td>989.65</td><td>295.25</td><td>55.0</td></tr><tr><th>Luxor</th><td>1.500000</td><td>1.000000</td><td>2.666667</td><td>3.000000</td><td>2.750000</td><td>56.0</td><td>75.00</td><td>134.10</td><td>210.00</td><td>419.0</td></tr><tr><th>Mansoura</th><td>1.000000</td><td>1.250000</td><td>2.500000</td><td>2.250000</td><td>1.000000</td><td>40.0</td><td>769.00</td><td>309.00</td><td>821.50</td><td>18.0</td></tr><tr><th>Port Said</th><td>2.000000</td><td>1.333333</td><td>3.000000</td><td>4.333333</td><td>1.000000</td><td>45.6</td><td>506.50</td><td>267.30</td><td>1305.00</td><td>18.0</td></tr><tr><th>Tanta</th><td>1.333333</td><td>2.800000</td><td>2.400000</td><td>2.000000</td><td>2.000000</td><td>46.2</td><td>1511.25</td><td>377.50</td><td>663.50</td><td>217.5</td></tr></tbody></table>

#### 15.4 Add Grand Totals with `margins`

```python
pd.pivot_table(
    data= sales,
    values="Revenue",
    index="City",
    columns="Category",
    aggfunc="sum",
    fill_value=0,
    margins=True,
    margins_name="Grand Total"
)
```

**Output:**

<table><thead><tr><th>Category</th><th>Books</th><th>Electronics</th><th>Fashion</th><th>Home &amp; Kitchen</th><th>Sports</th><th>Grand Total</th></tr><tr><th>City</th><th></th><th></th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><th>Alexandria</th><td>313.7</td><td>2817.50</td><td>903.85</td><td>1216.50</td><td>369.0</td><td>5620.55</td></tr><tr><th>Aswan</th><td>0.0</td><td>142.50</td><td>53.10</td><td>442.00</td><td>40.0</td><td>677.60</td></tr><tr><th>Cairo</th><td>317.0</td><td>2858.00</td><td>1037.85</td><td>268.25</td><td>245.0</td><td>4726.10</td></tr><tr><th>Giza</th><td>35.0</td><td>2180.00</td><td>989.65</td><td>295.25</td><td>55.0</td><td>3554.90</td></tr><tr><th>Luxor</th><td>56.0</td><td>75.00</td><td>134.10</td><td>210.00</td><td>419.0</td><td>894.10</td></tr><tr><th>Mansoura</th><td>40.0</td><td>769.00</td><td>309.00</td><td>821.50</td><td>18.0</td><td>1957.50</td></tr><tr><th>Port Said</th><td>45.6</td><td>506.50</td><td>267.30</td><td>1305.00</td><td>18.0</td><td>2142.40</td></tr><tr><th>Tanta</th><td>46.2</td><td>1511.25</td><td>377.50</td><td>663.50</td><td>217.5</td><td>2815.95</td></tr><tr><th>Grand Total</th><td>853.5</td><td>10859.75</td><td>4072.35</td><td>5222.00</td><td>1381.5</td><td>22389.10</td></tr></tbody></table>

`margins=True` adds row and column totals. `margins_name` changes the label used for the total row and column.

#### 15.5 Pivot Table vs GroupBy

| Feature | GroupBy | Pivot Table |
|---|---|---|
| Main purpose | Group and aggregate data | Summarize data in a matrix |
| Output layout | Grouped rows / columns | Row and column categories |
| Multiple grouping dimensions | Yes | Yes |
| Multiple aggregations | Yes, using `agg()` | Yes, using `aggfunc` |
| Best for | Flexible data transformations | Cross-tab reports and comparisons |

**Rule of thumb:** use `groupby()` when you need flexible grouped calculations; use `pivot_table()` when you want a spreadsheet-style summary with categories across columns.

#### Practice — Pivot Table

```python
# =====================================
# Pivot Table - Q1
# =====================================
#
# Question:
# Create a pivot table showing the total Quantity for each
# Product (rows) across each City (columns).
#
# Expected Output:
# A pivot table with Product as the index and City as columns.
```

```python
sales = df.copy()
pt = pd.pivot_table(
    sales,
    index="Product",
    values="Quantity",
    aggfunc="sum",
    columns="City",
    margins=True,
    margins_name="Grand Total"
)
pt
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th>City</th><th>Alexandria</th><th>Aswan</th><th>Cairo</th><th>Giza</th><th>Luxor</th><th>Mansoura</th><th>Port Said</th><th>Tanta</th><th>Grand Total</th></tr><tr><th>Product</th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><th>Air Fryer</th><td>6.0</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>3.0</td><td>4.0</td><td>3.0</td><td>16.0</td></tr><tr><th>Blender</th><td>4.0</td><td>NaN</td><td>3.0</td><td>4.0</td><td>NaN</td><td>2.0</td><td>NaN</td><td>NaN</td><td>13.0</td></tr><tr><th>Coffee Maker</th><td>6.0</td><td>NaN</td><td>2.0</td><td>2.0</td><td>3.0</td><td>1.0</td><td>4.0</td><td>5.0</td><td>23.0</td></tr><tr><th>Cookbook</th><td>3.0</td><td>NaN</td><td>9.0</td><td>NaN</td><td>2.0</td><td>NaN</td><td>NaN</td><td>NaN</td><td>14.0</td></tr><tr><th>Dumbbell Set</th><td>3.0</td><td>NaN</td><td>1.0</td><td>1.0</td><td>6.0</td><td>NaN</td><td>NaN</td><td>1.0</td><td>12.0</td></tr><tr><th>Football</th><td>2.0</td><td>NaN</td><td>6.0</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>5.0</td><td>13.0</td></tr><tr><th>Headphones</th><td>5.0</td><td>2.0</td><td>12.0</td><td>1.0</td><td>1.0</td><td>3.0</td><td>3.0</td><td>7.0</td><td>34.0</td></tr><tr><th>Jacket</th><td>4.0</td><td>NaN</td><td>2.0</td><td>4.0</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>10.0</td></tr><tr><th>Jeans</th><td>2.0</td><td>NaN</td><td>7.0</td><td>0.0</td><td>NaN</td><td>2.0</td><td>NaN</td><td>2.0</td><td>13.0</td></tr><tr><th>Laptop</th><td>2.0</td><td>NaN</td><td>NaN</td><td>2.0</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>4.0</td></tr><tr><th>Novel</th><td>11.0</td><td>NaN</td><td>5.0</td><td>NaN</td><td>1.0</td><td>1.0</td><td>4.0</td><td>4.0</td><td>26.0</td></tr><tr><th>Smartphone</th><td>1.0</td><td>NaN</td><td>2.0</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td><td>3.0</td></tr><tr><th>Smartwatch</th><td>1.0</td><td>NaN</td><td>2.0</td><td>1.0</td><td>NaN</td><td>NaN</td><td>NaN</td><td>7.0</td><td>11.0</td></tr><tr><th>Sneakers</th><td>2.0</td><td>NaN</td><td>7.0</td><td>7.0</td><td>NaN</td><td>2.0</td><td>NaN</td><td>3.0</td><td>21.0</td></tr><tr><th>T-Shirt</th><td>11.0</td><td>3.0</td><td>10.0</td><td>8.0</td><td>8.0</td><td>6.0</td><td>13.0</td><td>5.0</td><td>64.0</td></tr><tr><th>Tablet</th><td>NaN</td><td>NaN</td><td>2.0</td><td>1.0</td><td>NaN</td><td>2.0</td><td>1.0</td><td>NaN</td><td>6.0</td></tr><tr><th>Textbook</th><td>4.0</td><td>NaN</td><td>2.0</td><td>1.0</td><td>NaN</td><td>1.0</td><td>NaN</td><td>NaN</td><td>8.0</td></tr><tr><th>Vacuum Cleaner</th><td>NaN</td><td>4.0</td><td>NaN</td><td>NaN</td><td>NaN</td><td>3.0</td><td>5.0</td><td>NaN</td><td>12.0</td></tr><tr><th>Yoga Mat</th><td>10.0</td><td>2.0</td><td>2.0</td><td>NaN</td><td>5.0</td><td>1.0</td><td>1.0</td><td>2.0</td><td>23.0</td></tr><tr><th>Grand Total</th><td>77.0</td><td>11.0</td><td>74.0</td><td>32.0</td><td>26.0</td><td>27.0</td><td>35.0</td><td>44.0</td><td>326.0</td></tr></tbody></table>

</details>

## 16. Practical Data Exploration

Use the provided Sales Dataset to perform an initial exploration. The goal is to understand the dataset, not to modify or clean it.

0. Load the dataset      -> importing data

1. Preview the data   -> data overview

2. Check dimensions    -> .shape

3. Inspect column names and data types

4. Inspect dataset information

5. Generate descriptive statistics

6. Select and filter data

7. Explore missing values

8. Explore duplicates

Example :-

```python
# Load the dataset      -> importing data
sales = pd.read_csv("sales_data.csv")

# 1. Preview the data   -> data overview
display(sales.head())

# 2. Check dimensions   -> .shape
print("Rows and columns:", sales.shape)

# 3. Inspect column names and data types
print(sales.columns)
print(sales.dtypes)

# 4. Inspect dataset information
sales.info()

# 5. Generate descriptive statistics
display(sales.describe(include="all"))

# 6. Select and filter data
display(sales[["Order_ID", "Customer", "Product", "Unit_Price"]])
display(sales[sales["City"] == "Cairo"])

# 7. Explore missing values
print(sales.isna().sum())

# 8. Explore duplicates
print("Duplicate rows:", sales.duplicated().sum())
```

**Output:**

<details open>
<summary>Output log</summary>

```text
   Order_ID Customer        City    Product     Category  Quantity  Unit_Price  Order_Date Payment_Method
0      1001    Ahmed       Cairo     Laptop  Electronics       1.0     25000.0  2025-01-03           Card
1      1002     Mona  Alexandria      Mouse  Accessories       2.0       350.0  2025-01-04           Cash
2      1003     Omar        Giza   Keyboard  Accessories       1.0       900.0  2025-01-05           Card
3      1004     Sara       Cairo    Monitor  Electronics       2.0      6200.0  2025-01-06         Wallet
4      1005  Youssef       Tanta  USB Cable  Accessories       3.0       120.0  2025-01-07           Cash
Rows and columns: (20, 9)
Index(['Order_ID', 'Customer', 'City', 'Product', 'Category', 'Quantity',
       'Unit_Price', 'Order_Date', 'Payment_Method'],
      dtype='str')
Order_ID            int64
Customer              str
City                  str
Product               str
Category              str
Quantity          float64
Unit_Price        float64
Order_Date            str
Payment_Method        str
dtype: object
<class 'pandas.DataFrame'>
RangeIndex: 20 entries, 0 to 19
Data columns (total 9 columns):
 #   Column          Non-Null Count  Dtype  
---  ------          --------------  -----  
 0   Order_ID        20 non-null     int64  
 1   Customer        20 non-null     str    
 2   City            19 non-null     str    
 3   Product         20 non-null     str    
 4   Category        20 non-null     str    
 5   Quantity        19 non-null     float64
 6   Unit_Price      19 non-null     float64
 7   Order_Date      20 non-null     str    
 8   Payment_Method  20 non-null     str    
dtypes: float64(2), int64(1), str(6)
memory usage: 1.5 KB
          Order_ID Customer   City Product     Category   Quantity    Unit_Price  Order_Date Payment_Method
count     20.00000       20     19      20           20  19.000000     19.000000          20             20
unique         NaN       18      6       8            3        NaN           NaN          18              3
top            NaN    Ahmed  Cairo  Laptop  Electronics        NaN           NaN  2025-01-03           Card
freq           NaN        2      6       4           10        NaN           NaN           2             10
mean    1010.50000      NaN    NaN     NaN          NaN   1.526316   8103.684211         NaN            NaN
std        5.91608      NaN    NaN     NaN          NaN   0.841191   9570.651441         NaN            NaN
min     1001.00000      NaN    NaN     NaN          NaN   1.000000    100.000000         NaN            NaN
25%     1005.75000      NaN    NaN     NaN          NaN   1.000000    600.000000         NaN            NaN
50%     1010.50000      NaN    NaN     NaN          NaN   1.000000   1500.000000         NaN            NaN
75%     1015.25000      NaN    NaN     NaN          NaN   2.000000  14750.000000         NaN            NaN
max     1020.00000      NaN    NaN     NaN          NaN   4.000000  25500.000000         NaN            NaN
    Order_ID Customer     Product  Unit_Price
0       1001    Ahmed      Laptop     25000.0
1       1002     Mona       Mouse       350.0
2       1003     Omar    Keyboard       900.0
3       1004     Sara     Monitor      6200.0
4       1005  Youssef   USB Cable       120.0
5       1006     Nour       Phone     18000.0
6       1007      Ali  Headphones      1500.0
7       1008    Salma      Tablet     12000.0
8       1009     Hana       Mouse       350.0
9       1010    Karim      Laptop     25500.0
10      1011    Laila     Monitor      6100.0
11      1012     Adam   USB Cable       100.0
12      1013    Farah       Phone     17500.0
13      1014     Ziad    Keyboard       850.0
14      1015   Mariam      Tablet     11800.0
15      1016     Omar    Keyboard       900.0
16      1017     Rana  Headphones      1450.0
17      1018  Mostafa      Laptop         NaN
18      1019    Nadia       Mouse       350.0
19      1020    Ahmed      Laptop     25000.0
    Order_ID Customer   City     Product     Category  Quantity  Unit_Price  Order_Date Payment_Method
0       1001    Ahmed  Cairo      Laptop  Electronics       1.0     25000.0  2025-01-03           Card
3       1004     Sara  Cairo     Monitor  Electronics       2.0      6200.0  2025-01-06         Wallet
6       1007      Ali  Cairo  Headphones  Accessories       2.0      1500.0  2025-01-09         Wallet
10      1011    Laila  Cairo     Monitor  Electronics       1.0      6100.0  2025-01-13           Cash
14      1015   Mariam  Cairo      Tablet  Electronics       1.0     11800.0  2025-01-17           Card
19      1020    Ahmed  Cairo      Laptop  Electronics       1.0     25000.0  2025-01-03           Card
Order_ID          0
Customer          0
City              1
Product           0
Category          0
Quantity          1
Unit_Price        1
Order_Date        0
Payment_Method    0
dtype: int64
Duplicate rows: 0
```

</details>

## 17. Summary & Final Review

#### 17.1 Key Takeaways — Pandas Basics

- A **Series** is one-dimensional; a **DataFrame** is two-dimensional.
- A dictionary can be converted into a DataFrame using `pd.DataFrame()`.
- Pandas can read CSV, Excel, JSON, text, URL-based, and SQL query results.
- `head()`, `tail()`, `shape`, `columns`, `dtypes`, and `info()` help us understand a DataFrame.
- `describe()` provides descriptive statistics.
- `loc[]` selects by labels; `iloc[]` selects by integer positions.
- `isnull()` and `notnull()` help identify missing values.
- `duplicated()` helps identify repeated rows.

### Reading Functions at a Glance

| Source | Pandas function |
|---|---|
| CSV | `pd.read_csv()` |
| Excel | `pd.read_excel()` |
| JSON | `pd.read_json()` |
| SQL query | `pd.read_sql()` |
| URL with CSV data | `pd.read_csv(url)` |

### `loc` vs `iloc`

| `loc` | `iloc` |
|---|---|
| Label-based | Integer-position-based |
| Uses row/column labels | Uses row/column positions |

### `isnull()` vs `notnull()`

| Function | Result |
|---|---|
| `isnull()` / `isna()` | `True` for missing values |
| `notnull()` | `True` for available values |

#### 17.2 Key Takeaways — Data Preparation & Aggregation

- Convert date columns to datetime before date-based analysis.
- Use `.dt` to extract date components.
- Detect missing values with `isna()` and `notna()`.
- Choose `fillna()`, `ffill()`, `bfill()`, or `replace()` based on the data and business context.
- Use `groupby()` to calculate summaries across groups.
- Use `pivot_table()` to build cross-tabulated reports.
- Prepare the data before calculating business metrics such as Revenue.

#### 17.3 Final Review Questions

```python
# =====================================
# Final Review - Q1
# =====================================
#
# Question:
# Extract the year and month from Order_Date into two new columns.
#
# Expected Output:
# Two new columns: Order_Year and Order_Month.
```

```python
date = df.copy()
date["Order_Date"] = pd.to_datetime(date["Order_Date"], errors="coerce")

date["Year"] = df["Order_Date"].dt.year
date["Month"]= df["Order_Date"].dt.month
date[["Year","Month"]]
```

**Output:**

<table><thead><tr><th></th><th>Year</th><th>Month</th></tr></thead><tbody><tr><th>0</th><td>2025.0</td><td>1.0</td></tr><tr><th>1</th><td>2025.0</td><td>1.0</td></tr><tr><th>2</th><td>2025.0</td><td>1.0</td></tr><tr><th>3</th><td>2025.0</td><td>1.0</td></tr><tr><th>4</th><td>2025.0</td><td>1.0</td></tr><tr><th>...</th><td>...</td><td>...</td></tr><tr><th>175</th><td>2025.0</td><td>12.0</td></tr><tr><th>176</th><td>2025.0</td><td>12.0</td></tr><tr><th>177</th><td>2025.0</td><td>12.0</td></tr><tr><th>178</th><td>2025.0</td><td>12.0</td></tr><tr><th>179</th><td>2025.0</td><td>12.0</td></tr></tbody></table>
<p>180 rows × 2 columns</p>

```python
# =====================================
# Final Review - Q2
# =====================================
#
# Question:
# Display the number of missing values in every column, sorted
# from highest to lowest.
#
# Expected Output:
# A Series of missing-value counts in descending order.
```

```python
missing = df.copy()
missing.isna().sum().sort_values(ascending=False)
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>Discount</th><td>11</td></tr><tr><th>City</th><td>9</td></tr><tr><th>Quantity</th><td>9</td></tr><tr><th>Payment_Method</th><td>8</td></tr><tr><th>Month_Name</th><td>6</td></tr><tr><th>Order_Day</th><td>6</td></tr><tr><th>Order_Month</th><td>6</td></tr><tr><th>Order_Year</th><td>6</td></tr><tr><th>Year</th><td>6</td></tr><tr><th>Order_Date</th><td>6</td></tr><tr><th>Day_Name</th><td>6</td></tr><tr><th>Order_ID</th><td>0</td></tr><tr><th>Customer_ID</th><td>0</td></tr><tr><th>Category</th><td>0</td></tr><tr><th>Unit_Price</th><td>0</td></tr><tr><th>Customer_Name</th><td>0</td></tr><tr><th>Product</th><td>0</td></tr><tr><th>Sales_Channel</th><td>0</td></tr></tbody></table>

```python
# =====================================
# Final Review - Q3
# =====================================
#
# Question:
# Calculate the average Unit_Price for each Category.
#
# Expected Output:
# One average Unit_Price value for each Category.
```

```python
gr = df.copy()
gr.groupby("Category")["Unit_Price"].mean()
```

**Output:**

<table><thead><tr><th></th><th>Unit_Price</th></tr><tr><th>Category</th><th></th></tr></thead><tbody><tr><th>Books</th><td>18.812500</td></tr><tr><th>Electronics</th><td>210.416667</td></tr><tr><th>Fashion</th><td>40.607143</td></tr><tr><th>Home &amp; Kitchen</th><td>77.857143</td></tr><tr><th>Sports</th><td>28.928571</td></tr></tbody></table>

```python
# =====================================
# Final Review - Q4
# =====================================
#
# Question:
# Calculate total Revenue by City and sort the result from
# highest to lowest.
#
# Expected Output:
# A sorted result showing total Revenue for each City.
```

```python
Q4 = df.copy()
Q4["Quantity"] = Q4["Quantity"].fillna(Q4["Quantity"].median())
Q4["Discount"] = Q4["Discount"].fillna(0)
Q4["Revenue"] = (
        Q4["Quantity"] * Q4["Unit_Price"] * (1-Q4["Discount"])
    )
Q4.groupby("City")["Revenue"].sum().sort_values(ascending=False)
```

**Output:**

<table><thead><tr><th></th><th>Revenue</th></tr><tr><th>City</th><th></th></tr></thead><tbody><tr><th>Alexandria</th><td>5620.55</td></tr><tr><th>Cairo</th><td>4726.10</td></tr><tr><th>Giza</th><td>3554.90</td></tr><tr><th>Tanta</th><td>2815.95</td></tr><tr><th>Port Said</th><td>2142.40</td></tr><tr><th>Mansoura</th><td>1957.50</td></tr><tr><th>Luxor</th><td>894.10</td></tr><tr><th>Aswan</th><td>677.60</td></tr></tbody></table>

```python
# =====================================
# Final Review - Q5
# =====================================
#
# Question:
# Create a pivot table showing total Revenue by Sales_Channel
# (rows) and Category (columns), including grand totals.
#
# Expected Output:
# A pivot table with Sales_Channel rows, Category columns,
# and grand totals.
```

```python
pt = pd.pivot_table(
    Q4,
    index="Sales_Channel",
    values="Revenue",
    columns="Category",
    aggfunc="sum",
    margins =True,
    margins_name="Grand Total"
)
pt
```

**Output:**

<table><thead><tr><th>Category</th><th>Books</th><th>Electronics</th><th>Fashion</th><th>Home &amp; Kitchen</th><th>Sports</th><th>Grand Total</th></tr><tr><th>Sales_Channel</th><th></th><th></th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><th>Marketplace</th><td>146.0</td><td>2315.00</td><td>897.90</td><td>515.0</td><td>335.00</td><td>4208.90</td></tr><tr><th>Mobile App</th><td>375.3</td><td>2116.50</td><td>1226.95</td><td>2306.0</td><td>564.50</td><td>6589.25</td></tr><tr><th>Website</th><td>448.8</td><td>7178.25</td><td>2307.00</td><td>2401.0</td><td>623.75</td><td>12958.80</td></tr><tr><th>Grand Total</th><td>970.1</td><td>11609.75</td><td>4431.85</td><td>5222.0</td><td>1523.25</td><td>23756.95</td></tr></tbody></table>

## 18. Dataframe Reference

| Property / Method | Description |
| :--- | :--- |
| `abs()` | Return a DataFrame with the absolute value of each value |
| `add()` | Adds the values of a DataFrame with the specified value(s) |
| `add_prefix()` | Prefix all labels |
| `add_suffix()` | Suffix all labels |
| `agg()` | Apply a function or a function name to one of the axis of the DataFrame |
| `aggregate()` | Apply a function or a function name to one of the axis of the DataFrame |
| `align()` | Aligns two DataFrames with a specified join method |
| `all()` | Return True if all values in the DataFrame are True, otherwise False |
| `any()` | Returns True if any of the values in the DataFrame are True, otherwise False |
| `append()` | Append new columns |
| `applymap()` | Execute a function for each element in the DataFrame |
| `apply()` | Apply a function to one of the axis of the DataFrame |
| `assign()` | Assign new columns |
| `astype()` | Convert the DataFrame into a specified dtype |
| `at` | Get or set the value of the item with the specified label |
| `axes` | Returns the labels of the rows and the columns of the DataFrame |
| `bfill()` | Replaces NULL values with the value from the next row |
| `bool()` | Returns the Boolean value of the DataFrame |
| `columns` | Returns the column labels of the DataFrame |
| `combine()` | Compare the values in two DataFrames, and let a function decide which values to keep |
| `combine_first()` | Compare two DataFrames, and if the first DataFrame has a NULL value, it will be filled with the respective value from the second DataFrame |
| `compare()` | Compare two DataFrames and return the differences |
| `convert_dtypes()` | Converts the columns in the DataFrame into new dtypes |
| `corr()` | Find the correlation (relationship) between each column |
| `count()` | Returns the number of not empty cells for each column/row |
| `cov()` | Find the covariance of the columns |
| `copy()` | Returns a copy of the DataFrame |
| `cummax()` | Calculate the cumulative maximum values of the DataFrame |
| `cummin()` | Calculate the cumulative minimum values of the DataFrame |
| `cumprod()` | Calculate the cumulative product over the DataFrame |
| `cumsum()` | Calculate the cumulative sum over the DataFrame |
| `describe()` | Returns a description summary for each column in the DataFrame |
| `diff()` | Calculate the difference between a value and the value of the same column in the previous row |
| `div()` | Divides the values of a DataFrame with the specified value(s) |
| `dot()` | Multiplies the values of a DataFrame with values from another array-like object, and add the result |
| `drop()` | Drops the specified rows/columns from the DataFrame |
| `drop_duplicates()` | Drops duplicate values from the DataFrame |
| `droplevel()` | Drops the specified index/column(s) |
| `dropna()` | Drops all rows that contains NULL values |
| `dtypes` | Returns the dtypes of the columns of the DataFrame |
| `duplicated()` | Returns True for duplicated rows, otherwise False |
| `empty` | Returns True if the DataFrame is empty, otherwise False |
| `eq()` | Returns True for values that are equal to the specified value(s), otherwise False |
| `equals()` | Returns True if two DataFrames are equal, otherwise False |
| `eval` | Evaluate a specified string |
| `explode()` | Converts each element into a row |
| `ffill()` | Replaces NULL values with the value from the previous row |
| `fillna()` | Replaces NULL values with the specified value |
| `filter()` | Filter the DataFrame according to the specified filter |
| `first()` | Returns the first rows of a specified date selection |
| `floordiv()` | Divides the values of a DataFrame with the specified value(s), and floor the values |
| `ge()` | Returns True for values greater than, or equal to the specified value(s), otherwise False |
| `get()` | Returns the item of the specified key |
| `groupby()` | Groups the rows/columns into specified groups |
| `gt()` | Returns True for values greater than the specified value(s), otherwise False |
| `head()` | Returns the header row and the first 5 rows, or the specified number of rows |
| `iat` | Get or set the value of the item in the specified position |
| `idxmax()` | Returns the label of the max value in the specified axis |
| `idxmin()` | Returns the label of the min value in the specified axis |
| `iloc` | Get or set the values of a group of elements in the specified positions |
| `index` | Returns the row labels of the DataFrame |
| `infer_objects()` | Change the dtype of the columns in the DataFrame |
| `info()` | Prints information about the DataFrame |
| `insert()` | Insert a column in the DataFrame |
| `interpolate()` | Replaces not-a-number values with the interpolated method |
| `isin()` | Returns True if each elements in the DataFrame is in the specified value |
| `isna()` | Finds not-a-number values |
| `isnull()` | Finds NULL values |
| `items()` | Iterate over the columns of the DataFrame |
| `iteritems()` | Iterate over the columns of the DataFrame |
| `iterrows()` | Iterate over the rows of the DataFrame |
| `itertuples()` | Iterate over the rows as named tuples |
| `join()` | Join columns of another DataFrame |
| `last()` | Returns the last rows of a specified date selection |
| `le()` | Returns True for values less than, or equal to the specified value(s), otherwise False |
| `loc` | Get or set the value of a group of elements specified using their labels |
| `lt()` | Returns True for values less than the specified value(s), otherwise False |
| `keys()` | Returns the keys of the info axis |
| `kurtosis()` | Returns the kurtosis of the values in the specified axis |
| `mask()` | Replace all values where the specified condition is True |
| `max()` | Return the max of the values in the specified axis |
| `mean()` | Return the mean of the values in the specified axis |
| `median()` | Return the median of the values in the specified axis |
| `melt()` | Reshape the DataFrame from a wide table to a long table |
| `memory_usage()` | Returns the memory usage of each column |
| `merge()` | Merge DataFrame objects |
| `min()` | Returns the min of the values in the specified axis |
| `mod()` | Modules (find the remainder) of the values of a DataFrame |
| `mode()` | Returns the mode of the values in the specified axis |
| `mul()` | Multiplies the values of a DataFrame with the specified value(s) |
| `ndim` | Returns the number of dimensions of the DataFrame |
| `ne()` | Returns True for values that are not equal to the specified value(s), otherwise False |
| `nlargest()` | Sort the DataFrame by the specified columns, descending, and return the specified number of rows |
| `notna()` | Finds values that are not not-a-number |
| `notnull()` | Finds values that are not NULL |
| `nsmallest()` | Sort the DataFrame by the specified columns, ascending, and return the specified number of rows |
| `nunique()` | Returns the number of unique values in the specified axis |
| `pct_change()` | Returns the percentage change between the previous and the current value |
| `pipe()` | Apply a function to the DataFrame |
| `pivot()` | Re-shape the DataFrame |
| `pivot_table()` | Create a spreadsheet pivot table as a DataFrame |
| `pop()` | Removes an element from the DataFrame |
| `pow()` | Raise the values of one DataFrame to the values of another DataFrame |
| `prod()` | Returns the product of all values in the specified axis |
| `product()` | Returns the product of the values in the specified axis |
| `quantile()` | Returns the values at the specified quantile of the specified axis |
| `query()` | Query the DataFrame |
| `radd()` | Reverse-adds the values of one DataFrame with the values of another DataFrame |
| `rdiv()` | Reverse-divides the values of one DataFrame with the values of another DataFrame |
| `reindex()` | Change the labels of the DataFrame |
| `reindex_like()` | Return an object with matching indices as other object |
| `rename()` | Change the labels of the axes |
| `rename_axis()` | Change the name of the axis |
| `reorder_levels()` | Re-order the index levels |
| `replace()` | Replace the specified values |
| `reset_index()` | Reset the index |
| `rfloordiv()` | Reverse-divides the values of one DataFrame with the values of another DataFrame |
| `rmod()` | Reverse-modules the values of one DataFrame to the values of another DataFrame |
| `rmul()` | Reverse-multiplies the values of one DataFrame with the values of another DataFrame |
| `round()` | Returns a DataFrame with all values rounded into the specified format |
| `rpow()` | Reverse-raises the values of one DataFrame up to the values of another DataFrame |
| `rsub()` | Reverse-subtracts the values of one DataFrame to the values of another DataFrame |
| `rtruediv()` | Reverse-divides the values of one DataFrame with the values of another DataFrame |
| `sample()` | Returns a random selection elements |
| `sem()` | Returns the standard error of the mean in the specified axis |
| `select_dtypes()` | Returns a DataFrame with columns of selected data types |
| `shape` | Returns the number of rows and columns of the DataFrame |
| `set_axis()` | Sets the index of the specified axis |
| `set_flags()` | Returns a new DataFrame with the specified flags |
| `set_index()` | Set the Index of the DataFrame |
| `size` | Returns the number of elements in the DataFrame |
| `skew()` | Returns the skew of the values in the specified axis |
| `sort_index()` | Sorts the DataFrame according to the labels |
| `sort_values()` | Sorts the DataFrame according to the values |
| `squeeze()` | Converts a single column DataFrame into a Series |
| `stack()` | Reshape the DataFrame from a wide table to a long table |
| `std()` | Returns the standard deviation of the values in the specified axis |
| `sum()` | Returns the sum of the values in the specified axis |
| `sub()` | Subtracts the values of a DataFrame with the specified value(s) |
| `swaplevel()` | Swaps the two specified levels |
| `T` | Turns rows into columns and columns into rows |
| `tail()` | Returns the headers and the last rows |
| `take()` | Returns the specified elements |
| `to_xarray()` | Returns an xarray object |
| `transform()` | Execute a function for each value in the DataFrame |
| `transpose()` | Turns rows into columns and columns into rows |
| `truediv()` | Divides the values of a DataFrame with the specified value(s) |
| `truncate()` | Removes elements outside of a specified set of values |
| `update()` | Update one DataFrame with the values from another DataFrame |
| `value_counts()` | Returns the number of unique rows |
| `values` | Returns the DataFrame as a NumPy array |
| `var()` | Returns the variance of the values in the specified axis |
| `where()` | Replace all values where the specified condition is False |
| `xs()` | Returns the cross-section of the DataFrame |
| `__iter__()` | Returns an iterator of the info axes |

## 19. Combining DataFrames — Concat & Merge

**Learning objectives**

By the end of this notebook, you will be able to:
- Combine DataFrames vertically and horizontally using `pd.concat()`.
- Combine related tables using `pd.merge()`.
- Understand Inner, Left, Right, and Outer joins.
- Use useful merge parameters to inspect and validate relationships.
- Build an integrated sales dataset from customers, orders, and products.

```python
# === Import Libraries
import pandas as pd
import numpy as np

# === Read CSV Files
customers = pd.read_csv("/content/Customers.csv")
orders = pd.read_csv("/content/Orders.csv")
products = pd.read_csv("/content/Products.csv")
```

```python
# === Preview the Datasets

display(customers)
display(orders)
```

**Output:**

<details open>
<summary>Output table</summary>

<table><thead><tr><th></th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Age</th></tr></thead><tbody><tr><th>0</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td></tr><tr><th>1</th><td>C002</td><td>Mona Samir</td><td>Alexandria</td><td>27</td></tr><tr><th>2</th><td>C003</td><td>Omar Khaled</td><td>Aswan</td><td>35</td></tr><tr><th>3</th><td>C004</td><td>Sara Ahmed</td><td>Mansoura</td><td>39</td></tr><tr><th>4</th><td>C005</td><td>Youssef Adel</td><td>Cairo</td><td>40</td></tr><tr><th>5</th><td>C006</td><td>Laila Nabil</td><td>Port Said</td><td>20</td></tr><tr><th>6</th><td>C007</td><td>Hany Mostafa</td><td>Tanta</td><td>43</td></tr><tr><th>7</th><td>C008</td><td>Nour Tarek</td><td>Tanta</td><td>25</td></tr><tr><th>8</th><td>C009</td><td>Dina Fathy</td><td>Cairo</td><td>51</td></tr><tr><th>9</th><td>C010</td><td>Karim Salah</td><td>Alexandria</td><td>49</td></tr><tr><th>10</th><td>C011</td><td>Mariam Ezz</td><td>Alexandria</td><td>59</td></tr><tr><th>11</th><td>C012</td><td>Tamer Wael</td><td>Luxor</td><td>51</td></tr><tr><th>12</th><td>C013</td><td>Rana Gamal</td><td>Giza</td><td>35</td></tr><tr><th>13</th><td>C014</td><td>Mahmoud Fouad</td><td>Aswan</td><td>61</td></tr><tr><th>14</th><td>C015</td><td>Salma Ashraf</td><td>Alexandria</td><td>37</td></tr><tr><th>15</th><td>C016</td><td>Khaled Ibrahim</td><td>Cairo</td><td>33</td></tr><tr><th>16</th><td>C017</td><td>Heba Mansour</td><td>Giza</td><td>58</td></tr><tr><th>17</th><td>C018</td><td>Ali Zaki</td><td>Cairo</td><td>35</td></tr><tr><th>18</th><td>C019</td><td>Noha Sherif</td><td>Aswan</td><td>22</td></tr><tr><th>19</th><td>C020</td><td>Mostafa Reda</td><td>Giza</td><td>39</td></tr><tr><th>20</th><td>C021</td><td>Aya Hussein</td><td>Tanta</td><td>54</td></tr><tr><th>21</th><td>C022</td><td>Tarek Nasser</td><td>Alexandria</td><td>27</td></tr><tr><th>22</th><td>C023</td><td>Farida Magdy</td><td>Port Said</td><td>39</td></tr><tr><th>23</th><td>C024</td><td>Amr Lotfy</td><td>Luxor</td><td>24</td></tr><tr><th>24</th><td>C025</td><td>Yasmin Badr</td><td>Tanta</td><td>49</td></tr></tbody></table>

</details>

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>C031</td><td>P003</td><td>3</td><td>2025-01-02</td></tr><tr><th>1</th><td>ORD-1002</td><td>C008</td><td>P007</td><td>2</td><td>2025-01-02</td></tr><tr><th>2</th><td>ORD-1003</td><td>C005</td><td>P003</td><td>3</td><td>2025-01-05</td></tr><tr><th>3</th><td>ORD-1004</td><td>C013</td><td>P009</td><td>1</td><td>2025-01-06</td></tr><tr><th>4</th><td>ORD-1005</td><td>C015</td><td>P006</td><td>2</td><td>2025-01-06</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>95</th><td>ORD-1096</td><td>C003</td><td>P005</td><td>3</td><td>2025-12-20</td></tr><tr><th>96</th><td>ORD-1097</td><td>C002</td><td>P009</td><td>1</td><td>2025-12-24</td></tr><tr><th>97</th><td>ORD-1098</td><td>C017</td><td>P008</td><td>2</td><td>2025-12-24</td></tr><tr><th>98</th><td>ORD-1099</td><td>C016</td><td>P006</td><td>3</td><td>2025-12-30</td></tr><tr><th>99</th><td>ORD-1100</td><td>C016</td><td>P003</td><td>1</td><td>2025-12-31</td></tr></tbody></table>
<p>100 rows × 5 columns</p>

#### 19.1 Introduction to Combining DataFrames

Real-world data is often stored in multiple tables. For example, customer details, order transactions, and product information may be stored separately.

Pandas provides two common ways to combine DataFrames:

| Method | Main Purpose | Typical Example |
|---|---|---|
| `concat()` | Stack or align DataFrames | Combine January and February sales |
| `merge()` | Match rows using common key columns | Add customer details to each order |

##### Understanding Keys

- **Primary Key:** A column that uniquely identifies each record in a table. For example, `Customer_ID` in Customers.
- **Foreign Key:** A column that refers to a primary key in another table. For example, `Customer_ID` in Orders.

A key helps us connect related records across tables.

#### 19.2 Concatenating DataFrames — `pd.concat()`

`pd.concat()` combines DataFrames along a selected axis.

##### 19.2.1 Row-wise Concatenation (`axis=0`)

Row-wise concatenation places one DataFrame below another. It is useful when two datasets have the same columns, such as monthly sales files.

```python
# === Create Monthly Sales DataFrames
january = pd.DataFrame({
    "Order_ID": [101, 102],
    "Product": ["Laptop", "Mouse"],
    "Sales": [15000, 500]
})

february = pd.DataFrame({
    "Order_ID": [103, 104],
    "Product": ["Keyboard", "Monitor"],
    "Sales": [800, 6000]
})
```

```python
january
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Product</th><th>Sales</th></tr></thead><tbody><tr><th>0</th><td>101</td><td>Laptop</td><td>15000</td></tr><tr><th>1</th><td>102</td><td>Mouse</td><td>500</td></tr></tbody></table>

```python
february
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Product</th><th>Sales</th></tr></thead><tbody><tr><th>0</th><td>103</td><td>Keyboard</td><td>800</td></tr><tr><th>1</th><td>104</td><td>Monitor</td><td>6000</td></tr></tbody></table>

```python
months = pd.concat([january , february ])   # ظهر مشكلة ان الاندكس متكرر
months
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Product</th><th>Sales</th></tr></thead><tbody><tr><th>0</th><td>101</td><td>Laptop</td><td>15000</td></tr><tr><th>1</th><td>102</td><td>Mouse</td><td>500</td></tr><tr><th>0</th><td>103</td><td>Keyboard</td><td>800</td></tr><tr><th>1</th><td>104</td><td>Monitor</td><td>6000</td></tr></tbody></table>

```python
months = pd.concat([january , february ] , ignore_index=True)
months
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Product</th><th>Sales</th></tr></thead><tbody><tr><th>0</th><td>101</td><td>Laptop</td><td>15000</td></tr><tr><th>1</th><td>102</td><td>Mouse</td><td>500</td></tr><tr><th>2</th><td>103</td><td>Keyboard</td><td>800</td></tr><tr><th>3</th><td>104</td><td>Monitor</td><td>6000</td></tr></tbody></table>

```python
months[["Order_ID"]]
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th></tr></thead><tbody><tr><th>0</th><td>101</td></tr><tr><th>1</th><td>102</td></tr><tr><th>2</th><td>103</td></tr><tr><th>3</th><td>104</td></tr></tbody></table>

```python
months = pd.concat([january , february ] , axis=1)   # column-wise concatenation -> انك تحط الاعمدة جنب بعض
months
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Product</th><th>Sales</th><th>Order_ID</th><th>Product</th><th>Sales</th></tr></thead><tbody><tr><th>0</th><td>101</td><td>Laptop</td><td>15000</td><td>103</td><td>Keyboard</td><td>800</td></tr><tr><th>1</th><td>102</td><td>Mouse</td><td>500</td><td>104</td><td>Monitor</td><td>6000</td></tr></tbody></table>

```python
months["Order_ID"]
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Order_ID</th></tr></thead><tbody><tr><th>0</th><td>101</td><td>103</td></tr><tr><th>1</th><td>102</td><td>104</td></tr></tbody></table>

```python
first_quarter = pd.concat([january, february], axis=0)
first_quarter
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Product</th><th>Sales</th></tr></thead><tbody><tr><th>0</th><td>101</td><td>Laptop</td><td>15000</td></tr><tr><th>1</th><td>102</td><td>Mouse</td><td>500</td></tr><tr><th>0</th><td>103</td><td>Keyboard</td><td>800</td></tr><tr><th>1</th><td>104</td><td>Monitor</td><td>6000</td></tr></tbody></table>

Notice that the original row indexes are preserved by default. Use `ignore_index=True` when you want Pandas to create a new sequential index.

```python
# === Reset the Index During Concatenation
first_quarter = pd.concat([january, february], ignore_index=True, axis=0)

first_quarter
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Product</th><th>Sales</th></tr></thead><tbody><tr><th>0</th><td>101</td><td>Laptop</td><td>15000</td></tr><tr><th>1</th><td>102</td><td>Mouse</td><td>500</td></tr><tr><th>2</th><td>103</td><td>Keyboard</td><td>800</td></tr><tr><th>3</th><td>104</td><td>Monitor</td><td>6000</td></tr></tbody></table>

Another Example :

```python
exam1 = pd.DataFrame({
    "Name":["Ali","Ahmed","Osama"],
    "Grade":[99,90,88]
})

exam2 = pd.DataFrame({
    "Name":["Ali","Ahmed","Osama"],
    "Grade":[100,95,80]
})
```

```python
exam1
```

**Output:**

<table><thead><tr><th></th><th>Name</th><th>Grade</th></tr></thead><tbody><tr><th>0</th><td>Ali</td><td>99</td></tr><tr><th>1</th><td>Ahmed</td><td>90</td></tr><tr><th>2</th><td>Osama</td><td>88</td></tr></tbody></table>

```python
exam2
```

**Output:**

<table><thead><tr><th></th><th>Name</th><th>Grade</th></tr></thead><tbody><tr><th>0</th><td>Ali</td><td>100</td></tr><tr><th>1</th><td>Ahmed</td><td>95</td></tr><tr><th>2</th><td>Osama</td><td>80</td></tr></tbody></table>

```python
exams =pd.concat([exam1,exam2], ignore_index=True, axis=0)
exams
```

**Output:**

<table><thead><tr><th></th><th>Name</th><th>Grade</th></tr></thead><tbody><tr><th>0</th><td>Ali</td><td>99</td></tr><tr><th>1</th><td>Ahmed</td><td>90</td></tr><tr><th>2</th><td>Osama</td><td>88</td></tr><tr><th>3</th><td>Ali</td><td>100</td></tr><tr><th>4</th><td>Ahmed</td><td>95</td></tr><tr><th>5</th><td>Osama</td><td>80</td></tr></tbody></table>

##### 19.2.2 Column-wise Concatenation (`axis=1`)

Column-wise concatenation places DataFrames beside each other. Pandas aligns rows using their index labels, not by matching a key column.

```python
# === Create Two DataFrames with Matching Indexes
customer_info = pd.DataFrame({
    "Customer_Name": ["Ali", "Mona", "Omar"]
}, index=[0, 1, 2])

customer_city = pd.DataFrame({
    "City": ["Cairo", "Giza", "Alexandria"]
}, index=[0, 1, 2])

# === Concatenate Columns
customer_details = pd.concat([customer_info, customer_city], axis=1)

display(customer_details)
```

**Output:**

<table><thead><tr><th></th><th>Customer_Name</th><th>City</th></tr></thead><tbody><tr><th>0</th><td>Ali</td><td>Cairo</td></tr><tr><th>1</th><td>Mona</td><td>Giza</td></tr><tr><th>2</th><td>Omar</td><td>Alexandria</td></tr></tbody></table>

Another Example:

```python
Students = pd.DataFrame({
    "Name":["Ali","Ahmed","Osama"]
}, index=["102","103","104"])

Grades = pd.DataFrame({
    "Grades":[100,89,20]
}, index=["102","103","104"])

students_grades = pd.concat([Students,Grades], axis=1)
students_grades
```

**Output:**

<table><thead><tr><th></th><th>Name</th><th>Grades</th></tr></thead><tbody><tr><th>102</th><td>Ali</td><td>100</td></tr><tr><th>103</th><td>Ahmed</td><td>89</td></tr><tr><th>104</th><td>Osama</td><td>20</td></tr></tbody></table>

##### 19.2.3 When Should You Use Concat?

Use `concat()` when you need to:
- Append records from multiple files with the same structure.
- Combine monthly or yearly datasets.
- Place related columns side by side when their indexes already align.

**Important:** `concat()` does not match records using a customer or product key. For key-based matching, use `merge()`.

##### Practice — Concat

```python
# =====================================
# Concat - Q1
# =====================================
#
# Question:
# Create two DataFrames named march and april, each containing Order_ID and Sales columns. Concatenate them row-wise and reset the index.
#
# Expected Output:
# One DataFrame containing all records from both months, with a sequential index starting at 0.
```

```python
import pandas as pd
import numpy as np

month_march= pd.DataFrame({"order_ID":[1,2],"sales":[100,200]})

month_april= pd.DataFrame({"order_ID":[3,4],"sales":[300,500]})

g=pd.concat([month_march,month_april],ignore_index=True)
g
```

**Output:**

<table><thead><tr><th></th><th>order_ID</th><th>sales</th></tr></thead><tbody><tr><th>0</th><td>1</td><td>100</td></tr><tr><th>1</th><td>2</td><td>200</td></tr><tr><th>2</th><td>3</td><td>300</td></tr><tr><th>3</th><td>4</td><td>500</td></tr></tbody></table>

#### 19.3 Understanding Merge — `pd.merge()`

`pd.merge()` combines DataFrames by matching values in one or more key columns.

Basic syntax:

```python
pd.merge(
    left_dataframe,
    right_dataframe,
    on="key_column",
    how="inner"
)
```

- `left`: the first DataFrame.
- `right`: the second DataFrame.
- `on`: the column used to match records when it exists in both DataFrames.
- `how`: the type of join to perform.

##### 19.3.1 Merge Customers and Orders

Both tables contain `Customer_ID`. We can use it to add customer details to order records.

```python
print(customers.columns)
print(orders.columns)
```

**Output:**

```text
Index(['Customer_ID', 'Customer_Name', 'City', 'Age'], dtype='object')
Index(['Order_ID', 'Customer_ID', 'Product_ID', 'Quantity', 'Order_Date'], dtype='object')
```

```python
# === Merge Customers with Orders
customers_orders = pd.merge(customers , orders)

customers_orders
```

**Output:**

<table><thead><tr><th></th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Age</th><th>Order_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th></tr></thead><tbody><tr><th>0</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1029</td><td>P009</td><td>3</td><td>2025-03-15</td></tr><tr><th>1</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1042</td><td>P008</td><td>4</td><td>2025-06-12</td></tr><tr><th>2</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1063</td><td>P009</td><td>4</td><td>2025-09-12</td></tr><tr><th>3</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1072</td><td>P009</td><td>4</td><td>2025-10-11</td></tr><tr><th>4</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1095</td><td>P007</td><td>2</td><td>2025-12-20</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>89</th><td>C021</td><td>Aya Hussein</td><td>Tanta</td><td>54</td><td>ORD-1006</td><td>P006</td><td>2</td><td>2025-01-09</td></tr><tr><th>90</th><td>C021</td><td>Aya Hussein</td><td>Tanta</td><td>54</td><td>ORD-1078</td><td>P006</td><td>1</td><td>2025-10-27</td></tr><tr><th>91</th><td>C022</td><td>Tarek Nasser</td><td>Alexandria</td><td>27</td><td>ORD-1066</td><td>P007</td><td>1</td><td>2025-09-26</td></tr><tr><th>92</th><td>C022</td><td>Tarek Nasser</td><td>Alexandria</td><td>27</td><td>ORD-1070</td><td>P008</td><td>2</td><td>2025-10-09</td></tr><tr><th>93</th><td>C022</td><td>Tarek Nasser</td><td>Alexandria</td><td>27</td><td>ORD-1086</td><td>P010</td><td>2</td><td>2025-11-12</td></tr></tbody></table>
<p>94 rows × 8 columns</p>

```python
customers_orders = pd.merge(customers , orders, on="Customer_ID")
customers_orders
```

**Output:**

<table><thead><tr><th></th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Age</th><th>Order_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th></tr></thead><tbody><tr><th>0</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1029</td><td>P009</td><td>3</td><td>2025-03-15</td></tr><tr><th>1</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1042</td><td>P008</td><td>4</td><td>2025-06-12</td></tr><tr><th>2</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1063</td><td>P009</td><td>4</td><td>2025-09-12</td></tr><tr><th>3</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1072</td><td>P009</td><td>4</td><td>2025-10-11</td></tr><tr><th>4</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1095</td><td>P007</td><td>2</td><td>2025-12-20</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>89</th><td>C021</td><td>Aya Hussein</td><td>Tanta</td><td>54</td><td>ORD-1006</td><td>P006</td><td>2</td><td>2025-01-09</td></tr><tr><th>90</th><td>C021</td><td>Aya Hussein</td><td>Tanta</td><td>54</td><td>ORD-1078</td><td>P006</td><td>1</td><td>2025-10-27</td></tr><tr><th>91</th><td>C022</td><td>Tarek Nasser</td><td>Alexandria</td><td>27</td><td>ORD-1066</td><td>P007</td><td>1</td><td>2025-09-26</td></tr><tr><th>92</th><td>C022</td><td>Tarek Nasser</td><td>Alexandria</td><td>27</td><td>ORD-1070</td><td>P008</td><td>2</td><td>2025-10-09</td></tr><tr><th>93</th><td>C022</td><td>Tarek Nasser</td><td>Alexandria</td><td>27</td><td>ORD-1086</td><td>P010</td><td>2</td><td>2025-11-12</td></tr></tbody></table>
<p>94 rows × 8 columns</p>

```python
# Merge Customers with Orders
customer_orders = pd.merge(
    orders,
    customers,
    on="Customer_ID",
    how="inner"
)

display(customer_orders.head())
print("Merged shape:", customer_orders.shape)
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th><th>Customer_Name</th><th>City</th><th>Age</th></tr></thead><tbody><tr><th>0</th><td>ORD-1002</td><td>C008</td><td>P007</td><td>2</td><td>2025-01-02</td><td>Nour Tarek</td><td>Tanta</td><td>25</td></tr><tr><th>1</th><td>ORD-1003</td><td>C005</td><td>P003</td><td>3</td><td>2025-01-05</td><td>Youssef Adel</td><td>Cairo</td><td>40</td></tr><tr><th>2</th><td>ORD-1004</td><td>C013</td><td>P009</td><td>1</td><td>2025-01-06</td><td>Rana Gamal</td><td>Giza</td><td>35</td></tr><tr><th>3</th><td>ORD-1005</td><td>C015</td><td>P006</td><td>2</td><td>2025-01-06</td><td>Salma Ashraf</td><td>Alexandria</td><td>37</td></tr><tr><th>4</th><td>ORD-1006</td><td>C021</td><td>P006</td><td>2</td><td>2025-01-09</td><td>Aya Hussein</td><td>Tanta</td><td>54</td></tr></tbody></table>

```text
Merged shape: (94, 8)
```

##### 19.3.2 Merge Orders and Products

Both tables contain `Product_ID`. Matching this key adds product names, categories, and prices to each order.

```python
# === Merge Orders with Products
print(customers.columns)
print(orders.columns)
print(products.columns)
```

**Output:**

```text
Index(['Customer_ID', 'Customer_Name', 'City', 'Age'], dtype='object')
Index(['Order_ID', 'Customer_ID', 'Product_ID', 'Quantity', 'Order_Date'], dtype='object')
Index(['Product_ID', 'Product_Name', 'Category', 'Unit_Price'], dtype='object')
```

```python
orders_products = pd.merge(orders,products,on="Product_ID")
orders_products
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th><th>Product_Name</th><th>Category</th><th>Unit_Price</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>C031</td><td>P003</td><td>3</td><td>2025-01-02</td><td>Headphones</td><td>Electronics</td><td>75.0</td></tr><tr><th>1</th><td>ORD-1002</td><td>C008</td><td>P007</td><td>2</td><td>2025-01-02</td><td>Sneakers</td><td>Fashion</td><td>65.0</td></tr><tr><th>2</th><td>ORD-1003</td><td>C005</td><td>P003</td><td>3</td><td>2025-01-05</td><td>Headphones</td><td>Electronics</td><td>75.0</td></tr><tr><th>3</th><td>ORD-1004</td><td>C013</td><td>P009</td><td>1</td><td>2025-01-06</td><td>T-Shirt</td><td>Fashion</td><td>18.0</td></tr><tr><th>4</th><td>ORD-1005</td><td>C015</td><td>P006</td><td>2</td><td>2025-01-06</td><td>Blender</td><td>Home &amp; Kitchen</td><td>45.0</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>90</th><td>ORD-1096</td><td>C003</td><td>P005</td><td>3</td><td>2025-12-20</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>110.0</td></tr><tr><th>91</th><td>ORD-1097</td><td>C002</td><td>P009</td><td>1</td><td>2025-12-24</td><td>T-Shirt</td><td>Fashion</td><td>18.0</td></tr><tr><th>92</th><td>ORD-1098</td><td>C017</td><td>P008</td><td>2</td><td>2025-12-24</td><td>Jeans</td><td>Fashion</td><td>40.0</td></tr><tr><th>93</th><td>ORD-1099</td><td>C016</td><td>P006</td><td>3</td><td>2025-12-30</td><td>Blender</td><td>Home &amp; Kitchen</td><td>45.0</td></tr><tr><th>94</th><td>ORD-1100</td><td>C016</td><td>P003</td><td>1</td><td>2025-12-31</td><td>Headphones</td><td>Electronics</td><td>75.0</td></tr></tbody></table>
<p>95 rows × 8 columns</p>

```python
#  Merge Orders with Products
orders_products = pd.merge(
    orders,
    products,
    on="Product_ID",
    how="inner"
)

display(orders_products.head())
print("Merged shape:", orders_products.shape)
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th><th>Product_Name</th><th>Category</th><th>Unit_Price</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>C031</td><td>P003</td><td>3</td><td>2025-01-02</td><td>Headphones</td><td>Electronics</td><td>75.0</td></tr><tr><th>1</th><td>ORD-1002</td><td>C008</td><td>P007</td><td>2</td><td>2025-01-02</td><td>Sneakers</td><td>Fashion</td><td>65.0</td></tr><tr><th>2</th><td>ORD-1003</td><td>C005</td><td>P003</td><td>3</td><td>2025-01-05</td><td>Headphones</td><td>Electronics</td><td>75.0</td></tr><tr><th>3</th><td>ORD-1004</td><td>C013</td><td>P009</td><td>1</td><td>2025-01-06</td><td>T-Shirt</td><td>Fashion</td><td>18.0</td></tr><tr><th>4</th><td>ORD-1005</td><td>C015</td><td>P006</td><td>2</td><td>2025-01-06</td><td>Blender</td><td>Home &amp; Kitchen</td><td>45.0</td></tr></tbody></table>

```text
Merged shape: (95, 8)
```

The merged result contains information from both tables for rows where the key values match. The next part explains what happens to unmatched records under different join types.

##### Practice — Merge (Q1)

```python
# =====================================
# Merge - Q1
# =====================================
#
# Question:
# Merge orders with customers using Customer_ID. Store the result in a variable named orders_with_customers.
#
# Expected Output:
# A DataFrame containing order information and the matching customer details.
```

```python
orders_with_customers = pd.merge(orders,customers,on="Customer_ID", how="inner")
orders_with_customers
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th><th>Customer_Name</th><th>City</th><th>Age</th></tr></thead><tbody><tr><th>0</th><td>ORD-1002</td><td>C008</td><td>P007</td><td>2</td><td>2025-01-02</td><td>Nour Tarek</td><td>Tanta</td><td>25</td></tr><tr><th>1</th><td>ORD-1003</td><td>C005</td><td>P003</td><td>3</td><td>2025-01-05</td><td>Youssef Adel</td><td>Cairo</td><td>40</td></tr><tr><th>2</th><td>ORD-1004</td><td>C013</td><td>P009</td><td>1</td><td>2025-01-06</td><td>Rana Gamal</td><td>Giza</td><td>35</td></tr><tr><th>3</th><td>ORD-1005</td><td>C015</td><td>P006</td><td>2</td><td>2025-01-06</td><td>Salma Ashraf</td><td>Alexandria</td><td>37</td></tr><tr><th>4</th><td>ORD-1006</td><td>C021</td><td>P006</td><td>2</td><td>2025-01-09</td><td>Aya Hussein</td><td>Tanta</td><td>54</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>89</th><td>ORD-1096</td><td>C003</td><td>P005</td><td>3</td><td>2025-12-20</td><td>Omar Khaled</td><td>Aswan</td><td>35</td></tr><tr><th>90</th><td>ORD-1097</td><td>C002</td><td>P009</td><td>1</td><td>2025-12-24</td><td>Mona Samir</td><td>Alexandria</td><td>27</td></tr><tr><th>91</th><td>ORD-1098</td><td>C017</td><td>P008</td><td>2</td><td>2025-12-24</td><td>Heba Mansour</td><td>Giza</td><td>58</td></tr><tr><th>92</th><td>ORD-1099</td><td>C016</td><td>P006</td><td>3</td><td>2025-12-30</td><td>Khaled Ibrahim</td><td>Cairo</td><td>33</td></tr><tr><th>93</th><td>ORD-1100</td><td>C016</td><td>P003</td><td>1</td><td>2025-12-31</td><td>Khaled Ibrahim</td><td>Cairo</td><td>33</td></tr></tbody></table>
<p>94 rows × 8 columns</p>

##### Practice — Merge (Q2)

```python
# =====================================
# Merge - Q2
# =====================================
#
# Question:
# Merge orders with products using Product_ID. Display only Order_ID, Product_Name, and Unit_Price.
#
# Expected Output:
# A DataFrame showing each matched order with its product name and unit price.
```

```python
orders=pd.read_csv("Orders.csv")
customers=pd.read_csv("Customers.csv")
products=pd.read_csv("Products.csv")

table=pd.merge(orders, products, on="Product_ID")


table[["Order_ID","Product_Name","Unit_Price"]]
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Product_Name</th><th>Unit_Price</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>Headphones</td><td>75.0</td></tr><tr><th>1</th><td>ORD-1002</td><td>Sneakers</td><td>65.0</td></tr><tr><th>2</th><td>ORD-1003</td><td>Headphones</td><td>75.0</td></tr><tr><th>3</th><td>ORD-1004</td><td>T-Shirt</td><td>18.0</td></tr><tr><th>4</th><td>ORD-1005</td><td>Blender</td><td>45.0</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td></tr><tr><th>90</th><td>ORD-1096</td><td>Air Fryer</td><td>110.0</td></tr><tr><th>91</th><td>ORD-1097</td><td>T-Shirt</td><td>18.0</td></tr><tr><th>92</th><td>ORD-1098</td><td>Jeans</td><td>40.0</td></tr><tr><th>93</th><td>ORD-1099</td><td>Blender</td><td>45.0</td></tr><tr><th>94</th><td>ORD-1100</td><td>Headphones</td><td>75.0</td></tr></tbody></table>
<p>95 rows × 3 columns</p>

#### 19.4 Types of Joins

The `how` parameter controls which records are retained during a merge.

| Join Type | Records Retained |
|---|---|
| `inner` | Only matching keys from both DataFrames |
| `left` | All rows from the left DataFrame and matching rows from the right |
| `right` | All rows from the right DataFrame and matching rows from the left |
| `outer` | All keys from both DataFrames |

Unmatched columns are filled with `NaN`.

##### 19.4.1 Inner Join

Returns only records whose key exists in both DataFrames.

```python
# === Inner Join
inner_customers_orders = pd.merge(customers, orders, on="Customer_ID", how="inner")

display(inner_customers_orders.head())
print("Rows:", len(inner_customers_orders))
print(inner_customers_orders['Customer_ID'].value_counts())
```

**Output:**

<table><thead><tr><th></th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Age</th><th>Order_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th></tr></thead><tbody><tr><th>0</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1029</td><td>P009</td><td>3</td><td>2025-03-15</td></tr><tr><th>1</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1042</td><td>P008</td><td>4</td><td>2025-06-12</td></tr><tr><th>2</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1063</td><td>P009</td><td>4</td><td>2025-09-12</td></tr><tr><th>3</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1072</td><td>P009</td><td>4</td><td>2025-10-11</td></tr><tr><th>4</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1095</td><td>P007</td><td>2</td><td>2025-12-20</td></tr></tbody></table>

```text
Rows: 94
Customer_ID
C018    9
C013    8
C007    7
C010    7
C015    7
C019    6
C016    5
C001    5
C002    4
C003    4
C004    4
C008    4
C017    3
C005    3
C022    3
C014    3
C011    3
C009    3
C021    2
C012    2
C006    1
C020    1
Name: count, dtype: int64
```

##### 19.4.2 Left Join

Keeps every row from the left DataFrame. If no matching row exists in the right DataFrame, the right-side columns contain `NaN`.

```python
# === Left Join
left_customers_orders = pd.merge(customers, orders, on="Customer_ID", how="left")
left_customers_orders
```

**Output:**

<table><thead><tr><th></th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Age</th><th>Order_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th></tr></thead><tbody><tr><th>0</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1029</td><td>P009</td><td>3.0</td><td>2025-03-15</td></tr><tr><th>1</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1042</td><td>P008</td><td>4.0</td><td>2025-06-12</td></tr><tr><th>2</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1063</td><td>P009</td><td>4.0</td><td>2025-09-12</td></tr><tr><th>3</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1072</td><td>P009</td><td>4.0</td><td>2025-10-11</td></tr><tr><th>4</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1095</td><td>P007</td><td>2.0</td><td>2025-12-20</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>92</th><td>C022</td><td>Tarek Nasser</td><td>Alexandria</td><td>27</td><td>ORD-1070</td><td>P008</td><td>2.0</td><td>2025-10-09</td></tr><tr><th>93</th><td>C022</td><td>Tarek Nasser</td><td>Alexandria</td><td>27</td><td>ORD-1086</td><td>P010</td><td>2.0</td><td>2025-11-12</td></tr><tr><th>94</th><td>C023</td><td>Farida Magdy</td><td>Port Said</td><td>39</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td></tr><tr><th>95</th><td>C024</td><td>Amr Lotfy</td><td>Luxor</td><td>24</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td></tr><tr><th>96</th><td>C025</td><td>Yasmin Badr</td><td>Tanta</td><td>49</td><td>NaN</td><td>NaN</td><td>NaN</td><td>NaN</td></tr></tbody></table>
<p>97 rows × 8 columns</p>

```python
# left_customers_orders["Order_Date"].value_counts(dropna=False)
```

```python
# === Left Join
left_customers_orders = pd.merge(customers, orders, on="Customer_ID", how="left", indicator="From Table?")

display(left_customers_orders.head())
print("Rows:", len(left_customers_orders))
```

**Output:**

<table><thead><tr><th></th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Age</th><th>Order_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th><th>From Table?</th></tr></thead><tbody><tr><th>0</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1029</td><td>P009</td><td>3.0</td><td>2025-03-15</td><td>both</td></tr><tr><th>1</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1042</td><td>P008</td><td>4.0</td><td>2025-06-12</td><td>both</td></tr><tr><th>2</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1063</td><td>P009</td><td>4.0</td><td>2025-09-12</td><td>both</td></tr><tr><th>3</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1072</td><td>P009</td><td>4.0</td><td>2025-10-11</td><td>both</td></tr><tr><th>4</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52</td><td>ORD-1095</td><td>P007</td><td>2.0</td><td>2025-12-20</td><td>both</td></tr></tbody></table>

```text
Rows: 97
```

##### 19.4.3 Right Join

Keeps every row from the right DataFrame, including rows that have no matching key in the left DataFrame.

```python
# === Right Join
right_customers_orders = pd.merge(customers, orders, on="Customer_ID", how="right")

display(right_customers_orders.head())
print("Rows:", len(right_customers_orders))
```

**Output:**

<table><thead><tr><th></th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Age</th><th>Order_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th></tr></thead><tbody><tr><th>0</th><td>C031</td><td>NaN</td><td>NaN</td><td>NaN</td><td>ORD-1001</td><td>P003</td><td>3</td><td>2025-01-02</td></tr><tr><th>1</th><td>C008</td><td>Nour Tarek</td><td>Tanta</td><td>25.0</td><td>ORD-1002</td><td>P007</td><td>2</td><td>2025-01-02</td></tr><tr><th>2</th><td>C005</td><td>Youssef Adel</td><td>Cairo</td><td>40.0</td><td>ORD-1003</td><td>P003</td><td>3</td><td>2025-01-05</td></tr><tr><th>3</th><td>C013</td><td>Rana Gamal</td><td>Giza</td><td>35.0</td><td>ORD-1004</td><td>P009</td><td>1</td><td>2025-01-06</td></tr><tr><th>4</th><td>C015</td><td>Salma Ashraf</td><td>Alexandria</td><td>37.0</td><td>ORD-1005</td><td>P006</td><td>2</td><td>2025-01-06</td></tr></tbody></table>

```text
Rows: 100
```

##### 19.4.4 Outer Join

Keeps all records from both DataFrames. Unmatched records from either side remain in the result, with missing values where no match exists.

```python
# === Outer Join
outer_customers_orders = pd.merge(customers, orders, on="Customer_ID", how="outer")

display(outer_customers_orders.head())
print("Rows:", len(outer_customers_orders))
```

**Output:**

<table><thead><tr><th></th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Age</th><th>Order_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th></tr></thead><tbody><tr><th>0</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52.0</td><td>ORD-1029</td><td>P009</td><td>3.0</td><td>2025-03-15</td></tr><tr><th>1</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52.0</td><td>ORD-1042</td><td>P008</td><td>4.0</td><td>2025-06-12</td></tr><tr><th>2</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52.0</td><td>ORD-1063</td><td>P009</td><td>4.0</td><td>2025-09-12</td></tr><tr><th>3</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52.0</td><td>ORD-1072</td><td>P009</td><td>4.0</td><td>2025-10-11</td></tr><tr><th>4</th><td>C001</td><td>Ahmed Hassan</td><td>Tanta</td><td>52.0</td><td>ORD-1095</td><td>P007</td><td>2.0</td><td>2025-12-20</td></tr></tbody></table>

```text
Rows: 103
```

##### 19.4.5 Compare Join Results

Use the same two tables and compare the number of rows returned by each join type. The exact counts depend on the CSV data.

```python
# === Compare Join Types
join_comparison = {
    "Inner": len(pd.merge(customers, orders, on="Customer_ID", how="inner")),
    "Left": len(pd.merge(customers, orders, on="Customer_ID", how="left")),
    "Right": len(pd.merge(customers, orders, on="Customer_ID", how="right")),
    "Outer": len(pd.merge(customers, orders, on="Customer_ID", how="outer"))
}

pd.DataFrame(
    list(join_comparison.items()),
    columns=["Join_Type", "Row_Count"]
)
```

**Output:**

<table><thead><tr><th></th><th>Join_Type</th><th>Row_Count</th></tr></thead><tbody><tr><th>0</th><td>Inner</td><td>94</td></tr><tr><th>1</th><td>Left</td><td>97</td></tr><tr><th>2</th><td>Right</td><td>100</td></tr><tr><th>3</th><td>Outer</td><td>103</td></tr></tbody></table>

##### Practice — Join Types (Q1)

```python
# =====================================
# Join Types - Q1
# =====================================
#
# Question:
# Perform a left join between orders and products using Product_ID. Display Order_ID, Product_ID, and Product_Name.
#
# Expected Output:
# All order records should remain, including orders whose Product_ID has no match.
```

```python
left_orders_products = pd.merge(orders,products,on="Product_ID",how="left")
left_orders_products[["Order_ID","Product_ID","Product_Name"]]
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Product_ID</th><th>Product_Name</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>P003</td><td>Headphones</td></tr><tr><th>1</th><td>ORD-1002</td><td>P007</td><td>Sneakers</td></tr><tr><th>2</th><td>ORD-1003</td><td>P003</td><td>Headphones</td></tr><tr><th>3</th><td>ORD-1004</td><td>P009</td><td>T-Shirt</td></tr><tr><th>4</th><td>ORD-1005</td><td>P006</td><td>Blender</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td></tr><tr><th>95</th><td>ORD-1096</td><td>P005</td><td>Air Fryer</td></tr><tr><th>96</th><td>ORD-1097</td><td>P009</td><td>T-Shirt</td></tr><tr><th>97</th><td>ORD-1098</td><td>P008</td><td>Jeans</td></tr><tr><th>98</th><td>ORD-1099</td><td>P006</td><td>Blender</td></tr><tr><th>99</th><td>ORD-1100</td><td>P003</td><td>Headphones</td></tr></tbody></table>
<p>100 rows × 3 columns</p>

##### Practice — Join Types (Q2)

```python
# =====================================
# Join Types - Q2
# =====================================
#
# Question:
# Perform an outer join between customers and orders using Customer_ID. Identify rows where the customer information is missing.
#
# Expected Output:
# A result that retains all customer and order keys, including unmatched records.
```

```python
right_customers_orders = pd.merge(customers,orders,on="Customer_ID",how="right")
right_customers_orders
```

**Output:**

<table><thead><tr><th></th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Age</th><th>Order_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th></tr></thead><tbody><tr><th>0</th><td>C031</td><td>NaN</td><td>NaN</td><td>NaN</td><td>ORD-1001</td><td>P003</td><td>3</td><td>2025-01-02</td></tr><tr><th>1</th><td>C008</td><td>Nour Tarek</td><td>Tanta</td><td>25.0</td><td>ORD-1002</td><td>P007</td><td>2</td><td>2025-01-02</td></tr><tr><th>2</th><td>C005</td><td>Youssef Adel</td><td>Cairo</td><td>40.0</td><td>ORD-1003</td><td>P003</td><td>3</td><td>2025-01-05</td></tr><tr><th>3</th><td>C013</td><td>Rana Gamal</td><td>Giza</td><td>35.0</td><td>ORD-1004</td><td>P009</td><td>1</td><td>2025-01-06</td></tr><tr><th>4</th><td>C015</td><td>Salma Ashraf</td><td>Alexandria</td><td>37.0</td><td>ORD-1005</td><td>P006</td><td>2</td><td>2025-01-06</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>95</th><td>C003</td><td>Omar Khaled</td><td>Aswan</td><td>35.0</td><td>ORD-1096</td><td>P005</td><td>3</td><td>2025-12-20</td></tr><tr><th>96</th><td>C002</td><td>Mona Samir</td><td>Alexandria</td><td>27.0</td><td>ORD-1097</td><td>P009</td><td>1</td><td>2025-12-24</td></tr><tr><th>97</th><td>C017</td><td>Heba Mansour</td><td>Giza</td><td>58.0</td><td>ORD-1098</td><td>P008</td><td>2</td><td>2025-12-24</td></tr><tr><th>98</th><td>C016</td><td>Khaled Ibrahim</td><td>Cairo</td><td>33.0</td><td>ORD-1099</td><td>P006</td><td>3</td><td>2025-12-30</td></tr><tr><th>99</th><td>C016</td><td>Khaled Ibrahim</td><td>Cairo</td><td>33.0</td><td>ORD-1100</td><td>P003</td><td>1</td><td>2025-12-31</td></tr></tbody></table>
<p>100 rows × 8 columns</p>

#### 19.5 Practical Project — Build an Integrated Sales Dataset

In this project, we will combine the three business tables into one dataset that contains customer, order, and product information.

We will use left joins starting from Orders so that every order remains visible, including orders with unmatched customer or product IDs.

```python
pd.merge(orders, products , on="Product_ID", how="left")
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th><th>Product_Name</th><th>Category</th><th>Unit_Price</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>C031</td><td>P003</td><td>3</td><td>2025-01-02</td><td>Headphones</td><td>Electronics</td><td>75.0</td></tr><tr><th>1</th><td>ORD-1002</td><td>C008</td><td>P007</td><td>2</td><td>2025-01-02</td><td>Sneakers</td><td>Fashion</td><td>65.0</td></tr><tr><th>2</th><td>ORD-1003</td><td>C005</td><td>P003</td><td>3</td><td>2025-01-05</td><td>Headphones</td><td>Electronics</td><td>75.0</td></tr><tr><th>3</th><td>ORD-1004</td><td>C013</td><td>P009</td><td>1</td><td>2025-01-06</td><td>T-Shirt</td><td>Fashion</td><td>18.0</td></tr><tr><th>4</th><td>ORD-1005</td><td>C015</td><td>P006</td><td>2</td><td>2025-01-06</td><td>Blender</td><td>Home &amp; Kitchen</td><td>45.0</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>95</th><td>ORD-1096</td><td>C003</td><td>P005</td><td>3</td><td>2025-12-20</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>110.0</td></tr><tr><th>96</th><td>ORD-1097</td><td>C002</td><td>P009</td><td>1</td><td>2025-12-24</td><td>T-Shirt</td><td>Fashion</td><td>18.0</td></tr><tr><th>97</th><td>ORD-1098</td><td>C017</td><td>P008</td><td>2</td><td>2025-12-24</td><td>Jeans</td><td>Fashion</td><td>40.0</td></tr><tr><th>98</th><td>ORD-1099</td><td>C016</td><td>P006</td><td>3</td><td>2025-12-30</td><td>Blender</td><td>Home &amp; Kitchen</td><td>45.0</td></tr><tr><th>99</th><td>ORD-1100</td><td>C016</td><td>P003</td><td>1</td><td>2025-12-31</td><td>Headphones</td><td>Electronics</td><td>75.0</td></tr></tbody></table>
<p>100 rows × 8 columns</p>

```python
# sales = pd.merge(
#     customers,
#     pd.merge(orders, products , on="Product_ID", how="left"),
#     on="Customer_ID",
#     how="left",
#     indicator="Customer_Match"
# )
```

```python
# === Merge Orders with Customers
sales = pd.merge(
    orders,
    customers,
    on="Customer_ID",
    how="left",
    indicator="Customer_Match"
)
sales
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th><th>Customer_Name</th><th>City</th><th>Age</th><th>Customer_Match</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>C031</td><td>P003</td><td>3</td><td>2025-01-02</td><td>NaN</td><td>NaN</td><td>NaN</td><td>left_only</td></tr><tr><th>1</th><td>ORD-1002</td><td>C008</td><td>P007</td><td>2</td><td>2025-01-02</td><td>Nour Tarek</td><td>Tanta</td><td>25.0</td><td>both</td></tr><tr><th>2</th><td>ORD-1003</td><td>C005</td><td>P003</td><td>3</td><td>2025-01-05</td><td>Youssef Adel</td><td>Cairo</td><td>40.0</td><td>both</td></tr><tr><th>3</th><td>ORD-1004</td><td>C013</td><td>P009</td><td>1</td><td>2025-01-06</td><td>Rana Gamal</td><td>Giza</td><td>35.0</td><td>both</td></tr><tr><th>4</th><td>ORD-1005</td><td>C015</td><td>P006</td><td>2</td><td>2025-01-06</td><td>Salma Ashraf</td><td>Alexandria</td><td>37.0</td><td>both</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>95</th><td>ORD-1096</td><td>C003</td><td>P005</td><td>3</td><td>2025-12-20</td><td>Omar Khaled</td><td>Aswan</td><td>35.0</td><td>both</td></tr><tr><th>96</th><td>ORD-1097</td><td>C002</td><td>P009</td><td>1</td><td>2025-12-24</td><td>Mona Samir</td><td>Alexandria</td><td>27.0</td><td>both</td></tr><tr><th>97</th><td>ORD-1098</td><td>C017</td><td>P008</td><td>2</td><td>2025-12-24</td><td>Heba Mansour</td><td>Giza</td><td>58.0</td><td>both</td></tr><tr><th>98</th><td>ORD-1099</td><td>C016</td><td>P006</td><td>3</td><td>2025-12-30</td><td>Khaled Ibrahim</td><td>Cairo</td><td>33.0</td><td>both</td></tr><tr><th>99</th><td>ORD-1100</td><td>C016</td><td>P003</td><td>1</td><td>2025-12-31</td><td>Khaled Ibrahim</td><td>Cairo</td><td>33.0</td><td>both</td></tr></tbody></table>
<p>100 rows × 9 columns</p>

```python
# === Merge the Result with Products
sales = pd.merge(
    sales,
    products,
    on="Product_ID",
    how="left",
    indicator="Product_Match"
)

sales
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Product_ID</th><th>Quantity</th><th>Order_Date</th><th>Customer_Name</th><th>City</th><th>Age</th><th>Customer_Match</th><th>Product_Name</th><th>Category</th><th>Unit_Price</th><th>Product_Match</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>C031</td><td>P003</td><td>3</td><td>2025-01-02</td><td>NaN</td><td>NaN</td><td>NaN</td><td>left_only</td><td>Headphones</td><td>Electronics</td><td>75.0</td><td>both</td></tr><tr><th>1</th><td>ORD-1002</td><td>C008</td><td>P007</td><td>2</td><td>2025-01-02</td><td>Nour Tarek</td><td>Tanta</td><td>25.0</td><td>both</td><td>Sneakers</td><td>Fashion</td><td>65.0</td><td>both</td></tr><tr><th>2</th><td>ORD-1003</td><td>C005</td><td>P003</td><td>3</td><td>2025-01-05</td><td>Youssef Adel</td><td>Cairo</td><td>40.0</td><td>both</td><td>Headphones</td><td>Electronics</td><td>75.0</td><td>both</td></tr><tr><th>3</th><td>ORD-1004</td><td>C013</td><td>P009</td><td>1</td><td>2025-01-06</td><td>Rana Gamal</td><td>Giza</td><td>35.0</td><td>both</td><td>T-Shirt</td><td>Fashion</td><td>18.0</td><td>both</td></tr><tr><th>4</th><td>ORD-1005</td><td>C015</td><td>P006</td><td>2</td><td>2025-01-06</td><td>Salma Ashraf</td><td>Alexandria</td><td>37.0</td><td>both</td><td>Blender</td><td>Home &amp; Kitchen</td><td>45.0</td><td>both</td></tr><tr><th>...</th><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td><td>...</td></tr><tr><th>95</th><td>ORD-1096</td><td>C003</td><td>P005</td><td>3</td><td>2025-12-20</td><td>Omar Khaled</td><td>Aswan</td><td>35.0</td><td>both</td><td>Air Fryer</td><td>Home &amp; Kitchen</td><td>110.0</td><td>both</td></tr><tr><th>96</th><td>ORD-1097</td><td>C002</td><td>P009</td><td>1</td><td>2025-12-24</td><td>Mona Samir</td><td>Alexandria</td><td>27.0</td><td>both</td><td>T-Shirt</td><td>Fashion</td><td>18.0</td><td>both</td></tr><tr><th>97</th><td>ORD-1098</td><td>C017</td><td>P008</td><td>2</td><td>2025-12-24</td><td>Heba Mansour</td><td>Giza</td><td>58.0</td><td>both</td><td>Jeans</td><td>Fashion</td><td>40.0</td><td>both</td></tr><tr><th>98</th><td>ORD-1099</td><td>C016</td><td>P006</td><td>3</td><td>2025-12-30</td><td>Khaled Ibrahim</td><td>Cairo</td><td>33.0</td><td>both</td><td>Blender</td><td>Home &amp; Kitchen</td><td>45.0</td><td>both</td></tr><tr><th>99</th><td>ORD-1100</td><td>C016</td><td>P003</td><td>1</td><td>2025-12-31</td><td>Khaled Ibrahim</td><td>Cairo</td><td>33.0</td><td>both</td><td>Headphones</td><td>Electronics</td><td>75.0</td><td>both</td></tr></tbody></table>
<p>100 rows × 13 columns</p>

##### 19.5.1 Identify Unmatched Records

The indicator columns show whether each order found a matching customer and product record.

```python
# === Count Customer Match Status
print("Customer matching status:")
sales["Customer_Match"].value_counts(dropna=False)
```

**Output:**

```text
Customer matching status:
```

<table><thead><tr><th></th><th>count</th></tr><tr><th>Customer_Match</th><th></th></tr></thead><tbody><tr><th>both</th><td>94</td></tr><tr><th>left_only</th><td>6</td></tr><tr><th>right_only</th><td>0</td></tr></tbody></table>

```python
# === Count Product Match Status
print("Product matching status:")
sales["Product_Match"].value_counts(dropna=False)
```

**Output:**

```text
Product matching status:
```

<table><thead><tr><th></th><th>count</th></tr><tr><th>Product_Match</th><th></th></tr></thead><tbody><tr><th>both</th><td>95</td></tr><tr><th>left_only</th><td>5</td></tr><tr><th>right_only</th><td>0</td></tr></tbody></table>

```python
# === Display Orders with Unmatched Customers
unmatched_customers = sales[sales["Customer_Match"] == "left_only"]
unmatched_customers[["Order_ID", "Customer_ID", "Customer_Match"]]
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_ID</th><th>Customer_Match</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>C031</td><td>left_only</td></tr><tr><th>25</th><td>ORD-1026</td><td>C030</td><td>left_only</td></tr><tr><th>37</th><td>ORD-1038</td><td>C027</td><td>left_only</td></tr><tr><th>43</th><td>ORD-1044</td><td>C028</td><td>left_only</td></tr><tr><th>70</th><td>ORD-1071</td><td>C026</td><td>left_only</td></tr><tr><th>72</th><td>ORD-1073</td><td>C026</td><td>left_only</td></tr></tbody></table>

```python
# === Display Orders with Unmatched Products
unmatched_products = sales[sales["Product_Match"] == "left_only"]
unmatched_products[["Order_ID", "Product_ID", "Product_Match"]]
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Product_ID</th><th>Product_Match</th></tr></thead><tbody><tr><th>7</th><td>ORD-1008</td><td>P020</td><td>left_only</td></tr><tr><th>15</th><td>ORD-1016</td><td>P014</td><td>left_only</td></tr><tr><th>76</th><td>ORD-1077</td><td>P013</td><td>left_only</td></tr><tr><th>81</th><td>ORD-1082</td><td>P015</td><td>left_only</td></tr><tr><th>88</th><td>ORD-1089</td><td>P013</td><td>left_only</td></tr></tbody></table>

##### 19.5.2 Calculate Revenue

Revenue is calculated by multiplying the quantity ordered by the unit price.

If a product ID is unmatched, its unit price and revenue will remain missing until the product information is corrected.

```python
# === Calculate Revenue
sales["Revenue"] = sales["Quantity"] * sales["Unit_Price"]

sales[[ "Order_ID", "Customer_Name", "Product_Name",
        "Quantity", "Unit_Price", "Revenue" ]].head(10)
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Customer_Name</th><th>Product_Name</th><th>Quantity</th><th>Unit_Price</th><th>Revenue</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>NaN</td><td>Headphones</td><td>3</td><td>75.0</td><td>225.0</td></tr><tr><th>1</th><td>ORD-1002</td><td>Nour Tarek</td><td>Sneakers</td><td>2</td><td>65.0</td><td>130.0</td></tr><tr><th>2</th><td>ORD-1003</td><td>Youssef Adel</td><td>Headphones</td><td>3</td><td>75.0</td><td>225.0</td></tr><tr><th>3</th><td>ORD-1004</td><td>Rana Gamal</td><td>T-Shirt</td><td>1</td><td>18.0</td><td>18.0</td></tr><tr><th>4</th><td>ORD-1005</td><td>Salma Ashraf</td><td>Blender</td><td>2</td><td>45.0</td><td>90.0</td></tr><tr><th>5</th><td>ORD-1006</td><td>Aya Hussein</td><td>Blender</td><td>2</td><td>45.0</td><td>90.0</td></tr><tr><th>6</th><td>ORD-1007</td><td>Karim Salah</td><td>Air Fryer</td><td>4</td><td>110.0</td><td>440.0</td></tr><tr><th>7</th><td>ORD-1008</td><td>Sara Ahmed</td><td>NaN</td><td>2</td><td>NaN</td><td>NaN</td></tr><tr><th>8</th><td>ORD-1009</td><td>Noha Sherif</td><td>Blender</td><td>1</td><td>45.0</td><td>45.0</td></tr><tr><th>9</th><td>ORD-1010</td><td>Mahmoud Fouad</td><td>Headphones</td><td>2</td><td>75.0</td><td>150.0</td></tr></tbody></table>

```python
sales.columns
```

**Output:**

```text
Index(['Order_ID', 'Customer_ID', 'Product_ID', 'Quantity', 'Order_Date',
       'Customer_Name', 'City', 'Age', 'Customer_Match', 'Product_Name',
       'Category', 'Unit_Price', 'Product_Match', 'Revenue'],
      dtype='object')
```

##### 19.5.3 Create the Final Integrated Dataset

Select the most useful columns for a sales analysis dataset.

```python
# === Select Final Columns
final_sales = sales[[
    "Order_ID",
    "Order_Date",
    "Customer_ID",
    "Customer_Name",
    "City",
    "Product_ID",
    "Product_Name",
    "Category",
    "Quantity",
    "Unit_Price",
    "Revenue",
    "Customer_Match",
    "Product_Match"
]].copy()

display(final_sales.head())
print("Final dataset shape:", final_sales.shape)
```

**Output:**

<table><thead><tr><th></th><th>Order_ID</th><th>Order_Date</th><th>Customer_ID</th><th>Customer_Name</th><th>City</th><th>Product_ID</th><th>Product_Name</th><th>Category</th><th>Quantity</th><th>Unit_Price</th><th>Revenue</th><th>Customer_Match</th><th>Product_Match</th></tr></thead><tbody><tr><th>0</th><td>ORD-1001</td><td>2025-01-02</td><td>C031</td><td>NaN</td><td>NaN</td><td>P003</td><td>Headphones</td><td>Electronics</td><td>3</td><td>75.0</td><td>225.0</td><td>left_only</td><td>both</td></tr><tr><th>1</th><td>ORD-1002</td><td>2025-01-02</td><td>C008</td><td>Nour Tarek</td><td>Tanta</td><td>P007</td><td>Sneakers</td><td>Fashion</td><td>2</td><td>65.0</td><td>130.0</td><td>both</td><td>both</td></tr><tr><th>2</th><td>ORD-1003</td><td>2025-01-05</td><td>C005</td><td>Youssef Adel</td><td>Cairo</td><td>P003</td><td>Headphones</td><td>Electronics</td><td>3</td><td>75.0</td><td>225.0</td><td>both</td><td>both</td></tr><tr><th>3</th><td>ORD-1004</td><td>2025-01-06</td><td>C013</td><td>Rana Gamal</td><td>Giza</td><td>P009</td><td>T-Shirt</td><td>Fashion</td><td>1</td><td>18.0</td><td>18.0</td><td>both</td><td>both</td></tr><tr><th>4</th><td>ORD-1005</td><td>2025-01-06</td><td>C015</td><td>Salma Ashraf</td><td>Alexandria</td><td>P006</td><td>Blender</td><td>Home &amp; Kitchen</td><td>2</td><td>45.0</td><td>90.0</td><td>both</td><td>both</td></tr></tbody></table>

```text
Final dataset shape: (100, 13)
```

##### 19.5.4 Simple Business Analysis

Use the integrated dataset to answer a few business questions. These are examples of analysis made possible after combining the tables.

```python
# === Total Revenue
print("Total Revenue:", final_sales["Revenue"].sum())

# === Revenue by Product Category
revenue_by_category = (
    final_sales.groupby("Category", dropna=False)["Revenue"]
    .sum()
    .sort_values(ascending=False)
)

display(revenue_by_category)

# === Quantity Sold by Product
quantity_by_product = (
    final_sales.groupby("Product_Name", dropna=False)["Quantity"]
    .sum()
    .sort_values(ascending=False)
)

display(quantity_by_product)

# === Orders by City
orders_by_city = (
    final_sales.groupby("City", dropna=False)["Order_ID"]
    .nunique()
    .sort_values(ascending=False)
)

display(orders_by_city)
```

**Output:**

```text
Total Revenue: 16217.0
```

<table><thead><tr><th></th><th>Revenue</th></tr><tr><th>Category</th><th></th></tr></thead><tbody><tr><th>Electronics</th><td>9375.0</td></tr><tr><th>Fashion</th><td>3002.0</td></tr><tr><th>Home &amp; Kitchen</th><td>2860.0</td></tr><tr><th>Books</th><td>980.0</td></tr><tr><th>NaN</th><td>0.0</td></tr></tbody></table>

<table><thead><tr><th></th><th>Quantity</th></tr><tr><th>Product_Name</th><th></th></tr></thead><tbody><tr><th>T-Shirt</th><td>39</td></tr><tr><th>Headphones</th><td>33</td></tr><tr><th>Textbook</th><td>28</td></tr><tr><th>Jeans</th><td>25</td></tr><tr><th>Blender</th><td>22</td></tr><tr><th>Sneakers</th><td>20</td></tr><tr><th>Air Fryer</th><td>17</td></tr><tr><th>Smartwatch</th><td>13</td></tr><tr><th>NaN</th><td>10</td></tr><tr><th>Smartphone</th><td>4</td></tr><tr><th>Laptop</th><td>3</td></tr></tbody></table>

<table><thead><tr><th></th><th>Order_ID</th></tr><tr><th>City</th><th></th></tr></thead><tbody><tr><th>Alexandria</th><td>24</td></tr><tr><th>Cairo</th><td>20</td></tr><tr><th>Tanta</th><td>18</td></tr><tr><th>Aswan</th><td>13</td></tr><tr><th>Giza</th><td>12</td></tr><tr><th>NaN</th><td>6</td></tr><tr><th>Mansoura</th><td>4</td></tr><tr><th>Luxor</th><td>2</td></tr><tr><th>Port Said</th><td>1</td></tr></tbody></table>

##### 19.5.5 Export the Integrated Dataset

Save the final result as a new CSV file so it can be used in another analysis or visualization tool.

```python
# === Export Final Sales Dataset
final_sales.to_csv("Integrated_Sales.csv", index=False)

print("Integrated_Sales.csv has been created.")
```

**Output:**

```text
Integrated_Sales.csv has been created.
```

#### 19.6 Concat & Merge — Summary & Final Review

##### Key Takeaways

- `pd.concat()` stacks or aligns DataFrames along an axis.
- `pd.merge()` combines related records using matching key columns.
- `how` controls which records are retained during a merge.
- `indicator=True` helps identify matched and unmatched records.
- Combining separate tables can create a richer dataset for business analysis.

##### Final Review Questions

1. What is the main difference between `concat()` and `merge()`?
2. What is the difference between `axis=0` and `axis=1` in `pd.concat()`?
3. Which join type keeps all rows from the left DataFrame?
4. What information does the `_merge` column provide when `indicator=True` is used?
5. Why is it useful to validate a one-to-many relationship when merging Customers and Orders?

Try to answer these questions without looking back at the examples.

## 20. Correlation in Pandas

**Correlation** measures the strength and direction of the relationship between two numeric variables. The result is a **correlation coefficient** between `-1` and `1`.

| Value | Meaning |
|---|---|
| Close to `1` | Strong positive relationship: when one variable increases, the other tends to increase |
| Close to `-1` | Strong negative relationship: when one variable increases, the other tends to decrease |
| Close to `0` | Little or no linear relationship |

#### 20.1 `corr()` Basics

| Function | Purpose |
|---|---|
| `df["col1"].corr(df["col2"])` | Correlation between two columns (returns one number) |
| `df.corr(numeric_only=True)` | Correlation matrix between all numeric columns |

```python
study = pd.DataFrame({
    "Name": ["Ali", "Mona", "Omar", "Sara", "Hany"],
    "Study_Hours": [1, 2, 3, 4, 5],
    "Score": [50, 55, 65, 70, 85],
    "Absences": [8, 7, 5, 3, 1]
})

# Correlation between two columns
print(study["Study_Hours"].corr(study["Score"]))
```

**Output:**

```text
0.9814954576223637
```

```python
# Correlation matrix for all numeric columns
print(study.corr(numeric_only=True))
```

**Output:**

```text
             Study_Hours     Score  Absences
Study_Hours     1.000000  0.981495 -0.993884
Score           0.981495  1.000000 -0.988244
Absences       -0.993884 -0.988244  1.000000
```

##### Correlation Methods

| Method | Use |
|---|---|
| `pearson` (default) | Linear relationship between numeric values |
| `spearman` | Rank-based; relationships that move in one direction, even if not linear |
| `kendall` | Rank-based; compares the order of pairs of values |

```python
print(round(study["Study_Hours"].corr(study["Score"], method="spearman"), 2))
```

**Output:**

```text
1.0
```

**Important notes:**
- `corr()` works with numbers. A Yes/No column must first be converted to `1` / `0` using `map()`.
- Correlation does not imply causation.
- A value close to `0` means there is no *linear* relationship; another type of relationship may still exist.

#### 20.2 Shopping Tasks — Load the Data

- Load the Data
- Display the First 5 Entries
- Display the Last 5 Entries
- View Dataset Information
- Generate Descriptive Statistics (Numeric and Categorical Data)

```python
import pandas as pd
import numpy as np
```

```python
df = pd.read_csv("/content/shopping_trends (1).csv")
df.head()
```

**Output:**

<table><thead><tr><th></th><th>Customer ID</th><th>Age</th><th>Gender</th><th>Item Purchased</th><th>Category</th><th>Purchase Amount (USD)</th><th>Location</th><th>Size</th><th>Color</th><th>Season</th><th>Review Rating</th><th>Subscription Status</th><th>Payment Method</th><th>Shipping Type</th><th>Discount Applied</th><th>Promo Code Used</th><th>Previous Purchases</th><th>Preferred Payment Method</th><th>Frequency of Purchases</th></tr></thead><tbody><tr><th>0</th><td>1</td><td>55</td><td>Male</td><td>Blouse</td><td>Clothing</td><td>53</td><td>Kentucky</td><td>L</td><td>Gray</td><td>Winter</td><td>3.1</td><td>Yes</td><td>Credit Card</td><td>Express</td><td>Yes</td><td>Yes</td><td>14</td><td>Venmo</td><td>Fortnightly</td></tr><tr><th>1</th><td>2</td><td>19</td><td>Male</td><td>Sweater</td><td>Clothing</td><td>64</td><td>Maine</td><td>L</td><td>Maroon</td><td>Winter</td><td>3.1</td><td>Yes</td><td>Bank Transfer</td><td>Express</td><td>Yes</td><td>Yes</td><td>2</td><td>Cash</td><td>Fortnightly</td></tr><tr><th>2</th><td>3</td><td>50</td><td>Male</td><td>Jeans</td><td>Clothing</td><td>73</td><td>Massachusetts</td><td>S</td><td>Maroon</td><td>Spring</td><td>3.1</td><td>Yes</td><td>Cash</td><td>Free Shipping</td><td>Yes</td><td>Yes</td><td>23</td><td>Credit Card</td><td>Weekly</td></tr><tr><th>3</th><td>4</td><td>21</td><td>Male</td><td>Sandals</td><td>Footwear</td><td>90</td><td>Rhode Island</td><td>M</td><td>Maroon</td><td>Spring</td><td>3.5</td><td>Yes</td><td>PayPal</td><td>Next Day Air</td><td>Yes</td><td>Yes</td><td>49</td><td>PayPal</td><td>Weekly</td></tr><tr><th>4</th><td>5</td><td>45</td><td>Male</td><td>Blouse</td><td>Clothing</td><td>49</td><td>Oregon</td><td>M</td><td>Turquoise</td><td>Spring</td><td>2.7</td><td>Yes</td><td>Cash</td><td>Free Shipping</td><td>Yes</td><td>Yes</td><td>31</td><td>PayPal</td><td>Annually</td></tr></tbody></table>

```python
df.tail()
```

**Output:**

<table><thead><tr><th></th><th>Customer ID</th><th>Age</th><th>Gender</th><th>Item Purchased</th><th>Category</th><th>Purchase Amount (USD)</th><th>Location</th><th>Size</th><th>Color</th><th>Season</th><th>Review Rating</th><th>Subscription Status</th><th>Payment Method</th><th>Shipping Type</th><th>Discount Applied</th><th>Promo Code Used</th><th>Previous Purchases</th><th>Preferred Payment Method</th><th>Frequency of Purchases</th></tr></thead><tbody><tr><th>3895</th><td>3896</td><td>40</td><td>Female</td><td>Hoodie</td><td>Clothing</td><td>28</td><td>Virginia</td><td>L</td><td>Turquoise</td><td>Summer</td><td>4.2</td><td>No</td><td>Cash</td><td>2-Day Shipping</td><td>No</td><td>No</td><td>32</td><td>Venmo</td><td>Weekly</td></tr><tr><th>3896</th><td>3897</td><td>52</td><td>Female</td><td>Backpack</td><td>Accessories</td><td>49</td><td>Iowa</td><td>L</td><td>White</td><td>Spring</td><td>4.5</td><td>No</td><td>PayPal</td><td>Store Pickup</td><td>No</td><td>No</td><td>41</td><td>Bank Transfer</td><td>Bi-Weekly</td></tr><tr><th>3897</th><td>3898</td><td>46</td><td>Female</td><td>Belt</td><td>Accessories</td><td>33</td><td>New Jersey</td><td>L</td><td>Green</td><td>Spring</td><td>2.9</td><td>No</td><td>Credit Card</td><td>Standard</td><td>No</td><td>No</td><td>24</td><td>Venmo</td><td>Quarterly</td></tr><tr><th>3898</th><td>3899</td><td>44</td><td>Female</td><td>Shoes</td><td>Footwear</td><td>77</td><td>Minnesota</td><td>S</td><td>Brown</td><td>Summer</td><td>3.8</td><td>No</td><td>PayPal</td><td>Express</td><td>No</td><td>No</td><td>24</td><td>Venmo</td><td>Weekly</td></tr><tr><th>3899</th><td>3900</td><td>52</td><td>Female</td><td>Handbag</td><td>Accessories</td><td>81</td><td>California</td><td>M</td><td>Beige</td><td>Spring</td><td>3.1</td><td>No</td><td>Bank Transfer</td><td>Store Pickup</td><td>No</td><td>No</td><td>33</td><td>Venmo</td><td>Quarterly</td></tr></tbody></table>

```python
df.sample()
```

**Output:**

<table><thead><tr><th></th><th>Customer ID</th><th>Age</th><th>Gender</th><th>Item Purchased</th><th>Category</th><th>Purchase Amount (USD)</th><th>Location</th><th>Size</th><th>Color</th><th>Season</th><th>Review Rating</th><th>Subscription Status</th><th>Payment Method</th><th>Shipping Type</th><th>Discount Applied</th><th>Promo Code Used</th><th>Previous Purchases</th><th>Preferred Payment Method</th><th>Frequency of Purchases</th></tr></thead><tbody><tr><th>1561</th><td>1562</td><td>50</td><td>Male</td><td>Scarf</td><td>Accessories</td><td>38</td><td>Mississippi</td><td>M</td><td>Indigo</td><td>Summer</td><td>3.8</td><td>No</td><td>Credit Card</td><td>Standard</td><td>Yes</td><td>Yes</td><td>2</td><td>Bank Transfer</td><td>Quarterly</td></tr></tbody></table>

```python
df.info()
```

**Output:**

```text
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3900 entries, 0 to 3899
Data columns (total 19 columns):
 #   Column                    Non-Null Count  Dtype  
---  ------                    --------------  -----  
 0   Customer ID               3900 non-null   int64  
 1   Age                       3900 non-null   int64  
 2   Gender                    3900 non-null   object 
 3   Item Purchased            3900 non-null   object 
 4   Category                  3900 non-null   object 
 5   Purchase Amount (USD)     3900 non-null   int64  
 6   Location                  3900 non-null   object 
 7   Size                      3900 non-null   object 
 8   Color                     3900 non-null   object 
 9   Season                    3900 non-null   object 
 10  Review Rating             3900 non-null   float64
 11  Subscription Status       3900 non-null   object 
 12  Payment Method            3900 non-null   object 
 13  Shipping Type             3900 non-null   object 
 14  Discount Applied          3900 non-null   object 
 15  Promo Code Used           3900 non-null   object 
 16  Previous Purchases        3900 non-null   int64  
 17  Preferred Payment Method  3900 non-null   object 
 18  Frequency of Purchases    3900 non-null   object 
dtypes: float64(1), int64(4), object(14)
memory usage: 579.0+ KB
```

```python
df.describe()
```

**Output:**

<table><thead><tr><th></th><th>Customer ID</th><th>Age</th><th>Purchase Amount (USD)</th><th>Review Rating</th><th>Previous Purchases</th></tr></thead><tbody><tr><th>count</th><td>3900.000000</td><td>3900.000000</td><td>3900.000000</td><td>3900.000000</td><td>3900.000000</td></tr><tr><th>mean</th><td>1950.500000</td><td>44.068462</td><td>59.764359</td><td>3.749949</td><td>25.351538</td></tr><tr><th>std</th><td>1125.977353</td><td>15.207589</td><td>23.685392</td><td>0.716223</td><td>14.447125</td></tr><tr><th>min</th><td>1.000000</td><td>18.000000</td><td>20.000000</td><td>2.500000</td><td>1.000000</td></tr><tr><th>25%</th><td>975.750000</td><td>31.000000</td><td>39.000000</td><td>3.100000</td><td>13.000000</td></tr><tr><th>50%</th><td>1950.500000</td><td>44.000000</td><td>60.000000</td><td>3.700000</td><td>25.000000</td></tr><tr><th>75%</th><td>2925.250000</td><td>57.000000</td><td>81.000000</td><td>4.400000</td><td>38.000000</td></tr><tr><th>max</th><td>3900.000000</td><td>70.000000</td><td>100.000000</td><td>5.000000</td><td>50.000000</td></tr></tbody></table>

```python
df.describe(include="number")
```

**Output:**

<table><thead><tr><th></th><th>Customer ID</th><th>Age</th><th>Purchase Amount (USD)</th><th>Review Rating</th><th>Previous Purchases</th></tr></thead><tbody><tr><th>count</th><td>3900.000000</td><td>3900.000000</td><td>3900.000000</td><td>3900.000000</td><td>3900.000000</td></tr><tr><th>mean</th><td>1950.500000</td><td>44.068462</td><td>59.764359</td><td>3.749949</td><td>25.351538</td></tr><tr><th>std</th><td>1125.977353</td><td>15.207589</td><td>23.685392</td><td>0.716223</td><td>14.447125</td></tr><tr><th>min</th><td>1.000000</td><td>18.000000</td><td>20.000000</td><td>2.500000</td><td>1.000000</td></tr><tr><th>25%</th><td>975.750000</td><td>31.000000</td><td>39.000000</td><td>3.100000</td><td>13.000000</td></tr><tr><th>50%</th><td>1950.500000</td><td>44.000000</td><td>60.000000</td><td>3.700000</td><td>25.000000</td></tr><tr><th>75%</th><td>2925.250000</td><td>57.000000</td><td>81.000000</td><td>4.400000</td><td>38.000000</td></tr><tr><th>max</th><td>3900.000000</td><td>70.000000</td><td>100.000000</td><td>5.000000</td><td>50.000000</td></tr></tbody></table>

```python
df.describe(include="O")
```

**Output:**

<table><thead><tr><th></th><th>Gender</th><th>Item Purchased</th><th>Category</th><th>Location</th><th>Size</th><th>Color</th><th>Season</th><th>Subscription Status</th><th>Payment Method</th><th>Shipping Type</th><th>Discount Applied</th><th>Promo Code Used</th><th>Preferred Payment Method</th><th>Frequency of Purchases</th></tr></thead><tbody><tr><th>count</th><td>3900</td><td>3900</td><td>3900</td><td>3900</td><td>3900</td><td>3900</td><td>3900</td><td>3900</td><td>3900</td><td>3900</td><td>3900</td><td>3900</td><td>3900</td><td>3900</td></tr><tr><th>unique</th><td>2</td><td>25</td><td>4</td><td>50</td><td>4</td><td>25</td><td>4</td><td>2</td><td>6</td><td>6</td><td>2</td><td>2</td><td>6</td><td>7</td></tr><tr><th>top</th><td>Male</td><td>Blouse</td><td>Clothing</td><td>Montana</td><td>M</td><td>Olive</td><td>Spring</td><td>No</td><td>Credit Card</td><td>Free Shipping</td><td>No</td><td>No</td><td>PayPal</td><td>Every 3 Months</td></tr><tr><th>freq</th><td>2652</td><td>171</td><td>1737</td><td>96</td><td>1755</td><td>177</td><td>999</td><td>2847</td><td>696</td><td>675</td><td>2223</td><td>2223</td><td>677</td><td>584</td></tr></tbody></table>

```python
df.shape
```

**Output:**

```text
(3900, 19)
```

```python
df.columns
```

**Output:**

```text
Index(['Customer ID', 'Age', 'Gender', 'Item Purchased', 'Category',
       'Purchase Amount (USD)', 'Location', 'Size', 'Color', 'Season',
       'Review Rating', 'Subscription Status', 'Payment Method',
       'Shipping Type', 'Discount Applied', 'Promo Code Used',
       'Previous Purchases', 'Preferred Payment Method',
       'Frequency of Purchases'],
      dtype='object')
```

```python
df.index
```

**Output:**

```text
RangeIndex(start=0, stop=3900, step=1)
```

```python
df.dtypes
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>Customer ID</th><td>int64</td></tr><tr><th>Age</th><td>int64</td></tr><tr><th>Gender</th><td>object</td></tr><tr><th>Item Purchased</th><td>object</td></tr><tr><th>Category</th><td>object</td></tr><tr><th>Purchase Amount (USD)</th><td>int64</td></tr><tr><th>Location</th><td>object</td></tr><tr><th>Size</th><td>object</td></tr><tr><th>Color</th><td>object</td></tr><tr><th>Season</th><td>object</td></tr><tr><th>Review Rating</th><td>float64</td></tr><tr><th>Subscription Status</th><td>object</td></tr><tr><th>Payment Method</th><td>object</td></tr><tr><th>Shipping Type</th><td>object</td></tr><tr><th>Discount Applied</th><td>object</td></tr><tr><th>Promo Code Used</th><td>object</td></tr><tr><th>Previous Purchases</th><td>int64</td></tr><tr><th>Preferred Payment Method</th><td>object</td></tr><tr><th>Frequency of Purchases</th><td>object</td></tr></tbody></table>

#### 20.3 Shopping Tasks — Data Cleaning

- Check and Resolve Duplicate Entries
- Check and Handle Missing Values

```python
df.duplicated().sum()
```

**Output:**

```text
np.int64(0)
```

```python
# حل التكرار
df.drop_duplicates(inplace=True)
df.duplicated().sum()
```

**Output:**

```text
np.int64(0)
```

```python
df.isna().sum()
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>Customer ID</th><td>0</td></tr><tr><th>Age</th><td>0</td></tr><tr><th>Gender</th><td>0</td></tr><tr><th>Item Purchased</th><td>0</td></tr><tr><th>Category</th><td>0</td></tr><tr><th>Purchase Amount (USD)</th><td>0</td></tr><tr><th>Location</th><td>0</td></tr><tr><th>Size</th><td>0</td></tr><tr><th>Color</th><td>0</td></tr><tr><th>Season</th><td>0</td></tr><tr><th>Review Rating</th><td>0</td></tr><tr><th>Subscription Status</th><td>0</td></tr><tr><th>Payment Method</th><td>0</td></tr><tr><th>Shipping Type</th><td>0</td></tr><tr><th>Discount Applied</th><td>0</td></tr><tr><th>Promo Code Used</th><td>0</td></tr><tr><th>Previous Purchases</th><td>0</td></tr><tr><th>Preferred Payment Method</th><td>0</td></tr><tr><th>Frequency of Purchases</th><td>0</td></tr></tbody></table>

```python
# حل المفقود
df.dropna(inplace=True)
df.isna().sum()
```

**Output:**

<table><thead><tr><th></th><th>0</th></tr></thead><tbody><tr><th>Customer ID</th><td>0</td></tr><tr><th>Age</th><td>0</td></tr><tr><th>Gender</th><td>0</td></tr><tr><th>Item Purchased</th><td>0</td></tr><tr><th>Category</th><td>0</td></tr><tr><th>Purchase Amount (USD)</th><td>0</td></tr><tr><th>Location</th><td>0</td></tr><tr><th>Size</th><td>0</td></tr><tr><th>Color</th><td>0</td></tr><tr><th>Season</th><td>0</td></tr><tr><th>Review Rating</th><td>0</td></tr><tr><th>Subscription Status</th><td>0</td></tr><tr><th>Payment Method</th><td>0</td></tr><tr><th>Shipping Type</th><td>0</td></tr><tr><th>Discount Applied</th><td>0</td></tr><tr><th>Promo Code Used</th><td>0</td></tr><tr><th>Previous Purchases</th><td>0</td></tr><tr><th>Preferred Payment Method</th><td>0</td></tr><tr><th>Frequency of Purchases</th><td>0</td></tr></tbody></table>

#### 20.4 Purchase Amount & Review Rating by Category

```python
# =====================================
# Shopping Tasks - Q3
# =====================================
#
# Question:
# How does average purchase amount and average review rating compare across
# the four product categories (Clothing, Footwear, Outerwear, Accessories)?
```

```python
df.head()
```

**Output:**

<table><thead><tr><th></th><th>Customer ID</th><th>Age</th><th>Gender</th><th>Item Purchased</th><th>Category</th><th>Purchase Amount (USD)</th><th>Location</th><th>Size</th><th>Color</th><th>Season</th><th>Review Rating</th><th>Subscription Status</th><th>Payment Method</th><th>Shipping Type</th><th>Discount Applied</th><th>Promo Code Used</th><th>Previous Purchases</th><th>Preferred Payment Method</th><th>Frequency of Purchases</th></tr></thead><tbody><tr><th>0</th><td>1</td><td>55</td><td>Male</td><td>Blouse</td><td>Clothing</td><td>53</td><td>Kentucky</td><td>L</td><td>Gray</td><td>Winter</td><td>3.1</td><td>Yes</td><td>Credit Card</td><td>Express</td><td>Yes</td><td>Yes</td><td>14</td><td>Venmo</td><td>Fortnightly</td></tr><tr><th>1</th><td>2</td><td>19</td><td>Male</td><td>Sweater</td><td>Clothing</td><td>64</td><td>Maine</td><td>L</td><td>Maroon</td><td>Winter</td><td>3.1</td><td>Yes</td><td>Bank Transfer</td><td>Express</td><td>Yes</td><td>Yes</td><td>2</td><td>Cash</td><td>Fortnightly</td></tr><tr><th>2</th><td>3</td><td>50</td><td>Male</td><td>Jeans</td><td>Clothing</td><td>73</td><td>Massachusetts</td><td>S</td><td>Maroon</td><td>Spring</td><td>3.1</td><td>Yes</td><td>Cash</td><td>Free Shipping</td><td>Yes</td><td>Yes</td><td>23</td><td>Credit Card</td><td>Weekly</td></tr><tr><th>3</th><td>4</td><td>21</td><td>Male</td><td>Sandals</td><td>Footwear</td><td>90</td><td>Rhode Island</td><td>M</td><td>Maroon</td><td>Spring</td><td>3.5</td><td>Yes</td><td>PayPal</td><td>Next Day Air</td><td>Yes</td><td>Yes</td><td>49</td><td>PayPal</td><td>Weekly</td></tr><tr><th>4</th><td>5</td><td>45</td><td>Male</td><td>Blouse</td><td>Clothing</td><td>49</td><td>Oregon</td><td>M</td><td>Turquoise</td><td>Spring</td><td>2.7</td><td>Yes</td><td>Cash</td><td>Free Shipping</td><td>Yes</td><td>Yes</td><td>31</td><td>PayPal</td><td>Annually</td></tr></tbody></table>

```python
pt = pd.pivot_table(
    df,
    index="Category",
    values=["Purchase Amount (USD)","Review Rating"],
    aggfunc={"Purchase Amount (USD)":"mean", "Review Rating":"mean"}
)
display(pt)
```

**Output:**

<table><thead><tr><th></th><th>Purchase Amount (USD)</th><th>Review Rating</th></tr><tr><th>Category</th><th></th><th></th></tr></thead><tbody><tr><th>Accessories</th><td>59.838710</td><td>3.768629</td></tr><tr><th>Clothing</th><td>60.025331</td><td>3.723143</td></tr><tr><th>Footwear</th><td>60.255426</td><td>3.790651</td></tr><tr><th>Outerwear</th><td>57.172840</td><td>3.746914</td></tr></tbody></table>

#### 20.5 Overall Purchasing Performance

```python
# =====================================
# Shopping Tasks - Q4
# =====================================
#
# Question:
# What is the overall purchasing performance of the business — total revenue,
# average purchase amount, and average review rating across all transactions?
```

```python
Q4 = df.copy()
```

```python
total_revenue = Q4["Purchase Amount (USD)"].sum()
avg_purchase_amount = Q4["Purchase Amount (USD)"].mean()
avg_review_rating = Q4["Review Rating"].mean()

print(f"Total Revenue: ${total_revenue:,}")
print(f"Average Purchase Amount: ${avg_purchase_amount:.2f}")
print(f"Average Review Rating: ${avg_review_rating:.2f}")
```

**Output:**

```text
Total Revenue: $233,081
Average Purchase Amount: $59.76
Average Review Rating: $3.75
```

#### 20.6 Top 10 States by Revenue

```python
# =====================================
# Shopping Tasks - Q5
# =====================================
#
# Question:
# Which 10 states generate the highest total revenue, and how much does the
# top state outsell the lowest of that top-10 group?
```

```python
g = df.groupby("Location")["Purchase Amount (USD)"].sum().sort_values(ascending=False).head(10)
display(g)
```

**Output:**

<table><thead><tr><th></th><th>Purchase Amount (USD)</th></tr><tr><th>Location</th><th></th></tr></thead><tbody><tr><th>Montana</th><td>5784</td></tr><tr><th>Illinois</th><td>5617</td></tr><tr><th>California</th><td>5605</td></tr><tr><th>Idaho</th><td>5587</td></tr><tr><th>Nevada</th><td>5514</td></tr><tr><th>Alabama</th><td>5261</td></tr><tr><th>New York</th><td>5257</td></tr><tr><th>North Dakota</th><td>5220</td></tr><tr><th>West Virginia</th><td>5174</td></tr><tr><th>Nebraska</th><td>5172</td></tr></tbody></table>

```python
# اول طريقة سريعة بس معقدة
# g.get_group("Montana")["Purchase Amount (USD)"].sum() - g.get_group("Nebraska")["Purchase Amount (USD)"].sum()

# تاني طريقة
diff = g.iloc[0] - g.iloc[-1]
print(f"Top 1 : ${g.iloc[0]}" )
print(f"Top 10 : ${g.iloc[-1]}" )
print(f"{g.index[0]} outsells {g.index[-1]} by ${diff} ({diff / g.iloc[-1]:.1%})")
```

**Output:**

```text
Top 1 : $5784
Top 10 : $5172
Montana outsells Nebraska by $612 (11.8%)
```

#### 20.7 Subscription Status — Pivot Table vs Correlation

```python
# =====================================
# Shopping Tasks - Q6
# =====================================
#
# Question:
# Do subscribed customers differ from non-subscribed customers in average
# purchase amount and average number of previous purchases?
```

```python
#pivot table الطريقة الاولى اسهل واحدة انى اعمل
pt6 = pd.pivot_table(
	df,
	index="Subscription Status",
	values=["Purchase Amount (USD)","Previous Purchases"],
	aggfunc={"Purchase Amount (USD)":"mean" ,"Previous Purchases":"mean"}
)
display(pt6)
```

**Output:**

<table><thead><tr><th></th><th>Previous Purchases</th><th>Purchase Amount (USD)</th></tr><tr><th>Subscription Status</th><th></th><th></th></tr></thead><tbody><tr><th>No</th><td>25.080436</td><td>59.865121</td></tr><tr><th>Yes</th><td>26.084520</td><td>59.491928</td></tr></tbody></table>

```python
#correlation الطريقة التانية هنستخدم
new_df = df.copy()
new_df["Subscription Status"] = new_df["Subscription Status"].map({"Yes":1,"No":0})

correlation_Between_PurchaseAmount_and_SubscriptionStatus = new_df["Subscription Status"].corr(new_df["Purchase Amount (USD)"])
print(correlation_Between_PurchaseAmount_and_SubscriptionStatus)

# almost close to 0 -> I think no relationship
```

**Output:**

```text
-0.006996040561289919
```

#### 20.8 Previous Purchases, Age & Correlation

```python
# =====================================
# Shopping Tasks - Q7
# =====================================
#
# Question:
# Is there a relationship between a customer's number of previous purchases
# and their review rating, or between customer age and purchase amount?
```

```python
correlation_Between_ReviewRating_and_PreviousPurchases = df["Review Rating"].corr(df["Previous Purchases"])

print(correlation_Between_ReviewRating_and_PreviousPurchases)
```

**Output:**

```text
0.004229099465270922
```

```python
correlation_Between_customerage_and_purchaseamount = df["Age"].corr(df["Purchase Amount (USD)"])
print(correlation_Between_customerage_and_purchaseamount)

#### No meaningful relationship. Both correlations are close to 0 (0.004 and -0.010)
```

**Output:**

```text
-0.01042364737868652
```

#### 20.9 Discounts & Promo Codes — Correlation

```python
# =====================================
# Shopping Tasks - Q7
# =====================================
#
# Question:
# Does applying a discount or using a promo code actually change the average
# purchase amount or average review rating compared to purchases made without them?
```

```python
new_df.head()
```

**Output:**

<table><thead><tr><th></th><th>Customer ID</th><th>Age</th><th>Gender</th><th>Item Purchased</th><th>Category</th><th>Purchase Amount (USD)</th><th>Location</th><th>Size</th><th>Color</th><th>Season</th><th>Review Rating</th><th>Subscription Status</th><th>Payment Method</th><th>Shipping Type</th><th>Discount Applied</th><th>Promo Code Used</th><th>Previous Purchases</th><th>Preferred Payment Method</th><th>Frequency of Purchases</th></tr></thead><tbody><tr><th>0</th><td>1</td><td>55</td><td>Male</td><td>Blouse</td><td>Clothing</td><td>53</td><td>Kentucky</td><td>L</td><td>Gray</td><td>Winter</td><td>3.1</td><td>1</td><td>Credit Card</td><td>Express</td><td>Yes</td><td>Yes</td><td>14</td><td>Venmo</td><td>Fortnightly</td></tr><tr><th>1</th><td>2</td><td>19</td><td>Male</td><td>Sweater</td><td>Clothing</td><td>64</td><td>Maine</td><td>L</td><td>Maroon</td><td>Winter</td><td>3.1</td><td>1</td><td>Bank Transfer</td><td>Express</td><td>Yes</td><td>Yes</td><td>2</td><td>Cash</td><td>Fortnightly</td></tr><tr><th>2</th><td>3</td><td>50</td><td>Male</td><td>Jeans</td><td>Clothing</td><td>73</td><td>Massachusetts</td><td>S</td><td>Maroon</td><td>Spring</td><td>3.1</td><td>1</td><td>Cash</td><td>Free Shipping</td><td>Yes</td><td>Yes</td><td>23</td><td>Credit Card</td><td>Weekly</td></tr><tr><th>3</th><td>4</td><td>21</td><td>Male</td><td>Sandals</td><td>Footwear</td><td>90</td><td>Rhode Island</td><td>M</td><td>Maroon</td><td>Spring</td><td>3.5</td><td>1</td><td>PayPal</td><td>Next Day Air</td><td>Yes</td><td>Yes</td><td>49</td><td>PayPal</td><td>Weekly</td></tr><tr><th>4</th><td>5</td><td>45</td><td>Male</td><td>Blouse</td><td>Clothing</td><td>49</td><td>Oregon</td><td>M</td><td>Turquoise</td><td>Spring</td><td>2.7</td><td>1</td><td>Cash</td><td>Free Shipping</td><td>Yes</td><td>Yes</td><td>31</td><td>PayPal</td><td>Annually</td></tr></tbody></table>

```python
# First way to get the relationship between  Discount Applied x Purchase Amount (USD),Review Rating
pt7 = pd.pivot_table(
	df,
	index="Discount Applied",
	values=["Purchase Amount (USD)","Review Rating"],
	aggfunc={"Purchase Amount (USD)":"mean" ,"Review Rating":"mean"}
)
display(pt7)
# مفيش اختلاف تقريبا او حاجة بسيطة جدا
```

**Output:**

<table><thead><tr><th></th><th>Purchase Amount (USD)</th><th>Review Rating</th></tr><tr><th>Discount Applied</th><th></th><th></th></tr></thead><tbody><tr><th>No</th><td>60.130454</td><td>3.757715</td></tr><tr><th>Yes</th><td>59.279070</td><td>3.739654</td></tr></tbody></table>

##### Discount Applied

```python
# second way to get the relationship between  -> Discount Applied  x Purchase Amount (USD),Review Rating
# convert Discount Applied from string into int column to apply map function and to save the original dataframe

new_df["Discount Applied int"] = new_df["Discount Applied"].map({"Yes":1,"No":0})
```

```python
correlation_Between_DiscountInt_and_PurchaseAmount = new_df["Discount Applied int"].corr(new_df["Purchase Amount (USD)"])
print(correlation_Between_DiscountInt_and_PurchaseAmount)
```

**Output:**

```text
-0.017798054690021662
```

```python
correlation_Between_DiscountInt_and_RevwiewRating = new_df["Discount Applied int"].corr(new_df["Review Rating"])
print(correlation_Between_DiscountInt_and_RevwiewRating)
```

**Output:**

```text
-0.012485694375461879
```

##### Promo Code Used

```python
# first way to get the relationship between  Promo Code Used x Purchase Amount (USD),Review Rating
pt8 = pd.pivot_table(
	new_df,
	index="Promo Code Used",
	values=["Purchase Amount (USD)","Review Rating"],
	aggfunc={"Purchase Amount (USD)":"mean" ,"Review Rating":"mean"}

)

display(pt8)
```

**Output:**

<table><thead><tr><th></th><th>Purchase Amount (USD)</th><th>Review Rating</th></tr><tr><th>Promo Code Used</th><th></th><th></th></tr></thead><tbody><tr><th>No</th><td>60.130454</td><td>3.757715</td></tr><tr><th>Yes</th><td>59.279070</td><td>3.739654</td></tr></tbody></table>

```python
# second way to get the relationship between  Promo Code Used x Purchase Amount (USD),Review Rating
new_df["Promo Code Used int"] = new_df["Promo Code Used"].map({"Yes":1,"No":0})
new_df.head()
```

**Output:**

<table><thead><tr><th></th><th>Customer ID</th><th>Age</th><th>Gender</th><th>Item Purchased</th><th>Category</th><th>Purchase Amount (USD)</th><th>Location</th><th>Size</th><th>Color</th><th>Season</th><th>...</th><th>Subscription Status</th><th>Payment Method</th><th>Shipping Type</th><th>Discount Applied</th><th>Promo Code Used</th><th>Previous Purchases</th><th>Preferred Payment Method</th><th>Frequency of Purchases</th><th>Discount Applied int</th><th>Promo Code Used int</th></tr></thead><tbody><tr><th>0</th><td>1</td><td>55</td><td>Male</td><td>Blouse</td><td>Clothing</td><td>53</td><td>Kentucky</td><td>L</td><td>Gray</td><td>Winter</td><td>...</td><td>1</td><td>Credit Card</td><td>Express</td><td>Yes</td><td>Yes</td><td>14</td><td>Venmo</td><td>Fortnightly</td><td>1</td><td>1</td></tr><tr><th>1</th><td>2</td><td>19</td><td>Male</td><td>Sweater</td><td>Clothing</td><td>64</td><td>Maine</td><td>L</td><td>Maroon</td><td>Winter</td><td>...</td><td>1</td><td>Bank Transfer</td><td>Express</td><td>Yes</td><td>Yes</td><td>2</td><td>Cash</td><td>Fortnightly</td><td>1</td><td>1</td></tr><tr><th>2</th><td>3</td><td>50</td><td>Male</td><td>Jeans</td><td>Clothing</td><td>73</td><td>Massachusetts</td><td>S</td><td>Maroon</td><td>Spring</td><td>...</td><td>1</td><td>Cash</td><td>Free Shipping</td><td>Yes</td><td>Yes</td><td>23</td><td>Credit Card</td><td>Weekly</td><td>1</td><td>1</td></tr><tr><th>3</th><td>4</td><td>21</td><td>Male</td><td>Sandals</td><td>Footwear</td><td>90</td><td>Rhode Island</td><td>M</td><td>Maroon</td><td>Spring</td><td>...</td><td>1</td><td>PayPal</td><td>Next Day Air</td><td>Yes</td><td>Yes</td><td>49</td><td>PayPal</td><td>Weekly</td><td>1</td><td>1</td></tr><tr><th>4</th><td>5</td><td>45</td><td>Male</td><td>Blouse</td><td>Clothing</td><td>49</td><td>Oregon</td><td>M</td><td>Turquoise</td><td>Spring</td><td>...</td><td>1</td><td>Cash</td><td>Free Shipping</td><td>Yes</td><td>Yes</td><td>31</td><td>PayPal</td><td>Annually</td><td>1</td><td>1</td></tr></tbody></table>
<p>5 rows × 21 columns</p>

```python
correlation_Between_PromoCodeInt_and_PurchaseAmount = new_df["Promo Code Used int"].corr(new_df["Purchase Amount (USD)"])
print(correlation_Between_PromoCodeInt_and_PurchaseAmount)
# تقريبا بردو مفيش علاقة عشان الكوريلاشن قريب من الصفر
```

**Output:**

```text
-0.017798054690021662
```

```python
correlation_Between_PromoCodeInt_and_ReviewRating = new_df["Promo Code Used int"].corr(new_df["Review Rating"])
print(correlation_Between_PromoCodeInt_and_ReviewRating)
# تقريبا بردو مفيش علاقة عشان الكوريلاشن قريب من الصفر
```

**Output:**

```text
-0.012485694375461879
```

```python
(df["Discount Applied"] != df["Promo Code Used"]).sum()   # 0
```

**Output:**

```text
np.int64(0)
```

#### 20.10 Spending Across Seasons

```python
# =====================================
# Shopping Tasks - Q8
# =====================================
#
# Question:
# How does spending behavior (average purchase amount and category mix) shift
# across the four seasons?
```

```python
# Average and total spending per season
spend = df.groupby("Season")["Purchase Amount (USD)"].agg(["mean", "sum", "count"])

display(spend)
```

**Output:**

<table><thead><tr><th></th><th>mean</th><th>sum</th><th>count</th></tr><tr><th>Season</th><th></th><th></th><th></th></tr></thead><tbody><tr><th>Fall</th><td>61.556923</td><td>60018</td><td>975</td></tr><tr><th>Spring</th><td>58.737738</td><td>58679</td><td>999</td></tr><tr><th>Summer</th><td>58.405236</td><td>55777</td><td>955</td></tr><tr><th>Winter</th><td>60.357364</td><td>58607</td><td>971</td></tr></tbody></table>

```python
# Average purchase amount per season and category
Last = pd.pivot_table(
    df,
    index="Season",
    columns="Category",
    values="Purchase Amount (USD)",
    aggfunc="mean")

display(Last)

# Fall has the highest average purchase  and Summer the lowest
# Clothing is the largest category in every season, followed by Accessories.
```

**Output:**

<table><thead><tr><th>Category</th><th>Accessories</th><th>Clothing</th><th>Footwear</th><th>Outerwear</th></tr><tr><th>Season</th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><th>Fall</th><td>61.339506</td><td>61.405152</td><td>63.713235</td><td>59.761364</td></tr><tr><th>Spring</th><td>56.501661</td><td>60.995595</td><td>58.619632</td><td>54.629630</td></tr><tr><th>Summer</th><td>60.987179</td><td>56.563725</td><td>58.706250</td><td>57.040000</td></tr><tr><th>Winter</th><td>60.366337</td><td>60.879464</td><td>60.571429</td><td>57.025000</td></tr></tbody></table>
