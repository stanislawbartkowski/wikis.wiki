# Description

Several useful code snippets

# Install

> pip3 install pyspark

# Initalize

```python
import pyspark
sc = pyspark.SparkContext()

spark = pyspark.sql.SparkSession(sc)
```
# Read http

```python
val n = "https://raw.githubusercontent.com/sehgalayush1/movie_revenue/master/ml_modules/data/" 
val f = "BollywoodMovieDetail.csv"

spark.sparkContext.addFile(n+f)
val movies = spark.read.option("header", "true").option("inferSchema", "true").csv(SparkFiles.get(f))
```
# Read/write

```python
products = spark.read.csv(
    "products.csv", header=True, mode="DROPMALFORMED"
)

sellers.write.parquet("sellers_parquet", mode="overwrite")

products = spark.read.parquet("products_parquet")
```