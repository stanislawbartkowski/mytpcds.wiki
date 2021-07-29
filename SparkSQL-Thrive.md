# Not supported on Cloudera

### Server installation

SparkSQL is the part of Hadoop ecosystem although can be used as a standalone server. The test was performed on HortonWorks 2.6.5. Make sure that at least Spark 2.3 is installed.

SparkSQL test is running on the top of Hive tables. The data should be loaded using **Hive** method firstly.

https://github.com/stanislawbartkowski/mytpcds/wiki/Hive

Do not run **./tpc.sh createtables**, **./tpc.sh loaddata** phase. Start with **./tpc.sh verifyload** directly.

The test can fail with the exception
```
spark-hive-org.apache.spark.sql.hive.thriftserver.HiveThriftServer2-1-myhdp1.fyre.ibm.com.out.1:Exception in thread "HiveServer2-Handler-Pool: Thread-865" java.lang.OutOfMemoryError: Java heap space
```
To resolve the issue, the SPARK_DAEMON_MEMORY parameter should be increased. 

### Client installation

## Spark Thrift Server

To run the test, the Spark Thrift Server should be up and running. Configure **beeline** client to connect to Spark Thrift Server.

Example:
```bash
sb@myhdp1 bin]$ beeline -u "jdbc:hive2://myhdp1.fyre.ibm.com:10016" -n sb
Connecting to jdbc:hive2://myhdp1.fyre.ibm.com:10016
Connected to: Spark SQL (version 2.3.0.2.6.5.0-292)
Driver: Hive JDBC (version 1.2.1000.2.6.5.0-292)
Transaction isolation: TRANSACTION_REPEATABLE_READ
Beeline version 1.2.1000.2.6.5.0-292 by Apache Hive
0: jdbc:hive2://myhdp1.fyre.ibm.com:10016> show databases;
+---------------+--+
| databaseName  |
+---------------+--+
| bigsql        |
| default       |
| monit         |
| perfdb        |
| perfte        |
| sb            |
| sysibm        |
| testdb        |
| testdb1       |
| testdb3       |
+---------------+--+
10 rows selected (1,11 seconds)
0: jdbc:hive2://myhdp1.fyre.ibm.com:10016> 
```
## spark-sql

The test can be executed using spark-sql command line tool. In this case, Spark Thrift Server is not necessary. Before running the test, make sure that spark-sql command is ready to use. While using spark-sql command, there is a time penalty to start and stop spark environment.

### HDP 3.1
In HDP 3.1 *sparksql* and *hive* do not share the same tablespace. Using *spark-sql* command line tool, create databases used for TPC test.
> spark-sql<br>
> create database perfte;<br>
> create database perfdb;<br>
> show databases;<br>

### HDP 2.6.5
In HDP 2.6.5, *spark-sql* and *hive* share the same tablespace. Assuming that data is load using *beeline*, verify that databases are already created. 
```bash
[sb@myhdp1 mytpcds]$ export SPARK_MAJOR_VERSION=2
[sb@myhdp1 mytpcds]$ spark-sql --master yarn --num-executors 2 -S 
SPARK_MAJOR_VERSION is set to 2, using Spark2
18/12/14 16:39:39 INFO metastore: Trying to connect to metastore with URI thrift://myhdp3.fyre.ibm.com:9083
18/12/14 16:39:39 INFO metastore: Connected to metastore.
18/12/14 16:39:40 INFO SessionState: Created local directory: /tmp/d5c21f1f-7647-4c02-8985-6a67f77ee26d_resources
18/12/14 16:39:41 INFO SessionState: Created HDFS directory: /tmp/hive/sb/d5c21f1f-7647-4c02-8985-6a67f77ee26d
18/12/14 16:39:41 INFO SessionState: Created local directory: /tmp/sb/d5c21f1f-7647-4c02-8985-6a67f77ee26d
18/12/14 16:39:41 INFO SessionState: Created HDFS directory: /tmp/hive/sb/d5c21f1f-7647-4c02-8985-6a67f77ee26d/_tmp_space.db
18/12/14 16:39:42 WARN Utils: Service 'SparkUI' could not bind on port 4040. Attempting port 4041.
18/12/14 16:39:42 WARN Utils: Service 'SparkUI' could not bind on port 4041. Attempting port 4042.
18/12/14 16:39:42 WARN Utils: Service 'SparkUI' could not bind on port 4042. Attempting port 4043.
spark-sql> show databases
         > ;
bigsql
default
monit
perfdb
perfte
sb
sysibm
testdb
testdb1
testdb3
spark-sql> 
```

### Test configuration

## Spark Thrift Server

https://github.com/stanislawbartkowski/mytpcds/blob/master/env/thrive.rc

The property file is exactly the same as for Hive. The only difference is URL parameter which should be set accordingly. Also ./dsqgen query generator is the same for SparkSQL and can reuse Hive related queries.

## spark-sql

https://github.com/stanislawbartkowski/mytpcds/blob/master/env/sparksql.rc

Parameter | Description | Default value
| ------------- | ------------- | ----- |
DBNAME | Database to run the test | perfdb
DBUSER | Database username | sb
SPARKSQLPARAM | Command line parameters for spark-sql | --master yarn --num-executors 2 -S
DBTYPE | sparksql | 

### Power Test

For *sparksql* generate queries:
> ./dsqgen -VERBOSE Y -DIRECTORY ../query_templates -INPUT ../query_templates/templates.lst -OUTPUT_DIR ../work/sparksqlqueries -DIALECT hive -sc 100<br>

For *sparksql*, the same queries like hive.

### Throughput test

For *sparsql* 
> ./dsqgen -VERBOSE Y -DIRECTORY ../query_templates -INPUT ../query_templates/templates.lst -OUTPUT_DIR ../work/sparksqlqueries -DIALECT hive -STREAMS 4 -sc 100

## Test coverage

Number of failed queries: 6. Test coverage: 94% (93/99)

## Failed queries
| Query number | Template | Result | Problem |
| ------------- | ------------- | ------------- | ----- | 
| query27 | query28.tpl | FAILED | Detected cartesian product for INNER join between logical plans
| query60 | query61.tpl | FAILED |Join condition is missing or trivial.
| query71 | query72.tpl | FAILED |Error: org.apache.spark.sql.AnalysisException: cannot resolve '(d1.`d_date` + 5)' due to data type mismatch: differing types in '(d1.`d_date` + 5)' (date and int).; line 20 pos 18;
| query76 | query77.tpl | FAILED | Error: org.apache.spark.sql.AnalysisException: Detected cartesian product for INNER join between logical plans
| query87 | query88.tpl | FAILED | Join condition is missing or trivial. Use the CROSS JOIN syntax to allow cartesian products between these relations.; | (state=,code=0)
| query89 | query90.tpl | FAILED |Join condition is missing or trivial. Use the CROSS JOIN syntax to allow cartesian products between these relations.; (state=,code=0)

## QUALIFY Test result

| Query number | Template | Result | Result match | Number of lines in result |
| ------------- | ------------- | ----- | ----- | -----|
query00 | query1.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query01 | query2.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query02 | query3.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query03 | query4.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query04 | query5.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query05 | query6.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query06 | query7.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query07 | query8.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query08 | query9.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query09 | query10.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query10 | query11.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query11 | query12.tpl | PASSED| DIFFER | NUMBER OF LINES MATCHES
query12 | query13.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query13 | query14.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query14 | query15.tpl | PASSED| DIFFER | NUMBER OF LINES MATCHES
query15 | query16.tpl | PASSED| DIFFER | NUMBER OF LINES MATCHES
query16 | query17.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query17 | query18.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query18 | query19.tpl | PASSED| DIFFER | NUMBER OF LINES MATCHES
query19 | query20.tpl | PASSED| MATCH | NUMBER OF LINES MATCHES
query20 | query21.tpl | PASSED| DIFFER | NUMBER OF LINES MATCHES
query21 | query22.tpl | PASSED| DIFFER | NUMBER OF LINES MATCHES
query22 | query23.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query23 | query24.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query24 | query25.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query25 | query26.tpl | PASSED| MATCH | NUMBER OF LINES MATCHES
query26 | query27.tpl | PASSED| DIFFER | NUMBER OF LINES MATCHES
query27 | query28.tpl | FAILED
query28 | query29.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query29 | query30.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query30 | query31.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query31 | query32.tpl | PASSED| MATCH | NUMBER OF LINES MATCHES
query32 | query33.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query33 | query34.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query34 | query35.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query35 | query36.tpl | PASSED| DIFFER | NUMBER OF LINES MATCHES
query36 | query37.tpl | PASSED| MATCH | NUMBER OF LINES MATCHES
query37 | query38.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query38 | query39.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query39 | query40.tpl | PASSED| MATCH | NUMBER OF LINES MATCHES
query40 | query41.tpl | PASSED| MATCH | NUMBER OF LINES MATCHES
query41 | query42.tpl | PASSED| MATCH | NUMBER OF LINES MATCHES
query42 | query43.tpl | PASSED| MATCH | NUMBER OF LINES MATCHES
query43 | query44.tpl | PASSED| MATCH | NUMBER OF LINES MATCHES
query44 | query45.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query45 | query46.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query46 | query47.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query47 | query48.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query48 | query49.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query49 | query50.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query50 | query51.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query51 | query52.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query52 | query53.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query53 | query54.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query54 | query55.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query55 | query56.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query56 | query57.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query57 | query58.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query58 | query59.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query59 | query60.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query60 | query61.tpl | FAILED
query61 | query62.tpl | PASSED| DIFFER | NUMBER OF LINES MATCHES
query62 | query63.tpl | PASSED| MATCH | NUMBER OF LINES MATCHES
query63 | query64.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query64 | query65.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query65 | query66.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query66 | query67.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query67 | query68.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query68 | query69.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query69 | query70.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query70 | query71.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query71 | query72.tpl | FAILED
query72 | query73.tpl | PASSED| MATCH | NUMBER OF LINES MATCHES
query73 | query74.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query74 | query75.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query75 | query76.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query76 | query77.tpl | FAILED
query77 | query78.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query78 | query79.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query79 | query80.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query80 | query81.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query81 | query82.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query82 | query83.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query83 | query84.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query84 | query85.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query85 | query86.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query86 | query87.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query87 | query88.tpl | FAILED
query88 | query89.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query89 | query90.tpl | FAILED
query90 | query91.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query91 | query92.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query92 | query93.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query93 | query94.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query94 | query95.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query95 | query96.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query96 | query97.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query97 | query98.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query98 | query99.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
