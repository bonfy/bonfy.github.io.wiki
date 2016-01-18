# 深入浅出Node.js　阅读笔记

## Node简介
### 异步IO
```javascript
$.post('/url',{title:'xxx'},function (data){
  console.log('收到响应');
});
console.log('发送Ajax结束');
```

"收到响应"是在"发送Ajax结束"之后输出的。　异步调用中对于结果值得捕获是符合"don't call me,I will call you"的原则的，这也是注重结果，不关心过程的一种表现。

```javascript
fs.readFile('/path1', function (err, file) {
console.log('读取文件1完成');
});
fs.readFile('/path2', function (err, file) {
console.log('读取文件2完成');
});
```
对于同步I/O而言，它们的耗时是两个任务耗时之和，对于异步I/O,两个文件读取任务的耗时取决于最慢文件读取耗时，异步带来的优势显而易见。

### 事件与回调函数

Javascript中，我们将函数作为第一等公民来对待，可以将函数作为对象传递给方法作为实参进行调用。

纵观下来，回调函数也是最好的接受异步调用返回数据的方式。

### 单线程

Node保持了Javascript在浏览器中单线程的特点。而且在Node中，Javascript与其余线程是无法共享任何状态的。单线程最大的好处是不用像多线程编程那样处处在意状态的同步问题，这里没有死锁的存在，也没有线程上下文交换所带来的性能上的开销。

当然单线程也有其自身的弱点：

* 无法利用多核CPU
* 错误会引起整个应用退出，应用的健壮性值得考验
* 大量计算占用CPU导致无法继续调用异步I/O

Node采用了与Web Workers相同的思路来解决单线程中大计算量的问题: child_process

子进程的出现，意味着Node可以从容地应对单线程在健壮性和无法利用多核CPU方面的问题。

### Node的应用场景

* I/O 密集型 毫无问题
* CPU 密集型 V8的效率很高  更苛刻的话： 结合C/C++ 再进一步 child_process
* 与遗留系统和平共处
* 分布式应用 阿里巴巴开发中间件 NodeFox 实现对多台Mysql数据库查询如同一台Mysql一样