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

Number of failed queries: 13. Test coverage : 87% (86/99)

Failed queries

| Query number | Template | Result | Problem |
| ------------- |:-------------:|:-------------:| -----:| 
| query04 | query5.tpl |FAILED | GROUP BY ROLLUP ORDER BY
| query13 | query14.tpl| FAILED | GROUP BY ROLLUP ORDER BY
| query17 |  query18.tpl | FAILED | GROUP BY ROLLUP ORDER BY
| query21 | query22.tpl | FAILED | GROUP BY ROLLUP ORDER BY
| query26 | query27.tpl| FAILED | GROUP BY ROLLUP ORDER BY
| query35 | query36.tpl| FAILED | GROUP BY ROLLUP ORDER BY
| query50 | query51.tpl|  FAILED | ERROR 1064 (42000) at line 2: You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near 'full outer join store_v1 store on (web.item_sk = store.item_sk at line 36 , FULL OUTER JOIN syntax not supported
| query66 | query67.tpl | FAILED | GROUP BY ROLLUP ORDER BY
| query69 | query70.tpl | FAILED | GROUP BY ROLLUP ORDER BY
| query76 | query77.tpl | FAILED | GROUP BY ROLLUP ORDER BY
| query79 | query80.tpl | FAILED |  GROUP BY ROLLUP ORDER BY
| query85 | query86.tpl | FAILED |  GROUP BY ROLLUP ORDER BY
| query96 | query97.tpl | FAILED | ERROR 1064 (42000) at line 2: You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near 'outer join csci on (ssci.customer_sk=csci.customer_sk at line 20 , FULL OUTER JOIN syntax not supported

QUALIFY Test result

| Query number | Template | Result | Result match | Number of lines in result |
| ------------- |:-------------:| -----:| -----:| -----:|
query00 | query1.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query01 | query2.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query02 | query3.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query03 | query4.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query04 | query5.tpl | FAILED
query05 | query6.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query06 | query7.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query07 | query8.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query08 | query9.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query09 | query10.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query10 | query11.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query11 | query12.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query12 | query13.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query13 | query14.tpl | FAILED
query14 | query15.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query15 | query16.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query16 | query17.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query17 | query18.tpl | FAILED
query18 | query19.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query19 | query20.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query20 | query21.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query21 | query22.tpl | FAILED
query22 | query23.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query23 | query24.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query24 | query25.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query25 | query26.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query26 | query27.tpl | FAILED
query27 | query28.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query28 | query29.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query29 | query30.tpl | PASSED |DIFFER | NUMBER OF LINES DIFFERS
query30 | query31.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query31 | query32.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query32 | query33.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query33 | query34.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query34 | query35.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query35 | query36.tpl | FAILED
query36 | query37.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query37 | query38.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query38 | query39.tpl | PASSED |DIFFER | NUMBER OF LINES DIFFERS
query39 | query40.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query40 | query41.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query41 | query42.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query42 | query43.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query43 | query44.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query44 | query45.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query45 | query46.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query46 | query47.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query47 | query48.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query48 | query49.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query49 | query50.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query50 | query51.tpl | FAILED
query51 | query52.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query52 | query53.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query53 | query54.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query54 | query55.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query55 | query56.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query56 | query57.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query57 | query58.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query58 | query59.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query59 | query60.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query60 | query61.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query61 | query62.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query62 | query63.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query63 | query64.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query64 | query65.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query65 | query66.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query66 | query67.tpl | FAILED
query67 | query68.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query68 | query69.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query69 | query70.tpl | FAILED
query70 | query71.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query71 | query72.tpl | TIMEOUT 
query72 | query73.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query73 | query74.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query74 | query75.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query75 | query76.tpl | PASSED | DIFFER | NUMBER OF LINES DIFFERS
query76 | query77.tpl | FAILED
query77 | query78.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query78 | query79.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
query79 | query80.tpl | FAILED
query80 | query81.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query81 | query82.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query82 | query83.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query83 | query84.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query84 | query85.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query85 | query86.tpl | FAILED
query86 | query87.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query87 | query88.tpl | PASSED || MATCH | NUMBER OF LINES MATCHES
query88 | query89.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query89 | query90.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query90 | query91.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query91 | query92.tpl | PASSED |DIFFER | NUMBER OF LINES DIFFERS
query92 | query93.tpl | PASSED |MATCH | NUMBER OF LINES MATCHES
query93 | query94.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query94 | query95.tpl | TIMEOUT 
query95 | query96.tpl | PASSED | MATCH | NUMBER OF LINES MATCHES
query96 | query97.tpl | FAILED
query97 | query98.tpl | PASSED |DIFFER | NUMBER OF LINES MATCHES
query98 | query99.tpl | PASSED | DIFFER | NUMBER OF LINES MATCHES
