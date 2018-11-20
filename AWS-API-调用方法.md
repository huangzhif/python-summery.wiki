## 安装boto3
```
pip install boto3
```
## 调用
```
session = boto3.session.Session(aws_access_key_id='',
                                aws_secret_access_key='',
                                region_name='')
ec2 = session.resource('ec2')
for instance in ec2.instances.all():
    pass
```