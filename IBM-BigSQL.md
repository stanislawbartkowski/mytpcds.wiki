### Server configuration

IBM BigSQL is the powerful SQL engine for Hadoop. The test was conducted on HDP 2.6.5 and IBM BigSQL 5.0.3

### Client installation

The test can be executed on IBM BigSQL Head node using command line utilities. Also, the test can be run remotely using DB2 client software.

http://www-01.ibm.com/support/docview.wss?uid=swg21385217

### Test database and user

The test data should be loaded using Hive. 

https://github.com/stanislawbartkowski/mytpcds/wiki/Hive

After data is loaded, the data should be synchronized and tables are visible in IBM BigSQL in the **perfdb* schema.

https://github.com/stanislawbartkowski/mytpcds/blob/master/env/bigsql.rc

Parameter | Description | Default value
| ------------- | ------------- | ----- |
DBNAME | Cataloged database name | BIGSQL
DBUSER | Database username | sb Empty for local connection
DBPASSWORD | Database user password | secret123? Empty for local connection
SCHEMA | Schema corresponding to Hive database | perfdb
DBTYPE | db2 |
