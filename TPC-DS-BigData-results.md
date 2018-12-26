## Environment description

HDP 2.6.5 and IBM BigSQL 5.3<br/>
3 management nodes and 3 data nodes<br/>
RedHat 5.6<br/>
16 GB memory<br/>
8 cores

## Power Test

Parquet files, not partitioned.<br/>
Time out: 59m 

Data set : 200 GB 
* ./dsdgen -dir ../work/data -sc 200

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

| Query no | Query template | Hive result | Hive time | SparkSQL result | SparkSQL time | BigSQL result | BigSQL time
| ---- | ----- | ---- | ----:| ---- | ----:| ---- | ----:|
query00 | query1.tpl | FAILED |      | PASSED | 51      | PASSED | 28     
query01 | query2.tpl | PASSED | 1216 | PASSED | 31      | PASSED | 113
query02 | query3.tpl | PASSED | 102  | PASSED | 14      | PASSED | 84
query03 | query4.tpl | TIMEOUT | 3540| PASSED | 523     | PASSED | 932
query04 | query5.tpl | FAILED |      | PASSED | 93      | PASSED | 257
query05 | query6.tpl | FAILED |      | PASSED | 123     | PASSED | 55
query06 | query7.tpl | PASSED | 155  | PASSED | 26      | FAILED |
query07 | query8.tpl | FAILED |      | PASSED | 16      | PASSED | 109
query08 | query9.tpl | FAILED |      | PASSED | 60      | PASSED | 771
query09 | query10.tpl | FAILED |      | PASSED | 49      | PASSED | 47
query10 | query11.tpl | PASSED | 2654 | PASSED | 197     | PASSED | 444
query11 | query12.tpl | PASSED | 80   | PASSED | 11      | PASSED | 24
query12 | query13.tpl | TIMEOUT | 354 | PASSED | 390     | PASSED | 335
query13 | query14.tpl | FAILED |      | PASSED | 814     | FAILED |
query14 | query15.tpl | PASSED | 192  | PASSED | 23      | PASSED | 14
query15 | query16.tpl | FAILED |      | PASSED | 154     | PASSED | 5
query16 | query17.tpl | PASSED | 1151 | PASSED | 253     | PASSED | 88
query17 | query18.tpl | FAILED |      | PASSED | 44      | PASSED | 62
query18 | query19.tpl | PASSED | 127  | PASSED | 20      | PASSED | 103
query19 | query20.tpl | PASSED | 117  | PASSED | 10      | PASSED | 3
query20 | query21.tpl | PASSED | 39   | PASSED | 6       | PASSED | 2
query21 | query22.tpl | FAILED |      | PASSED | 12      | FAILED |
query22 | query23.tpl | FAILED |      | PASSED | 1081    | PASSED | 1421
query23 | query24.tpl | FAILED |      | PASSED | 625     | PASSED | 226
query24 | query25.tpl | PASSED | 1358 | PASSED | 306     | PASSED | 140
query25 | query26.tpl | PASSED | 94   | PASSED | 17      | PASSED | 45
query26 | query27.tpl | FAILED |      | PASSED | 26      | PASSED | 225
query27 | query28.tpl | PASSED | 438  | FAILED |        | PASSED | 1266
query28 | query29.tpl | PASSED | 1098 | PASSED | 268     | PASSED | 106
query29 | query30.tpl | FAILED |      | PASSED | 17      | PASSED | 11
query30 | query31.tpl | PASSED | 305  | PASSED | 47      | PASSED | 116
query31 | query32.tpl | FAILED |      | PASSED | 15      | PASSED | 86
query32 | query33.tpl | FAILED |      | PASSED | 24      | PASSED | 116
query33 | query34.tpl | PASSED | 118  | PASSED | 22      | PASSED | 58
query34 | query35.tpl | FAILED |      | PASSED | 45      | PASSED | 59
query35 | query36.tpl | FAILED |      | PASSED | 23      | PASSED | 164
query36 | query37.tpl | PASSED | 74   | PASSED | 19      | PASSED | 0
query37 | query38.tpl | FAILED |      | PASSED | 53      | PASSED | 130
query38 | query39.tpl | PASSED | 92   | PASSED | 17      | PASSED | 7
query39 | query40.tpl | PASSED | 488  | PASSED | 81      | PASSED | 73
query40 | query41.tpl | FAILED |      | PASSED | 5       | PASSED | 1
query41 | query42.tpl | FAILED |      | PASSED | 11      | PASSED | 79
query42 | query43.tpl | PASSED | 230  | PASSED | 15      | PASSED | 85
query43 | query44.tpl | FAILED |      | PASSED | 25      | PASSED | 169
query44 | query45.tpl | FAILED |      | PASSED | 11      | PASSED | 28
query45 | query46.tpl | PASSED | 192  | PASSED | 26      | PASSED | 188
query46 | query47.tpl | PASSED | 1584 | PASSED | 63      | PASSED | 204
query47 | query48.tpl | TIMEOUT | 354 | PASSED | 271     | PASSED | 181
query48 | query49.tpl | PASSED | 621  | PASSED | 103     | PASSED | 347
query49 | query50.tpl | PASSED | 828  | PASSED | 85      | PASSED | 102
query50 | query51.tpl | FAILED |      | PASSED | 69      | PASSED | 166
query51 | query52.tpl | PASSED | 103  | PASSED | 14      | PASSED | 80
query52 | query53.tpl | PASSED | 123  | PASSED | 16      | PASSED | 97
query53 | query54.tpl | FAILED |      | PASSED | 131     | PASSED | 236
query54 | query55.tpl | PASSED | 82   | PASSED | 12      | PASSED | 80
query55 | query56.tpl | FAILED |      | PASSED | 25      | PASSED | 114
query56 | query57.tpl | PASSED | 910  | PASSED | 30      | PASSED | 59
query57 | query58.tpl | FAILED |      | PASSED | 24      | PASSED | 102
query58 | query59.tpl | PASSED | 1672 | PASSED | 39      | PASSED | 272
query59 | query60.tpl | FAILED |      | PASSED | 25      | PASSED | 123
query60 | query61.tpl | PASSED | 184  | FAILED |         | PASSED | 1
query61 | query62.tpl | FAILED |      | PASSED | 10      | PASSED | 19
query62 | query63.tpl | PASSED | 113  | PASSED | 16      | PASSED | 94
query63 | query64.tpl | FAILED |      | PASSED | 443     | PASSED | 787
query64 | query65.tpl | FAILED |      | PASSED | 65      | PASSED | 121
query65 | query66.tpl | PASSED | 357  | PASSED | 37      | PASSED | 66
query66 | query67.tpl | FAILED |      | PASSED | 296     | PASSED | 393
query67 | query68.tpl | PASSED | 169  | PASSED | 31      | PASSED | 245
query68 | query69.tpl | FAILED |      | PASSED | 26      | PASSED | 43
query69 | query70.tpl | FAILED |      | PASSED | 27      | PASSED | 180
query70 | query71.tpl | PASSED | 159  | PASSED | 27      | PASSED | 116
query71 | query72.tpl | FAILED |      | FAILED |         | PASSED | 128
query72 | query73.tpl | PASSED | 109  | PASSED | 15      | PASSED | 56
query73 | query74.tpl | PASSED | 1710 | PASSED | 161     | PASSED | 262
query74 | query75.tpl | PASSED | 825  | PASSED | 121     | PASSED | 313
query75 | query76.tpl | PASSED | 140  | PASSED | 21      | PASSED | 156
query76 | query77.tpl | FAILED |      | FAILED |         | PASSED | 201
query77 | query78.tpl | FAILED |      | PASSED | 540     | PASSED | 876
query78 | query79.tpl | FAILED |      | PASSED | 31      | PASSED | 189
query79 | query80.tpl | FAILED |      | PASSED | 493     | PASSED | 520
query80 | query81.tpl | FAILED |      | PASSED | 24      | FAILED |
query81 | query82.tpl | PASSED | 270  | PASSED | 31      | FAILED |
query82 | query83.tpl | FAILED |      | PASSED | 11      | FAILED |
query83 | query84.tpl | FAILED |      | PASSED | 13      | PASSED | 17
query84 | query85.tpl | FAILED |      | PASSED | 75      | PASSED | 67
query85 | query86.tpl | FAILED |      | PASSED | 10      | PASSED | 27
query86 | query87.tpl | FAILED |      | PASSED | 74      | FAILED |
query87 | query88.tpl | PASSED | 497  | FAILED |         | FAILED |
query88 | query89.tpl | PASSED | 147  | PASSED | 19      | PASSED | 125
query89 | query90.tpl | PASSED | 61   | FAILED |         | FAILED |
query90 | query91.tpl | FAILED |      | PASSED | 8       | PASSED | 5
query91 | query92.tpl | FAILED |      | PASSED | 10      | FAILED |
query92 | query93.tpl | PASSED | 603  | PASSED | 271     | FAILED |
query93 | query94.tpl | FAILED |      | PASSED | 49      | PASSED | 83
query94 | query95.tpl | FAILED |      | PASSED | 153     | PASSED | 227
query95 | query96.tpl | FAILED |      | PASSED | 9       | PASSED | 39
query96 | query97.tpl | PASSED | 256  | PASSED | 74      | PASSED | 214
query97 | query98.tpl | PASSED | 189  | PASSED | 19      | PASSED | 81
query98 | query99.tpl | FAILED |      | PASSED | 14      | PASSED | 24    
