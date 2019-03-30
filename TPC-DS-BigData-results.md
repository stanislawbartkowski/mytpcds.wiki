## Environment description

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

One remark: Some BigSQL queries failed. The reason is not unsupported syntax but the tiny environment. The solution depends on the cluster size. I the test environment, I allowed BigSQL to use all available memory
> db2 UPDATE dbm CONFIGURATION USING INSTANCE_MEMORY AUTOMATIC<br>
> db2 update db cfg for BIGSQL using APPLHEAPSZ automatic<br>

After the test, the configuration should be restored to default, otherwise, BigSQL would eat up all cluster resources. 
```
/tmp/mytpcds/bigsqlqueries0/query87 started ...
** CLI error in fetching next query result row:
(-954): [IBM][CLI Driver][DB2/LINUXX8664] SQL0954C  Not enough storage is available in the application heap to process the statement.  SQLSTATE=57011
```
***

Parquet files, not partitioned.<br/>
Time out: 59m 

| Query result | Hive | SparkSQL | BigSQL
 | -- | -- | -- | -- |
 | query96.tpl | FAILED  |  41  | 17
 | query7.tpl |  76     |  49   | 83
 | query75.tpl |  380    |  94  | 113
 | query44.tpl | FAILED  |  36   | 49
 | query39.tpl |  346    |  75   | 20
 | query80.tpl | FAILED  |  611  | 206
 | query32.tpl | FAILED  |  30   | 15
 | query19.tpl |  75     |  48   | 30
 | query25.tpl |  942    |  568  | 49
 | query78.tpl | FAILED  |  875  | 283
 | query86.tpl | FAILED  |  30   | 8
 | query1.tpl | FAILED  |  47   | 7
 | query91.tpl | FAILED  |  27   | 2
 | query21.tpl |  100    |  24   | 5
 | query43.tpl |  90     |  29   | 21
 | query27.tpl | FAILED  |  42   | 61
 | query94.tpl | FAILED  |  108  | 15
 | query45.tpl | FAILED  |  66   | 9
 | query58.tpl | FAILED  |  47   | 32
 | query64.tpl | FAILED  |  735  | 239
 | query36.tpl | FAILED  |  43   | 47
 | query33.tpl | FAILED  |  45   | 38
 | query46.tpl |  88     |  53   | 55
 | query62.tpl | FAILED  |  24   | 5
 | query16.tpl | FAILED  |  190  | 8
 | query10.tpl | FAILED  | FAILED | 12
 | query63.tpl |  65     |  35   | 29
 | query69.tpl | FAILED  | FAILED | 12
 | query60.tpl | FAILED  |  40   | 40
 | query59.tpl |  340    |  54   | 57
 | query37.tpl |  500    |  34   | 6
 | query98.tpl |  101    |  186  | 25
 | query85.tpl | FAILED  | FAILED | 16
 | query70.tpl | FAILED  |  34   | 50
 | query67.tpl | FAILED  |  217  | 139
 | query28.tpl |  139    | FAILED | 277
 | query81.tpl | FAILED  |  34   | 6
 | query97.tpl |  111    |  66   | 59
 | query66.tpl |  118    |  35   | 19
 | query90.tpl |  59     | FAILED | 6
 | query17.tpl |  985    |  125  | 30
 | query47.tpl |  358    |  53   | 51
 | query95.tpl | FAILED  |  140  | TIMEOUT
 | query92.tpl | FAILED  |  20   | 17
 | query3.tpl |  64     |  17   | 23
 | query51.tpl | FAILED  |  78   | 59
 | query35.tpl | FAILED  | FAILED | 17
 | query49.tpl |  266    |  61   | 94
 | query9.tpl | FAILED  |  42   | 177
 | query31.tpl |  112    |  43   | 30
 | query11.tpl |  553    |  236  | 118
 | query93.tpl |  227    |  455  | 37
 | query29.tpl |  973    |  523  | 29
 | query38.tpl | FAILED  |  45   | 43
 | query22.tpl | FAILED  |  49   | 31
 | query89.tpl |  95     |  21   | 29
 | query15.tpl |  81     |  35   | 6
 | query6.tpl | FAILED  |  63   | 16
 | query52.tpl |  62     |  18   | 24
 | query50.tpl |  259    |  139  | 26
 | query42.tpl | FAILED  |  17   | 24
 | query41.tpl | FAILED  |  14   | 1
 | query8.tpl | FAILED  |  22   | 22
 | query12.tpl |  70     |  27   | 8
 | query20.tpl |  73     |  33   | 2
 | query88.tpl |  139    | FAILED | 77
 | query82.tpl |  564    |  29   | 10
 | query23.tpl | FAILED  | FAILED | 360
 | query14.tpl | FAILED  |  555  | 481
 | query57.tpl |  219    |  60   | 18
 | query65.tpl | FAILED  |  57   | 57
 | query71.tpl |  79     |  33   | 35
 | query34.tpl |  69     |  29   | 16
 | query48.tpl | TIMEOUT |  42   | 51
 | query30.tpl | FAILED  |  31   | 5
 | query74.tpl |  351    |  103  | 79
 | query87.tpl | FAILED  |  54   | 47
 | query77.tpl | FAILED  | FAILED | 59
 | query73.tpl |  64     |  22   | 14
 | query84.tpl | FAILED  |  24   | 2
 | query54.tpl | FAILED  |  56   | 58
 | query55.tpl |  62     |  21   | 24
 | query56.tpl | FAILED  |  34   | 36
 | query2.tpl |  259    |  29   | 28
 | query26.tpl |  67     |  24   | 17
 | query40.tpl |  125    |  68   | 20
 | query72.tpl | FAILED  | FAILED | 102
 | query53.tpl |  66     |  45   | 29
 | query79.tpl | FAILED  |  55   | 50
 | query18.tpl | FAILED  |  95   | 19
 | query13.tpl | TIMEOUT | FAILED | 80
 | query24.tpl | FAILED  |  398  | 64
 | query4.tpl |  1360   |  463  | 276
 | query99.tpl | FAILED  |  26   | 9
 | query68.tpl |  85     |  31   | 64
 | query83.tpl | FAILED  |  20   | 3
 | query61.tpl |  93     | FAILED | 64
 | query5.tpl | FAILED  |  63   | 70
 | query76.tpl |  67     |  22   | 48                         

## Throughput test

Parquet files, not partitioned.<br/>
Time out: 4h 

Data set : 100 GB 
* ./dsdgen -dir ../work/data -sc 100

The queries are generated using scaling factor 3. The limitation was enforced by BigSQL which was unable to run 4 streams in parallel in tiny environment.<br>
For BigSQL test, the BigSQL configuration was modified to win more space,
>db2 autoconfigure using mem_percent 50 workload_type complex is_populated no apply db and dbm<br>
>db2 UPDATE DATABASE CONFIGURATION FOR bigsql USING APPLHEAPSZ 1024000<br>

When a test is completed, fall back to default configuration.

SparkSQL was executed using *spark-sql* command line, not Spark Thrift server. In the case of many concurrent requests, *spark-sql* is more flexible. Three *yarn* queues were created sharing 1/3 of yarn capacity each to serve three streams in parallel. 
<br>

Stream 1 | Stream 2 | Stream 3 | IBM BigSQL | Hive | SparkSQL
 | -- | -- | -- | -- | -- | -- |
 query96.tpl | query83.tpl | query56.tpl| 38 10 74 | FAIL FAIL FAIL | 45 52 81
 query7.tpl | query32.tpl | query98.tpl |111 41 51 | 121 FAIL 171 | 75 52 187
 query75.tpl | query30.tpl | query59.tpl| 180 11 47 | 871 FAIL 1180 | 241 59 108
 query44.tpl | query92.tpl | query24.tpl| 95 30 143 | FAIL FAIL FAIL | 70 46 720
 query39.tpl | query66.tpl | query88.tpl| 75 27 83 | 1139 362 455 | 130 81 FAIL
 query80.tpl | query84.tpl | query2.tpl | 157 6 39 | FAIL FAIL 1143 | 645 53 87
 query32.tpl | query98.tpl | query5.tpl | 27 53 102 | FAIL 637 FAIL | 55 186 178
 query19.tpl | query58.tpl | query6.tpl | 76 49 69 | 312 FAIL FAIL | 66 88 169
 query25.tpl | query16.tpl | query27.tpl| 98 8 121 | 1789 FAIL FAIL | 422 190 77
 query78.tpl | query77.tpl | query87.tpl| 456 71 53 | FAIL FAIL FAIL | 903 FAIL 143 
 query86.tpl | query40.tpl | query90.tpl| 47 69 8 | FAIL 379 147 | 51 130 FAIL
 query1.tpl | query96.tpl | query83.tpl |31 31 6 | FAIL FAIL FAIL| 66 49 51
 query91.tpl | query13.tpl | query91.tpl| 3 181 3 | FAIL TIME FAIL | 48 89 46
 query21.tpl | query36.tpl | query28.tpl| 12 91 259 | 374 FAIL 1239 | 55 80 FAIL
 query43.tpl | query95.tpl | query68.tpl| 43 132 97 | 682 FAIL 176 | 64 338 79
 query27.tpl | query63.tpl | query8.tpl | 83 215 113 | FAIL 417 FAIL | 75 62 63
 query94.tpl | query99.tpl | query76.tpl| 27 21 115 | FAIL FAIL 141 | 111 57 71
 query45.tpl | query3.tpl | query75.tpl | 22 60 168 | FAIL 371 680 | 77 53 247
 query58.tpl | query6.tpl | query80.tpl | 83 43 189 | FAIL FAIL FAIL | 87 202 707
 query64.tpl | query12.tpl | query1.tpl | 280 15 16 | FAIL 259 FAIL | 688 80 61
 query36.tpl | query28.tpl | query69.tpl| 52 218 2 | FAIL 415 FAIL | 82 FAIL 67
 query33.tpl | query85.tpl | query26.tpl| 103 24 22 | FAIL FAIL 81 | 83 170 58
 query46.tpl | query51.tpl | query11.tpl| 150 117 228 | 158 FAIL 2044 | 80 235 355
 query62.tpl | query41.tpl | query17.tpl| 16 2 150 | FAIL FAIL 1944 | 44 40 407
 query16.tpl | query27.tpl | query63.tpl| 20 126 94 | FAIL FAIL 357 | 178 79 60
 query10.tpl | query78.tpl | query77.tpl| 35 324 101 | FAIL FAIL FAIL | 74 952 FAIL
 query63.tpl | query8.tpl | query19.tpl | 71 42 50 | 309 FAIL 189 | 61 64 60
 query69.tpl | query14.tpl | query21.tpl| 16 371 13 | FAIL FAIL 562 | 93 1333 49
 query60.tpl | query50.tpl | query31.tpl| 61 57 44 | FAIL 534 242 | 75 180 114
 query59.tpl | query52.tpl | query93.tpl| 62 48 83 | 2340 262 461 | 101 50 340
 query37.tpl | query81.tpl | query54.tpl| 19 11 126 | 1495 FAIL FAIL | 69 64 157
 query98.tpl | query5.tpl | query39.tpl| 43 72 38 | 172 FAIL 2186 | 183159 161
 query85.tpl | query26.tpl | query10.tpl| 30 14 17 | FAIL 248 FAIL | FAIL 56 76
 query70.tpl | query57.tpl | query15.tpl| 57 27 11 | FAIL 636 592 | 87 112 107
 query67.tpl | query82.tpl | query55.tpl| 252 22 36 | FAIL 1225 115 | 610 89 53
 query28.tpl | query69.tpl | query14.tpl| 224 1 FAIL| 375 FAIL FAIL | FAIL 59 FAIL
 query81.tpl | query54.tpl | query38.tpl| 18 189 FAIL| FAIL FAIL FAIL | 79 161 137
 query97.tpl | query61.tpl | query42.tpl| 93 4 FAIL | 218 214 FAIL | 160 FAIL 48
 query66.tpl | query88.tpl | query53.tpl| 22 FAIL 61 | 480L 387 112 | 76 FAIL 56
 query90.tpl | query18.tpl | query45.tpl| 8 40 28 | 141 FAIL FAIL | FAIL 97 76
 query17.tpl | query94.tpl | query99.tpl| 44 21 18 | 1366 FAIL FAIL | 427 110 55
 query47.tpl | query35.tpl | query67.tpl| 102 50 397 | 1572 FAIL FAIL | 169 FAIL 594 
 query95.tpl | query68.tpl | query23.tpl| 76 221 724 | FAIL 377 FAIL | 316 76 FAIL
 query92.tpl | query24.tpl | query62.tpl| 30 96 46 | FAIL FAIL FAIL | 51 735 50
 query3.tpl | query75.tpl | query30.tpl|38 201 34 | 101 732 FAIL| 57 239 58
 query51.tpl | query11.tpl | query86.tpl| 77 180 46 | FAIL 2337 FAIL | 230 357 48
 query35.tpl | query67.tpl | query82.tpl| 37 410 25 | FAIL FAIL 1126 | FAIL 585 110 
 query49.tpl | query9.tpl | query25.tpl| 152 151 62 | 463 FAIL 1670 | 171 141 407
 query9.tpl | query25.tpl | query16.tpl|134 64 14 | FAIL 1848 FAIL| 137 415 186
 query31.tpl | query37.tpl | query81.tpl| 29 11 20 | 834 681 FAIL | 133 81 67
 query11.tpl | query86.tpl | query40.tpl| 264 11 75 | 2255 FAIL 327 | 381 57 151
 query93.tpl | query4.tpl | query44.tpl| 47 363 87 | 391 5093 FAIL | 3611052 76
 query29.tpl | query60.tpl | query50.tpl| 130 64 39 | 1515 FAIL 693 | 402 81 182
 query38.tpl | query97.tpl | query61.tpl| 64 123 80 | FAIL 325 220 | 162 164 FAIL
 query22.tpl | query33.tpl | query85.tpl| 34 100 23 | FAIL FAIL FAIL | 131 73 186
 query89.tpl | query79.tpl | query73.tpl| 60 FAIL 21 | 473 FAIL 96 | 63 81 57
 query15.tpl | query43.tpl | query95.tpl| 9 FAIL 14 | 2252 180 FAIL | 130 57 334
 query6.tp l | query80.tpl | query84.tpl| 35 FAIL 4 | FAIL FAIL FAIL| 225 729 53
 query52.tpl | query93.tpl | query4.tpl | 54 112 269 | 149 302 5264 | 52 358 985
 query50.tpl | query31.tpl | query37.tpl| 55 47 FAIL| 709 1021 1068 | 170 118 70
 query42.tpl | query47.tpl | query35.tpl| 32 68 FAIL| FAIL 5358 FAIL | 54 152 FAIL
 query41.tpl | query17.tpl | query94.tpl| 2 122 34 | FAIL 2750 FAIL | 37 419 113
 query8.tpl | query19.tpl | query58.tpl|64 209 27 | FAIL 339 FAIL| 68 75 81
 query12.tpl | query1.tpl | query96.tpl| 26 29 9 | 73 FAIL FAIL | 78 62 43
 query20.tpl | query64.tpl | query12.tpl| 7 292 5 | 348 FAIL 126 | 123 727 82
 query88.tpl | query53.tpl | query29.tpl| 76 54 25 | 647 318 1328 | FAIL 54 400
 query82.tpl | query55.tpl | query22.tpl| FAIL 49 10 | 1973 243 FAIL | 96 65 183
 query23.tpl | query46.tpl | query51.tpl| FAIL 90 46 | FAIL 168 FAIL | FAIL 72 243
 query14.tpl | query21.tpl | query36.tpl| 511 11 39 | FAIL 415 FAIL | 135 561 76
 query57.tpl | query15.tpl | query43.tpl| 25 12 69 | 670 565 209 | 113 106 56
 query65.tpl | query20.tpl | query64.tpl| 134 2 245 | FAIL 211 FAIL | 177 112 697
 query71.tpl | query65.tpl | query20.tpl| 55 124 8 | 131 FAIL 132 | 79 185 105
 query34.tpl | query70.tpl | query57.tpl| 36 57 39 | 184 FAIL 756 | 62 81 107
 query48.tpl | query49.tpl | query9.tpl | 76 121 189 | TIME 461 FAIL | 77 166 133
 query30.tpl | query59.tpl | query52.tpl| 10 49 84 | FAIL 2607 276 | 62 98 51
 query74.tpl | query48.tpl | query49.tpl| 150 84 151 | 1918 TIME 1770 | 325 72 158
 query87.tpl | query72.tpl | query71.tpl| 66 761 57 | FAIL FAIL 513 | 135 FAIL 73
 query77.tpl | query87.tpl | query72.tpl| 76 84 191 | FAIL FAIL FAIL | FAIL 130 FAIL 
 query73.tpl | query34.tpl | query70.tpl| 36 54 70 | 170 320 FAIL | 60 66 80
 query84.tpl | query2.tpl | query7.tpl | 6 43 92 | FAIL 3917 445 | 48 79 69
 query54.tpl | query38.tpl | query97.tpl| 192 67 99 | FAIL FAIL 809 | 159 125 155
 query55.tpl | query22.tpl | query33.tpl| 53 22 80 | 111 FAIL FAIL | 50 121 71
 query56.tpl | query89.tpl | query79.tpl| 62 47 75 | FAIL 191 FAIL | 74 58 73
 query2.tpl | query7.tpl | query32.tpl|35 115 23 | 921 177 FAIL| 73 68 49
 query26.tpl | query10.tpl | query78.tpl| 11 22 289 | 123 FAIL FAIL | 53 65 971
 query40.tpl | query90.tpl | query18.tpl| 43 11 23 | 458 139 FAIL | 131 FAIL 96
 query72.tpl | query71.tpl | query65.tpl| 749 63 171 | FAIL 129 FAIL | FAIL 82 192
 query53.tpl | query29.tpl | query60.tpl| 53 46 82 | 370 1328 FAIL | 64 422 71
 query79.tpl | query73.tpl | query34.tpl| 89 17 56 | FAIL 89 133 | 71 58 65
 query18.tpl | query45.tpl | query3.tpl | 27 15 69 | FAIL FAIL 169 | 98 74 56
 query13.tpl | query91.tpl | query13.tpl| 121 3 174 | TIME FAIL TIME | 86 49 82
 query24.tpl | query62.tpl | query41.tpl| 81 8 3 | FAIL FAIL FAIL | 730 47 41
 query4.tpl | query44.tpl | query92.tpl|263 41 26 | 6962 FAIL FAIL| 954 73 50
 query99.tpl | query76.tpl | query74.tpl| 8 87 133 | FAIL 119 1786 | 53 66 298
 query68.tpl | query23.tpl | query46.tpl| 44 481 89 | 175 FAIL 572 | 71 FAIL 74
 query83.tpl | query56.tpl | query89.tpl| 3 28 56 | FAIL FAIL 590 | 46 73 65
 query61.tpl | query42.tpl | query47.tpl| 94 14 70 | 256 FAIL 6151 | FAIL 48 142
 query5.tpl | query39.tpl | query66.tpl|59 22 28 | FAIL 909 1340| 158 144 79
 query76.tpl | query74.tpl | query48.tpl| 36 44 91 | 176 1204 TIME | 62 285 72

