### Oracle server installation

It is possible to utilize Docker version of Oracle.

Download Oracle zip image. For Oracle 18.3 **LINUX.X64_180000_db_home.zip** file.

https://www.oracle.com/technetwork/database/enterprise-edition/downloads/oracle18c-linux-180000-5022980.html

Read the description :
https://github.com/oracle/docker-images/tree/master/OracleDatabase/SingleInstance

Next step is to clone the repository.

>  wget https://github.com/oracle/docker-images/blob/master/OracleDatabase/SingleInstance/dockerfiles/buildDockerImage.sh

> cd docker-images/OracleDatabase/SingleInstance/dockerfiles

Copy **LINUX.X64_180000_db_home.zip** to **18.3.0** directory.

Run the build command:

> ./buildDockerImage.sh -e

Start the container and wait until the database is ready.

> docker run --name oracle -e ORACLE_PWD=oracle  -p 1521:1521 -p 5500:5500 oracle/database:18.3.0-ee

```
The Oracle base remains unchanged with value /opt/oracle
#########################
DATABASE IS READY TO USE!
#########################
The following output is now a tail of the alert.log:
ORCLPDB1(3):CREATE SMALLFILE TABLESPACE "USERS" LOGGING  DATAFILE  '/opt/oracle/oradata/ORCLCDB/ORCLPDB1/users01.dbf' SIZE 5M REUSE AUTOEXTEND ON NEXT  1280K MAXSIZE UNLIMITED  EXTENT MANAGEMENT LOCAL  SEGMENT SPACE MANAGEMENT  AUTO
ORCLPDB1(3):Completed: CREATE SMALLFILE TABLESPACE "USERS" LOGGING  DATAFILE  '/opt/oracle/oradata/ORCLCDB/ORCLPDB1/users01.dbf' SIZE 5M REUSE AUTOEXTEND ON NEXT  1280K MAXSIZE UNLIMITED  EXTENT MANAGEMENT LOCAL  SEGMENT SPACE MANAGEMENT  AUTO
ORCLPDB1(3):ALTER DATABASE DEFAULT TABLESPACE "USERS"
ORCLPDB1(3):Completed: ALTER DATABASE DEFAULT TABLESPACE "USERS"
2018-12-10T12:47:39.417616+00:00
ALTER SYSTEM SET control_files='/opt/oracle/oradata/ORCLCDB/control01.ctl' SCOPE=SPFILE;
2018-12-10T12:47:39.426540+00:00
ALTER SYSTEM SET local_listener='' SCOPE=BOTH;
   ALTER PLUGGABLE DATABASE ORCLPDB1 SAVE STATE
Completed:    ALTER PLUGGABLE DATABASE ORCLPDB1 SAVE STATE
```
### Oracle client software

https://www.oracle.com/technetwork/database/database-technologies/instant-client/downloads/index.html

Make sure that connection is working, assuming that thinkde hostname and password **oracle**

>sqlplus sys/oracle@//thinkde:1521/ORCLCDB as sysdba

### Prepare performance database/schema

>create user c##perf identified by secret;

> GRANT ALL PRIVILEGES TO c##perf;

Check that user **perf** can connect and execute queries.

>sqlplus c##perf/secret@//thinkde:1521/ORCLCDB

```sql
SQL> create table x (x int);

Table created.

SQL> insert into x values(1);

1 row created.

SQL> select * from x;

	 X
----------
	 1

SQL> drop table x;

Table dropped.
```
### Performance test configuration

https://github.com/stanislawbartkowski/mytpcds/blob/master/env/oracle.rc

Parameter | Description | Default value
| ------------- |:-------------:| -----:|
TMPQ | Temporary directory to keep queries before running | /tmp/mytpcds/oraclequeries
LOGDIR | Directory for log file | /tmp/mytpcds/oraclelog
TCPROOT | Root directory for unpacked TPC-DS package | /home/sbartkowski/work/v2.10.0rc2
DBNAME | Not used | XX
DBUSER | Not used | XX
DBPASSWORD | Not used | XXX
URL | Connection string for sqlplus | URL="c##perf/secret@//thinkde:1521/ORCLCDB"
DBTYPE | oracle

### Query generator for QUALIFY

Prepare oracle.tpl file
```
define __LIMITA = "select * from (";
define __LIMITB = "";
define __LIMITC = " ) where rownum <= %d";
define _BEGIN = "-- start query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
define _END = "-- end query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
```
Generate queries
> ./dsqgen -VERBOSE Y -DIRECTORY ../query_templates -INPUT ../query_templates/templates.lst -OUTPUT_DIR ../work/oraclequeries -DIALECT oracle -QUALIFY Y