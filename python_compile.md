## 编译发布程序

有经验的 py 程序员会在发布程序的时候修改 pyc 的头 8 个字节，这 8 个字节是有特殊含义的

> * 四个字节的 magic number
> * 四个字节的 timestamp

头四个是 magic number 很多 pyc 都在这个上面做文章，这修改成不合法的，然后你反编译就是败了，一板你可以找你自己编译成功的 pyc 头直接覆盖掉他的头 8 个字节就可以了， timestamp 是文件的修改时间，主要是当源码有改变的时候 python 就可以重新生成 pyc 文件

原文:[python 反编译 pyc 一些心得](https://www.iteye.com/blog/wcf1987-1672542)
## 字节码
对 Python 的字节码指令集感兴趣但不知道从何下手么？执行这段代码就能看到字节码的列表：
```
import opcode  
for op in range(len(opcode.opname)):  
  print('0x%.2X(%.3d): %s' % (op, op, opcode.opname[op])) 
```
原文:[Python 2.6.2的字节码指令集一览](https://www.iteye.com/blog/rednaxelafx-382412)

## 编译 python
```
tar zxf Python-2.7.10.tgz
cd Python-2.7.10
./configure --prefix=/usr/local/python
make && make install
```