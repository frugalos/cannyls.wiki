# ベンチマーク実行環境
* CPU
    * 32 * `Intel(R) Xeon(R) CPU E5-2630L v3 @ 1.80GHz`
* RAM
    * 62GB
* Disk(HDD)
```
smartctl 6.2 2013-07-26 r3841 [x86_64-linux-3.10.0-327.10.1.el7.x86_64] (local build)
Copyright (C) 2002-13, Bruce Allen, Christian Franke, www.smartmontools.org

=== START OF INFORMATION SECTION ===
Vendor:               HP
Product:              LOGICAL VOLUME
Revision:             2.10
User Capacity:        3,000,559,427,584 bytes [3.00 TB]
Logical block size:   512 bytes
Device type:          disk
```
* OS
    * `Scientific Linux release 7.2 (Nitrogen)`
    * `Linux version 3.10.0-327.10.1.el7.x86_64`
* RocksDB
    * 基本的には公開の実装を使っている https://github.com/brianfrankcooper/YCSB/tree/master/rocksdb
    * ただし、データ圧縮は行わない
        * デフォルトでは`Snappy`と呼ばれるアルゴリズムが用いられる: https://github.com/facebook/rocksdb/wiki/Compression
    * データ圧縮を行わない点は以下を考慮してのものである
        * YCSBではランダムに生成したデータを用いているため、圧縮が有意に働かない可能性が高いから。
        * Cannyls側ではデータ圧縮を行わないから。CannylsとRocksDBは抜本的にアーキテクチャが異なるため、その部分の差に集中したい。

# Valueサイズが10Mbyte
```
# workloads/workload_heavy2

# 1件15MByteのデータで、1万件のデータストアを作る。
# したがってデータセットのサイズは150GB
recordcount=10000 # 1万件のデータストア
fieldcount=5
fieldlength=3000000 # 3MByte * 5 = 15Mbyte

# 操作は全部で1万回行われる　内訳は、約50%が読み込み、約50%が更新
operationcount=10000
readproportion=0.5
updateproportion=0.5

# keyアクセス要求は一様分布（ランダムリード・ライトに近くなる)
requestdistribution=uniform
```

## BerkeleyDB
### Load
#### Progress
```
[dmcadmin@dfs-test03 YCSBfork]$ ./bin/ycsb load berkeleydb -s -P workloads/workload_heavy2 -p bdb.db_dir=bdb_wks
Loading workload...
Starting test.
bdb_wks
2018-09-21 13:30:02:594 0 sec: 0 operations; est completion in 0 second 
[init] bdb has 0-entries
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
2018-09-21 13:30:12:556 10 sec: 111 operations; 11.1 current ops/sec; est completion in 14 minutes [INSERT: Count=111, Max=445951, Min=67072, Avg=87507.6, 90=104895, 99=232575, 99.9=445951, 99.99=445951] 
2018-09-21 13:30:22:556 20 sec: 237 operations; 12.6 current ops/sec; est completion in 13 minutes [INSERT: Count=126, Max=537087, Min=65664, Avg=79296.76, 90=90751, 99=268287, 99.9=537087, 99.99=537087] 
2018-09-21 13:30:32:556 30 sec: 367 operations; 13 current ops/sec; est completion in 13 minutes [INSERT: Count=130, Max=388351, Min=66432, Avg=77095.88, 90=81663, 99=199295, 99.9=388351, 99.99=388351] 
...
...
...
2018-09-21 13:46:02:556 960 sec: 9759 operations; 9.5 current ops/sec; est completion in 24 seconds [INSERT: Count=95, Max=1082367, Min=69952, Avg=106175.33, 90=105663, 99=211199, 99.9=1082367, 99.99=1082367] 
2018-09-21 13:46:12:556 970 sec: 9857 operations; 9.8 current ops/sec; est completion in 15 seconds [INSERT: Count=99, Max=314367, Min=79296, Avg=101399.92, 90=102847, 99=236671, 99.9=314367, 99.99=314367] 
2018-09-21 13:46:22:556 980 sec: 9953 operations; 9.6 current ops/sec; est completion in 5 second [INSERT: Count=95, Max=1073151, Min=72576, Avg=104244.21, 90=102655, 99=155135, 99.9=1073151, 99.99=1073151] 
[cleanup] bdb has 10000-entries
2018-09-21 13:46:27:585 985 sec: 10000 operations; 9.35 current ops/sec; [CLEANUP: Count=1, Max=197119, Min=196992, Avg=197056, 90=197119, 99=197119, 99.9=197119, 99.99=197119] [INSERT: Count=47, Max=230015, Min=90304, Avg=104756.43, 90=106111, 99=230015, 99.9=230015, 99.99=230015] 
```

#### Result
```
[OVERALL], RunTime(ms), 985029
[OVERALL], Throughput(ops/sec), 10.151985373019475
[TOTAL_GCS_PS_Scavenge], Count, 411
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 43471
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 4.4131695615052955
[TOTAL_GCS_PS_MarkSweep], Count, 60
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 45650
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 4.6343813227833905
[TOTAL_GCs], Count, 471
[TOTAL_GC_TIME], Time(ms), 89121
[TOTAL_GC_TIME_%], Time(%), 9.047550884288686
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 197056.0
[CLEANUP], MinLatency(us), 196992
[CLEANUP], MaxLatency(us), 197119
[CLEANUP], 95thPercentileLatency(us), 197119
[CLEANUP], 99thPercentileLatency(us), 197119
[INSERT], Operations, 10000
[INSERT], AverageLatency(us), 98425.592
[INSERT], MinLatency(us), 62304
[INSERT], MaxLatency(us), 1557503
[INSERT], 95thPercentileLatency(us), 108991
[INSERT], 99thPercentileLatency(us), 239231
[INSERT], Return=OK, 10000
```

### Run
#### Progress
```
[dmcadmin@dfs-test03 YCSBfork]$ sudo -E ./bin/ycsb run berkeleydb -s -P workloads/workload_heavy2 -p bdb.db_dir=bdb_wks                                                                                                                                                         

Loading workload...
Starting test.
bdb_wks
2018-09-21 13:51:05:691 0 sec: 0 operations; est completion in 0 second 
[init] bdb has 10000-entries
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
2018-09-21 13:51:15:644 10 sec: 31 operations; 3.1 current ops/sec; est completion in 53 minutes [READ: Count=22, Max=349439, Min=35552, Avg=169698.91, 90=279551, 99=349439, 99.9=349439, 99.99=349439] [UPDATE: Count=9, Max=398847, Min=120896, Avg=214627.56, 90=293887, 99=398847, 99.9=398847, 99.99=398847] 
2018-09-21 13:51:25:644 20 sec: 70 operations; 3.9 current ops/sec; est completion in 47 minutes [READ: Count=16, Max=315903, Min=30336, Avg=192064.5, 90=286975, 99=315903, 99.9=315903, 99.99=315903] [UPDATE: Count=23, Max=465663, Min=129088, Avg=302598.96, 90=400383, 99=465663, 99.9=465663, 99.99=465663] 
2018-09-21 13:51:35:644 30 sec: 115 operations; 4.5 current ops/sec; est completion in 42 minutes [READ: Count=28, Max=491263, Min=32720, Avg=173491.14, 90=317695, 99=491263, 99.9=491263, 99.99=491263] [UPDATE: Count=17, Max=695295, Min=113472, Avg=305528.47, 90=384511, 99=695295, 99.9=695295, 99.99=695295] 
...
...
...
2018-09-21 14:30:55:644 2390 sec: 9947 operations; 4.2 current ops/sec; est completion in 13 seconds [READ: Count=18, Max=346367, Min=29008, Avg=206839.56, 90=318719, 99=346367, 99.9=346367, 99.99=346367] [UPDATE: Count=24, Max=448767, Min=91456, Avg=262669.33, 90=401919, 99=448767, 99.9=448767, 99.99=448767] 
2018-09-21 14:31:05:644 2400 sec: 9985 operations; 3.8 current ops/sec; est completion in 4 second [READ: Count=16, Max=1043967, Min=28992, Avg=246224, 90=361727, 99=1043967, 99.9=1043967, 99.99=1043967] [UPDATE: Count=22, Max=454911, Min=90880, Avg=275729.45, 90=438783, 99=454911, 99.9=454911, 99.99=454911] 
[cleanup] bdb has 10000-entries
2018-09-21 14:31:09:298 2403 sec: 10000 operations; 4.11 current ops/sec; [READ: Count=5, Max=314623, Min=34752, Avg=250204.8, 90=314623, 99=314623, 99.9=314623, 99.99=314623] [CLEANUP: Count=1, Max=41183, Min=41152, Avg=41168, 90=41183, 99=41183, 99.9=41183, 99.99=41183] [UPDATE: Count=10, Max=396799, Min=114688, Avg=251107.2, 90=377599, 99=396799, 99.9=396799, 99.99=396799] 
```

#### Result
```
[OVERALL], RunTime(ms), 2403654
[OVERALL], Throughput(ops/sec), 4.1603325603435435
[TOTAL_GCS_PS_Scavenge], Count, 528
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 53838
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 2.239839843837757
[TOTAL_GCS_PS_MarkSweep], Count, 68
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 49165
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 2.045427503292903
[TOTAL_GCs], Count, 596
[TOTAL_GC_TIME], Time(ms), 103003
[TOTAL_GC_TIME_%], Time(%), 4.28526734713066
[READ], Operations, 5000
[READ], AverageLatency(us), 187441.3154
[READ], MinLatency(us), 3652
[READ], MaxLatency(us), 1206271
[READ], 95thPercentileLatency(us), 328191
[READ], 99thPercentileLatency(us), 468991
[READ], Return=OK, 5000
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 41168.0
[CLEANUP], MinLatency(us), 41152
[CLEANUP], MaxLatency(us), 41183
[CLEANUP], 95thPercentileLatency(us), 41183
[CLEANUP], 99thPercentileLatency(us), 41183
[UPDATE], Operations, 5000
[UPDATE], AverageLatency(us), 292176.9024
[UPDATE], MinLatency(us), 74944
[UPDATE], MaxLatency(us), 1414143
[UPDATE], 95thPercentileLatency(us), 449279
[UPDATE], 99thPercentileLatency(us), 695295
[UPDATE], Return=OK, 5000
```

## Cannyls

### Load
#### Progress
```
$ sudo -E ./bin/ycsb load cannyls -s -P workloads/workload_heavy2 -p cannyls.storage=cannyls_wks/storage
Loading workload...
Starting test.
start initializing
storage path = cannyls_wks/storage
consistencyFlag = false
2018-09-21 15:17:08:210 0 sec: 0 operations; est completion in 0 second 
create storage file [cannyls_wks/storage]
create file with path=cannyls_wks/storage and capacity=400000000000
finish initializing
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
2018-09-21 15:17:18:166 10 sec: 129 operations; 12.9 current ops/sec; est completion in 12 minutes [INSERT: Count=129, Max=130367, Min=49088, Avg=75353.43, 90=106111, 99=119039, 99.9=130367, 99.99=130367] 
2018-09-21 15:17:28:166 20 sec: 287 operations; 15.8 current ops/sec; est completion in 11 minutes [INSERT: Count=158, Max=95295, Min=45248, Avg=63079.39, 90=82687, 99=93119, 99.9=95295, 99.99=95295] 
2018-09-21 15:17:38:166 30 sec: 448 operations; 16.1 current ops/sec; est completion in 10 minutes [INSERT: Count=161, Max=90623, Min=49536, Avg=62017.09, 90=72831, 99=75583, 99.9=90623, 99.99=90623] 
...
...
...
2018-09-21 15:30:48:166 820 sec: 9856 operations; 11.7 current ops/sec; est completion in 12 seconds [INSERT: Count=117, Max=136575, Min=57152, Avg=85914.8, 90=99327, 99=134015, 99.9=136575, 99.99=136575] 
2018-09-21 15:30:58:166 830 sec: 9975 operations; 11.9 current ops/sec; est completion in 3 second [INSERT: Count=119, Max=156287, Min=63072, Avg=83559.39, 90=93055, 99=147455, 99.9=156287, 99.99=156287] 
start finalizing
finish finalizing
2018-09-21 15:31:00:334 832 sec: 10000 operations; 11.53 current ops/sec; [CLEANUP: Count=1, Max=1545, Min=1545, Avg=1545, 90=1545, 99=1545, 99.9=1545, 99.99=1545] [INSERT: Count=25, Max=113343, Min=72384, Avg=90028.8, 90=105599, 99=113343, 99.9=113343, 99.99=113343] 
```

#### Result
```
[OVERALL], RunTime(ms), 832169
[OVERALL], Throughput(ops/sec), 12.016789858790702
[TOTAL_GCS_PS_Scavenge], Count, 925
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 6297
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.7566972574080505
[TOTAL_GCS_PS_MarkSweep], Count, 6
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 134
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.01610249841077954
[TOTAL_GCs], Count, 931
[TOTAL_GC_TIME], Time(ms), 6431
[TOTAL_GC_TIME_%], Time(%), 0.7727997558188301
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 1545.0
[CLEANUP], MinLatency(us), 1545
[CLEANUP], MaxLatency(us), 1545
[CLEANUP], 95thPercentileLatency(us), 1545
[CLEANUP], 99thPercentileLatency(us), 1545
[INSERT], Operations, 10000
[INSERT], AverageLatency(us), 83160.28
[INSERT], MinLatency(us), 45248
[INSERT], MaxLatency(us), 262143
[INSERT], 95thPercentileLatency(us), 107711
[INSERT], 99thPercentileLatency(us), 127103
[INSERT], Return=OK, 10000
```

### Run
#### Progress
```
start initializing
storage path = cannyls_wks/storage
consistencyFlag = false
2018-09-21 15:44:07:942 0 sec: 0 operations; est completion in 0 second 
open storage file [cannyls_wks/storage]
open file with path=cannyls_wks/storage and capacity=400000000000
finish initializing
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
2018-09-21 15:44:17:900 10 sec: 51 operations; 5.1 current ops/sec; est completion in 32 minutes [READ: Count=20, Max=216831, Min=96896, Avg=141422.4, 90=184703, 99=216831, 99.9=216831, 99.99=216831] [UPDATE: Count=31, Max=389119, Min=159232, Avg=220897.03, 90=323327, 99=389119, 99.9=389119, 99.99=389119] 
2018-09-21 15:44:27:899 20 sec: 111 operations; 6 current ops/sec; est completion in 29 minutes [READ: Count=27, Max=199935, Min=9128, Avg=119182.67, 90=162303, 99=199935, 99.9=199935, 99.99=199935] [UPDATE: Count=33, Max=271871, Min=70336, Avg=207121.45, 90=265471, 99=271871, 99.9=271871, 99.99=271871] 
2018-09-21 15:44:37:899 30 sec: 173 operations; 6.2 current ops/sec; est completion in 28 minutes [READ: Count=32, Max=214527, Min=9528, Avg=117515.12, 90=174591, 99=214527, 99.9=214527, 99.99=214527] [UPDATE: Count=30, Max=311807, Min=124480, Avg=206893.87, 90=281855, 99=311807, 99.9=311807, 99.99=311807] 
...
...
...
2018-09-21 16:10:47:899 1600 sec: 9923 operations; 6.7 current ops/sec; est completion in 13 seconds [READ: Count=43, Max=221311, Min=9792, Avg=123701.02, 90=185471, 99=221311, 99.9=221311, 99.99=221311] [UPDATE: Count=24, Max=313855, Min=165376, Avg=195248, 90=250239, 99=313855, 99.9=313855, 99.99=313855] 
2018-09-21 16:10:57:899 1610 sec: 9987 operations; 6.4 current ops/sec; est completion in 3 second [READ: Count=30, Max=206207, Min=92096, Avg=119689.6, 90=160255, 99=206207, 99.9=206207, 99.99=206207] [UPDATE: Count=34, Max=293119, Min=70336, Avg=191104.94, 90=249983, 99=293119, 99.9=293119, 99.99=293119] 
start finalizing
finish finalizing
2018-09-21 16:10:59:748 1611 sec: 10000 operations; 7.03 current ops/sec; [READ: Count=6, Max=132607, Min=92160, Avg=104026.67, 90=105471, 99=132607, 99.9=132607, 99.99=132607] [CLEANUP: Count=1, Max=2301, Min=2300, Avg=2301, 90=2301, 99=2301, 99.9=2301, 99.99=2301] [UPDATE: Count=7, Max=235519, Min=151936, Avg=183762.29, 90=228351, 99=235519, 99.9=235519, 99.99=235519] 
```

#### Result
```
[OVERALL], RunTime(ms), 1611849
[OVERALL], Throughput(ops/sec), 6.204055094490861
[TOTAL_GCS_PS_Scavenge], Count, 2012
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 11243
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.6975219142736075
[TOTAL_GCS_PS_MarkSweep], Count, 15
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 306
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.018984408589142035
[TOTAL_GCs], Count, 2027
[TOTAL_GC_TIME], Time(ms), 11549
[TOTAL_GC_TIME_%], Time(%), 0.7165063228627495
[READ], Operations, 5003
[READ], AverageLatency(us), 125926.36458125126
[READ], MinLatency(us), 8172
[READ], MaxLatency(us), 296703
[READ], 95thPercentileLatency(us), 203903
[READ], 99thPercentileLatency(us), 233471
[READ], Return=OK, 5003
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 2301.0
[CLEANUP], MinLatency(us), 2300
[CLEANUP], MaxLatency(us), 2301
[CLEANUP], 95thPercentileLatency(us), 2301
[CLEANUP], 99thPercentileLatency(us), 2301
[UPDATE], Operations, 4997
[UPDATE], AverageLatency(us), 196364.82689613767
[UPDATE], MinLatency(us), 55264
[UPDATE], MaxLatency(us), 389119
[UPDATE], 95thPercentileLatency(us), 274943
[UPDATE], 99thPercentileLatency(us), 303615
[UPDATE], Return=OK, 4997
```

## SimpleDB
### Load
#### Progress
```
Loading workload...
Starting test.
start initializing
storage path = simpledb_wks/storage2
consistencyFlag = false
2018-09-21 20:07:11:235 0 sec: 0 operations; est completion in 0 second 
create storage file [simpledb_wks/storage2]
create file with path=simpledb_wks/storage2 and capacity=300000000000
finish initializing
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
2018-09-21 20:07:21:187 10 sec: 121 operations; 12.1 current ops/sec; est completion in 13 minutes [INSERT: Count=121, Max=137343, Min=60448, Avg=76871.8, 90=97727, 99=109503, 99.9=137343, 99.99=137343] 
2018-09-21 20:07:31:187 20 sec: 258 operations; 13.7 current ops/sec; est completion in 12 minutes [INSERT: Count=137, Max=116351, Min=59936, Avg=72919.82, 90=86975, 99=100735, 99.9=116351, 99.99=116351] 
2018-09-21 20:07:41:187 30 sec: 406 operations; 14.8 current ops/sec; est completion in 11 minutes [INSERT: Count=148, Max=82623, Min=59776, Avg=67219.46, 90=78719, 99=81087, 99.9=82623, 99.99=82623] 
...
...
...
2018-09-21 20:21:21:187 850 sec: 9849 operations; 10.7 current ops/sec; est completion in 14 seconds [INSERT: Count=107, Max=119935, Min=82048, Avg=93982.8, 90=100543, 99=119679, 99.9=119935, 99.99=119935] 
2018-09-21 20:21:31:187 860 sec: 9955 operations; 10.6 current ops/sec; est completion in 4 second [INSERT: Count=106, Max=499455, Min=55008, Avg=94144.91, 90=101247, 99=151551, 99.9=499455, 99.99=499455] 
start finalizing
finish finalizing
2018-09-21 20:21:35:388 864 sec: 10000 operations; 10.71 current ops/sec; [CLEANUP: Count=1, Max=4991, Min=4988, Avg=4990, 90=4991, 99=4991, 99.9=4991, 99.99=4991] [INSERT: Count=45, Max=232063, Min=58016, Avg=94120.89, 90=101375, 99=232063, 99.9=232063, 99.99=232063]
```

#### Result
```
[OVERALL], RunTime(ms), 864201
[OVERALL], Throughput(ops/sec), 11.571382120594631
[TOTAL_GCS_PS_Scavenge], Count, 969
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 6686
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.773662608582957
[TOTAL_GCS_PS_MarkSweep], Count, 6
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 130
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.015042796756773018
[TOTAL_GCs], Count, 975
[TOTAL_GC_TIME], Time(ms), 6816
[TOTAL_GC_TIME_%], Time(%), 0.78870540533973
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 4990.0
[CLEANUP], MinLatency(us), 4988
[CLEANUP], MaxLatency(us), 4991
[CLEANUP], 95thPercentileLatency(us), 4991
[CLEANUP], 99thPercentileLatency(us), 4991
[INSERT], Operations, 10000
[INSERT], AverageLatency(us), 86319.9472
[INSERT], MinLatency(us), 52128
[INSERT], MaxLatency(us), 499455
[INSERT], 95thPercentileLatency(us), 101567
[INSERT], 99thPercentileLatency(us), 130111
[INSERT], Return=OK, 10000
```

### Run
#### Progress
```
2018-09-21 20:24:51:943 10 sec: 57 operations; 5.7 current ops/sec; est completion in 29 minutes [READ: Count=32, Max=246143, Min=10632, Avg=134721.75, 90=222591, 99=246143, 99.9=246143, 99.99=246143] [UPDATE: Count=25, Max=297471, Min=165632, Avg=211353.6, 90=283647, 99=297471, 99.9=297471, 99.99=297471] 
2018-09-21 20:25:01:942 20 sec: 109 operations; 5.2 current ops/sec; est completion in 30 minutes [READ: Count=25, Max=249727, Min=100864, Avg=151069.44, 90=222975, 99=249727, 99.9=249727, 99.99=249727] [UPDATE: Count=27, Max=323839, Min=175232, Avg=231506.96, 90=308735, 99=323839, 99.9=323839, 99.99=323839] 
2018-09-21 20:25:11:942 30 sec: 158 operations; 4.9 current ops/sec; est completion in 31 minutes [READ: Count=19, Max=235775, Min=95424, Avg=161089.68, 90=233215, 99=235775, 99.9=235775, 99.99=235775] [UPDATE: Count=30, Max=323071, Min=164480, Avg=234824.53, 90=313087, 99=323071, 99.9=323071, 99.99=323071] 
...
...
...
2018-09-21 20:49:51:942 1510 sec: 9864 operations; 7.2 current ops/sec; est completion in 21 seconds [READ: Count=34, Max=245759, Min=7480, Avg=117010.82, 90=217343, 99=245759, 99.9=245759, 99.99=245759] [UPDATE: Count=38, Max=293631, Min=68352, Avg=157856, 90=267007, 99=293631, 99.9=293631, 99.99=293631] 
2018-09-21 20:50:01:942 1520 sec: 9926 operations; 6.2 current ops/sec; est completion in 12 seconds [READ: Count=20, Max=231167, Min=6876, Avg=105555, 90=206335, 99=231167, 99.9=231167, 99.99=231167] [UPDATE: Count=42, Max=302079, Min=70400, Avg=188896, 90=291327, 99=302079, 99.9=302079, 99.99=302079] 
start finalizing
finish finalizing
2018-09-21 20:50:11:236 1529 sec: 10000 operations; 7.96 current ops/sec; [READ: Count=29, Max=224383, Min=7584, Avg=78313.59, 90=203647, 99=224383, 99.9=224383, 99.99=224383] [CLEANUP: Count=1, Max=2435, Min=2434, Avg=2435, 90=2435, 99=2435, 99.9=2435, 99.99=2435] [UPDATE: Count=45, Max=339711, Min=68160, Avg=158214.4, 90=295679, 99=339711, 99.9=339711, 99.99=339711] 
```

#### Result
```
[OVERALL], RunTime(ms), 1529295
[OVERALL], Throughput(ops/sec), 6.538960762965941
[TOTAL_GCS_PS_Scavenge], Count, 1790
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 10122
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.6618736084274126
[TOTAL_GCS_PS_MarkSweep], Count, 13
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 258
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.01687051876845213
[TOTAL_GCs], Count, 1803
[TOTAL_GC_TIME], Time(ms), 10380
[TOTAL_GC_TIME_%], Time(%), 0.6787441271958647
[READ], Operations, 4991
[READ], AverageLatency(us), 115263.88579442997
[READ], MinLatency(us), 6656
[READ], MaxLatency(us), 293375
[READ], 95thPercentileLatency(us), 222591
[READ], 99thPercentileLatency(us), 246143
[READ], Return=OK, 4991
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 2435.0
[CLEANUP], MinLatency(us), 2434
[CLEANUP], MaxLatency(us), 2435
[CLEANUP], 95thPercentileLatency(us), 2435
[CLEANUP], 99thPercentileLatency(us), 2435
[UPDATE], Operations, 5009
[UPDATE], AverageLatency(us), 190338.85885406268
[UPDATE], MinLatency(us), 56416
[UPDATE], MaxLatency(us), 371455
[UPDATE], 95thPercentileLatency(us), 303103
[UPDATE], 99thPercentileLatency(us), 323071
[UPDATE], Return=OK, 5009
```

# Valueサイズが3Mbyte
```
recordcount=100000
operationcount=10000
fieldcount=10
fieldlength=300000
# value size 3MByte <= 10 * 3_00_000
# total 3MByte * 100000 = 300G

workload=com.yahoo.ycsb.workloads.CoreWorkload

readallfields=true
writeallfields=true

readproportion=0.7
updateproportion=0.3
scanproportion=0
insertproportion=0

requestdistribution=uniform
```

## Cannyls
### Load
```
Loading workload...
Starting test.
start initializing
storage path = cannyls_wks/storage3
consistencyFlag = false
2018-09-21 22:54:47:876 0 sec: 0 operations; est completion in 0 second 
create storage file [cannyls_wks/storage3]
create file with path=cannyls_wks/storage3 and capacity=400000000000
finish initializing
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
2018-09-21 22:54:57:823 10 sec: 831 operations; 83.1 current ops/sec; est completion in 19 minutes [INSERT: Count=831, Max=39007, Min=8920, Avg=11649.37, 90=14959, 99=18863, 99.9=28399, 99.99=39007] 
2018-09-21 22:55:07:823 20 sec: 1648 operations; 81.7 current ops/sec; est completion in 19 minutes [INSERT: Count=817, Max=75647, Min=8888, Avg=12190.61, 90=16975, 99=33439, 99.9=67775, 99.99=75647] 
2018-09-21 22:55:17:823 30 sec: 2230 operations; 58.2 current ops/sec; est completion in 21 minutes [INSERT: Count=582, Max=70143, Min=10176, Avg=17193.83, 90=22639, 99=35071, 99.9=50975, 99.99=70143] 
...
...
...
2018-09-21 23:23:57:822 1750 sec: 99199 operations; 51.7 current ops/sec; est completion in 15 seconds [INSERT: Count=517, Max=97279, Min=12272, Avg=19315.2, 90=22271, 99=34751, 99.9=48575, 99.99=97279] 
2018-09-21 23:24:07:822 1760 sec: 99726 operations; 52.7 current ops/sec; est completion in 5 second [INSERT: Count=527, Max=39743, Min=12192, Avg=18972.73, 90=21711, 99=29023, 99.9=38175, 99.99=39743] 
start finalizing
finish finalizing
2018-09-21 23:24:13:245 1765 sec: 100000 operations; 50.53 current ops/sec; [CLEANUP: Count=1, Max=4731, Min=4728, Avg=4730, 90=4731, 99=4731, 99.9=4731, 99.99=4731] [INSERT: Count=274, Max=94015, Min=11232, Avg=19789.56, 90=22367, 99=43135, 99.9=94015, 99.99=94015] 
[OVERALL], RunTime(ms), 1765423
[OVERALL], Throughput(ops/sec), 56.643648576006996
[TOTAL_GCS_PS_Scavenge], Count, 5801
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 15950
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.9034661947873116
[TOTAL_GCS_PS_MarkSweep], Count, 8
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 171
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.009686063906497197
[TOTAL_GCs], Count, 5809
[TOTAL_GC_TIME], Time(ms), 16121
[TOTAL_GC_TIME_%], Time(%), 0.9131522586938088
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 4730.0
[CLEANUP], MinLatency(us), 4728
[CLEANUP], MaxLatency(us), 4731
[CLEANUP], 95thPercentileLatency(us), 4731
[CLEANUP], 99thPercentileLatency(us), 4731
[INSERT], Operations, 100000
[INSERT], AverageLatency(us), 17640.0698
[INSERT], MinLatency(us), 8816
[INSERT], MaxLatency(us), 1279999
[INSERT], 95thPercentileLatency(us), 25119
[INSERT], 99thPercentileLatency(us), 34079
[INSERT], Return=OK, 100000
```

### Run
```
$ sudo -E ./bin/ycsb run cannyls -s -P workloads/workload_heavy3 -p cannyls.storage=cannyls_wks/storage3
Loading workload...
Starting test.
start initializing
storage path = cannyls_wks/storage3
consistencyFlag = false
2018-09-21 23:26:10:356 0 sec: 0 operations; est completion in 0 second 
open storage file [cannyls_wks/storage3]
open file with path=cannyls_wks/storage3 and capacity=400000000000
finish initializing
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
2018-09-21 23:26:20:311 10 sec: 214 operations; 21.4 current ops/sec; est completion in 7 minutes [READ: Count=146, Max=98687, Min=2344, Avg=39471.08, 90=59487, 99=93375, 99.9=98687, 99.99=98687] [UPDATE: Count=69, Max=107199, Min=18448, Avg=55505.86, 90=78975, 99=99199, 99.9=107199, 99.99=107199] 
2018-09-21 23:26:30:310 20 sec: 423 operations; 20.9 current ops/sec; est completion in 7 minutes [READ: Count=136, Max=100927, Min=2786, Avg=39196.67, 90=60959, 99=86655, 99.9=100927, 99.99=100927] [UPDATE: Count=72, Max=302847, Min=17856, Avg=64385, 90=92415, 99=227583, 99.9=302847, 99.99=302847] 
2018-09-21 23:26:40:310 30 sec: 664 operations; 24.1 current ops/sec; est completion in 7 minutes [READ: Count=183, Max=86847, Min=2704, Avg=37279.77, 90=60895, 99=85503, 99.9=86847, 99.99=86847] [UPDATE: Count=58, Max=110655, Min=17616, Avg=54290.62, 90=77119, 99=101311, 99.9=110655, 99.99=110655] 
...
...
...
2018-09-21 23:33:10:310 420 sec: 9638 operations; 23.4 current ops/sec; est completion in 16 seconds [READ: Count=164, Max=113407, Min=2476, Avg=37367.74, 90=61151, 99=95871, 99.9=113407, 99.99=113407] [UPDATE: Count=70, Max=103871, Min=35808, Avg=55448.23, 90=83647, 99=92671, 99.9=103871, 99.99=103871] 
2018-09-21 23:33:20:310 430 sec: 9861 operations; 22.3 current ops/sec; est completion in 7 second [READ: Count=148, Max=85503, Min=2474, Avg=37940.49, 90=59295, 99=77951, 99.9=85503, 99.99=85503] [UPDATE: Count=75, Max=102847, Min=36704, Avg=58569.6, 90=82751, 99=102015, 99.9=102847, 99.99=102847] 
start finalizing
finish finalizing
2018-09-21 23:33:26:456 436 sec: 10000 operations; 22.61 current ops/sec; [READ: Count=94, Max=87999, Min=2390, Avg=39514.46, 90=57983, 99=73599, 99.9=87999, 99.99=87999] [CLEANUP: Count=1, Max=7855, Min=7852, Avg=7854, 90=7855, 99=7855, 99.9=7855, 99.99=7855] [UPDATE: Count=45, Max=102719, Min=38464, Avg=53853.16, 90=86207, 99=102719, 99.9=102719, 99.99=102719] 
[OVERALL], RunTime(ms), 436147
[OVERALL], Throughput(ops/sec), 22.928049487902015
[TOTAL_GCS_PS_Scavenge], Count, 1094
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 2881
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.6605571057464571
[TOTAL_GCS_PS_MarkSweep], Count, 3
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 91
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.020864525033990833
[TOTAL_GCs], Count, 1097
[TOTAL_GC_TIME], Time(ms), 2972
[TOTAL_GC_TIME_%], Time(%), 0.6814216307804478
[READ], Operations, 7004
[READ], AverageLatency(us), 38496.28069674472
[READ], MinLatency(us), 2264
[READ], MaxLatency(us), 121215
[READ], 95thPercentileLatency(us), 70847
[READ], 99thPercentileLatency(us), 85055
[READ], Return=OK, 7004
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 7854.0
[CLEANUP], MinLatency(us), 7852
[CLEANUP], MaxLatency(us), 7855
[CLEANUP], 95thPercentileLatency(us), 7855
[CLEANUP], 99thPercentileLatency(us), 7855
[UPDATE], Operations, 2996
[UPDATE], AverageLatency(us), 55363.740987983976
[UPDATE], MinLatency(us), 15656
[UPDATE], MaxLatency(us), 302847
[UPDATE], 95thPercentileLatency(us), 87679
[UPDATE], 99thPercentileLatency(us), 102783
[UPDATE], Return=OK, 2996
```

## SimpleDB
### Load
```
sudo -E ./bin/ycsb load simpledb -s -P workloads/workload_heavy3 -p simpledb.storage=simpledb_wks/storage3 -p simpledb.storageCapacity=500000000000
Loading workload...
Starting test.
start initializing
storage path = simpledb_wks/storage3
consistencyFlag = false
2018-09-21 22:03:49:611 0 sec: 0 operations; est completion in 0 second 
create storage file [simpledb_wks/storage3]
create file with path=simpledb_wks/storage3 and capacity=500000000000
finish initializing
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
2018-09-21 22:03:59:578 10 sec: 852 operations; 85.2 current ops/sec; est completion in 19 minutes [INSERT: Count=852, Max=29935, Min=9800, Avg=11438.83, 90=13655, 99=16911, 99.9=19743, 99.99=29935] 
2018-09-21 22:04:09:578 20 sec: 1660 operations; 80.8 current ops/sec; est completion in 19 minutes [INSERT: Count=808, Max=86015, Min=9648, Avg=12344.55, 90=17727, 99=20399, 99.9=34655, 99.99=86015] 
2018-09-21 22:04:19:577 30 sec: 2200 operations; 54 current ops/sec; est completion in 22 minutes [INSERT: Count=540, Max=128959, Min=10528, Avg=18450.7, 90=21903, 99=51551, 99.9=114047, 99.99=128959] 
...
...
...
2018-09-21 22:34:49:577 1860 sec: 99449 operations; 51.7 current ops/sec; est completion in 11 seconds [INSERT: Count=517, Max=93631, Min=12024, Avg=19354.07, 90=22383, 99=36383, 99.9=65599, 99.99=93631] 
2018-09-21 22:34:59:577 1870 sec: 99976 operations; 52.7 current ops/sec; est completion in 1 second [INSERT: Count=527, Max=85631, Min=10840, Avg=18946, 90=21279, 99=34975, 99.9=45247, 99.99=85631] 
start finalizing
finish finalizing
2018-09-21 22:35:00:064 1870 sec: 100000 operations; 49.28 current ops/sec; [CLEANUP: Count=1, Max=36927, Min=36896, Avg=36912, 90=36927, 99=36927, 99.9=36927, 99.99=36927] [INSERT: Count=24, Max=22847, Min=12768, Avg=18989.83, 90=21551, 99=22847, 99.9=22847, 99.99=22847] 
[OVERALL], RunTime(ms), 1870487
[OVERALL], Throughput(ops/sec), 53.4620128340908
[TOTAL_GCS_PS_Scavenge], Count, 6110
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 17000
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.9088542181795436
[TOTAL_GCS_PS_MarkSweep], Count, 6
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 120
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0064154415400908965
[TOTAL_GCs], Count, 6116
[TOTAL_GC_TIME], Time(ms), 17120
[TOTAL_GC_TIME_%], Time(%), 0.9152696597196345
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 36912.0
[CLEANUP], MinLatency(us), 36896
[CLEANUP], MaxLatency(us), 36927
[CLEANUP], 95thPercentileLatency(us), 36927
[CLEANUP], 99thPercentileLatency(us), 36927
[INSERT], Operations, 100000
[INSERT], AverageLatency(us), 18690.22712
[INSERT], MinLatency(us), 9144
[INSERT], MaxLatency(us), 1199103
[INSERT], 95thPercentileLatency(us), 26223
[INSERT], 99thPercentileLatency(us), 34943
[INSERT], Return=OK, 100000
```

### Run
```
Loading workload...
Starting test.
start initializing
storage path = simpledb_wks/storage3
consistencyFlag = false
2018-09-21 22:42:01:480 0 sec: 0 operations; est completion in 106751991167300 days 15 hours 
open storage file [simpledb_wks/storage3]
open file with path=simpledb_wks/storage3
finish initializing
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
2018-09-21 22:42:11:448 10 sec: 226 operations; 22.6 current ops/sec; est completion in 7 minutes [READ: Count=142, Max=90943, Min=2226, Avg=37164.13, 90=51007, 99=87743, 99.9=90943, 99.99=90943] [UPDATE: Count=84, Max=101759, Min=15576, Avg=51896.62, 90=64863, 99=79551, 99.9=101759, 99.99=101759] 
2018-09-21 22:42:21:447 20 sec: 484 operations; 25.8 current ops/sec; est completion in 6 minutes [READ: Count=193, Max=94079, Min=2140, Avg=34485.12, 90=51679, 99=87295, 99.9=94079, 99.99=94079] [UPDATE: Count=65, Max=97599, Min=36512, Avg=51434.58, 90=67007, 99=88511, 99.9=97599, 99.99=97599] 
2018-09-21 22:42:31:447 30 sec: 722 operations; 23.8 current ops/sec; est completion in 6 minutes [READ: Count=155, Max=80447, Min=2376, Avg=36468.29, 90=50239, 99=74431, 99.9=80447, 99.99=80447] [UPDATE: Count=83, Max=106879, Min=17072, Avg=52477.4, 90=67967, 99=101375, 99.9=106879, 99.99=106879] 
...
...
...
2018-09-21 22:48:21:447 380 sec: 9571 operations; 25.6 current ops/sec; est completion in 18 seconds [READ: Count=168, Max=64351, Min=1837, Avg=33169.12, 90=47519, 99=59263, 99.9=64351, 99.99=64351] [UPDATE: Count=88, Max=99135, Min=17360, Avg=51100.73, 90=65663, 99=95679, 99.9=99135, 99.99=99135] 
2018-09-21 22:48:31:447 390 sec: 9840 operations; 26.9 current ops/sec; est completion in 7 second [READ: Count=197, Max=75455, Min=1978, Avg=33135.56, 90=49375, 99=62431, 99.9=75455, 99.99=75455] [UPDATE: Count=72, Max=96319, Min=15904, Avg=48183.94, 90=59775, 99=69247, 99.9=96319, 99.99=96319] 
start finalizing
finish finalizing
2018-09-21 22:48:37:678 396 sec: 10000 operations; 25.68 current ops/sec; [READ: Count=112, Max=85183, Min=1815, Avg=32996.82, 90=49119, 99=81215, 99.9=85183, 99.99=85183] [CLEANUP: Count=1, Max=29263, Min=29248, Avg=29256, 90=29263, 99=29263, 99.9=29263, 99.99=29263] [UPDATE: Count=48, Max=108159, Min=16592, Avg=52280.83, 90=69247, 99=108159, 99.9=108159, 99.99=108159] 
[OVERALL], RunTime(ms), 396231
[OVERALL], Throughput(ops/sec), 25.237803200658202
[TOTAL_GCS_PS_Scavenge], Count, 982
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 2673
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.6746064795535937
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 982
[TOTAL_GC_TIME], Time(ms), 2673
[TOTAL_GC_TIME_%], Time(%), 0.6746064795535937
[READ], Operations, 6990
[READ], AverageLatency(us), 34871.909871244636
[READ], MinLatency(us), 1775
[READ], MaxLatency(us), 103295
[READ], 95thPercentileLatency(us), 54399
[READ], 99thPercentileLatency(us), 82111
[READ], Return=OK, 6990
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 29256.0
[CLEANUP], MinLatency(us), 29248
[CLEANUP], MaxLatency(us), 29263
[CLEANUP], 95thPercentileLatency(us), 29263
[CLEANUP], 99thPercentileLatency(us), 29263
[UPDATE], Operations, 3010
[UPDATE], AverageLatency(us), 50464.24850498339
[UPDATE], MinLatency(us), 12984
[UPDATE], MaxLatency(us), 112191
[UPDATE], 95thPercentileLatency(us), 68927
[UPDATE], 99thPercentileLatency(us), 94207
[UPDATE], Return=OK, 3010
```

## RocksDB

### Load
`sudo -E ./bin/ycsb load rocksdb -s -P workloads/workload_heavy3 -p rocksdb.dir=rocksdb_data`
#### Progress
```
2018-09-25 14:54:47:876 10 sec: 528 operations; 52.8 current ops/sec; est completion in 3 minutes [INSERT: Count=528, Max=206079, Min=13048, Avg=18470.75, 90=20687, 99=47519, 99.9=205695, 99.99=206079]                                                             
2018-09-25 14:54:57:875 20 sec: 729 operations; 20.1 current ops/sec; est completion in 4 minutes [INSERT: Count=201, Max=207743, Min=13888, Avg=48793.87, 90=204671, 99=206207, 99.9=207743, 99.99=207743]
2018-09-25 14:55:07:875 30 sec: 923 operations; 19.4 current ops/sec; est completion in 4 minutes [INSERT: Count=194, Max=205567, Min=14784, Avg=52380.16, 90=204159, 99=205439, 99.9=205567, 99.99=205567]
...
...
...
2018-09-25 15:08:57:876 860 sec: 9680 operations; 0 current ops/sec; est completion in 29 seconds [INSERT: Count=0, Max=0, Min=9223372036854775807, Avg=�, 90=0, 99=0, 99.9=0, 99.99=0]
2018-09-25 15:09:07:875 870 sec: 9766 operations; 8.6 current ops/sec; est completion in 21 seconds [INSERT: Count=86, Max=33849343, Min=13248, Avg=409401.26, 90=18687, 99=25615, 99.9=33849343, 99.99=33849343]
2018-09-25 15:09:17:875 880 sec: 9984 operations; 21.8 current ops/sec; est completion in 2 second [INSERT: Count=218, Max=211071, Min=13664, Avg=45858.17, 90=203647, 99=210175, 99.9=211071, 99.99=211071]
2018-09-25 15:09:21:515 883 sec: 10000 operations; 4.4 current ops/sec; [CLEANUP: Count=1, Max=3411967, Min=3409920, Avg=3410944, 90=3411967, 99=3411967, 99.9=3411967, 99.99=3411967] [INSERT: Count=16, Max=17039, Min=13688, Avg=14595, 90=15087, 99=17039, 99.9=17039, 99.99=17039]
```

#### Result
```
[OVERALL], RunTime(ms), 883640
[OVERALL], Throughput(ops/sec), 11.316825856683717
[TOTAL_GCS_PS_Scavenge], Count, 601
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 1845
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.20879543705581458
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 601
[TOTAL_GC_TIME], Time(ms), 1845
[TOTAL_GC_TIME_%], Time(%), 0.20879543705581458
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 3410944.0
[CLEANUP], MinLatency(us), 3409920
[CLEANUP], MaxLatency(us), 3411967
[CLEANUP], 95thPercentileLatency(us), 3411967
[CLEANUP], 99thPercentileLatency(us), 3411967
[INSERT], Operations, 10000
[INSERT], AverageLatency(us), 87966.9508
[INSERT], MinLatency(us), 12392
[INSERT], MaxLatency(us), 40501247
[INSERT], 95thPercentileLatency(us), 207231
[INSERT], 99thPercentileLatency(us), 460287
[INSERT], Return=OK, 10000
```

### Run
`sudo -E ./bin/ycsb run rocksdb -s -P workloads/workload_heavy3 -p rocksdb.dir=rocksdb_data`
#### Progress
```
2018-09-25 15:12:47:159 10 sec: 75 operations; 7.5 current ops/sec; est completion in 22 minutes [READ: Count=49, Max=120447, Min=15192, Avg=73977.71, 90=95807, 99=120447, 99.9=120447, 99.99=120447] [UPDATE: Count=26, Max=169215, Min=52896, Avg=97590.77, 90=120063, 99=169215, 99.9=169215, 99.99=169215] 
2018-09-25 15:12:57:159 20 sec: 208 operations; 13.3 current ops/sec; est completion in 15 minutes [READ: Count=94, Max=113919, Min=14768, Avg=71458.85, 90=97663, 99=109055, 99.9=113919, 99.99=113919] [UPDATE: Count=39, Max=118335, Min=20560, Avg=82903.38, 90=111679, 99=118335, 99.9=118335, 99.99=118335] 
2018-09-25 15:13:07:160 30 sec: 335 operations; 12.7 current ops/sec; est completion in 14 minutes [READ: Count=82, Max=117119, Min=5540, Avg=71376.71, 90=99199, 99=108159, 99.9=117119, 99.99=117119] [UPDATE: Count=45, Max=122623, Min=29552, Avg=92192.89, 90=118015, 99=122623, 99.9=122623, 99.99=122623] 
...
...
...
2018-09-25 15:26:17:159 820 sec: 9778 operations; 13.6 current ops/sec; est completion in 19 seconds [READ: Count=90, Max=68991, Min=2156, Avg=36714.57, 90=52671, 99=64255, 99.9=68991, 99.99=68991] [UPDATE: Count=46, Max=465151, Min=23024, Avg=145932.52, 90=387583, 99=465151, 99.9=465151, 99.99=465151] 
2018-09-25 15:26:27:158 830 sec: 10000 operations; 22.2 current ops/sec; [READ: Count=164, Max=60351, Min=1552, Avg=35173.32, 90=50207, 99=55967, 99.9=60351, 99.99=60351] [UPDATE: Count=58, Max=239103, Min=28224, Avg=63698.34, 90=72319, 99=235775, 99.9=239103, 99.99=239103] 
2018-09-25 15:26:30:519 833 sec: 10000 operations; 0 current ops/sec; [READ: Count=0, Max=0, Min=9223372036854775807, Avg=�, 90=0, 99=0, 99.9=0, 99.99=0] [CLEANUP: Count=1, Max=3903487, Min=3901440, Avg=3902464, 90=3903487, 99=3903487, 99.9=3903487, 99.99=3903487] [UPDATE: Count=0, Max=0, Min=9223372036854775807, Avg=�, 90=0, 99=0, 99.9=0, 99.99=0] 
```
#### Result
```
[OVERALL], RunTime(ms), 833360
[OVERALL], Throughput(ops/sec), 11.999616012287607                                                                                                                                                                                                     [0/1597]
[TOTAL_GCS_PS_Scavenge], Count, 938
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 2583
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.3099500815973889
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 938
[TOTAL_GC_TIME], Time(ms), 2583
[TOTAL_GC_TIME_%], Time(%), 0.3099500815973889
[READ], Operations, 6942
[READ], AverageLatency(us), 40058.83275713051
[READ], MinLatency(us), 1208
[READ], MaxLatency(us), 165375
[READ], 95thPercentileLatency(us), 83903
[READ], 99thPercentileLatency(us), 110975
[READ], Return=OK, 6942
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 3902464.0
[CLEANUP], MinLatency(us), 3901440
[CLEANUP], MaxLatency(us), 3903487
[CLEANUP], 95thPercentileLatency(us), 3903487
[CLEANUP], 99thPercentileLatency(us), 3903487
[UPDATE], Operations, 3058
[UPDATE], AverageLatency(us), 178957.99738391105
[UPDATE], MinLatency(us), 13512
[UPDATE], MaxLatency(us), 42369023
[UPDATE], 95thPercentileLatency(us), 118975
[UPDATE], 99thPercentileLatency(us), 1119231
[UPDATE], Return=OK, 3058
```

## BerkeleyDB
### Load
`sudo -E ./bin/ycsb load berkeleydb -s -P workloads/workload_heavy3 -p bdb.db_dir=bdb_wks`
#### Progress
```
2018-09-25 15:30:29:644 10 sec: 356 operations; 35.46 current ops/sec; est completion in 4 minutes [INSERT: Count=356, Max=800767, Min=15352, Avg=26455.02, 90=30335, 99=46687, 99.9=800767, 99.99=800767] 
2018-09-25 15:30:39:607 20 sec: 691 operations; 33.63 current ops/sec; est completion in 4 minutes [INSERT: Count=335, Max=1944575, Min=13856, Avg=30700.66, 90=32959, 99=39615, 99.9=1944575, 99.99=1944575] 
2018-09-25 15:30:49:606 30 sec: 1098 operations; 40.7 current ops/sec; est completion in 4 minutes [INSERT: Count=407, Max=633855, Min=14936, Avg=24529.52, 90=32831, 99=46623, 99.9=633855, 99.99=633855] 
...
...
...
2018-09-25 15:34:09:606 230 sec: 9511 operations; 42.1 current ops/sec; est completion in 12 seconds [INSERT: Count=421, Max=984575, Min=13592, Avg=23734.48, 90=25471, 99=36159, 99.9=984575, 99.99=984575] 
2018-09-25 15:34:19:623 240 sec: 9990 operations; 47.81 current ops/sec; est completion in 1 second [INSERT: Count=479, Max=186751, Min=12672, Avg=20674.51, 90=25359, 99=32015, 99.9=186751, 99.99=186751] 
[cleanup] bdb has 10000-entries
2018-09-25 15:34:19:827 240 sec: 10000 operations; 49.02 current ops/sec; [CLEANUP: Count=1, Max=20127, Min=20112, Avg=20120, 90=20127, 99=20127, 99.9=20127, 99.99=20127] [INSERT: Count=10, Max=124287, Min=16304, Avg=29368.4, 90=22943, 99=124287, 99.9=124287, 99.99=124287] 
```
#### Result
```
[OVERALL], RunTime(ms), 240222
[OVERALL], Throughput(ops/sec), 41.62816061809493
[TOTAL_GCS_PS_Scavenge], Count, 79
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 13720
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 5.7113836368026245
[TOTAL_GCS_PS_MarkSweep], Count, 15
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 9911
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 4.125766998859389
[TOTAL_GCs], Count, 94
[TOTAL_GC_TIME], Time(ms), 23631
[TOTAL_GC_TIME_%], Time(%), 9.837150635662011
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 20120.0
[CLEANUP], MinLatency(us), 20112
[CLEANUP], MaxLatency(us), 20127
[CLEANUP], 95thPercentileLatency(us), 20127
[CLEANUP], 99thPercentileLatency(us), 20127
[INSERT], Operations, 10000
[INSERT], AverageLatency(us), 23965.6152
[INSERT], MinLatency(us), 12640
[INSERT], MaxLatency(us), 1944575
[INSERT], 95thPercentileLatency(us), 29199
[INSERT], 99thPercentileLatency(us), 42303
[INSERT], Return=OK, 10000
```

### Run
`sudo -E ./bin/ycsb run berkeleydb -s -P workloads/workload_heavy3 -p bdb.db_dir=bdb_wks`
#### Progress
```
2018-09-25 15:34:56:577 10 sec: 262 operations; 26.2 current ops/sec; est completion in 6 minutes [READ: Count=175, Max=141311, Min=1130, Avg=21798.89, 90=75967, 99=120191, 99.9=141311, 99.99=141311] [UPDATE: Count=88, Max=266239, Min=22384, Avg=46339.45, 90=74687, 99=162047, 99.9=266239, 99.99=266239] 
2018-09-25 15:35:06:577 20 sec: 623 operations; 36.1 current ops/sec; est completion in 5 minutes [READ: Count=245, Max=216447, Min=965, Avg=19640.12, 90=44319, 99=127935, 99.9=216447, 99.99=216447] [UPDATE: Count=116, Max=179839, Min=20448, Avg=44362.55, 90=73727, 99=137471, 99.9=179839, 99.99=179839] 
2018-09-25 15:35:16:577 30 sec: 1020 operations; 39.7 current ops/sec; est completion in 4 minutes [READ: Count=287, Max=209919, Min=798, Avg=17222.22, 90=39711, 99=135807, 99.9=209919, 99.99=209919] [UPDATE: Count=109, Max=316415, Min=19040, Avg=46147.52, 90=91711, 99=198783, 99.9=316415, 99.99=316415] 
...
...
...
2018-09-25 15:39:06:577 260 sec: 9343 operations; 30.1 current ops/sec; est completion in 19 seconds [READ: Count=203, Max=170879, Min=772, Avg=23146.85, 90=69503, 99=146175, 99.9=170879, 99.99=170879] [UPDATE: Count=98, Max=794111, Min=16784, Avg=54149.31, 90=110399, 99=175103, 99.9=794111, 99.99=794111] 
2018-09-25 15:39:16:577 270 sec: 9648 operations; 30.5 current ops/sec; est completion in 10 seconds [READ: Count=210, Max=193535, Min=811, Avg=26805.53, 90=93631, 99=140159, 99.9=193535, 99.99=193535] [UPDATE: Count=95, Max=180095, Min=17904, Avg=46092.55, 90=98303, 99=161407, 99.9=180095, 99.99=180095] 
2018-09-25 15:39:26:577 280 sec: 9972 operations; 32.4 current ops/sec; est completion in 1 second [READ: Count=225, Max=162431, Min=810, Avg=21964.81, 90=68927, 99=156031, 99.9=162431, 99.99=162431] [UPDATE: Count=99, Max=192255, Min=17776, Avg=50614.3, 90=141951, 99=182271, 99.9=192255, 99.99=192255] 
```
#### Result
```
[OVERALL], RunTime(ms), 280929
[OVERALL], Throughput(ops/sec), 35.59618266537097
[TOTAL_GCS_PS_Scavenge], Count, 58
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 10646
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 3.7895696065553928
[TOTAL_GCS_PS_MarkSweep], Count, 13
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 7899
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 2.8117424687376524
[TOTAL_GCs], Count, 71
[TOTAL_GC_TIME], Time(ms), 18545
[TOTAL_GC_TIME_%], Time(%), 6.6013120752930465
[READ], Operations, 6935
[READ], AverageLatency(us), 19931.575198269646
[READ], MinLatency(us), 715
[READ], MaxLatency(us), 1101823
[READ], 95thPercentileLatency(us), 100543
[READ], 99thPercentileLatency(us), 136575
[READ], Return=OK, 6935
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 19928.0
[CLEANUP], MinLatency(us), 19920
[CLEANUP], MaxLatency(us), 19935
[CLEANUP], 95thPercentileLatency(us), 19935
[CLEANUP], 99thPercentileLatency(us), 19935
[UPDATE], Operations, 3065
[UPDATE], AverageLatency(us), 45776.364110929855
[UPDATE], MinLatency(us), 16376
[UPDATE], MaxLatency(us), 2682879
[UPDATE], 95thPercentileLatency(us), 129727
[UPDATE], 99thPercentileLatency(us), 177151
[UPDATE], Return=OK, 3065
```

# Valueサイズが1Mbyte
```
recordcount=10000
operationcount=10000
fieldcount=10
fieldlength=100000
# value size 1MByte <= 10 * 1_00_000
# total 1MByte * 10000 = 10G

workload=com.yahoo.ycsb.workloads.CoreWorkload

readallfields=true
writeallfields=true

readproportion=0.7
updateproportion=0.3
scanproportion=0
insertproportion=0

requestdistribution=uniform
```
## RocksDB
### Load
#### Progress
```
2018-09-25 15:46:01:789 10 sec: 1875 operations; 187.5 current ops/sec; est completion in 44 seconds [INSERT: Count=1875, Max=25215, Min=4212, Avg=5210.27, 90=5987, 99=7635, 99.9=11871, 99.99=25215] 
2018-09-25 15:46:11:789 20 sec: 2515 operations; 64 current ops/sec; est completion in 1 minute [INSERT: Count=640, Max=84799, Min=4264, Avg=15596.91, 90=68543, 99=83711, 99.9=84223, 99.99=84799] 
2018-09-25 15:46:21:789 30 sec: 3169 operations; 65.4 current ops/sec; est completion in 1 minute [INSERT: Count=654, Max=87231, Min=4388, Avg=15274.48, 90=68287, 99=83071, 99.9=84351, 99.99=87231] 
...
...
...
2018-09-25 15:48:41:788 170 sec: 9194 operations; 44.4 current ops/sec; est completion in 15 seconds [INSERT: Count=444, Max=3491839, Min=4460, Avg=23332.75, 90=68415, 99=70399, 99.9=3491839, 99.99=3491839] 
2018-09-25 15:48:51:789 180 sec: 9703 operations; 50.9 current ops/sec; est completion in 6 second [INSERT: Count=509, Max=74879, Min=4392, Avg=19587.27, 90=68863, 99=71551, 99.9=72639, 99.99=74879] 
2018-09-25 15:49:01:788 190 sec: 10000 operations; 29.7 current ops/sec; [INSERT: Count=297, Max=75007, Min=4516, Avg=11982.29, 90=13815, 99=74175, 99.9=75007, 99.99=75007]
```
#### Result
```
[OVERALL], RunTime(ms), 194082
[OVERALL], Throughput(ops/sec), 51.52461330777712
[TOTAL_GCS_PS_Scavenge], Count, 194
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 440
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.22670829855421937
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 194
[TOTAL_GC_TIME], Time(ms), 440
[TOTAL_GC_TIME_%], Time(%), 0.22670829855421937
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 1.0539008E7
[CLEANUP], MinLatency(us), 10534912
[CLEANUP], MaxLatency(us), 10543103
[CLEANUP], 95thPercentileLatency(us), 10543103
[CLEANUP], 99thPercentileLatency(us), 10543103
[INSERT], Operations, 10000
[INSERT], AverageLatency(us), 18315.1332
[INSERT], MinLatency(us), 4212
[INSERT], MaxLatency(us), 9355263
[INSERT], 95thPercentileLatency(us), 70655
[INSERT], 99thPercentileLatency(us), 138367
[INSERT], Return=OK, 10000
```
### Run
`sudo -E ./bin/ycsb run rocksdb -s -P workloads/workload_heavy4 -p rocksdb.dir=rocksdb_data`
#### Progress
```
2018-09-25 15:49:35:421 10 sec: 289 operations; 28.9 current ops/sec; est completion in 5 minutes [READ: Count=204, Max=38335, Min=415, Avg=18441.72, 90=27823, 99=33823, 99.9=38335, 99.99=38335] [UPDATE: Count=85, Max=52127, Min=7220, Avg=24702.38, 90=350
07, 99=42911, 99.9=52127, 99.99=52127] 
2018-09-25 15:49:45:421 20 sec: 788 operations; 49.9 current ops/sec; est completion in 3 minutes [READ: Count=342, Max=38911, Min=491, Avg=18420.78, 90=27055, 99=36287, 99.9=38911, 99.99=38911] [UPDATE: Count=157, Max=46655, Min=4916, Avg=23411.97, 90=31
887, 99=41759, 99.9=46655, 99.99=46655] 
2018-09-25 15:49:55:421 30 sec: 1275 operations; 48.7 current ops/sec; est completion in 3 minutes [READ: Count=335, Max=35391, Min=389, Avg=19412.04, 90=28015, 99=33759, 99.9=35391, 99.99=35391] [UPDATE: Count=152, Max=40031, Min=5056, Avg=23028.32, 90=3
1551, 99=35263, 99.9=40031, 99.99=40031]
...
...
...
2018-09-25 15:52:05:420 160 sec: 8540 operations; 88.7 current ops/sec; est completion in 28 seconds [READ: Count=637, Max=23295, Min=443, Avg=9700.69, 90=13895, 99=19439, 99.9=21583, 99.99=23295] [UPDATE: Count=250, Max=31599, Min=5236, Avg=15268.71, 90=20463, 99=29775, 99.9=31599, 99.99=31599] 
2018-09-25 15:52:15:422 170 sec: 9275 operations; 73.5 current ops/sec; est completion in 14 seconds [READ: Count=518, Max=31839, Min=488, Avg=11990.51, 90=16639, 99=21311, 99.9=31567, 99.99=31839] [UPDATE: Count=218, Max=31983, Min=5140, Avg=17364.88, 90=22447, 99=26735, 99.9=31983, 99.99=31983] 
2018-09-25 15:52:25:420 180 sec: 10000 operations; 72.5 current ops/sec; [READ: Count=504, Max=21007, Min=451, Avg=10883.88, 90=15479, 99=18895, 99.9=20559, 99.99=21007] [UPDATE: Count=220, Max=31167, Min=5632, Avg=16474.63, 90=21071, 99=28671, 99.9=31167, 99.99=31167] 
```
#### Result
```
[OVERALL], RunTime(ms), 187037                                                                                                                                                                                                                         [5/1960]
[OVERALL], Throughput(ops/sec), 53.4653571218529
[TOTAL_GCS_PS_Scavenge], Count, 306
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 612
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.3272079855857397
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 306
[TOTAL_GC_TIME], Time(ms), 612
[TOTAL_GC_TIME_%], Time(%), 0.3272079855857397
[READ], Operations, 6991
[READ], AverageLatency(us), 11597.348448004577
[READ], MinLatency(us), 389
[READ], MaxLatency(us), 65791
[READ], 95thPercentileLatency(us), 24783
[READ], 99thPercentileLatency(us), 38335
[READ], Return=OK, 6991
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 7919616.0
[CLEANUP], MinLatency(us), 7917568
[CLEANUP], MaxLatency(us), 7921663
[CLEANUP], 95thPercentileLatency(us), 7921663
[CLEANUP], 99thPercentileLatency(us), 7921663
[UPDATE], Operations, 3009
[UPDATE], AverageLatency(us), 31160.844798936523
[UPDATE], MinLatency(us), 4916
[UPDATE], MaxLatency(us), 26132479
[UPDATE], 95thPercentileLatency(us), 38847
[UPDATE], 99thPercentileLatency(us), 135679
[UPDATE], Return=OK, 3009
```

## BerkeleyDB
### Load
`sudo -E ./bin/ycsb load berkeleydb -s -P workloads/workload_heavy4 -p bdb.db_dir=bdb_wks`
#### Progress
```
2018-09-25 15:54:42:258 10 sec: 1296 operations; 129.6 current ops/sec; est completion in 1 minute [INSERT: Count=1296, Max=272127, Min=4348, Avg=7529.37, 90=9903, 99=14551, 99.9=65983, 99.99=272127] 
2018-09-25 15:54:52:471 20 sec: 2639 operations; 131.49 current ops/sec; est completion in 57 seconds [INSERT: Count=1343, Max=410879, Min=4028, Avg=7174.84, 90=9807, 99=14319, 99.9=150271, 99.99=410879] 
2018-09-25 15:55:02:258 30 sec: 3989 operations; 137.95 current ops/sec; est completion in 46 seconds [INSERT: Count=1350, Max=1262591, Min=3848, Avg=7646.75, 90=8207, 99=12159, 99.9=557567, 99.99=1262591] 
2018-09-25 15:55:12:258 40 sec: 5219 operations; 123 current ops/sec; est completion in 37 seconds [INSERT: Count=1230, Max=1229823, Min=3786, Avg=8118.21, 90=8967, 99=15271, 99.9=234623, 99.99=1229823] 
2018-09-25 15:55:22:259 50 sec: 6579 operations; 135.99 current ops/sec; est completion in 26 seconds [INSERT: Count=1360, Max=1490943, Min=3770, Avg=7344.15, 90=7915, 99=11263, 99.9=232063, 99.99=1490943] 
2018-09-25 15:55:32:260 60 sec: 7926 operations; 134.67 current ops/sec; est completion in 16 seconds [INSERT: Count=1347, Max=976383, Min=3842, Avg=7356.44, 90=8327, 99=13351, 99.9=230271, 99.99=976383] 
2018-09-25 15:55:42:258 70 sec: 9447 operations; 152.15 current ops/sec; est completion in 5 second [INSERT: Count=1521, Max=236799, Min=3694, Avg=6622.54, 90=8519, 99=13559, 99.9=88255, 99.99=236799] 
[cleanup] bdb has 10000-entries
2018-09-25 15:55:46:870 74 sec: 10000 operations; 119.88 current ops/sec; [CLEANUP: Count=1, Max=17375, Min=17360, Avg=17368, 90=17375, 99=17375, 99.9=17375, 99.99=17375] [INSERT: Count=553, Max=1116159, Min=3916, Avg=8301.88, 90=8047, 99=13375, 99.9=138$7, 99.99=1116159] 
```
#### Result
```
[OVERALL], RunTime(ms), 74613
[OVERALL], Throughput(ops/sec), 134.02490182675942
[TOTAL_GCS_PS_Scavenge], Count, 23
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 5287
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 7.08589655958077
[TOTAL_GCS_PS_MarkSweep], Count, 7
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 3921
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 5.255116400627236
[TOTAL_GCs], Count, 30
[TOTAL_GC_TIME], Time(ms), 9208
[TOTAL_GC_TIME_%], Time(%), 12.341012960208007
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 17368.0
[CLEANUP], MinLatency(us), 17360
[CLEANUP], MaxLatency(us), 17375
[CLEANUP], 95thPercentileLatency(us), 17375
[CLEANUP], 99thPercentileLatency(us), 17375
[INSERT], Operations, 10000
[INSERT], AverageLatency(us), 7426.337
[INSERT], MinLatency(us), 3694
[INSERT], MaxLatency(us), 1490943
[INSERT], 95thPercentileLatency(us), 10663
[INSERT], 99thPercentileLatency(us), 13567
[INSERT], Return=OK, 10000
```

### Run
`sudo -E ./bin/ycsb run berkeleydb -s -P workloads/workload_heavy4 -p bdb.db_dir=bdb_wks`
#### Progress
```
2018-09-25 15:58:30:321 10 sec: 1972 operations; 197.18 current ops/sec; est completion in 41 seconds [READ: Count=1393, Max=45983, Min=288, Avg=2365.93, 90=3041, 99=4107, 99.9=45599, 99.99=45983] [UPDATE: Count=581, Max=255871, Min=6020, Avg=10840.01, 90
=13303, 99=16511, 99.9=217599, 99.99=255871] 
2018-09-25 15:58:40:320 20 sec: 4538 operations; 256.6 current ops/sec; est completion in 25 seconds [READ: Count=1799, Max=356863, Min=196, Avg=1838.27, 90=2581, 99=3587, 99.9=4427, 99.99=356863] [UPDATE: Count=766, Max=123007, Min=4796, Avg=8672.62, 90=
11407, 99=14095, 99.9=105471, 99.99=123007] 
2018-09-25 15:58:50:320 30 sec: 7122 operations; 258.4 current ops/sec; est completion in 13 seconds [READ: Count=1858, Max=534015, Min=202, Avg=1691.35, 90=2515, 99=2949, 99.9=3835, 99.99=534015] [UPDATE: Count=727, Max=412927, Min=5196, Avg=9395.34, 90=
11031, 99=14255, 99.9=112959, 99.99=412927] 
2018-09-25 15:59:00:320 40 sec: 9944 operations; 282.2 current ops/sec; est completion in 1 second [READ: Count=1967, Max=3543, Min=223, Avg=1131.67, 90=2477, 99=2903, 99.9=3339, 99.99=3543] [UPDATE: Count=854, Max=169983, Min=4776, Avg=9078.01, 90=11063,
 99=14575, 99.9=162431, 99.99=169983] 
[cleanup] bdb has 10000-entries
2018-09-25 15:59:00:510 40 sec: 10000 operations; 294.74 current ops/sec; [READ: Count=40, Max=2655, Min=280, Avg=1052.45, 90=2317, 99=2655, 99.9=2655, 99.99=2655] [CLEANUP: Count=1, Max=18559, Min=18544, Avg=18552, 90=18559, 99=18559, 99.9=18559, 99.99=1
8559] [UPDATE: Count=15, Max=14951, Min=6692, Avg=8499.07, 90=10167, 99=14951, 99.9=14951, 99.99=14951] 
```
#### Result
```
[OVERALL], RunTime(ms), 40191
[OVERALL], Throughput(ops/sec), 248.81192306735338
[TOTAL_GCS_PS_Scavenge], Count, 18
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 1581
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 3.933716503694857
[TOTAL_GCS_PS_MarkSweep], Count, 5
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 1108
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 2.7568361075862757
[TOTAL_GCs], Count, 23
[TOTAL_GC_TIME], Time(ms), 2689
[TOTAL_GC_TIME_%], Time(%), 6.690552611281133
[READ], Operations, 7057
[READ], AverageLatency(us), 1702.3413631854896
[READ], MinLatency(us), 196
[READ], MaxLatency(us), 534015
[READ], 95thPercentileLatency(us), 2851
[READ], 99thPercentileLatency(us), 3531
[READ], Return=OK, 7057
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 18552.0
[CLEANUP], MinLatency(us), 18544
[CLEANUP], MaxLatency(us), 18559
[CLEANUP], 95thPercentileLatency(us), 18559
[CLEANUP], 99thPercentileLatency(us), 18559
[UPDATE], Operations, 2943
[UPDATE], AverageLatency(us), 9395.781175671083
[UPDATE], MinLatency(us), 4776
[UPDATE], MaxLatency(us), 412927
[UPDATE], 95thPercentileLatency(us), 13127
[UPDATE], 99thPercentileLatency(us), 15511
[UPDATE], Return=OK, 2943
```
*Remark* `iostat`で監視していた限りでは、readが殆ど発生していないように見えた。

## Cannyls
### Load
`sudo -E ./bin/ycsb load cannyls -s -P workloads/workload_heavy4 -p cannyls.storage=cannyls_wks/storage4.lusf`
#### Progress
```
2018-09-25 16:01:45:238 10 sec: 2192 operations; 219.18 current ops/sec; est completion in 36 seconds [INSERT: Count=2192, Max=27567, Min=2974, Avg=4376.41, 90=5303, 99=7331, 99.9=12855, 99.99=27567] 
2018-09-25 16:01:55:238 20 sec: 4752 operations; 256 current ops/sec; est completion in 23 seconds [INSERT: Count=2561, Max=56287, Min=2948, Avg=3895.69, 90=4671, 99=5575, 99.9=18383, 99.99=56287] 
2018-09-25 16:02:05:238 30 sec: 7034 operations; 228.2 current ops/sec; est completion in 13 seconds [INSERT: Count=2281, Max=83199, Min=3020, Avg=4376.18, 90=5219, 99=8295, 99.9=16095, 99.99=83199] 
2018-09-25 16:02:15:238 40 sec: 8672 operations; 163.8 current ops/sec; est completion in 7 second [INSERT: Count=1638, Max=80447, Min=2994, Avg=6096.41, 90=8447, 99=23279, 99.9=59999, 99.99=80447] 
2018-09-25 16:02:22:927 47 sec: 10000 operations; 172.74 current ops/sec; [CLEANUP: Count=1, Max=1779, Min=1779, Avg=1779, 90=1779, 99=1779, 99.9=1779, 99.99=1779] [INSERT: Count=1328, Max=35071, Min=3804, Avg=5783.03, 90=8167, 99=15495, 99.9=34751, 99.99=35071] 
```
#### Result
```
[OVERALL], RunTime(ms), 47688
[OVERALL], Throughput(ops/sec), 209.69635967119612
[TOTAL_GCS_PS_Scavenge], Count, 63
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 175
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.3669686294245932
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 63
[TOTAL_GC_TIME], Time(ms), 175
[TOTAL_GC_TIME_%], Time(%), 0.3669686294245932
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 1779.0
[CLEANUP], MinLatency(us), 1779
[CLEANUP], MaxLatency(us), 1779
[CLEANUP], 95thPercentileLatency(us), 1779
[CLEANUP], 99thPercentileLatency(us), 1779
[INSERT], Operations, 10000
[INSERT], AverageLatency(us), 4721.7795
[INSERT], MinLatency(us), 2948
[INSERT], MaxLatency(us), 83199
[INSERT], 95thPercentileLatency(us), 7863
[INSERT], 99thPercentileLatency(us), 14783
[INSERT], Return=OK, 10000
```

### Run
`sudo -E ./bin/ycsb run cannyls -s -P workloads/workload_heavy4 -p cannyls.storage=cannyls_wks/storage4.lusf`

#### Progress
```
2018-09-25 16:03:46:940 10 sec: 709 operations; 70.89 current ops/sec; est completion in 2 minutes [READ: Count=490, Max=64255, Min=849, Avg=11958.59, 90=24223, 99=39519, 99.9=64255, 99.99=64255] [UPDATE: Count=220, Max=47487, Min=5716, Avg=17563.83, 90=32095, 99=41535, 99.9=47487, 99.99=47487] 
2018-09-25 16:03:56:939 20 sec: 1483 operations; 77.41 current ops/sec; est completion in 1 minute [READ: Count=559, Max=48991, Min=849, Avg=11265.23, 90=26495, 99=39263, 99.9=43327, 99.99=48991] [UPDATE: Count=214, Max=51679, Min=5956, Avg=17143.72, 90=29727, 99=43711, 99.9=51679, 99.99=51679] 
2018-09-25 16:04:06:939 30 sec: 2199 operations; 71.6 current ops/sec; est completion in 1 minute [READ: Count=514, Max=258687, Min=890, Avg=12214.54, 90=26623, 99=37567, 99.9=209919, 99.99=258687] [UPDATE: Count=203, Max=203775, Min=6076, Avg=18264.45, 90=31279, 99=43999, 99.9=203775, 99.99=203775]
...
...
...
2018-09-25 16:05:36:939 120 sec: 8910 operations; 74.9 current ops/sec; est completion in 15 seconds [READ: Count=520, Max=48575, Min=857, Avg=11741.79, 90=23903, 99=40095, 99.9=45407, 99.99=48575] [UPDATE: Count=229, Max=49343, Min=5800, Avg=16955.95, 90=31567, 99=38623, 99.9=49343, 99.99=49343] 
2018-09-25 16:05:46:939 130 sec: 9647 operations; 73.7 current ops/sec; est completion in 5 second [READ: Count=518, Max=41535, Min=873, Avg=11462.56, 90=24127, 99=36415, 99.9=38751, 99.99=41535] [UPDATE: Count=219, Max=49503, Min=5824, Avg=18581.45, 90=32831, 99=44799, 99.9=49503, 99.99=49503] 
start finalizing
finish finalizing
2018-09-25 16:05:52:139 135 sec: 10000 operations; 67.88 current ops/sec; [READ: Count=229, Max=38559, Min=874, Avg=12738.71, 90=26447, 99=37631, 99.9=38559, 99.99=38559] [CLEANUP: Count=1, Max=1988, Min=1988, Avg=1988, 90=1988, 99=1988, 99.9=1988, 99.99=1988] [UPDATE: Count=124, Max=40191, Min=5768, Avg=18373.31, 90=33695, 99=39039, 99.9=40191, 99.99=40191] 
```

#### Result
```
[OVERALL], RunTime(ms), 135200
[OVERALL], Throughput(ops/sec), 73.96449704142012
[TOTAL_GCS_PS_Scavenge], Count, 307
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 663
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.49038461538461536
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 307
[TOTAL_GC_TIME], Time(ms), 663
[TOTAL_GC_TIME_%], Time(%), 0.49038461538461536
[READ], Operations, 7013
[READ], AverageLatency(us), 11720.647511763867
[READ], MinLatency(us), 816
[READ], MaxLatency(us), 258687
[READ], 95thPercentileLatency(us), 30111
[READ], 99thPercentileLatency(us), 38655
[READ], Return=OK, 7013
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 1988.0
[CLEANUP], MinLatency(us), 1988
[CLEANUP], MaxLatency(us), 1988
[CLEANUP], 95thPercentileLatency(us), 1988
[CLEANUP], 99thPercentileLatency(us), 1988
[UPDATE], Operations, 2987
[UPDATE], AverageLatency(us), 17598.851021091396
[UPDATE], MinLatency(us), 5508
[UPDATE], MaxLatency(us), 203775
[UPDATE], 95thPercentileLatency(us), 36319
[UPDATE], 99thPercentileLatency(us), 44607
[UPDATE], Return=OK, 2987
```

**Remark** BerkeleyDBの方が何故か速い（何故？？）

## SimpleDB
### Load
`sudo -E ./bin/ycsb load simpledb -s -P workloads/workload_heavy4 -p simpledb.storage=simpledb_wks/storage4 -p simpledb.storageCapacity=20000000000 -- assign 20GBytes`

#### Progress
```
2018-09-25 16:09:25:291 10 sec: 2077 operations; 207.7 current ops/sec; est completion in 39 seconds [INSERT: Count=2077, Max=16375, Min=3368, Avg=4685.64, 90=5963, 99=7879, 99.9=14567, 99.99=16375] 
2018-09-25 16:09:35:291 20 sec: 4386 operations; 230.9 current ops/sec; est completion in 26 seconds [INSERT: Count=2309, Max=21599, Min=3328, Avg=4320.34, 90=5199, 99=6211, 99.9=16111, 99.99=21599] 
2018-09-25 16:09:45:291 30 sec: 6775 operations; 238.9 current ops/sec; est completion in 15 seconds [INSERT: Count=2389, Max=8071, Min=3044, Avg=4178.85, 90=5243, 99=6435, 99.9=7415, 99.99=8071] 
2018-09-25 16:09:55:291 40 sec: 8643 operations; 186.8 current ops/sec; est completion in 7 second [INSERT: Count=1868, Max=41887, Min=3248, Avg=5344.59, 90=7991, 99=12911, 99.9=25583, 99.99=41887] 
start finalizing
finish finalizing
2018-09-25 16:10:03:143 47 sec: 10000 operations; 172.82 current ops/sec; [CLEANUP: Count=1, Max=3711, Min=3710, Avg=3711, 90=3711, 99=3711, 99.9=3711, 99.99=3711] [INSERT: Count=1357, Max=292863, Min=3942, Avg=5775.96, 90=8127, 99=13471, 99.9=28447, 99.9
9=292863] 
```

#### Result
```
[OVERALL], RunTime(ms), 47852
[OVERALL], Throughput(ops/sec), 208.9776811836496
[TOTAL_GCS_PS_Scavenge], Count, 162
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 377
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.7878458580623589
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 162
[TOTAL_GC_TIME], Time(ms), 377
[TOTAL_GC_TIME_%], Time(%), 0.7878458580623589
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 3711.0
[CLEANUP], MinLatency(us), 3710
[CLEANUP], MaxLatency(us), 3711
[CLEANUP], 95thPercentileLatency(us), 3711
[CLEANUP], 99thPercentileLatency(us), 3711
[INSERT], Operations, 10000
[INSERT], AverageLatency(us), 4751.2679
[INSERT], MinLatency(us), 3044
[INSERT], MaxLatency(us), 292863
[INSERT], 95thPercentileLatency(us), 7663
[INSERT], 99thPercentileLatency(us), 9031
[INSERT], Return=OK, 10000
```

### Run
`sudo -E ./bin/ycsb run simpledb -s -P workloads/workload_heavy4 -p simpledb.storage=simpledb_wks/storage4`

#### Progress
```
2018-09-25 16:10:43:610 10 sec: 861 operations; 86.1 current ops/sec; est completion in 1 minute [READ: Count=583, Max=38079, Min=714, Avg=8968.51, 90=20079, 99=29007, 99.9=37887, 99.99=38079] [UPDATE: Count=279, Max=40767, Min=5656, Avg=16145.15, 90=26831, 99=36063, 99.9=40767, 99.99=40767] 
2018-09-25 16:10:53:610 20 sec: 1773 operations; 91.2 current ops/sec; est completion in 1 minute [READ: Count=653, Max=35231, Min=728, Avg=9507.97, 90=19039, 99=28111, 99.9=33791, 99.99=35231] [UPDATE: Count=259, Max=35551, Min=5632, Avg=14540.78, 90=26415, 99=32415, 99.9=35551, 99.99=35551] 
2018-09-25 16:11:03:610 30 sec: 2715 operations; 94.2 current ops/sec; est completion in 1 minute [READ: Count=657, Max=36991, Min=693, Avg=9089.85, 90=19663, 99=29263, 99.9=36319, 99.99=36991] [UPDATE: Count=284, Max=41343, Min=5248, Avg=14035.12, 90=22543, 99=39167, 99.9=41343, 99.99=41343] 
...
...
...
2018-09-25 16:12:03:610 90 sec: 8809 operations; 103.9 current ops/sec; est completion in 13 seconds [READ: Count=747, Max=36031, Min=727, Avg=8119.78, 90=19279, 99=30511, 99.9=34207, 99.99=36031] [UPDATE: Count=292, Max=39839, Min=5480, Avg=13470.34, 90=22367, 99=33407, 99.9=39839, 99.99=39839] 
2018-09-25 16:12:13:609 100 sec: 9981 operations; 117.2 current ops/sec; est completion in 1 second [READ: Count=841, Max=31935, Min=713, Avg=6815.61, 90=15703, 99=27471, 99.9=31775, 99.99=31935] [UPDATE: Count=331, Max=37855, Min=5620, Avg=12864.34, 90=21503, 99=32751, 99.9=37855, 99.99=37855] 
start finalizing
finish finalizing
2018-09-25 16:12:13:830 100 sec: 10000 operations; 86.36 current ops/sec; [READ: Count=14, Max=27215, Min=803, Avg=9926.71, 90=23839, 99=27215, 99.9=27215, 99.99=27215] [CLEANUP: Count=1, Max=4067, Min=4066, Avg=4067, 90=4067, 99=4067, 99.9=4067, 99.99=4067] [UPDATE: Count=5, Max=19519, Min=6492, Avg=15092.4, 90=19519, 99=19519, 99.9=19519, 99.99=19519] 
```

#### Result
```
[OVERALL], RunTime(ms), 100220
[OVERALL], Throughput(ops/sec), 99.78048293753741
[TOTAL_GCS_PS_Scavenge], Count, 278
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 620
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.618638994212732
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 278
[TOTAL_GC_TIME], Time(ms), 620
[TOTAL_GC_TIME_%], Time(%), 0.618638994212732
[READ], Operations, 7023
[READ], AverageLatency(us), 8279.060088281361
[READ], MinLatency(us), 693
[READ], MaxLatency(us), 38079
[READ], 95thPercentileLatency(us), 22863
[READ], 99thPercentileLatency(us), 29311
[READ], Return=OK, 7023
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 4067.0
[CLEANUP], MinLatency(us), 4066
[CLEANUP], MaxLatency(us), 4067
[CLEANUP], 95thPercentileLatency(us), 4067
[CLEANUP], 99thPercentileLatency(us), 4067
[UPDATE], Operations, 2977
[UPDATE], AverageLatency(us), 13995.282499160228
[UPDATE], MinLatency(us), 5248
[UPDATE], MaxLatency(us), 44095
[UPDATE], 95thPercentileLatency(us), 28207
[UPDATE], 99thPercentileLatency(us), 34591
[UPDATE], Return=OK, 2977
```

# Valueが小さめ 100Kbyte
```
recordcount=500000
operationcount=100000
fieldcount=10
fieldlength=10000
# value size 100KByte <= 10 * 10_000
# total 100KByte * 500_000 = 50G

workload=com.yahoo.ycsb.workloads.CoreWorkload

readallfields=true
writeallfields=true

readproportion=0.7
updateproportion=0.3
scanproportion=0
insertproportion=0

requestdistribution=uniform
```
## RocksDB
### Load
`sudo -E ./bin/ycsb load rocksdb -s -P workloads/workload_light1 -p rocksdb.dir=rocksdb_data`
#### Progress
```
2018-09-25 16:22:18:373 10 sec: 17438 operations; 1743.8 current ops/sec; est completion in 4 minutes [INSERT: Count=17443, Max=13151, Min=301, Avg=556.69, 90=632, 99=1791, 99.9=7451, 99.99=8167] 
2018-09-25 16:22:28:372 20 sec: 24630 operations; 719.2 current ops/sec; est completion in 6 minutes [INSERT: Count=7189, Max=8535, Min=349, Avg=1385.66, 90=7255, 99=7519, 99.9=8207, 99.99=8479] 
2018-09-25 16:22:38:372 30 sec: 31647 operations; 701.7 current ops/sec; est completion in 7 minutes [INSERT: Count=7017, Max=10495, Min=352, Avg=1420.88, 90=7267, 99=8823, 99.9=9455, 99.99=9527] 
...
2018-09-25 16:34:58:372 770 sec: 284281 operations; 10.8 current ops/sec; est completion in 9 minutes [INSERT: Count=108, Max=111999, Min=70464, Avg=92866.37, 90=110335, 99=110655, 99.9=111999, 99.99=111999] 
2018-09-25 16:35:08:372 780 sec: 284352 operations; 7.1 current ops/sec; est completion in 9 minutes [INSERT: Count=71, Max=215295, Min=87744, Avg=139812.96, 90=213759, 99=214143, 99.9=215295, 99.99=215295] 
2018-09-25 16:35:18:373 790 sec: 290129 operations; 577.7 current ops/sec; est completion in 9 minutes [INSERT: Count=5777, Max=192383, Min=357, Avg=1731.41, 90=672, 99=3267, 99.9=153599, 99.99=191231] 
2018-09-25 16:35:28:372 800 sec: 290143 operations; 1.4 current ops/sec; est completion in 9 minutes [INSERT: Count=14, Max=3448831, Min=190336, Avg=613888, 90=1413119, 99=3448831, 99.9=3448831, 99.99=3448831] 
2018-09-25 16:35:38:372 810 sec: 292670 operations; 252.7 current ops/sec; est completion in 9 minutes [INSERT: Count=2527, Max=6062079, Min=409, Avg=2983.75, 90=780, 99=1227, 99.9=3991, 99.99=6062079] 
2018-09-25 16:35:48:372 820 sec: 292672 operations; 0.2 current ops/sec; est completion in 9 minutes [INSERT: Count=2, Max=4370431, Min=3913728, Avg=4141568, 90=4370431, 99=4370431, 99.9=4370431, 99.99=4370431] 
2018-09-25 16:35:58:372 830 sec: 292675 operations; 0.3 current ops/sec; est completion in 9 minutes [INSERT: Count=3, Max=6119423, Min=3131392, Avg=4388181.33, 90=6119423, 99=6119423, 99.9=6119423, 99.99=6119423] 
...
2018-09-25 16:55:18:372 1990 sec: 498470 operations; 156.1 current ops/sec; est completion in 7 second [INSERT: Count=1560, Max=11151, Min=770, Avg=6402.52, 90=8495, 99=9431, 99.9=10463, 99.99=11151] 
2018-09-25 16:55:28:372 2000 sec: 499845 operations; 137.5 current ops/sec; est completion in 1 second [INSERT: Count=1376, Max=11735, Min=699, Avg=7265.88, 90=9343, 99=9503, 99.9=11711, 99.99=11735] 
2018-09-25 16:55:36:597 2008 sec: 500000 operations; 18.84 current ops/sec; [CLEANUP: Count=1, Max=6828031, Min=6823936, Avg=6825984, 90=6828031, 99=6828031, 99.9=6828031, 99.99=6828031] [INSERT: Count=154, Max=11255, Min=837, Avg=9046.92, 90=10727, 99=10943, 99.9=11255, 
99.99=11255]
```
かなりムラがある

#### Result
```
[OVERALL], RunTime(ms), 2008225
[OVERALL], Throughput(ops/sec), 248.9760858469544
[TOTAL_GCS_PS_Scavenge], Count, 1609
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 2982
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.1484893375991236
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 1609
[TOTAL_GC_TIME], Time(ms), 2982
[TOTAL_GC_TIME_%], Time(%), 0.1484893375991236
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 6825984.0
[CLEANUP], MinLatency(us), 6823936
[CLEANUP], MaxLatency(us), 6828031
[CLEANUP], 95thPercentileLatency(us), 6828031
[CLEANUP], 99thPercentileLatency(us), 6828031
[INSERT], Operations, 500000
[INSERT], AverageLatency(us), 3998.682634
[INSERT], MinLatency(us), 301
[INSERT], MaxLatency(us), 24444927
[INSERT], 95thPercentileLatency(us), 9463
[INSERT], 99thPercentileLatency(us), 36415
[INSERT], Return=OK, 500000
```

### Run
`sudo -E ./bin/ycsb run rocksdb -s -P workloads/workload_light1 -p rocksdb.dir=rocksdb_data`

#### Progress
```
2018-09-25 17:19:29:157 10 sec: 3 operations; 0.3 current ops/sec; est completion in 3 days 20 hours [READ: Count=2, Max=588799, Min=194816, Avg=391712, 90=588799, 99=588799, 99.9=588799, 99.99=588799] [UPDATE: Count=1, Max=905215, Min=904704, Avg=904960, 90=905215, 99=905215, 99.9=905215, 99.99=905215] 
2018-09-25 17:19:39:158 20 sec: 15 operations; 1.2 current ops/sec; est completion in 1 day 13 hours [READ: Count=9, Max=2267135, Min=2328, Avg=1017165.44, 90=2085887, 99=2267135, 99.9=2267135, 99.99=2267135] [UPDATE: Count=3, Max=310527, Min=229120, Avg=278805.33, 90=310527, 99=310527, 99.9=310527, 99.99=310527] 
2018-09-25 17:19:49:158 30 sec: 25 operations; 1 current ops/sec; est completion in 1 day 9 hours [READ: Count=6, Max=2768895, Min=90560, Avg=1046576, 90=1487871, 99=2768895, 99.9=2768895, 99.99=2768895] [UPDATE: Count=4, Max=1893375, Min=78144, Avg=1013400, 90=1893375, 99=1893375, 99.9=1893375, 99.99=1893375]
...
...
...
2018-09-25 17:48:09:158 1730 sec: 92804 operations; 95.3 current ops/sec; est completion in 2 minutes [READ: Count=657, Max=709631, Min=63, Avg=8348.36, 90=1302, 99=252927, 99.9=562687, 99.99=709631] [UPDATE: Count=296, Max=818687, Min=692, Avg=14537.38, 90=2375, 99=380927, 99.9=818687, 99.99=818687] 
2018-09-25 17:48:19:157 1740 sec: 98198 operations; 539.4 current ops/sec; est completion in 32 seconds [READ: Count=3782, Max=529919, Min=52, Avg=1406.79, 90=1320, 99=11503, 99.9=26255, 99.99=529919] [UPDATE: Count=1612, Max=1225727, Min=631, Avg=3043.66, 90=2157, 99=12543, 99.9=128639, 99.99=1225727] 
2018-09-25 17:48:21:736 1742 sec: 100000 operations; 698.72 current ops/sec; [READ: Count=1256, Max=17775, Min=51, Avg=1167.04, 90=1359, 99=11119, 99.9=15919, 99.99=17775] [CLEANUP: Count=1, Max=133119, Min=132992, Avg=133056, 90=133119, 99=133119, 99.9=133119, 99.99=133119] [UPDATE: Count=546, Max=13903, Min=634, Avg=1780.61, 90=2153, 99=10807, 99.9=13439, 99.99=13903] 
```
#### Run
```
[OVERALL], RunTime(ms), 1742579
[OVERALL], Throughput(ops/sec), 57.38620745458312
[TOTAL_GCS_PS_Scavenge], Count, 312
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 642
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.03684194518584236
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 312
[TOTAL_GC_TIME], Time(ms), 642
[TOTAL_GC_TIME_%], Time(%), 0.03684194518584236
[READ], Operations, 70025
[READ], AverageLatency(us), 16976.35631560157
[READ], MinLatency(us), 50
[READ], MaxLatency(us), 4075519
[READ], 95thPercentileLatency(us), 13679
[READ], 99thPercentileLatency(us), 507135
[READ], Return=OK, 70025
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 133056.0
[CLEANUP], MinLatency(us), 132992
[CLEANUP], MaxLatency(us), 133119
[CLEANUP], 95thPercentileLatency(us), 133119
[CLEANUP], 99thPercentileLatency(us), 133119
[UPDATE], Operations, 29975
[UPDATE], AverageLatency(us), 18184.94018348624
[UPDATE], MinLatency(us), 631
[UPDATE], MaxLatency(us), 2695167
[UPDATE], 95thPercentileLatency(us), 15591
[UPDATE], 99thPercentileLatency(us), 513279
[UPDATE], Return=OK, 29975
```

## BerkeleyDB

### Load
`sudo -E ./bin/ycsb load berkeleydb -s -P workloads/workload_light1 -p bdb.db_dir=bdb_wks`

#### Progress
```
2018-09-25 17:53:30:863 10 sec: 11447 operations; 1144.7 current ops/sec; est completion in 7 minutes [INSERT: Count=11452, Max=335359, Min=322, Avg=843.79, 90=1472, 99=3985, 99.9=10487, 99.99=132991] 
2018-09-25 17:53:40:862 20 sec: 23651 operations; 1220.4 current ops/sec; est completion in 6 minutes [INSERT: Count=12201, Max=531967, Min=335, Avg=814.87, 90=1395, 99=3055, 99.9=7975, 99.99=247679] 
2018-09-25 17:53:50:862 30 sec: 35489 operations; 1183.8 current ops/sec; est completion in 6 minutes [INSERT: Count=11838, Max=713727, Min=345, Avg=840.88, 90=1397, 99=2649, 99.9=7399, 99.99=659455] 
...
...
...
2018-09-25 17:59:40:862 380 sec: 476538 operations; 1273.3 current ops/sec; est completion in 19 seconds [INSERT: Count=12733, Max=328959, Min=398, Avg=782.26, 90=1449, 99=3221, 99.9=7899, 99.99=136959] 
2018-09-25 17:59:50:862 390 sec: 488840 operations; 1230.2 current ops/sec; est completion in 9 second [INSERT: Count=12302, Max=780287, Min=288, Avg=809.84, 90=1365, 99=3379, 99.9=8263, 99.99=157695] 
[cleanup] bdb has 500000-entries
2018-09-25 18:00:00:167 399 sec: 500000 operations; 1199.36 current ops/sec; [CLEANUP: Count=1, Max=146431, Min=146304, Avg=146368, 90=146431, 99=146431, 99.9=146431, 99.99=146431] [INSERT: Count=11159, Max=738303, Min=399, Avg=817.46, 90=1420, 99=3263, 99.9=7679, 99.99=77567] 
```

#### Result
```
[OVERALL], RunTime(ms), 399305
[OVERALL], Throughput(ops/sec), 1252.1756552009115
[TOTAL_GCS_PS_Scavenge], Count, 148
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 17463
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 4.373348693354704
[TOTAL_GCS_PS_MarkSweep], Count, 24
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 15463
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 3.872478431274339
[TOTAL_GCs], Count, 172
[TOTAL_GC_TIME], Time(ms), 32926
[TOTAL_GC_TIME_%], Time(%), 8.245827124629043
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 146368.0
[CLEANUP], MinLatency(us), 146304
[CLEANUP], MaxLatency(us), 146431
[CLEANUP], 95thPercentileLatency(us), 146431
[CLEANUP], 99thPercentileLatency(us), 146431
[INSERT], Operations, 500000
[INSERT], AverageLatency(us), 794.018404
[INSERT], MinLatency(us), 268
[INSERT], MaxLatency(us), 1620991
[INSERT], 95thPercentileLatency(us), 1748
[INSERT], 99thPercentileLatency(us), 3129
[INSERT], Return=OK, 500000
```

### Run
`sudo -E ./bin/ycsb run berkeleydb -s -P workloads/workload_light1 -p bdb.db_dir=bdb_wks`

#### Progress
```
2018-09-25 18:04:26:752 0 sec: 0 operations; est completion in 0 second 
2018-09-25 18:04:36:677 10 sec: 0 operations; est completion in 106751991167300 days 15 hours 
2018-09-25 18:04:46:677 20 sec: 0 operations; est completion in 106751991167300 days 15 hours 
2018-09-25 18:04:56:677 30 sec: 0 operations; est completion in 106751991167300 days 15 hours 
2018-09-25 18:05:06:677 40 sec: 0 operations; est completion in 106751991167300 days 15 hours 
[init] bdb has 500000-entries
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
2018-09-25 18:05:16:677 50 sec: 205 operations; 20.5 current ops/sec; est completion in 6 hours 45 minutes [READ: Count=152, Max=25023, Min=736, Avg=10903.75, 90=17695, 99=21087, 99.9=25023, 99.99=25023] [UPDATE: Count=53, Max=286463, Min=1530, Avg=19728.21, 90=23391, 99=
36735, 99.9=286463, 99.99=286463] 
2018-09-25 18:05:26:677 60 sec: 1035 operations; 83 current ops/sec; est completion in 1 hour 35 minutes [READ: Count=605, Max=124287, Min=80, Avg=11727.63, 90=18511, 99=48607, 99.9=113407, 99.99=124287] [UPDATE: Count=225, Max=103423, Min=986, Avg=12777.72, 90=19295, 99=
35423, 99.9=103423, 99.99=103423] 
2018-09-25 18:05:36:677 70 sec: 1931 operations; 89.6 current ops/sec; est completion in 59 minutes [READ: Count=630, Max=122623, Min=76, Avg=10848.41, 90=17807, 99=41279, 99.9=82239, 99.99=122623] [UPDATE: Count=266, Max=45471, Min=773, Avg=11785.84, 90=18975, 99=31087, 
99.9=45471, 99.99=45471] 
...
...
...
2018-09-25 18:19:06:677 880 sec: 98320 operations; 129.6 current ops/sec; est completion in 16 seconds [READ: Count=874, Max=178431, Min=47, Avg=7531.38, 90=11791, 99=24927, 99.9=97023, 99.99=178431] [UPDATE: Count=422, Max=88191, Min=623, Avg=8104.06, 90=12639, 99=21983, 99.9=88191, 99.99=88191] 
2018-09-25 18:19:16:677 890 sec: 99651 operations; 133.1 current ops/sec; est completion in 4 second [READ: Count=912, Max=90879, Min=41, Avg=7178.93, 90=11775, 99=21871, 99.9=83967, 99.99=90879] [UPDATE: Count=419, Max=64479, Min=595, Avg=8225.57, 90=12783, 99=29663, 99.9=64479, 99.99=64479] 
[cleanup] bdb has 500000-entries
2018-09-25 18:19:19:728 893 sec: 100000 operations; 114.39 current ops/sec; [READ: Count=251, Max=59519, Min=45, Avg=7839.77, 90=12471, 99=27487, 99.9=59519, 99.99=59519] [CLEANUP: Count=1, Max=194559, Min=194432, Avg=194496, 90=194559, 99=194559, 99.9=194559, 99.99=194559] [UPDATE: Count=98, Max=60863, Min=749, Avg=9061.89, 90=13479, 99=40255, 99.9=60863, 99.99=60863] 
```

#### Result
```
[OVERALL], RunTime(ms), 893051
[OVERALL], Throughput(ops/sec), 111.97568783865647
[TOTAL_GCS_PS_Scavenge], Count, 89
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 4710
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.5274054897200721
[TOTAL_GCS_PS_MarkSweep], Count, 10
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 3788
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.42416390553283073
[TOTAL_GCs], Count, 99
[TOTAL_GC_TIME], Time(ms), 8498
[TOTAL_GC_TIME_%], Time(%), 0.9515693952529026
[READ], Operations, 69839
[READ], AverageLatency(us), 8145.499949884735
[READ], MinLatency(us), 32
[READ], MaxLatency(us), 607743
[READ], 95thPercentileLatency(us), 15639
[READ], 99thPercentileLatency(us), 27183
[READ], Return=OK, 69839
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 194496.0
[CLEANUP], MinLatency(us), 194432
[CLEANUP], MaxLatency(us), 194559
[CLEANUP], 95thPercentileLatency(us), 194559
[CLEANUP], 99thPercentileLatency(us), 194559
[UPDATE], Operations, 30161
[UPDATE], AverageLatency(us), 9144.443851331189
[UPDATE], MinLatency(us), 413
[UPDATE], MaxLatency(us), 860671
[UPDATE], 95thPercentileLatency(us), 16895
[UPDATE], 99thPercentileLatency(us), 29215
[UPDATE], Return=OK, 30161
```

## Cannyls
### Load
`sudo -E ./bin/ycsb load cannyls -s -P workloads/workload_light1 -p cannyls.storage=cannyls_wks/light1.lusf`
#### Progress
```
2018-09-25 18:24:47:909 10 sec: 14855 operations; 1485.5 current ops/sec; est completion in 5 minutes [INSERT: Count=14859, Max=163839, Min=246, Avg=638.68, 90=884, 99=1508, 99.9=2211, 99.99=12191] 
2018-09-25 18:24:57:908 20 sec: 31191 operations; 1633.6 current ops/sec; est completion in 5 minutes [INSERT: Count=16335, Max=5795, Min=277, Avg=604.93, 90=689, 99=1001, 99.9=1537, 99.99=3813] 
2018-09-25 18:25:07:908 30 sec: 52349 operations; 2115.8 current ops/sec; est completion in 4 minutes [INSERT: Count=21158, Max=3693, Min=277, Avg=468.26, 90=652, 99=725, 99.9=1180, 99.99=2985] 
...
...
...
2018-09-25 18:28:57:908 260 sec: 451879 operations; 1528.9 current ops/sec; est completion in 28 seconds [INSERT: Count=15291, Max=907775, Min=395, Avg=664.87, 90=694, 99=930, 99.9=2829, 99.99=3799] 
2018-09-25 18:29:07:908 270 sec: 467394 operations; 1551.5 current ops/sec; est completion in 19 seconds [INSERT: Count=15514, Max=3159, Min=393, Avg=640.32, 90=689, 99=958, 99.9=2733, 99.99=2985] 
2018-09-25 18:29:17:909 280 sec: 484260 operations; 1686.6 current ops/sec; est completion in 10 seconds [INSERT: Count=16869, Max=2979, Min=393, Avg=589.08, 90=688, 99=896, 99.9=2625, 99.99=2797]
```

#### Result
```
[OVERALL], RunTime(ms), 289124
[OVERALL], Throughput(ops/sec), 1729.361796322685
[TOTAL_GCS_PS_Scavenge], Count, 1236
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 2181
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.7543476155559553
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 1236
[TOTAL_GC_TIME], Time(ms), 2181
[TOTAL_GC_TIME_%], Time(%), 0.7543476155559553
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 18728.0
[CLEANUP], MinLatency(us), 18720
[CLEANUP], MaxLatency(us), 18735
[CLEANUP], 95thPercentileLatency(us), 18735
[CLEANUP], 99thPercentileLatency(us), 18735
[INSERT], Operations, 500000
[INSERT], AverageLatency(us), 573.602838
[INSERT], MinLatency(us), 246
[INSERT], MaxLatency(us), 920575
[INSERT], 95thPercentileLatency(us), 696
[INSERT], 99thPercentileLatency(us), 1088
[INSERT], Return=OK, 500000
```

### Run
`sudo -E ./bin/ycsb run cannyls -s -P workloads/workload_light1 -p cannyls.storage=cannyls_wks/light1.lusf`
#### Progress
```
2018-09-25 18:33:21:712 10 sec: 879 operations; 87.9 current ops/sec; est completion in 18 minutes [READ: Count=614, Max=277759, Min=174, Avg=9865.49, 90=16055, 99=26975, 99.9=48063, 99.99=277759] [UPDATE: Count=266, Max=133119, Min=762, Avg=10812.82, 90=17375, 99=28015, 99.9=133119, 99.99=133119] 
2018-09-25 18:33:31:712 20 sec: 1912 operations; 103.3 current ops/sec; est completion in 17 minutes [READ: Count=723, Max=33087, Min=178, Avg=9336.82, 90=16735, 99=25247, 99.9=31295, 99.99=33087] [UPDATE: Count=309, Max=35071, Min=828, Avg=10363.79, 90=17519, 99=25423, 99.9=35071, 99.99=35071] 
2018-09-25 18:33:41:713 30 sec: 2936 operations; 102.4 current ops/sec; est completion in 16 minutes [READ: Count=708, Max=38719, Min=170, Avg=9556.95, 90=16927, 99=26111, 99.9=33983, 99.99=38719] [UPDATE: Count=316, Max=69503, Min=765, Avg=10183.61, 90=17599, 99=26175, 99.9=69503, 99.99=69503] 
...
...
...
2018-09-25 18:49:21:712 970 sec: 98723 operations; 98.1 current ops/sec; est completion in 13 seconds [READ: Count=674, Max=34847, Min=171, Avg=9921.96, 90=17535, 99=26399, 99.9=32335, 99.99=34847] [UPDATE: Count=306, Max=91583, Min=785, Avg=10775.74, 90=18559, 99=30943, 99.9=91583, 99.99=91583] 
2018-09-25 18:49:31:712 980 sec: 99707 operations; 98.4 current ops/sec; est completion in 3 second [READ: Count=692, Max=32447, Min=160, Avg=9957.77, 90=17455, 99=26143, 99.9=29823, 99.99=32447] [UPDATE: Count=292, Max=97791, Min=820, Avg=10615.36, 90=17791, 99=26559, 99.9=97791, 99.99=97791] 
start finalizing
finish finalizing
2018-09-25 18:49:34:614 982 sec: 100000 operations; 101 current ops/sec; [READ: Count=206, Max=27263, Min=197, Avg=9309.5, 90=16199, 99=26495, 99.9=27263, 99.99=27263] [CLEANUP: Count=1, Max=30271, Min=30256, Avg=30264, 90=30271, 99=30271, 99.9=30271, 99.99=30271] [UPDATE: Count=87, Max=41695, Min=825, Avg=11044.78, 90=18079, 99=23823, 99.9=41695, 99.99=41695]
```

#### Result
```
[OVERALL], RunTime(ms), 982902
[OVERALL], Throughput(ops/sec), 101.73954270110347
[TOTAL_GCS_PS_Scavenge], Count, 314
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 737
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.07498204297071324
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 314
[TOTAL_GC_TIME], Time(ms), 737
[TOTAL_GC_TIME_%], Time(%), 0.07498204297071324
[READ], Operations, 69840
[READ], AverageLatency(us), 9600.539404352807
[READ], MinLatency(us), 149
[READ], MaxLatency(us), 277759
[READ], 95thPercentileLatency(us), 18671
[READ], 99thPercentileLatency(us), 26383
[READ], Return=OK, 69840
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 30264.0
[CLEANUP], MinLatency(us), 30256
[CLEANUP], MaxLatency(us), 30271
[CLEANUP], 95thPercentileLatency(us), 30271
[CLEANUP], 99thPercentileLatency(us), 30271
[UPDATE], Operations, 30160
[UPDATE], AverageLatency(us), 10296.756962864722
[UPDATE], MinLatency(us), 691
[UPDATE], MaxLatency(us), 133119
[UPDATE], 95thPercentileLatency(us), 19295
[UPDATE], 99thPercentileLatency(us), 27007
[UPDATE], Return=OK, 30160
```

## SimpleDB

### Load

`sudo -E ./bin/ycsb load simpledb -s -P workloads/workload_light1 -p simpledb.storage=simpledb_wks/light1 -p simpledb.storageCapacity=300000000000` 

#### Progress
```
2018-09-25 19:01:00:217 10 sec: 23306 operations; 2330.37 current ops/sec; est completion in 3 minutes [INSERT: Count=23360, Max=11671, Min=224, Avg=413.4, 90=508, 99=1006, 99.9=1644, 99.99=8919] 
2018-09-25 19:01:10:216 20 sec: 50083 operations; 2677.97 current ops/sec; est completion in 3 minutes [INSERT: Count=26726, Max=3383, Min=279, Avg=370.31, 90=431, 99=575, 99.9=907, 99.99=2723] 
2018-09-25 19:01:20:216 30 sec: 68909 operations; 1882.6 current ops/sec; est completion in 3 minutes [INSERT: Count=18823, Max=32703, Min=279, Avg=527.76, 90=558, 99=3899, 99.9=6679, 99.99=13063] 
...
...
...
2018-09-25 19:05:10:216 260 sec: 465402 operations; 1722.9 current ops/sec; est completion in 20 seconds [INSERT: Count=17230, Max=55135, Min=282, Avg=577.78, 90=580, 99=4025, 99.9=10855, 99.99=12583] 
2018-09-25 19:05:20:216 270 sec: 482425 operations; 1702.3 current ops/sec; est completion in 10 seconds [INSERT: Count=17023, Max=94207, Min=284, Avg=584.83, 90=571, 99=4115, 99.9=10767, 99.99=58271] 
2018-09-25 19:05:30:216 280 sec: 499476 operations; 1705.1 current ops/sec; est completion in 1 second [INSERT: Count=17053, Max=94463, Min=286, Avg=583.6, 90=587, 99=3897, 99.9=9255, 99.99=16575] 
```

#### Result
```
[OVERALL], RunTime(ms), 280623
[OVERALL], Throughput(ops/sec), 1781.7498922041316
[TOTAL_GCS_PS_Scavenge], Count, 1277
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 2209
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.7871771023757853
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 1277
[TOTAL_GC_TIME], Time(ms), 2209
[TOTAL_GC_TIME_%], Time(%), 0.7871771023757853
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 323968.0
[CLEANUP], MinLatency(us), 323840
[CLEANUP], MaxLatency(us), 324095
[CLEANUP], 95thPercentileLatency(us), 324095
[CLEANUP], 99thPercentileLatency(us), 324095
[INSERT], Operations, 500000
[INSERT], AverageLatency(us), 557.182718
[INSERT], MinLatency(us), 224
[INSERT], MaxLatency(us), 94463
[INSERT], 95thPercentileLatency(us), 684
[INSERT], 99thPercentileLatency(us), 3955
[INSERT], Return=OK, 500000
```

### Run

`sudo -E ./bin/ycsb run simpledb -s -P workloads/workload_light1 -p simpledb.storage=simpledb_wks/light1`

#### Progress

```
2018-09-25 19:18:42:160 10 sec: 1185 operations; 118.49 current ops/sec; est completion in 13 minutes [READ: Count=807, Max=35807, Min=169, Avg=7248.42, 90=11023, 99=22335, 99.9=29599, 99.99=35807] [UPDATE: Count=379, Max=37247, Min=760, Avg=8385.08, 90=11799, 99=27247, 99.9=37247, 99.99=37247] 
2018-09-25 19:18:52:160 20 sec: 2550 operations; 136.5 current ops/sec; est completion in 12 minutes [READ: Count=988, Max=27679, Min=154, Avg=7050.81, 90=10663, 99=21743, 99.9=26799, 99.99=27679] [UPDATE: Count=376, Max=30063, Min=748, Avg=7936.84, 90=11495, 99=23279, 99.9=30063, 99.99=30063] 
2018-09-25 19:19:02:160 30 sec: 3860 operations; 131 current ops/sec; est completion in 12 minutes [READ: Count=925, Max=28495, Min=155, Avg=7392.51, 90=10975, 99=24031, 99.9=27023, 99.99=28495] [UPDATE: Count=385, Max=35551, Min=688, Avg=8154.69, 90=11495, 99=21215, 99.9=35551, 99.99=35551] 
...
...
...
2018-09-25 19:30:12:160 700 sec: 97139 operations; 144.41 current ops/sec; est completion in 21 seconds [READ: Count=995, Max=27455, Min=158, Avg=6669.96, 90=10727, 99=21327, 99.9=25407, 99.99=27455] [UPDATE: Count=448, Max=28943, Min=729, Avg=7483.98, 90=11359, 99=22543, 99.9=28943, 99.99=28943] 
2018-09-25 19:30:22:160 710 sec: 98570 operations; 143.1 current ops/sec; est completion in 11 seconds [READ: Count=1030, Max=28431, Min=171, Avg=6730.18, 90=10599, 99=20815, 99.9=27823, 99.99=28431] [UPDATE: Count=401, Max=34047, Min=759, Avg=7579.48, 90=11439, 99=23951, 99.9=34047, 99.99=34047] 
2018-09-25 19:30:32:160 720 sec: 99981 operations; 141.1 current ops/sec; est completion in 1 second [READ: Count=979, Max=36287, Min=154, Avg=6799.52, 90=10775, 99=22175, 99.9=34367, 99.99=36287] [UPDATE: Count=433, Max=28175, Min=721, Avg=7759.39, 90=11623, 99=23759, 99.9=28175, 99.99=28175]
```

#### Result
```
[OVERALL], RunTime(ms), 720293
[OVERALL], Throughput(ops/sec), 138.83239181832948
[TOTAL_GCS_PS_Scavenge], Count, 314
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 678
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.09412836165282738
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 314
[TOTAL_GC_TIME], Time(ms), 678
[TOTAL_GC_TIME_%], Time(%), 0.09412836165282738
[READ], Operations, 69768
[READ], AverageLatency(us), 6974.803778236441
[READ], MinLatency(us), 140
[READ], MaxLatency(us), 47999
[READ], 95thPercentileLatency(us), 11415
[READ], 99thPercentileLatency(us), 22415
[READ], Return=OK, 69768
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 146752.0
[CLEANUP], MinLatency(us), 146688
[CLEANUP], MaxLatency(us), 146815
[CLEANUP], 95thPercentileLatency(us), 146815
[CLEANUP], 99thPercentileLatency(us), 146815
[UPDATE], Operations, 30232
[UPDATE], AverageLatency(us), 7667.41958851548
[UPDATE], MinLatency(us), 688
[UPDATE], MaxLatency(us), 59711
[UPDATE], 95thPercentileLatency(us), 12095
[UPDATE], 99thPercentileLatency(us), 23359
[UPDATE], Return=OK, 30232
```

# Valueが小さめ（10kbyte)

```
recordcount=10000000
operationcount=10000000
fieldcount=10
fieldlength=1000
# value size 10KByte <= 10 * 1_000
# total 10KByte * 10_000_000 = 100G

workload=com.yahoo.ycsb.workloads.CoreWorkload

readallfields=true
writeallfields=true

readproportion=0.7
updateproportion=0.3
scanproportion=0
insertproportion=0

requestdistribution=uniform
```

## RocksDB

### Load

### Run
`sudo -E ./bin/ycsb run rocksdb -s -P workloads/workload_light2 -p rocksdb.dir=rocksdb_data`

#### Progress
```
2018-09-27 03:24:12:148 55170 sec: 9997894 operations; 187.6 current ops/sec; est completion in 12 seconds [READ: Count=1285, Max=38719, Min=20, Avg=5221.81, 90=11319, 99=21519, 99.9=35167, 99.99=38719] [UPDATE: Count=591, Max=31343, Min=137, Avg=5534.32, 90=11655, 99=26767, 99.9=29679, 99.99=31343] 
2018-09-27 03:24:22:148 55180 sec: 9999787 operations; 189.3 current ops/sec; est completion in 2 second [READ: Count=1313, Max=30415, Min=22, Avg=5124.29, 90=11167, 99=23471, 99.9=30383, 99.99=30415] [UPDATE: Count=580, Max=29599, Min=183, Avg=5647.91, 90=12119, 99=23695, 99.9=29327, 99.99=29599] 
2018-09-27 03:24:23:409 55181 sec: 10000000 operations; 168.91 current ops/sec; [READ: Count=159, Max=36511, Min=120, Avg=5260.09, 90=10935, 99=23007, 99.9=36511, 99.99=36511] [CLEANUP: Count=1, Max=102975, Min=102912, Avg=102944, 90=102975, 99=102975, 99.9=102975, 99.99=102975] [UPDATE: Count=54, Max=22799, Min=220, Avg=6007.39, 90=14359, 99=21695, 99.9=22799, 99.99=22799] 
```

#### Result
```
[OVERALL], RunTime(ms), 55181276
[OVERALL], Throughput(ops/sec), 181.22089094134031
[TOTAL_GCS_PS_Scavenge], Count, 4968
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 15672
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.028400938028326852
[TOTAL_GCS_PS_MarkSweep], Count, 2
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 193
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 3.4975631951678684E-4
[TOTAL_GCs], Count, 4970
[TOTAL_GC_TIME], Time(ms), 15865
[TOTAL_GC_TIME_%], Time(%), 0.028750694347843643
[READ], Operations, 6998949
[READ], AverageLatency(us), 5478.176980000854
[READ], MinLatency(us), 13
[READ], MaxLatency(us), 7163903
[READ], 95thPercentileLatency(us), 13543
[READ], 99thPercentileLatency(us), 24415
[READ], Return=OK, 6998949
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 102944.0
[CLEANUP], MinLatency(us), 102912
[CLEANUP], MaxLatency(us), 102975
[CLEANUP], 95thPercentileLatency(us), 102975
[CLEANUP], 99thPercentileLatency(us), 102975
[UPDATE], Operations, 3001051
[UPDATE], AverageLatency(us), 5589.382581635567
[UPDATE], MinLatency(us), 111
[UPDATE], MaxLatency(us), 8024063
[UPDATE], 95thPercentileLatency(us), 13703
[UPDATE], 99thPercentileLatency(us), 24511
[UPDATE], Return=OK, 3001051
```

## BerkeleyDB

### Load
#### Progress
```
2018-09-27 12:30:20:679 0 sec: 0 operations; est completion in 0 second 
2018-09-27 12:30:30:643 10 sec: 0 operations; est completion in 106751991167300 days 15 hours 
2018-09-27 12:30:40:643 20 sec: 0 operations; est completion in 106751991167300 days 15 hours 
2018-09-27 12:30:50:643 30 sec: 0 operations; est completion in 106751991167300 days 15 hours 
2018-09-27 12:31:00:643 40 sec: 0 operations; est completion in 106751991167300 days 15 hours 
[init] bdb has 500000-entries
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
2018-09-27 12:31:10:643 50 sec: 4108 operations; 410.8 current ops/sec; est completion in 1 day 9 hours [INSERT: Count=4108, Max=118335, Min=228, Avg=1980.44, 90=818, 99=44287, 99.9=77759, 99.99=118335] 
2018-09-27 12:31:20:643 60 sec: 8933 operations; 482.5 current ops/sec; est completion in 18 hours 38 minutes [INSERT: Count=4828, Max=92991, Min=176, Avg=2068.09, 90=1071, 99=44959, 99.9=69951, 99.99=92991] 
2018-09-27 12:31:30:643 70 sec: 14133 operations; 520 current ops/sec; est completion in 13 hours 44 minutes [INSERT: Count=5197, Max=140415, Min=194, Avg=1916.33, 90=735, 99=43391, 99.9=94783, 99.99=115391] 
...
...
...
2018-09-27 13:00:21:647 1801 sec: 9872633 operations; 9219.35 current ops/sec; est completion in 24 seconds [INSERT: Count=101454, Max=1100799, Min=29, Avg=106.7, 90=91, 99=933, 99.9=6143, 99.99=68351] 
2018-09-27 13:00:30:643 1810 sec: 9979662 operations; 11898.72 current ops/sec; est completion in 4 second [INSERT: Count=107037, Max=76479, Min=32, Avg=82.41, 90=77, 99=763, 99.9=5483, 99.99=8215] 
[cleanup] bdb has 10000351-entries
2018-09-27 13:00:34:819 1814 sec: 10000000 operations; 4869.04 current ops/sec; [CLEANUP: Count=1, Max=2502655, Min=2500608, Avg=2501632, 90=2502655, 99=2502655, 99.9=2502655, 99.99=2502655] [INSERT: Count=20329, Max=73663, Min=35, Avg=80.78, 90=79, 99=736, 99.9=5663, 99.99=8471] 
```

#### Result
```
[OVERALL], RunTime(ms), 1814177
[OVERALL], Throughput(ops/sec), 5512.141318074257
[TOTAL_GCS_PS_Scavenge], Count, 504
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 46964
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 2.5887220486203937
[TOTAL_GCS_PS_MarkSweep], Count, 52
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 42745
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 2.356164806410841
[TOTAL_GCs], Count, 556
[TOTAL_GC_TIME], Time(ms), 89709
[TOTAL_GC_TIME_%], Time(%), 4.944886855031235
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 2501632.0
[CLEANUP], MinLatency(us), 2500608
[CLEANUP], MaxLatency(us), 2502655
[CLEANUP], 95thPercentileLatency(us), 2502655
[CLEANUP], 99thPercentileLatency(us), 2502655
[INSERT], Operations, 10000000
[INSERT], AverageLatency(us), 175.0293743
[INSERT], MinLatency(us), 23
[INSERT], MaxLatency(us), 2355199
[INSERT], 95thPercentileLatency(us), 317
[INSERT], 99thPercentileLatency(us), 963
[INSERT], Return=OK, 10000000
```

### Run
`sudo -E ./bin/ycsb run berkeleydb -s -P workloads/workload_light2 -p bdb.db_dir=bdb_wks`

#### Progress
```
[init] bdb has 10000000-entries
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
2018-09-27 13:04:09:101 140 sec: 342 operations; 34.2 current ops/sec; est completion in 47 days 9 hours [READ: Count=236, Max=27839, Min=393, Avg=11035.97, 90=16703, 99=20191, 99.9=27839, 99.99=27839] [UPDATE: Count=109, Max=22207, Min=1065, Avg=12303.88, 90=18127, 99=21071, 99.9=22207, 99.99=22207] 
2018-09-27 13:04:19:101 150 sec: 1251 operations; 90.9 current ops/sec; est completion in 13 days 21 hours [READ: Count=644, Max=36127, Min=200, Avg=11084.54, 90=17583, 99=23903, 99.9=26975, 99.99=36127] [UPDATE: Count=262, Max=24207, Min=445, Avg=10667.35, 90=16543, 99=20303, 99.9=24207, 99.99=24207] 
2018-09-27 13:04:29:101 160 sec: 2178 operations; 92.7 current ops/sec; est completion in 8 days 12 hours [READ: Count=652, Max=41791, Min=169, Avg=10730.25, 90=16751, 99=21183, 99.9=32223, 99.99=41791] [UPDATE: Count=275, Max=88127, Min=385, Avg=10846.83, 90=17871, 99=29935, 99.9=88127, 99.99=88127]
...
...
...
2018-09-28 07:25:29:101 66220 sec: 9996279 operations; 149.6 current ops/sec; est completion in 25 seconds [READ: Count=1062, Max=36415, Min=15, Avg=6688.94, 90=11759, 99=20607, 99.9=29247, 99.99=36415] [UPDATE: Count=434, Max=58079, Min=108, Avg=6655.91, 90=11783, 99=19167, 99.9=58
079, 99.99=58079] 
2018-09-28 07:25:39:101 66230 sec: 9997770 operations; 149.1 current ops/sec; est completion in 15 seconds [READ: Count=1056, Max=54783, Min=14, Avg=6561.1, 90=11599, 99=20095, 99.9=41663, 99.99=54783] [UPDATE: Count=435, Max=106431, Min=99, Avg=7051.3, 90=11991, 99=20527, 99.9=1064
31, 99.99=106431] 
2018-09-28 07:25:49:101 66240 sec: 9999296 operations; 152.6 current ops/sec; est completion in 5 second [READ: Count=1091, Max=34335, Min=13, Avg=6413.94, 90=11327, 99=19615, 99.9=23247, 99.99=34335] [UPDATE: Count=435, Max=45759, Min=105, Avg=6885.79, 90=11479, 99=20687, 99.9=4575
9, 99.99=45759] 
[cleanup] bdb has 10000000-entries
2018-09-28 07:25:58:376 66249 sec: 10000000 operations; 75.9 current ops/sec; [READ: Count=481, Max=31391, Min=14, Avg=6526.8, 90=11407, 99=17471, 99.9=31391, 99.99=31391] [CLEANUP: Count=1, Max=4595711, Min=4591616, Avg=4593664, 90=4595711, 99=4595711, 99.9=4595711, 99.99=4595711] 
[UPDATE: Count=223, Max=22815, Min=138, Avg=6930.06, 90=11935, 99=17743, 99.9=22815, 99.99=22815] 
```

#### Result
```
[OVERALL], RunTime(ms), 66249276
[OVERALL], Throughput(ops/sec), 150.9450457994439
[TOTAL_GCS_PS_Scavenge], Count, 5905
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 190447
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.28747031137366696
[TOTAL_GCS_PS_MarkSweep], Count, 202
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 234052
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.35328989859451443
[TOTAL_GCs], Count, 6107
[TOTAL_GC_TIME], Time(ms), 424499
[TOTAL_GC_TIME_%], Time(%), 0.6407602099681814
[READ], Operations, 7001932
[READ], AverageLatency(us), 6531.237696967066
[READ], MinLatency(us), 7
[READ], MaxLatency(us), 1705983
[READ], 95thPercentileLatency(us), 12311
[READ], 99thPercentileLatency(us), 19375
[READ], Return=OK, 7001932
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 4593664.0
[CLEANUP], MinLatency(us), 4591616
[CLEANUP], MaxLatency(us), 4595711
[CLEANUP], 95thPercentileLatency(us), 4595711
[CLEANUP], 99thPercentileLatency(us), 4595711
[UPDATE], Operations, 2998068
[UPDATE], AverageLatency(us), 6781.08937188883
[UPDATE], MinLatency(us), 48
[UPDATE], MaxLatency(us), 1644543
[UPDATE], 95thPercentileLatency(us), 12551
[UPDATE], 99thPercentileLatency(us), 19807
[UPDATE], Return=OK, 2998068
```

## CannyLS

### Load
`sudo -E ./bin/ycsb load cannyls -s -P workloads/workload_light2 -p cannyls.storage=cannyls_wks/light2.lusf`

### Progress
```
2018-09-28 14:51:05:485 10 sec: 62893 operations; 6289.3 current ops/sec; est completion in 26 minutes [INSERT: Count=62910, Max=14727, Min=99, Avg=148.74, 90=158, 99=351, 99.9=1049, 99.99=7691] 
2018-09-28 14:51:15:484 20 sec: 126980 operations; 6408.7 current ops/sec; est completion in 25 minutes [INSERT: Count=64078, Max=240639, Min=124, Avg=152.04, 90=158, 99=187, 99.9=527, 99.99=3029] 
2018-09-28 14:51:25:484 30 sec: 194466 operations; 6748.6 current ops/sec; est completion in 25 minutes [INSERT: Count=67485, Max=4343, Min=119, Avg=144.76, 90=153, 99=171, 99.9=520, 99.99=3103] 
...
...
...
2018-09-28 15:17:45:484 1610 sec: 9834528 operations; 6110.4 current ops/sec; est completion in 28 seconds [INSERT: Count=61104, Max=3369, Min=120, Avg=160.09, 90=181, 99=206, 99.9=571, 99.99=2725] 
2018-09-28 15:17:55:484 1620 sec: 9891801 operations; 5727.3 current ops/sec; est completion in 18 seconds [INSERT: Count=57272, Max=4611, Min=134, Avg=170.91, 90=185, 99=212, 99.9=603, 99.99=2833] 
2018-09-28 15:18:05:484 1630 sec: 9951097 operations; 5929.6 current ops/sec; est completion in 9 second [INSERT: Count=59297, Max=6111, Min=134, Avg=164.93, 90=182, 99=207, 99.9=591, 99.99=2991] 
```

### Result
```
2018-09-28 15:18:14:109 1638 sec: 10000000 operations; 5669.26 current ops/sec; [CLEANUP: Count=1, Max=459519, Min=459264, Avg=459392, 90=459519, 99=459519, 99.9=459519, 99.99=459519] [INSERT: Count=48901, Max=6039, Min=131, Avg=162.94, 90=178, 99=203, 99.9=586, 99.99=2919] 
[OVERALL], RunTime(ms), 1638626
[OVERALL], Throughput(ops/sec), 6102.673825509909
[TOTAL_GCS_PS_Scavenge], Count, 6157
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 13185
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.8046375438934815
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 6157
[TOTAL_GC_TIME], Time(ms), 13185
[TOTAL_GC_TIME_%], Time(%), 0.8046375438934815
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 459392.0
[CLEANUP], MinLatency(us), 459264
[CLEANUP], MaxLatency(us), 459519
[CLEANUP], 95thPercentileLatency(us), 459519
[CLEANUP], 99thPercentileLatency(us), 459519
[INSERT], Operations, 10000000
[INSERT], AverageLatency(us), 160.146574
[INSERT], MinLatency(us), 99
[INSERT], MaxLatency(us), 240639
[INSERT], 95thPercentileLatency(us), 183
[INSERT], 99thPercentileLatency(us), 203
[INSERT], Return=OK, 10000000
```

### Run
`sudo -E ./bin/ycsb run cannyls -s -P workloads/workload_light2 -p cannyls.storage=cannyls_wks/light2.lusf`

#### Progress
```
...
...
...
2018-09-29 16:42:00:462 91300 sec: 9996855 operations; 110.8 current ops/sec; est completion in 29 seconds [READ: Count=774, Max=34591, Min=112, Avg=9103.92, 90=15471, 99=25391, 99.9=33759, 99.99=34591] [UPDATE: Count=334, Max=26463, Min=269, Avg=8823.76, 90=15479, 99=25215, 99.9=26463, 99.99=26463] 
2018-09-29 16:42:10:462 91310 sec: 9997931 operations; 107.61 current ops/sec; est completion in 19 seconds [READ: Count=719, Max=28015, Min=95, Avg=9295.93, 90=15839, 99=26127, 99.9=27103, 99.99=28015] [UPDATE: Count=357, Max=33343, Min=231, Avg=9238.99, 90=15447, 99=26447, 99.9=33343, 99.99=33343] 
2018-09-29 16:42:20:462 91320 sec: 9999007 operations; 107.6 current ops/sec; est completion in 10 seconds [READ: Count=738, Max=53983, Min=108, Avg=9132.92, 90=15727, 99=24927, 99.9=30079, 99.99=53983] [UPDATE: Count=338, Max=53983, Min=272, Avg=9668.77, 90=16591, 99=27695, 99.9=53983, 99.99=53983] 
start finalizing
finish finalizing
2018-09-29 16:42:29:799 91329 sec: 10000000 operations; 106.34 current ops/sec; [READ: Count=695, Max=35359, Min=105, Avg=9109.21, 90=15735, 99=26223, 99.9=35007, 99.99=35359] [CLEANUP: Count=1, Max=394239, Min=393984, Avg=394112, 90=394239, 99=394239, 99.9=394239, 99.99=394239] [UPDATE: Count=298, Max=27935, Min=245, Avg=8758.75, 90=14111, 99=26767, 99.9=27935, 99.99=27935] 
```

#### Result
```
[OVERALL], RunTime(ms), 91329338
[OVERALL], Throughput(ops/sec), 109.49384085100891
[TOTAL_GCS_PS_Scavenge], Count, 5025
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 22085
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.024181714751945315
[TOTAL_GCS_PS_MarkSweep], Count, 0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 5025
[TOTAL_GC_TIME], Time(ms), 22085
[TOTAL_GC_TIME_%], Time(%), 0.024181714751945315
[READ], Operations, 6999874
[READ], AverageLatency(us), 9063.671883379615
[READ], MinLatency(us), 74
[READ], MaxLatency(us), 150015
[READ], 95thPercentileLatency(us), 18383
[READ], 99thPercentileLatency(us), 26095
[READ], Return=OK, 6999874
[CLEANUP], Operations, 1
[CLEANUP], AverageLatency(us), 394112.0
[CLEANUP], MinLatency(us), 393984
[CLEANUP], MaxLatency(us), 394239
[CLEANUP], 95thPercentileLatency(us), 394239
[CLEANUP], 99thPercentileLatency(us), 394239
[UPDATE], Operations, 3000126
[UPDATE], AverageLatency(us), 9274.33792414052
[UPDATE], MinLatency(us), 201
[UPDATE], MaxLatency(us), 210815
[UPDATE], 95thPercentileLatency(us), 18591
[UPDATE], 99thPercentileLatency(us), 26303
[UPDATE], Return=OK, 3000126
```