# Pandas Complete Notes
 
 
> Reading Data from Different Sources & Data Overview
 
***Resources***
 
- [Learn Pandas in 1-hour](https://youtu.be/VXtjG_GzO7Q?si=4CV1EwcKKFjz9Erl)
- [Python for Data Analytics - Full Course for Beginners](https://youtu.be/wUSDVGivd-8?si=iV8tdMe6mB2po3GV)
- [4 Best Pandas GitHub repos. Exercises and Projects](https://medium.com/@DoaaA/4-best-pandas-github-repos-a3627a3c5a89)
- [pandas documentation](https://pandas.pydata.org/docs/reference/frame.html)
- [Luke Barousse pandas Github](https://github.com/lukebarousse/Python_Data_Analytics_Course/blob/main/1_Basics/23_Pandas_Intro.ipynb)
 
### Data Preparation & Aggregation with Pandas
 
This notebook focuses on preparing date and missing-value columns, summarizing business data, and creating cross-tabulated reports.
 
**Dataset:** `Data.csv` — an online retail sales dataset.
 
**Learning objectives**
- Work with date and time data.
- Detect and handle missing values.
- Summarize data using `groupby()`.
- Build analytical reports using `pivot_table()`.
 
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
 
## 2. Loading Data Luke Barousse
 
```python
!pip install -U datasets
```
 
```python
from datasets import load_dataset
```
 
```python
# Loading Data
dataset = load_dataset('lukebarousse/data_jobs')
df_Luke = dataset['train'].to_pandas()
```
 
## 3. Series and DataFrame
 
- A **Series** is a one-dimensional labeled structure, similar to a single column.
- A **DataFrame** is a two-dimensional table with rows and columns.
 
A DataFrame can contain columns with different data types.
 
```python
arr = np.array([1,2,3,4])
arr
```
 
```python
dic = {
    "Name": ["Ali", "Mohamed", "Hossam"],
    "Age" : [20, 25, 30]
}
dic
```
 
#### 3.1 Create a Series
 
 
 
```
pd.Series(data)
```
 
```python
ages = pd.Series([21, 24, 22], name="Age")
ages
```
 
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
 
```python
print(series2)
print(series2.loc["appartment #1"])  # location by label = return data located in appartment #1  == A
series2.loc["appartment #3"] = "DDD"
print(series2)
```
 
```python
print(series3)
print(series3.iloc[0])          # integer location = getting value if data using iloc[zero-index]
```
 
```python
data4 = [100,120,104,200,202]
series4 = pd.Series(data4)
 
print(series4[series4 >= 200])
```
 
##### Dictionary + series
 
```python
calories = {"Day1": 1750, "Day2": 2100, "Day3": 1700}
 
series5 = pd.Series(calories)  #  indecies will be the keys
```
 
```python
print(series5)
```
 
```python
print(series5.loc["Day1"])
print(series5.loc["Day2"])
print(series5.loc["Day3"])
```
 
```python
series5.loc["Day3"] += 500
print(series5)
```
 
```python
print(series5[series5 < 2000])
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
 
```python
print(df.loc["Emp1"])                             # access data by location by label
```
 
```python
print(df.iloc[1])                                 # access data by integer location
```
 
##### Add a new column
 
```python
df["Job"] = ["Engineer", "Data Analyst", "N/A"]
print(df)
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
 
#### 5.2 Reading Excel Files — `pd.read_excel()`
 
Use `pd.read_excel()` to read data from an Excel worksheet. Reading Excel files may require an engine such as `openpyxl`.
 
```python
df_excel = pd.read_excel("sales_data.xlsx", sheet_name="Sales")
df_excel.head()
```
 
#### 5.3 Reading JSON Files — `pd.read_json()`
 
JSON is a common format for exchanging structured data, especially in web applications and APIs.
 
```python
df_json = pd.read_json("sales_data.json")
df_json
```
 
#### 5.4 Reading Text Files with Different Separators
 
Text files may use separators other than commas. Use the `sep` parameter to specify the delimiter.
 
```python
df_txt = pd.read_csv("sales_data.txt", sep="|")
df_txt
```
 
#### 5.5 Reading Data from a URL
 
`read_csv()` can read a CSV file directly from a URL, provided the file is publicly accessible and the environment has internet access.
 
The example uses a public sample CSV.
 
```python
# Requires an internet connection.
df_url = pd.read_csv("https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv")
df_url
```
 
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
 
```python
# Read a file using a different separator
df_sep = pd.read_csv("sales_data.csv", sep="|")
df_sep
```
 
```python
# Read only selected columns
df_cols = pd.read_csv("sales_data.csv", usecols=["Order_ID", "Customer", "City"])
df_cols
```
 
```python
# Read only the first 5 rows
df_nrows = pd.read_csv("sales_data.csv", nrows=5)
df_nrows
```
 
```python
# Treat "Unknown" as a missing value
df_na = pd.read_csv("sales_data.csv", na_values=["Unknown"])
df_na
```
 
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
 
```python
sales_df.head(10)
```
 
```python
sales_df.tail()
```
 
```python
sales_df.tail(10)
```
 
```python
sales_df.sample()       # return random data
```
 
```python
sales_df.shape
```
 
```python
sales_df.index
```
 
```python
sales_df.dtypes
```
 
```python
sales_df.columns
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
 
```python
df_Luke.describe(include='number')
```
 
```python
df_Luke.describe(include='O')
```
 
```python
df_Luke.describe(include='object')
```
 
```python
df_Luke.describe(include='all')
```
 
## 9. Selection
 
#### 9.1 Selection By Column  -> return a series
 
```python
df_Luke
```
 
```python
df_Luke.job_title_short
```
 
```python
df_Luke['job_title_short']
```
 
```python
df_Luke[['job_title_short', 'job_skills']]
```
 
```python
df_Luke[['job_title_short', 'job_skills']].head()
```
 
```python
df_Luke[['job_title_short', 'job_skills']].tail()
```
 
```python
df_Luke[['job_title_short', 'job_skills']].sample(2)
```
 
#### 9.2 Selection by row/Multiple rows
 
- `loc[]` selects data using row and column labels.
- `iloc[]` selects data using integer positions.
 
Remember: `loc` is label-based, while `iloc` is position-based.
 
- loc: label-based selection
 
- iloc: position-based selection
 
```python
df_Luke.loc[0, ['job_title', 'job_location']]
```
 
```python
df_Luke.loc[0:9, ['job_title_short', 'job_skills']]
```
 
```python
df_Luke.iloc[0]
```
 
```python
df_Luke.iloc[0:6, 0:3]
```
 
## 10. Filtering
 
Filtering  -> keeping the rows that match the condition
 
```python
df
```
 
```python
df[df['Payment_Method'] == "Cash"]
```
 
```python
df[df['City'] == "Cairo"]
```
 
```python
df[df['Quantity'] >= 4]
```
 
```python
df[(df['City'] == "Cairo")  &  (df['Payment_Method'] == "Card")]
```
 
```python
df[(df['City'] == "Cairo")  |  (df['Payment_Method'] == "Card")]
```
 
```python
df[df['Order_Date'] >= "2025-01-20"]
```
 
## 11. Loading `Data.csv` & Initial Exploration
 
```python
import pandas as pd
import numpy as np
 
# df = pd.read_csv("Data.csv", parse_dates=["Order_Date"])
df = pd.read_csv("/Data.csv")
df
```
 
```python
df.info()
```
 
```python
df.duplicated().sum()
```
 
```python
df.isna().sum()
```
 
```python
df.describe()
```
 
```python
df[df["Unit_Price"] == 850 ]
```
 
```python
df["Product"].value_counts()
```
 
```python
df["Category"].value_counts()
```
 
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
 
```python
df["Order_Year"] = df["Order_Date"].dt.year
df["Order_Month"] = df["Order_Date"].dt.month
df["Order_Day"] = df["Order_Date"].dt.day
df["Month_Name"] = df["Order_Date"].dt.month_name()
df["Day_Name"] = df["Order_Date"].dt.day_name()
 
df[["Order_Date", "Order_Year", "Order_Month", "Order_Day",
    "Month_Name", "Day_Name"]].head()
```
 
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
 
Example
 
Now let's turn it from a datetime to a date using dt.date.
 
```python
df_Luke["job_posted_date"]= df_Luke["job_posted_date"].dt.date
df_Luke.head(5)
```
 
##### 12.1.5 Filter and Sort by Date
 
```python
# Orders placed during the first quarter of 2025
 
df_First_Q = df[ (df["Order_Date"] >= "2025-01-01" ) & (df["Order_Date"] <= "2025-03-31") ]
df_First_Q
```
 
```python
# Orders placed during the first quarter of 2025
q1_orders = df[ (df["Order_Date"] >= "2025-01-01") & (df["Order_Date"] < "2025-04-01") ]
 
q1_orders
```
 
```python
# Sort orders from the oldest to the newest
df.sort_values("Order_Date",ascending=False)
# df.set_index("Order_Date") #  Set index to spec. Column
df.reset_index() # Reset The index
```
 
```python
# df.drop(columns="index", inplace=True)
df
```
 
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
 
```python
df_Luke.isnull().sum()
```
 
```python
df_Luke.notnull()
```
 
```python
df_Luke.notnull().sum()
```
 
```python
df_Luke.isna()
```
 
```python
df_Luke.isna().sum()
```
 
```python
df_Luke.notna()
```
 
```python
df_Luke.notna().sum()
```
 
##### 12.2.2 Detect Missing Values
 
```python
# Number of missing values in each column
df.isna().sum()
```
 
- `isna()` / `isnull()` returns `True` for missing values.
- `notna()` / `notnull()` returns `True` for non-missing values.
 
```python
# Show rows where City is missing
df[df["City"].isna()]
```
 
##### 12.2.3 Fill Missing Values with a Constant
 
```python
df
```
 
```python
df_constant = df.copy()
 
df_constant["City"] = df_constant["City"].fillna("Unknown")
```
 
```python
df_constant
```
 
```python
df_constant = df.copy()
df_constant["City"] = df_constant["City"].fillna("Unknown")
df_constant["Payment_Method"] = df_constant["Payment_Method"].fillna("Unknown")
df_constant[["City", "Payment_Method"]]
```
 
Use a constant when the missing value has a meaningful label, or when you want to preserve the fact that the original value was not provided.
 
##### 12.2.4 Fill Missing Values with Mean, Median, or Mode
 
```python
df["Category"].value_counts()
```
 
```python
df_statistics = df.copy()
 
df_statistics["Quantity"].median()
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
 
```python
df_fill = df.copy()
 
# Forward fill: use the previous valid value
df_fill["Payment_Method_FFILL"] = df_fill["Payment_Method"].ffill()
 
# Backward fill: use the next valid value
df_fill["Payment_Method_BFILL"] = df_fill["Payment_Method"].bfill()
 
df_fill[["Payment_Method", "Payment_Method_FFILL", "Payment_Method_BFILL"]].head(12)
```
 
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
 
```python
df_replace = df.copy()
 
# Replace a specific category label
df_replace["Sales_Channel"] = df_replace["Sales_Channel"].replace({
    "Mobile App": "App"
})
 
df_replace.head()
 
# df_replace["Sales_Channel"].value_counts()
```
 
`replace()` substitutes specified values with new values. It can replace one value or several values using a dictionary.
 
##### 12.2.7 Drop NA
 
To remove rows that contain empty cells use dropna().
 
By default dropna() will return a new DataFrame, and won't change the original.
 
```python
df_Luke.dropna(subset=["salary_year_avg"], inplace=False)          # will return a new DataFrame, and won't change the original.
# df_Luke.dropna(subset=["salary_year_avg"], inplace=True)           # will change the original.
df_Luke.head()            # original won't change
```
 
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
 
#### 12.3 Exploring Duplicated
 
A duplicate is a row that repeats another row according to the columns being checked.
 
- `duplicated()` marks repeated rows.
- `duplicated().sum()` counts the rows marked as duplicates.
- By default, Pandas compares all columns and marks later occurrences as duplicates.
 
```python
df_Luke.duplicated()
```
 
```python
df_Luke.duplicated().sum()
```
 
```python
df_Luke.duplicated(subset=['job_title_short'])
```
 
```python
df_Luke.duplicated(subset=['job_title_short']).sum()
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
 
sort descending
 
```python
df_Luke.sort_values(by='salary_year_avg', ascending=False)   # this is equal DESC
```
 
sort by multiple columns
 
```python
df_Luke.sort_values(by=['salary_year_avg', 'job_title_short'], ascending=[True, False])
```
 
```python
df_Luke.sort_values(by=['salary_year_avg', 'job_title_short'], ascending=[False, True])
```
 
#### 12.5 Add new column
 
If you want to create a column you'll need to use the df['column_name'] syntax.
 
Here we are creating a new column called 'Is Data Analyst' and saying if the column job_title_short is equal to 'Data Analyst' then then return 1 if not, return 0. It does this by using astype(int).
 
```python
df_Luke["Is Data Analyst"] = (df_Luke["job_title_short"] == "Data Analyst").astype(bool)
df_Luke
```
 
##### Add new column — `Data.csv`
 
```python
df["Category2"] = df["Category"] +  " - " +df["Product"]
```
 
```python
df
```
 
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
 
```python
# df_Luke.drop(0, axis=0)                             # remove row
# df_Luke.head()
```
 
```python
df_Luke.drop("salary_hour_avg", axis=1, inplace=True)
df_Luke.head()
```
 
```python
df_Luke.info()
```
 
##### Dropping Data — `Data.csv`
 
```python
df.drop(columns=["Category2"], inplace=True)
```
 
```python
df
```
 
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
 
```python
print(df_Luke['salary_year_avg'].median())
```
 
```python
print(df_Luke['salary_year_avg'].mode())
```
 
```python
print(df_Luke['salary_year_avg'].sum())
```
 
```python
print(df_Luke['salary_year_avg'].min())
```
 
```python
print(df_Luke['salary_year_avg'].max())
```
 
```python
print(df_Luke['salary_year_avg'].count())
```
 
```python
print(df_Luke['salary_year_avg'].idxmin())
```
 
```python
print(df_Luke['salary_year_avg'].idxmax())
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
 
```python
df_Luke['job_country'].value_counts()
```
 
## 14. GroupBy
 
`groupby()` is used to split data into groups, apply calculations to each group, and combine the results.
 
This process is known as **Split – Apply – Combine**.
 
#### 14.1 Group DataFrame
 
```python
df_Luke
```
 
```python
df_Luke.columns
```
 
```python
df_Luke.groupby('job_title_short').count()
```
 
```python
df_Luke.groupby('job_country')['salary_year_avg'].max()
```
 
```python
df_Luke.groupby('job_title_short')['salary_year_avg'].median()
```
 
#### 14.2 Create a Revenue Column
 
```python
g = df.groupby("Category")
g
```
 
```python
g.get_group("Books")
```
 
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
 
`Revenue` is calculated after handling missing `Quantity` and `Discount` values.
 
Formula:
 
`Revenue = Quantity × Unit_Price × (1 - Discount)`
 
The `Discount` values are stored as decimal proportions (for example, `0.10` means 10%).
 
#### 14.3 Group by One Column
 
```python
# Total revenue by city
sales.groupby("City")["Revenue"].sum()
```
 
```python
# Average quantity by product category
sales.groupby("Category")["Quantity"].mean()
```
 
#### 14.4 Group by Multiple Columns
 
```python
# Total revenue for each city and category combination
sales.groupby(["City", "Category"])["Revenue"].sum()
```
 
#### 14.5 Common Aggregation Functions
 
```python
# Explore common aggregation functions
sales.groupby("Category")["Revenue"].agg(["sum", "mean", "min", "max", "count"])
```
 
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
 
#### 14.7 Reset the Index
 
```python
category_summary_reset = category_summary.reset_index()
category_summary_reset
```
 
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
 
## 15. Pivot Table vs GroupBy
 
Both `groupby()` and `pivot_table()` summarize data, but they present results differently.
 
- `groupby()` is flexible for grouping and applying calculations.
- `pivot_table()` is useful for arranging summarized values across **rows and columns**.
 
#### 15.1 Create a Basic Pivot Table
 
```python
pt = pd.pivot_table(df,index="Product",values="Unit_Price",aggfunc="sum")
pt
```
 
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
 
