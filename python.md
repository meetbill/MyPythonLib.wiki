# python 学习

<!-- vim-markdown-toc GFM -->

* [1 基础知识](#1-基础知识)
    * [1.1 全局变量和局部变量](#11-全局变量和局部变量)
    * [1.2 字典排序](#12-字典排序)
        * [1.2.1 使用 sorted 函数对字典按 key 排序和按 value 排序](#121-使用-sorted-函数对字典按-key-排序和按-value-排序)
        * [1.2.2 有序字典](#122-有序字典)
    * [1.3 列表 count() 函数元素次数统计](#13-列表-count-函数元素次数统计)
    * [1.4 二进制和十进制](#14-二进制和十进制)
* [2 常用系统库](#2-常用系统库)
    * [2.1 os](#21-os)
        * [更换工作目录](#更换工作目录)
        * [生成 n 个字节的字符串](#生成-n-个字节的字符串)
    * [2.2 正则表达式](#22-正则表达式)
        * [匹配 IP 的正则表达式](#匹配-ip-的正则表达式)
    * [3.3 时间](#33-时间)
    * [2.4 pickle](#24-pickle)
        * [函数使用](#函数使用)
        * [可以将对象序列化到文件或者内存，然后再反序列化为对象](#可以将对象序列化到文件或者内存然后再反序列化为对象)
* [3 网络](#3-网络)
    * [3.1 udp](#31-udp)
* [4 类](#4-类)
    * [4.1 `__str__`和`__repr__`](#41-__str__和__repr__)
* [5 函数](#5-函数)
    * [5.1 Python 的函数是怎么传递参数的？](#51-python-的函数是怎么传递参数的)
        * [int 测试](#int-测试)
        * [tuple 测试](#tuple-测试)

<!-- vim-markdown-toc -->
## 1 基础知识
### 1.1 全局变量和局部变量

```
对于 Python2 而言，对于一个全局变量，你的函数里如果只使用到了它的值，而没有对其赋值（指 a = XXX 这种写法）的话，就不需要声明 global。相反，如果你对其赋了值的话，那么你就需要声明 global。声明 global 的话，就表示你是在向一个全局变量赋值，而不是在向一个局部变量赋值。
```
### 1.2 字典排序

#### 1.2.1 使用 sorted 函数对字典按 key 排序和按 value 排序

**sorted 函数按 key 值对字典排序**

先来基本介绍一下 sorted 函数，sorted(iterable,key,reverse)，sorted 一共有 iterable,key,reverse 这三个参数。

其中
> * iterable 表示可以迭代的对象，例如可以是 dict.items()、dict.keys() 等
> * key 是一个函数，用来选取参与比较的元素
> * reverse 则是用来指定排序是倒序还是顺 序，reverse=true 则是倒序，reverse=false 时则是顺序，默认 reverse=false。

要按 key 值对字典排序，则可以使用如下语句：
```
>>> test_dict = {"lilei":67,"xiaohong":78,"lihua":76}
>>> sorted(test_dict)
['lihua', 'lilei', 'xiaohong']
>>> sorted(test_dict.keys())
['lihua', 'lilei', 'xiaohong']
```
直接使用 sorted(test_dict.keys()) 就能按 key 值对字典排序，这里是按照顺序对 key 值排序的，如果想按照倒序排序的话，则只要将 reverse 置为 true 即可。

**sorted 函数按 value 值对字典排序**

要对字典的 value 排序则需要用到 key 参数，在这里主要提供一种使用 lambda 表达式的方法，如下：
```
>>> test_dict = {"lilei":67,"xiaohong":78,"lihua":76}
>>> test_dict.items()
[('lilei', 67), ('xiaohong', 78), ('lihua', 76)]
>>> sorted(test_dict.items(),key=lambda item:item[1])
[('lilei', 67), ('lihua', 76), ('xiaohong', 78)]
```
> * 这里的 test_dict.items() 实际上是将 test_dict 转换为可迭代对象，迭代对象的元素为 ('lilei', 67), ('lihua', 76), ('xiaohong', 78)，items() 方法将字典的元素转化为了元组。
> * 这里 key 参数对应的 lambda 表达式的意思则是选取元组中的第二个元素作为比较参数（如果写作 key=lambda item:item[0] 的话则是选取第一个元素作为比较对象，也就是 key 值作为比较对象。lambda x:y 中 x 表示输出参数，y 表示 lambda 函数的返回值），所以采用这种方法可以对字典的 value 进行排序。注意排序后的返回值是一个 list，而原字典中的名值对被转换为了 list 中的元组。
> * 这里将元组列表使用 dict（元组列表），即可重新变为字典，详细可以看下节内容

#### 1.2.2 有序字典

```
OrderedDict

使用 dict 时，Key 是无序的。在对 dict 做迭代时，我们无法确定 Key 的顺序。

如果要保持 Key 的顺序，可以用 OrderedDict：

>>> from collections import OrderedDict
>>> d = dict([('a', 1), ('b', 2), ('c', 3)])
>>> d # dict 的 Key 是无序的
{'a': 1, 'c': 3, 'b': 2}
>>> od = OrderedDict([('a', 1), ('b', 2), ('c', 3)])
>>> od # OrderedDict 的 Key 是有序的
OrderedDict([('a', 1), ('b', 2), ('c', 3)])
注意，OrderedDict 的 Key 会按照插入的顺序排列，不是 Key 本身排序：

>>> od = OrderedDict()
>>> od['z'] = 1
>>> od['y'] = 2
>>> od['x'] = 3
>>> od.keys() # 按照插入的 Key 的顺序返回
['z', 'y', 'x']
```
### 1.3 列表 count() 函数元素次数统计

有列表`['a','iplaypython.com','c','b','a']`，想统计字符串'a'在列表中出现的次数，可以这样操作
```
>>> ['a','iplaypython.com','c','b','a'].count('a')
2
```
### 1.4 二进制和十进制

```
# 获取用户输入十进制数
dec = int(input("输入数字："))

print("十进制数为：", dec)
print("转换为二进制为：", bin(dec))
print("转换为八进制为：", oct(dec))
print("转换为十六进制为：", hex(dec))
```
将二进制转换为十进制

```
例：将 1110110 转换为十进制数

解：先将其转换为字符串，再使用 int 函数，指定进制转换为十进制。

print(int("100111",2))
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

#### 匹配 IP 的正则表达式

```
import re
#简单的匹配给定的字符串是否是 ip 地址，下面的例子它不是 IPv4 的地址，但是它满足正则表达式
if re.match(r"^(?:[0-9]{1,3}\.){3}[0-9]{1,3}$", "272.168,1,1"):
    print "IP vaild"
else:
    print "IP invaild"

#精确的匹配给定的字符串是否是 IP 地址
if re.match(r"^(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$", "223.168.1.1"):
    print "IP vaild"
else:
    print "IP invaild"

#简单的从长文本中提取中提取 ip 地址（可以提取多个 IP)
string_ip = "is this 289.22.22.22 ip ?
result = re.findall(r"\b(?:[0-9]{1,3}\.){3}[0-9]{1,3}\b", string_ip)
if result:
    print result
else:
    print "re cannot find ip"

#精确提取 IP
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
### 2.4 pickle
pickle 模块使用的数据格式是 python 专用的，并且不同版本不向后兼容，同时也不能被其他语言识别。要和其他语言交互，可以使用内置的 json  包。cPickle 是 pickle 的一个更快的 C 语言编译版本

#### 函数使用

```
pickle.dump(obj,f)
pickle.dumps(obj,f)
pickle.load(f)
pickle.loads(f)
```
pickle 模块中的两个主要函数是 dump() 和 load()：

dump() 函数接受一个文件句柄和一个数据对象作为参数，把数据对象以特定的格式保存到给定的文件中。当我们使用 load() 函数从文件中取出已保存的对象时，pickle 知道如何恢复这些对象到它们本来的格式。

dumps() 函数执行和 dump() 函数相同的序列化。取代接受流对象并将序列化后的数据保存到磁盘文件，这个函数简单的返回序列化的数据。

loads() 函数执行和 load() 函数一样的反序列化。取代接受一个流对象并去文件读取序列化后的数据，它接受包含序列化后的数据的 str 对象，直接返回的对象。

#### 可以将对象序列化到文件或者内存，然后再反序列化为对象
```
import cPickle as pickle

obj = 123, "abcdedf", ["ac", 123], {"key": "value", "key1": "value1"}
print obj# 输出：(123, 'abcdedf', ['ac', 123], {'key1': 'value1', 'key': 'value'})

# 序列化到文件
with open(r"./a_file", "w+") as f:
    pickle.dump(obj, f)

with open(r"./a_file") as f:
    print pickle.load(f)# 输出：(123, 'abcdedf', ['ac', 123], {'key1': 'value1', 'key': 'value'})

# 序列化到内存（字符串格式保存），然后对象可以以任何方式处理如通过网络传输
obj1 = pickle.dumps(obj)
print type(obj1)# 输出：<type 'str'>
print obj1# 输出：python 专用的存储格式

obj2 = pickle.loads(obj1)
print type(obj2)# 输出：<type 'tuple'>
print obj2# 输出：(123, 'abcdedf', ['ac', 123], {'key1': 'value1', 'key': 'value'})
```
## 3 网络

### 3.1 udp
**server**
```
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
# 绑定端口：
s.bind(('127.0.0.1', 9999))
print 'Bind UDP on 9999...'
while True:
    # 接收数据：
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
    # 发送数据：
    s.sendto(data, ('127.0.0.1', 9999))
    # 接收数据：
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


## 5 函数
### 5.1 Python 的函数是怎么传递参数的？

答案是使用引用（地址）传参

对于不可变对象作为函数参数进行传递，这里分别以 int 和 tuple 进行测试

#### int 测试
```python
def test_immutable_for_simpledata(args):
    print('============')
    print(2, id(args))
    args = args + 10
    print(3, args)
    print(4, id(args))
    print('============')


if __name__ == '__main__':
    cur = 5000
    print(1, id(cur))
    test_immutable_for_simpledata(cur)
    print(5, cur)
    print(6, id(cur))

结果如下
1 42301856
============
2 42301856
3 5010
4 42301616
============
5 5000
6 42301856

```

我们看第一步和第二步，两者打印出来的地址是一样的，这可以证明 Python 对不可变类型传参是使用的引用传参，但是为什么函数中用了 args+10，函数外面的 args 值还是没变呢？我们可以看到第四步的 args 的地址其实已经变了。即说明加 10 和未加 10 两个时间点是两个不同的对象。为什么是这样呢？这就需要理解什么是不可变对象了。在我理解来，不可变对象就是它的成员元素不变，比如对于简单对象（如 int,float）来说，就是它的值不变，对于复合类型（如 tuple）来说，就是它的成员元素（即地址）不变。回到代码中，这里是基本类型的不可变对象，对它进行运算操作其实就是创建新的对象，然后将原先的变量名绑定到新的对象上。读者前一句话没读懂的话，可以去了解一下 Python 的名字空间。

为了加深读者的理解，我们再以 tuple 为例进行测试。代码如下

#### tuple 测试
```python
def test_immutable_for_tuple(args):
    print('============')
    print(2, id(args))
    args[0].append(5)
    print(3, args)
    print(4, id(args))
    print('============')
if __name__ == '__main__':
    cur = ([0], 1)
    print(1, id(cur))
    test_immutable_for_tuple(cur)
    print(5, cur)
    print(6, id(cur))

结果如下
1 33951020
============
2 33951020
3 ([0, 5], 1)
4 33951020
============
5 ([0, 5], 1)
6 33951020

```

这次的结果和上次明显不同了。虽然 tuple 是不可变对象，我们使用 tuple 为参数传入函数中，然后对 tuple 中的列表元素进行了操作，结果函数外部的变量也发生了变化。我们也可以看到参数的地址在函数内外其实都一样。

根据上述测试，我们可以得出一个结论，对于不可变对象的函数传参，依然是传的引用（地址）。对于简单类型，在函数内对其操作之所以不会影响函数范围外的值，是因为运算中的赋值操作产生了新的对象，而不是对原有对象的改变。而对于一些复杂类型，就可以比较清晰的看出，函数内参数的改变同样会影响函数外的变量。

最终可以得到的结论是，Python 中的函数通过引用传参。

