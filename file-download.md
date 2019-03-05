```
file = os.path.join('test.py)
if os.path.isfile(file):
    f = open(file)
    data = f.read()
    f.close()
    response = HttpResponse(data, content_type='application/octet-stream')
    response['Content-Disposition'] = 'attachment; filename=%s' % os.path.basename(file)
    return response
```