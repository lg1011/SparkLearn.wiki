map(func)算子
作用：返回一个新的RDD，该RDD由每一个输入元素经过func函数转换后组成。

mapPartitions(func)算子
作用：类似于map，但独立地在RDD的每一个分片上运行，因此在类型为T的RDD上运行时，func的函数类型必须是Iterator[T] => Iterator[U]。假设有N个元素，有M个分区，那么map的函数将被调用N次，而mapPartitions被调用M次，一个函数一次处理所有分区的数据。

mapPartitionsWithIndex(func)算子
作用：类似于mapPartitions，但func带有一个整数参数表示分片的索引值，因此在类型为T的RDD上运行时，func的函数类型必须是(Int, Iterator[T]) => Iterator[U]，可以用于查看某个分区包含哪些数据。

flatMap(func)算子
作用：类似于map，但是每一个输入元素可以被映射成0或多个输出元素（所以func应该返回一个序列，而不是单一元素）

map(func)和mapPartitions(func)的区别
map：每次处理一条数据
mapPartitions：每次处理一个分区的数据，这个分区的数据处理完后，原RDD中分区的数据才能释放，可能导致OOM
当内存空间较大的时候建议使用mapPartitions，以提高处理效率

glom()算子
作用：将每一个分区形成一个数组，形成新的RDD类型是RDD[Array[T]]，可以用于查看每个分区有哪些数据。

groupBy(func)算子
作用：分组，按照传入函数的返回值进行分组。将相同的key对于的值放入一个迭代器。会进行shuffle操作

filter(func)算子
作用：过滤，返回一个新的RDD，该RDD由经过func函数计算后返回值为true的输入元素组成。

sample(withReplacement, fraction, seed)算子
作用：以指定的随机种子随机抽样出数量为fraction的数据，withReplacement表示是抽出的数据是否返回，true为有放回的抽样，false为无放回的抽样，seed用于指定随机数生成器种子。

distince([numPartitions])算子
作用：对源RDD进行去重后返回一个新的RDD，默认情况下，只有8个并行任务来操作，但是可以传入一个可选的numPartitions参数来改变它。会进行shuffle操作。

coalesce(numPartitions)算子
作用：缩减分区数，用于大数据集过滤后，提高小数据集的执行效率，可能造成数据倾斜。

repartition(numPartitions)算子
作用：根据分区数，重新通过网络随机洗牌所有数据，会进行shuffle操作

coalesce和repartitions的区别
coalesce重新分区，可以选择是否进行shuffle过程。由参数shuffle: Boolean = false/true决定
repartition实际上是调用的coalesce，默认是进行shuffle的。源码如下：
def repartition(numPartitions: Int)(implicit ord: Ordering[T] = null): RDD[T] = withScope {
  coalesce(numPartitions, shuffle = true)
}

sortBy(func, [ascending], [numTasks])
作用：使用func先对数据进行处理，按照处理后的数据比较结果排序，默认为正序。会进行shuffle操作