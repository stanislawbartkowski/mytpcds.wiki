## Environment description

HDP 2.6.5 and IBM BigSQL 5.3<br/>
3 management nodes and 5 data nodes<br/>
RedHat 5.6<br/>
16 GB memory<br/>
8 cores

## Power Test

Parquet files, not partitioned.<br/>
Time out: 59m 

Data set : 200 GB 
* ./dsdgen -dir ../work/data -sc 200

One remark: Some BigSQL queries failed. The reason is not unsupported syntax but tiny environment. Before the test, I increased the parameter related to heap size:
> db2 UPDATE DATABASE CONFIGURATION FOR bigsql USING APPLHEAPSZ 512000<br>
```
/tmp/mytpcds/bigsqlqueries0/query87 started ...
** CLI error in fetching next query result row:
(-954): [IBM][CLI Driver][DB2/LINUXX8664] SQL0954C  Not enough storage is available in the application heap to process the statement.  SQLSTATE=57011
```
Probably the next run would provide a different result. But I decided to keep that as it is to give all engines fair chance.
***

Parquet files, not partitioned.<br/>
Time out: 59m 

| Query template | Hive result | Hive time | SparkSQL result | SparkSQL time | BigSQL result | BigSQL time
| ----- | ---- | ----:| ---- | ----:| ---- | ----:|
| query2.tpl | PASSED | 601 | PASSED | 31 | PASSED | 31
| query1.tpl | FAILED |     | PASSED | 25 | PASSED | 61
| query3.tpl | PASSED | 70  | PASSED | 13 | PASSED | 46
| query4.tpl | PASSED | 3339| PASSED | 404| PASSED | 505
| query5.tpl | FAILED |     | PASSED | 76 | FAILED
| query6.tpl | FAILED |     | PASSED | 141| PASSED | 55
| query7.tpl | PASSED | 105 | PASSED | 22 | PASSED | 123
| query8.tpl | FAILED |     | PASSED | 16 | PASSED | 42
| query9.tpl | FAILED |     | PASSED | 47 | PASSED | 379
| query10.tpl | FAILED |     | FAILED |   | PASSED | 55
| query11.tpl | PASSED | 140 | PASSED | 16| PASSED | 22520
| query12.tpl | PASSED | 61  | PASSED | 16| PASSED | 13
| query13.tpl | TIMEOUT | 35 | PASSED | 40| PASSED | 15640
| query14.tpl | FAILED |     | PASSED | 68| FAILED5
| query15.tpl | PASSED | 132 | PASSED | 28| PASSED | 8
| query16.tpl | FAILED |     | PASSED | 84| PASSED | 12
| query17.tpl | PASSED | 679 | PASSED | 23| PASSED | 534
| query18.tpl | FAILED |     | PASSED | 35| PASSED | 34
| query19.tpl | PASSED | 85  | PASSED | 29| PASSED | 51
| query20.tpl | PASSED | 71  | PASSED | 14| PASSED | 3
| query21.tpl | PASSED | 32  | PASSED | 7 | PASSED | 2
| query22.tpl | FAILED |     | PASSED | 11| PASSED | 7
| query23.tpl | FAILED |     | FAILED |   | PASSED | 783
| query24.tpl | FAILED |     | FAILED |   | PASSED | 113
| query25.tpl | PASSED | 775 | PASSED | 23| PASSED | 787
| query26.tpl | PASSED | 73  | PASSED | 21| PASSED | 29
| query27.tpl | FAILED |     | PASSED | 30| PASSED | 116
| query28.tpl | PASSED | 252 | FAILED |   | PASSED | 598
| query29.tpl | PASSED | 694 | PASSED | 19| PASSED | 594
| query30.tpl | FAILED |     | PASSED | 25| PASSED | 8
| query31.tpl | PASSED | 189 | PASSED | 65| PASSED | 60
| query32.tpl | FAILED |     | PASSED | 17| PASSED | 45
| query33.tpl | FAILED |     | PASSED | 29| PASSED | 61
| query34.tpl | PASSED | 85  | PASSED | 30| PASSED | 31
| query35.tpl | FAILED |     | FAILED |   | PASSED | 29
| query36.tpl | FAILED |     | PASSED | 33| PASSED | 85
| query37.tpl | PASSED | 94  | PASSED | 21| PASSED | 7
| query38.tpl | FAILED |     | PASSED | 50| PASSED | 76
| query39.tpl | PASSED | 65  | PASSED | 21| PASSED | 4
| query40.tpl | PASSED | 244 | PASSED | 59| PASSED | 38
| query41.tpl | FAILED |     | PASSED | 8 | PASSED | 0
| query42.tpl | FAILED |     | PASSED | 16| PASSED | 40
| query43.tpl | PASSED | 139 | PASSED | 19| PASSED | 42
| query44.tpl | FAILED |     | PASSED | 27| PASSED | 86
| query45.tpl | FAILED |     | FAILED |   | PASSED | 15
| query46.tpl | PASSED | 142 | FAILED |   | PASSED | 96
| query47.tpl | PASSED | 836 | PASSED | 68| PASSED | 102
| query48.tpl | TIMEOUT | 35 | FAILED | 41   | PASSED | 90
| query49.tpl | PASSED | 316 | PASSED | 84| PASSED | 178
| query50.tpl | PASSED | 568 | PASSED | 97| PASSED | 96
| query51.tpl | FAILED |     | PASSED | 10| PASSED | 874
| query52.tpl | PASSED | 75  | PASSED | 34| PASSED | 43
| query53.tpl | PASSED | 78  | PASSED | 20| PASSED | 47
| query54.tpl | FAILED |     | FAILED |   | PASSED | 120
| query55.tpl | PASSED | 65  | PASSED | 44| PASSED | 40
| query56.tpl | FAILED |     | PASSED | 35| PASSED | 58
| query57.tpl | PASSED | 496 | PASSED | 40| PASSED | 45
| query58.tpl | FAILED |     | PASSED | 31| PASSED | 58
| query59.tpl | PASSED | 821 | PASSED | 39| PASSED | 64
| query60.tpl | FAILED |     | PASSED | 32| PASSED | 67
| query61.tpl | PASSED | 159 | FAILED |   | PASSED | 112
| query62.tpl | FAILED |     | PASSED | 14| PASSED | 10
| query63.tpl | PASSED | 73  | PASSED | 22| PASSED | 46
| query64.tpl | FAILED |     | FAILED |   | PASSED | 284
| query65.tpl | PASSED | 453 | PASSED | 61| PASSED | 64
| query66.tpl | PASSED | 225 | PASSED | 32| PASSED | 45
| query67.tpl | FAILED |     | PASSED | 22| PASSED | 2063
| query68.tpl | PASSED | 108 | FAILED |   | PASSED | 124
| query69.tpl | FAILED |     | FAILED |   | PASSED | 2
| query70.tpl | FAILED |     | PASSED | 41| PASSED | 92
| query71.tpl | PASSED | 100 | PASSED | 31| PASSED | 64
| query72.tpl | FAILED |     | FAILED |   | PASSED | 74
| query73.tpl | PASSED | 73  | PASSED | 19| PASSED | 30
| query74.tpl | PASSED | 887 | PASSED | 12| PASSED | 1479
| query75.tpl | PASSED | 459 | PASSED | 10| PASSED | 2027
| query76.tpl | PASSED | 98  | PASSED | 22| PASSED | 88
| query77.tpl | FAILED |     | FAILED |   | PASSED | 103
| query78.tpl | FAILED |     | PASSED | 65| PASSED | 4527
| query79.tpl | FAILED |     | PASSED | 27| PASSED | 96
| query80.tpl | FAILED |     | PASSED | 38| PASSED | 2656
| query81.tpl | FAILED |     | FAILED |   | PASSED | 19
| query82.tpl | PASSED | 213 | PASSED | 38| PASSED | 15
| query83.tpl | FAILED |     | PASSED | 19| PASSED | 4
| query84.tpl | FAILED |     | FAILED |   | PASSED | 4
| query85.tpl | FAILED |     | FAILED |   | PASSED | 29
| query86.tpl | FAILED |     | FAILED |   | PASSED | 15
| query87.tpl | FAILED |     | PASSED | 51| PASSED | 857
| query88.tpl | PASSED | 284 | FAILED |   | FAILED
| query89.tpl | PASSED | 107 | PASSED | 23| PASSED | 72
| query90.tpl | PASSED | 46  | FAILED |   | PASSED | 12
| query91.tpl | FAILED |     | PASSED | 18| PASSED | 4
| query92.tpl | FAILED |     | PASSED | 15| PASSED | 23
| query93.tpl | PASSED | 328 | PASSED | 18| PASSED | 725
| query94.tpl | FAILED |     | PASSED | 71| PASSED | 29
| query95.tpl | FAILED |     | PASSED | 24| PASSED | 848
| query96.tpl | FAILED |     | PASSED | 12| PASSED | 18
| query97.tpl | PASSED | 152 | PASSED | 69| PASSED | 107
| query98.tpl | PASSED | 127 | PASSED | 23| PASSED | 40
| query99.tpl | FAILED |     | PASSED | 17| PASSED | 21

