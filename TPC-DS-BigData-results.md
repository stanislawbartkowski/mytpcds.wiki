## Environment description

HDP 2.6.5 and IBM BigSQL 5.3<br/>
3 management nodes and 5 data nodes<br/>
RedHat 5.6<br/>
16 GB memory<br/>
8 cores

## Power Test

Parquet files, not partitioned.<br/>
Time out: 59m 

Data set : 300 GB 
* ./dsdgen -dir ../work/data -sc 300

One remark: Some BigSQL queries failed. The reason is not unsupported syntax but the unstable environment. 
```
/tmp/mytpcds/bigsqlqueries/query91 started ...
** CLI error in fetching next query result row:
(-5199): [IBM][CLI Driver][DB2/LINUXX8664] SQL5199N  The statement failed because a connection to a Hadoop I/O component could not be established or maintained.  Hadoop I/O component name: "Java DFSIO". Reason code: "2". Database partition number: "2".  SQLSTATE=57067
```
Probably the next run would provide a different result. But I decided to keep that as it is to give all engines fair chance.
***

Parquet files, not partitioned.<br/>
Time out: 59m 

| Query template | Hive result | Hive time | SparkSQL result | SparkSQL time | BigSQL result | BigSQL time
| ----- | ---- | ----:| ---- | ----:| ---- | ----:|
 query1.tpl | FAILED |         | PASSED | 76 | PASSED | 23
 query2.tpl | PASSED | 960     | PASSED | 61 | PASSED | 109
 query3.tpl | PASSED | 97      | PASSED | 33 | PASSED | 87
 query4.tpl | TIMEOUT | 3540   | PASSED | 854| PASSED | 919
 query5.tpl | FAILED |         | PASSED | 136| PASSED | 269
 query6.tpl | FAILED |         | PASSED | 490| PASSED | 65
 query7.tpl | PASSED | 144     | PASSED | 65 | PASSED | 215
 query8.tpl | FAILED |         | PASSED | 54 | PASSED | 78
 query9.tpl | FAILED |         | PASSED | 94 | FAILED |
 query10.tpl | FAILED |        | PASSED | 51  | PASSED | 49
 query11.tpl | PASSED | 2953   | PASSED | 323 | PASSED | 454
 query12.tpl | PASSED | 78     | PASSED | 40  | PASSED | 25
 query13.tpl | TIMEOUT | 3541  | PASSED | 256 | PASSED | 284
 query14.tpl | FAILED |         | PASSED | 14 | FAILED |93
 query15.tpl | PASSED | 180     | PASSED | 36 | PASSED | 284
 query16.tpl | FAILED |         | PASSED | 20 | PASSED | 213
 query17.tpl | PASSED | 1133    | PASSED | 38 | PASSED | 1133
 query18.tpl | FAILED |         | PASSED | 91 | PASSED | 68
 query19.tpl | PASSED | 113     | PASSED | 53 | PASSED | 105
 query20.tpl | PASSED | 107     | PASSED | 74 | PASSED | 5
 query21.tpl | PASSED | 125     | PASSED | 23 | PASSED | 16
 query22.tpl | FAILED |         | PASSED | 63 | FAILED |
 query23.tpl | FAILED |         | PASSED | 27 | PASSED | 157307
 query24.tpl | FAILED |         | PASSED | 10 | PASSED | 23753
 query25.tpl | PASSED | 1308    | PASSED | 36 | PASSED | 1350
 query26.tpl | PASSED | 81      | PASSED | 27 | PASSED | 33
 query27.tpl | FAILED |         | PASSED | 38 | PASSED | 205
 query28.tpl | PASSED | 375     | FAILED |    | PASSED | 1184
 query29.tpl | PASSED | 1131    | PASSED | 42 | PASSED | 1113
 query30.tpl | FAILED |         | PASSED | 29 | PASSED | 14
 query31.tpl | PASSED | 267     | PASSED | 88 | PASSED | 112
 query32.tpl | FAILED |         | PASSED | 25 | PASSED | 80
 query33.tpl | FAILED |         | PASSED | 41 | PASSED | 124
 query34.tpl | PASSED | 100     | PASSED | 26 | PASSED | 51
 query35.tpl | FAILED |         | PASSED | 54 | PASSED | 55
 query36.tpl | FAILED |         | PASSED | 32 | PASSED | 144
 query37.tpl | PASSED | 799     | PASSED | 36 | PASSED | 19
 query38.tpl | FAILED |         | PASSED | 10 | PASSED | 1632
 query39.tpl | PASSED | 501     | PASSED | 74 | PASSED | 51
 query40.tpl | PASSED | 452     | PASSED | 30 | PASSED | 692
 query41.tpl | FAILED |         | PASSED | 6  | PASSED | 1
 query42.tpl | FAILED |         | PASSED | 18 | PASSED | 83
 query43.tpl | PASSED | 185     | PASSED | 26 | PASSED | 81
 query44.tpl | FAILED |         | PASSED | 40 | PASSED | 150
 query45.tpl | FAILED |         | PASSED | 66 | PASSED | 30
 query46.tpl | PASSED | 156     | PASSED | 39 | PASSED | 153
 query47.tpl | PASSED | 1268    | PASSED | 93 | PASSED | 188
 query48.tpl | TIMEOUT | 3540   | PASSED | 49 | PASSED | 157
 query49.tpl | PASSED | 438     | PASSED | 10 | PASSED | 3207
 query50.tpl | PASSED | 826     | PASSED | 18 | PASSED | 1216
 query51.tpl | FAILED |         | PASSED | 11 | PASSED | 2097
 query52.tpl | PASSED | 88      | PASSED | 21 | PASSED | 86
 query53.tpl | PASSED | 101     | PASSED | 24 | PASSED | 94
 query54.tpl | FAILED |         | PASSED | 12 | PASSED | 2116
 query55.tpl | PASSED | 79      | PASSED | 19 | PASSED | 84
 query56.tpl | FAILED |         | PASSED | 39 | PASSED | 108
 query57.tpl | PASSED | 675     | PASSED | 47 | PASSED | 87
 query58.tpl | FAILED |         | PASSED | 37 | PASSED | 100
 query59.tpl | PASSED | 1349    | PASSED | 67 | PASSED | 252
 query60.tpl | FAILED |         | PASSED | 39 | PASSED | 125
 query61.tpl | PASSED | 180     | FAILED |    | PASSED | 190
 query62.tpl | FAILED |         | PASSED | 16 | PASSED | 19
 query63.tpl | PASSED | 98      | PASSED | 24 | PASSED | 93
 query64.tpl | FAILED |         | PASSED | 57 | PASSED | 8265
 query65.tpl | FAILED |         | PASSED | 15 | PASSED | 2120
 query66.tpl | PASSED | 353     | PASSED | 57 | PASSED | 61
 query67.tpl | FAILED |         | PASSED | 43 | PASSED | 5874
 query68.tpl | PASSED | 146     | PASSED | 40 | PASSED | 225
 query69.tpl | FAILED |         | PASSED | 42 | PASSED | 44
 query70.tpl | FAILED |         | PASSED | 45 | PASSED | 178
 query71.tpl | PASSED | 137     | PASSED | 36 | PASSED | 167
 query72.tpl | FAILED |         | FAILED |    | PASSED | 1345
 query73.tpl | PASSED | 98      | PASSED | 21 | PASSED | 50
 query74.tpl | PASSED | 1385    | PASSED | 22 | PASSED | 3107
 query75.tpl | PASSED | 538     | PASSED | 14 | PASSED | 3485
 query76.tpl | PASSED | 120     | PASSED | 27 | PASSED | 151
 query77.tpl | FAILED |         | FAILED |    | PASSED | 186
 query78.tpl | FAILED |         | PASSED | 79 | PASSED | 8198
 query79.tpl | FAILED |         | PASSED | 42 | PASSED | 176
 query80.tpl | FAILED |         | PASSED | 53 | PASSED | 4664
 query81.tpl | FAILED |         | PASSED | 51 | PASSED | 23
 query82.tpl | PASSED | 1117    | PASSED | 62 | PASSED | 40
 query83.tpl | FAILED |         | PASSED | 15 | PASSED | 8
 query84.tpl | FAILED |         | PASSED | 22 | PASSED | 5
 query85.tpl | FAILED |         | PASSED | 11 | PASSED | 490
 query86.tpl | FAILED |         | PASSED | 18 | PASSED | 25
 query87.tpl | FAILED |         | PASSED | 12 | PASSED | 1632
 query88.tpl | PASSED | 387     | FAILED |    | FAILED |
 query89.tpl | PASSED | 142     | PASSED | 21 | PASSED | 1274
 query90.tpl | PASSED | 54      | FAILED |    | PASSED | 20
 query91.tpl | FAILED |         | PASSED | 16 | PASSED | 6
 query92.tpl | FAILED |         | PASSED | 16 | PASSED | 46
 query93.tpl | PASSED | 488     | PASSED | 29 | PASSED | 1131
 query94.tpl | FAILED |         | PASSED | 15 | PASSED | 472
 query95.tpl | FAILED |         | PASSED | 24 | PASSED | 1768
 query96.tpl | FAILED |         | PASSED | 13 | PASSED | 32
 query97.tpl | PASSED | 211     | PASSED | 10 | PASSED | 2187
 query98.tpl | PASSED | 188     | PASSED | 21 | PASSED | 806
 query99.tpl | FAILED |         | PASSED | 20 | PASSED | 22                     
