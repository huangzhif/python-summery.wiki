url = url

r = requests.get(url, auth=(account.get('key'),account.get('secret_key')))

r.json()

网上关于Rancher API的信息相对较少，甚至还比不上官网上的文档，虽然是英文版，但好在调用还算容易

https://rancher.com/docs/rancher/v1.6/en/api/v2-beta/

所有的API调用可登录Rancher后在API页面点击所属端点进行查看

查看所有环境：http://127.0.0.1:80/v1/projects

查看某环境下的所有应用：http://127.0.0.1:80/v1/projects/{PROJECT_ID}/stacks

查看某应用下的某一服务：http://127.0.0.1:80/v1/projects/{PROJECT_ID}/services/{stack_id}

查看容器：http://127.0.0.1:80/v1/projects/{PROJECT_ID}/containers

# 系统升级：

## 首先进行更新操作：
import requests,json
url = 'http://127.0.0.1:80/v1/projects/{PROJECT_ID}/services/{service_id}/?action=update'
r = requests.get(url,auth=('key','secret key'))