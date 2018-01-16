## python 编译安装

### 1 源码下载
```
在官网下载 Python-2.7.14.tgz
```
### 2 源码安装，安装目录/opt/programs/python_2.7.14
```
tar zxvf Python-2.7.14.tgz
cd Python-2.7.14
./configure --prefix=/opt/programs/python_2.7.14
make
make install
ln -s /opt/programs/python_2.7.14/bin/python2.7  /usr/bin/python2.7
```
这样在/opt/programs/python_2.7.14目录下已经安装python2.7了