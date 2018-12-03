1、安装静态库
```
sudo yum -y install gcc gcc-c++ 
sudo yum -y install zlib zlib-devel
sudo yum -y install libffi-devel 
yum install -y openssl-static
```

2、安装gcc
```
# yum install -y gcc wget
# yum groupinstall "Development tools"
# yum install zlib-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel gdbm-devel db4-devel libpcap-devel xz-devel
```

3、下载python3
```
wget http://python.org/ftp/python/3.6.1/Python-3.6.1.tar.xz
```

4、解压
```
tar xf Python-3.6.1.tar.xz
```

5、编译安装
```
# ./configure --prefix=/usr/local/python3
# make & make install
```

6、添加软连接
```
ln -s /usr/local/python3/bin/python3 /usr/bin/python3
pip 同理
```

7、安装ansible
```
yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
yum install -y ansible
```