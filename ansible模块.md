### 1、ping模块
ping模块的作用与其名相同，即判断远程主机的网络是否畅通
```
ansible cluster_hosts -m ping
```

### 2、copy模块
copy模块在ansible里的角色就是把ansible执行机器上的文件拷贝到远程节点上。与fetch模块相反的操作。

### 3、shell模块
负责在被ansible控制的节点（服务器）执行命令行。shell模块是通过/bin/sh 进行执行，所以shell模块可以执行任何命令，就像在本机执行一样。

### 4、command模块
command 模块用于运行系统命令。不支持管道符和变量等，如果要使用这些，可以使用shell模块。在使用ansible中的时候，默认的模块是-m command,从而模块的参数不需要填写，直接使用即可。
```
# -m 指定模块
# -a 将需要执行的命令传入模块
# -s 指定管理员执行
ansible localhost -m command -a uptime

# 如果命令包含空格，需要用引号将命令括起来
ansible local -a "tail /var/log/dmesg"

```

### 5、raw模块
raw模块的功能与shell和command类似。但raw模块运行时不需要在远程主机上配置python环境。

### 6、fetch模块
文件拉取模块主要是将远程主机中的文件拷贝到本机中，和copy模块的作用刚刚相反，并且在保存的时候使用hostname来进行保存，当文件不存在的时候，会出现错误，除非设置了选项fail_on_missing为yes.

### 7、file模块
主要用来设置文件、链接、目录的属性，或者移除文件、链接、目录，很多其他的模块也会包含这种作用，例如copy, assemble和template

### 8、yum模块
yum是一个在Fedora和redhat以及centos中的shell前端软件包管理器。即安装包管理模块

### 9、service模块
service模块其实就是linux下的service命令。用于service服务管理。

### 10、cron模块
cron模块用于管理计划任务

### 11、user模块
user模块是请求的是useradd ,userdel, usermode三个指令。

### 12、group模块
group模块请求的是groupadd, groupdel,groupmod三个指令。

### 13、script模块
script模块将控制节点的脚本执行在被控节点上。

### 14、get_url模块
该模块主要用于从http，ftp,https服务器上下载文件（类似wget）

### 15、synchronize模块

### 16、其他模块：
mount模块：配置挂载点
unarchive模块：解压文件模块

https://www.cnblogs.com/chenxianpao/p/7360349.html
http://www.yfshare.vip/2017/04/05/Ansible%E5%B8%B8%E7%94%A8%E6%A8%A1%E5%9D%97/