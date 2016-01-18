# 深入浅出Node.js　阅读笔记

## Node简介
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
```Javascript
var math = require('math');
```

* 模块定义
```Javascript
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

```Javascript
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
```Javascript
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
```Javascript
define(['dep1', 'dep2'], function (dep1, dep2) {
return function () {};
});
```

* CMD
玉伯提出
```Javascript
define(function(require, exports, module) {
// The module code goes here
});
```

## 第三章 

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