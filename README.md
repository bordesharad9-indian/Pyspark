# PySpark Learning Notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bordesharad9-indian/Pyspark/blob/main/PySpark.ipynb)

A hands-on reference for PySpark DataFrames, Spark SQL and common data engineering tasks, in a single notebook: `PySpark.ipynb`. 

## S: Situation

Pandas works on a single machine and is limited by its memory. Apache Spark splits data into partitions and processes them in parallel, on one machine or a cluster. Learning it means knowing both the DataFrame API and Spark SQL, plus patterns such as window functions, de-duplication and reshaping.

## T: Task

Build a runnable reference in Google Colab that:

- sets up PySpark from scratch
- loads and explores real and sample data
- shows the same style of work in the DataFrame API and SQL
- collects reusable solutions to everyday problems

## A: Action

### 1. Setup and data loading

The notebook installs Java 8, Spark and PySpark, then creates a `SparkSession`, the entry point to Spark. It reads three kinds of input:

| Data | Source | Used for |
|---|---|---|
| Our World in Data COVID-19 CSV | Downloaded with `requests` | Schema, filtering, grouping, SQL |
| California housing CSV | Colab `sample_data` | Exploration, aggregation, null counts |
| Small in-memory tables | Python lists and pandas | Demonstrating each technique |

### 2. DataFrame operations

- **Inspect:** `printSchema`, `show`, `count`, `describe`
- **Transform:** `select`, `filter`, `orderBy`, `distinct`, `to_date`
- **Aggregate:** `groupBy` with `sum` and `agg`
- **Convert:** `createDataFrame(pandas_df)` and `toPandas()`

Spark is **lazy**: transformations such as `filter` only build a plan, and actions such as `show` or `count` run it.

### 3. Spark SQL

`createOrReplaceTempView` registers a DataFrame as a temporary table, which `spark.sql` can then query.

```python
df.createOrReplaceTempView("covid_data")
spark.sql("SELECT location, COUNT(*) FROM covid_data GROUP BY location").show()
```

### 4. Window functions

A window function calculates across related rows without collapsing them into one.

| Problem | Technique |
|---|---|
| Number rows within a group | `ROW_NUMBER() OVER (PARTITION BY ...)` |
| Keep the latest record per ID | `ROW_NUMBER` by date descending, keep 1 |
| Keep the first N rows per group | Filter on `row_number <= N` |
| Running total | `SUM() OVER (... ORDER BY date)` |
| 7-day moving average | `RANGE BETWEEN INTERVAL 6 DAYS PRECEDING AND CURRENT ROW` |
| Time between related events | `LEAD` with `DATEDIFF` |

Example: keep the most recent row for each ID.

```sql
WITH t AS (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY id ORDER BY date DESC) AS version_number
  FROM window_test
)
SELECT * FROM t WHERE version_number = 1
```

### 5. Tips and tricks

- **Reshape:** unpivot columns into rows with `stack`
- **Group into lists:** `collect_list` keeps duplicates, `collect_set` removes them
- **Clean:** replace values with a dictionary, filter nulls, rename columns
- **Text:** `split`, `reverse` and `regexp_extract`
- **Dates and files:** build a date range with `sequence` and `explode`; read many Parquet files with `glob`
- **External systems:** a JDBC connection template for Hive using `JayDeBeApi`

## R: Result

The notebook is a compact PySpark cheat sheet covering setup, exploration, SQL, window functions and data cleaning. It is useful for learners, interview revision and quick lookup.

### How to run

1. Click **Open In Colab** above.
2. Run the setup cell, then the other cells from top to bottom, section by section.
3. To run locally, install Java and run `pip install pyspark pandas numpy requests`. Skip the `apt` and `wget` commands and change the `/content/` paths. Use a Java version supported by your Spark release.

