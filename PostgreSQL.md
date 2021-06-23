### PostreSQL server installation

Make sure that the latest, 11.X version is installed.

Docker installation
> docker run --shm-size=1g --name postgres -e POSTGRES_PASSWORD=secret -p 5432:5432 -d postgres

### PostreSQL client installation

Standard PostgreSQL client

Check remote connection (server host name is thinkde)
> psql -h thinkde -U postgres

### Prepare performance database and user

> CREATE USER perf WITH PASSWORD 'secret';<br>
> CREATE DATABASE perfdb WITH OWNER=perf;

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
DBURL | JDBC Url | jdbc:postgresql://$DBHOST:$DBPORT/$DBNAME
JAVADRIVER | Postgresql JDBC jar file | /usr/share/java/postgresql-jdbc.jar

### Query generator for QUALIFY

Prepare *psql.tpl* file in *query_template* directory.
```
define __LIMITA = "";
define __LIMITB = "";
define __LIMITC = " limit %d";
define _BEGIN = "-- start query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
define _END = "-- end query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
```
Generate qualified queries.<br>

https://github.com/stanislawbartkowski/mytpcds#qualify-queries

Uncomment in run.sh.<br>
```
./tpc.sh queryqualification
```
Run.<br>

> ./run.sh
```
...................
/home/sb/v2.13.0rc1//query_templates/query98.tpl replace YEAR => 1999
/home/sb/v2.13.0rc1//query_templates/query98.tpl replace SDATE => 1999-02-22
/home/sb/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.1 => Sports
/home/sb/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.2 => Books
/home/sb/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.3 => Home
/tmp/tmp.JXknpzZf1y
/home/sb/v2.13.0rc1//query_templates/query99.tpl replace DMS => 1200
/tmp/tmp.JXknpzZf1y
qgen2 Query Generator (Version 2.13.0)
Copyright Transaction Processing Performance Council (TPC) 2001 - 2020
Parsed 99 templates
/tmp/tmp.JXknpzZf1y
PASSED

```


### QUALIFY Test

Number of failed queries: 3. Test coverage: 97% (96/99)

Failed queries

| Query number | Template | Result | Problem |
| ------------- | ------------- | ------------- | ----- | 
|  query35 | query36.tpl | FAILED | ERROR:  column "lochierarchy" does not exist LINIA 25:   ,case when lochierarchy = 0 then i_category end
| query69 | query70.tpl | FAILED | ERROR:  column "lochierarchy" does not exist LINIA 33:   ,case wen lochierarchy = 0 then s_state end
| query85 | query86.tpl | FAILED | ERROR:  column "lochierarchy" does not exist LINIA 21:    case when lochierarchy = 0 then i_category end,

### Qualify Test Result

| Query number | Template | Result | Result match | Number of lines in result |
| ------------- | ------------- | ----- | ----- | -----|
query00 | query1.tpl | PASSED  | DIFFER | NUMBER OF LINES DIFFERS
query01 | query2.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query02 | query3.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query03 | query4.tpl | TIMEOUT
query04 | query5.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query05 | query6.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query06 | query7.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query07 | query8.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query08 | query9.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query09 | query10.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query10 | query11.tpl | TIMEOUT 
query11 | query12.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query12 | query13.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query13 | query14.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query14 | query15.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query15 | query16.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query16 | query17.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query17 | query18.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query18 | query19.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query19 | query20.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query20 | query21.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query21 | query22.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query22 | query23.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query23 | query24.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query24 | query25.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query25 | query26.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query26 | query27.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query27 | query28.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query28 | query29.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query29 | query30.tpl | PASSED  | DIFFER | NUMBER OF LINES DIFFERS
query30 | query31.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query31 | query32.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query32 | query33.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query33 | query34.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query34 | query35.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query35 | query36.tpl | FAILED
query36 | query37.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query37 | query38.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query38 | query39.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query39 | query40.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query40 | query41.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query41 | query42.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query42 | query43.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query43 | query44.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query44 | query45.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query45 | query46.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query46 | query47.tpl | TIMEOUT
query47 | query48.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query48 | query49.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query49 | query50.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query50 | query51.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query51 | query52.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query52 | query53.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query53 | query54.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query54 | query55.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query55 | query56.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query56 | query57.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query57 | query58.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query58 | query59.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query59 | query60.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query60 | query61.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query61 | query62.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query62 | query63.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query63 | query64.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query64 | query65.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query65 | query66.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query66 | query67.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query67 | query68.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query68 | query69.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query69 | query70.tpl | FAILED
query70 | query71.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query71 | query72.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query72 | query73.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query73 | query74.tpl | TIMEOUT
query74 | query75.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query75 | query76.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query76 | query77.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query77 | query78.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query78 | query79.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query79 | query80.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query80 | query81.tpl | PASSED  | DIFFER | NUMBER OF LINES DIFFERS
query81 | query82.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query82 | query83.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query83 | query84.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query84 | query85.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query85 | query86.tpl | FAILED
query86 | query87.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query87 | query88.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query88 | query89.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query89 | query90.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query90 | query91.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query91 | query92.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query92 | query93.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query93 | query94.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query94 | query95.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query95 | query96.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query96 | query97.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query97 | query98.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query98 | query99.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES

