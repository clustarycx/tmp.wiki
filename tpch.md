500G

Q01     720.05749512
Q02     234.21022034
Q03     1129.18811035
Q04     983.35101318
Q05     1392.76867676
Q06     672.67736816
Q07     1275.47741699
Q08     1574.81640625
Q09     2081.98095703
Q10     1378.57592773
Q11     282.76525879
Q12     1217.35449219
Q13     372.17553711
Q14     881.20245361
Q15     758.45465088
Q16     223.11961365
Q17     6056.63281250
Q18     2234.43383789
Q19     774.71813965
Q20     990.96258545
Q21     7855.86572266
Q22     244.44021606

Q15 failed


Caused by: java.util.concurrent.TimeoutException: Futures timed out after [300 seconds]


spark.sql.broadcastTimeout=900


2018-06-29 05:46:17 INFO  Executor:54 - Finished task 2369.0 in stage 0.0 (TID 2369). 2238 bytes result sent to driver
2018-06-29 05:46:17 INFO  TaskSetManager:54 - Finished task 2369.0 in stage 0.0 (TID 2369) in 1116 ms on localhost (executor driver) (2371/2372)
2018-06-29 05:46:17 INFO  Executor:54 - Finished task 2371.0 in stage 0.0 (TID 2371). 2238 bytes result sent to driver
2018-06-29 05:46:17 INFO  TaskSetManager:54 - Finished task 2371.0 in stage 0.0 (TID 2371) in 746 ms on localhost (executor driver) (2372/2372)
2018-06-29 05:46:17 INFO  TaskSchedulerImpl:54 - Removed TaskSet 0.0, whose tasks have all completed, from pool 
2018-06-29 05:46:17 INFO  DAGScheduler:54 - ShuffleMapStage 0 (run at ThreadPoolExecutor.java:1149) finished in 671.106 s
2018-06-29 05:46:17 INFO  DAGScheduler:54 - looking for newly runnable stages
2018-06-29 05:46:17 INFO  DAGScheduler:54 - running: Set()
2018-06-29 05:46:17 INFO  DAGScheduler:54 - waiting: Set(ShuffleMapStage 1, ResultStage 2)
2018-06-29 05:46:17 INFO  DAGScheduler:54 - failed: Set()
2018-06-29 05:46:17 INFO  DAGScheduler:54 - Submitting ShuffleMapStage 1 (MapPartitionsRDD[37] at run at ThreadPoolExecutor.java:1149), which has no missing parents
2018-06-29 05:46:17 INFO  MemoryStore:54 - Block broadcast_9 stored as values in memory (estimated size 31.6 KB, free 364.2 MB)
2018-06-29 05:46:17 INFO  MemoryStore:54 - Block broadcast_9_piece0 stored as bytes in memory (estimated size 14.1 KB, free 364.2 MB)
2018-06-29 05:46:17 INFO  BlockManagerInfo:54 - Added broadcast_9_piece0 in memory on llvm.c.starcloud-200604.internal:34113 (size: 14.1 KB, free: 366.1 MB)
2018-06-29 05:46:17 INFO  SparkContext:54 - Created broadcast 9 from broadcast at DAGScheduler.scala:1039
2018-06-29 05:46:17 INFO  DAGScheduler:54 - Submitting 200 missing tasks from ShuffleMapStage 1 (MapPartitionsRDD[37] at run at ThreadPoolExecutor.java:1149) (first 15 tasks are for partitions Vector(0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14))
2018-06-29 05:46:17 INFO  TaskSchedulerImpl:54 - Adding task set 1.0 with 200 tasks
2018-06-29 05:46:17 INFO  TaskSetManager:54 - Starting task 0.0 in stage 1.0 (TID 2372, localhost, executor driver, partition 0, PROCESS_LOCAL, 7743 bytes)
2018-06-29 05:46:17 INFO  TaskSetManager:54 - Starting task 1.0 in stage 1.0 (TID 2373, localhost, executor driver, partition 1, PROCESS_LOCAL, 7743 bytes)
2018-06-29 05:46:17 INFO  TaskSetManager:54 - Starting task 2.0 in stage 1.0 (TID 2374, localhost, executor driver, partition 2, PROCESS_LOCAL, 7743 bytes)
2018-06-29 05:46:17 INFO  TaskSetManager:54 - Starting task 3.0 in stage 1.0 (TID 2375, localhost, executor driver, partition 3, PROCESS_LOCAL, 7743 bytes)
2018-06-29 05:46:17 INFO  Executor:54 - Running task 0.0 in stage 1.0 (TID 2372)
2018-06-29 05:46:17 INFO  Executor:54 - Running task 2.0 in stage 1.0 (TID 2374)
2018-06-29 05:46:17 INFO  Executor:54 - Running task 1.0 in stage 1.0 (TID 2373)
2018-06-29 05:46:17 INFO  Executor:54 - Running task 3.0 in stage 1.0 (TID 2375)
2018-06-29 05:46:17 INFO  ShuffleBlockFetcherIterator:54 - Getting 2372 non-empty blocks out of 2372 blocks


