# python 学习

<!-- vim-markdown-toc GFM -->

* [1 基础知识](#1-基础知识)
    * [1.1 全局变量和局部变量](#11-全局变量和局部变量)
    * [2.1 有序字典](#21-有序字典)
* [2 常用系统库](#2-常用系统库)
    * [2.1 os](#21-os)
        * [更换工作目录](#更换工作目录)
        * [生成 n 个字节的字符串](#生成-n-个字节的字符串)
    * [2.2 正则表达式](#22-正则表达式)
        * [匹配IP的正则表达式](#匹配ip的正则表达式)
    * [3.3 时间](#33-时间)
* [3 网络](#3-网络)
    * [3.1 udp](#31-udp)
* [4 类](#4-类)
    * [4.1 `__str__`和`__repr__`](#41-__str__和__repr__)

<!-- vim-markdown-toc -->
## 1 基础知识
### 1.1 全局变量和局部变量

```
对于Python2而言，对于一个全局变量，你的函数里如果只使用到了它的值，而没有对其赋值（指a = XXX这种写法）的话，就不需要声明global。相反，如果你对其赋了值的话，那么你就需要声明global。声明global的话，就表示你是在向一个全局变量赋值，而不是在向一个局部变量赋值。
```
### 2.1 有序字典

```
OrderedDict

使用dict时，Key是无序的。在对dict做迭代时，我们无法确定Key的顺序。

如果要保持Key的顺序，可以用OrderedDict：

>>> from collections import OrderedDict
>>> d = dict([('a', 1), ('b', 2), ('c', 3)])
>>> d # dict的Key是无序的
{'a': 1, 'c': 3, 'b': 2}
>>> od = OrderedDict([('a', 1), ('b', 2), ('c', 3)])
>>> od # OrderedDict的Key是有序的
OrderedDict([('a', 1), ('b', 2), ('c', 3)])
注意，OrderedDict的Key会按照插入的顺序排列，不是Key本身排序：

>>> od = OrderedDict()
>>> od['z'] = 1
>>> od['y'] = 2
>>> od['x'] = 3
>>> od.keys() # 按照插入的Key的顺序返回
['z', 'y', 'x']
```

## 2 常用系统库
### 2.1 os
#### 更换工作目录
```
root_path = os.path.split(os.path.realpath(__file__))[0]
os.chdir(root_path)
```
#### 生成 n 个字节的字符串

```
>>> index = os.urandom(2)
>>> print index
墿
>>> index = os.urandom(2)
>>> print index
氡
```

### 2.2 正则表达式

#### 匹配IP的正则表达式

```
import re
#简单的匹配给定的字符串是否是ip地址,下面的例子它不是IPv4的地址，但是它满足正则表达式
if re.match(r"^(?:[0-9]{1,3}\.){3}[0-9]{1,3}$", "272.168,1,1"):
    print "IP vaild"
else:
    print "IP invaild"

#精确的匹配给定的字符串是否是IP地址
if re.match(r"^(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$", "223.168.1.1"):
    print "IP vaild"
else:
    print "IP invaild"

#简单的从长文本中提取中提取ip地址(可以提取多个IP)
string_ip = "is this 289.22.22.22 ip ?
result = re.findall(r"\b(?:[0-9]{1,3}\.){3}[0-9]{1,3}\b", string_ip)
if result:
    print result
else:
    print "re cannot find ip"

#精确提取IP
result = re.findall(r"\b(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\b", string_ip):
if result:
    print result
else:
    print "re cannot find ip
```
### 3.3 时间

```
>>> import datetime
>>> now_time = datetime.datetime.now()
>>> now_time.strftime("%Y%m%d%H%M%S")
'20180402184132'
>>> yes_time = now_time + datetime.timedelta(days=-7)
>>> yes_time.strftime("%Y%m%d%H%M%S")
‘20180326184132'

日常打印日志：time.strftime('%Y-%m-%d %H:%M:%S',time.localtime(time.time()))
```
## 3 网络

### 3.1 udp
**server**
```
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
# 绑定端口:
s.bind(('127.0.0.1', 9999))
print 'Bind UDP on 9999...'
while True:
    # 接收数据:
    data, addr = s.recvfrom(1024)
    print 'Received from %s:%s.' % addr
    print "Received data [%s]" % data
    s.sendto('Hello, %s!' % data, addr)
```
**client**
```
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
for data in ['Michael', 'Tracy', 'Sarah']:
    # 发送数据:
    s.sendto(data, ('127.0.0.1', 9999))
    # 接收数据:
    print s.recv(1024)
s.close()
```
## 4 类

### 4.1 `__str__`和`__repr__`
如果要把一个类的实例变成 str，就需要实现特殊方法`__str__()`：
```
class Person(object):
    def __init__(self, name, gender):
        self.name = name
        self.gender = gender
    def __str__(self):
        return '(Person: %s, %s)' % (self.name, self.gender)
```
现在，在交互式命令行下用 print 试试：
```
>>> p = Person('Bob', 'male')
>>> print p
(Person: Bob, male)
```
但是，如果直接敲变量 p：
```
>>> p
<main.Person object at 0x10c941890>
```
似乎`__str__()` 不会被调用。

因为 Python 定义了`__str__()`和`__repr__()`两种方法

> * `__str__()`用于显示给用户
> * `__repr__()`用于显示给开发人员。

有一个偷懒的定义`__repr__`的方法：
```
class Person(object):
    def __init__(self, name, gender):
        self.name = name
        self.gender = gender
    def __str__(self):
        return '(Person: %s, %s)' % (self.name, self.gender)
    __repr__ = __str__
```
