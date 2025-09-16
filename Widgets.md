# What are Widgets in Databricks
Widgets are interactive UI elements in notebooks that allow users to input parameters, such as file paths, table names, or filter criteria, making notebooks reusable and data-driven. They are created using the [dbutils.widgets](https://www.google.com/search?q=dbutils.widgets&oq=what+are+widgets+in+pyspark&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIICAEQABgWGB4yDQgCEAAYhgMYgAQYigUyDQgDEAAYhgMYgAQYigUyCggEEAAYgAQYogQyCggFEAAYogQYiQXSAQg4NDQxajBqN6gCCLACAfEF9jzBNBo8rW4&sourceid=chrome&ie=UTF-8&mstk=AUtExfAlrVTOowzFTp95Wa0P9RCepPtZ5PNoOW4L5QEhGa-XF8xr1DUqGI1lb1gzAzNhaNe_hpBeYL7Dah0GgR0qcoMajpOVsA2IFyB3K2LcAtuwnlKQmxxSkut-4PVV65QLhntvpF4r0ERZg5uwOUOA3a9YMYZNH6B_YJxHjCrOCRON_HIoIdjF9V0NyVME6mJxJeoEBjtyh8nzfhZsyFwgsuoA-THSw7KpC5XOIcS8TCmz1vz1YNMeWWOlkFUKtGU2XeojrK2O1TADP67VOjoxIPp-&csui=3&ved=2ahUKEwjon_7MidqPAxVuS2cHHQyKFfcQgK4QegQIARAD) module

## Types of Widgets

There are 4 types of widgets:

* text: Input a value in a text box.
* dropdown: Select a value from a list of provided values.
* combobox: Combination of text and dropdown. Select a value from a provided list or input one in the text box.
* multiselect: Select one or more values from a list of provided values.

***
## Create widgets 

CREATE A NEW NOTEBOOK IN DATABRICKS

**Python**
dbutils.widgets.dropdown("state", "CA", ["CA", "IL", "MI", "NY", "OR", "VA"])

**SQL**
%sql
CREATE WIDGET DROPDOWN state DEFAULT "CA" CHOICES SELECT * FROM (VALUES ("CA"), ("IL"), ("MI"), ("NY"), ("OR"), ("VA"))


<img width="218" height="144" alt="image" src="https://github.com/user-attachments/assets/fd996c07-1091-4fb9-8e23-788d33ca00b6" />

You can access the current value of the widget or get a mapping of all widgets:

**Python**

dbutils.widgets.get("state")
dbutils.widgets.getAll()

**SQL**
SELECT :state

Finally, you can remove a widget or all widgets in a notebook:

**Python**
dbutils.widgets.remove("state")
dbutils.widgets.removeAll()

**SQL**
REMOVE WIDGET state

* Create a dropdown widget of all databases in the current catalog:

**Python**
_dbutils.widgets.dropdown("database", "default", [database[0] for database in spark.catalog.listDatabases()])_

* Create a text widget to manually specify a table name:

**Python**
_dbutils.widgets.text("table", "")_

* Run a SQL query to see all tables in a database (selected from the dropdown list):

**SQL**
`SHOW TABLES IN IDENTIFIER(:database)`

note
You must use the SQL IDENTIFIER() clause to parse strings as object identifiers such names for databases, tables, views, functions, columns, and fields.

Manually enter a table name into the table widget.

* Create a text widget to specify a filter value:

**Python**
_dbutils.widgets.text("filter_value", "")_

* Preview the contents of a table without needing to edit the contents of the query:

SQL
SELECT *
FROM IDENTIFIER(:database || '.' || :table)
WHERE col == :filter_value
LIMIT 100

***
# Example: Create a transformation widget for car dataset from Kaggle
**1. Creating Functions to define all the tranformations**

from pyspark.sql.functions import col, avg, count,round

def show_all_data(dataframe):
  """Returns the original DataFrame."""
  print("Showing all car data:")
  return dataframe

def top_10_by_horsepower(dataframe):
  """Returns the top 10 cars by horsepower."""
  print("Showing top 10 cars by Horsepower:")
  return dataframe.orderBy(col("Engine HP").desc()).limit(10)

def average_price_by_fuel_type(dataframe):
  """Calculates the average price by fuel type."""
  print("Calculating average price by Fuel_Type:")
  return dataframe.groupBy("Engine Fuel Type").agg(round(avg("MSRP"),2).alias("average_price"))

def count_cars_by_brand(dataframe):
  """Counts the number of cars for each brand."""
  print("Counting cars by Brand:")
  return dataframe.groupBy("Make").agg(count("*").alias("car_count")).orderBy(col("car_count").desc())


**2. Creating Dropdown Widgets**

dbutils.widgets.dropdown(
  "transformation",
  "Show All Data",
  ["Show All Data", "Top 10 by Horsepower", "Average Price by Fuel Type", "Count Cars by Brand"],
  "Select a Transformation"
)

<img width="286" height="113" alt="image" src="https://github.com/user-attachments/assets/a0b79539-2274-4457-829f-91c944ece660" />


**3. Applying transformation on selected column**

selected_transformation = dbutils.widgets.get("transformation")
result_df = None

if selected_transformation == "Show All Data":
  result_df = show_all_data(df)
elif selected_transformation == "Top 10 by Horsepower":
  result_df = top_10_by_horsepower(df)
elif selected_transformation == "Average Price by Fuel Type":
  result_df = average_price_by_fuel_type(df)
elif selected_transformation == "Count Cars by Brand":
  result_df = count_cars_by_brand(df)
else:
  print("Invalid transformation selected.")

if result_df:
  display(result_df)


<img width="280" height="124" alt="image" src="https://github.com/user-attachments/assets/f8a9f2e5-c017-42ca-91de-f5167248b7bc" />

https://www.awesomescreenshot.com/video/44256138?key=9eba07477eb7c4e625f04c6eab84c35c