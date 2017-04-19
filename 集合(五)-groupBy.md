### groupBy
    groupBy (coll, iteratee, callback)

返回一个对象，对象中的每一个值对应于coll中的键组成的一个数组。返回对象中的键就是，iteratee中回调的值。

注意：因为 iteratee 都是并行执行的，所以不能保证iteratee会按顺序执行。但是对象中每个键的值，会按照coll中的顺序排列出来。对于对象，值将大致按照原始对象的键的顺序（但是JavaScript可能会有所不同）。

参数：

Name | Type | Description
--|--|--
coll| Array/Iterable/Object | 要迭代的集合
iteration | AsyncFunction | 
callbac | function<optional> | 	
