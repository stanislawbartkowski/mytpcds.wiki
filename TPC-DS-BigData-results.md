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

Parquet files, not partitioned.<br/>
Time out: 59m 

| Query | Hive | SparkSQL | BigSQL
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

SparkSQL was executed using *spark-sql* command line, not Spark Thrift server. In the case of many concurrent requests, *spark-sql* is more flexible. Four *yarn* queues were created sharing 1/4 of yarn capacity each to serve four streams in parallel. 
<br>

Stream 1 | Stream 2 | Stream 3 | Stream4 | Hive | SparkSQL | BigSQL |
 | -- | -- | -- | -- | -- | -- | -- |
 query96.tpl | query83.tpl | query56.tpl | query89.tpl | FL FL FL 119 | 65 63 92 78 | 10 11 141 159
 query7.tpl | query32.tpl | query98.tpl | query5.tpl | 116 FL 161 FL | 86 71 232 215 | 251 66 179 210
 query75.tpl | query30.tpl | query59.tpl | query52.tpl | 638 FL 1108 80 | 253 71 131 61 | 340 24 235 128
 query44.tpl | query92.tpl | query24.tpl | query62.tpl | FL FL FL FL | 73 47 913 52 | 149 59 419 12
 query39.tpl | query66.tpl | query88.tpl | query53.tpl | 1131 302 381 138 | 176 89 FL 60 | 80 88 211 61
 query80.tpl | query84.tpl | query2.tpl | query7.tpl | FL FL 818 197 | 760 65 97 72 | 474 17 91 295
 query32.tpl | query98.tpl | query5.tpl | query39.tpl | FL 162 FL 1031 | 60 200 166 152 | 165 159 206 158
 query19.tpl | query58.tpl | query6.tpl | query80.tpl | 111 FL FL FL | 65 85 174 675 | 156 119 111 495
 query25.tpl | query16.tpl | query27.tpl | query63.tpl | 1486 FL FL 103 | 457 184 93 63 | 197 23 273 117
 query78.tpl | query77.tpl | query87.tpl | query72.tpl | FL FL FL FL | 931 FL 149 FL | 1124 171 149 341
 query86.tpl | query40.tpl | query90.tpl | query18.tpl | FL 208 68 FL | 52 143 FL 105 | 65 103 22 49
 query1.tpl | query96.tpl | query83.tpl | query56.tpl | FL FL FL FL | 73 54 48 74 | 24 68 21 348
 query91.tpl | query13.tpl | query91.tpl | query13.tpl | FL TM FL TM | 45 109 52 110 | 7 572 9 655
 query21.tpl | query36.tpl | query28.tpl | query69.tpl | 258 FL 483 FL | 68 103 FL 58 | 15 151 453 49
 query43.tpl | query95.tpl | query68.tpl | query23.tpl | 250 FL 184 FL | 70 305 70 2575 | 111 211 512 1459
 query27.tpl | query63.tpl | query8.tpl | query19.tpl | FL 147 FL 100 | 84 60 58 63 | 367 180 128 104
 query94.tpl | query99.tpl | query76.tpl | query74.tpl | FL FL 109 1099 | 127 53 85 309 | 52 24 208 511
 query45.tpl | query3.tpl | query75.tpl | query30.tpl | FL 132 620 FL | 81 61 229 59 | 45 236 285 27
 query58.tpl | query6.tpl | query80.tpl | query84.tpl | FL FL FL FL | 79 159 718 59 | 136 229 488 11
 query64.tpl | query12.tpl | query1.tpl | query96.tpl | FL 118 FL FL | 811 88 63 50 | 976 42 55 34
 query36.tpl | query28.tpl | query69.tpl | query14.tpl | FL 349 FL FL | 93 FL 61 1432 | 135 467 43 1202
 query33.tpl | query85.tpl | query26.tpl | query10.tpl | FL FL 80 FL | 76 140 62 87 | 313 52 40 52
 query46.tpl | query51.tpl | query11.tpl | query86.tpl | 145 FL 1674 FL | 75 299 432 53 | 517 421 518 19
 query62.tpl | query41.tpl | query17.tpl | query94.tpl | FL FL 1348 FL | 52 35 441 124 | 37 3 290 48
 query16.tpl | query27.tpl | query63.tpl | query8.tpl | FL FL 153 FL | 179 75 63 58 | 34 229 265 62
 query10.tpl | query78.tpl | query77.tpl | query87.tpl | FL FL FL FL | 68 959 FL 156 | 118 1073 424 142
 query63.tpl | query8.tpl | query19.tpl | query58.tpl | 143 FL 91 FL | 71 67 68 76 | 214 91 318 95
 query69.tpl | query14.tpl | query21.tpl | query36.tpl | FL FL 375 FL | 79 FL 66 91 | 24 1225 90 290
 query60.tpl | query50.tpl | query31.tpl | query37.tpl | FL 461 221 619 | 89 181 112 71 | 143 128 111 59
 query59.tpl | query52.tpl | query93.tpl | query4.tpl | 1749 116 430 4573 | 111 61 374 1000 | 263 139 103 1067
 query37.tpl | query81.tpl | query54.tpl | query38.tpl | 962 FL FL FL | 75 85 200 138 | 19 19 247 274
 query98.tpl | query5.tpl | query39.tpl | query66.tpl | 158 FL 1134 275 | 218 178 141 93 | 104 159 128 99
 query85.tpl | query26.tpl | query10.tpl | query78.tpl | FL 115 FL FL | 128 58 70 1065 | 62 49 46 851
 query70.tpl | query57.tpl | query15.tpl | query43.tpl | FL 596 225 157 | 107 111 140 67 | 129 40 25 89
 query67.tpl | query82.tpl | query55.tpl | query22.tpl | FL 767 106 FL | 632 112 51 130 | 1356 43 101 72
 query28.tpl | query69.tpl | query14.tpl | query21.tpl | 335 FL FL 331 | FL 55 1450 54 | 451 27 117 22
 query81.tpl | query54.tpl | query38.tpl | query97.tpl | FL FL FL 165 | 74 243 157 183 | 37 232 200 269
 query97.tpl | query61.tpl | query42.tpl | query47.tpl | 181 167 FL 2714 | 156 FL 61 153 | 310 442 321 302
 query66.tpl | query88.tpl | query53.tpl | query29.tpl | 340 503 133 1968 | 84 FL 60 454 | 43 139 151 857
 query90.tpl | query18.tpl | query45.tpl | query3.tpl | 69 FL FL 161 | FL 99 86 56 | 11 140 58 87
 query17.tpl | query94.tpl | query99.tpl | query76.tpl | 1235 FL FL 189 | 454 112 60 67 | 89 105 19 145
 query47.tpl | query35.tpl | query67.tpl | query82.tpl | 1062 FL FL 798 | 168 129 648 94 | 122 70 725 77
 query95.tpl | query68.tpl | query23.tpl | query46.tpl | FL 119 FL 314 | 336 71 2432 92 | 177 171 159 136
 query92.tpl | query24.tpl | query62.tpl | query41.tpl | FL FL FL FL | 52 938 48 36 | 24 153 40 3
 query3.tpl | query75.tpl | query30.tpl | query59.tpl | 122 720 FL 1308 | 52 288 70 107 | 50 558 23 226
 query51.tpl | query11.tpl | query86.tpl | query40.tpl | FL 1710 FL 320 | 257 428 61 140 | 264 606 40 86
 query35.tpl | query67.tpl | query82.tpl | query55.tpl | FL FL 942 109 | 95 639 107 57 | 60 670 34 77
 query49.tpl | query9.tpl | query25.tpl | query16.tpl | 558 FL 1302 FL | 176 166 414 202 | 263 527 172 25
 query9.tpl | query25.tpl | query16.tpl | query27.tpl | FL 1528 FL FL | 151 457 217 70 | 501 283 40 184
 query31.tpl | query37.tpl | query81.tpl | query54.tpl | 381 592 FL FL | 129 84 72 187 | 133 32 29 290
 query11.tpl | query86.tpl | query40.tpl | query90.tpl | 2012 FL 358 73 | 434 53 141 FL | 622 45 98 22
 query93.tpl | query4.tpl | query44.tpl | query92.tpl | 413 4482 FL FL | 395 1087 83 47 | 152 782 135 79
 query29.tpl | query60.tpl | query50.tpl | query31.tpl | 1787 FL 776 318 | 446 78 188 117 | 73 151 133 206
 query38.tpl | query97.tpl | query61.tpl | query42.tpl | FL 307 246 FL | 152 175 FL 55 | 197 226 3 192
 query22.tpl | query33.tpl | query85.tpl | query26.tpl | FL FL FL 72 | 120 75 131 57 | 38 135 48 63
 query89.tpl | query79.tpl | query73.tpl | query34.tpl | 141 FL 130 88 | 71 82 58 69 | 119 278 75 93
 query15.tpl | query43.tpl | query95.tpl | query68.tpl | 194 138 FL 150 | 128 69 315 81 | 19 125 183 288
 query6.tp l | query80.tpl | query84.tpl | query2.tpl | FL FL FL 726 | 215 681 51 77 | 83 518 12 57
 query52.tpl | query93.tpl | query4.tpl | query44.tpl | 95 362 4243 FL | 65 401 1097 86 | 113 1 966 166
 query50.tpl | query31.tpl | query37.tpl | query81.tpl | 508 530 610 FL | 207 121 71 74 | 100 121 36 49
 query42.tpl | query47.tpl | query35.tpl | query67.tpl | FL 1035 FL FL | 58 152 111 659 | 172 167 54 861
 query41.tpl | query17.tpl | query94.tpl | query99.tpl | FL 1717 FL FL | 42 419 115 66 | 4 309 55 18
 query8.tpl | query19.tpl | query58.tpl | query6.tpl | FL 84 FL FL | 69 86 77 157 | 122 168 121 192
 query12.tpl | query1.tpl | query96.tpl | query83.tpl | 106 FL FL FL | 90 61 51 52 | 47 39 93 27
 query20.tpl | query64.tpl | query12.tpl | query1.tpl | 150 FL 77 FL | 107 666 94 63 | 22 701 54 61
 query88.tpl | query53.tpl | query29.tpl | query60.tpl | 397 100 1179 FL | FL 72 439 85 | 218 262 194 247
 query82.tpl | query55.tpl | query22.tpl | query33.tpl | 1143 107 FL FL | 98 59 128 74 | 82 116 27 112
 query23.tpl | query46.tpl | query51.tpl | query11.tpl | FL 215 FL 1675 | 1804 78 250 351 | 1289 233 271 557
 query14.tpl | query21.tpl | query36.tpl | query28.tpl | FL 285 FL 570 | 1341 52 78 FL | 924 45 289 487
 query57.tpl | query15.tpl | query43.tpl | query95.tpl | 615 154 179 FL | 124 138 55 308 | 54 22 78 244
 query65.tpl | query20.tpl | query64.tpl | query12.tpl | FL 194 FL 122 | 199 114 708 81 | 246 10 852 23
 query71.tpl | query65.tpl | query20.tpl | query64.tpl | 168 FL 122 FL | 94 199 126 754 | 129 210 7 770
 query34.tpl | query70.tpl | query57.tpl | query15.tpl | 118 FL 800 244 | 63 98 123 120 | 210 497 123 18
 query48.tpl | query49.tpl | query9.tpl | query25.tpl | TM 697 FL 1240 | 76 164 138 401 | 471 411 370 158
 query30.tpl | query59.tpl | query52.tpl | query93.tpl | FL 927 95 621 | 60 103 67 379 | 35 175 292 111
 query74.tpl | query48.tpl | query49.tpl | query9.tpl | 1302 TM 451 FL | 312 79 174 155 | 383 258 353 301
 query87.tpl | query72.tpl | query71.tpl | query65.tpl | FL FL 187 FL | 131 FL 76 204 | 213 279 147 400
 query77.tpl | query87.tpl | query72.tpl | query71.tpl | FL FL FL 158 | FL 137 FL 77 | 204 127 305 175
 query73.tpl | query34.tpl | query70.tpl | query57.tpl | 193 134 FL 793 | 63 85 90 96 | 82 56 215 34
 query84.tpl | query2.tpl | query7.tpl | query32.tpl | FL 1343 173 FL | 58 80 103 65 | 12 61 185 56
 query54.tpl | query38.tpl | query97.tpl | query61.tpl | FL FL 287 172 | 160 170 191 FL | 213 146 303 3
 query55.tpl | query22.tpl | query33.tpl | query85.tpl | 172 FL FL FL | 54 122 77 128 | 124 112 241 71
 query56.tpl | query89.tpl | query79.tpl | query73.tpl | FL 178 FL 123 | 96 87 89 81 | 301 262 176 55
 query2.tpl | query7.tpl | query32.tpl | query98.tpl | 1291 171 FL 240 | 83 69 56 195 | 72 197 48 128
 query26.tpl | query10.tpl | query78.tpl | query77.tpl | 122 FL FL FL | 56 79 990 FL | 55 53 941 189
 query40.tpl | query90.tpl | query18.tpl | query45.tpl | 327 65 FL FL | 167 FL 114 85 | 91 23 89 70
 query72.tpl | query71.tpl | query65.tpl | query20.tpl | FL 184 FL 141 | FL 85 210 118 | 441 196 287 11
 query53.tpl | query29.tpl | query60.tpl | query50.tpl | 93 1272 FL 679 | 78 454 88 180 | 148 168 130 172
 query79.tpl | query73.tpl | query34.tpl | query70.tpl | FL 125 89 FL | 85 79 69 109 | 251 64 115 139
 query18.tpl | query45.tpl | query3.tpl | query75.tpl | FL FL 92 692 | 100 87 55 270 | 94 46 169 263
 query13.tpl | query91.tpl | query13.tpl | query91.tpl | TM FL TM FL | 88 53 113 54 | 326 7 336 9
 query24.tpl | query62.tpl | query41.tpl | query17.tpl | FL FL FL 2099 | 944 55 35 402 | 281 21 2 177
 query4.tpl | query44.tpl | query92.tpl | query24.tpl | 4851 FL FL FL | 932 82 49 830 | 1055 159 32 394
 query99.tpl | query76.tpl | query74.tpl | query48.tpl | FL 174 1100 TM | 67 68 339 74 | 18 139 310 136
 query68.tpl | query23.tpl | query46.tpl | query51.tpl | 113 FL 231 FL | 94 2603 86 233 | 370 1495 192 175
 query83.tpl | query56.tpl | query89.tpl | query79.tpl | FL FL 159 FL | 58 92 74 73 | 22 63 172 176
 query61.tpl | query42.tpl | query47.tpl | query35.tpl | 173 FL 1166 FL | FL 56 163 99 | 3 97 332 67
 query5.tpl | query39.tpl | query66.tpl | query88.tpl | FL 1235 309 334 | 170 172 73 FL | 172 161 48 171
 query76.tpl | query74.tpl | query48.tpl | query49.tpl | 103 1010 TM 400 | 85 307 73 155 | 109 407 62 335 

****
ORC files, not partitioned.<br/>
Time out: 59m 

| Query | Hive | SparkSQL | BigSQL
 | -- | -- | -- | -- |
 | query96.tpl| FAILED| 71 | 18
 | query7.tpl| 66| 315| 65
 | query75.tpl| 303 | 559| 85
 | query44.tpl| FAILED| 350| 44
 | query39.tpl| 149 | 304| 16
 | query80.tpl| FAILED| 894| 124
 | query32.tpl| FAILED| 161| 14
 | query19.tpl| 60| 159| 25
 | query25.tpl| 242 | 523| 33
 | query78.tpl| FAILED| 1008 | 191
 | query86.tpl| FAILED| 69 | 9
 | query1.tpl| FAILED| 69 | 5
 | query91.tpl| FAILED| 42 | 1
 | query21.tpl| 54| 105| 4
 | query43.tpl| 92| 173| 20
 | query27.tpl| FAILED| 275| 53
 | query94.tpl| FAILED| 149| 14
 | query45.tpl| FAILED| 66 | 8
 | query58.tpl| FAILED| 228| 27
 | query64.tpl| FAILED| 847| 174
 | query36.tpl| FAILED| 248| 43
 | query33.tpl| FAILED| 240| 31
 | query46.tpl| 75| 236| 42
 | query62.tpl| FAILED| 55 | 5
 | query16.tpl| FAILED| 269| 5
 | query10.tpl| FAILED| 118| 10
 | query63.tpl| 61| 159| 27
 | query69.tpl| FAILED| 111| 10
 | query60.tpl| FAILED| 242| 31
 | query59.tpl| 366 | 159| 62
 | query37.tpl| 491 | 113| 5
 | query98.tpl| 85| 144| 22
 | query85.tpl| FAILED| 158| 13
 | query70.tpl| FAILED| 321| 46
 | query67.tpl| FAILED| 979| 135
 | query28.tpl| 123 | FAILED | 270
 | query81.tpl| FAILED| 73 | 6
 | query97.tpl| 106 | 178| 45
 | query66.tpl| 70| 187| 17
 | query90.tpl| 48| FAILED | 5
 | query17.tpl| 181 | 425| 33
 | query47.tpl| 159 | 203| 48
 | query95.tpl| FAILED| 318| 47
 | query92.tpl| FAILED| 94 | 11
 | query3.tpl| 62| 137| 20
 | query51.tpl| FAILED| 297| 52
 | query35.tpl| FAILED| 120| 15
 | query49.tpl| 161 | 588| 59
 | query9.tpl| FAILED| 1275 | 181
 | query31.tpl| 108 | 548| 31
 | query11.tpl| 235 | 472| 126
 | query93.tpl| 170 | 357| 32
 | query29.tpl| 182 | 395| 20
 | query38.tpl| FAILED| 148| 39
 | query22.tpl| FAILED| 166| 14
 | query89.tpl| 59| 153| 29
 | query15.tpl| 78| 136| 3
 | query6.tpl| FAILED| 157| 14 
 | query52.tpl| 56| 141| 21
 | query50.tpl| 133 | 217| 60
 | query42.tpl| FAILED| 173| 21
 | query41.tpl| FAILED| 32 | 0
 | query8.tpl| FAILED| 152| 22
 | query12.tpl| 58| 59 | 6
 | query20.tpl| 60| 119| 2
 | query88.tpl| 70| FAILED | FAILED
 | query82.tpl| 545 | 146| 23
 | query23.tpl| FAILED| 2472 | 362
 | query14.tpl| FAILED| FAILED | FAILED
 | query57.tpl| 106 | 130| 32
 | query65.tpl| FAILED| 419| 53
 | query71.tpl| 76| 299| 31
 | query34.tpl| 64| 94 | 12
 | query48.tpl| TIMEOUT | 254| 47
 | query30.tpl| FAILED| 65 | 4
 | query74.tpl| 196 | 385| 86
 | query87.tpl| FAILED| 162| 40
 | query77.tpl| FAILED| FAILED | 53
 | query73.tpl| 54| 121| 10
 | query84.tpl| FAILED| 46 | 2
 | query54.tpl| FAILED| 246| 50
 | query55.tpl| 56| 151| 21
 | query56.tpl| FAILED| 250| 29
 | query2.tpl| 265 | 189| 26
 | query26.tpl| 57| 162| 12
 | query40.tpl| 126 | 172| 17
 | query72.tpl| FAILED| FAILED | 74
 | query53.tpl| 63| 166| 25
 | query79.tpl| FAILED| 255| 42
 | query18.tpl| FAILED| 208| 20
 | query13.tpl| TIMEOUT | 424| 76
 | query24.tpl| FAILED| 1035 | 57
 | query4.tpl| 542 | 1627 | 240
 | query99.tpl| FAILED| 67 | 7
 | query68.tpl| 76| 340| 56
 | query83.tpl| FAILED| 50 | 3
 | query61.tpl| 82| FAILED | 51
 | query5.tpl| FAILED| 482| 65
 | query76.tpl| 69| 279| 40 

ORC files, not partitioned.<br/>
Time out: 4h 

Data set : 100 GB 
* ./dsdgen -dir ../work/data -sc 100

Stream 1 | Stream 2 | Stream 3 | Stream4 | Hive | SparkSQL | BigSQL |
 | -- | -- | -- | -- | -- | -- | -- |
 query96.tpl | query83.tpl | query56.tpl | query89.tpl | | 121 74 318 169    
 query7.tpl | query32.tpl | query98.tpl | query5.tpl || 346 228 187 549      
 query75.tpl | query30.tpl | query59.tpl | query52.tpl | | 635 86 211 161    
 query44.tpl | query92.tpl | query24.tpl | query62.tpl | | 446 107 1349 64   
 query39.tpl | query66.tpl | query88.tpl | query53.tpl | | 371 230 FL 172    
 query80.tpl | query84.tpl | query2.tpl | query7.tpl | | 1221 63 159 328     
 query32.tpl | query98.tpl | query5.tpl | query39.tpl | | 180 171 647 391    
 query19.tpl | query58.tpl | query6.tpl | query80.tpl | | 193 318 204 1258   
 query25.tpl | query16.tpl | query27.tpl | query63.tpl | | 653 399 368 187   
 query78.tpl | query77.tpl | query87.tpl | query72.tpl | | 1353 FL 204 FL    
 query86.tpl | query40.tpl | query90.tpl | query18.tpl | | 90 204 FL 247     
 query1.tpl | query96.tpl | query83.tpl | query56.tpl | | 109 97 63 319      
 query91.tpl | query13.tpl | query91.tpl | query13.tpl | | 63 572 53 495     
 query21.tpl | query36.tpl | query28.tpl | query69.tpl | | 148 308 FL 128    
 query43.tpl | query95.tpl | query68.tpl | query23.tpl | | 157 374 390 3654  
 query27.tpl | query63.tpl | query8.tpl | query19.tpl | | 335 177 181 203    
 query94.tpl | query99.tpl | query76.tpl | query74.tpl | | 212 82 359 519    
 query45.tpl | query3.tpl | query75.tpl | query30.tpl | | 87 162 678 89      
 query58.tpl | query6.tpl | query80.tpl | query84.tpl | | 342267 1257 65     
 query64.tpl | query12.tpl | query1.tpl | query96.tpl | | 106 898 93 102     
 query36.tpl | query28.tpl | query69.tpl | query14.tpl | | 295 FL 149 FL     
 query33.tpl | query85.tpl | query26.tpl | query10.tpl | | 324 212 229 144   
 query46.tpl | query51.tpl | query11.tpl | query86.tpl | | 284 369 593 107   
 query62.tpl | query41.tpl | query17.tpl | query94.tpl | | 70 45 547 214     
 query16.tpl | query27.tpl | query63.tpl | query8.tpl | | 338 390 182 181    
 query10.tpl | query78.tpl | query77.tpl | query87.tpl | | 138 1422 FL 237   
 query63.tpl | query8.tpl | query19.tpl | query58.tpl | | 183197 185 312     
 query69.tpl | query14.tpl | query21.tpl | query36.tpl | | 151 FL 137 299    
 query60.tpl | query50.tpl | query31.tpl | query37.tpl | | 286 235 517 142   
 query59.tpl | query52.tpl | query93.tpl | query4.tpl | | 196 179 511 1600   
 query37.tpl | query81.tpl | query54.tpl | query38.tpl | | 136 89 259 191    
 query98.tpl | query5.tpl | query39.tpl | query66.tpl | | 157672 411 225     
 query85.tpl | query26.tpl | query10.tpl | query78.tpl | | 194 182 156 1479  
 query70.tpl | query57.tpl | query15.tpl | query43.tpl | | 395 191 131 182   
 query67.tpl | query82.tpl | query55.tpl | query22.tpl | | 138 1751 166 234  
 query28.tpl | query69.tpl | query14.tpl | query21.tpl | | FAI 130LED FL 152 
 query81.tpl | query54.tpl | query38.tpl | query97.tpl | | 102 256 207 223   
 query97.tpl | query61.tpl | query42.tpl | query47.tpl | | 232 FL 175 285    
 query66.tpl | query88.tpl | query53.tpl | query29.tpl | | 232 FL 207 530    
 query90.tpl | query18.tpl | query45.tpl | query3.tpl | | FAI 268LED 93 165  
 query17.tpl | query94.tpl | query99.tpl | query76.tpl | | 487 186 104 350   
 query47.tpl | query35.tpl | query67.tpl | query82.tpl | | 316 193 1528 191  
 query95.tpl | query68.tpl | query23.tpl | query46.tpl | | 367 393 3635 299  
 query92.tpl | query24.tpl | query62.tpl | query41.tpl | | 115 1174 70 43    
 query3.tpl | query75.tpl | query30.tpl | query59.tpl || 181 637 85 203      
 query51.tpl | query11.tpl | query86.tpl | query40.tpl | | 368 613 84 233    
 query35.tpl | query67.tpl | query82.tpl | query55.tpl | | 167 1391 179 172  
 query49.tpl | query9.tpl | query25.tpl | query16.tpl | | 6301275 675 346    
 query9.tpl | query25.tpl | query16.tpl | query27.tpl || 1399 631 322 330    
 query31.tpl | query37.tpl | query81.tpl | query54.tpl | | 539 140 93 261    
 query11.tpl | query86.tpl | query40.tpl | query90.tpl | | 574 105 215 FL    
 query93.tpl | query4.tpl | query44.tpl | query92.tpl | | 4971778 485 123    
 query29.tpl | query60.tpl | query50.tpl | query31.tpl | | 555 298 227 611   
 query38.tpl | query97.tpl | query61.tpl | query42.tpl | | 190 228 FL 161    
 query22.tpl | query33.tpl | query85.tpl | query26.tpl | | 227 279 199 189   
 query89.tpl | query79.tpl | query73.tpl | query34.tpl | | 162 279 141 146   
 query15.tpl | query43.tpl | query95.tpl | query68.tpl | | 136 184 405 374   
 query6.tp l | query80.tpl | query84.tpl | query2.tpl || 194 1245 60 211     
 query52.tpl | query93.tpl | query4.tpl | query44.tpl | | 175 461 1781 418   
 query50.tpl | query31.tpl | query37.tpl | query81.tpl | | 235 523 142 88    
 query42.tpl | query47.tpl | query35.tpl | query67.tpl | | 175 260 149 1543  
 query41.tpl | query17.tpl | query94.tpl | query99.tpl | | 41 626 230 80     
 query8.tpl | query19.tpl | query58.tpl | query6.tpl || 180 217 316 249      
 query12.tpl | query1.tpl | query96.tpl | query83.tpl | | 92 85 129 61       
 query20.tpl | query64.tpl | query12.tpl | query1.tpl | | 130 1042 68 97     
 query88.tpl | query53.tpl | query29.tpl | query60.tpl | | FAI 167LED 481 289
 query82.tpl | query55.tpl | query22.tpl | query33.tpl | | 186 163 210 321   
 query23.tpl | query46.tpl | query51.tpl | query11.tpl | | 358 2888 368 571  
 query14.tpl | query21.tpl | query36.tpl | query28.tpl | | FAI 144LED 311 FL 
 query57.tpl | query15.tpl | query43.tpl | query95.tpl | | 173 136 182 370   
 query65.tpl | query20.tpl | query64.tpl | query12.tpl | | 441 121 1202 85   
 query71.tpl | query65.tpl | query20.tpl | query64.tpl | | 350 430 140 1081  
 query34.tpl | query70.tpl | query57.tpl | query15.tpl | | 112 308 175 126   
 query48.tpl | query49.tpl | query9.tpl | query25.tpl | | 300 568 1226 671   
 query30.tpl | query59.tpl | query52.tpl | query93.tpl | | 83 239 174 454    
 query74.tpl | query48.tpl | query49.tpl | query9.tpl | | 468 289 677 1365   
 query87.tpl | query72.tpl | query71.tpl | query65.tpl | | 215 FL 266 426    
 query77.tpl | query87.tpl | query72.tpl | query71.tpl | | FL 200 FL 376     
 query73.tpl | query34.tpl | query70.tpl | query57.tpl | | 142 109 314 192   
 query84.tpl | query2.tpl | query7.tpl | query32.tpl | | | 58 160 374 176    
 query54.tpl | query38.tpl | query97.tpl | query61.tpl | | 297 206 266 FL    
 query55.tpl | query22.tpl | query33.tpl | query85.tpl | | 198 207 338 226   
 query56.tpl | query89.tpl | query79.tpl | query73.tpl | | 276 198 275 107   
 query2.tpl | query7.tpl | query32.tpl | query98.tpl | | | 156329 183 186    
 query26.tpl | query10.tpl | query78.tpl | query77.tpl | | 190 173 1457 FL   
 query40.tpl | query90.tpl | query18.tpl | query45.tpl | | 227 FL 274 98     
 query72.tpl | query71.tpl | query65.tpl | query20.tpl | | FL 342 407 99     
 query53.tpl | query29.tpl | query60.tpl | query50.tpl | | 181 576 358 270   
 query79.tpl | query73.tpl | query34.tpl | query70.tpl | | 311 147 104 329   
 query18.tpl | query45.tpl | query3.tpl | query75.tpl | | 244 103 186 598    
 query13.tpl | query91.tpl | query13.tpl | query91.tpl | | 490 56 493 61     
 query24.tpl | query62.tpl | query41.tpl | query17.tpl | | 126 610 42 504    
 query4.tpl | query44.tpl | query92.tpl | query24.tpl | | 166 4745 145 1392  
 query99.tpl | query76.tpl | query74.tpl | query48.tpl | | 86 266 466 289    
 query68.tpl | query23.tpl | query46.tpl | query51.tpl | | 444 4011 327 358  
 query83.tpl | query56.tpl | query89.tpl | query79.tpl | | 60 286 153 285    
 query61.tpl | query42.tpl | query47.tpl | query35.tpl | | FL 164 301 179    
 query5.tpl | query39.tpl | query66.tpl | query88.tpl | | 643 459 274 FL     
 query76.tpl | query74.tpl | query48.tpl | query49.tpl | | 271 458 300 651   
