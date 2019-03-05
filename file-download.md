### 方式1：使用HttpResponse
```
from django.shortcuts import HttpResponse
file = os.path.join('test.py)
if os.path.isfile(file):
    f = open(file)
    data = f.read()
    f.close()
    response = HttpResponse(data, content_type='application/octet-stream')
    response['Content-Disposition'] = 'attachment; filename=%s' % os.path.basename(file)
    return response
```

### 方式2：使用StreamingHttpResponse
```
from django.http import StreamingHttpResponse
    file=open('crm/models.py','rb')
    response =StreamingHttpResponse(file)
    response['Content-Type']='application/octet-stream'
    response['Content-Disposition']='attachment;filename="models.py"'
    return response
```

### 方式3：使用FileResponse
```
from django.http import FileResponse
    file=open('crm/models.py','rb')
    response =FileResponse(file)
    response['Content-Type']='application/octet-stream'
    response['Content-Disposition']='attachment;filename="models.py"'
    return response
```