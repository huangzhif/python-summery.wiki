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
```
# 生成秘钥
ssh-keygen -t rsa  

# 把公钥追加到目标服务器的 .ssh/authorized_keys
ssh-copy-id -i ~/.ssh/id_rsa.pub root@127.0.0.1  

# 如果不是默认端口22：
ssh-copy-id -i ~/.ssh/id_rsa.pub "-p 2222 root@127.0.0.1" 
 
# 测试连接
ssh -p 2222 root@127.0.0.1 
```