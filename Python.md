# 人生苦短，我用Python！

## 书籍列表
* [python3-cookbook](http://python3-cookbook.readthedocs.org/) - 本书是一本非常前沿的参考书。书中所有代码都是在Python3.3版本下面编写和测试的， 并没有考虑之前老版本的兼容性，也没有标注旧版本下的解决方案。
* [python-tips](http://book.pythontips.com/en/latest/index.html) - Python Tips
* [Unicode详解](http://farmdev.com/talks/unicode/) - Unicode In python [Souce](https://github.com/kumar303/unicode-in-python)

## 使用案例


### python3 venv

```cmd
$ python3 -m venv test
$ source test/bin/activate
$ deactivate
```

### 启动与停止线程

threading 库可以在单独的线程中执行任何的在 Python 中可以调用的对象。你可以创建一个 

Thread 对象并将你要执行的对象以 target 参数的形式提供给该对象。 下面是一个简单的例子：
```python
# Code to execute in an independent thread
import time
def countdown(n):
    while n > 0:
        print('T-minus', n)
        n -= 1
        time.sleep(5)

# Create and launch a thread
from threading import Thread
t = Thread(target=countdown, args=(10,))
t.start()
```

### Python的getattr(),setattr(),delattr(),hasattr()

getattr()函数是Python自省的核心函数，具体使用大体如下：

获取对象引用getattr,Getattr用于返回一个对象属性，或者方法

```python
class A:   
    def __init__(self):   
        self.name = 'zhangjing'  
　　  #self.age='24'
    def method(self):   
        print"method print"  
  
Instance = A()   
print getattr(Instance , 'name, 'not find')  #如果Instance 对象中有属性name则打印self.name的值，否则打印'not find'
print getattr(Instance , 'age', 'not find')  #如果Instance 对象中有属性age则打印self.age的值，否则打印'not find'
print getattr(a, 'method', 'default')   
#如果有方法method，否则打印其地址，否则打印default   
print getattr(a, 'method', 'default')()   
#如果有方法method，运行函数并打印None否则打印default  
```

注：使用getattr可以轻松实现工厂模式。 
例：一个模块支持html、text、xml等格式的打印，根据传入的formate参数的不同，调用不同的函数实现几种格式的输出

```python
import statsout   
def output(data, format="text"):
    output_function = getattr(statsout, "output_%s" % format)   
    return output_function(data)  
```

setattr(x,“foobar”,123)相当于x.foobar = 123

delattr(x, 'foobar')=del x.foobar

hasattr用于确定一个对象是否具有某个属性。

语法：
 hasattr(object, name) -> bool
判断object中是否有name属性，返回一个布尔值。