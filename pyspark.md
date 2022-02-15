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
# Transformation

## Sample tranformation
```python
# import what we will need
from pyspark.sql.functions import when, col, mean, desc, round,avg,round

df_divorced = data.select(col('occupation'), when(col('marital-status') == 'Divorced',1).otherwise(0).alias('is_divorced'))
data.select('education').distinct().show()
data.select('marital-status').distinct().show()
data.select('education-num','education').distinct().show()
df_bachelor.filter(col('is_bachelor') == 1).groupBy('education').count().show()
df_bachelor.groupBy('education').count().show()
```
## groupBy and column name 
```
sales.groupBy('product_id').agg(count('*').alias('numof')).show()
```
## groupBy and filter
```
sales.groupBy('product_id').agg(count('*').alias('numof')).filter(col('numof') > 1).count()
```
## sort desc
```python
sales.groupBy('product_id').agg(count('*').alias('numof')).orderBy(col('numof').desc()).show()
```
# Different commands

> sc._conf.getAll()<br>
#  Modify spark configuration
```python
import os
pyspark_submit_args ='--master local[8] --executor-memory 5G --driver-memory 10G --num-executors 8 pyspark-shell' 
os.environ["PYSPARK_SUBMIT_ARGS"] = pyspark_submit_args
```