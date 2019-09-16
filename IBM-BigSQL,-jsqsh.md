### Server configuration

This implementation is based on **jsqsh** lightweight utility, not standard fat **db2** client. Does not require an additional dependency on DB2 client software.<br>
The test was executed with IBM BigSQL 6.0 and HDP 3.1

### Client installation

After IBM BigSQL installation, the **jsqsh** command-line tool is available on IBM BigSQL Worker and Head nodes. If it is not, can be installed using IBM BigSQL repositories.
<br>
> yum install IBM-jsqsh_6_0_0_0.noarch<br>
### jsqsh setting

**jsqsh** should be configured to get access to BigSQL.
<br>
> jsqsh --setup<br>
<br>

```
JSQSH CONNECTION WIZARD - (edits $HOME/.jsqsh/connections.xml)

The following configuration properties are supported by this driver.

    Connection name : bigsql
             Driver : IBM Data Server (DB2, Informix, Big SQL)
           JDBC URL : jdbc:db2://${server}:${port}/${db}

Connection URL Variables
------------------------
1                db : BIGSQL
2              port : 32051
3            server : aa1.fyre.ibm.com
4              user : perf
5          password : *************
6       Autoconnect : false

JDBC Driver Properties
------------------------
7             style : isql

Enter a number to change a given configuration property, or
(T)est, (D)elete, (B)ack, (Q)uit, Add (P)roperty, or (S)ave: 
```
Enter valid configuration data and test the connection.<br>
Verify that connection is properly set and IBM BigSQL can be accessed without prompting for the password.

> jsqsh bigsql<br>

```bash
jsqsh bigsql
Welcome to JSqsh 6.0.0.3
Type "\help" for help topics. Using JLine.
[aa1.fyre.ibm.com] [perf]  1> \tables
+-------------+------------+------------+
| TABLE_SCHEM | TABLE_NAME | TABLE_TYPE |
+-------------+------------+------------+
+-------------+------------+------------+
[perf]  1> 
```
### Configure *mytpcds* environment
Copy env.templates/jsqsh.rc to env/jsqsh.rc and configure it<br>.

| Parameter | Description | Examples
| --- | --- | -- | 
DBNAME | Connection parameter for jsqsh | bigsql
SCHEMA | Schema corresponding to Hive database | perfbs (schema should be different then perfdb and perfte to avoid mixing with mytpcds test for Hive
DTYPE | Identifier | jsqsh
HDFSPATH | HDFS temporary directory used for data loading | /tmp/data
STOREDAS | Data format | stored as parquet<br>stored as orc

### Prepare 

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

### BigSQL/DB2 tunning

Depends on the size of the cluster. In the test environment: 5 data nodes, 16 GB RAM, BigSQL often failed because of the lack of memory.
```
/tmp/mytpcds/bigsqlqueries0/query87 started ...
** CLI error in fetching next query result row:
(-954): [IBM][CLI Driver][DB2/LINUXX8664] SQL0954C  Not enough storage is available in the application heap to process the statement.  SQLSTATE=57011

** CLI error in fetching next query result row:
```
The solution was to make BigSQL free to use all available memory. After the test, the setting should be brought back to default otherwise BigSQL will cannibalize all cluster resources.
> db2 UPDATE dbm CONFIGURATION USING INSTANCE_MEMORY AUTOMATIC<br>
> db2 update db cfg for BIGSQL using APPLHEAPSZ automatic<br>
 
### Query generator for QUALIFY

https://github.com/stanislawbartkowski/mytpcds/wiki/DB2#query-generator-for-qualify

### QUALIFY test

In DB2 all queries are executable. Test coverage is 100%

| Query number | Template | Result | Result match | Number of lines in result |
| ------------- | ------------- | ----- | ----- | ----- |
query00 | query1.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query01 | query2.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query02 | query3.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query03 | query4.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query04 | query5.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query05 | query6.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query06 | query7.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query07 | query8.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query08 | query9.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query09 | query10.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query10 | query11.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query11 | query12.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query12 | query13.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query13 | query14.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query14 | query15.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query15 | query16.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query16 | query17.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query17 | query18.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query18 | query19.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query19 | query20.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query20 | query21.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query21 | query22.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query22 | query23.tpl | PASSED  | DIFFER | NUMBER OF LINES DIFFERS
query23 | query24.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query24 | query25.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query25 | query26.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query26 | query27.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query27 | query28.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query28 | query29.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query29 | query30.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query30 | query31.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query31 | query32.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query32 | query33.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query33 | query34.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query34 | query35.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query35 | query36.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query36 | query37.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query37 | query38.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query38 | query39.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query39 | query40.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query40 | query41.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query41 | query42.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query42 | query43.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query43 | query44.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query44 | query45.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query45 | query46.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query46 | query47.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query47 | query48.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query48 | query49.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query49 | query50.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query50 | query51.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query51 | query52.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query52 | query53.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query53 | query54.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query54 | query55.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query55 | query56.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query56 | query57.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query57 | query58.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query58 | query59.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query59 | query60.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query60 | query61.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query61 | query62.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query62 | query63.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query63 | query64.tpl | PASSED  | MATCH | NUMBER OF LINES MATCHES
query64 | query65.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query65 | query66.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query66 | query67.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query67 | query68.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query68 | query69.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query69 | query70.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query70 | query71.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query71 | query72.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query72 | query73.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query73 | query74.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query74 | query75.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query75 | query76.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query76 | query77.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query77 | query78.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query78 | query79.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query79 | query80.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query80 | query81.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query81 | query82.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query82 | query83.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query83 | query84.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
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
query94 | query95.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query95 | query96.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query96 | query97.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query97 | query98.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query98 | query99.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
