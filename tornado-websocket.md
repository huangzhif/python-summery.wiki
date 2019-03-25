## 前端
```
var ws = null;
function init(){
    if("WebSocket" in window){
        // 创建连接
	ws = new WebSocket("ws://" + window.location.host + "/ws");
	ws.onopen = function(evt){
	    // 创建连接后即发送信息
	    ws.send("hello");
	}
		
	ws.onclose = function(){
	    console.info("连接关闭后调用")
	}
	ws.onmessage = function(evt){
	    //获取返回信息
	    console.info(evt.data)
	 }
    }
    else{
	    console.info("your browser doesnt support ws");
	}
}

init();

$(".submit").click(this,function(){
    ws.send("参数");
    ws.onmessage = function(evt){
        console.info(evt.data)
    }
})
```

## 后端
```
class MySSHClient(SSHClient):
    def run(self,command,callback):
        stdin,stdout,stderr = self.exec_command(
            command,bufsize=1			
	)
		
	 stdout_iter = iter(stdout.readline,'')
	 stderr_iter = iter(stderr.readline,'')
		
	 for out ,err in zip_longest(stdout_iter,stderr_iter):
	     if out: callback(out.strip())
	     if err: callback(err.strip())
		
	 return stdin,stdout,stderr

class WebSocketHandler(tornado.websocket.WebSocketHandler):
    def check_origin(self,origin):
    return True
		
    def open(self, *args,**kwargs):
        self.result = self.connect_ssh()
		
    def on_message(self,message):
        # message: 前端发过来的信息
	 if message == 'hello':
	     self.checkConn()
	     return
	 stdin,stdout,stderr = self.ssh.run("命令",self.console)
		
    def on_close(self):
        # 关闭连接
	self.ssh.close()
		
    def console(self,text):
	# 返回信息给前端
	self.write_message(text)
		
    def checkConn(self):
	self.write_message("Connecting...")
	if self.result['e']:
	    self.write_message("Authentication (publickey) successful!")
	else:
	    self.write_message("连接失败：" + str(self.result['msg']))
			
    def connect_ssh(self):
	try:
	    self.ssh = MySSHClient()
	    self.ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
	    self.pkey = paramiko.RSAKey.from_private_key_file("/root/.ssh/id_rsa")
	    paramiko.util.log_to_file('logs/paramiko.log')
	    self.ssh.connect('localhost',22,'root',pkey=self.pkey,timeout=10)
	    self.status = True
	    self.msg = ""
	 except Exception as e:
	    self.status = False
	    self.msg = e
	 return {'e':self.status,'msg':self.msg}
	
```