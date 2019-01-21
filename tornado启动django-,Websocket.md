## 实时获取消息
1、前端轮询：有数据立即回复，没数据就回复没数据
2、长轮询：没有数据改变时不做任何响应

## Tornado 的WebSocket 模块
1、WebSocketHandle 处理通信  
2、open() 当一个WebSocket链接建立后被调用  
3、on_message() 当客户端发送消息过来时调用  
4、on_close() 当WebSocket链接关闭后调用  
5、write_message(message,binary=False) 主动向客户端发送message消息，message可以是字符串或者字典（自动转为json字符串）。    
 如果binary是False, 则message会以UTF-8编码发送。如果是True，可以发送二进制模式，字节码。  
6、close() 关闭Websocket链接  
7、check_origin(origin) 判断源origin, 对于符合条件的请求源允许连接  

```
import os
import sys

from tornado.options import options, define, parse_command_line
import django.core.handlers.wsgi
from django.core.wsgi import get_wsgi_application
import tornado.httpserver
import tornado.ioloop
import tornado.web
import tornado.wsgi

sys.path.append(os.path.dirname(os.path.abspath(__file__)))
os.environ['DJANGO_SETTINGS_MODULE'] = "mysite.settings"

define('port', type=int, default=8000)


def main():
    parse_command_line()
    wsgi_app = tornado.wsgi.WSGIContainer(get_wsgi_application())

    tornado_app = tornado.web.Application(
        [
            ('.*', tornado.web.FallbackHandler, dict(fallback=wsgi_app)),
        ]
    )
    server = tornado.httpserver.HTTPServer(tornado_app)
    # server.listen(options.port)
    server.bind(8000)
    server.start(0)
    tornado.ioloop.IOLoop.instance().start()


if __name__ == '__main__':
    main()
```