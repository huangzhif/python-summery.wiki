# 服务器
```
import boto3

aws_access_key_id = 'XXX'
aws_secret_access_key = 'XXX'
region_name = 'XXX'

session = boto3.session.Session(aws_access_key_id = aws_access_key_id,
                                aws_secret_access_key = aws_secret_access_key,
                                region_name = region_name)

ec2 = session.resource('ec2')
for instance in ec2.instances.all():
    print(instance.instance_id)
```