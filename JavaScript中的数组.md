## 概念

&emsp;&emsp;首先，来看下《数据结构与算法JavaScript描述》一书中是如何描述数组的：

> &emsp;&emsp;JavaScript中的数组是一种特殊的对象，用来表示偏移量的索引是该对象的属性，索引可能是整数。然而，这些数字索引在内部被转换为字符串类型，这是因为JavaScript对象中的属性名必须是字符串。数组在JavaScript中只是一种特殊的对象，所以效率上不如其他语言中的数组高。

&emsp;&emsp;我们再来看一下v8中对于数组是这样注释的：

> The JSArray describes JavaScript Arrays
>
> Such an array can be in one of two modes:
>
> - fast, backing storage is a FixedArray and length <= elements.length();
>   Please note: push and pop can be used to grow and shrink the array.
> - slow, backing storage is a HashTable with numbers as keys.

&emsp;&emsp;大概意思是：

> JavaScript中的数组在v8中具体是由JSArray来实现的，一个数组的有如下两种模式（二选一）：
>
> - 高效模式，底层存储是一个固定数组FixedArray（此时数组容器大小小于数组元素的实际占有大小），需要注意的是push和pop方法可以伸缩数组的大小
> - 低效模式，底层存储是一个基于数字键的HashTable

未完待续！