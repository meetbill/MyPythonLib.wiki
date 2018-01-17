## 安装
<!-- vim-markdown-toc GFM -->
* [1 下载安装](#1-下载安装)
    * [1.1 git 下载安装](#11-git-下载安装)
    * [1.2 curl 下载安装](#12-curl-下载安装)
* [2 整合 pycrypto 依赖包](#2-整合-pycrypto-依赖包)
    * [2.1 源码安装 python 并添加依赖方式](#21-源码安装-python-并添加依赖方式)
    * [2.2 修改 xbatch python 解释器](#22-修改-xbatch-python-解释器)

<!-- vim-markdown-toc -->
## 1 下载安装
### 1.1 git 下载安装
```
#git clone https://github.com/BillWang139967/xbatch.git
#cd xbatch
#
# 安装依赖 pycrypto 和 xbatch
#bash start.sh --install_all

# 仅仅安装 xbatch
#bash start.sh --install_only_xbatch
```
`注`:要更新此软件时，重新 clone 后，再此执行start.sh 就会更新此程序

### 1.2 curl 下载安装
```
#curl -o xbatch-master.zip https://codeload.github.com/BillWang139967/xbatch/zip/master
#unzip xbatch-master.zip
#cd xbatch-master
#
# 安装依赖 pycrypto 和 xbatch
#bash start.sh --install_all

# 仅仅安装 xbatch
#bash start.sh --install_only_xbatch
```

## 2 整合 pycrypto 依赖包

部署时，可能因为环境变化(由 centos 环境切换为 )，每次编译 pycryto 时都需要 python-devel 和 gcc ,带来很多不便，故可以通过编译 python 源码包并添加依赖来解决问题

### 2.1 源码安装 python 并添加依赖方式

源码下载
```
在官网下载 Python-2.7.14.tgz
```
源码安装，安装目录/opt/programs/python_2.7.14
```
tar zxvf Python-2.7.14.tgz
cd Python-2.7.14
./configure --prefix=/opt/programs/python_2.7.14
make
make install
ln -s /opt/programs/python_2.7.14/bin/python2.7  /usr/bin/python2.7
这样在/opt/programs/python_2.7.14目录下已经安装python2.7了
```
然后使用这个 python 去安装 pycryto

### 2.2 修改 xbatch python 解释器

修改 `/opt/X_operations/X_batch/xbatch.py` 文件修改解释器为编译后的解释器