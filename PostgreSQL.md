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
LOADBUFFER | Staging directory for data loading | /tmp/load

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

| QUALIFY | RESULT
| ---- | ----- |
| SQL coverage | 81 queries
| Qualify test | MATCHES 73<br>DIFFER 8<br>FAILED 18

