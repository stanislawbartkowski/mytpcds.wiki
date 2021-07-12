## Server installation

Hive is the part of Hadoop stack. The test was conducted on HortonWorks 2.6.5, 3.1.5 and CDP 7.1.5 (Cloudera)

## Client setup

To run the test *beeline* command will be used. Make sure that *beeline* is running and can access Hive.

> beeline -u "jdbc:hive2://myhdp1.fyre.ibm.com:2181,myhdp3.fyre.ibm.com:2181,myhdp2.fyre.ibm.com:2181/;serviceDiscoveryMode=zooKeeper;zooKeeperNamespace=hiveserver2"<br>

> beeline

## Kerberos environment
Make sure that Kerberos ticket is obtained and valid before running the test.

## Authorization
It is not recommended to run the user *hive* admin user. Create an additional user (*perf*) and grant the user the authority to read and write in *perfdb* and *pefrte* databases.

## Create a databases

>create database perfdb;<br>
>create database perfte;

Prepare a temporary space for csv files.	
```bash	
hdfs dfs -mkdir /tmp/data	
hdfs dfs -chmod 777 /tmp/data	
```

## How databases are utilized by the tool

*perfte* is the staging database and the *perfdb* is used to store target tables in Parquet or ORC format. A user running the test should have full authority on both databases.

Steps performed to load data during the test.

* Copy the csv file to HDFS /tmp/data 
* Create external table in *perfte* database. The format is CSV text file.
* Create target table in *perfdb* in Parquet format using Hive command: CREATE TABLE .. AS PARQUET AS SELECT .. 

### Test configuration

> cp sh.templates/* . <br>
> vi conn.rc<br>

Make sure that line enabling *hive* is uncommented. Review the other variables and adjust to your environment.
```
export ENV=env/hive
```

https://github.com/stanislawbartkowski/mytpcds/blob/master/env/hive.rc
> mkdir env<br>
> cp env.templates/hive.rc env<br>
>vi env/hive.rc<br>

Parameter | Description | Default value
| ------------- | ------------- | ----- |
DBNAME | Database to run the test | perfdb
DBUSER | Database user name | sb
DBPASSWORD | Database user password. | User password (if required). If Hive is not configured for password then do not set this variable |
DBTYPE | hive | 
QUEUE1/2/3 | Allows assigning a stream to yarn queue, used only during throughput test | queue1/2/3  (look below)
HIVEURL | URL string, symbol XX-XX should be a placeholder for database name | Important: make sure that XX-XX text is included

### RunQueries client without Kerberos authentication
Parameter | Description | Default value
| ------------- | ------------- | ----- |
| JAVADRIVER | Hive JDBC standalone client | /usr/hdp/current/hive-client/jdbc/hive-jdbc-3.1.0.3.1.0.0-78-standalone.jar
| DBURL | JDBC URL string, instead of XX-XX use direct database name | jdbc:hive2://mdp1.sb.com:2181,mdp2.sb.com:2181,mdp3.sb.com:2181/perfb;serviceDiscoveryMode=zooKeeper;zooKeeperNamespace=hiveserver2
| DBPASSWORD | Password | XXXXXX
### RunQueries client with Kerberos authentication
Hive JDBC connection requires more attention because the Kerberos authentication cannot be included in the URL string. In Java code, Hadoop/Kerberos authentication is required before connection. The additional simple module is provided to accomplish this.
<br>
> cd HadoopAuth<br>
> mvn clean package<br>

Verify:<br>
> ll target
```
archive-tmp
classes
generated-sources
HadoopAuth-1.0-SNAPSHOT.jar
HadoopAuth-1.0-SNAPSHOT-jar-with-dependencies.jar
lib
maven-archiver
maven-status
```
Prepare Jaas file for Kerberos authentication and store it as env/kerberos-hive.jaas file.<br>
> vi env/kerberos-hive.jaas
```
Client {
  com.sun.security.auth.module.Krb5LoginModule required
  useTicketCache=true
  doNotPrompt=true
  useKeyTab=false
  debug=true;
};
```
This Jaas file uses cached Kerberos ticket assuming the user authenticated before. Can also be redefined to use keytab instead.
<br>

Parameter | Description | Default value
| ------------- | ------------- | ----- |
| JAVADRIVER | Hive JDBC standalone client and Hadoop authentication module | /usr/hdp/current/hive-client/jdbc/hive-jdbc-3.1.0.3.1.0.0-78-standalone.jar:HadoopAuth/target/HadoopAuth-1.0-SNAPSHOT-jar-with-dependencies.jar
| DBURL | JDBC URL string, instead of XX-XX use direct database name and include principal key | jdbc:hive2://mdp1.sb.com:2181,mdp2.sb.com:2181,mdp3.sb.com:2181/perfdb;serviceDiscoveryMode=zooKeeper;zooKeeperNamespace=hiveserver2;principal=hive/_HOST@CENTOS.COM.REALM
| DBPASSWORD | Ignored but cannot be empty, use X | X
| RUNQUERYPAR | Additional parameter telling RunQuery to load HadoopAuth and authenticate before making connection |  -hadoopKerberos
| JVMPARS | Use Jaas file for Kerberos authentication. In case of trouble, enable log debugging | "-Dsun.security.krb5.debug=true -Djava.security.auth.login.config=env/kerberos-hive.jaas"

### Explanation for QUEUE{N} parameter
This parameter corresponds to STREAMNO variable. Allows assignment of the execution of a particular STREAMNO to Yarn queue. The value of STREAMNO variable is added to 'QUEUE' and matches the QUEUE{N} environment variable. If found then Hive is executed in corresponding Yarn queue (tez.queue.name property). If QUEUE{N} variable does not exist or STREAMNO is not specified then Hive is executed in default queue. This parameter should be set for TPC-DS Throughput Test. If not set then all streams are executed in a single queue reducing the parallelism level.

Example:
* export QUEUE3=queue3
* export STREAMNO=3
* The Hive is executed in 'queue3' Yarn queue, value of QUEUE3 variable
<br>
In order to run the queries in 'default' queue, comment out all QUEUE lines


### Query generator for QUALIFY

Prepare hive.tpl file and save in TPC/DS *v2.11.0rc2/query_templates* directory.
```
define __LIMITA = "";
define __LIMITB = "";
define __LIMITC = " limit %d";
define _BEGIN = "-- start query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
define _END = "-- end query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
```

Uncomment the line in the *run.sh* script.
```
#./tpc.sh querystreams
./tpc.sh queryqualification
#./tpc.sh test
```

Run
<br>
> ./run.sh
```
...........
/mnt/repo/tpc/v2.13.0rc1//query_templates/query97.tpl replace DMS => 1200
/tmp/tmp.IWmzDY2C9V
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace YEAR => 1999
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace SDATE => 1999-02-22
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.1 => Sports
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.2 => Books
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.3 => Home
/tmp/tmp.IWmzDY2C9V
/mnt/repo/tpc/v2.13.0rc1//query_templates/query99.tpl replace DMS => 1200
/tmp/tmp.IWmzDY2C9V
qgen2 Query Generator (Version 2.13.0)
Copyright Transaction Processing Performance Council (TPC) 2001 - 2020
Parsed 99 templates
/tmp/tmp.IWmzDY2C9V
PASSED
```

Throughput test (4 streams)
> ./dsqgen -VERBOSE Y -DIRECTORY ../query_templates -INPUT ../query_templates/templates.lst -OUTPUT_DIR ../work/hivequeries -DIALECT hive -STREAMS 4 -sc 100

## Run the test
https://github.com/stanislawbartkowski/mytpcds#step-1-test-the-connection

### QUALIFY Test Result

(Cloudera CDP 7.1.5)

| QUALIFY | RESULT
| ---- | ----- |
| SQL coverage | 95/99 
| Qualify test | MATCHES 55<br>DIFFER 40<br>FAILED 5
