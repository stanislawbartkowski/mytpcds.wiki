### MySQL server installation

Install MySQL or MariaDB. 

MariaDB - install the latest, 10.3 version. This version implements INTERSECT clause.

```bash
cd /etc/yum.repos.d
vi mariadb.repo 

[mariadb10]
name = MariaDB
baseurl = http://yum.mariadb.org/10.3/rhel7-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
```

Docker MariaDB

> docker run --name mariadb -p 3306:3306 -e MYSQL_ROOT_PASSWORD=secret -d mariadb

Docker MySQL
>docker run --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=secret -d mysql --default-authentication-plugin=mysql_native_password --local-infile=1

Pay attention to --default-authentication-plugin and --local-infile parameters. They make life easier but it is a potential security gap.

## MySQL client installation

Use standard mysql package.

Check remote connection (server host name is thinkde)

>mysql -P 3306 -h thinkde -p -u root

### Create performance database and user

```sql
create database perfdb;
CREATE USER 'perf'@'%' IDENTIFIED BY 'secret';
GRANT ALL PRIVILEGES ON perfdb.* TO 'perf'@'%';
```
Verify connection and user
```
mysql -P 3306 -h thinkde -p -u perf perfdb
Enter password: 
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 12
Server version: 8.0.13 MySQL Community Server - GPL

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [perfdb]> create table x (x int);
Query OK, 0 rows affected (0.11 sec)

MySQL [perfdb]> insert into x values(1);
Query OK, 1 row affected (0.08 sec)

MySQL [perfdb]> select * from x;
+------+
| x    |
+------+
|    1 |
+------+
1 row in set (0.00 sec)

MySQL [perfdb]> drop table x;
Query OK, 0 rows affected (0.01 sec)

MySQL [perfdb]> 
```
### Test configuration

https://github.com/stanislawbartkowski/mytpcds/blob/master/env/mysql.rc

Parameter | Description | Default value
| ------------- |:-------------:| -----:|
DBNAME | Database name| perfdb
DBUSER | Database user | perf
DBPASSWORD | Database user password | secret
DBTYPE | | mysql
DBPORT | Connection port | 3306
DBURL| JDBC URL | jdbc:mysql://$DBHOST:$DBPORT/$DBNAME
JAVADRIVER | JDBC jar driver | /usr/share/java/mysql-connector-java.jar


### Query generator for QUALIFY

Prepare mysql.tpl file in *query_templates* directory.
```
define __LIMITA = "";
define __LIMITB = "";
define __LIMITC = " limit %d";
define _BEGIN = "-- start query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
define _END = "-- end query " + [_QUERY] + " in stream " + [_STREAM] + " using template " + [_TEMPLATE];
```
Generate qualified queries.<br>

Uncomment *queryqualification* line in *run.sh* script file.<br>
```
#./tpc.sh querystreams 
./tpc.sh queryqualification
#./tpc.sh test
#./tpc.sh removedata
#./tpc.sh createtables
```
> ./run.sh<br>
```
............
/home/sb/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.2 => Books
/home/sb/v2.13.0rc1//query_templates/query98.tpl replace CATEGORY.3 => Home
/tmp/tmp.oXb7Fk3F4i
/home/sb/v2.13.0rc1//query_templates/query99.tpl replace DMS => 1200
/tmp/tmp.oXb7Fk3F4i
qgen2 Query Generator (Version 2.13.0)
Copyright Transaction Processing Performance Council (TPC) 2001 - 2020
Parsed 99 templates
/tmp/tmp.oXb7Fk3F4i
PASSED
```


### Queries for POWER test
> ./dsqgen -VERBOSE Y -DIRECTORY ../query_templates -INPUT ../query_templates/templates.lst -OUTPUT_DIR ../work/mysqlqueries -DIALECT mysql -sc 100

### QUALIFY

| QUALIFY | RESULT
| ---- | ----- |
| SQL coverage | 85/99 
| Qualify test | MATCHES 55<br>DIFFER 30<br>FAILED 14
