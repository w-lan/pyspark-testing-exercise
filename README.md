# pyspark-testing-exercise 
## pytest and Ruff linter and formatter

Build a small Bronze → Silver PySpark transformation project, similar to the data cleansing you would perform in a Databricks pipeline, but without requiring Databricks itself. 

The exercise will cover: 
- PySpark DataFrame transformations and explicit schemas. 
- Cleansing strings, casting data types, handling nulls and invalid values. 
- Writing reusable transformation functions. 
- Using pytest fixtures, parameterised tests and DataFrame assertions. 
- Using Ruff for linting and formatting. 
- Intentionally introducing a bug and demonstrating that your tests detect it. 

Keep the transformation logic independent of Databricks-specific functionality such as @dlt.table. This is good practice because the same transformation functions can subsequently be imported into a Databricks pipeline and tested independently of it. 
