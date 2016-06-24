The AWS Training will be split into the following parts:

##### Table of contents
1. [EMR Setup](#emr)
2. [Linux and HDFS and Hue](#linux)
3. [Spark (Zeppelin)](#spark_zeppelin)
4. [SparkR](#sparkr)

<a name="emr"/>
## EMR Setup

1. https://account.activedirectory.windowsazure.com/applications/default.aspx
2. In AWS go to Services > EMR and click on 'Create Cluster'
3. Click on 'Advanced Options'
4. There is nothing to change in the first section just click 'Next'
5. Remove Task Instance Nodes by clicking the 'x' button net to them
6. Set spot prices to 0.1 and click 'Next'
7. Set Cluster name to <yourname>Cluster
8. Turn logging and termination protection off and click 'Next'
9. Select AWSTraining Key Pair and create cluster
10. When your cluster is up, follow the instruction  provided in the 'SSH and Enable Web Connection' instructions link.


<a name="linux"/>
## Linux and HDFS and Hue

<a name="spark_zeppelin"/>
## Spark (Zeppelin)

<a name="sparkr"/>
## SparkR