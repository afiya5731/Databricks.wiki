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