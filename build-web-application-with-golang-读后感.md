# 深入浅出Node.js　阅读笔记

> 本书的豆瓣地址　[深入浅出Node.js](http://book.douban.com/subject/25768396/)

## 第一章 Node简介
### 异步IO
```javascript
$.post('/url',{title:'xxx'},function (data){
  console.log('收到响应');
});
console.log('发送Ajax结束');
```

"收到响应"是在"发送Ajax结束"之后输出的。　异步调用中对于结果值得捕获是符合**don't call me,I will call you**的原则的，这也是注重结果，不关心过程的一种表现。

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


## 第二章 Node的模块实现

### CommonJS

**CommonJS规范为Javascript制定了一个美好的愿景——希望Javascript能在任何地方运行**

* 模块引用
```javascript
var math = require('math');
```

* 模块定义
```javascript
exports.add = function () {
  var sum = 0,
    i = 0,
    args = arguments,
    l = args.length;
  while (i < l) {
    sum += args[i++];
  }
  return sum;
};
```
* 模块标识
符合 小驼峰命名的字符串，或者以. 、 ..开头的相对路径或者绝对路径。它可以没有文件标识.js

### Node的模块实现

Node引入模块，经历下面3个步骤：

1. 路径分析
2. 文件定位
3. 编译执行

模块分两类：

* 核心模块 ：Node提供的模块 Node编译过程中已经编译成二进制文件，Node进程启动，部分核心模块直接加载进内存。路径分析中优先判断，加载速度快。
* 文件模块 ：运行时动态加载，需要完整的 路径分析、文件定位、编译执行，速度比核心模块慢

如果试图加载一个与核心模块标识相同的自定义模块是不会成功的，必须选择一个不同的标识符才行

reqire()在分析标识的过程中，文件扩展名 会按 .js、.json、.node 的次序补足，依次尝试

### 目录分析和包

在分析标识符的过程中，require()通过分析文件扩展名之后，可能没有查找到对应文件，但却得到一个目录，这在引入自定义模块和逐个模块路径进行查找时经常会出现，此时Node会将目录当做一个包来处理。
在这个过程中，Node对CommonJS包规范进行了一定程度的支持。首先，Node在当前目录下查找package.json（CommonJS包规范定义的包描述文件），通过JSON.parse()解析出包描述对象，从中取出main属性指定的文件名进行定位。如果文件名缺少扩展名，将会进入扩展名分析的步骤。
而如果main属性指定的文件名错误，或者压根没有package.json文件，Node会将index当作默认文件名，然后依次查找index.js、index.node、index.json。


### 模块定义

```javascript
function Module(id, parent) {
  this.id = id;
  this.exports = {};
  this.parent = parent;
  if (parent && parent.children) {
    parent.children.push(this);
  }

  this.filename = null;
  this.loaded = false;
  this.children = [];
  }
```
*  .js文件。通过fs模块同步读取文件后编译执行。
*  .node文件。这是用C/C++编写的扩展文件，通过dlopen()方法加载最后编译生成的文件。
*  .json文件。通过fs模块同步读取文件后，用JSON.parse()解析返回结果。
*  其余扩展名文件。它们都被当做.js文件载入。

每一个编译成功的模块都会将其文件路径作为索引缓存在Module._cache对象上，以提高二次引入的性能。


### module.exports

exports对象是通过形参的方式传入的，直接赋值形参会改变形参的引用，但并不能改变作用域外的值。
```javascript
var change = function (a) 
  {  
    a = 100;  
  console.log(a); // => 100
  };　

  var a = 10;
  change(a);
  console.log(a); // => 10 
```
如果要达到require引入一个类的效果，请赋值给module.exports对象。这个迂回的方案不改变形参的引用。

### C/C++扩展模块

.node 文件其实质在 Windows平台为.dll,在\*nix平台为.so,所以由windows平台下面编译的.node文件是无法直接在\*nix平台下运行的，需要重新在新的平台下编译成正确的.node文件


### npm从本地安装

通过将包下载到本地，本地安装只需NPM 指明package.json文件所在的位置即可：可以是存档文件、url或者目录位置
```cmd
npm install <tarball file>
npm install <tarball url>
npm install <folder>
```


### AMD & CMD

* [AMD](https://github.com/amdjs/amdjs-api/wiki/AMD)
```javascript
define(['dep1', 'dep2'], function (dep1, dep2) {
return function () {};
});
```

* CMD
玉伯提出
```javascript
define(function(require, exports, module) {
// The module code goes here
});
```

## 第三章 异步I/O

### 资源分配

假设业务场景中有一组不相关的任务需要完成，主流方法：

* 单线程串行依次执行
* 多线程并行完成

如果创建多线程的开销小于并行执行，多线程是首选的。多线程在多核CPU上能有效提高CPU利用率，这个优势毋庸置疑。

Node的解决方案：
* 利用单线程，远离状态死锁、状态同步等问题
* 利用异步I/O 远离阻塞，以更好地利用CPU
* 利用child_process 高效利用CPU 及 I/O

### 阻塞与非阻塞

[阻塞非阻塞，同步异步 讲解](http://blog.chinaunix.net/uid-26000296-id-3754118.html)

阻塞I/O 阻塞调用-> 等待数据 -> 返回数据
非阻塞I/O 非阻塞调用 -> 立即返回 继续处理请求数据

非阻塞I/O存在一定问题，由于完整的I/O并没有完成，立即返回的并不是业务需求的数据，而仅仅是当前调用的状态。为了获取数据，还必须重复调用I/O来确认是否完成，这种方式叫做 **轮询**

轮询会让CPU不断判断处理状态，造成CPU资源浪费。

理想非阻塞I/O 非阻塞调用-> 立即返回 -> 其他操作 -> 返回数据（事件，信号） ->执行回调

(非异步)回调函数：
```javascript
var forEach = function (list, callback) {
  for (var i = 0; i < list.length; i++) {
    callback(list[i], i, list);
  }
};
```

异步I/O关键词： 单线程、事件循环、观察者、I/O线程池

Javascript是单线程的，Node是多线程的（线程池）

### 非I/O的异步API

* setTimeout()
* setInterval()
* setImmeidate()
* process.nextTick()

### 高性能服务器

* 同步式 
* 每进程/每请求 不具备扩展性，资源不够
* 每线程/每请求 Apache，每个线程占用一定资源，大并发到来时可能内存用光，服务器缓慢
* Node类似的事件驱动的方式处理请求 Nginx(纯C编写) - 无需为每个请求创建额外线程，省掉了创建和销毁线程的开销，同时操作系统在调度任务时线程少，上下文切换代价低。


## 第四章 异步编程

> 异步I/O 在应用层不流行的原因：异步编程在流程控制中，业务表达并不太适合自然语言的线性思维习惯。

### 函数式编程

#### 高阶函数 

> 可以将函数作为参数，或是将函数作为返回值的函数

```javascript
function foo(x) {
  return function () {
    return x;
  };
}
```
> 高阶函数比普通函数灵活的多
> 除了通常意义的函数调用返回，还形成了 后续传递（Continuation Passing Style）风格的结果接受方式，而非单一返回值方式。后续传递风格的程序**将函数业务重点从返回值移到了回调函数中**
```javascript
function foo(x, bar) {
  return bar(x);
}
```

例如 数组的sort 就是高阶函数：
```javascript

var points = [40, 100, 1, 5, 25, 10];
points.sort(function(a, b) {
  return a - b;
});

// [ 1, 5, 10, 25, 40, 100 ]
```


> 在自定义事件实例中，通过相同的事件注册不同的回调函数，可以灵活的处理业务逻辑

```javascript
var emitter = new events.EventEmitter();
emitter.on('event_foo', function () {
  // TODO
});
```


#### 偏函数

> 偏函数用法是指　创建一个函数，该函数的一部分参数或者变量已经预置

```javascript
var isType = function (type) {
  return function (obj) {
    return toString.call(obj) == '[object ' + type + ']';
  };
};

var isString = isType('String');
var isFunction = isType('Function');
```

这样就避免去创建一些相似的函数，避免出现过多冗余代码。我们通过 isType()函数设定type的值 返回新的函数

Underscore after() :

```javascript

_.after = function(times, func) {
  if (times <= 0) return func();
  return function() {
    if (--times < 1) { return func.apply(this, arguments); }
  };
};
```


### 异步编程的优点与难点

> Node利用Javascript及其内部的异步库，将异步提升到解决I/O调用缓慢的业务层面，这是一种创新

其它解决I/O 问题的办法：

* 多线程 （线程锁、同步等问题）
* C\C++ 调用系统底层接口，自己手工完成异步I/O (调试和开发门槛高，花费精力大)

#### 优势

> 灵魂： 最大特性 基于事件驱动的非阻塞I/O 模型
> Node 在分布式 和 云厂商中受到青睐

#### 难点(待扩展)

1. 异常处理
2. 函数嵌套过深
3. 阻塞代码
4. 多线程编程
5. 异步转同步

#### 异步编程的解决方案(待扩展)

* 事件发布/订阅模式
* Promise/Deffered模式
* 流程控制库



## 第五章 内存控制

* 与java一样，由垃圾回收机制自动管理内存
* V8内存限制（64位 1.4 GB 32位 0.7GB） 单个Node进程最多使用上面的值 即使你的内存为32G
* V8垃圾回收策略主要基于分代式垃圾回收机制 - 新生代 老生代

查看垃圾回收日志
 ```cmd
 node --trace_gc -e "var a = [];for (var i = 0; i < 1000000; i++) a.push(new Array(100));" > gc.log

 [2489] 19 ms: Scavenge 1.9 (34.0) -> 1.8 (35.0) MB, 1 ms [Runtime::PerformGC].
...
[2489] 36 ms: Mark-sweep 9.1 (40.0) -> 9.0 (44.0) MB, 10 ms [Runtime::PerformGC] [promotion limit
reached].
...
[2489] Limited new space size due to high promotion rate: 1 MB
...
[2489] Increasing marking speed to 3 due to high promotion rate
...
[2489] 107 ms: Mark-sweep 38.4 (73.0) -> 38.0 (74.0) MB, 3 ms (+ 23 ms in 63 steps since start
of marking, biggest step 0.284180 ms) [Runtime::PerformGC] [promotion limit reached].
...
[2489] 188 ms: Mark-sweep 63.8 (100.0) -> 63.4 (100.0) MB, 45 ms [Runtime::PerformGC] [GC in old
space requested].
...
[2489] 395 ms: Scavenge 182.9 (220.3) -> 182.9 (221.3) MB, 1 ms (+ 2 ms in 7 steps since last GC)
[Runtime::PerformGC] [incremental marking delaying mark-sweep].
 ```

* 闭包 

闭包是javascript的高级特性，利用它可以产生很多巧妙的效果。它的问题在于一旦有变量引用这个中间函数，这个中间函数将不会被释放，同时它的作用域也不会被释放，作用域中产生的内存不会被释放，除非不再有引用，才会逐步释放。

* 无法立即回收的有 全局变量 和 闭包


### 内存指标

查看内存

> process.memoryUsage()、os中的totalmem()、freemem()

```javascript
var showMem = function () {
  var mem = process.memoryUsage();
  var format = function (bytes) {
    return (bytes / 1024 / 1024).toFixed(2) + ' MB';
  };
  console.log('Process: heapTotal ' + format(mem.heapTotal) +
  ' heapUsed ' + format(mem.heapUsed) + ' rss ' + format(mem.rss));
  console.log('-----------------------------------------------------------');
};

var useMem = function () {
  var size = 20 * 1024 * 1024;
  var arr = new Array(size);
  for (var i = 0; i < size; i++) {
    arr[i] = 0;
  }
  return arr;
};

var total = [];
for (var j = 0; j < 15; j++) {
  showMem();
  total.push(useMem());
}

showMem();
```
如果将上述代码的Array 改成 buffer,就不会溢出。原因是 Buffer对象不同于其它对象，不经过V8的内存分配机制，也不会有堆内存大小限制


### 内存泄漏

* 缓存 

解决办法： 采用进程外缓存，进程自身不存储状态 
  * [Redis](https://github.com/mranney/node_redis) 
  * [Memcached](https://github.com/3rd-Eden/node-memcached)

* 队列消费不及时 
  * 超时模式：超时报警，响应超时错误
  * 拒绝模式：当队列拥塞，新来的调用直接响应拥塞错误

* 作用域未释放
  * 内存排查 node-heapdump，node-memwatch


### 大内存使用

Stream pipe

```javascript
var reader = fs.createReadStream('in.txt');
var writer = fs.createWriteStream('out.txt');
reader.pipe(writer);
```


## 第六章 理解Buffer

> Buffer是一个像Array的对象，但它主要操作字节，属于**堆外内存**
> Buffer字符串转换： ASCII, UTF-8, UTF-16/UCS32, Base64, Binary, Hex
```javascript
new Buffer(str, [encoding]);
buf.write(string, [offset], [length], [encoding])

buf.toString([encoding], [start], [end])
```

> iconv, iconv-lite 转换 GBK,GB2312,BIG-5
```javascript
var iconv = require('iconv-lite');
var str = iconv.decode(buf, 'win1251');
var buf = iconv.encode("Sample input string", 'win1251');
```

正确的拼接buffer
```javascript
var chunks = [];
var size = 0;
res.on('data', function (chunk) {
  chunks.push(chunk);
  size += chunk.length;
});
res.on('end', function () {
  var buf = Buffer.concat(chunks, size);
  var str = iconv.decode(buf, 'utf8');
  console.log(str);
});
```

## 网络编程

### TCP

服务端

```javascript
var net = require('net');
var server = net.createServer();

server.on('connection',function (socket){
  socket.on('data', function (data){
    socket.write(data);
    socket.write("hello");
  });

  socket.on('end', function () {
    console.log("断开链接");
  });

  socket.write("欢迎光临");
});

server.listen(8124, function () {
  console.log('server bound');
});
```

客户端

```javascript
var net = require('net');

var client = net.connect({port: 8124}, function () { //'connect' listener
  console.log('client connected');
  client.write('world!\r\n');
});

client.on('data', function (data) {
  console.log(data.toString());
  client.end();
});

client.on('end', function () {
 console.log('client disconnected');
});
```

### UDP

服务端

```javascript
var dgram = require("dgram");

var server = dgram.createSocket("udp4");

server.on("message", function (msg, rinfo) {
  console.log("server got: " + msg + " from " +
    rinfo.address + ":" + rinfo.port);
});

server.on("listening", function () {
  var address = server.address();
  console.log("server listening " +
    address.address + ":" + address.port);
});
```

客户端

```javascript
var dgram = require('dgram');

var message = new Buffer("hello node");

var client = dgram.createSocket("udp4");
client.send(message, 0, message.length, 41234, "localhost", function(err, bytes) {
  client.close();
});

```

### HTTP

服务端

```javascript
var http = require('http');

http.createServer(function (req, res) {
  res.writeHead(200, {'Content-Type': 'text/plain'});
  res.end('Hello World\n');
}).listen(1337, '127.0.0.1');

console.log('Server running at http://127.0.0.1:1337/');
```

### WebSocket


## 第八章 构建Web应用

## 第九章 玩转进程

## 第十章 测试

## 第十一章 产品化