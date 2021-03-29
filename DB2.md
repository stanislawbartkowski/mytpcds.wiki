### DB2 server installation

https://www.ibm.com/analytics/us/en/db2/trials/

It is also quite easy to install private Docker version od DB2.

https://github.com/stanislawbartkowski/docker-db2<br>
or <br>
https://github.com/stanislawbartkowski/javahotel/tree/dockerdb2

Look also, it is IBM officially supported DB2 docker method.

https://www.ibm.com/cloud/blog/announcements/ibm-db2-developer-community-edition

### DB2 client software installation

http://www-01.ibm.com/support/docview.wss?uid=swg21385217

### Create a database and user

Prepare a separate database and user authorized to run a test.

>db2 create database perfdb

Catalog remote node and database. Example assuming *host:thinkde*, *port:50000*, and *database:perfdb*.

>db2 catalog tcpip node thinkde remote thinkde server 50000

>db2 catalog database perfdb at node thinkde

On the node where DB2 is installed create a user perf. The user should have LOAD authority on the database.
> db2 "GRANT LOAD ON DATABASE TO USER  PERF"

The standard db2inst1 user can be used as well, in this case not necessary to grant any additional privileges.

Verify connection

```bash
db2 connect to perfdb user perf
Enter current password for perf: 

   Database Connection Information

 Database server        = DB2/LINUXX8664 11.1.0
 SQL authorization ID   = PERF
 Local database alias   = PERFDB

db2 "create table x (x int)"
DB20000I  The SQL command completed successfully.
db2 "drop table x"
DB20000I  The SQL command completed successfully.
```

### Test configuration

https://github.com/stanislawbartkowski/mytpcds/blob/master/env.templates/db2.rc<br>

Parameter | Description | Default value
| ------------- | ------------- | ----- |
DBNAME | Cataloged database name | perfdb
DBUSER | Database username | perf
DBPASSWORD | Database user password | secret
CLIENT | Qualifier for LOAD command. If set as **client** then data is loaded from the client host, not server | client
DBTYPE | db2 |
DBURL | JDBC URL string | "jdbc:db2://thinkde:50000/$DBNAME" or "jdbc:db2://thinkde:50000/$DBNAME:currentSchema=$SCHEMA;" Important: it is case-sensitive, use *currentSchema*.
JAVADRIVER | JDBC driver jar file path | /home/db2inst1/sqllib/java/db2jcc4.jar

SCHEMA | Optional, if defined then data is loaded into schema | PERFDB
<br>

### DB2 transaction log issue during data loading
```
SQL0964C  The transaction log for the database is full.  SQLSTATE=57011
```
Increase the size of LOG files<br>
> db2 update db cfg for perfdb using LOGPRIMARY 40<br>
> db2 update db cfg for perfdb using LOGSECOND 40<br>
<br>

### Query generator for QUALIFY

Prepare db2.tpl file
```
define __LIMITA = "";
define __LIMITB = "";
define __LIMITC = " fetch first %d rows only";
define _BEGIN = "-- start query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
define _END = "-- end query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
```

Generate qualification queries, https://github.com/stanislawbartkowski/mytpcds#qualify-queries<br>
* Uncomment *./tpc.sh queryqualification* line
* ./run.sh
```
home/sb/v2.13.0rc1//query_templates/query97.tpl replace DMS => 1200
/tmp/tmp.6FtMpVCq8r
/home/sb/v2.13.0rc1//query_templates/query98.tpl replace YEAR => 1999
/home/sb/v2.13.0rc1//query_templates/query98.tpl replace SDATE => 1999-02-22
/home/sb/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.1 => Sports
/home/sb/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.2 => Books
/home/sb/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.3 => Home
/tmp/tmp.6FtMpVCq8r
/home/sb/v2.13.0rc1//query_templates/query99.tpl replace DMS => 1200
/tmp/tmp.6FtMpVCq8r
qgen2 Query Generator (Version 2.13.0)
Copyright Transaction Processing Performance Council (TPC) 2001 - 2020
Parsed 99 templates
/tmp/tmp.6FtMpVCq8r
PASSED

```

### Queries for Throughput test

> ./dsqgen -VERBOSE Y -DIRECTORY ../query_templates -INPUT ../query_templates/templates.lst -OUTPUT_DIR ../work/db2queries -DIALECT db2 -STREAMS 4 -sc 100<br>

### QUALIFY

In DB2 all queries are executable. Test coverage is 100%

| Query number | Template | Result | Result match | Number of lines in result |
| ------------- | ------------- | ----- | ----- | ----- |
query00 | query1.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query01 | query2.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query02 | query3.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query03 | query4.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query04 | query5.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query05 | query6.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query06 | query7.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query07 | query8.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query08 | query9.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query09 | query10.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query10 | query11.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query11 | query12.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query12 | query13.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query13 | query14.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query14 | query15.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query15 | query16.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query16 | query17.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query17 | query18.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query18 | query19.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query19 | query20.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query20 | query21.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query21 | query22.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query22 | query23.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query23 | query24.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query24 | query25.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query25 | query26.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query26 | query27.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query27 | query28.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query28 | query29.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query29 | query30.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query30 | query31.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query31 | query32.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query32 | query33.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query33 | query34.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query34 | query35.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query35 | query36.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query36 | query37.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query37 | query38.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query38 | query39.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query39 | query40.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query40 | query41.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query41 | query42.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query42 | query43.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query43 | query44.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query44 | query45.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query45 | query46.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query46 | query47.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query47 | query48.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query48 | query49.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query49 | query50.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query50 | query51.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query51 | query52.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query52 | query53.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query53 | query54.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query54 | query55.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query55 | query56.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query56 | query57.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query57 | query58.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query58 | query59.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query59 | query60.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query60 | query61.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query61 | query62.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query62 | query63.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query63 | query64.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query64 | query65.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query65 | query66.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query66 | query67.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query67 | query68.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query68 | query69.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query69 | query70.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query70 | query71.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query71 | query72.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query72 | query73.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query73 | query74.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query74 | query75.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query75 | query76.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query76 | query77.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query77 | query78.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query78 | query79.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query79 | query80.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query80 | query81.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query81 | query82.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query82 | query83.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query83 | query84.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query84 | query85.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query85 | query86.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query86 | query87.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query87 | query88.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query88 | query89.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query89 | query90.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query90 | query91.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query91 | query92.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query92 | query93.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query93 | query94.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query94 | query95.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query95 | query96.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query96 | query97.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query97 | query98.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES