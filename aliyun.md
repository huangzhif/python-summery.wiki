# 服务器
```
import json
from aliyunsdkcore.client import AcsClient
from aliyunsdkcore.request import CommonRequest

ak = 'XXX'
sk = 'XXX'
zone = 'XXX'

clt = AcsClient(ak,sk,zone)
req = CommonRequest()

req.set_accept_format('json')
req.set_domain('ecs.aliyuncs.com')
req.set_method('POST')
req.set_protocol_type('https')
req.set_version('2014-05-26')
req.set_action_name('DescribeInstances')
# 不加的话默认只会查10条数据
req.set_query_params(dict(PageSize=100))

response = json.loads(clt.do_action_with_exception(req),encoding='utf-8')
info_lists = response.get('Instances').get('Instance')

for info_list in info_lists:
    print(info_list.get('InstanceName'))
```