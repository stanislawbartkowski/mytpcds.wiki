### Server installation

SparkSQL is the part of Hadoop ecosystem although can be used as a standalone server. The test was performed on HortonWorks 2.6.5. Make sure that at least Spark 2.3 is installed.

SparkSQL test is running on the top of Hive tables. The data should be loaded using **Hive** method firstly.

https://github.com/stanislawbartkowski/mytpcds/wiki/Hive

### Client installation.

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
### Test configuration

https://github.com/stanislawbartkowski/mytpcds/blob/master/env/hive.rc

Parameter | Description | Default value
| ------------- | ------------- | ----- |
DBNAME | Database to run the test | perfdb
TENAME | Staging database | perfte
DBUSER | Database user name | sb
HIVEURL | -u parameter for beeline command. XX-XX is the placeholder for database name | 
DBTYPE | hive | 
| HDFSPATH | Temporary space in HDFS used during data loading | /tmp/data
| REPLACEPIPES | Replace pipes, string concatenation, with CONCAT function. Pipes are implemented in Hive 2.2 | X

### Test configuration

https://github.com/stanislawbartkowski/mytpcds/blob/master/env/thrive.rc

The property file is exactly the same as for Hive. The only difference is URL parameter which should be set accordingly. Also ./dsqgen query generator is the same for SparkSQL and can reuse Hive related queries.

