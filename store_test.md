# 测试存储中的文件文件是否一致

原理：随机生成文件，文件名为文件的md5值，在存储高可用测试中，重新读取文件，查看文件名是否和md5值相同

## 下载
```
#curl -o config.ini https://raw.githubusercontent.com/BillWang139967/MyPythonLib/master/Example/store_test/config.ini
#curl -o test_check.py https://raw.githubusercontent.com/BillWang139967/MyPythonLib/master/Example/store_test/test_check.py
#curl -o test_create_file.py   https://raw.githubusercontent.com/BillWang139967/MyPythonLib/master/Example/store_test/test_create_file.py
```
## 说明

> * config.ini 配置文件
> * test_create_file.py 生成大量小文件
> * test_check.py 对生成的文件进行检验