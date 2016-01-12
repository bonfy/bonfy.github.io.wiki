# Javascript

||||
| ------------- |:-------------:| -----:|
| javascript概述      | nodejs | ES6|
| XX     | XX|   XX|

## ES6

* [开始使用ES6](http://guoyu.me/article/1175527463678266129) - 介绍如何利用npm写ES6 代码
* [javascript概述](http://javascript.ruanyifeng.com/) - Ruanyifeng的javascript教程，值得初学者一看
* [async](http://www.ruanyifeng.com/blog/2015/05/async.html) - 关于异步的说明

## Web Framework

* [N-club开发说明](http://nswbmw.github.io/N-club/index.html) - 学习Koa的实战教程

## 数据库连接

* [Mongoose基础](https://cnodejs.org/topic/504b4924e2b84515770103dd) - Mongoose学习参考文档

### 节选-Node.js篇

Node是单线程运行环境，一旦抛出的异常没有被捕获，就会引起整个进程的崩溃。所以，Node的异常处理对于保证系统的稳定运行非常重要。

## Nodejs 连接 SQL SERVER

最好不要使用 SQLSERVER 作为node的数据存储，参见[Node.js 数据存储方式的选择](https://cnodejs.org/topic/548d7a1157fd3ae46b23349f)
> 这里要提一下：不要使用微软的 SQL Server，如果你是在 Linux 上使用 Node.js 开发的话。假如是使用 SQL Server 的认证方式还好说，但是一旦 SQL Server 要求使用 Windows Authentication/domain/NTLM 之类的认证就很麻烦。因为在 Linux 上两个对 SQL Server 支持最好的 Node.js 驱动模块 tedious 和 node-tds 都不支持这类认证，只有使用 odbc 这个模块来调用 FreeTDS，但是这个模块又没多少人用，更新也慢，很多操作都要自己写，所以不适合快速开发。我被迫这样搞过一次，当时不知道是坑，耽误不少时间。

我是逼不得已，踩一下这个坑，尝试在WIN7 上连接 SQLSERVER 2005

### 方法一　微软自带的　msnodesql　
* 先下载[Microsoft Driver for Node.JS for SQL Server](https://www.microsoft.com/en-us/download/details.aspx?id=29995) 
* 将程序包安装到 node_modules里，如：    c:\application\node_modules\msnodesql\
* 然后安装　$ npm install node-gyp -g
* cd \node_modules\msnodesql 执行　node-gyp configure ; node-gyp build
```javascript
var sql=require('msnodesql');
var conn_str="Driver={SQL Server Native Client 11.0};Server={.};Database={nodetest};uid=sa;PWD=123456;";
 
sql.open(conn_str, function (err, conn) {
        if (err) {
            console.log('发生错误');
        }

        sql.queryRaw(conn_str, "select * from users", function (err, results) {
            if (err) {
                console.log(err);
            }
            else {
                for (var i = 0; i < results.rows.length; i++) {
                    console.log(results.rows[i][0] + results.rows[i][1]);
                }
            }
        })

    })
```

结果Failed,貌似只支持node 0.6.x 0.8.x 我的版本是　5.0.1　执行提示我要node-gyp configure 但是node-gyp configure 由于是内网，无法下载包，报错

### 方法二　tedious

安装tedious: npm install tedious --save-dev

```javascript
var Connection = require('tedious').Connection;
var Request = require('tedious').Request;

  var config = {
    userName: 'sa',
    password: 'xxxx',
    server: '.',
    //database: 'Spider',
    
    // If you're on Windows Azure, you will need this:
    //options: {encrypt: true}
  };
/*
  config.options.debug = {
      data: true,
      payload: false,
      token: false,
      packet: true,
      log: true
    }
*/
  var connection = new Connection(config);

  connection.on('connect', function(err) {
    // If no error, then good to go...
      if(err){
            console.log(err);
      } else{
            console.log('connected');
            executeStatement();
            
      }
    }
  );


  function executeStatement() {
    request = new Request("select 42,'hello world'", function(err, rowCount) {
      if (err) {
        console.log(err);
      } else {
        console.log(rowCount + ' rows');
      }
    });

    request.on('row', function(columns) {
      columns.forEach(function(column) {
        console.log(column.value);
      });
    });
};
```

结果Failed ,connected之后　一直跑不出结果，不知道原因