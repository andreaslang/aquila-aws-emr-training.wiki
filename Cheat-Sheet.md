1. [Linux Commands](#linux)
2. [HDFS Commands](#hdfs)
3. [Spark Snippets](#spark)
4. [SparkR in RStudio](#sparkr)
5. [Hive](#hive)
6. [Batting Zeppelin](#bzep)
7. [Batting SparkR](#br)
7. [Hive Partitioning](#hpar)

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
    .avg("value") // other aggregations possible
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
    
sqlContext <-sparkRHive.init(sc)
    
path <-file.path("s3://ai-mls-store/banking.json")
bankingDF <-read.json(sqlContext, path)
printSchema(bankingDF)

registerTempTable(bankingDF, "banking")
banking <- sql(sqlContext, "SELECT * FROM banking")
head(banking)
```

<a name="hive"/>
# Hive

* create folder <your name>
* create folder <your name>/avgruns
* create folder <your name>/partition
* create folder <your name>/spark-avg

## More recent versions of EMR
More recent versions of emr use Tez as default engine, this isn't always stable. If you have problems put the following at the start of your hive script:

```sql
set hive.execution.engine=mr;
```

## Reading data
**UPLOAD THE BATTING DATA FILES TO YOUR CLUSTER**

```sql
drop table batting;
create external table if not exists batting
(
playerid string,	
yearid int,	
stint int,	
teamid string,	
lgid string,	
games int,	
g_batting int,	
at_bats int,	
runs int,	
hits int,	
doubles int,	
triples int,	
home_runs int,	
runs_batted_in int,	
stolen_bases int,	
caught_stealing int,	
bases_on_balls int,	
strikeouts int,	
intentional_bases_on_balls int,	
hit_by_pitch int,	
sacrifice_hits int,	
sacrifice_files int,	
ground_into_double_plays int,	
g_old int
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n'
LOCATION 's3://ai-aws-training/examples/batting/'
tblproperties("skip.header.line.count"="1");
```

**UPLOAD THE MASTER DATA FILES TO YOUR CLUSTER**

```sql
drop table master;
create external table if not exists master
(
lahmanid int,	
playerid string,	
managerid string,	
hofid string,	
birthyear int,	
birthmonth int,	
birthday int,	
birthcountry string,	
birthstate string,	
birthcity string,	
deathyear int,	
deathmonth int,	
deathday int,	
deathcountry string,	
deathstate string,	
deathcity string,	
namefirst string,	
namelast string,	
namenote string,	
namegiven string,	
namenick string,	
weight int,	
height int,	
bats string,	
throws string,	
debut string,	
finalgame string,	
college string,	
lahman40id string,	
lahman45id string,	
retroid string,	
holtzid string,	
bbrefid string
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n'
LOCATION 's3://ai-aws-training/examples/master/'
tblproperties("skip.header.line.count"="1");
```

**LOOKING AT OUR DATA WITHOUT SAVING THE RESULTS IN HDFS OR S3, SEE OUR DATA**

```sql
select * from batting limit 1000; 
```

**COUNT HOW MANY RECORDS WE HAVE IN BATTING**

```sql
select count(*) as recs from batting; 
```

**HIGHEST RUNS FOR EACH YEAR**

```sql
select yearid, max(runs) as runs from batting group by yearid;
```

**FIGURE OUT WHICH PLAYER WAS MAKING THOSE RUNS AND WRITING TO TEMPORARY HDFS TABLE**

```sql
create table max_runs as
select yearid, max(runs) as runs from batting group by yearid;

select a.yearid, a.playerid, a.runs from batting a  
inner join max_runs b  
on a.yearid = b.yearid and a.runs = b.runs;
```

or

```sql
select a.yearid, a.playerid, a.runs from batting a  
join (select yearid, max(runs) as runs from batting group by yearid ) b  
on (a.yearid = b.yearid and a.runs = b.runs);
```

**AVG RUNS BY PLAYER AND WRITING TO S3 BUCKET**

```sql
create external table if not exists avgruns
(
yearid int,	
avg_runs int,	
tot_hits int
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n'
LOCATION 's3://ai-aws-training/arnold/avgruns/';

insert overwrite table avgruns
select yearid, avg(runs) as runs, sum(hits) as hitd from batting group by yearid;
```

<a name="bzep"/>
# Batting data in zeppelin

## Spark 1.x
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
    .load("s3://ai-aws-training/examples/batting/Batting2.csv")
    .cache()

// print schema of data
df.printSchema()

// ####PRINT FIRST FIVE LINES OF DATA - SPARK#####
df.show(5)

// ####REGISTER FILE AS A TEMP TABLE READY FOR SQL CODING#####
df.registerTempTable("batting")
```

## Spark 2.x
```scala
val df = sqlContext.read
    .option("header", "true") // Use first line of all files as header
    .option("inferSchema", "true") // Automatically infer data types
    .csv("s3://ai-aws-training/examples/batting/Batting2.csv")
    .cache()

// print schema of data
df.printSchema()

// ####PRINT FIRST FIVE LINES OF DATA - SPARK#####
df.show(5)

// ####REGISTER FILE AS A TEMP TABLE READY FOR SQL CODING#####
df.createOrReplaceTempView("batting")
```

**PRINT FIRST FIVE LINES OF DATA - SQL**

```sql
%sql
select * from batting limit 10
```
**COUNT NUMBER OF RECORDS - SQL**

```sql
%sql
select count(*) as recs from batting
```

**WRITE DATA BACK TO S3 BUCKET**

## Spark 1.x
```scala
val df2 = sqlContext.sql("select yearid, max(runs) as runs from batting group by yearid")

df2.write
    .format("com.databricks.spark.csv")
    .option("header", "true")
    .save("s3://ai-aws-training/arnold/spark-avg/avgruns.csv")

```

## Spark 2.x
```scala
val df2 = sqlContext.sql("select yearid, max(runs) as runs from batting group by yearid")

df2.write
    .option("header", "true")
    .csv("s3://ai-aws-training/arnold/spark-avg/avgruns.csv")
```

<a name="br"/>
# Batting data in SparkR

```R
Sys.setenv(SPARK_HOME="/usr/lib/spark/")
Sys.setenv(JAVA_HOME="/usr/lib/jvm/jre/")
.libPaths(c(file.path(Sys.getenv("SPARK_HOME"),"R","lib"),.libPaths()))
library(SparkR)

sc <- SparkR::sparkR.init(master = "yarn-client", sparkPackages=c("com.databricks:spark-avro_2.10:2.0.1", "com.databricks:spark-csv_2.10:1.4.0")) 

sqlContext <-sparkRSQL.init(sc)

path <-file.path("s3://ai-aws-training/examples/batting/Batting2.csv")
battingDF <- read.df(sqlContext, path, source = "com.databricks.spark.csv", inferSchema = "true", header="true")
printSchema(battingDF)

registerTempTable(battingDF, "batting")
batting <- sql(sqlContext, "SELECT * FROM batting limit 10000")
head(batting)

View(batting)

somestats <- collect(describe(batting))

View(somestats)

somestats2 <- describe(batting,"hits","runs")

View(somestats2)

maxcolumns <- collect(select(batting, max(batting$runs), stddev(batting$hits)))

View(maxcolumns)

sampledata1 <- sql(sqlContext, "SELECT hits FROM batting WHERE games > 100")
View(sampledata1)

groupeddata <- head(summarize(groupBy(batting, batting$yearid), sumx = sum(batting$hits)))

```

<a name="hpar"/>
#PARTITIONING DATA IN HIVE

```sql
set hive.exec.dynamic.partition=true;
set hive.exec.dynamic.partition.mode=nonstrict;
set hive.exec.max.dynamic.partitions=100000000;
set hive.exec.max.dynamic.partitions.pernode=100000000;
set hive.exec.max.created.files = 100000000;
set mapreduce.map.failures.maxpercent = 5;
set mapreduce.reduce.failures.maxpercent = 5;
set mapred.skip.mode.enabled=true;
set mapred.skip.map.max.skip.records=9223372036854775807;
set mapred.skip.map.max.skip.groups=9223372036854775807;
set mapred.skip.attempts.to.start.skipping=2;

drop table if exists batting_part;
create external table if not exists batting_part
(
playerid string,	
yearid int,	
stint int,	
teamid string,	
lgid string,	
games int,	
g_batting int,	
at_bats int,	
runs int,	
hits int,	
doubles int,	
triples int,	
home_runs int,	
runs_batted_in int,	
stolen_bases int,	
caught_stealing int,	
bases_on_balls int,	
strikeouts int,	
intentional_bases_on_balls int,	
hit_by_pitch int,	
sacrifice_hits int,	
sacrifice_files int,	
ground_into_double_plays int,	
g_old int
)
partitioned by (tstamp_year int)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n'
LOCATION 's3://ai-aws-training/arnold/partition/';

insert overwrite table batting_part partition (tstamp_year)
select
playerid,	
yearid,	
stint,	
teamid,	
lgid,	
games,	
g_batting,	
at_bats,	
runs,	
hits,	
doubles,	
triples,	
home_runs,	
runs_batted_in,	
stolen_bases,	
caught_stealing,	
bases_on_balls,	
strikeouts,	
intentional_bases_on_balls,	
hit_by_pitch,	
sacrifice_hits,	
sacrifice_files,	
ground_into_double_plays,	
g_old,
yearid as tstamp_year
from batting;

msck repair table batting_part;

######LOAD JUST 1931 DATA##########

set hive.exec.dynamic.partition=true;
set hive.exec.dynamic.partition.mode=nonstrict;

drop table if exists batting_1931;
create external table if not exists batting_1931
(
playerid string,	
yearid int,	
stint int,	
teamid string,	
lgid string,	
games int,	
g_batting int,	
at_bats int,	
runs int,	
hits int,	
doubles int,	
triples int,	
home_runs int,	
runs_batted_in int,	
stolen_bases int,	
caught_stealing int,	
bases_on_balls int,	
strikeouts int,	
intentional_bases_on_balls int,	
hit_by_pitch int,	
sacrifice_hits int,	
sacrifice_files int,	
ground_into_double_plays int,	
g_old int
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n'
LOCATION 's3://ai-aws-training/arnold/partition/tstamp_year=1931';

msck repair table batting_1931;
```