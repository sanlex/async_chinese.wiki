### every
    every(coll, iteratee, callback)

如果每个coll参数都满足异步测试,返回`true`.如果任何一个迭代调用为false,这主callback将会马上被调用

别名: all(所有)

参数:

Name | Type | Description
--|--|--
coll| Array/Iterable/Object | 要迭代的集合
iteration | AsyncFunction | 对每个参数使用(item,callback)的形势调用,迭代器必须使用`boolean`完成
callbac | function<optional> | 	所有iteratee功能完成后调用的回调函数 。结果将是true或false 取决于异步测试的值。用（err，result）调用。

案例:
```javascript
async.every(['file1','file2','file3'], function(filePath, callback) {
    fs.access(filePath, function(err) {
        callback(null, !err)
    });
}, function(err, result) {
    // 当每个文件都存在时 result的值为true
});
```

### everyLimit
    everyLimit(coll, limit, iteratee, callback)

和 every 一样，通过limit限制并行的最大数

### everySeries
    everySeries （coll，iteratee，callback）

和 every 一样，所有的元素按顺序执行

[上一篇 集合(二) each](https://github.com/sanlex/async_chinese/wiki/%E9%9B%86%E5%90%88(%E4%BA%8C)-each)<br/>
[下一篇 集合(四) filter](https://github.com/sanlex/async_chinese/wiki/%E9%9B%86%E5%90%88(%E5%9B%9B)-filter)