```
parse.add_argument('pkg',help='help')
// 这是最基础的参数格式，如果是这样的格式，说明pkg是一个必须的参数，如果不加入这样的参数，则会报错

import argparse //导入命令行解析的库文件
parse = argparse.ArgumentParser(description="test!") //为了别人执行代码的时候用 --help看出来怎么使用这些代码

parse.add_argument('needornot',help='needornot',nargs='?')
// 如果不加上最后一个参数nargs,则执行代码的时候必须加上这个参数，如果有nargs 说明这个参数可带可不带
```