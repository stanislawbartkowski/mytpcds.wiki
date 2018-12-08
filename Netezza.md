# Netezza

## Netezza server installation

The test was conducted against Netezza Emulator, not real Netezza appliance. The Netezza Emulator and client software can be found http://www-01.ibm.com/support/docview.wss?uid=swg21674147.

Keep in mind that Netezza is sunset now. The current IBM offering for datawarehousing and analytics is IIAS. More information: http://www-01.ibm.com/support/docview.wss?uid=swg21674147. 

## Server
http://dwgeek.com/install-vmware-player-netezza-emulator.html/

## Client setup

### Netezza client software

Install the Netezza client, after a standard installation, the directory structure should be like:
```
ll /usr/local/nz

drwxr-xr-x. 2 10507 12009 4096 2014-09-20  bin
drwxr-xr-x. 2 10507 12009 4096 2014-09-20  bin64
drwxr-xr-x. 2 10507 12009 4096 12-05 14:05 lib
drwxr-xr-x. 2 10507 12009 4096 12-05 14:05 lib64
drwxr-xr-x. 3 root  root  4096 12-05 14:05 licenses
drwxr-xr-x. 4 10507 12009 4096 2014-09-20  sys
drwxr-xr-x. 2 10507 12009 4096 2014-09-20  tmp
```
For data loading and test running, nzsql and nzload commands are used. The simplest way to have them accesible is to a   make soft links in /usr/local/bin directory.
```
lrwxrwxrwx.   1 root root       24 12-05 16:09 nzload -> /usr/local/nz/bin/nzload
lrwxrwxrwx.   1 root root       23 12-05 14:44 nzsql -> /usr/local/nz/bin/nzsql
```
### Prepare performance database

As Netezza admin create a separate database and user to run TPC test. The database is **perfdb** and U/P **perf/secret**
```sql
create database perfdb;
create user perf with password 'secret';
grant all admin in perfdb.all to perf;
grant all  on perfdb to perf;
```
### Test connection
Make sure that the connection is working. Here the host name where Netezza emulator is installed is **netezza**. Make suer that user **perf** has full rights upon **perfdb** database.
```bash
nzsql -h netezza -U perf -pw secret perfdb

Welcome to nzsql, the IBM Netezza SQL interactive terminal.

Type:  \h for help with SQL commands
       \? for help on internal slash commands
       \g or terminate with semicolon to execute query
       \q to quit

PERFDB.ADMIN(PERF)=> create table x (x int);
CREATE TABLE
PERFDB.ADMIN(PERF)=> insert into x values(1);
INSERT 0 1
PERFDB.ADMIN(PERF)=> select * from x;
 X 
---
 1
(1 row)

PERFDB.ADMIN(PERF)=> drop table x;
DROP TABLE
```
## Test configuration.
https://github.com/stanislawbartkowski/mytpcds/blob/master/env/netezza.rc

Parameter | Description | Default value
| ------------- |:-------------:| -----:|
TMPQ | Temporary directory to keep queries before running | /tmp/mytpcds/netezzaqueries
LOGDIR | Directory for log file | /tmp/mytpcds/netezzalog
TCPROOT | Root directory for unpacked TPC-DS package | /home/sbartkowski/work/v2.10.0rc2
DBNAME | Netezza database name | perfdb
DBUSER | Netezza database user | perf
DBPASSWORD | Netezza user password | secret
DBHOST | Netezza Emulator host name | netezza
DBTYPE | netezza |

## Query generator for QUALIFY

Prepare netazza.tpl file
```
define __LIMITA = "";
define __LIMITB = "";
define __LIMITC = " limit %d";
define _BEGIN = "-- start query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
define _END = "-- end query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
```
Command:
```bash
./dsqgen -VERBOSE Y -DIRECTORY ../query_templates -INPUT ../query_templates/templates.lst -OUTPUT_DIR ../work/netezzaqueries -DIALECT netezza -QUALIFY Y
```

## QUALIFY

Only 3 queries failed to execute. Query coverage is 95%.

Failed queries:

| Query number | Template | Error message |
| ------------- |:-------------:| -----:|
| query09 | query10.tpl  | ERROR:  column "lochierarchy" does not exist LINIA 25:   ,case when lochierarchy = 0 then i_category end
| query34 | query35.tpl  | ERROR:  column "lochierarchy" does not exist LINIA 25:   ,case when lochierarchy = 0 then i_category end
| query72 | query73.tpl | ERROR:  column "lochierarchy" does not exist LINIA 33:   ,case wen lochierarchy = 0 then s_state end

Test results

| Query number | Template | Result | Result match | Number of lines in result |
| ------------- |:-------------:| -----:| -----:| -----:|
query00 | query1.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query01 | query2.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query02 | query3.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query03 | query4.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query04 | query5.tpl | PASSED | IFFER | NUMBER OF LINES MATCHES
query05 | query6.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query06 | query7.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query07 | query8.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query08 | query9.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query09 | query10.tpl | FAILED
query10 | query11.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query11 | query12.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query12 | query13.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query13 | query14.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query14 | query15.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query15 | query16.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query16 | query17.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query17 | query18.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query18 | query19.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query19 | query20.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query20 | query21.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query21 | query22.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query22 | query23.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query23 | query24.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query24 | query25.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query25 | query26.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query26 | query27.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query27 | query28.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query28 | query29.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query29 | query30.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query30 | query31.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query31 | query32.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query32 | query33.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query33 | query34.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query34 | query35.tpl | FAILED
query35 | query36.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query36 | query37.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query37 | query38.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query38 | query39.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query39 | query40.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query40 | query41.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query41 | query42.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query42 | query43.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query43 | query44.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query44 | query45.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query45 | query46.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query46 | query47.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query47 | query48.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query48 | query49.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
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
query60 | query61.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query61 | query62.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query62 | query63.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query63 | query64.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query64 | query65.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query65 | query66.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query66 | query67.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query67 | query68.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query68 | query69.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query69 | query70.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query70 | query71.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query71 | query72.tpl | TIMEOUT | 300
query72 | query73.tpl | FAILED
query73 | query74.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query74 | query75.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query75 | query76.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query76 | query77.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query77 | query78.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query78 | query79.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query79 | query80.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query80 | query81.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query81 | query82.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query82 | query83.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query83 | query84.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query84 | query85.tpl | TIMEOUT | 300
query85 | query86.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query86 | query87.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query87 | query88.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query88 | query89.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query89 | query90.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query90 | query91.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query91 | query92.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query92 | query93.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query93 | query94.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query94 | query95.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query95 | query96.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query96 | query97.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query97 | query98.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query98 | query99.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
