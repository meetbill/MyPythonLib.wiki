## pytest

<!-- vim-markdown-toc GFM -->

* [1 几个 pytest documentation 中的例子：](#1-几个-pytest-documentation-中的例子)
* [2 如何编写 pytest 测试样例](#2-如何编写-pytest-测试样例)
    * [2.1 运行模式](#21-运行模式)
        * [2.1.1 运行指定的 case](#211-运行指定的-case)
        * [2.1.2 多进程运行 cases](#212-多进程运行-cases)
        * [2.1.3 重试运行 cases](#213-重试运行-cases)
        * [2.1.4 显示 print 内容](#214-显示-print-内容)

<!-- vim-markdown-toc -->

pytest 是一个非常成熟的全功能的 Python 测试框架，主要有以下几个特点：

> * 简单灵活，容易上手
> * 支持参数化
> * 能够支持简单的单元测试和复杂的功能测试，还可以用来做 selenium/appnium 等自动化测试、接口自动化测试（pytest+requests）
> * pytest 具有很多第三方插件，并且可以自定义扩展，比较好用的如 pytest-selenium（集成 selenium）、pytest-html（完美 html 测试报告生成）、pytest-rerunfailures（失败 case 重复执行）、pytest-xdist（多 CPU 分发）等
> * 测试用例的 skip 和 xfail 处理
> * 可以很好的和 jenkins 集成
> * report 框架 ----allure 也支持了 pytest


## 1 几个 pytest documentation 中的例子：
例子 1：
```
import pytest

# content of test_sample.py
def func(x):
    return x + 1
def test_answer():
    assert func(3) == 5
```

命令行切换到文件目录，执行测试
```
pytest
```

这个测试返回一个失败报告，因为 func(3) 不返回 5。
例子 2：
当需要编写多个测试样例的时候，我们可以将其放到一个测试类当中，如：
```
class TestClass:
    def test_one(self):
        x = "this"
        assert 'h' in x

    def test_two(self):
        x = "hello"
        assert hasattr(x, 'check')

```
从测试结果中可以看到，该测试共执行了两个测试样例，一个失败一个成功。同样，我们也看到失败样例的详细信息，和执行过程中的中间结果。-q 即 -quiet，作用是减少冗长，具体就是不再展示 pytest 的版本信息。

## 2 如何编写 pytest 测试样例

通过上面 2 个实例，我们发现编写 pytest 测试样例非常简单，只需要按照下面的规则：

> * 测试文件以 test_开头（以_test 结尾也可以）
> * 测试类以 Test 开头，并且不能带有 init 方法
> * 测试函数以 test_开头
> * 断言使用基本的 assert 即可

### 2.1 运行模式

Pytest 的多种运行模式，让测试和调试变得更加得心应手，下面介绍几种常用的模式。在介绍之前需要提醒一句，运行 pytest 时会找当前目录及其子目录中的所有 test_*.py 或 *_test.py 格式的文件以及以 test 开头的方法或者 class，不然就会提示找不到可以运行的 case 了。

#### 2.1.1 运行指定的 case
  当我们写了较多的 cases 时，如果每次都要全部运行一遍，无疑是很浪费时间的，通过指定 case 来运行就很方便了。
```
class TestClassOne(object):
    def test_one(self):
        x = "this"
        assert 't'in x

    def test_two(self):
        x = "hello"
        assert hasattr(x, 'check')


class TestClassTwo(object):
    def test_one(self):
        x = "iphone"
        assert 'p'in x

    def test_two(self):
        x = "apple"
        assert hasattr(x, 'check')

```
模式 1：直接运行 test_se.py 文件中的所有 cases:
```
pytest test_se.py
```

模式 2：运行 test_se.py 文件中的 TestClassOne 这个 class 下的两个 cases:
```
pytest test_se.py::TestClassOne
```

模式 3：运行 test_se.py 文件中的 TestClassTwo 这个 class 下的 test_one:
```
pytest test_se.py::TestClassTwo::test_one
```


注意：定义 class 时，需要以 T 开头，不然 pytest 是不会去运行该 class 的。

#### 2.1.2 多进程运行 cases
  当 cases 量很多时，运行时间也会变的很长，如果想缩短脚本运行的时长，就可以用多进程来运行。
安装 pytest-xdist：
```
pip install -U pytest-xdist
```

运行模式：
```
pytest test_se.py -n NUM
```

其中 NUM 填写并发的进程数。

#### 2.1.3 重试运行 cases
  在做接口测试时，有事会遇到 503 或短时的网络波动，导致 case 运行失败，而这并非是我们期望的结果，此时可以就可以通过重试运行 cases 的方式来解决。
安装 pytest-rerunfailures：
```
pip install -U pytest-rerunfailures
```

运行模式：
```
pytest test_se.py --reruns NUM
```

NUM 填写重试的次数。
#### 2.1.4 显示 print 内容
  在运行测试脚本时，为了调试或打印一些内容，我们会在代码中加一些 print 内容，但是在运行 pytest 时，这些内容不会显示出来。如果带上 -s，就可以显示了。
```
pytest test_se.py -s
```

  另外，pytest 的多种运行模式是可以叠加执行的，比如说，你想同时运行 4 个进程，又想打印出 print 的内容。可以用：
pytest test_se.py -s -n 4

## 3 目录
tmpdir.strpath 测试文件所在目录路径，可以通过 tmpdir.__dict__ 输出

pytest -s 可以输出print 信息

