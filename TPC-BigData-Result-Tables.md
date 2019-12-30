# Here are result tables

# Environment description #1

HDP 2.6.5 and IBM BigSQL 5.3<br/>
3 management nodes and 5 data nodes<br/>
RedHat 7.6<br/>
16 GB memory<br/>
8 cores

## Power Test, Parquet files, 100GB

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

## Throughput test, Parquet format, 100GB

<tablelabel table="2"/>

Stream 1 | 2 | 3 | 4 | Hive 2.1 | SparkSQL 2.3 | BigSQL 5.0
|  -- | -- | -- | -- | -- | -- | -- |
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

## Power Test,ORC files, 100GB<br/>

<tablelabel table="3"/>

| Query | Hive 2.1 | SparkSQL 2.3 | BigSQL 5.0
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



