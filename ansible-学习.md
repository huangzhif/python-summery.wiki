## Ansible 安装（centos）
1、安装epel-release 第三方套件
```
yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
yum install -y ansible
```

## Ansible 配置
通过/etc/ansible/ansible.cfg来设定inventory档案的路径、远端使用者名称和ssh秘钥路径等相关设定
```
[defaults]
inventory = hosts
remote_user = vagrant
host_key_checking = False
```

## ssh配置
需求：serverA 需要免密登录到 serverB

```
# 生成秘钥
ssh-keygen -t rsa  

# 把公钥追加到目标服务器的 .ssh/authorized_keys
# 即把A机器下的id_rsa.pub 复制到B机器下的 .ssh/authorized_keys文件里
ssh-copy-id -i ~/.ssh/id_rsa.pub root@127.0.0.1  

# 如果不是默认端口22：
ssh-copy-id -i ~/.ssh/id_rsa.pub "-p 2222 root@127.0.0.1" 
 
# 测试连接
ssh -p 2222 root@127.0.0.1 

# 主从机都执行以下代码：
1) .ssh目录的权限必须是700 
2) .ssh/authorized_keys文件权限必须是600
[root@node1 ~]# chmod 755 /root
[root@node1 ~]# chmod 700 .ssh
[root@node1 ~]# chmod 600 .ssh/authorized_keys

```
免密钥登录xshell
https://blog.csdn.net/m0_37886429/article/details/78422914

### 小结：
serverA 需要有私钥，被登录的机器需要有A的公钥。公钥私钥对在私钥宿主机产生
文件和目录的权限不能设置为777

### 原理：
1、在A上生成公钥私钥  
2、将公钥拷贝到B的authorized_keys  
3、A 向 B 发送一个连接请求  
4、B 得到 A 的信息后，在authorized_key中查找, 如果有相应的用户名和IP，则随即生成一个字符串，  
并用A的公钥加密，发送给A  
5、A 得到 B 发送来的消息后，使用私钥进行解密，然后将解密后的字符串发送给B B进行和生成的对比，  
如果一致，则允许免登录  
总之，A要免密码登录到B，B首先要拥有A的公钥，然后B要做一次加密验证。对于非对称加密，公钥加密的  
秘钥不能公钥解开，只能私钥解开  
