The AWS Training will be split into the following parts:

##### Table of contents
1. [EMR Setup](#emr)
2. [Linux and HDFS and Hue](#linux)
3. [Spark (Zeppelin)](#spark_zeppelin)
4. [SparkR](#sparkr)

<a name="emr"/>
## EMR Setup

1. https://account.activedirectory.windowsazure.com/applications/default.aspx
2. Click on the AWS application link
3. Make sure you are in the Ireland region (top right)
3. In AWS go to Services > EMR and click on 'Create Cluster'
3. Click on 'Advanced Options'
4. There is nothing to change in the first section just click 'Next'
5. Remove Task Instance Nodes by clicking the 'x' button net to them
6. Set spot prices to 0.1 and click 'Next'
7. Set Cluster name to <yourname>Cluster
8. Turn logging and termination protection off and click 'Next'
9. Select AWSTraining Key Pair and create cluster
10. When your cluster is up, follow the instruction  provided in the 'SSH and Enable Web Connection' instructions link. **If you are a Windows user this will include setting up putty, make sure to save your putty session settings before opening the connection.** For Mac and Linux users you will just need to make sure that the key file is in the right place. **There is a blocked link in the default instructions - please use: [FoxyProcy](https://chrome.google.com/webstore/detail/foxyproxy-standard/gcknhkkoolaabfmlnjonogaaifnjlfnp?hl=en)**


<a name="linux"/>
## Linux and HDFS and Hue

Based on the demonstration provided, try to do the following tasks.

1. Create new file hello-world with content “Hello World”
2. Put it into hadoop at /user/hadoop (hint see the hdfs dfs command)
3. List the contents of the hadoop folder /user/hadoop
4. Show the content of the file locally and within hadoop (hint both use the cat command)
5. Log into Hue and navigate to the file and open it
6. Using putty rerun the command to put a file into hadoop - what option do you need to add to make it work (hint: hdfs dfs -help <command> tells you the options)
7. Upload a file via the Hue web interface to see how you can do the same thing via Hue

<a name="spark_zeppelin"/>
## Spark (Zeppelin)

**Make sure to change first the interpreter settings to use 5G of memory for your executor! Also make sure that you load the CSV dependencies FIRST! If you forget fo to the Interpreter settings and restart the Spark interpreter.**

You can also add a property spark.executor.instances with value 8 - this is to tune the number of executors and it very much depends on the cluster you have available.

In this part we want to load a csv file into spark and work with it. You should be able to load a file, run queries on it, save it in a different format and load it again. For more information on spark go to [Spark Docs](http://spark.apache.org/documentation.html)

1. Read apache log CSV file *s3://ai-aws-training/examples/web_logs.csv*
2. List top 5 users regarding request count using spark scala and spark sql within the “dev” environment
3. Save file as parquet **into HDFS (not s3 this time)** partitioning by environment. Hint: to save to hdfs you just enter a normal unix path */path/to/my/file.parquet*. You want to write to the home directory of the zeppelin user */user/zeppelin/your-file.parquet*.
4. Load file from parquet
5. List top 5 users regarding request count using spark scala and spark sql within the “dev” environment
6. Save your request counts to s3 using csv (hint assign either your sql query to a data frame or use the result of your scala code which is a dataframe)
6. Check what other formats are natively supported. (Hint: Reading and writing after dataFrame.read/write is done using the DataFrameReader/Writer object. Check the scala doc)


<a name="sparkr"/>
## SparkR

Here we get you familiar how to run spark commands from within R on an AWS EMR cluster.

1. Create cluster using AWS-Training-Cluster as Template (clone)
2. In General Cluster Settings change the custom bootstrap action to have your username and password as optional arguments
3. Log into the master node using putty
4. Run the following commands (insert your username)

    ```bash
    hdfs dfs -mkdir /user/<your-username>
    hdfs dfs -chown <your-username> /user/<your-username>
    ```

5. What did the last two commands do?
6. Repeat the tasks from the previous exercise using R.
