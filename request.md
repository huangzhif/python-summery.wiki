### HttpRequest 对象的方法和属性

| 属性/方法             | 说明                                   | 示例                                |
|-----------------------|----------------------------------------|-------------------------------------|
| request.path          | 完整的路径，不含域名，但是包含前导斜线 | "/hello/"                           |
| request.get_host()    | 主机名（即通常所说的“域名”）           | “127.0.0.1:8000”或“www.example.com” |
| request.get_full_path | 包含查询字符串的路径                   | “/hello?print=true”                 |
| request.is_secure()   | 通过HTTPS访问时为True，否则为FALSE     | True 或 False                       |


建议你编写一个简单的视图，显示 request.META 中的所有信息，以便查阅。下面是个示例：
```
def display_meta(request):
    values = request.META.items()
    html = []
    for k, v in values:
        html.append('<tr><td>%s</td><td>%s</td></tr>' % (k, v))
    return HttpResponse('<table>%s</table>' % '\n'.join(html))
```
查看请求对象中有哪些信息的另一个好办法是仔细分析 Django 的错误页面，里面有很多有用的信息，包括全
部 HTTP 首部和其他请求信息（如 request.path）