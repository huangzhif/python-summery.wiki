# 一、简介
paramiko 是用python语言写的一个模块，遵循SSH2协议，支持以加密和认证的方式，进行远程服务器的连接。
是一个基于SSH用于连接远程服务器并执行相关操作（SSHClient和SFTPClient, 即一个是远程连接，一个是上传下载服务）
由于使用的是python这样的能够跨平台运行的语言，所以所有python支持的平台，如linux，mac,windows等，paramiko都可以支持，因此，如果需要使用ssh从一个平台连接到另外一个平台，进行一系列的操作时，paramiko是最佳工具之一。

# 二、安装
安装paramiko 有两个先决条件，python 和 另外一个名为pycrypto的模块。
```
pip install pycrypto
pip install paramiko
```

# 三、使用paramiko
**SSHClient:
  远程连接分为两种：（1）基于用户名密码连接（2）基于公钥秘钥连接

  通过是用paramiko远程操作，其实本质也分为两种：（1）只用SSHClient （2）自己创建一个transport
**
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

# 允许连接不在know_hosts文件中的主机
ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())

# 获取客户端host_keys, 默认~/.ssh/known_hosts, 非默认路径需指定
ssh.load_host_keys()

# 创建ssh连接
ssh.connect(hostname=hostname,port=22,username=username,password=password)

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

# 允许连接不在know_hosts文件中的主机
ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())

ssh.load_system_host_keys()

# 定义秘钥存放的路径
privatekey = os.path.expanduser('/home/key/id_rsa')

# 创建私钥对象key
key = paramiko.RSAKey.from_private_key_file(privatekey)

ssh.connect(hostname=hostname,port=22,username=username,pkey=key)
stdin,stdout,stderr = ssh.exec_command('free -m')
print(stdout.read())
ssh.close()
```

封装
```
import paramiko
private_key = paramiko.RSAKey.from_private_key_file('/home/auto/.ssh/id_rsa')
transport = paramiko.Transport(('hostname',22))

transport.connect(username='root',pkey=private_key)
ssh = paramiko.SSHClient()
ssh._transport = transport

stdin,stdout,stderr = ssh.exec_command('df')
transport.close()
```
或者
```
import paramiko
trans = paramiko.Transport((ip,port))
# 创建一个新的客户端，是创建一个新transport后的第一步
trans.start_client()

# 协商成功后，需要进行身份验证
pkey = paramiko.RSAKey.from_private_key_file(key_path)
trans.auth_publickey(username,key=pkey)

# 向服务器请求通道
channel = trans.open_session()

# 从服务器请求伪终端，通常在创建客户端通道后立即使用，要求服务器为使用invoke_shell调用的
# shell提供一些基本的终端语义，如果使用exec_command执行单个命令，则不必调用此方法
channel.get_pty()

# 在此频道上请求交互式shell会话，如果服务器允许，则通常将直接连接到shell的stdin,stdout,stderr,
channel.invoke_shell()

# 发送数据到频道，返回字节数
channel.send(command + '\n')

# 从频道接受数据，返回值是表示接受数据的字符串，一次接收的最大数据有nbytes指定，
# 如果返回长度为零的字符串，则通道流已关闭
result = channel.recv(nbytes)

channel.close()
trans.close()
```

## 3.3、SSHClient 封装transport
```
import paramiko
transport = paramiko.Transport(('hostname',22))
transport.connect(username='root',password='pwd')

ssh = paramiko.SSHClient()
ssh._transport = transport
stdin, stdout, stderr = ssh.exec_command('df')
print(stdout.read())
transport.close()
```

## 3.4、SFTP实现文件上传、下载、创建与删除目录
```
import paramiko

hostname = '127.0.0.1'
username = 'root'
password = 'pwd'
port = 22

try:
    t = paramiko.Transport((hostname,port))
    t.connect(username=username,password=password)

    sftp = paramiko.SFTPClient.from_transport(t)
    
    # 上传文件
    sftp.out('/home/application/user.db','/data/user/user.db')

    # 下载文件
    sftp.get('/data/user/test.db','/home/application/test.db')

    # 创建目录
    sftp.mkdir('/home/userdir',0755)

    # 删除目录
    sftp.rmdir('/home/userdir')

    # 文件重命名
    sftp.rename('/home/test.sh','/home/testfile.sh')

    # 打印文件信息
    print(sftp.stat('/home/testfile.sh'))
    
    # 打印目录列表
    print(sftp.listdir('/home'))
    t.close()
exception Exception as e:
    print(e)
    
```

# 四、SSHClient常用的方法介绍
## 4.1、connect方法
> connect 方法实现了远程SSH连接并校验

### 方法定义
```
connect(hostname, port=22, username=None, password=None, pkey=None, key_filename=None, timeout=None, allow_agent=True, look_for_keys=True, compress=False, sock=None, gss_auth=False, gss_kex=False, gss_deleg_creds=True, gss_host=None, banner_timeout=None, auth_timeout=None, gss_trust_dns=True, passphrase=None)
```
**参数说明**
* hostname(str类型)：连接的目标主机地址；
* port(int类型)：连接目标主机的端口，默认为22；
* username(str类型)：校验的用户名（默认为当前的本地用户名）；
* password(str类型)：密码用于身份校验或解锁私钥；
* pkey(Pkey类型)：私钥方式用于身份验证；
* key_filename(str or list(str)类型)：一个文件名或文件名列表，用于私钥的身份验证
* timeout(float类型)：一个可选的超时时间（以秒为单位）的TCP连接；
* allow_agent(bool类型)：设置为False时用于禁用连接到SSH代理；
* look_for_keys(bool类型)：设置为False时用于来禁用在~/.ssh中搜索私钥文件；
* compress(bool类型)：设置为True时打开压缩。

## 4.2、exec_command方法
> 远程命令执行方法，该命令的输入与输出流为标准输入（stdin）、输出（stdout）、错误（stderr）的python文件对象
### 方法定义
```
exec_command(command, bufsize=-1, timeout=None, get_pty=False, environment=None)
```
**参数说明**
* command(str类型)：执行的命令串；
* bufsize(int类型)：文件缓冲区大小，默认为-1（不限制）

## 4.3、load_system_host_keys方法
> 加载本地公钥校验方法，默认为~/.ssh/known_host,非默认路径需要手工指定
### 方法定义
```
load_system_host_keys(self,filename=None)
```
**参数说明**
* filename(str类型)：指定远程主机公钥记录文件

## 4.4、set_missing_host_policy方法
> 设置连接的远程主机没有主机密钥或HostKeys对象时的策略，目前支持三种，分别是AutoAddPolicy、RejectPolicy(默认)、WarningPolicy,仅限用于SSHClient类。
### 方法定义
```
ssh = paramiko.SSHClient()
ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
```
**参数说明**
* AutoAddPolicy：目标添加主机名及主机密钥到本地HostKeys对象，并将其保存，不依赖load_system_host_keys()的配置，即使~/.ssh/hnown_hosts不存在也不产生影响；
* RejectPolicy：自动拒绝未知的主机名和密钥，依赖load_system_host_keys()的配置；
* WarningPolicy：用于记录一个未知的主机密钥的Python警告，并接收它，功能上AutoAddPolicy相似，但未知主机会有告警。

# 五、SFTPClient类
> SFTPClient作为一个SFTP客户端对象，根据SSH传输协议的sftp会话，实现远程文件操作，比如文件上传、下载、权限、状态等操作。

## 5.1、from_transport方法
> 创建一个已连通的SFTP客户端通道。
### 方法定义
```
from_transport(cls,t)
```
**参数说明**
* t(transport),一个已通过验证的传输对象。

**示例说明**
```
import paramiko

t = paramiko.Transport((127.0.0.1,22))
t.connect(username='root',password='pwd')
sftp = paramiko.SFTPClient.from_transport(t)
```

## 5.2、put方法
> 上传本地文件到远程SFTP服务端
### 方法定义
```
put(localpath, remotepath, callback=None, confirm=True)
```
**参数说明**
* localpath(str类型)，需上传的本地文件(源)；
* remotepath(str类型),远程路径(目标)；
* callback(funcation(int,int)),获取已接收的字节数及总传输字节数，以便回调函数调用，默认为None;
* confirm(bool类型)，文件上传完毕后是否调用stat()方法，以便确认文件的大小。

**示例说明**
```
localpath='/home/access.log'
remotepath='/data/logs/access.log'
sftp.put(localpath,remotepath)
```

## 5.3、get方法
> 从远程SFTP服务端下载文件到本地。
### 方法定义
```
get(remotepath, localpath, callback=None)
```
**参数说明**
* remotepath(str类型)，需要下载的远程文件(源)；
* callback(funcation(int,int)),获取已接收的字节数及总和传输字节数，以便回调函数调用，默认为None.

**示例说明**
```
remotepath = '/data/logs/access.log'
localpath = '/home/access.log'
sftp.get(remotepath,localpath)
```

## 5.4、其他方法
** SFTPClient类其它常用方法说明：**

* mkdir,在SFTP服务端创建目录，如sftp.mkdir("/home/userdir",mode=0777),默认模式是0777(八进制)，在某些系统上，mode被忽略。在使用它的地方，当前的umask值首先被屏蔽掉。
* remove,删除SFTP服务端指定目录，如sftp.remove("/home/userdir")。
* rename,重命名SFTP服务端文件或目录，如sftp.rename("/home/test.sh","/home/testfile.sh")
* stat,获取远程SFTP服务端指定文件信息，如sftp.stat("/home/testfile.sh")。
* listdir,获取远程SFTP服务端指定目录列表，以Python的列表(List)形式返回，如sftp.listdir("/home")。


# 最后参考文档链接：
https://www.cnblogs.com/ccorz/p/5727704.html

https://www.cnblogs.com/hwlong/p/9126281.html#_label0

http://www.ywnds.com/?p=11494

http://www.cnblogs.com/52op/articles/9327733.html