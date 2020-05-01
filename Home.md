主页

> * 以**动手实践**为荣 , 以只看不练为耻;    
> * 以打印日志为荣 , 以单步跟踪为耻;    
> * 以空格缩进为荣 , 以制表缩进为耻;    
> * 以**单元测试**为荣 , 以人工测试为耻;    
> * 以**模块复用**为荣 , 以复制粘贴为耻;    
> * 以多态应用为荣 , 以分支判断为耻;    
> * 以Pythonic为荣 , 以冗余拖沓为耻;    
> * 以总结分享为荣 , 以X求其解为耻; 

> * [存储测试工具](https://github.com/meetbill/MyPythonLib/wiki/store_test)-----------检验存储在存储数据时，数据的一致性方面
> * [loadrunner测试时生成测试数据工具](https://github.com/meetbill/MyPythonLib/tree/master/Example/create_file)
> * [其他技巧](https://github.com/meetbill/MyPythonLib/wiki/skills)

> * python 实践
>   * [python 基础](https://github.com/meetbill/MyPythonLib/wiki/python)
>   * [python 源码安装](https://github.com/meetbill/MyPythonLib/wiki/python_src_install)
> * 数值计算
>   * [数值向上取整/向下取整/四舍五入](https://github.com/meetbill/MyPythonLib/wiki/math)
> * 定时任务
>   * [schedule](https://github.com/meetbill/MyPythonLib/wiki/schedule)
> * excel 相关
>   * [xlwd](https://github.com/meetbill/MyPythonLib/wiki/xlwd)
> * 多进程多线程 
>   * [w_mpms](https://github.com/meetbill/MyPythonLib/wiki/mpms)
>   * 轻量级任务队列----[huey](https://github.com/coleifer/huey)，日常使用中可以替代 celery
>     * （比celery轻型，比mrq、rq要好用 ！）
>     * 参考文档:https://blog.51cto.com/rfyiamcool/1549871
> * 单元测试 
>   * [nose](https://github.com/meetbill/MyPythonLib/wiki/nose)
>   * [pytest](https://github.com/meetbill/MyPythonLib/wiki/pytest)
> * 自己编译 python
>   * [下载 python](https://www.python.org/ftp/python/)
>   * [编译及反编译](https://github.com/meetbill/MyPythonLib/wiki/python_compile)


### 3.1 流程图

Python 的 for 循环用于遍历任何序列中的对象，如列表或字符串

```
for item in list:
   print(item)
```

```
                   | 
                   | 
                   V 
                   /\
                /      \
             /            \
  +-----> / for item in list?\ ---------------+
  |       \                  /                |
  |          \            /                   |
  |             \      /                      |
  |                \/                         |
  |                | YES                      |
  |                V                          |
  |        +---------------+                  |
  |        | print(item)   |                  V
  |        +---------------+           /-------------\
  |                |                   |    over     |
  +----------------+                   \-------------/
```

