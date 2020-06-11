union(otherDataset)
作用：对源RDD和参数RDD求并集后返回一个新的RDD

subtract(otherDataset)
作用：对源RDD和参数RDD求差集后返回一个新的RDD。

intersection(otherDataset)
作用：对源RDD和参数RDD求交集后返回一个新的RDD

cartesian(otherDataset)
作用：求源RDD和参数RDD的笛卡尔积(尽量避免使用)

zip(otherDataset)
作用：将两个RDD组合成Key/Value形式的RDD，这里默认两个RDD的partition数量以及元素数量都相同，否则会抛出异常
如果分区相等，元素个数不等，报错如下：
Caused by: org.apache.spark.SparkException: Can only zip RDDs with same number of elements in each partition（每个分区元素个数必须一致）

如果元素个数相等，分区数不等，报错如下：
Exception in thread "main" java.lang.IllegalArgumentException: Can't zip RDDs with unequal numbers of partitions: List(3, 2)（分区个数不一致）

如果元素个数不等，分区数也不等，报错如下：
Exception in thread "main" java.lang.IllegalArgumentException: Can't zip RDDs with unequal numbers of partitions: List(3, 2)（分区个数不一致）
先检测分区个数是否相等，再检测元素个数是否相等。