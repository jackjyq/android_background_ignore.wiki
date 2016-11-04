批处理编码问题

bat文件只能在ANSI编码下运行
github会自动转码为UTF-8，会导致bat运行乱码，并闪退

但是，bat文件所调用的txt文件，ANSI于UTF-8编码均可正常使用
