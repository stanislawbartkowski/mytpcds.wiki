### Oracle server installation

Oracle is also available as Docker image.<br>

Download Oracle zip image. For Oracle 18.3 **LINUX.X64_180000_db_home.zip** file.

https://www.oracle.com/technetwork/database/enterprise-edition/downloads/index.html

Read the description :
https://github.com/oracle/docker-images/tree/master/OracleDatabase/SingleInstance

Next step is to clone the repository.

>  git clone https://github.com/oracle/docker-images.git<br>

> cd docker-images/OracleDatabase/SingleInstance/dockerfiles

Copy **LINUX.X64_180000_db_home.zip** to **18.3.0** or **19.3.0** directory.

Run the build command, assuming 18.3.0 version

> ./buildDockerImage.sh -e -v 18.3.0

Start the container and wait until the database is ready.

> docker run --name oracle -e ORACLE_PWD=oracle  -p 1521:1521 -p 5500:5500 oracle/database:18.3.0-ee<br>
> docker run --name oracle -e ORACLE_PWD=oracle  -p 1521:1521 -p 5500:5500 oracle/database:19.3.0-ee<br>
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

Make *sqlldr* tool available in *PATH*.<br>
> cd /usr/local/bin<br>
> ln -s /usr/lib/oracle/19.3/client64/bin/sqlldr<br>


Make sure that connection is working, assuming  *thinkde* hostname and password **oracle**

>sqlplus sys/oracle@//thinkde:1521/ORCLPDB1<br>

>sqlplus system/oracle@//thinkde:1521/ORCLPDB1<br>

### Prepare performance database/schema

>create user perf identified by secret;

> GRANT ALL PRIVILEGES TO perf;

Check that user **perf** can connect and execute queries.

>sqlplus perf/secret@//thinkde:1521/ORCLPDB1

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
DBNAME |  | ORCLPDB1
DBUSER | | perf
DBPASSWORD | | secret
DBHOST | | tedious-inf
URL | Connection string for sqlplus | "$DBUSER/$DBPASSWORD@//$DBHOST:1521/$DBNAME"
JAVADRIVER | | /usr/lib/oracle/19.3/client64/lib/ojdbc8.jar
DBURL | JDBC URL string | "jdbc:oracle:thin:@$DBHOST:1521/$DBNAME"
DBTYPE | | oracle 

### Query generator for QUALIFY

Prepare oracle.tpl file
```
define __LIMITA = "select * from (";
define __LIMITB = "";
define __LIMITC = " ) where rownum <= %d";
define _BEGIN = "-- start query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
define _END = "-- end query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
```

Generate qualification queries: https://github.com/stanislawbartkowski/mytpcds#qualify-queries

In *run.sh*, uncomment *queryqualification* line.
```
#./tpc.sh querystreams 
pc.sh queryqualification
#./tpc.sh test
```

> ./run.sh<br>
```
...
/mnt/repo/tpc/v2.13.0rc1//query_templates/query97.tpl replace DMS => 1200
/tmp/tmp.TbvB1Y6JIv
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace YEAR => 1999
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace SDATE => 1999-02-22
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.1 => Sports
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.2 => Books
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.3 => Home
/tmp/tmp.TbvB1Y6JIv
/mnt/repo/tpc/v2.13.0rc1//query_templates/query99.tpl replace DMS => 1200
/tmp/tmp.TbvB1Y6JIv
qgen2 Query Generator (Version 2.13.0)
Copyright Transaction Processing Performance Council (TPC) 2001 - 2020
Parsed 99 templates
/tmp/tmp.TbvB1Y6JIv
PASSED

```

### QUALIFY

All 99 queries are executable. So the test coverage is 100%.

| Query number | Template | Result | Result match | Number of lines in result |
| ------------- |:-------------:| -----:| -----:| -----:|
query00 | query1.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query01 | query2.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query02 | query3.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query03 | query4.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query04 | query5.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query05 | query6.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query06 | query7.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query07 | query8.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query08 | query9.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query09 | query10.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query10 | query11.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query11 | query12.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query12 | query13.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query13 | query14.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query14 | query15.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query15 | query16.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query16 | query17.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query17 | query18.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query18 | query19.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query19 | query20.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query20 | query21.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query21 | query22.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query22 | query23.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query23 | query24.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query24 | query25.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query25 | query26.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query26 | query27.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query27 | query28.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query28 | query29.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query29 | query30.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query30 | query31.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query31 | query32.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query32 | query33.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query33 | query34.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query34 | query35.tpl | TIMEOUT | 300
query35 | query36.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query36 | query37.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query37 | query38.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query38 | query39.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query39 | query40.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query40 | query41.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query41 | query42.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query42 | query43.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query43 | query44.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query44 | query45.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query45 | query46.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query46 | query47.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query47 | query48.tpl | PASSED  | DIFFER | NUMBER OF LINES DIFFERS
query48 | query49.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query49 | query50.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query50 | query51.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query51 | query52.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query52 | query53.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query53 | query54.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query54 | query55.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query55 | query56.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query56 | query57.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query57 | query58.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query58 | query59.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query59 | query60.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query60 | query61.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query61 | query62.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query62 | query63.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query63 | query64.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query64 | query65.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query65 | query66.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query66 | query67.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query67 | query68.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query68 | query69.tpl | TIMEOUT | 300
query69 | query70.tpl | PASSED |  DIFFER | NUMBER OF LINES MATCHES
query70 | query71.tpl | PASSED |  DIFFER | NUMBER OF LINES MATCHES
query71 | query72.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query72 | query73.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query73 | query74.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query74 | query75.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query75 | query76.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query76 | query77.tpl | PASSED |  DIFFER | NUMBER OF LINES MATCHES
query77 | query78.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query78 | query79.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query79 | query80.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query80 | query81.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query81 | query82.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query82 | query83.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query83 | query84.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query84 | query85.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query85 | query86.tpl | PASSED |  DIFFER | NUMBER OF LINES MATCHES
query86 | query87.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query87 | query88.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query88 | query89.tpl | PASSED |  DIFFER | NUMBER OF LINES MATCHES
query89 | query90.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query90 | query91.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query91 | query92.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query92 | query93.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query93 | query94.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query94 | query95.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query95 | query96.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query96 | query97.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query97 | query98.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
query98 | query99.tpl | PASSED |  MATCH | NUMBER OF LINES MATCHES
