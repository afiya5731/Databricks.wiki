# %run
The %run command allows you to include another notebook within a notebook. You can use %run to modularize your code by putting supporting functions in a separate notebook. You can also use it to concatenate notebooks that implement the steps in an analysis. When you use %run, the called notebook is immediately executed and the functions and variables defined in it become available in the calling notebook.
### Use %run to import a notebook
In this example, the first notebook defines a function, reverse, which is available in the second notebook after you use the %run magic to execute shared-code-notebook.
![alt](https://docs.databricks.com/aws/en/assets/images/shared-code-notebook-4f13a29c4f1bcf255feb2c1ed75fe63e.png)

Shared code notebook

Notebook import example

![alt](https://docs.databricks.com/aws/en/assets/images/notebook-import-example-a7f806bb68d4c956d8d5fc64ffd9bffe.png)

Because both notebooks are in the same directory in the workspace, use the prefix ./ in ./shared-code-notebook to indicate that the path should be resolved relative to the currently running notebook. You can organize notebooks into directories, such as %run ./dir/notebook, or use an absolute path like %run /Users/username@organization.com/directory/notebook.





***
# 
<img width="1400" height="500" alt="image" src="https://github.com/user-attachments/assets/c3a445b0-10b5-4fe8-b885-5299fe7c52e5" />

<img width="1400" height="500" alt="image" src="https://github.com/user-attachments/assets/68e3e4a7-fdc2-49ad-8026-24dba03ad5a4" />


<img width="1400" height="600" alt="image" src="https://github.com/user-attachments/assets/fb13cff2-e723-4a86-97be-2ec6b04c70c0" />


***


# dbutils.notebook.run()

The dbutils.notebook API complements %run because it lets you pass parameters to and return values from a notebook. This allows you to build complex workflows and pipelines with dependencies. For example, you can get a list of files in a directory and pass the names to another notebook, which is impossible with %run. You can also create if-then-else workflows based on return values.

Unlike %run, the dbutils.notebook.run() method starts a new job to run the notebook.
