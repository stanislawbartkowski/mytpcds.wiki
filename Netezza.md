# Netezza

##Netezza server installation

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
DBHOST | Netezza emulator host name | netezza
DBTYPE | netezza |

## 

