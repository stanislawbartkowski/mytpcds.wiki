## Server installation

Hive is the part of Hadoop stack. The test was conducted on HortonWorks 2.6.5 and 3.1.5.

## Client setup

To run the test *beeline* command will be used. Make sure that *beeline* is running and can access Hive.

> beeline -u "jdbc:hive2://myhdp1.fyre.ibm.com:2181,myhdp3.fyre.ibm.com:2181,myhdp2.fyre.ibm.com:2181/;serviceDiscoveryMode=zooKeeper;zooKeeperNamespace=hiveserver2"<br>

> beeline

## Kerberos environment
Make sure that Kerberos ticket is obtained and valid before running the test.

## Authorization
It is not recommended to run the user *hive* admin user. Create an additional user (*perf*) and grant the user the authority to read and write in *perfdb* and *pefrte* databases.

## Create a databases

>create database perfdb;<br>
>create database perfte;

Prepare a temporary space for csv files.	
```bash	
hdfs dfs -mkdir /tmp/data	
hdfs dfs -chmod 777 /tmp/data	
```

## How databases are utilized by the tool

*perfte* is the staging database and the *perfdb* is used to store target tables in Parquet or ORC format. A user running the test should have full authority on both databases.

Steps performed to load data during the test.

* Copy the csv file to HDFS /tmp/data 
* Create external table in *perfte* database. The format is CSV text file.
* Create target table in *perfdb* in Parquet format using Hive command: CREATE TABLE .. AS PARQUET AS SELECT .. 

### Test configuration

> cp sh.templates/* . <br>
> vi conn.rc<br>

Make sure that line enabling *hive* is uncommented. Review the other variables and adjust to your environment.
```
export ENV=env/hive
```

https://github.com/stanislawbartkowski/mytpcds/blob/master/env/hive.rc
> mkdir env<br>
> cp env.templates/hive.rc env<br>
>vi env/hive.rc<br>

Parameter | Description | Default value
| ------------- | ------------- | ----- |
DBNAME | Database to run the test | perfdb
DBUSER | Database user name | sb
DBPASSWORD | Database user password. | User password (if required). If Hive is not configured for password then do not set this variable |
DBTYPE | hive | 
QUEUE1/2/3 | Allows assigning a stream to yarn queue, used only during throughput test | queue1/2/3  (look below)
HIVEURL | URL string, symbol XX-XX should be a placeholder for database name | Important: make sure that XX-XX text is included

### RunQueries client without Kerberos authentication
Parameter | Description | Default value
| ------------- | ------------- | ----- |
| JAVADRIVER | Hive JDBC standalone client | /usr/hdp/current/hive-client/jdbc/hive-jdbc-3.1.0.3.1.0.0-78-standalone.jar
| DBURL | JDBC URL string, instead of XX-XX use direct database name | jdbc:hive2://mdp1.sb.com:2181,mdp2.sb.com:2181,mdp3.sb.com:2181/perfb;serviceDiscoveryMode=zooKeeper;zooKeeperNamespace=hiveserver2
| DBPASSWORD | Password | XXXXXX
### RunQueries client with Kerberos authentication
Hive JDBC connection requires more attention because the Kerberos authentication cannot be included in the URL string. In Java code, Hadoop/Kerberos authentication is required before connection. The additional simple module is provided to accomplish this.
<br>
> cd HadoopAuth<br>
> mvn clean package<br>

Verify:<br>
> ll target
```
archive-tmp
classes
generated-sources
HadoopAuth-1.0-SNAPSHOT.jar
HadoopAuth-1.0-SNAPSHOT-jar-with-dependencies.jar
lib
maven-archiver
maven-status
```
Prepare Jaas file for Kerberos authentication and store it as env/kerberos-hive.jaas file.<br>
> vi env/kerberos-hive.jaas
```
Client {
  com.sun.security.auth.module.Krb5LoginModule required
  useTicketCache=true
  doNotPrompt=true
  useKeyTab=false
  debug=true;
};
```
This Jaas file uses cached Kerberos ticket assuming the user authenticated before. Can also be redefined to use keytab instead.
<br>

Parameter | Description | Default value
| ------------- | ------------- | ----- |
| JAVADRIVER | Hive JDBC standalone client and Hadoop authentication module | /usr/hdp/current/hive-client/jdbc/hive-jdbc-3.1.0.3.1.0.0-78-standalone.jar:HadoopAuth/target/HadoopAuth-1.0-SNAPSHOT-jar-with-dependencies.jar
| DBURL | JDBC URL string, instead of XX-XX use direct database name and include principal key | jdbc:hive2://mdp1.sb.com:2181,mdp2.sb.com:2181,mdp3.sb.com:2181/perfdb;serviceDiscoveryMode=zooKeeper;zooKeeperNamespace=hiveserver2;principal=hive/_HOST@CENTOS.COM.REALM
| DBPASSWORD | Ignored but cannot be empty, use X | X
| RUNQUERYPAR | Additional parameter telling RunQuery to load HadoopAuth and authenticate before making connection |  -hadoopKerberos
| JVMPARS | Use Jaas file for Kerberos authentication. In case of trouble, enable log debugging | "-Dsun.security.krb5.debug=true -Djava.security.auth.login.config=env/kerberos-hive.jaas"

### Explanation for QUEUE{N} parameter
This parameter corresponds to STREAMNO variable. Allows assignment of the execution of a particular STREAMNO to Yarn queue. The value of STREAMNO variable is added to 'QUEUE' and matches the QUEUE{N} environment variable. If found then Hive is executed in corresponding Yarn queue (tez.queue.name property). If QUEUE{N} variable does not exist or STREAMNO is not specified then Hive is executed in default queue. This parameter should be set for TPC-DS Throughput Test. If not set then all streams are executed in a single queue reducing the parallelism level.

Example:
* export QUEUE3=queue3
* export STREAMNO=3
* The Hive is executed in 'queue3' Yarn queue, value of QUEUE3 variable
<br>
In order to run the queries in 'default' queue, comment out all QUEUE lines


### Query generator for QUALIFY

Prepare hive.tpl file and save in TPC/DS *v2.11.0rc2/query_templates* directory.
```
define __LIMITA = "";
define __LIMITB = "";
define __LIMITC = " limit %d";
define _BEGIN = "-- start query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
define _END = "-- end query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
```

Uncomment the line in the *run.sh* script.
```
#./tpc.sh querystreams
./tpc.sh queryqualification
#./tpc.sh test
```

Run
<br>
> ./run.sh
```
...........
/mnt/repo/tpc/v2.13.0rc1//query_templates/query97.tpl replace DMS => 1200
/tmp/tmp.IWmzDY2C9V
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace YEAR => 1999
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace SDATE => 1999-02-22
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.1 => Sports
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.2 => Books
/mnt/repo/tpc/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.3 => Home
/tmp/tmp.IWmzDY2C9V
/mnt/repo/tpc/v2.13.0rc1//query_templates/query99.tpl replace DMS => 1200
/tmp/tmp.IWmzDY2C9V
qgen2 Query Generator (Version 2.13.0)
Copyright Transaction Processing Performance Council (TPC) 2001 - 2020
Parsed 99 templates
/tmp/tmp.IWmzDY2C9V
PASSED
```

Throughput test (4 streams)
> ./dsqgen -VERBOSE Y -DIRECTORY ../query_templates -INPUT ../query_templates/templates.lst -OUTPUT_DIR ../work/hivequeries -DIALECT hive -STREAMS 4 -sc 100

## Run the test
https://github.com/stanislawbartkowski/mytpcds#step-1-test-the-connection

### QUALIFY Test

Number of failed queries: 50. Test coverage: 49% (49/99)

Failed queries:

| Query number | Template | Result | Problem | More |
| ------------- | ------------- | ------------- | ----- |  ----- | 
| query00 | query1.tpl |  FAILED | Error: Error while compiling statement: FAILED: ParseException line 15:31 cannot recognize input near 'select' 'avg' '(' in expression specification (state=42000,code=40000) : Subqueries support four logical operators in query predicates: IN, NOT IN, EXISTS, and NOT EXISTS.
| query01 | query2.tpl | FAILED | ParseException line 10:27 cannot recognize input near ')' ',' 'wswscs' in subquery source (state=42000,code=40000). Hive does not support nested subqueries in WITH clause
| query04 | query5.tpl | FAILED | ParseException line 122:17 cannot recognize input near 'rollup' '(' 'channel' in expression specification, GROUP BY ROLLUP not supported
| query05 | query6.tpl | FAILED | Look query01
| query07 | query9.tpl | FAILED | Error: Error while compiling statement: FAILED: ParseException line 91:5 missing ) at 'intersect' near ')' in subquery source (state=42000,code=40000) | INTERSECT not supported
| query08 | query9.tpl | FAILED | | Look query01
| query09 | query10.tpl| FAILED | Error: Error while compiling statement: FAILED: SemanticException [Error 10249]: Line 28:4 Unsupported SubQuery Expression '3': Only 1 SubQuery expression is supported. (state=42000,code=10249) 
| query13 | query14.tpl | FAILED | | Look query07
| query15 | query16.tpl | FAILED | Error: Error while compiling statement: FAILED: SemanticException [Error 10249]: Line 24:8 Unsupported SubQuery Expression 'cr_order_number': Only 1 SubQuery expression is supported. (state=42000,code=10249) |
| query17 | query18.tpl | FAILED | Error: Error while compiling statement: FAILED: SemanticException [Error 10249]: Line 24:8 Unsupported SubQuery Expression 'cr_order_number': Only 1 SubQuery expression is supported. (state=42000,code=10249)
| query21 | query22.tpl | FAILED | Error: Error while compiling statement: FAILED: ParseException line 12:22 cannot recognize input near 'rollup' '(' 'i_product_name' in expression specification (state=42000,code=40000)
| query22 | query23.tpl | FAILED | Error: Error while compiling statement: FAILED: ParseException line 20:31 cannot recognize input near ')' ',' 'best_ss_customer' in subquery source (state=42000,code=40000) | Look query01
| query23 | query24.tpl | FAILED | Error: Error while compiling statement: FAILED: ParseException line 47:23 cannot recognize input near 'select' '0.05' '*' in expression specification | Look query00
| query26 | query27.tpl | FAILED | Error: Error while compiling statement: FAILED: ParseException line 2:25 cannot recognize input near 'grouping' '(' 's_state' in expression specification (state=42000,code=40000 | Look query04
| query29 | query30.tpl | FAILED | Error: Error while compiling statement: FAILED: ParseException line 19:32 cannot recognize input near 'select' 'avg' '(' in expression specification (state=42000,code=40000) | Look query00
| query31 | query32.tpl | FAILED | Error: Error while compiling statement: FAILED: ParseException line 14:9 cannot recognize input near 'select' '1.3' '*' in expression specification (state=42000,code=40000) | Look query00
| query32 | query33.tpl | FAILED | Error: Error while compiling statement: FAILED: SemanticException [Error 10249]: Line 14:6 Unsupported SubQuery Expression 'i_category': SubQuery cannot use the table alias: item; this is also an alias in the Outer Query and SubQuery contains a unqualified column reference
| query34 | query35.tpl | FAILED | Error: Error while compiling statement: FAILED: SemanticException [Error 10249]: Line 31:4 Unsupported SubQuery Expression '4': Only 1 SubQuery expression is supported. (state=42000,code=10249)
| query35 | query36.tpl | FAILED |  ParseException line 5:12 cannot recognize input near 'grouping' '(' 'i_category' in expression specification | Look query04
| query37 | query38.tpl | FAILED | ParseException line 7:2 missing ) at 'intersect' near '11' in subquery source (state=42000,code=40000) 
| query40 | query41.tpl | FAILED |  FAILED: ParseException line 4:8 cannot recognize input near '(' 'select' 'count' in expression specification | Look query00
| query41 | query42.tpl | FAILED | SemanticException [Error 10004]: Line 16:20 Invalid table alias or column reference 'ss_ext_sales_price': (possible column names are: dt.d_year, item.i_category_id, item.i_category, _c3) | Something strabge
| query43 | query42.tpl | FAILED | ParseException line 8:50 cannot recognize input near 'select' 'avg' '(' in expression specification  | Look query00
| query44 | query45.tpl | FAILED |  SemanticException [Error 10249]: Line 8:18 Unsupported SubQuery Expression 'i_item_id': Only SubQuery expressions that are top level conjuncts are allowed
| query48 | query49.tpl | FAILED | ParseException line 125:1 Failed to recognize predicate 'order'. Failed rule: 'identifier' in subquery source
| query50 | query51.tpl | FAILED |  SemanticException Failed to breakup Windowing invocations into Groups. At least 1 group must only depend on input columns. Also check for circular dependencies. Underlying error: org.apache.hadoop.hive.ql.parse.SemanticException: Line 4:6 Expression not in GROUP BY key 'ws_sales_price' 
| query53 | query54.tpl | FAILED |  ParseException line 39:33 cannot recognize input near 'select' 'distinct' 'd_month_seq' in expression specification | Look query00
| query55 | query56.tpl | FAILED | Unsupported SubQuery Expression 'i_color': SubQuery cannot use the table alias: item; this is also an alias in the Outer Query and SubQuery contains a unqualified column reference 
| query57 | query58.tpl | FAILED | cannot recognize input near 'select' 'd_week_seq' 'from' in expression specification  | Look query00
| query59 | query60.tpl | FAILED |  Unsupported SubQuery Expression 'i_category': SubQuery cannot use the table alias: item; this is also an alias in the Outer Query and SubQuery contains a unqualified column reference
| query61 | query62.tpl | FAILED | Invalid table alias or column reference 'w_warehouse_name': (possible column names are: _c0, sm_type, web_name, 30_days, 31_60_days, 61_90_days, 91_120_days, 120_days)
| query63 | query64.tpl | FAILED | Line 117:12 Invalid column reference 's1'
| query66 | query67.tpl | FAILED |  ParseException line 29:23 cannot recognize input near 'rollup' '(' 'i_category' in expression specification | Look query04
| query68 | query69.tpl | FAILED | Line 22:8 Unsupported SubQuery Expression '2': Only 1 SubQuery expression is supported. 
| query69 | query70.tpl | FAILED | ParseException line 5:12 cannot recognize input near 'grouping' '(' 's_state' in expression specification | Look query94
| query71 | query72.tpl | FAILED | Line 20:18 Wrong arguments '5': No matching method for class org.apache.hadoop.hive.ql.udf.generic.GenericUDFOPDTIPlus with (date, int)
| query76 | query77.tpl | FAILED |  cannot recognize input near 'rollup' '(' 'channel' in expression specification  | Look query04
| query77 | query78.tpl | FAILED | SemanticException [Error 10004]: Line 50:2 Invalid table alias or column reference 'ss_qty': (possible column names are: ss_customer_sk, ratio, store_qty, store_wholesale_cost, store_sales_price, other_chan_qty, other_chan_wholesale_cost, other_chan_sales_price) 
| query78 | query79.tpl | FAILED | Error while compiling statement: FAILED: SemanticException [Error 10004]: Line 19:42 Invalid table alias or column reference 's_city': (possible column names are: c_last_name, c_first_name, _c2, ss_ticket_number, amt, profit) 
| query79 | query80.tpl | FAILED | ParseException line 90:17 cannot recognize input near 'rollup' '(' 'channel' in expression specification | Look query04
| query80 | query81.tpl | FAILED |  ParseException line 19:32 cannot recognize input near 'select' 'avg' '(' in expression specification  | Look query00
| query82 | query83.tpl | FAILED |  SemanticException [Error 10249]: Line 12:10 Unsupported SubQuery Expression 'd_week_seq': SubQuery cannot use the table alias: date_dim; this is also an alias in the Outer Query and SubQuery contains a unqualified column reference
| query83 | query84.tpl | FAILED | Error: Error while compiling statement: FAILED: SemanticException [Error 10004]: Line 17:10 Invalid table alias or column reference 'c_customer_id': (possible column names are: customer_id, customername)
| query84 | query85.tpl | FAILED | Error: Error while compiling statement: FAILED: SemanticException [Error 10004]: Line 17:10 Invalid table alias or column reference 'c_customer_id': (possible column names are: customer_id, customername) 
| query85 | query86.tpl | FAILED |  ParseException line 5:12 cannot recognize input near 'grouping' '(' 'i_category' in expression specification | Look query04
| query86 | query87.tpl | FAILED |  FAILED: ParseException line 8:6 mismatched input '(' expecting ) near 'except' in from source  | Hive does not support EXCEPT clause
| query90 | query91.tpl | FAILED |  Line 28:13 Invalid table alias or column reference 'cr_net_loss': (possible column names are: call_center, call_center_name, manager, returns_loss)
| query91 | query92.tpl | FAILED | ParseException line 15:9 cannot recognize input near 'SELECT' '1.3' '*' in expression specification | Look query00
| query93 | query94.tpl | FAILED |  Line 22:8 Unsupported SubQuery Expression 'wr_order_number': Only 1 SubQuery expression is supported. 
| query94 | query95.tpl | FAILED |  SemanticException [Error 10249]: Line 25:24 Unsupported SubQuery Expression 'ws_order_number': Only 1 SubQuery expression is supported.
| query95 | query96.tpl | FAILED | SemanticException [Error 10128]: Line 12:9 Not yet supported place for UDAF 'count'
| query98 | query99.tpl | FAILED | FAILED: SemanticException [Error 10004]: Line 29:16 Invalid table alias or column reference 'w_warehouse_name': 

###QALIFY Test Result

| Query number | Template | Result | Result match | Number of lines in result |
| ------------- | ------------- | ----- | ----- | ----- |
query00 | query1.tpl | FAILED
query01 | query2.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query02 | query3.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query03 | query4.tpl | PASSED  | DIFFER | NUMBER OF LINES MATCHES
query04 | query5.tpl | FAILED
query05 | query6.tpl | FAILED
query06 | query7.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query07 | query8.tpl | FAILED
query08 | query9.tpl | FAILED
query09 | query10.tpl | FAILED
query10 | query11.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query11 | query12.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query12 | query13.tpl | TIMEOUT
query13 | query14.tpl | FAILED
query14 | query15.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query15 | query16.tpl | FAILED
query16 | query17.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query17 | query18.tpl | FAILED
query18 | query19.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query19 | query20.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query20 | query21.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query21 | query22.tpl | FAILED
query22 | query23.tpl | FAILED
query23 | query24.tpl | FAILED
query24 | query25.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query25 | query26.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query26 | query27.tpl | FAILED
query27 | query28.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query28 | query29.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query29 | query30.tpl | FAILED
query30 | query31.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query31 | query32.tpl | FAILED
query32 | query33.tpl | FAILED
query33 | query34.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query34 | query35.tpl | FAILED
query35 | query36.tpl | FAILED
query36 | query37.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query37 | query38.tpl | FAILED
query38 | query39.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query39 | query40.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query40 | query41.tpl | FAILED
query41 | query42.tpl | FAILED
query42 | query43.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query43 | query44.tpl | FAILED
query44 | query45.tpl | FAILED
query45 | query46.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query46 | query47.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query47 | query48.tpl | TIMEOU
query48 | query49.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query49 | query50.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query50 | query51.tpl | FAILED
query51 | query52.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query52 | query53.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query53 | query54.tpl | FAILED
query54 | query55.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query55 | query56.tpl | FAILED
query56 | query57.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query57 | query58.tpl | FAILED
query58 | query59.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query59 | query60.tpl | FAILED
query60 | query61.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query61 | query62.tpl | FAILED
query62 | query63.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query63 | query64.tpl | FAILED
query64 | query65.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query65 | query66.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query66 | query67.tpl | FAILED
query67 | query68.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query68 | query69.tpl | FAILED
query69 | query70.tpl | FAILED
query70 | query71.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query71 | query72.tpl | FAILED
query72 | query73.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query73 | query74.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query74 | query75.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query75 | query76.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query76 | query77.tpl | FAILED
query77 | query78.tpl | FAILED
query78 | query79.tpl | FAILED
query79 | query80.tpl | FAILED
query80 | query81.tpl | FAILED
query81 | query82.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query82 | query83.tpl | FAILED
query83 | query84.tpl | FAILED
query84 | query85.tpl | FAILED
query85 | query86.tpl | FAILED
query86 | query87.tpl | FAILED
query87 | query88.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query88 | query89.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query89 | query90.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query90 | query91.tpl | FAILED
query91 | query92.tpl | FAILED
query92 | query93.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query93 | query94.tpl | FAILED
query94 | query95.tpl | FAILED
query95 | query96.tpl | FAILED
query96 | query97.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query97 | query98.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query98 | query99.tpl | FAILED
