Welcome to the summary wiki! 如果rc.json().get('XXX')可能为NoneType, 直接计算长度会报错， 故先判断类型

if not rc.json().get('XXX')

else

len(rc.json().get('XXX'))