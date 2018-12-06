### ansible-playbook 命令参数详解
https://www.jianshu.com/p/dd11d42c02b8
https://www.cnblogs.com/sanduzxcvbnm/p/7200265.html

### playbook 的基础组件

name: 定义playbook或者task的名称

hosts: 用于指定要执行指定任务的主机（组）

user: 用于指定远程主机上的执行任务的用户

task: 任务列表

vars: 定义变量

vars_files: 定义变量文件

notify: 任务执行结果如果是发生更改的则触发定义在handler的任务

handlers: 用于当前关注资源发生变化时采取一定指定的操作

实例1
```
- hosts: all
  user: root
  tasks:
    - name: playbook_test
      shell: touch /a.txt
      tags: create a.txt  # 给指定的任务定义一个调用标志

语法检测：
ansible-playbook --syntax-check test.yml

测试运行：
# -C 不执行
ansible-playbook -C test.yml

# 运行playbook
ansible-playbook test.yml

# 只运行指定标记的任务
# -t tags
ansible-playbook -t 标记任务 test.yml

# 跳过某个被标记的任务
# --skip-tags=标记名称
ansible-playbook --skip-tags=标记名称 test.yml

# 从某个任务开始往下运行
# --start-at-task 任务名称
ansible-playbook --start-at-task "任务名称" test.yml
```

实例2：使用变量
```
- name: create_user
  hosts: local
  user: root
  gather_facts: false
  vars:
    - user: "user"
  tasks:
    - name: create user
      user: name="{{ user }}"
```

实例3： 条件执行
```
- hosts: local
  user: root
  gather_facts: True
  tasks:
    - name: use when
      shell: touch /test.txt
      when: ansible_hostname == 'local'
```

实例4：条件触发
```
- name: handlers test
  hosts: local
  user: root
  tasks:
    - name: test copy
      copy: src=/etc/passwd dest=/tmp/handlers.txt
      notify: test handlers
  handlers:
    - name: test handlers
      shell: echo "www.lala.com" >> /tmp/handlers.txt
```


### notify&handler
http://www.zsythink.net/archives/2624

1、一个handler最多只执行一次
2、action是Changed，才会执行handler
3、按Handler的定义顺序执行

### Ansible 学习
http://blog.51cto.com/ityunwei2017/category11.html