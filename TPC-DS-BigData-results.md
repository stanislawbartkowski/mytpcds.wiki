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

<tablelabel table="1"/>

| Query | Hive 2.1 | SparkSQL 2.3 | BigSQL 5.0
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


![table 1](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_1.png)

![table 1](https://github.com/stanislawbartkowski/mytpcds/blob/master/img/Figure_2.png)
## Throughput test

Parquet files, not partitioned.<br/>
Time out: 4h 

Data set : 100 GB 
* ./dsdgen -dir ../work/data -sc 100

SparkSQL was executed using *spark-sql* command line, not Spark Thrift server. In the case of many concurrent requests, *spark-sql* is more flexible. Four *yarn* queues were created sharing 1/4 of yarn capacity each to serve four streams in parallel. 
<br>

Stream 1 | 2 | 3 | 4 | Hive | SparkSQL | BigSQL |
 | -- | -- | -- | -- | -- | -- | -- |
 qr96.tpl | qr83.tpl | qr56.tpl | qr89.tpl | FL FL FL 119 | 65 63 92 78 | 10 11 141 159
 qr7.tpl | qr32.tpl | qr98.tpl | qr5.tpl | 116 FL 161 FL | 86 71 232 215 | 251 66 179 210
 qr75.tpl | qr30.tpl | qr59.tpl | qr52.tpl | 638 FL 1108 80 | 253 71 131 61 | 340 24 235 128
 qr44.tpl | qr92.tpl | qr24.tpl | qr62.tpl | FL FL FL FL | 73 47 913 52 | 149 59 419 12
 qr39.tpl | qr66.tpl | qr88.tpl | qr53.tpl | 1131 302 381 138 | 176 89 FL 60 | 80 88 211 61
 qr80.tpl | qr84.tpl | qr2.tpl | qr7.tpl | FL FL 818 197 | 760 65 97 72 | 474 17 91 295
 qr32.tpl | qr98.tpl | qr5.tpl | qr39.tpl | FL 162 FL 1031 | 60 200 166 152 | 165 159 206 158
 qr19.tpl | qr58.tpl | qr6.tpl | qr80.tpl | 111 FL FL FL | 65 85 174 675 | 156 119 111 495
 qr25.tpl | qr16.tpl | qr27.tpl | qr63.tpl | 1486 FL FL 103 | 457 184 93 63 | 197 23 273 117
 qr78.tpl | qr77.tpl | qr87.tpl | qr72.tpl | FL FL FL FL | 931 FL 149 FL | 1124 171 149 341
 qr86.tpl | qr40.tpl | qr90.tpl | qr18.tpl | FL 208 68 FL | 52 143 FL 105 | 65 103 22 49
 qr1.tpl | qr96.tpl | qr83.tpl | qr56.tpl | FL FL FL FL | 73 54 48 74 | 24 68 21 348
 qr91.tpl | qr13.tpl | qr91.tpl | qr13.tpl | FL TM FL TM | 45 109 52 110 | 7 572 9 655
 qr21.tpl | qr36.tpl | qr28.tpl | qr69.tpl | 258 FL 483 FL | 68 103 FL 58 | 15 151 453 49
 qr43.tpl | qr95.tpl | qr68.tpl | qr23.tpl | 250 FL 184 FL | 70 305 70 2575 | 111 211 512 1459
 qr27.tpl | qr63.tpl | qr8.tpl | qr19.tpl | FL 147 FL 100 | 84 60 58 63 | 367 180 128 104
 qr94.tpl | qr99.tpl | qr76.tpl | qr74.tpl | FL FL 109 1099 | 127 53 85 309 | 52 24 208 511
 qr45.tpl | qr3.tpl | qr75.tpl | qr30.tpl | FL 132 620 FL | 81 61 229 59 | 45 236 285 27
 qr58.tpl | qr6.tpl | qr80.tpl | qr84.tpl | FL FL FL FL | 79 159 718 59 | 136 229 488 11
 qr64.tpl | qr12.tpl | qr1.tpl | qr96.tpl | FL 118 FL FL | 811 88 63 50 | 976 42 55 34
 qr36.tpl | qr28.tpl | qr69.tpl | qr14.tpl | FL 349 FL FL | 93 FL 61 1432 | 135 467 43 1202
 qr33.tpl | qr85.tpl | qr26.tpl | qr10.tpl | FL FL 80 FL | 76 140 62 87 | 313 52 40 52
 qr46.tpl | qr51.tpl | qr11.tpl | qr86.tpl | 145 FL 1674 FL | 75 299 432 53 | 517 421 518 19
 qr62.tpl | qr41.tpl | qr17.tpl | qr94.tpl | FL FL 1348 FL | 52 35 441 124 | 37 3 290 48
 qr16.tpl | qr27.tpl | qr63.tpl | qr8.tpl | FL FL 153 FL | 179 75 63 58 | 34 229 265 62
 qr10.tpl | qr78.tpl | qr77.tpl | qr87.tpl | FL FL FL FL | 68 959 FL 156 | 118 1073 424 142
 qr63.tpl | qr8.tpl | qr19.tpl | qr58.tpl | 143 FL 91 FL | 71 67 68 76 | 214 91 318 95
 qr69.tpl | qr14.tpl | qr21.tpl | qr36.tpl | FL FL 375 FL | 79 FL 66 91 | 24 1225 90 290
 qr60.tpl | qr50.tpl | qr31.tpl | qr37.tpl | FL 461 221 619 | 89 181 112 71 | 143 128 111 59
 qr59.tpl | qr52.tpl | qr93.tpl | qr4.tpl | 1749 116 430 4573 | 111 61 374 1000 | 263 139 103 1067
 qr37.tpl | qr81.tpl | qr54.tpl | qr38.tpl | 962 FL FL FL | 75 85 200 138 | 19 19 247 274
 qr98.tpl | qr5.tpl | qr39.tpl | qr66.tpl | 158 FL 1134 275 | 218 178 141 93 | 104 159 128 99
 qr85.tpl | qr26.tpl | qr10.tpl | qr78.tpl | FL 115 FL FL | 128 58 70 1065 | 62 49 46 851
 qr70.tpl | qr57.tpl | qr15.tpl | qr43.tpl | FL 596 225 157 | 107 111 140 67 | 129 40 25 89
 qr67.tpl | qr82.tpl | qr55.tpl | qr22.tpl | FL 767 106 FL | 632 112 51 130 | 1356 43 101 72
 qr28.tpl | qr69.tpl | qr14.tpl | qr21.tpl | 335 FL FL 331 | FL 55 1450 54 | 451 27 117 22
 qr81.tpl | qr54.tpl | qr38.tpl | qr97.tpl | FL FL FL 165 | 74 243 157 183 | 37 232 200 269
 qr97.tpl | qr61.tpl | qr42.tpl | qr47.tpl | 181 167 FL 2714 | 156 FL 61 153 | 310 442 321 302
 qr66.tpl | qr88.tpl | qr53.tpl | qr29.tpl | 340 503 133 1968 | 84 FL 60 454 | 43 139 151 857
 qr90.tpl | qr18.tpl | qr45.tpl | qr3.tpl | 69 FL FL 161 | FL 99 86 56 | 11 140 58 87
 qr17.tpl | qr94.tpl | qr99.tpl | qr76.tpl | 1235 FL FL 189 | 454 112 60 67 | 89 105 19 145
 qr47.tpl | qr35.tpl | qr67.tpl | qr82.tpl | 1062 FL FL 798 | 168 129 648 94 | 122 70 725 77
 qr95.tpl | qr68.tpl | qr23.tpl | qr46.tpl | FL 119 FL 314 | 336 71 2432 92 | 177 171 159 136
 qr92.tpl | qr24.tpl | qr62.tpl | qr41.tpl | FL FL FL FL | 52 938 48 36 | 24 153 40 3
 qr3.tpl | qr75.tpl | qr30.tpl | qr59.tpl | 122 720 FL 1308 | 52 288 70 107 | 50 558 23 226
 qr51.tpl | qr11.tpl | qr86.tpl | qr40.tpl | FL 1710 FL 320 | 257 428 61 140 | 264 606 40 86
 qr35.tpl | qr67.tpl | qr82.tpl | qr55.tpl | FL FL 942 109 | 95 639 107 57 | 60 670 34 77
 qr49.tpl | qr9.tpl | qr25.tpl | qr16.tpl | 558 FL 1302 FL | 176 166 414 202 | 263 527 172 25
 qr9.tpl | qr25.tpl | qr16.tpl | qr27.tpl | FL 1528 FL FL | 151 457 217 70 | 501 283 40 184
 qr31.tpl | qr37.tpl | qr81.tpl | qr54.tpl | 381 592 FL FL | 129 84 72 187 | 133 32 29 290
 qr11.tpl | qr86.tpl | qr40.tpl | qr90.tpl | 2012 FL 358 73 | 434 53 141 FL | 622 45 98 22
 qr93.tpl | qr4.tpl | qr44.tpl | qr92.tpl | 413 4482 FL FL | 395 1087 83 47 | 152 782 135 79
 qr29.tpl | qr60.tpl | qr50.tpl | qr31.tpl | 1787 FL 776 318 | 446 78 188 117 | 73 151 133 206
 qr38.tpl | qr97.tpl | qr61.tpl | qr42.tpl | FL 307 246 FL | 152 175 FL 55 | 197 226 3 192
 qr22.tpl | qr33.tpl | qr85.tpl | qr26.tpl | FL FL FL 72 | 120 75 131 57 | 38 135 48 63
 qr89.tpl | qr79.tpl | qr73.tpl | qr34.tpl | 141 FL 130 88 | 71 82 58 69 | 119 278 75 93
 qr15.tpl | qr43.tpl | qr95.tpl | qr68.tpl | 194 138 FL 150 | 128 69 315 81 | 19 125 183 288
 qr6.tp l | qr80.tpl | qr84.tpl | qr2.tpl | FL FL FL 726 | 215 681 51 77 | 83 518 12 57
 qr52.tpl | qr93.tpl | qr4.tpl | qr44.tpl | 95 362 4243 FL | 65 401 1097 86 | 113 1 966 166
 qr50.tpl | qr31.tpl | qr37.tpl | qr81.tpl | 508 530 610 FL | 207 121 71 74 | 100 121 36 49
 qr42.tpl | qr47.tpl | qr35.tpl | qr67.tpl | FL 1035 FL FL | 58 152 111 659 | 172 167 54 861
 qr41.tpl | qr17.tpl | qr94.tpl | qr99.tpl | FL 1717 FL FL | 42 419 115 66 | 4 309 55 18
 qr8.tpl | qr19.tpl | qr58.tpl | qr6.tpl | FL 84 FL FL | 69 86 77 157 | 122 168 121 192
 qr12.tpl | qr1.tpl | qr96.tpl | qr83.tpl | 106 FL FL FL | 90 61 51 52 | 47 39 93 27
 qr20.tpl | qr64.tpl | qr12.tpl | qr1.tpl | 150 FL 77 FL | 107 666 94 63 | 22 701 54 61
 qr88.tpl | qr53.tpl | qr29.tpl | qr60.tpl | 397 100 1179 FL | FL 72 439 85 | 218 262 194 247
 qr82.tpl | qr55.tpl | qr22.tpl | qr33.tpl | 1143 107 FL FL | 98 59 128 74 | 82 116 27 112
 qr23.tpl | qr46.tpl | qr51.tpl | qr11.tpl | FL 215 FL 1675 | 1804 78 250 351 | 1289 233 271 557
 qr14.tpl | qr21.tpl | qr36.tpl | qr28.tpl | FL 285 FL 570 | 1341 52 78 FL | 924 45 289 487
 qr57.tpl | qr15.tpl | qr43.tpl | qr95.tpl | 615 154 179 FL | 124 138 55 308 | 54 22 78 244
 qr65.tpl | qr20.tpl | qr64.tpl | qr12.tpl | FL 194 FL 122 | 199 114 708 81 | 246 10 852 23
 qr71.tpl | qr65.tpl | qr20.tpl | qr64.tpl | 168 FL 122 FL | 94 199 126 754 | 129 210 7 770
 qr34.tpl | qr70.tpl | qr57.tpl | qr15.tpl | 118 FL 800 244 | 63 98 123 120 | 210 497 123 18
 qr48.tpl | qr49.tpl | qr9.tpl | qr25.tpl | TM 697 FL 1240 | 76 164 138 401 | 471 411 370 158
 qr30.tpl | qr59.tpl | qr52.tpl | qr93.tpl | FL 927 95 621 | 60 103 67 379 | 35 175 292 111
 qr74.tpl | qr48.tpl | qr49.tpl | qr9.tpl | 1302 TM 451 FL | 312 79 174 155 | 383 258 353 301
 qr87.tpl | qr72.tpl | qr71.tpl | qr65.tpl | FL FL 187 FL | 131 FL 76 204 | 213 279 147 400
 qr77.tpl | qr87.tpl | qr72.tpl | qr71.tpl | FL FL FL 158 | FL 137 FL 77 | 204 127 305 175
 qr73.tpl | qr34.tpl | qr70.tpl | qr57.tpl | 193 134 FL 793 | 63 85 90 96 | 82 56 215 34
 qr84.tpl | qr2.tpl | qr7.tpl | qr32.tpl | FL 1343 173 FL | 58 80 103 65 | 12 61 185 56
 qr54.tpl | qr38.tpl | qr97.tpl | qr61.tpl | FL FL 287 172 | 160 170 191 FL | 213 146 303 3
 qr55.tpl | qr22.tpl | qr33.tpl | qr85.tpl | 172 FL FL FL | 54 122 77 128 | 124 112 241 71
 qr56.tpl | qr89.tpl | qr79.tpl | qr73.tpl | FL 178 FL 123 | 96 87 89 81 | 301 262 176 55
 qr2.tpl | qr7.tpl | qr32.tpl | qr98.tpl | 1291 171 FL 240 | 83 69 56 195 | 72 197 48 128
 qr26.tpl | qr10.tpl | qr78.tpl | qr77.tpl | 122 FL FL FL | 56 79 990 FL | 55 53 941 189
 qr40.tpl | qr90.tpl | qr18.tpl | qr45.tpl | 327 65 FL FL | 167 FL 114 85 | 91 23 89 70
 qr72.tpl | qr71.tpl | qr65.tpl | qr20.tpl | FL 184 FL 141 | FL 85 210 118 | 441 196 287 11
 qr53.tpl | qr29.tpl | qr60.tpl | qr50.tpl | 93 1272 FL 679 | 78 454 88 180 | 148 168 130 172
 qr79.tpl | qr73.tpl | qr34.tpl | qr70.tpl | FL 125 89 FL | 85 79 69 109 | 251 64 115 139
 qr18.tpl | qr45.tpl | qr3.tpl | qr75.tpl | FL FL 92 692 | 100 87 55 270 | 94 46 169 263
 qr13.tpl | qr91.tpl | qr13.tpl | qr91.tpl | TM FL TM FL | 88 53 113 54 | 326 7 336 9
 qr24.tpl | qr62.tpl | qr41.tpl | qr17.tpl | FL FL FL 2099 | 944 55 35 402 | 281 21 2 177
 qr4.tpl | qr44.tpl | qr92.tpl | qr24.tpl | 4851 FL FL FL | 932 82 49 830 | 1055 159 32 394
 qr99.tpl | qr76.tpl | qr74.tpl | qr48.tpl | FL 174 1100 TM | 67 68 339 74 | 18 139 310 136
 qr68.tpl | qr23.tpl | qr46.tpl | qr51.tpl | 113 FL 231 FL | 94 2603 86 233 | 370 1495 192 175
 qr83.tpl | qr56.tpl | qr89.tpl | qr79.tpl | FL FL 159 FL | 58 92 74 73 | 22 63 172 176
 qr61.tpl | qr42.tpl | qr47.tpl | qr35.tpl | 173 FL 1166 FL | FL 56 163 99 | 3 97 332 67
 qr5.tpl | qr39.tpl | qr66.tpl | qr88.tpl | FL 1235 309 334 | 170 172 73 FL | 172 161 48 171
 qr76.tpl | qr74.tpl | qr48.tpl | qr49.tpl | 103 1010 TM 400 | 85 307 73 155 | 109 407 62 335 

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
 q96.tpl | q83.tpl | q56.tpl | q89.tpl |FL FL FL FL | 121 74 318 169 | 33 47 234 227
 q7.tpl | q32.tpl | q98.tpl | q5.tpl | 151 FL 121 148 | 346 228 187 549 | 364 36 184 342
 q75.tpl | q30.tpl | q59.tpl | q52.tpl | 715 FL 1050 FL | 635 86 211 161 | 479 43 725 122
 q44.tpl | q92.tpl | q24.tpl | q62.tpl |FL FL FL 752 | 446 107 1349 64 | 180 78 630 21
 q39.tpl | q66.tpl | q88.tpl | q53.tpl | 216 123 113 109 | 371 230 FL 172 | 162 101 203 144
 q80.tpl | q84.tpl | q2.tpl | q7.tpl | |FL FL 898 274 | 1221 63 159 328 | 1531 100 252 289
 q32.tpl | q98.tpl | q5.tpl | q39.tpl | FL 159 FL FL | 180 171 647 391 | 23 203 263 241
 q19.tpl | q58.tpl | q6.tpl | q80.tpl | 69 FL FL 155 | 193 318 204 1258 | 302 158 62 1400
 q25.tpl | q16.tpl | q27.tpl | q63.tpl | 674 FL FL FL | 653 399 368 187 | 941 64 172 270
 q78.tpl | q77.tpl | q87.tpl | q72.tpl |FL FL FL FL | 1353 FL 204 FL | 3624 266 421 1096
 q86.tpl | q40.tpl | q90.tpl | q18.tpl |FL 299 52 FL | 90 204 FL 247 | 49 333 42 365
 q1.tpl | q96.tpl | q83.tpl | q56.tpl | FL FL FL TM | 109 97 63 319 | 95 118 23 317
 q91.tpl | q13.tpl | q91.tpl | q13.tpl |FL TM FL FL | 63 572 53 495 | 11 664 27 708
 q21.tpl | q36.tpl | q28.tpl | q69.tpl | 104 FL 277 FL | 148 308 FL 128 | 131 290 1072 183
 q43.tpl | q95.tpl | q68.tpl | q23.tpl | 314 FL 128 65 | 157 374 390 3654 | 112 TM 596 4323
 q27.tpl | q63.tpl | q8.tpl | q19.tpl | FL 85 FL 402 | 335 177 181 203 | 509 88 237 250
 q94.tpl | q99.tpl | q76.tpl | q74.tpl |FL FL 213 FL | 212 82 359 519 | 137 17 304 548
 q45.tpl | q3.tpl | q75.tpl | q30.tpl | FL 75 1090 FL | 87 162 678 89 | 83 64 509 31
 q58.tpl | q6.tpl | q80.tpl | q84.tpl | FL FL FL FL | 342267 1257 65 | 159 67 1537 11
 q64.tpl | q12.tpl | q1.tpl | q96.tpl | FL 86 FL FL | 106 898 93 102 | 2091 30 44 57
 q36.tpl | q28.tpl | q69.tpl | q14.tpl |FL 327 FL FL | 295 FL 149 FL | 627 1226 31 2324
 q33.tpl | q85.tpl | q26.tpl | q10.tpl |FL FL 130 FL | 324 212 229 144 | 263 101 76 100
 q46.tpl | q51.tpl | q11.tpl | q86.tpl | 179 FL 569 FL | 284 369 593 107 | 644 485 1634 58
 q62.tpl | q41.tpl | q17.tpl | q94.tpl |FL FL 598 FL | 70 45 547 214 | 68 4 386 194
 q16.tpl | q27.tpl | q63.tpl | q8.tpl | FL FL 122 FL | 338 390 182 181 | 165 455 177 347
 q10.tpl | q78.tpl | q77.tpl | q87.tpl |FL FL FL FL | 138 1422 FL 237 | 201 1330 325 435
 q63.tpl | q8.tpl | q19.tpl | q58.tpl | 76 FL 103 FL | 183197 185 312 | 384 213 278 152
 q69.tpl | q14.tpl | q21.tpl | q36.tpl |FL FL 59 426 | 151 FL 137 299 | 143 1576 26 259
 q60.tpl | q50.tpl | q31.tpl | q37.tpl |FL 390 374 1748 | 286 235 517 142 | 480 133 195 44
 q59.tpl | q52.tpl | q93.tpl | q4.tpl | 1009 78 486 FL | 196 179 511 1600 | 853 146 643 1812
 q37.tpl | q81.tpl | q54.tpl | q38.tpl | 712 FL FL 184 | 136 89 259 191 | 36 34 471 360
 q98.tpl | q5.tpl | q39.tpl | q66.tpl | 256 FL 324 FL | 157672 411 225 | 313 332 224 47
 q85.tpl | q26.tpl | q10.tpl | q78.tpl |FL 122 FL 261 | 194 182 156 1479 | 167 35 182 2005
 q70.tpl | q57.tpl | q15.tpl | q43.tpl |FL 357 156 FL | 395 191 131 182 | 502 78 99 183
 q67.tpl | q82.tpl | q55.tpl | q22.tpl |FL 706 88 72 | 138 1751 166 234 | 1378 32 293 464
 q28.tpl | q69.tpl | q14.tpl | q21.tpl | 344 FL FL 322 | FAI 130 FL 152 | 1260 33 1780 39
 q81.tpl | q54.tpl | q38.tpl | q97.tpl |FL FL FL 399 | 102 256 207 223 | 54 154 669 364
 q97.tpl | q61.tpl | q42.tpl | q47.tpl | 442 128 FL 502 | 232 FL 175 285 | 404 199 295 284
 q66.tpl | q88.tpl | q53.tpl | q29.tpl | 107 153 91 84 | 232 FL 207 530 | 47 214 318 127
 q90.tpl | q18.tpl | q45.tpl | q3.tpl | 50 FL FL 112 | FAI 268 93 165 | 12 109 124 203
 q17.tpl | q94.tpl | q99.tpl | q76.tpl | 462 FL FL 1056 | 487 186 104 350 | 265 83 28 226
 q47.tpl | q35.tpl | q67.tpl | q82.tpl | 636 FL FL 140 | 316 193 1528 191 | 465 85 1487 299
 q95.tpl | q68.tpl | q23.tpl | q46.tpl |FL 141 FL FL | 367 393 3635 299 | 142 368 2813 486
 q92.tpl | q24.tpl | q62.tpl | q41.tpl |FL FL FL 1067 | 115 1174 70 43 | 55 409 15 5
 q3.tpl | q75.tpl | q30.tpl | q59.tpl |132 780 FL 350 | 181 637 85 203 | 108 429 21 942
 q51.tpl | q11.tpl | q86.tpl | q40.tpl |FL 590 FL 102 | 368 613 84 233 | 419 561 22 181
 q35.tpl | q67.tpl | q82.tpl | q55.tpl |FL FL 560 FL | 167 1391 179 172 | 96 1542 55 217
 q49.tpl | q9.tpl | q25.tpl | q16.tpl | 441 FL 897 FL | 6301275 675 346 | 384 465 139 25
 q9.tpl | q25.tpl | q16.tpl | q27.tpl | FL 597 FL FL | 1399 631 322 330 | 782 441 20 269
 q31.tpl | q37.tpl | q81.tpl | q54.tpl | 405 446 FL 47 | 539 140 93 261 | 87 63 46 221
 q11.tpl | q86.tpl | q40.tpl | q90.tpl | 580 FL 423 FL | 574 105 215 FL | 939 48 95 25
 q93.tpl | q4.tpl | q44.tpl | q92.tpl | 690 1536 FL 315 | 4971778 485 123 | 196 1591 203 69
 q29.tpl | q60.tpl | q50.tpl | q31.tpl | 552 FL 550 FL | 555 298 227 611 | 159 152 124 242
 q38.tpl | q97.tpl | q61.tpl | q42.tpl |FL 217 129 102 | 190 228 FL 161 | 329 400 2 136
 q22.tpl | q33.tpl | q85.tpl | q26.tpl |FL FL FL 70 | 227 279 199 189 | 243 191 119 70
 q89.tpl | q79.tpl | q73.tpl | q34.tpl | 178 FL 84 157 | 162 279 141 146 | 160 365 457 50
 q15.tpl | q43.tpl | q95.tpl | q68.tpl | 211 295 FL 855 | 136 184 405 374 | 74 231 753 397
 q6.tp l | q80.tpl | q84.tpl | q2.tpl | FL FL FL FL | 194 1245 60 211 | 130 649 11 299 
 q52.tpl | q93.tpl | q4.tpl | q44.tpl | 95 845 1596 FL | 175 461 1781 418 | 128 0 1348 346
 q50.tpl | q31.tpl | q37.tpl | q81.tpl | 651 273 636 FL | 235 523 142 88 | 251 112 45 51
 q42.tpl | q47.tpl | q35.tpl | q67.tpl |FL 356 FL FL | 175 260 149 1543 | 137 278 90 1384
 q41.tpl | q17.tpl | q94.tpl | q99.tpl |FL 460 FL FL | 41 626 230 80 | 5 133 106 25
 q8.tpl | q19.tpl | q58.tpl | q6.tpl | FL 104 FL FL | 180 217 316 249 | 142 168 238 97
 q12.tpl | q1.tpl | q96.tpl | q83.tpl | 91 FL FL FL | 92 85 129 61 | 35 47 76 8
 q20.tpl | q64.tpl | q12.tpl | q1.tpl | 167 FL 66 FL | 130 1042 68 97 | 7 691 32 22
 q88.tpl | q53.tpl | q29.tpl | q60.tpl | 273 110 522 FL | FAI 167 481 289 | 182 150 109 588
 q82.tpl | q55.tpl | q22.tpl | q33.tpl | 675 100 FL 550 | 186 163 210 321 | 30 212 323 520
 q23.tpl | q46.tpl | q51.tpl | q11.tpl |FL 135 FL 465 | 358 2888 368 571 | 1966 223 718 1031
 q14.tpl | q21.tpl | q36.tpl | q28.tpl |FL 77 FL FL | FAI 144 311 FL | 1838 42 281 654
 q57.tpl | q15.tpl | q43.tpl | q95.tpl | 284 266 368 105 | 173 136 182 370 | 187 30 130 187
 q65.tpl | q20.tpl | q64.tpl | q12.tpl |FL 69 FL FL | 441 121 1202 85 | 839 21 1177 38
 q71.tpl | q65.tpl | q20.tpl | q64.tpl | 181 FL 141 395 | 350 430 140 1081 | 171 487 5 958
 q34.tpl | q70.tpl | q57.tpl | q15.tpl | 93 FL 516 901 | 112 308 175 126 | 78 257 227 30
 q48.tpl | q49.tpl | q9.tpl | q25.tpl | 418 TM FL 462 | 300 568 1226 671 | 184 321 790 263
 q30.tpl | q59.tpl | q52.tpl | q93.tpl |FL 1168 125 FL | 83 239 174 454 | 27 480 176 213
 q74.tpl | q48.tpl | q49.tpl | q9.tpl | 349 TM 907 FL | 468 289 677 1365 | 356 277 466 654
 q87.tpl | q72.tpl | q71.tpl | q65.tpl |FL FL 178 136 | 215 FL 266 426 | 235 104 284 334
 q77.tpl | q87.tpl | q72.tpl | q71.tpl |FL FL FL 233 | FL 200 FL 376 | 295 59 438 121
 q73.tpl | q34.tpl | q70.tpl | q57.tpl | 84 136 FL FL | 142 109 314 192 | 72 16 498 138
 q84.tpl | q2.tpl | q7.tpl | q32.tpl | FL 1592 130 163 | 58 160 374 176 | 9 70 295 64
 q54.tpl | q38.tpl | q97.tpl | q61.tpl |FL FL 230 FL | 297 206 266 FL | 260 61 425 2
 q55.tpl | q22.tpl | q33.tpl | q85.tpl | 67 FL FL 76 | 198 207 338 226 | 414 115 104 102
 q56.tpl | q89.tpl | q79.tpl | q73.tpl |FL 119 FL 197 | 276 198 275 107 | 213 43 182 70
 q2.tpl | q7.tpl | q32.tpl | q98.tpl | 989 154 FL FL | 156 329 183 186 | 220 86 64 121
 q26.tpl | q10.tpl | q78.tpl | q77.tpl | 74 FL FL FL | 190 173 1457 FL | 99 18 1589 268
 q40.tpl | q90.tpl | q18.tpl | q45.tpl | 342 55 FL 121 | 227 FL 274 98 | 135 7 61 78
 q72.tpl | q71.tpl | q65.tpl | q20.tpl |FL 147 FL 665 | FL 342 407 99 | 310 48 259 14
 q53.tpl | q29.tpl | q60.tpl | q50.tpl | 79 678 FL FL | 181 576 358 270 | 121 30 131 144
 q79.tpl | q73.tpl | q34.tpl | q70.tpl |FL 73 114 791 | 311 147 104 329 | 354 15 90 306
 q18.tpl | q45.tpl | q3.tpl | q75.tpl | FL FL 135 FL | 244 103 186 598 | 126 13 174 406
 q13.tpl | q91.tpl | q13.tpl | q91.tpl |FL TM TM 480 | 490 56 493 61 | 597 3 500 10
 q24.tpl | q62.tpl | q41.tpl | q17.tpl |FL FL FL FL | 126 610 42 504 | 217 7 5 139
 q4.tpl | q44.tpl | q92.tpl | q24.tpl | 1701 FL FL TM | 166 4745 145 1392 | 1026 67 73 398
 q99.tpl | q76.tpl | q74.tpl | q48.tpl |FL 130 584 FL | 86 266 466 289 | 19 62 496 258
 q68.tpl | q23.tpl | q46.tpl | q51.tpl | 142 FL 113 FL | 444 4011 327 358 | 239 751 327 435
 q83.tpl | q56.tpl | q89.tpl | q79.tpl |FL FL 106 FL | 60 286 153 285 | 9 42 150 234
 q61.tpl | q42.tpl | q47.tpl | q35.tpl | 165 FL 402 96 | FL 164 301 179 | 3 29 405 87
 q5.tpl | q39.tpl | q66.tpl | q88.tpl | FL 307 140 349 | 643 459 274 FL | 312 25 96 130
 q76.tpl | q74.tpl | q48.tpl | q49.tpl | 93 485 TM FL | 271 458 300 651 | 174 128 249 216 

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
| Query | Hive | SparkSQL | BigSQL
 | -- | -- | -- | -- |
query96.tpl | 30 | 53 | 8 |
query7.tpl | 45 | 118 | 36 |
query75.tpl | 183 | 473 | 96 |
query44.tpl | 38 | 121 | 16 |
query39.tpl | 76 | 247 | 20 |
query80.tpl | 168 | 892 | 45 |
query32.tpl | 36 | 73 | 3 |
query19.tpl | 37 | 86 | 16 |
query25.tpl | 51 | 510 | 24 |
query78.tpl | 231 | 1213 | 128 |
query86.tpl | 34 | 68 | 6 |
query1.tpl | 38 | 98 | 7 |
query91.tpl | 31 | 50 | 5 |
query21.tpl | 35 | 69 | 6 |
query43.tpl | 32 | 81 | 14 |
query27.tpl | 40 | 127 | 29 |
query94.tpl | 42 | 158 | 10 |
query45.tpl | 33 | 65 | 9 |
query58.tpl | 207 | 127 | 13 |
query64.tpl | 134 | 756 | 140 |
query36.tpl | 44 | 106 | 31 |
query33.tpl | 44 | 97 | 21 |
query46.tpl | 42 | 113 | 43 |
query62.tpl | 33 | 52 | 6 |
query16.tpl | 48 | 223 | 7 |
query10.tpl | 43 | 91 | 14 |
query63.tpl | 34 | 103 | 21 |
query69.tpl | 46 | 88 | 16 |
query60.tpl | 43 | 138 | 22 |
query59.tpl | 109 | 194 | 70 |
query37.tpl | 32 | 86 | 7 |
query98.tpl | 47 | 113 | 16 |
query85.tpl | 46 | 151 | 15 |
query70.tpl | 43 | 158 | 36 |
query67.tpl | 240 | 1288 | 164 |
query28.tpl | 39 | 421 | 93 |
query81.tpl | 45 | 65 | 8 |
query97.tpl | 79 | 209 | 59 |
query66.tpl | 39 | 94 | 17 |
query90.tpl | 27 | 48 | 7 |
query17.tpl | 53 | 542 | 22 |
query47.tpl | 142 | 215 | 47 |
query95.tpl | 131 | 333 | 46 |
query92.tpl | 30 | 60 | 5 |
query3.tpl | 32 | 64 | 31 |
query51.tpl | 101 | 312 | 49 |
query35.tpl | 51 | 167 | 13 |
query49.tpl | 51 | 248 | 26 |
query9.tpl | 35 | 316 | 94 |
query31.tpl | 45 | 288 | 19 |
query11.tpl | 132 | 520 | 121 |
query93.tpl | 42 | 421 | 31 |
query29.tpl | 52 | 523 | 20 |
query38.tpl | 56 | 100 | 65 |
query22.tpl | 195 | 157 | 21 |
query89.tpl | 39 | 111 | 28 |
query15.tpl | 32 | 84 | 5 |
query6.tpl | 37 | 208 | 19 |
query52.tpl | 30 | 68 | 12 |
query50.tpl | 41 | 227 | 22 |
query42.tpl | 29 | 57 | 12 |
query41.tpl | 25 | 34 | 3 |
query8.tpl | 39 | 72 | 13 |
query12.tpl | 34 | 54 | 5 |
query20.tpl | 35 | 58 | 4 |
query88.tpl | 33 | 188 | 33 |
query82.tpl | 33 | 117 | 9 |
query23.tpl | 176 | 2909 | 386 |
query14.tpl | 228 | 1783 | 545 |
query57.tpl | 108 | 170 | 36 |
query65.tpl | 94 | 221 | 38 |
query71.tpl | 47 | 125 | 21 |
query34.tpl | 36 | 73 | 12 |
query48.tpl | 35 | 150 | 23 |
query30.tpl | 40 | 58 | 8 |
query74.tpl | 109 | 558 | 80 |
query87.tpl | 65 | 113 | 72 |
query77.tpl | 45 | 366 | 23 |
query73.tpl | 35 | 79 | 10 |
query84.tpl | 33 | 42 | 3 |
query54.tpl | 45 | 235 | 54 |
query55.tpl | 32 | 90 | 11 |
query56.tpl | 45 | 92 | 15 |
query2.tpl | 53 | 96 | 29 |
query26.tpl | 35 | 74 | 17 |
query40.tpl | 57 | 173 | 7 |
query72.tpl | 225 | 2072 | 93 |
query53.tpl | 39 | 87 | 18 |
query79.tpl | 41 | 121 | 34 |
query18.tpl | 46 | 82 | 33 |
query13.tpl | 41 | 179 | 31 |
query24.tpl | 154 | 904 | 65 |
query4.tpl | FAILED | 1436 | 252 |
query99.tpl | 34 | 64 | 9 |
query68.tpl | 43 | 134 | 46 |
query83.tpl | 49 | 54 | 4 |
query61.tpl | 39 | 105 | 26 |
query5.tpl | 55 | 241 | 46 |
query76.tpl | 40 | 104 | 19 |

### Power test, Parquet format, 100 GB
| Query | Hive | SparkSQL | BigSQL
| -- | -- | -- | -- |
query96.tpl | 30 | 40 | 11 |
query7.tpl | 64 | 70 | 69 |
query75.tpl | 444 | 298 | 97 |
query44.tpl | 49 | 83 | 1 |
query39.tpl | 93 | 209 | 25 |
query80.tpl | 298 | 451 | 55 |
query32.tpl | 45 | 60 | 3 |
query19.tpl | 51 | 57 | 23 |
query25.tpl | 97 | 305 | 31 |
query78.tpl | 301 | 651 | 125 |
query86.tpl | 38 | 45 | 7 |
query1.tpl | 38 | 85 | 9 |
query91.tpl | 28 | 37 | 4 |
query21.tpl | 39 | 44 | 7 |
query43.tpl | 42 | 47 | 19 |
query27.tpl | 61 | 67 | 69 |
query94.tpl | 59 | 85 | 13 |
query45.tpl | 36 | 40 | 8 |
query58.tpl | 90 | 75 | 19 |
query64.tpl | 325 | 421 | 154 |
query36.tpl | 72 | 66 | 33 |
query33.tpl | 64 | 74 | 24 |
query46.tpl | 66 | 76 | 49 |
query62.tpl | 33 | 38 | 5 |
query16.tpl | 109 | 134 | 35 |
query10.tpl | 51 | 65 | 12 |
query63.tpl | 47 | 54 | 21 |
query69.tpl | 54 | 81 | 11 |
query60.tpl | 73 | 95 | 29 |
query59.tpl | 129 | 106 | 54 |
query37.tpl | 48 | 69 | 14 |
query98.tpl | 61 | 72 | 19 |
query85.tpl | 40 | 147 | 15 |
query70.tpl | 107 | 93 | 41 |
query67.tpl | 310 | 687 | 119 |
query28.tpl | 61 | 185 | 141 |
query81.tpl | 48 | 67 | 8 |
query97.tpl | 89 | 121 | 42 |
query66.tpl | 82 | 65 | 18 |
query90.tpl | 39 | 34 | 6 |
query17.tpl | 81 | 242 | 24 |
query47.tpl | 188 | 161 | 41 |
query95.tpl | FAILED | 178 | 46 |
query92.tpl | 52 | 44 | 5 |
query3.tpl | 51 | 50 | 29 |
query51.tpl | 140 | 451 | 45 |
query35.tpl | 68 | 120 | 17 |
query49.tpl | 74 | 156 | 47 |
query9.tpl | 49 | 143 | 122 |
query31.tpl | 91 | 117 | 23 |
query11.tpl | 195 | 343 | 273 |
query93.tpl | 176 | 278 | 33 |
query29.tpl | 87 | 275 | 25 |
query38.tpl | 88 | 87 | 51 |
query22.tpl | 205 | 123 | 15 |
query89.tpl | 71 | 56 | 22 |
query15.tpl | 46 | 57 | 6 |
query6.tpl | 58 | 279 | 21 |
query52.tpl | 58 | 51 | 17 |
query50.tpl | 167 | 125 | 26 |
query42.tpl | 53 | 46 | 17 |
query41.tpl | 30 | 31 | 2 |
query8.tpl | 66 | 56 | 19 |
query12.tpl | 47 | 41 | 5 |
query20.tpl | 48 | 41 | 3 |
query88.tpl | 53 | 87 | 49 |
query82.tpl | 67 | 75 | 19 |
query23.tpl | 570 | 1141 | 345 |
query14.tpl | 489 | 987 | 305 |
query57.tpl | 128 | 155 | 21 |
query65.tpl | FAILED | 146 | 42 |
query71.tpl | 77 | 76 | 26 |
query34.tpl | 57 | 54 | 18 |
query48.tpl | 63 | 69 | 34 |
query30.tpl | 57 | 48 | 6 |
query74.tpl | 177 | 299 | 189 |
query87.tpl | 82 | 91 | 99 |
query77.tpl | 140 | 221 | 37 |
query73.tpl | 48 | 47 | 16 |
query84.tpl | 38 | 39 | 5 |
query54.tpl | 154 | 130 | 73 |
query55.tpl | 48 | 50 | 18 |
query56.tpl | 66 | 66 | 27 |
query2.tpl | FAILED | 67 | 28 |
query26.tpl | 50 | 49 | 36 |
query40.tpl | 95 | 99 | 7 |
query72.tpl | 233 | 1097 | 97 |
query53.tpl | 59 | 56 | 21 |
query79.tpl | 75 | 67 | 48 |
query18.tpl | 73 | 62 | 24 |
query13.tpl | 81 | 89 | 42 |
query24.tpl | 327 | 570 | 76 |
query4.tpl | FAILED | 838 | 588 |
query99.tpl | 54 | 48 | 8 |
query68.tpl | 78 | 77 | 60 |
query83.tpl | 48 | 44 | 5 |
query61.tpl | 68 | 68 | 35 |
query5.tpl | 108 | 137 | 50 |
query76.tpl | 64 | 61 | 27 |

### Throughput test, ORC format, 100GB

Stream 1 | 2 | 3 | 4 | Hive | SparkSQL | BigSQL |
 | -- | -- | -- | -- | -- | -- | -- |
q96.tpl | q83.tpl | q56.tpl | q89.tpl | 30  88  73  53 | 43  51  86  72 | 7  11  70  78 |
q7.tpl | q32.tpl | q98.tpl | q5.tpl | 80  46  73  114 | 78  56  69  159 | 106  5  62  199 |
q75.tpl | q30.tpl | q59.tpl | q52.tpl | 263  47  166  42 | 315  66  92  63 | 213  38  208  28 |
q44.tpl | q92.tpl | q24.tpl | q62.tpl | 69  60  273  48 | 81  48  619  47 | 63  13  173  13 |
q39.tpl | q66.tpl | q88.tpl | q53.tpl | 138  80  88  95 | 147  80  108  71 | 117  34  78  52 |
q80.tpl | q84.tpl | q2.tpl | q7.tpl | 454  52  168  54 | 513  46  76  78 | 211  28  49  92 |
q32.tpl | q98.tpl | q5.tpl | q39.tpl | 59  94  152  120 | 67  75  162  206 | 14  149  123  78 |
q19.tpl | q58.tpl | q6.tpl | q80.tpl | 71  610  56  386 | 71  117  161  471 | 60  61  123  160 |
q25.tpl | q16.tpl | q27.tpl | q63.tpl | 127  64  62  89 | 333  166  82  65 | 62  10  170  47 |
q78.tpl | q77.tpl | q87.tpl | q72.tpl | 514  86  131  876 | 807  267  95  1276 | 623  92  330  289 |
q86.tpl | q40.tpl | q90.tpl | q18.tpl | 62  117  55  48 | 54  116  42  72 | 47  27  21  87 |
q1.tpl | q96.tpl | q83.tpl | q56.tpl | 335  39  96  60 | 80  43  49  82 | 63  13  22  33 |
q91.tpl | q13.tpl | q91.tpl | q13.tpl | 70  65  36  66 | 38  99  43  102 | 17  194  10  77 |
q21.tpl | q36.tpl | q28.tpl | q69.tpl | 154  89  63  57 | 52  87  223  57 | 61  104  242  16 |
q43.tpl | q95.tpl | q68.tpl | q23.tpl | 74  337  70  450 | 57  217  87  1995 | 59  219  154  1321 |
q27.tpl | q63.tpl | q8.tpl | q19.tpl | 92  43  69  67 | 80  64  65  70 | 121  78  22  60 |
q94.tpl | q99.tpl | q76.tpl | q74.tpl | 92  46  83  157 | 96  56  73  337 | 20  19  51  424 |
q45.tpl | q3.tpl | q75.tpl | q30.tpl | 65  45  417  90 | 55  57  484  61 | 22  72  362  60 |
q58.tpl | q6.tpl | q80.tpl | q84.tpl | 516  56  431  47 | 96  194  544  47 | 55  99  245  9 |
q64.tpl | q12.tpl | q1.tpl | q96.tpl | 419  40  50  49 | 552  52  75  41 | 587  12  30  8 |
q36.tpl | q28.tpl | q69.tpl | q14.tpl | 110  51  91  521 | 91  224  62  1123 | 55  322  18  2246 |
q33.tpl | q85.tpl | q26.tpl | q10.tpl | 73  84  70  81 | 84  129  56  103 | 82  65  43  126 |
q46.tpl | q51.tpl | q11.tpl | q86.tpl | 64  276  609  64 | 123  212  350  62 | 135  205  535  24 |
q62.tpl | q41.tpl | q17.tpl | q94.tpl | 45  34  92  66 | 44  35  313  117 | 9  4  264  42 |
q16.tpl | q27.tpl | q63.tpl | q8.tpl | 65  72  59  77 | 145  77  68  64 | 11  132  116  29 |
q10.tpl | q78.tpl | q77.tpl | q87.tpl | 83  590  107  114 | 79  1158  253  107 | 114  772  116  292 |
q63.tpl | q8.tpl | q19.tpl | q58.tpl | 58  44  67  468 | 59  62  74  93 | 91  33  112  100 |
q69.tpl | q14.tpl | q21.tpl | q36.tpl | 97  FL  41  73 | 97  1147  58  84 | 25  1687  52  167 |
q60.tpl | q50.tpl | q31.tpl | q37.tpl | 77  62  75  45 | 107  148  154  61 | 46  92  179  11 |
q59.tpl | q52.tpl | q93.tpl | q4.tpl | 201  43  77  FL | 109  59  258  941 | 326  50  3  766 |
q37.tpl | q81.tpl | q54.tpl | q38.tpl | 66  40  64  120 | 69  74  163  90 | 36  52  183  202 |
q98.tpl | q5.tpl | q39.tpl | q66.tpl | 168  164  126  73 | 72  160  156  78 | 115  272  81  37 |
q85.tpl | q26.tpl | q10.tpl | q78.tpl | 72  51  63  550 | 140  57  86  694 | 73  81  23  404 |
q70.tpl | q57.tpl | q15.tpl | q43.tpl | 121  203  38  80 | 85  194  62  55 | 301  82  29  102 |
q67.tpl | q82.tpl | q55.tpl | q22.tpl | 1033  48  55  561 | 771  84  58  149 | 1047  59  37  44 |
q28.tpl | q69.tpl | q14.tpl | q21.tpl | 78  64  FL  52 | 242  58  1163  48 | 416  4  1505  65 |
q81.tpl | q54.tpl | q38.tpl | q97.tpl | 53  66  106  215 | 88  191  112  118 | 29  216  181  289 |
q97.tpl | q61.tpl | q42.tpl | q47.tpl | 215  79  41  298 | 151  100  66  160 | 377  5  91  116 |
q66.tpl | q88.tpl | q53.tpl | q29.tpl | 294  50  56  101 | 96  128  74  297 | 27  121  57  47 |
q90.tpl | q18.tpl | q45.tpl | q3.tpl | 34  70  49  49 | 55  91  46  56 | 8  81  88  70 |
q17.tpl | q94.tpl | q99.tpl | q76.tpl | 95  74  63  70 | 343  120  55  73 | 90  38  26  62 |
q47.tpl | q35.tpl | q67.tpl | q82.tpl | 266  98  808  59 | 188  181  764  82 | 115  64  760  36 |
q95.tpl | q68.tpl | q23.tpl | q46.tpl | 363  85  438  83 | 221  114  1978  96 | 133  116  1046  154 |
q92.tpl | q24.tpl | q62.tpl | q41.tpl | 36  282  83  33 | 54  604  49  36 | 13  184  10  2 |
q3.tpl | q75.tpl | q30.tpl | q59.tpl | 51  8  108  238 | 58  418  60  99 | 135  182  50  172 |
q51.tpl | q11.tpl | q86.tpl | q40.tpl | 297  164  60  111 | 312  344  47  137 | 301  527  34  23 |
q35.tpl | q67.tpl | q82.tpl | q55.tpl | 88  881  51  45 | 142  762  85  54 | 32  710  16  29 |
q49.tpl | q9.tpl | q25.tpl | q16.tpl | 100  91  119  82 | 190  192  323  151 | 47  257  65  11 |
q9.tpl | q25.tpl | q16.tpl | q27.tpl | 64  101  83  58 | 175  444  170  77 | 144  116  21  168 |
q31.tpl | q37.tpl | q81.tpl | q54.tpl | 75  60  51  79 | 141  60  63  182 | 45  12  51  164 |
q11.tpl | q86.tpl | q40.tpl | q90.tpl | 227  61  147  54 | 370  45  117  44 | 471  26  22  14 |
q93.tpl | q4.tpl | q44.tpl | q92.tpl | 65  FL  83  37 | 264  882  78  47 | 68  853  108  15 |
q29.tpl | q60.tpl | q50.tpl | q31.tpl | 88  89  85  77 | 302  92  130  138 | 204  67  71  48 |
q38.tpl | q97.tpl | q61.tpl | q42.tpl | 96  174  89  47 | 89  123  79  53 | 244  447  3  41 |
q22.tpl | q33.tpl | q85.tpl | q26.tpl | 6  76  55  48 | 149  87  132  55 | 46  53  45  35 |
q89.tpl | q79.tpl | q73.tpl | q34.tpl | 69  69  61  65 | 66  78  62  74 | 111  117  53  34 |
q15.tpl | q43.tpl | q95.tpl | q68.tpl | 55  71  370  68 | 62  53  209  84 | 19  48  172  124 |
q6.tpl | q80.tpl | q84.tpl | q2.tpl | 63  378  41  108 | 187  482  45  73 | 50  281  7  170 |
q52.tpl | q93.tpl | q4.tpl | q44.tpl | 51  79  FL  126 | 59  245  872  95 | 47  55  1032  94 |
q50.tpl | q31.tpl | q37.tpl | q81.tpl | 96  58  58  57 | 148  142  78  73 | 54  33  17  55 |
q42.tpl | q47.tpl | q35.tpl | q67.tpl | 64  298  106  738 | 53  166  138  752 | 31  103  31  864 |
q41.tpl | q17.tpl | q94.tpl | q99.tpl | 29  117  89  53 | 37  289  97  55 | 3  110  108  14 |
q8.tpl | q19.tpl | q58.tpl | q6.tpl | 63  44  528  67 | 66  68  90  199 | 27  68  72  77 |
q12.tpl | q1.tpl | q96.tpl | q83.tpl | 47  63  34  125 | 51  68  40  50 | 14  21  12  14 |
q20.tpl | q64.tpl | q12.tpl | q1.tpl | 52  327  59  54 | 55  503  50  69 | 12  526  33  28 |
q88.tpl | q53.tpl | q29.tpl | q60.tpl | 50  46  90  68 | 103  67  286  90 | 54  61  90  62 |
q82.tpl | q55.tpl | q22.tpl | q33.tpl | 66  88  590  87 | 80  63  142  90 | 19  47  64  83 |
q23.tpl | q46.tpl | q51.tpl | q11.tpl | 363  123  274  192 | 1422  95  286  406 | 1106  150  275  470 |
q14.tpl | q21.tpl | q36.tpl | q28.tpl | 545  43  68  85 | 1097  69  101  275 | 1361  25  65  248 |
q57.tpl | q15.tpl | q43.tpl | q95.tpl | 216  45  51  341 | 166  86  75  280 | 87  33  63  172 |
q65.tpl | q20.tpl | q64.tpl | q12.tpl | 181  64  FL  53 | 162  64  547  72 | 219  20  419  35 |
q71.tpl | q65.tpl | q20.tpl | q64.tpl | 76  199  67  369 | 131  201  57  485 | 25  208  7  397 |
q34.tpl | q70.tpl | q57.tpl | q15.tpl | 54  85  216  51 | 97  109  198  66 | 77  193  61  16 |
q48.tpl | q49.tpl | q9.tpl | q25.tpl | 51  83  72  97 | 90  235  170  309 | 129  164  166  55 |
q30.tpl | q59.tpl | q52.tpl | q93.tpl | 39  173  6  62 | 78  114  56  235 | 32  182  33  93 |
q74.tpl | q48.tpl | q49.tpl | q9.tpl | 230  64  134  62 | 440  82  188  177 | 421  95  246  192 |
q87.tpl | q72.tpl | q71.tpl | q65.tpl | 110  887  115  212 | 100  1192  95  164 | 447  289  34  180 |
q77.tpl | q87.tpl | q72.tpl | q71.tpl | 100  162  943  101 | 259  100  1117  104 | 51  406  276  64 |
q73.tpl | q34.tpl | q70.tpl | q57.tpl | 93  71  70  187 | 58  76  85  138 | 27  67  167  92 |
q84.tpl | q2.tpl | q7.tpl | q32.tpl | 39  139  71  45 | 47  72  80  61 | 8  61  142  10 |
q54.tpl | q38.tpl | q97.tpl | q61.tpl | 75  86  160  66 | 139  95  133  73 | 237  150  114  2 |
q55.tpl | q22.tpl | q33.tpl | q85.tpl | 52  404  81  52 | 56  109  81  132 | 79  29  119  60 |
q56.tpl | q89.tpl | q79.tpl | q73.tpl | 80  51  76  40 | 84  66  82  59 | 28  104  222  31 |
q2.tpl | q7.tpl | q32.tpl | q98.tpl | 118  124  48  76 | 80  80  60  68 | 61  130  4  48 |
q26.tpl | q10.tpl | q78.tpl | q77.tpl | 47  66  574  79 | 58  76  857  258 | 33  25  488  78 |
q40.tpl | q90.tpl | q18.tpl | q45.tpl | 135  33  57  38 | 122  42  73  45 | 30  11  54  58 |
q72.tpl | q71.tpl | q65.tpl | q20.tpl | 731  79  163  55 | 1202  91  177  54 | 260  52  191  10 |
q53.tpl | q29.tpl | q60.tpl | q50.tpl | 264  86  57  87 | 70  274  99  138 | 67  46  162  64 |
q79.tpl | q73.tpl | q34.tpl | q70.tpl | 60  42  43  75 | 77  64  83  83 | 89  28  61  120 |
q18.tpl | q45.tpl | q3.tpl | q75.tpl | 77  48  39  890 | 77  47  54  350 | 65  26  99  254 |
q13.tpl | q91.tpl | q13.tpl | q91.tpl | 94  39  56  32 | 98  45  99  50 | 174  7  302  18 |
q24.tpl | q62.tpl | q41.tpl | q17.tpl | 299  44  28  102 | 718  47  38  317 | 311  8  6  94 |
q4.tpl | q44.tpl | q92.tpl | q24.tpl | FL  64  34  299 | 885  95  52  662 | 744  73  20  258 |
q99.tpl | q76.tpl | q74.tpl | q48.tpl | 55  84  101  61 | 54  80  325  76 | 12  49  325  175 |
q68.tpl | q23.tpl | q46.tpl | q51.tpl | 69  390  62  235 | 87  1906  96  240 | 162  1094  128  191 |
q83.tpl | q56.tpl | q89.tpl | q79.tpl | 120  60  52  83 | 49  80  67  83 | 17  75  157  146 |
q61.tpl | q42.tpl | q47.tpl | q35.tpl | 56  43  249  82 | 84  48  149  181 | 73  30  111  58 |
q5.tpl | q39.tpl | q66.tpl | q88.tpl | 99  93  83  53 | 164  150  70  100 | 101  94  55  67 |
q76.tpl | q74.tpl | q48.tpl | q49.tpl | 56  101  83  70 | 74  273  76  174 | 25  272  63  167 |

### Throughput test, Parquet format, 100GB

Stream 1 | 2 | 3 | 4 | Hive | SparkSQL | BigSQL |
 | -- | -- | -- | -- | -- | -- | -- |
q96.tpl | q83.tpl | q56.tpl | q89.tpl | 45  77  97  84 | 46  65  104  83 | 24  16  139  136 |
q7.tpl | q32.tpl | q98.tpl | q5.tpl | 113  63  103  159 | 84  64  92  182 | 235  17  117  205 |
q75.tpl | q30.tpl | q59.tpl | q52.tpl | FL  54  192  114 | 378  83  113  72 | 260  25  199  89 |
q44.tpl | q92.tpl | q24.tpl | q62.tpl | 91  49  296  62 | 83  63  568  62 | 2  24  212  24 |
q39.tpl | q66.tpl | q88.tpl | q53.tpl | 203  91  77  107 | 170  84  86  88 | 55  52  121  95 |
q80.tpl | q84.tpl | q2.tpl | q7.tpl | 423  77  159  147 | 421  54  68  89 | 291  14  71  362 |
q32.tpl | q98.tpl | q5.tpl | q39.tpl | 58  102  156  331 | 56  95  134  196 | 10  107  124  56 |
q19.tpl | q58.tpl | q6.tpl | q80.tpl | 110  449  67  395 | 59  98  191  445 | 118  154  69  209 |
q25.tpl | q16.tpl | q27.tpl | q63.tpl | 160  87  116  76 | 303  138  68  59 | 139  27  274  127 |
q78.tpl | q77.tpl | q87.tpl | q72.tpl | 544  136  139  1450 | 1046  239  91  1185 | 490  135  299  248 |
q86.tpl | q40.tpl | q90.tpl | q18.tpl | 62  128  46  102 | 42  113  34  55 | 25  40  23  36 |
q1.tpl | q96.tpl | q83.tpl | q56.tpl | 67  69  89  205 | 87  37  46  75 | 41  45  17  193 |
q91.tpl | q13.tpl | q91.tpl | q13.tpl | 59  133  45  127 | 40  75  45  70 | 14  363  15  384 |
q21.tpl | q36.tpl | q28.tpl | q69.tpl | 73  105  91  127 | 47  73  163  53 | 25  176  366  25 |
q43.tpl | q95.tpl | q68.tpl | q23.tpl | 353  331  137  436 | 53  231  68  1557 | 174  140  219  950 |
q27.tpl | q63.tpl | q8.tpl | q19.tpl | 248  83  93  86 | 66  57  56  57 | 244  150  134  107 |
q94.tpl | q99.tpl | q76.tpl | q74.tpl | 126  72  121  131 | 86  50  65  315 | 40  12  171  303 |
q45.tpl | q3.tpl | q75.tpl | q30.tpl | 67  73  414  56 | 46  52  429  61 | 45  60  454  36 |
q58.tpl | q6.tpl | q80.tpl | q84.tpl | 555  80  461  64 | 88  198  438  51 | 155  50  215  21 |
q64.tpl | q12.tpl | q1.tpl | q96.tpl | 378  62  65  102 | 510  45  68  40 | 721  17  32  57 |
q36.tpl | q28.tpl | q69.tpl | q14.tpl | 107  111  125  609 | 94  155  54  1009 | 115  385  37  1739 |
q33.tpl | q85.tpl | q26.tpl | q10.tpl | 93  80  122  84 | 102  108  47  79 | 79  55  226  48 |
q46.tpl | q51.tpl | q11.tpl | q86.tpl | 113  237  304  54 | 104  201  373  44 | 349  257  1796  32 |
q62.tpl | q41.tpl | q17.tpl | q94.tpl | 56  60  112  74 | 57  30  358  95 | 19  5  49  69 |
q16.tpl | q27.tpl | q63.tpl | q8.tpl | 99  131  103  74 | 164  69  81  59 | 294  463  56  138 |
q10.tpl | q78.tpl | q77.tpl | q87.tpl | 70  603  157  122 | 76  578  355  97 | 92  550  232  338 |
q63.tpl | q8.tpl | q19.tpl | q58.tpl | 77  178  71  498 | 64  62  66  81 | 194  72  84  72 |
q69.tpl | q14.tpl | q21.tpl | q36.tpl | 82  FL  61  109 | 102  1116  45  77 | 62  1961  18  163 |
q60.tpl | q50.tpl | q31.tpl | q37.tpl | 115  95  126  69 | 85  128  126  63 | 86  50  54  33 |
q59.tpl | q52.tpl | q93.tpl | q4.tpl | 205  90  103  FL | 83  64  274  826 | 249  108  2  1879 |
q37.tpl | q81.tpl | q54.tpl | q38.tpl | 92  57  91  136 | 62  92  131  96 | 40  42  208  183 |
q98.tpl | q5.tpl | q39.tpl | q66.tpl | 95  168  236  99 | 65  155  170  67 | 62  180  98  28 |
q85.tpl | q26.tpl | q10.tpl | q78.tpl | 69  68  77  562 | 110  49  79  1159 | 77  103  81  462 |
q70.tpl | q57.tpl | q15.tpl | q43.tpl | 105  193  74  68 | 67  135  52  57 | 119  60  21  125 |
q67.tpl | q82.tpl | q55.tpl | q22.tpl | 793  86  74  546 | 554  77  48  93 | 515  50  69  50 |
q28.tpl | q69.tpl | q14.tpl | q21.tpl | 408  67  FL  67 | 174  54  1026  45 | 273  2  1735  30 |
q81.tpl | q54.tpl | q38.tpl | q97.tpl | 186  95  143  169 | 72  129  91  107 | 29  173  167  238 |
q97.tpl | q61.tpl | q42.tpl | q47.tpl | 223  86  58  259 | 127  59  43  141 | 173  3  29  179 |
q66.tpl | q88.tpl | q53.tpl | q29.tpl | 106  62  78  119 | 65  83  61  256 | 45  111  46  59 |
q90.tpl | q18.tpl | q45.tpl | q3.tpl | 54  85  48  69 | 35  58  40  50 | 15  48  16  157 |
q17.tpl | q94.tpl | q99.tpl | q76.tpl | 157  87  59  89 | 301  99  48  64 | 56  195  11  80 |
q47.tpl | q35.tpl | q67.tpl | q82.tpl | 286  79  782  93 | 200  156  537  81 | 92  135  464  73 |
q95.tpl | q68.tpl | q23.tpl | q46.tpl | 302  130  476  141 | 234  74  2047  83 | 169  376  722  153 |
q92.tpl | q24.tpl | q62.tpl | q41.tpl | 67  323  55  61 | 50  484  42  33 | 56  461  10  3 |
q3.tpl | q75.tpl | q30.tpl | q59.tpl | 80  870  64  219 | 48  302  67  88 | 385  356  10  309 |
q51.tpl | q11.tpl | q86.tpl | q40.tpl | 419  202  58  142 | 222  469  44  107 | 316  1099  18  31 |
q35.tpl | q67.tpl | q82.tpl | q55.tpl | 228  739  126  95 | 177  559  75  48 | 65  632  124  119 |
q49.tpl | q9.tpl | q25.tpl | q16.tpl | 160  111  166  153 | 137  130  270  149 | 204  212  156  227 |
q9.tpl | q25.tpl | q16.tpl | q27.tpl | 112  140  114  158 | 103  333  151  67 | 410  150  117  415 |
q31.tpl | q37.tpl | q81.tpl | q54.tpl | 104  75  55  108 | 142  68  71  144 | 119  47  7  407 |
q11.tpl | q86.tpl | q40.tpl | q90.tpl | 231  54  140  52 | 392  40  129  36 | 1104  28  21  13 |
q93.tpl | q4.tpl | q44.tpl | q92.tpl | 114  FL  115  104 | 276  755  59  47 | 133  1810  176  9 |
q29.tpl | q60.tpl | q50.tpl | q31.tpl | 181  148  99  201 | 329  75  150  129 | 78  125  204  51 |
q38.tpl | q97.tpl | q61.tpl | q42.tpl | 149  149  106  69 | 86  114  64  50 | 205  306  164  31 |
q22.tpl | q33.tpl | q85.tpl | q26.tpl | 589  100  71  87 | 110  68  115  49 | 72  125  137  223 |
q89.tpl | q79.tpl | q73.tpl | q34.tpl | 144  122  64  84 | 62  63  57  70 | 90  268  39  59 |
q15.tpl | q43.tpl | q95.tpl | q68.tpl | 56  77  322  99 | 51  52  206  100 | 16  53  250  200 |
q6.tpl | q80.tpl | q84.tpl | q2.tpl | 79  406  44  112 | 207  465  68  92 | 148  245  12  56 |
q52.tpl | q93.tpl | q4.tpl | q44.tpl | 58  132  FL  82 | 52  250  869  93 | 89  128  1278  85 |
q50.tpl | q31.tpl | q37.tpl | q81.tpl | 101  101  62  72 | 142  124  67  108 | 96  91  92  37 |
q42.tpl | q47.tpl | q35.tpl | q67.tpl | 89  326  77  588 | 45  240  154  581 | 76  183  52  546 |
q41.tpl | q17.tpl | q94.tpl | q99.tpl | 37  129  91  64 | 36  266  85  52 | 3  121  76  12 |
q8.tpl | q19.tpl | q58.tpl | q6.tpl | 63  92  470  69 | 54  69  91  200 | 185  100  97  65 |
q12.tpl | q1.tpl | q96.tpl | q83.tpl | 49  85  79  75 | 46  89  40  52 | 42  23  24  8 |
q20.tpl | q64.tpl | q12.tpl | q1.tpl | 62  390  63  65 | 49  531  47  104 | 19  443  26  18 |
q88.tpl | q53.tpl | q29.tpl | q60.tpl | 53  70  149  8 | 78  77  276  73 | 147  55  125  137 |
q82.tpl | q55.tpl | q22.tpl | q33.tpl | 81  66  572  168 | 76  74  122  77 | 69  50  60  137 |
q23.tpl | q46.tpl | q51.tpl | q11.tpl | 474  104  269  234 | 1534  98  234  339 | 824  115  147  1282 |
q14.tpl | q21.tpl | q36.tpl | q28.tpl | 611  92  114  99 | 986  45  60  175 | 1489  10  126  288 |
q57.tpl | q15.tpl | q43.tpl | q95.tpl | 175  73  65  285 | 143  55  47  231 | 54  28  75  141 |
q65.tpl | q20.tpl | q64.tpl | q12.tpl | 171  66  FL  115 | 152  47  470  50 | 163  11  429  25 |
q71.tpl | q65.tpl | q20.tpl | q64.tpl | 112  192  81  431 | 88  161  54  477 | 106  129  8  437 |
q34.tpl | q70.tpl | q57.tpl | q15.tpl | 81  124  182  70 | 75  67  128  57 | 82  251  61  30 |
q48.tpl | q49.tpl | q9.tpl | q25.tpl | 148  167  121  168 | 56  147  113  275 | 296  176  241  186 |
q30.tpl | q59.tpl | q52.tpl | q93.tpl | 87  214  60  96 | 54  93  52  255 | 39  183  55  114 |
q74.tpl | q48.tpl | q49.tpl | q9.tpl | 294  96  154  91 | 340  62  147  114 | 930  236  144  278 |
q87.tpl | q72.tpl | q71.tpl | q65.tpl | 146  619  128  218 | 104  1234  86  145 | 363  257  67  224 |
q77.tpl | q87.tpl | q72.tpl | q71.tpl | 158  120  1311  130 | 241  97  1215  82 | 144  368  202  101 |
q73.tpl | q34.tpl | q70.tpl | q57.tpl | 120  67  99  198 | 58  72  58  136 | 85  120  84  42 |
q84.tpl | q2.tpl | q7.tpl | q32.tpl | 81  107  115  65 | 45  64  69  52 | 15  89  293  4 |
q54.tpl | q38.tpl | q97.tpl | q61.tpl | 105  114  213  93 | 131  99  125  54 | 284  158  156  86 |
q55.tpl | q22.tpl | q33.tpl | q85.tpl | 97  475  130  67 | 60  113  85  117 | 170  26  141  55 |
q56.tpl | q89.tpl | q79.tpl | q73.tpl | 132  103  130  58 | 74  63  71  57 | 126  95  269  56 |
q2.tpl | q7.tpl | q32.tpl | q98.tpl | 112  134  129  96 | 65  64  53  64 | 74  226  5  61 |
q26.tpl | q10.tpl | q78.tpl | q77.tpl | 73  79  642  125 | 45  82  612  216 | 157  33  510  126 |
q40.tpl | q90.tpl | q18.tpl | q45.tpl | 128  68  99  52 | 116  37  71  40 | 30  16  148  46 |
q72.tpl | q71.tpl | q65.tpl | q20.tpl | 1189  120  207  89 | 1211  91  161  47 | 249  91  275  11 |
q53.tpl | q29.tpl | q60.tpl | q50.tpl | 60  140  104  79 | 66  271  79  126 | 55  123  99  86 |
q79.tpl | q73.tpl | q34.tpl | q70.tpl | 87  107  77  118 | 74  59  101  67 | 167  101  59  207 |
q18.tpl | q45.tpl | q3.tpl | q75.tpl | 81  92  74  243 | 66  40  50  349 | 46  26  86  476 |
q13.tpl | q91.tpl | q13.tpl | q91.tpl | 113  65  131  40 | 70  36  74  43 | 258  12  213  22 |
q24.tpl | q62.tpl | q41.tpl | q17.tpl | 245  64  41  130 | 580  39  35  306 | 372  17  4  177 |
q4.tpl | q44.tpl | q92.tpl | q24.tpl | FL  95  64  262 | 882  68  47  572 | 1605  268  16  233 |
q99.tpl | q76.tpl | q74.tpl | q48.tpl | 54  113  142  86 | 44  63  261  70 | 9  145  261  78 |
q68.tpl | q23.tpl | q46.tpl | q51.tpl | 106  473  101  198 | 67  1407  75  219 | 81  731  405  98 |
q83.tpl | q56.tpl | q89.tpl | q79.tpl | 87  98  108  91 | 51  75  62  64 | 4  55  240  101 |
q61.tpl | q42.tpl | q47.tpl | q35.tpl | 106  69  229  82 | 63  46  161  133 | 41  53  160  27 |
q5.tpl | q39.tpl | q66.tpl | q88.tpl | 149  217  84  55 | 131  160  53  79 | 54  65  41  107 |
q76.tpl | q74.tpl | q48.tpl | q49.tpl | 84  138  87  122 | 54  352  52  142 | 30  348  137  121 |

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
| Query | Hive | SparkSQL | BigSQL
 | -- | -- | -- | -- |
query96.tpl | 54 | 39 | 19 |
query7.tpl | 93 | 67 | 152 |
query75.tpl | 405 | 241 | 206 |
query44.tpl | 103 | 75 | 2 |
query39.tpl | 116 | 175 | 47 |
query80.tpl | 281 | 434 | 136 |
query32.tpl | 76 | 54 | 4 |
query19.tpl | 79 | 62 | 51 |
query25.tpl | FAILED | 263 | 63 |
query78.tpl | 663 | 572 | 359 |
query86.tpl | 66 | 43 | 14 |
query1.tpl | 74 | 67 | 15 |
query91.tpl | 54 | 42 | 5 |
query21.tpl | 64 | 52 | 8 |
query43.tpl | 65 | 50 | 39 |
query27.tpl | 83 | 68 | 148 |
query94.tpl | 75 | 87 | 27 |
query45.tpl | 70 | 44 | 13 |
query58.tpl | 149 | 78 | 37 |
query64.tpl | FAILED | 406 | 284 |
query36.tpl | 81 | 67 | 80 |
query33.tpl | 100 | 72 | 58 |
query46.tpl | 97 | 77 | 107 |
query62.tpl | 54 | 37 | 10 |
query16.tpl | FAILED | 132 | 12 |
query10.tpl | 95 | 69 | 27 |
query63.tpl | 79 | 50 | 45 |
query69.tpl | 104 | 78 | 20 |
query60.tpl | 102 | 69 | 70 |
query59.tpl | 178 | 82 | 86 |
query37.tpl | 75 | 55 | 35 |
query98.tpl | 84 | 56 | 36 |
query85.tpl | 61 | 115 | 28 |
query70.tpl | 136 | 79 | 90 |
query67.tpl | 273 | 508 | 282 |
query28.tpl | 72 | 209 | 389 |
query81.tpl | 80 | 62 | 12 |
query97.tpl | 126 | 104 | 127 |
query66.tpl | FAILED | 72 | 44 |
query90.tpl | 52 | 34 | 13 |
query17.tpl | FAILED | 254 | 46 |
query47.tpl | 116 | 122 | 100 |
query95.tpl | 414 | 189 | 97 |
query92.tpl | 72 | 45 | 9 |
query3.tpl | 65 | 47 | 52 |
query51.tpl | FAILED | 180 | 115 |
query35.tpl | 121 | 113 | 29 |
query49.tpl | 123 | 149 | 111 |
query9.tpl | 71 | 171 | 320 |
query31.tpl | 306 | 122 | 49 |
query11.tpl | FAILED | 324 | 228 |
query93.tpl | 152 | 215 | 77 |
query29.tpl | FAILED | 246 | 52 |
query38.tpl | 107 | 81 | 49 |
query22.tpl | 115 | 104 | 23 |
query89.tpl | 78 | 58 | 51 |
query15.tpl | 71 | 59 | 7 |
query6.tpl | 66 | 167 | 27 |
query52.tpl | 67 | 50 | 36 |
query50.tpl | 213 | 119 | 54 |
query42.tpl | 69 | 47 | 35 |
query41.tpl | 28 | 32 | 4 |
query8.tpl | 78 | 56 | 37 |
query12.tpl | 61 | 44 | 10 |
query20.tpl | 65 | 45 | 4 |
query88.tpl | 58 | 96 | 142 |
query82.tpl | 85 | 74 | 42 |
query23.tpl | FAILED | 1635 | 722 |
query14.tpl | FAILED | 921 | 1059 |
query57.tpl | 86 | 136 | 51 |
query65.tpl | FAILED | 131 | 113 |
query71.tpl | 96 | 76 | 64 |
query34.tpl | 68 | 53 | 41 |
query48.tpl | 59 | 74 | 79 |
query30.tpl | 66 | 56 | 10 |
query74.tpl | 350 | 268 | 334 |
query87.tpl | 115 | 81 | 167 |
query77.tpl | 207 | 196 | 84 |
query73.tpl | 61 | 49 | 36 |
query84.tpl | 57 | 39 | 6 |
query54.tpl | 122 | 139 | 158 |
query55.tpl | 70 | 47 | 36 |
query56.tpl | 99 | 77 | 67 |
query2.tpl | FAILED | 62 | 91 |
query26.tpl | 65 | 52 | 78 |
query40.tpl | 94 | 100 | 12 |
query72.tpl | 146 | 1281 | 157 |
query53.tpl | 80 | 55 | 45 |
query79.tpl | 147 | 70 | 111 |
query18.tpl | 103 | 66 | 31 |
query13.tpl | 59 | 93 | 110 |
query24.tpl | 364 | 516 | 164 |
query4.tpl | FAILED | 836 | 766 |
query99.tpl | 79 | 47 | 19 |
query68.tpl | 98 | 78 | 141 |
query83.tpl | 64 | 44 | 6 |
query61.tpl | 78 | 74 | 102 |
query5.tpl | FAILED | 157 | 125 |
query76.tpl | 88 | 64 | 73 |

### Power test, Parquet format, 100 GB
| Query | Hive | SparkSQL | BigSQL
| -- | -- | -- | -- |
query96.tpl | 64 | 51 | 19 |
query7.tpl | 94 | 87 | 139 |
query75.tpl | 446 | 361 | 200 |
query44.tpl | 100 | 78 | 2 |
query39.tpl | 123 | 170 | 45 |
query80.tpl | 203 | 713 | 131 |
query32.tpl | 100 | 59 | 4 |
query19.tpl | 95 | 82 | 44 |
query25.tpl | 125 | 485 | 57 |
query78.tpl | 765 | 994 | 345 |
query86.tpl | 80 | 52 | 13 |
query1.tpl | 80 | 78 | 15 |
query91.tpl | 61 | 49 | 6 |
query21.tpl | 71 | 54 | 7 |
query43.tpl | 83 | 60 | 37 |
query27.tpl | 93 | 95 | 142 |
query94.tpl | 96 | 126 | 24 |
query45.tpl | 73 | 46 | 13 |
query58.tpl | 135 | 91 | 36 |
query64.tpl | FAILED | 723 | 262 |
query36.tpl | 93 | 78 | 76 |
query33.tpl | 119 | 95 | 49 |
query46.tpl | 132 | 95 | 98 |
query62.tpl | 73 | 47 | 10 |
query16.tpl | FAILED | 219 | 9 |
query10.tpl | 126 | 83 | 22 |
query63.tpl | 88 | 70 | 41 |
query69.tpl | FAILED | 105 | 18 |
query60.tpl | 115 | 91 | 53 |
query59.tpl | FAILED | 132 | 86 |
query37.tpl | 98 | 78 | 29 |
query98.tpl | 93 | 75 | 35 |
query85.tpl | 66 | 152 | 26 |
query70.tpl | 190 | 84 | 87 |
query67.tpl | 244 | 937 | 278 |
query28.tpl | 90 | 227 | 392 |
query81.tpl | FAILED | 62 | 14 |
query97.tpl | 135 | 183 | 132 |
query66.tpl | FAILED | 88 | 43 |
query90.tpl | 59 | 45 | 12 |
query17.tpl | 149 | 447 | 37 |
query47.tpl | 106 | 201 | 99 |
query95.tpl | 420 | 317 | 98 |
query92.tpl | 80 | 50 | 11 |
query3.tpl | 82 | 56 | 50 |
query51.tpl | 283 | 282 | 117 |
query35.tpl | 117 | 131 | 33 |
query49.tpl | 122 | 199 | 114 |
query9.tpl | 114 | 150 | 317 |
query31.tpl | 281 | 158 | 49 |
query11.tpl | FAILED | 508 | 448 |
query93.tpl | 180 | 358 | 79 |
query29.tpl | 208 | 426 | 49 |
query38.tpl | 115 | 107 | 122 |
query22.tpl | 140 | 146 | 18 |
query89.tpl | 117 | 83 | 49 |
query15.tpl | 80 | 64 | 8 |
query6.tpl | 78 | 277 | 37 |
query52.tpl | 87 | 64 | 38 |
query50.tpl | 253 | 221 | 53 |
query42.tpl | 79 | 50 | 37 |
query41.tpl | 27 | 29 | 3 |
query8.tpl | 84 | 64 | 38 |
query12.tpl | 72 | 49 | 10 |
query20.tpl | 78 | 52 | 6 |
query88.tpl | 72 | 134 | 131 |
query82.tpl | 108 | 109 | 39 |
query23.tpl | FAILED | FAILED | 753 |
query14.tpl | 489 | FAILED | 1038 |
query57.tpl | 100 | 151 | 56 |
query65.tpl | FAILED | 228 | 113 |
query71.tpl | 109 | 99 | 64 |
query34.tpl | 77 | 71 | 41 |
query48.tpl | 79 | 93 | 79 |
query30.tpl | 72 | 62 | 10 |
query74.tpl | 358 | 460 | 349 |
query87.tpl | 137 | 118 | 188 |
query77.tpl | 256 | 309 | 82 |
query73.tpl | 72 | 60 | 36 |
query84.tpl | 74 | 49 | 6 |
query54.tpl | 257 | 219 | 159 |
query55.tpl | 82 | 63 | 37 |
query56.tpl | 114 | 81 | 55 |
query2.tpl | FAILED | 84 | 91 |
query26.tpl | 87 | 58 | 78 |
query40.tpl | 100 | 156 | 11 |
query72.tpl | 491 | 2567 | 154 |
query53.tpl | 89 | 77 | 45 |
query79.tpl | 209 | 83 | 111 |
query18.tpl | 128 | 69 | 29 |
query13.tpl | 86 | 87 | 102 |
query24.tpl | 474 | 730 | 162 |
query4.tpl | FAILED | 1065 | 749 |
query99.tpl | 69 | 63 | 18 |
query68.tpl | 115 | 100 | 136 |
query83.tpl | 76 | 48 | 6 |
query61.tpl | 97 | 90 | 101 |
query5.tpl | FAILED | 184 | 126 |
query76.tpl | 104 | 73 | 68 |

### Throughput test, ORC format, 100GB

Stream 1 | 2 | 3 | 4 | Hive | SparkSQL | BigSQL |
 | -- | -- | -- | -- | -- | -- | -- |
q96.tpl | q83.tpl | q56.tpl | q89.tpl | 15  13  8  9 | 75  71  107  75 | 19  21  290  270 |
q7.tpl | q32.tpl | q98.tpl | q5.tpl | 8  9  108  224 | 88  71  72  199 | 382  20  351  505 |
q75.tpl | q30.tpl | q59.tpl | q52.tpl | 729  88  FL  75 | 258  67  102  59 | 506  64  284  145 |
q44.tpl | q92.tpl | q24.tpl | q62.tpl | 107  73  FL  80 | 86  55  538  49 | 2  43  578  27 |
q39.tpl | q66.tpl | q88.tpl | q53.tpl | 126  FL  70  90 | 181  86  101  65 | 194  90  219  184 |
q80.tpl | q84.tpl | q2.tpl | q7.tpl | 370  54  FL  70 | 448  48  74  83 | 602  14  128  690 |
q32.tpl | q98.tpl | q5.tpl | q39.tpl | 56  120  118  104 | 60  71  153  179 | 4  286  384  257 |
q19.tpl | q58.tpl | q6.tpl | q80.tpl | 75  164  FL  348 | 69  98  176  448 | 340  267  132  515 |
q25.tpl | q16.tpl | q27.tpl | q63.tpl | 136  FL  121  98 | 280  140  77  63 | 302  55  595  258 |
q78.tpl | q77.tpl | q87.tpl | q72.tpl | 769  290  171  275 | 624  232  90  1293 | 1220  284  719  380 |
q86.tpl | q40.tpl | q90.tpl | q18.tpl | 68  83  76  88 | 50  112  40  75 | 99  41  40  94 |
q1.tpl | q96.tpl | q83.tpl | q56.tpl | 66  50  63  FL | 83  41  47  78 | 87  108  26  90 |
q91.tpl | q13.tpl | q91.tpl | q13.tpl | 75  42  46  62 | 42  99  44  97 | 37  898  20  1205 |
q21.tpl | q36.tpl | q28.tpl | q69.tpl | 75  77  69  799 | 53  84  223  58 | 28  387  864  88 |
q43.tpl | q95.tpl | q68.tpl | q23.tpl | 73  FL  69  FL | 52  184  82  1813 | 430  244  905  1785 |
q27.tpl | q63.tpl | q8.tpl | q19.tpl | 271  96  65  77 | 70  60  58  68 | 898  220  319  362 |
q94.tpl | q99.tpl | q76.tpl | q74.tpl | FL  67  350  263 | 92  50  69  277 | 274  52  437  1232 |
q45.tpl | q3.tpl | q75.tpl | q30.tpl | 67  68  FL  65 | 46  53  259  55 | 60  155  553  21 |
q58.tpl | q6.tpl | q80.tpl | q84.tpl | 120  FL  327  64 | 83  151  472  43 | 135  167  812  15 |
q64.tpl | q12.tpl | q1.tpl | q96.tpl | FL  86  88  54 | 432  47  81  43 | 1412  22  73  52 |
q36.tpl | q28.tpl | q69.tpl | q14.tpl | 118  79  194  511 | 75  224  54  1002 | 522  838  68  2647 |
q33.tpl | q85.tpl | q26.tpl | q10.tpl | 121  57  56  107 | 81  119  54  75 | 281  251  219  64 |
q46.tpl | q51.tpl | q11.tpl | q86.tpl | 97  FL  FL  52 | 85  340  321  44 | 707  595  2729  40 |
q62.tpl | q41.tpl | q17.tpl | q94.tpl | 58  45  121  85 | 45  33  265  91 | 149  4  220  135 |
q16.tpl | q27.tpl | q63.tpl | q8.tpl | FL  72  79  43 | 133  75  58  58 | 107  488  122  153 |
q10.tpl | q78.tpl | q77.tpl | q87.tpl | 107  732  457  118 | 76  581  229  81 | 137  1540  259  647 |
q63.tpl | q8.tpl | q19.tpl | q58.tpl | 87  248  54  200 | 63  57  66  81 | 229  147  123  330 |
q69.tpl | q14.tpl | q21.tpl | q36.tpl | FL  FL  79  78 | 84  1021  51  78 | 69  2819  14  521 |
q60.tpl | q50.tpl | q31.tpl | q37.tpl | 148  113  211  67 | 83  122  130  64 | 199  168  102  108 |
q59.tpl | q52.tpl | q93.tpl | q4.tpl | FL  52  82  FL | 95  59  233  896 | 291  103  1  FL |
q37.tpl | q81.tpl | q54.tpl | q38.tpl | 78  100  190  135 | 61  70  139  84 | 250  79  828  FL |
q98.tpl | q5.tpl | q39.tpl | q66.tpl | 58  193  91  211 | 64  152  140  76 | 147  295  159  FL |
q85.tpl | q26.tpl | q10.tpl | q78.tpl | 82  73  103  FL | 172  56  71  607 | 99  223  69  FL |
q70.tpl | q57.tpl | q15.tpl | q43.tpl | 271  92  54  63 | 85  121  58  54 | 302  133  21  FL |
q67.tpl | q82.tpl | q55.tpl | q22.tpl | 395  101  87  170 | 507  75  55  128 | 1248  189  130  FL |
q28.tpl | q69.tpl | q14.tpl | q21.tpl | 69  97  FL  75 | 214  60  998  49 | 745  3  FL  FL |
q81.tpl | q54.tpl | q38.tpl | q97.tpl | 115  444  129  201 | 59  131  88  109 | 58  332  FL  FL |
q97.tpl | q61.tpl | q42.tpl | q47.tpl | 177  62  55  191 | 112  78  48  136 | 272  2  FL  FL |
q66.tpl | q88.tpl | q53.tpl | q29.tpl | FL  74  68  113 | 75  97  59  250 | 101  213  FL  FL |
q90.tpl | q18.tpl | q45.tpl | q3.tpl | 65  113  FL  72 | 39  73  46  55 | FL  224  FL  FL |
q17.tpl | q94.tpl | q99.tpl | q76.tpl | 194  161  45  102 | 268  90  49  67 | 143  204  FL  FL |
q47.tpl | q35.tpl | q67.tpl | q82.tpl | 192  139  447  78 | 147  125  530  72 | 258  119  FL  FL |
q95.tpl | q68.tpl | q23.tpl | q46.tpl | FL  96  FL  103 | 197  84  1774  89 | 425  385  FL  FL |
q92.tpl | q24.tpl | q62.tpl | q41.tpl | 78  FL  67  66 | 49  546  42  38 | 116  513  FL  FL |
q3.tpl | q75.tpl | q30.tpl | q59.tpl | 60  FL  83  212 | 55  259  59  90 | 381  709  FL  FL |
q51.tpl | q11.tpl | q86.tpl | q40.tpl | FL  FL  56  101 | 223  321  42  115 | 468  2192  FL  FL |
q35.tpl | q67.tpl | q82.tpl | q55.tpl | 123  377  82  80 | 127  502  75  53 | 62  1064  FL  FL |
q49.tpl | q9.tpl | q25.tpl | q16.tpl | 98  94  134  FL | 167  193  272  143 | 450  616  FL  FL |
q9.tpl | q25.tpl | q16.tpl | q27.tpl | 63  151  FL  147 | 168  290  140  70 | 512  134  FL  FL |
q31.tpl | q37.tpl | q81.tpl | q54.tpl | 149  74  97  386 | 122  67  71  148 | 132  213  FL  FL |
q11.tpl | q86.tpl | q40.tpl | q90.tpl | FL  55  107  64 | 320  42  107  41 | 577  59  FL  65 |
q93.tpl | q4.tpl | q44.tpl | q92.tpl | 85  FL  97  73 | 233  851  84  50 | 143  3322  FL  25 |
q29.tpl | q60.tpl | q50.tpl | q31.tpl | 83  98  113  145 | 246  80  131  132 | 85  477  FL  232 |
q38.tpl | q97.tpl | q61.tpl | q42.tpl | 144  216  78  78 | 83  119  81  53 | 91  487  FL  239 |
q22.tpl | q33.tpl | q85.tpl | q26.tpl | 150  71  77  93 | 134  80  121  51 | 35  228  135  550 |
q89.tpl | q79.tpl | q73.tpl | q34.tpl | 75  82  78  93 | 61  78  55  66 | 164  460  189  255 |
q15.tpl | q43.tpl | q95.tpl | q68.tpl | 52  95  FL  97 | 58  50  224  83 | 20  340  398  551 |
q6.tpl | q80.tpl | q84.tpl | q2.tpl | 96  345  58  FL | 172  475  49  77 | 64  663  28  157 |
q52.tpl | q93.tpl | q4.tpl | q44.tpl | 81  81  FL  134 | 54  229  775  91 | 51  245  3568  204 |
q50.tpl | q31.tpl | q37.tpl | q81.tpl | 116  269  62  85 | 120  125  61  72 | 269  138  300  18 |
q42.tpl | q47.tpl | q35.tpl | q67.tpl | 89  154  121  428 | 48  141  162  495 | 469  297  165  1461 |
q41.tpl | q17.tpl | q94.tpl | q99.tpl | 36  346  129  54 | 34  256  87  48 | 4  86  153  24 |
q8.tpl | q19.tpl | q58.tpl | q6.tpl | FL  79  167  83 | 58  61  88  184 | 167  191  143  93 |
q12.tpl | q1.tpl | q96.tpl | q83.tpl | 78  92  53  175 | 46  62  41  44 | 22  79  32  15 |
q20.tpl | q64.tpl | q12.tpl | q1.tpl | 77  FL  62  60 | 47  448  46  82 | 11  1044  26  26 |
q88.tpl | q53.tpl | q29.tpl | q60.tpl | 71  84  99  81 | 95  57  257  82 | 187  237  280  159 |
q82.tpl | q55.tpl | q22.tpl | q33.tpl | 78  74  213  81 | 71  51  111  78 | 93  199  136  186 |
q23.tpl | q46.tpl | q51.tpl | q11.tpl | FL  106  FL  FL | 1503  90  191  340 | 1535  349  967  2580 |
q14.tpl | q21.tpl | q36.tpl | q28.tpl | FL  86  88  76 | 967  47  77  236 | 2627  21  195  1235 |
q57.tpl | q15.tpl | q43.tpl | q95.tpl | 115  62  90  FL | 115  59  49  181 | 145  37  63  622 |
q65.tpl | q20.tpl | q64.tpl | q12.tpl | FL  75  FL  64 | 148  47  426  44 | 348  16  1373  153 |
q71.tpl | q65.tpl | q20.tpl | q64.tpl | 128  FL  66  FL | 85  150  48  441 | 187  320  30  1026 |
q34.tpl | q70.tpl | q57.tpl | q15.tpl | 83  222  145  61 | 66  78  161  62 | 155  326  119  14 |
q48.tpl | q49.tpl | q9.tpl | q25.tpl | 82  194  103  131 | 77  156  175  282 | 747  571  884  292 |
q30.tpl | q59.tpl | q52.tpl | q93.tpl | 80  180  67  92 | 58  95  52  224 | 35  275  259  291 |
q74.tpl | q48.tpl | q49.tpl | q9.tpl | FL  74  109  91 | 298  70  167  185 | 1443  505  519  635 |
q87.tpl | q72.tpl | q71.tpl | q65.tpl | 158  313  83  FL | 88  1421  83  137 | 671  410  260  499 |
q77.tpl | q87.tpl | q72.tpl | q71.tpl | 259  138  294  97 | 211  80  1512  79 | 416  562  395  208 |
q73.tpl | q34.tpl | q70.tpl | q57.tpl | 82  68  206  102 | 57  66  79  131 | 211  175  707  207 |
q84.tpl | q2.tpl | q7.tpl | q32.tpl | 83  FL  76  63 | 45  72  76  57 | 16  312  541  12 |
q54.tpl | q38.tpl | q97.tpl | q61.tpl | 145  143  178  52 | 128  79  114  68 | 539  377  287  3 |
q55.tpl | q22.tpl | q33.tpl | q85.tpl | 75  193  96  60 | 52  103  78  110 | 225  37  171  109 |
q56.tpl | q89.tpl | q79.tpl | q73.tpl | 76  102  105  87 | 73  58  73  56 | 307  75  474  123 |
q2.tpl | q7.tpl | q32.tpl | q98.tpl | FL  88  75  86 | 72  65  55  64 | 186  186  15  106 |
q26.tpl | q10.tpl | q78.tpl | q77.tpl | 63  116  877  294 | 51  69  585  221 | 230  35  1119  338 |
q40.tpl | q90.tpl | q18.tpl | q45.tpl | 94  50  72  645 | 104  35  76  45 | 27  18  180  104 |
q72.tpl | q71.tpl | q65.tpl | q20.tpl | 255  75  FL  49 | 1296  78  149  50 | 373  68  347  36 |
q53.tpl | q29.tpl | q60.tpl | q50.tpl | 58  265  FL  100 | 61  261  81  124 | 270  59  279  278 |
q79.tpl | q73.tpl | q34.tpl | q70.tpl | 84  59  62  155 | 76  53  71  79 | 349  44  147  437 |
q18.tpl | q45.tpl | q3.tpl | q75.tpl | 81  FL  89  FL | 68  45  53  259 | 233  19  188  509 |
q13.tpl | q91.tpl | q13.tpl | q91.tpl | 60  57  91  56 | 101  42  104  45 | 427  7  649  19 |
q24.tpl | q62.tpl | q41.tpl | q17.tpl | 776  51  37  209 | 577  43  36  259 | 355  11  5  176 |
q4.tpl | q44.tpl | q92.tpl | q24.tpl | FL  85  101  FL | 824  89  55  523 | 2359  75  30  473 |
q99.tpl | q76.tpl | q74.tpl | q48.tpl | 71  166  FL  51 | 50  70  271  67 | 19  75  1273  473 |
q68.tpl | q23.tpl | q46.tpl | q51.tpl | 68  629  74  471 | 81  1841  82  208 | 189  877  260  650 |
q83.tpl | q56.tpl | q89.tpl | q79.tpl | 85  57  77  77 | 45  73  58  72 | 6  81  171  431 |
q61.tpl | q42.tpl | q47.tpl | q35.tpl | 58  51  162  100 | 81  53  132  105 | 195  90  532  130 |
q5.tpl | q39.tpl | q66.tpl | q88.tpl | 112  68  492  70 | 162  151  63  91 | 142  123  97  287 |
q76.tpl | q74.tpl | q48.tpl | q49.tpl | 130  152  48  172 | 69  253  71  154 | 80  574  184  320 |

### Throughput test, Parquet format, 100GB

Stream 1 | 2 | 3 | 4 | Hive | SparkSQL | BigSQL |
 | -- | -- | -- | -- | -- | -- | -- |
q96.tpl | q83.tpl | q56.tpl | q89.tpl | 80  135  209  128 | 73  55  116  96 | 27  19  294  306 |
q7.tpl | q32.tpl | q98.tpl | q5.tpl | 124  95  113  FL | 107  91  93  210 | 423  26  289  465 |
q75.tpl | q30.tpl | q59.tpl | q52.tpl | 625  105  607  104 | 397  76  130  68 | 505  41  235  193 |
q44.tpl | q92.tpl | q24.tpl | q62.tpl | 85  109  696  124 | 102  68  863  50 | 2  54  623  28 |
q39.tpl | q66.tpl | q88.tpl | q53.tpl | 156  650  102  89 | 195  123  130  76 | 126  119  213  176 |
q80.tpl | q84.tpl | q2.tpl | q7.tpl | 582  131  FL  149 | 752  59  87  103 | 728  19  138  621 |
q32.tpl | q98.tpl | q5.tpl | q39.tpl | 148  140  FL  168 | 67  79  181  211 | 29  229  303  219 |
q19.tpl | q58.tpl | q6.tpl | q80.tpl | 147  262  119  556 | 79  106  209  755 | 259  313  133  567 |
q25.tpl | q16.tpl | q27.tpl | q63.tpl | 194  FL  129  114 | 470  243  88  81 | 310  83  585  257 |
q78.tpl | q77.tpl | q87.tpl | q72.tpl | 1735  1936  170  282 | 1044  324  127  2614 | 1294  354  675  399 |
q86.tpl | q40.tpl | q90.tpl | q18.tpl | 70  128  130  154 | 53  169  49  77 | 142  45  22  64 |
q1.tpl | q96.tpl | q83.tpl | q56.tpl | FL  67  96  291 | 82  52  53  95 | 136  92  19  148 |
q91.tpl | q13.tpl | q91.tpl | q13.tpl | 73  91  71  115 | 45  111  42  98 | 23  648  22  851 |
q21.tpl | q36.tpl | q28.tpl | q69.tpl | 101  105  104  181 | 66  91  280  63 | 35  372  1088  109 |
q43.tpl | q95.tpl | q68.tpl | q23.tpl | 95  567  204  FL | 65  322  92  FL | 396  351  661  1748 |
q27.tpl | q63.tpl | q8.tpl | q19.tpl | 125  106  103  72 | 96  77  63  75 | 808  343  400  434 |
q94.tpl | q99.tpl | q76.tpl | q74.tpl | 292  95  187  FL | 127  57  83  471 | 146  66  346  1064 |
q45.tpl | q3.tpl | q75.tpl | q30.tpl | 106  129  1426  63 | 51  65  400  59 | 115  136  567  55 |
q58.tpl | q6.tpl | q80.tpl | q84.tpl | 199  90  517  125 | 106  207  781  55 | 337  213  585  24 |
q64.tpl | q12.tpl | q1.tpl | q96.tpl | 523  94  78  75 | 700  52  80  47 | 1217  26  52  63 |
q36.tpl | q28.tpl | q69.tpl | q14.tpl | 96  106  146  763 | 107  253  62  FL | 161  1034  59  2398 |
q33.tpl | q85.tpl | q26.tpl | q10.tpl | 96  96  110  134 | 92  171  62  106 | 143  284  204  127 |
q46.tpl | q51.tpl | q11.tpl | q86.tpl | 174  FL  907  94 | 105  314  516  52 | 512  576  2968  89 |
q62.tpl | q41.tpl | q17.tpl | q94.tpl | 83  32  1007  125 | 51  38  459  132 | 135  7  158  202 |
q16.tpl | q27.tpl | q63.tpl | q8.tpl | 178  123  117  72 | 240  105  74  66 | 392  672  186  192 |
q10.tpl | q78.tpl | q77.tpl | q87.tpl | 147  1546  490  174 | 94  1014  329  139 | 41  2588  303  751 |
q63.tpl | q8.tpl | q19.tpl | q58.tpl | 90  61  111  184 | 75  61  82  103 | 101  233  113  388 |
q69.tpl | q14.tpl | q21.tpl | q36.tpl | 583  FL  74  102 | 115  FL  60  90 | 46  2307  29  456 |
q60.tpl | q50.tpl | q31.tpl | q37.tpl | 133  514  FL  90 | 102  186  173  76 | 210  135  120  134 |
q59.tpl | q52.tpl | q93.tpl | q4.tpl | FL  86  FL  FL | 118  66  389  1380 | 700  76  2  4910 |
q37.tpl | q81.tpl | q54.tpl | q38.tpl | 84  90  181  152 | 82  73  214  123 | 210  51  788  431 |
q98.tpl | q5.tpl | q39.tpl | q66.tpl | 132  FL  158  176 | 72  188  193  96 | 93  624  189  70 |
q85.tpl | q26.tpl | q10.tpl | q78.tpl | 54  147  145  1013 | 158  61  95  1118 | 81  207  52  1308 |
q70.tpl | q57.tpl | q15.tpl | q43.tpl | FL  129  83  80 | 92  167  72  64 | 219  80  34  224 |
q67.tpl | q82.tpl | q55.tpl | q22.tpl | 383  118  74  208 | 887  106  62  157 | 1406  183  158  87 |
q28.tpl | q69.tpl | q14.tpl | q21.tpl | 130  FL  FL  95 | 285  61  FL  69 | 882  9  2515  43 |
q81.tpl | q54.tpl | q38.tpl | q97.tpl | 79  358  270  198 | 65  223  111  168 | 47  1157  550  470 |
q97.tpl | q61.tpl | q42.tpl | q47.tpl | 179  123  71  147 | 177  90  55  217 | 586  3  138  272 |
q66.tpl | q88.tpl | q53.tpl | q29.tpl | FL  73  80  424 | 86  130  80  441 | 240  237  496  252 |
q90.tpl | q18.tpl | q45.tpl | q3.tpl | 75  162  75  80 | 50  77  48  66 | 50  211  78  484 |
q17.tpl | q94.tpl | q99.tpl | q76.tpl | 183  FL  82  100 | 508  127  55  76 | 214  220  19  370 |
q47.tpl | q35.tpl | q67.tpl | q82.tpl | 159  218  359  108 | 240  175  928  104 | 386  134  1044  338 |
q95.tpl | q68.tpl | q23.tpl | q46.tpl | 787  190  FL  399 | 339  90  FL  112 | 475  450  1573  393 |
q92.tpl | q24.tpl | q62.tpl | q41.tpl | 80  FL  67  43 | 54  896  53  41 | 65  371  17  5 |
q3.tpl | q75.tpl | q30.tpl | q59.tpl | 72  365  78  FL | 62  413  64  137 | 256  447  33  376 |
q51.tpl | q11.tpl | q86.tpl | q40.tpl | 950  FL  75  154 | 329  509  47  169 | 493  2336  20  35 |
q35.tpl | q67.tpl | q82.tpl | q55.tpl | 110  413  88  86 | 180  865  110  62 | 71  1243  58  61 |
q49.tpl | q9.tpl | q25.tpl | q16.tpl | 228  105  720  FL | 213  182  503  244 | 566  583  151  128 |
q9.tpl | q25.tpl | q16.tpl | q27.tpl | 103  346  218  121 | 185  485  210  91 | 655  264  305  278 |
q31.tpl | q37.tpl | q81.tpl | q54.tpl | 253  95  492  638 | 176  77  83  204 | 135  122  46  603 |
q11.tpl | q86.tpl | q40.tpl | q90.tpl | FL  80  160  72 | 526  49  170  49 | 1402  45  94  20 |
q93.tpl | q4.tpl | q44.tpl | q92.tpl | 346  FL  124  100 | 388  1232  83  60 | 454  3461  256  20 |
q29.tpl | q60.tpl | q50.tpl | q31.tpl | 341  163  506  FL | 452  98  225  178 | 315  441  151  390 |
q38.tpl | q97.tpl | q61.tpl | q42.tpl | 316  197  106  62 | 121  181  87  54 | 429  682  3  178 |
q22.tpl | q33.tpl | q85.tpl | q26.tpl | 179  124  79  69 | 158  105  152  62 | 55  202  110  198 |
q89.tpl | q79.tpl | q73.tpl | q34.tpl | 99  149  82  71 | 86  86  74  103 | 342  320  134  94 |
q15.tpl | q43.tpl | q95.tpl | q68.tpl | 99  81  776  139 | 66  69  363  93 | 41  113  600  282 |
q6.tpl | q80.tpl | q84.tpl | q2.tpl | 93  482  108  FL | 324  768  54  89 | 262  545  36  151 |
q52.tpl | q93.tpl | q4.tpl | q44.tpl | 85  FL  FL  118 | 64  432  1434  106 | 189  285  4488  206 |
q50.tpl | q31.tpl | q37.tpl | q81.tpl | 453  557  98  231 | 208  183  76  60 | 156  253  144  50 |
q42.tpl | q47.tpl | q35.tpl | q67.tpl | 64  154  172  428 | 49  205  134  968 | 133  305  110  927 |
q41.tpl | q17.tpl | q94.tpl | q99.tpl | 56  FL  138  89 | 37  455  135  66 | 5  182  101  33 |
q8.tpl | q19.tpl | q58.tpl | q6.tpl | 93  8  FL  73 | 59  75  94  218 | 325  159  183  181 |
q12.tpl | q1.tpl | q96.tpl | q83.tpl | 79  8  8  107 | 60  83  52  59 | 86  51  50  29 |
q20.tpl | q64.tpl | q12.tpl | q1.tpl | 79  7  8  96 | 55  769  50  83 | 13  786  29  87 |
q88.tpl | q53.tpl | q29.tpl | q60.tpl | 90  9  7  176 | 144  92  489  96 | 273  292  124  228 |
q82.tpl | q55.tpl | q22.tpl | q33.tpl | 89  7  8  185 | 121  63  162  91 | 315  302  45  199 |
q23.tpl | q46.tpl | q51.tpl | q11.tpl | FL  7  8  FL | FL  115  324  547 | 1592  399  602  2169 |
q14.tpl | q21.tpl | q36.tpl | q28.tpl | 7  6  8  122 | FL  59  100  269 | 2057  31  371  714 |
q57.tpl | q15.tpl | q43.tpl | q95.tpl | 8  8  7  705 | 174  79  71  332 | 131  32  65  272 |
q65.tpl | q20.tpl | q64.tpl | q12.tpl | 8  7  7  89 | 228  56  765  53 | 433  10  817  33 |
q71.tpl | q65.tpl | q20.tpl | q64.tpl | 7  7  8  FL | 106  237  55  724 | 312  471  15  1100 |
q34.tpl | q70.tpl | q57.tpl | q15.tpl | 8  6  7  7 | 94  95  163  68 | 102  447  100  24 |
q48.tpl | q49.tpl | q9.tpl | q25.tpl | 7  8  7  8 | 93  226  185  451 | 231  701  616  300 |
q30.tpl | q59.tpl | q52.tpl | q93.tpl | 8  6  7  7 | 61  149  65  378 | 60  270  138  252 |
q74.tpl | q48.tpl | q49.tpl | q9.tpl | 7  8  8  8 | 513  88  214  168 | 1494  440  689  624 |
q87.tpl | q72.tpl | q71.tpl | q65.tpl | 7  7  8  8 | 122  2595  113  220 | 323  373  247  248 |
q77.tpl | q87.tpl | q72.tpl | q71.tpl | 7  7  7  7 | 345  120  2919  102 | 524  680  379  310 |
q73.tpl | q34.tpl | q70.tpl | q57.tpl | 7  95  8  8 | 74  98  97  158 | 179  196  532  184 |
q84.tpl | q2.tpl | q7.tpl | q32.tpl | 7  FL  107  7 | 51  90  90  58 | 15  188  600  18 |
q54.tpl | q38.tpl | q97.tpl | q61.tpl | 7  156  202  8 | 199  113  173  82 | 665  402  524  3 |
q55.tpl | q22.tpl | q33.tpl | q85.tpl | 8  188  151  7 | 65  151  105  162 | 303  70  427  154 |
q56.tpl | q89.tpl | q79.tpl | q73.tpl | 7  102  432  7 | 102  91  99  77 | 315  474  341  159 |
q2.tpl | q7.tpl | q32.tpl | q98.tpl | 8  102  97  7 | 84  82  68  76 | 237  368  11  408 |
q26.tpl | q10.tpl | q78.tpl | q77.tpl | 104  130  982  7 | 68  93  1080  305 | 311  46  1067  431 |
q40.tpl | q90.tpl | q18.tpl | q45.tpl | 154  62  159  8 | 166  46  88  53 | 51  26  135  50 |
q72.tpl | q71.tpl | q65.tpl | q20.tpl | 271  140  FL  7 | 2441  103  236  56 | 376  144  563  5 |
q53.tpl | q29.tpl | q60.tpl | q50.tpl | 92  225  92  8 | 71  464  97  213 | 214  159  200  159 |
q79.tpl | q73.tpl | q34.tpl | q70.tpl | 361  97  91  7 | 90  77  88  97 | 464  159  100  378 |
q18.tpl | q45.tpl | q3.tpl | q75.tpl | 218  79  124  719 | 88  51  57  386 | 131  43  231  488 |
q13.tpl | q91.tpl | q13.tpl | q91.tpl | 91  67  30  49 | 97  47  101  44 | 828  22  759  14 |
q24.tpl | q62.tpl | q41.tpl | q17.tpl | 357  59  7  215 | 953  53  33  517 | 743  65  7  97 |
q4.tpl | q44.tpl | q92.tpl | q24.tpl | FL  134  7  FL | 1533  99  63  861 | 3357  295  73  665 |
q99.tpl | q76.tpl | q74.tpl | q48.tpl | FL  102  7  7 | 62  77  493  85 | 29  235  1401  192 |
q68.tpl | q23.tpl | q46.tpl | q51.tpl | 6  FL  7  7 | 89  FL  108  330 | 388  1511  563  578 |
q83.tpl | q56.tpl | q89.tpl | q79.tpl | 7  6  6  7 | 46  82  89  94 | 9  174  235  375 |
q61.tpl | q42.tpl | q47.tpl | q35.tpl | 7  8  6  7 | 95  47  212  182 | 461  169  234  122 |
q5.tpl | q39.tpl | q66.tpl | q88.tpl | 7  7  5  7 | 185  185  78  131 | 382  270  44  244 |
q76.tpl | q74.tpl | q48.tpl | q49.tpl | 7  7  6  6 | 81  469  74  191 | 176  865  100  466 |
