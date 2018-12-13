## Server installation

Hive is the part of Hadoop stack. The test was conducted on HortonWorks 2.6.5 and IBM BigSQL 5.03 installed.

## Client setup

To run the test **beeline** command line should be configured. Example.

> beeline -u "jdbc:hive2://myhdp1.fyre.ibm.com:2181,myhdp3.fyre.ibm.com:2181,myhdp2.fyre.ibm.com:2181/;serviceDiscoveryMode=zooKeeper;zooKeeperNamespace=hiveserver2"

## Create database and user

Create two databases, **perfte** is used load data in csv format and the **perfdb** is used to store target tables in Parquet or ORC format. User used to run the test should have the full authority on both databases.

> create database perfdb;

>create database perfte;

Prepare a temporary space for csv files.
```bash
hdfs dfs -mkdir /tmp/data
hdfs dfs -chmod 777 /tmp/data
```