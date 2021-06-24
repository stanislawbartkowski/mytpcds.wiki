## SQL Server

### Database installation

https://hub.docker.com/_/microsoft-mssql-server<br>

Example to launch docker container<br>
> docker run -e 'ACCEPT_EULA=Y' -e 'SA_PASSWORD=topsecret' -p 1433:1433 -d mcr.microsoft.com/mssql/server:2019-latest

### Client software
https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-setup-tools?view=sql-server-ver15<br>
Make sure that *sqlcmd* and *bcp* utilities are on the *PATH*.<bt>
Test the connection from command line<br>
> sqlcmd -S tcp:thinkde,1433 -U SA

Install JDBC driver<br>
https://docs.microsoft.com/en-us/sql/connect/jdbc/microsoft-jdbc-driver-for-sql-server?view=sql-server-ver15<br>

Unpack Java JDBC driver in */opt* directory making it accessible by the application.

### Prepare TPC/DS database
Connect as *SA* user 
> create database perfdb<br>
> create login perf with password='secret123?'<br>
> use perfdb<br>
> create user perf for login perf<br>
> grant alter to perf<br>
> grant control to perf<br>
<br>

Make sure that user can connect and has full control in *perfdb* database.

> sqlcmd -S tcp:thinkde,1433 -U perf -d perfdb -P secret123?<br>
<br>

```
1> create table x (x int);
2> go
1> insert into x values(1);
2> go

(1 rows affected)
1> select * from x;
2> go
x          
-----------
          1

(1 rows affected)
1> drop table x;
2> go
```
## Test configuration
https://github.com/stanislawbartkowski/mytpcds#tpc-ds-preparation<br>
<br>

## MS SqlServer dialect template

> cd query_templates<br>
> vi mssql.tpl<br>
```
define __LIMITA = "";
define __LIMITB = "top %d";
define __LIMITC = "";
define _BEGIN = "-- start query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
define _END = "-- end query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
```
<br>
Copy access template<br>

> cp env.templates/mssql.rc env<br>

Configure env/mssql.rc<br>

Parameter | Description | Default value
| ------------- | ------------- | ----- |
DBNAME | TCP/DS database name | perfdb
DBUSER | Database username | perf
DBPASSWORD | Database user password | secret123?
DBTYPE | Database identifier | mssql
DBPORT | Database connection port | 5443
DBURL | JDBC URL string | "jdbc:sqlserver://$DBHOST;databaseName=$DBNAME"
JAVADRIVER | JDBC driver file path | /opt/"sqljdbc_8.2\enu"/mssql-jdbc-8.2.2.jre8.jar 
<br>

In *conn.rc* file, uncomment *mssql* line<br>

```
...........
#export ENV=env/netezza
#export ENV=env/derby
#export ENV=env/jsqsh
export ENV=env/mssql

```
### Prepare Validation Queries or Performance Queries

In *run.sh* launching script, uncomment *querystreams* or *queryqualification*
```
#./tpc.sh querystreams 
#./tpc.sh queryqualification
```
### Test connection
In *run.sh*, uncomment *testconnect* and run<br>

> ./run.sh 
```
Connecting to jdbc:sqlserver://thinkde;databaseName=perfdb
Log info
INFO: User: perf, password: XXXX
PASSED
```
In *test* job, the *mytpcds* deploys also several supporting UDFs.<br>

### QUALIFY

| QUALIFY | RESULT
| ---- | ----- |
| SQL coverage | 93 queries
| Qualify test | MATCHES 70<br>DIFFER 23<br>FAILED 6
