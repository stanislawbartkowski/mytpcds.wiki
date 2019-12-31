# Environment description #1

HDP 2.6.5 and IBM BigSQL 5.3<br/>
3 management nodes and 5 data nodes<br/>
RedHat 7.6<br/>
16 GB memory<br/>
8 cores

## Power Test

Parquet files, not partitioned.<br/>
Time out: 59m 

Data set : 100 GB 
* ./dsdgen -dir ../work/data -sc 100

One remark: Some BigSQL queries failed. The reason is not unsupported syntax but the tiny environment. The solution depends on the cluster size. In the test environment, I allowed BigSQL to use all available memory.
> db2 UPDATE dbm CONFIGURATION USING INSTANCE_MEMORY AUTOMATIC<br>
> db2 update db cfg for BIGSQL using APPLHEAPSZ automatic<br>

After the test, the configuration should be restored to default, otherwise, BigSQL will eat up all cluster resources. 
```
/tmp/mytpcds/bigsqlqueries0/query87 started ...
** CLI error in fetching next query result row:
(-954): [IBM][CLI Driver][DB2/LINUXX8664] SQL0954C  Not enough storage is available in the application heap to process the statement.  SQLSTATE=57011
```
***

Parquet files, not partitioned. 100GB <br/>
Time out: 59m 

https://github.com/stanislawbartkowski/mytpcds/wiki/TPC-BigData-Result-Tables#power-test-parquet-files-100gb

![table 1](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_1.png)

![table 1](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_2.png)

## Throughput test

Parquet files, not partitioned.<br/>
Time out: 4h 

Data set : 100 GB 
* ./dsdgen -dir ../work/data -sc 100

SparkSQL was executed using *spark-sql* command line, not Spark Thrift server. In the case of many concurrent requests, *spark-sql* is more flexible. Four *yarn* queues were created sharing 1/4 of yarn capacity each to serve four streams in parallel. 
<br>

https://github.com/stanislawbartkowski/mytpcds/wiki/TPC-BigData-Result-Tables#throughput-test-parquet-format-100gb

![table3](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_3.png)
****
## Power Test

ORC files, not partitioned.<br/>
Time out: 59m 

https://github.com/stanislawbartkowski/mytpcds/wiki/TPC-BigData-Result-Tables#power-testorc-files-100gb
![table4](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_4.png)

## Throughput test

ORC files, not partitioned.<br/>
Time out: 4h 

Data set : 100 GB 
* ./dsdgen -dir ../work/data -sc 100

https://github.com/stanislawbartkowski/mytpcds/wiki/TPC-BigData-Result-Tables#throughput-test-orc-files-100gb

![table 5](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_5.png)

# Environment description #2
HDP 3.14 and IBM BigSQL 6.0<br/>
(the same as Environment #1)<br/>
3 management nodes and 5 data nodes<br/>
RedHat 7.6<br/>
16 GB memory<br/>
8 cores<br/>

### Load time in sec (100 GB)
| Hive ORC | Hive Parquet | SparkSQL ORC | SparkSQL Parquet | BigSQL ORC  | BigSQL Parquet |
| -- | -- | -- | -- | -- | -- | 
| 2416 | 2088 | 5742 | 6075 | 9154 | 9534

### Power test, ORC format, 100GB

https://github.com/stanislawbartkowski/mytpcds/wiki/TPC-BigData-Result-Tables#power-test-orc-format-100gb-2

![table 6](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_6.png)

![table 7](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_7.png)


### Power test, Parquet format, 100 GB

https://github.com/stanislawbartkowski/mytpcds/wiki/TPC-BigData-Result-Tables#power-test-parquet-format-100-gb-2

![table 6](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_8.png)

### Throughput test, ORC format, 100GB

https://github.com/stanislawbartkowski/mytpcds/wiki/TPC-BigData-Result-Tables#throughput-test-orc-format-100gb-2

![table 7](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_9.png)

### Throughput test, Parquet format, 100GB

https://github.com/stanislawbartkowski/mytpcds/wiki/TPC-BigData-Result-Tables#throughput-test-parquet-format-100gb-2

![table 8](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_10.png)

# Environment description #3
HDP 3.10 and IBM BigSQL 6.0<br>
4 management nodes and 6 data nodes<br>
RedHat 7.6<br>
64 GB memory<br>
8 cores<br>

### Load time in sec (100 GB)
| Hive ORC | Hive Parquet | SparkSQL ORC | SparkSQL Parquet | BigSQL ORC  | BigSQL Parquet |
| -- | -- | -- | -- | -- | -- | 
| 2305 | 3403 | 3964 | 6837 | 2945 | 3536

### Power test, ORC format, 100GB

https://github.com/stanislawbartkowski/mytpcds/wiki/TPC-BigData-Result-Tables#power-test-orc-format-100gb-3

![table 9](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_11.png)

### Power test, Parquet format, 100 GB

https://github.com/stanislawbartkowski/mytpcds/wiki/TPC-BigData-Result-Tables#power-test-parquet-format-100-gb-3

![table 10](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_12.png)

### Throughput test, ORC format, 100GB

https://github.com/stanislawbartkowski/mytpcds/wiki/TPC-BigData-Result-Tables#throughput-test-orc-format-100gb-3

![table 11](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_13.png)

### Throughput test, Parquet format, 100GB

https://github.com/stanislawbartkowski/mytpcds/wiki/TPC-BigData-Result-Tables/_edit#throughput-test-parquet-format-100gb-3

![table 12](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_14.png)
