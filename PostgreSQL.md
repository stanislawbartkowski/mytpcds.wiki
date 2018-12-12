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

query00 | query1.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query01 | query2.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query02 | query3.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query03 | query4.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query04 | query5.tpl | FAILED
query05 | query6.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query06 | query7.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query07 | query8.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query08 | query9.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query09 | query10.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query10 | query11.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query11 | query12.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query12 | query13.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query13 | query14.tpl | FAILED
query14 | query15.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query15 | query16.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query16 | query17.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query17 | query18.tpl | FAILED
query18 | query19.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query19 | query20.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query20 | query21.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query21 | query22.tpl | FAILED
query22 | query23.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query23 | query24.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query24 | query25.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query25 | query26.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query26 | query27.tpl | FAILED
query27 | query28.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query28 | query29.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query29 | query30.tpl | PASSED |DIFFER | NUMBER OF LINES DIFFERS
query30 | query31.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query31 | query32.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query32 | query33.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query33 | query34.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query34 | query35.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query35 | query36.tpl | FAILED
query36 | query37.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query37 | query38.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query38 | query39.tpl | PASSED |DIFFER | NUMBER OF LINES DIFFERS
query39 | query40.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query40 | query41.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query41 | query42.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query42 | query43.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query43 | query44.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query44 | query45.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query45 | query46.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query46 | query47.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query47 | query48.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query48 | query49.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query49 | query50.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query50 | query51.tpl | FAILED
query51 | query52.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query52 | query53.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query53 | query54.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query54 | query55.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query55 | query56.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query56 | query57.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query57 | query58.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query58 | query59.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query59 | query60.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query60 | query61.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query61 | query62.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query62 | query63.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query63 | query64.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query64 | query65.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query65 | query66.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query66 | query67.tpl | FAILED
query67 | query68.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query68 | query69.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query69 | query70.tpl | FAILED
query70 | query71.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query71 | query72.tpl | TIMEOUT 
query72 | query73.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query73 | query74.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query74 | query75.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query75 | query76.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query76 | query77.tpl | FAILED
query77 | query78.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query78 | query79.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query79 | query80.tpl | FAILED
query80 | query81.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query81 | query82.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query82 | query83.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query83 | query84.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query84 | query85.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query85 | query86.tpl | FAILED
query86 | query87.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query87 | query88.tpl | PASSED || MATCH | NUMBER OF LINES MATCHES
query88 | query89.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query89 | query90.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query90 | query91.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query91 | query92.tpl | PASSED |DIFFER | NUMBER OF LINES DIFFERS
query92 | query93.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query93 | query94.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query94 | query95.tpl | TIMEOUT 
query95 | query96.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query96 | query97.tpl | FAILED
query97 | query98.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query98 | query99.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
