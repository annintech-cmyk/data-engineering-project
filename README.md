# ⚡ PySpark and Databricks Data Cleaning

Hands-on **Databricks** notebooks for loading, cleaning and querying data with **PySpark**, **Spark SQL** and **Delta Lake**.

![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD4?style=flat-square)
![AWS S3](https://img.shields.io/badge/AWS%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white)

## 📓 Notebooks

| Notebook | What it shows |
|---|---|
| `read_csv.ipynb`, `handle_csv.ipynb` | Read CSVs from Unity Catalog volumes and S3 |
| `aws.dbquery.ipynb` | Create a Delta table on an S3 location |
| `Py_Movie.ipynb`, `SQL_Movie.dbquery.ipynb` | Explore a movies table with PySpark and SQL |
| `py_spark.ipynb`, `sql_in_spark.ipynb` | Aggregations, functions and schemas in Spark |
| `2_repartition.ipynb` | Repartitioning and partitioned writes |
| `DataCleaning_year.ipynb` | Cleaning messy year columns with pandas |
| `plot.ipynb`, `tensorflow_exp.ipynb` | Quick plots and TensorFlow basics |

## 🛠️ Tech stack

Databricks · PySpark · Spark SQL · Delta Lake · AWS S3 · pandas · seaborn

## 🚀 Run it

Import the notebooks into a Databricks workspace (**Workspace → Import**), attach a cluster or serverless compute, and update the table and volume paths to your own catalog.
