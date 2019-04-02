# 服务器
```
from openstack import connection

project_id = 'XXX'
domain = 'XXX'
region = 'XXX'
ak = 'XXX'
sk = 'xxx'

conn = connection.Connection(project_id = project_id,
                             domain = domain,
                             region = region,
                             ak = ak,
                             sk = sk)

servers = conn.computer.servers()
for server in servers:
    print(server.name)
```