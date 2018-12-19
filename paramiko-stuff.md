# 一、简介
paramiko 是用python语言写的一个模块，遵循SSH2协议，支持以加密和认证的方式，进行远程服务器的连接。
由于使用的是python这样的能够跨平台运行的语言，所以所有python支持的平台，如linux，mac,windows等，paramiko都可以支持，因此，如果需要使用ssh从一个平台连接到另外一个平台，进行一系列的操作时，paramiko是最佳工具之一。

# 二、安装
安装paramiko 有两个先决条件，python 和 另外一个名为pycrypto的模块。

# 三、使用paramiko
## 3.1、基于用户名密码实现SSH登录
```
import paramiko
hostname = '127.0.0.1'
username = 'root'
password = 'psd'

# 发送paramiko 日志到syslogin.log文件
paramiko.util.log_to_file('syslogin.log')

# 创建一个ssh客户端client对象
ssh = paramiko.SSHClient()

# 获取客户端host_keys, 默认~/.ssh/known_hosts, 非默认路径需指定
ssh.load_host_keys()

# 创建ssh连接
ssh.connect(hostname=hostname,username=username,password=password)

# 调用远程执行命令方法exec_command()
stdin, stdout, stderr = ssh.exec_command('free -m')

# 打印命令执行结果，得到python列表形式，可以使用stdout.readlines()
print(stdout.read())

# 关闭ssh连接
ssh.close()
```

## 3.2、实现自动秘钥登录
```
import paramiko
import os
hostname = '127.0.0.1'
username = 'root'

paramiko.util.log_to_file('syslogin.log')

ssh = paramiko.SSHClient()
ssh.load_system_host_keys()

# 定义秘钥存放的路径
privatekey = os.path.expanduser('/home/key/id_rsa')

# 创建私钥对象key
key = paramiko.RSAKey.from_private_key_file(privatekey)

ssh.connect(hostname=hostname,username=username,pkey=key)
stdin,stdout,stderr = ssh.exec_command('free -m')
print(stdout.read())
ssh.close()
```
