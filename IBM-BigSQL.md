### Server configuration

IBM BigSQL is the powerful SQL engine for Hadoop. The test was conducted on HDP 2.6.5 and IBM BigSQL 5.0.3

### Client installation

The test can be executed on IBM BigSQL Head node using command line utilities. Also, the test can be run remotely using DB2 client software.

http://www-01.ibm.com/support/docview.wss?uid=swg21385217

## Remote access configuration

This step is not required for local connection.

Assuming IBM BigSQL Head node on myhdp1 host and listening on port 32501.

> db2 catalog tcpip node bigsqlnode remote myhdp1 server 32051

> db2 catalog database bigsql at node bigsqlnode

Make sure the connection is working.

> db2 connect to bigsql user sb

### Test database and user

The test data should be loaded using Hive. 

https://github.com/stanislawbartkowski/mytpcds/wiki/Hive

After data is loaded, the data should be synchronized and tables are visible in IBM BigSQL in the **perfdb** schema.

Make sure that tables are synchronized.

```
db2 connect to bigsql user sb

db2 list tables for schema perfdb

Table/View                      Schema          Type  Creation time             
------------------------------- --------------- ----- --------------------------
CALL_CENTER                     PERFDB          T     2018-11-02-16.07.23.162885
CATALOG_PAGE                    PERFDB          T     2018-11-02-16.07.19.142327
CATALOG_RETURNS                 PERFDB          T     2018-11-02-16.07.14.738030
CATALOG_SALES                   PERFDB          T     2018-11-02-16.07.10.709159
CUSTOMER                        PERFDB          T     2018-11-02-16.07.07.343530
CUSTOMER_ADDRESS                PERFDB          T     2018-11-02-16.07.03.924747
CUSTOMER_DEMOGRAPHICS           PERFDB          T     2018-11-02-16.07.00.515195
DATE_DIM                        PERFDB          T     2018-11-02-16.06.56.836073
DBGEN_VERSION                   PERFDB          T     2018-11-02-16.06.53.670523
HOUSEHOLD_DEMOGRAPHICS          PERFDB          T     2018-11-02-16.06.50.496432
INCOME_BAND                     PERFDB          T     2018-11-02-16.06.47.571948
INVENTORY                       PERFDB          T     2018-11-02-16.06.44.313798
ITEM                            PERFDB          T     2018-11-02-16.06.40.760666
PROMOTION                       PERFDB          T     2018-11-02-16.06.37.274794
REASON                          PERFDB          T     2018-11-02-16.06.34.134765
SHIP_MODE                       PERFDB          T     2018-11-02-16.06.31.134129
STORE                           PERFDB          T     2018-11-02-16.06.27.672240
STORE_RETURNS                   PERFDB          T     2018-11-02-16.06.23.938623
STORE_SALES                     PERFDB          T     2018-11-02-16.06.19.750016
TIME_DIM                        PERFDB          T     2018-11-02-16.06.16.392119
WAREHOUSE                       PERFDB          T     2018-11-02-16.06.12.658404
WEB_PAGE                        PERFDB          T     2018-11-02-16.06.09.351876
WEB_RETURNS                     PERFDB          T     2018-11-02-16.06.05.829679
WEB_SALES                       PERFDB          T     2018-11-02-16.06.01.356458
WEB_SITE                        PERFDB          T     2018-11-02-16.05.57.620668

  25 record(s) selected.

```

https://github.com/stanislawbartkowski/mytpcds/blob/master/env/bigsql.rc

Parameter | Description | Default value
| ------------- | ------------- | ----- |
DBNAME | Cataloged database name | BIGSQL
DBUSER | Database username | sb (Empty for local connection)
DBPASSWORD | Database user password | secret123? (Empty for local connection)
SCHEMA | Schema corresponding to Hive database | perfdb
DBTYPE | db2 |

### Query generator for QUALIFY

Use the db2.tpl 
https://github.com/stanislawbartkowski/mytpcds/wiki/DB2#query-generator-for-qualify

Generate query
> ./dsqgen -VERBOSE Y -DIRECTORY ../query_templates -INPUT ../query_templates/templates.lst -OUTPUT_DIR ../work/bigsqlqueries -DIALECT db2 -QUALIFY Y
