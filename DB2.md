### DB2 server installation

https://www.ibm.com/analytics/us/en/db2/trials/

It is also quite easy to install private Docker version od DB2.

https://github.com/stanislawbartkowski/javahotel/tree/dockerdb2

### DB2 client software installation

http://www-01.ibm.com/support/docview.wss?uid=swg21385217

### Create a database and user

Prepare a separate database and user authorized to run a test.

Catalog remote node and database. Example assuming, host:thinkde, port:50000, user:db2inst1, password:db2inst1

>db2 catalog tcpip node thinkde remote thinkde server 50000

>db2 catalog database perfdb at node thinkde

On node where DB2 is installed create a user perf. The user should have LOAD authority on database.
> db2 "GRANT LOAD ON DATABASE TO USER  PERF"

The standard db2inst1 user can be used as well. 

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

https://github.com/stanislawbartkowski/mytpcds/blob/master/env/db2.rc

Parameter | Description | Default value
| ------------- |:-------------:| -----:|
TMPQ | Temporary directory to keep queries before running | /tmp/mytpcds/db2queries
LOGDIR | Directory for log file | /tmp/mytpcds/db2log
TCPROOT | Root directory for unpacked TPC-DS package | /home/sbartkowski/work/v2.10.0rc2
DBNAME | Cataloged database name | perfdb
DBUSER | Database user name | perf
DBPASSWORD | Database user password | secret
CLIENT | Qualifier for LOAD command. If set to client then data is loaded from the client host, not server | client
DBTYPE | db2 |

### Query generator for QUALIFY

Prepare db2.tpl file
```
define __LIMITA = "";
define __LIMITB = "";
define __LIMITC = " fetch first %d rows only";
define _BEGIN = "-- start query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
define _END = "-- end query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
```

Generate query
> ./dsqgen -VERBOSE Y -DIRECTORY ../query_templates -INPUT ../query_templates/templates.lst -OUTPUT_DIR ../work/db2queries -DIALECT db2 -QUALIFY Y
