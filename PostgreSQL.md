### PostreSQL server installation

Make sure that the latest, 11.X version is installed.

Docker installation
> docker run --name postgres -e POSTGRES_PASSWORD=secret -p 5432:5432 -d postgres 

### PostreSQL client installation

Standard PostgreSQL client

Check remote connection (server host name is thinkde)
> psql -h thinkde -U postgres

### Prepare performance database and user

> CREATE DATABASE perfdb;

> CREATE USER perf WITH PASSWORD 'secret';

Make sure that the user **perf** can connect and create tables.

> psql -h thinkde -U perf perfdb
```sql
create table x (x int);
insert into x values(1);
select * from x;
drop table x;
```
### Test configuration

https://github.com/stanislawbartkowski/mytpcds/blob/master/env/postgresql.rc

Parameter | Description | Default value
| ------------- |:-------------:| -----:|
TMPQ | Temporary directory to keep queries before running | /tmp/mytpcds/postgresqueries
LOGDIR | Directory for log file | /tmp/mytpcds/postgreslog
TCPROOT | Root directory for unpacked TPC-DS package | /home/sbartkowski/work/v2.10.0rc2
DBNAME | Database name| perfdb
DBUSER | Database user | perf
DBPASSWORD | Database user password | secret
DBTYPE | psql
KILLINTERVAL | Time interval to kill threads owning out of time queries | "5 minutes"

### Query generator for QUALIFY

Prepare postgresql.tpl file
```
define __LIMITA = "";
define __LIMITB = "";
define __LIMITC = " limit %d";
define _BEGIN = "-- start query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
define _END = "-- end query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
```
Generate queries
> ./dsqgen -VERBOSE Y -DIRECTORY ../query_templates -INPUT ../query_templates/templates.lst -OUTPUT_DIR ../work/psqlqueries -DIALECT postgresql -QUALIFY Y