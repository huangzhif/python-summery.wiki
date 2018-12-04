1、将文件copy到测试主机：
```
# 将当前路径下的test.txt 文件，拷贝到目标主机组（local）root/ 路径下
ansible local -m copy -a 'src=test.txt dest=test.txt'
  
# 拷贝前先备份
ansible local -m copy -a 'src=test.txt dest=/root/test.txt backup=yes'

# 拷贝目录时，空的目录不进行拷贝
```

2、列举目录
```
ansible local -m raw -a 'ls -lrth /root'
# 统一安装tree模块
ansible local -m command -a 'yum install -y tree'

ansible local -m command -a 'tree /root'
```