### Server configuration

This implementation is based on *jsqsh* lightweight utility, not standard fat *db2* client. Does not require an additional dependency on DB2 client software.<br>
The test was executed with IBM BigSQL 6.0 HDP 3.1 and IBM BigSQL 7.1 and CDP (Cloudera) 7.1.5

### Client installation

After IBM BigSQL installation, the *jsqsh* command-line tool is available on IBM BigSQL Worker and Head nodes. If it is not, can be installed using IBM BigSQL repositories.
<br>
> yum install IBM-jsqsh_6_0_0_0.noarch<br>
<br>
Make sure that jsqsh is accessible on the PATH. Example<br>

> cd /usr/local/bin<br>
> ln -s /usr/ibmpacks/common-utils/jsqsh/6.0.0.3/bin/jsqsh<br>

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
SCHEMA | Schema corresponding to Hive database | PERFDB (use capital letter)
DTYPE | Identifier | jsqsh
HDFSPATH | HDFS temporary directory used for data loading | /tmp/data
STOREDAS | Data format | stored as parquet<br>stored as orc

### Test preparation
## Ranger
BigSQL allows only a single database *bigsql*. The "database" in BigSQL is DB2 schema. The schema used by *mytpcds* is specified by *SCHEMA* variable. The user running the test should be granted full authority in *SCHEMA*. Assuming schema *perfbs* and user *perf*, the following policy is assigning required privileges.<br>
![](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Zrzut%20ekranu%20z%202020-06-13%2010-59-00.png)
## Authorized user if Ranger no installed

Assuming user *perf* and schema *perfdb*.

> grant alterin,createin,dropin on schema perfdb to user perf;<br>
> grant dataaccess on database to user perf;

## Space in HDFS

Temporary space *HDFSPATH* is used for loading the data. The *HDFSPATH* directory should be created and the user running the test should have read/write access to it.
<br>
<br>
If impersonation is not enabled, *bigsql* user should have yarn *submit* authority over *root.default* queue.
### Qualify test

Create *jsqsh.tpl* file
```
define __LIMITA = "";
define __LIMITB = "";
define __LIMITC = " fetch first %d rows only";
define _BEGIN = "-- start query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
define _END = "-- end query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
```
<br>
Prepare qualification queries.<br>
* run.sh file, uncomment ./tpc.sh queryqualification

> ./run.sh
<br>

Generate qualify data<br>
> ./dsdgen -dir ../work/data 

Execute steps described: https://github.com/stanislawbartkowski/mytpcds#step-1-test-the-connection

### Power Test
Generate queries.<br>
> ./dsqgen -VERBOSE Y -DIRECTORY ../query_templates -INPUT ../query_templates/templates.lst -OUTPUT_DIR ../work/jsqshqueries -DIALECT db2 -sc 100<br>

Generate data data<br>

> ./dsdgen -dir ../work/data -sc 100

Run the test.<br>
https://github.com/stanislawbartkowski/mytpcds#power-test
### Throughput Test
Generate queries.<br>
> ./dsqgen -VERBOSE Y -DIRECTORY ../query_templates -INPUT ../query_templates/templates.lst -OUTPUT_DIR ../work/jsqshqueries -DIALECT db2 -STREAMS 4<br>

Run the test.<br>
https://github.com/stanislawbartkowski/mytpcds#throughput-test

### QUALIFY

| QUALIFY | RESULT
| ---- | ----- |
| SQL coverage | 98 queries
| Qualify test | MATCHES 67<br>DIFFER 32
