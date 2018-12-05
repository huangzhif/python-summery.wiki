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