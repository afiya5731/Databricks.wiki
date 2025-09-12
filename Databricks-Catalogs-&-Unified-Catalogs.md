# Catalogs
A catalog is the primary unit of data organization in the Databricks Unity Catalog data governance model.Catalogs are the first layer in Unity Catalog's three-level namespace (catalog.schema.table-etc). They contain schemas, which in turn can contain tables, views, volumes, models, and functions. Catalogs are registered in a Unity Catalog metastore in your Databricks account.

![alt](https://docs.databricks.com/aws/en/assets/images/object-model-catalog-21738b620d61216dc15b52317f05c2ed.png)

## Catalog types
When you create a catalog, you're given two options:

- Standard catalog: the typical catalog, used as the primary unit to organize your data objects in Unity Catalog.
- Foreign catalog: a Unity Catalog object that is used only in Lakehouse Federation scenarios(the query federation platform for Databricks. The term query federation describes a collection of features that enable users and systems to run queries against multiple data sources without needing to migrate all data to a unified system). A foreign catalog mirrors a database in an external data system, enabling you to perform read-only queries on that data system in your Databricks workspace.

# Unity Catalogs
Unity Catalog is a centralized data catalog that provides access control, auditing, lineage, quality monitoring, and data discovery capabilities across Databricks workspaces.

## The Unity Catalog object model
In a Unity Catalog metastore, the three-level database object hierarchy consists of catalogs that contain schemas, which in turn contain data and AI objects, like tables and models. This hierarchy is represented as a three-level namespace (catalog.schema.table-etc) when you reference tables, views, volumes, models, and functions.

![alt](https://docs.databricks.com/aws/en/assets/images/object-model-40d730065eefed283b936a8664f1b247.png)


### Level one:

Catalogs are used to organize your data assets and are typically used as the top level in your data isolation scheme. Catalogs often mirror organizational units or software development lifecycle scopes. See [What are catalogs in Databricks?](https://docs.databricks.com/aws/en/catalogs/).
Non-data securable objects, such as storage credentials and external locations, are used to manage your data governance model in Unity Catalog. These also live directly under the metastore. They are described in more detail in [Securable objects that Unity Catalog uses to manage access to external data sources](https://docs.databricks.com/aws/en/data-governance/unity-catalog/#other-securables).

### Level two:

Schemas (also known as databases) contain tables, views, volumes, AI models, and functions. Schemas organize data and AI assets into logical categories that are more granular than catalogs. Typically a schema represents a single use case, project, or team sandbox. See [What are schemas in Databricks?](https://docs.databricks.com/aws/en/schemas/).

### Level three:

Tables are collections of data organized by rows and columns. Tables can be either managed, with Unity Catalog managing the full lifecycle of the table, or external, with Unity Catalog managing access to the data from within Databricks, but not managing access to the data in cloud storage from other clients. See [Databricks tables](https://docs.databricks.com/aws/en/tables/) and [Managed versus external tables and volumes](https://docs.databricks.com/aws/en/data-governance/unity-catalog/#managed-vs-external).
Views are saved queries against one or more tables. See [What is a view?](https://docs.databricks.com/aws/en/views/).
Volumes represent logical volumes of data in cloud object storage. You can use volumes to store, organize, and access files in any format, including structured, semi-structured, and unstructured data. Typically they are used for non-tabular data. Volumes can be either managed, with Unity Catalog managing the full lifecycle and layout of the data in storage, or external, with Unity Catalog managing access to the data from within Databricks, but not managing access to the data in cloud storage from other clients. See [What are Unity Catalog volumes?](https://docs.databricks.com/aws/en/volumes/) and [Managed versus external tables and volumes](https://docs.databricks.com/aws/en/data-governance/unity-catalog/#managed-vs-external).
Functions are units of saved logic that return a scalar value or set of rows. See [User-defined functions (UDFs) in Unity Catalog](https://docs.databricks.com/aws/en/udf/unity-catalog).
Models are AI models packaged with MLflow and registered in Unity Catalog as functions. See [Manage model lifecycle in Unity Catalog](https://docs.databricks.com/aws/en/machine-learning/manage-model-lifecycle/).