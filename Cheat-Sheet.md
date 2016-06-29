1. [Linux Commands](#linux)
2. [HDFS Commands](#hdfs)
3. [Spark Snippets](#spark)
4. [SparkR in RStudio](#sparkr)

<a name="linux"/>
# Linux Commands

* **ls** - Lists contents of current directory. May be used with options -a (include hidden files), -l (long list format) and -h (human readable file size)
* **mkdir name** - Create directory with given name
* **mv source target** - Move a file/directory from source to target
* **cp source(s) target** - Copy file(s) to target
* **cat file(s)** - Prints contents of file(s) to shell (concatenated)
* **less file** - Opens file to scroll and read
* **nano file** - Opens file to edit (or creates new file if it doesn’t exist and edits it)
* **touch** - Create empty file
* **chown user:group file(s)** - Changes ownership of provided files
* **chmod 600 file(s)** - Changes permissions for files
* **sudo command** - Switch user and execute command. By default the user will be root (the admin user) which allows you to execute system changing commands.
* **man other command** - Show help for another command.

<a name="hdfs"/>
# HDFS Commands

* **hdfs dfs -ls folder** - List content of folder in hdfs
* **hdfs dfs -put source target** - Copy a file from the local file system and put it into hdfs
* **hdfs dfs -rm file(s)** - Remove a file from hdfs
* **hdfs dfs -cat file(s)** - Prints contents of file(s) in hdfs to shell (concatenated)
* **hdfs dfs -help command** - Show additional help and options for any hdfs command

<a name="spark"/>
# Spark Snippets
## Loading JSON

JSON like parquet is supported natively in Spark.

```scala
val jsonDF = sqlContext.read.json("s3://bucket/path/file.json")
```

## Loading CSV

CSV is not supported natively which is why we need to add a dependency. Any other non-native format would work in a similar way just modifying the format String as found in the documentation of the dependency.

```scala
%dep
z.reset()
z.load("com.databricks:spark-csv_2.10:1.4.0")
```

```scala
val df = sqlContext.read
    .format("com.databricks.spark.csv")
    .option("header", "true") // Use first line of all files as header
    .option("inferSchema", "true") // Automatically infer data types
    .load("s3://bucket/path/file.csv")
df.printSchema()
df.cache()
df.registerTempTable("access")
```

## Writing JSON

Any other natively supported format works the same.

```scala
df.write.json("s3://bucket/path/file.json")
```

## Writing CSV

Partitioning by columns and by files (repartition) are commented out.

```scala
df.write
//    .partitionBy("column1", "column2")
//    .repartition(1)
    .format("com.databricks.spark.csv")
    .option("header", "true")
    .save("s3://bucket/path/file.csv")
```

## Spark filtering and grouping

All the methods on a dataframe return again a dataframe and you are adding more and more transfomations.
To see more methods available on a dataframe see [DataFrame](http://spark.apache.org/docs/latest/api/scala/#org.apache.spark.sql.DataFrame).

```scala
df
    .filter("name != 'test'")
    .groupBy("name")
    .avg(value) // other aggregations possible
    .sort($"avg(value)".desc)
    .show(5)
```

<a name="sparkr"/>
# SparkR in RStudio

You need to be aware, this code will only work if RStudio is installed on a cluster node (usually the master node).

```R
Sys.setenv(SPARK_HOME="/usr/lib/spark/")
Sys.setenv(JAVA_HOME="/usr/lib/jvm/jre/")
.libPaths(c(file.path(Sys.getenv("SPARK_HOME"),"R","lib"),.libPaths()))
library(SparkR)
    
sc <- SparkR::sparkR.init(
    master = "yarn-client", 
    sparkPackages=c(
        "com.databricks:spark-avro_2.10:2.0.1", 
        "com.databricks:spark-csv_2.10:1.4.0"
    ),  
    sparkEnvir=list(spark.executor.memory="5g")
)
    
sqlContext <-sparkRSQL.init(sc)
    
path <-file.path("s3://ai-mls-store/banking.json")
bankingDF <-read.json(sqlContext, path)
printSchema(bankingDF)

registerTempTable(bankingDF, "banking")
banking <- sql(sqlContext, "SELECT * FROM banking")
head(banking)
```
