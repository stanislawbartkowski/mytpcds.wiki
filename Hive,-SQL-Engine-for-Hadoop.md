## Server installation

Hive is the part of Hadoop stack. The test was conducted on HortonWorks 2.6.5 and IBM BigSQL 5.03 installed.

## Client setup

To run the test **beeline** command line should be configured. Example.

> beeline -u "jdbc:hive2://myhdp1.fyre.ibm.com:2181,myhdp3.fyre.ibm.com:2181,myhdp2.fyre.ibm.com:2181/;serviceDiscoveryMode=zooKeeper;zooKeeperNamespace=hiveserver2"

## Create database and user

Create two databases, **perfte** is the staging database and the **perfdb** is used to store target tables in Parquet format. User used to run the test should have the full authority on both databases.

Steps to load data
* Copy the csv file to HDFS /tmp/data 
* Create external table in **perfte** database
* Create target table in **perfdb** in Parquet format using Hive command: CREATE TABLE .. AS PARQUET AS SELECT .. 

> create database perfdb;

>create database perfte;

Prepare a temporary space for csv files.
```bash
hdfs dfs -mkdir /tmp/data
hdfs dfs -chmod 777 /tmp/data
```

### Test configuration

https://github.com/stanislawbartkowski/mytpcds/blob/master/env/hive.rc

Parameter | Description | Default value
| ------------- |:-------------:| -----:|
DBNAME | Database to run the test | perfdb
TENAME | Staging database | perfte
DBUSER | Database user name | sb
HIVEURL | -u parameter for beeline command. XX-XX is the placeholder for database name | 
DBTYPE | hive | 
| HDFSPATH | Temporary space in HDFS used during data loading | /tmp/data
| REPLACEPIPES | Replace pipes, string concatenation, with CONCAT function. Pipes are implemented in Hive 2.2 | X

### Query generator for QUALIFY

Prepare hive.tpl file
```
define __LIMITA = "";
define __LIMITB = "";
define __LIMITC = " limit %d";
define _BEGIN = "-- start query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
define _END = "-- end query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
```

Generate query
> ./dsqgen -VERBOSE Y -DIRECTORY ../query_templates -INPUT ../query_templates/templates.lst -OUTPUT_DIR ../work/hivequeries -DIALECT hive -QUALIFY Y
