## WINDOS命令
### nslookup DNS解析
```
用法:
   nslookup [-opt ...]             # 使用默认服务器的交互模式
   nslookup [-opt ...] - server    # 使用 "server" 的交互模式
   nslookup [-opt ...] host        # 仅查找使用默认服务器的 "host"
   nslookup [-opt ...] host server # 仅查找使用 "server" 的 "host"
   nslookup -q=TXT _acme-challenge.aoyao.top
````

### netstat -ano | findstr "XXX"
查看监听端口

### 查看本网域主机IP1 
arp -a

### 命令
````
    echo是显示当前ECHO设置状态；
    echo.输出空行，即相当于输入一个回车。
````
### copy
````
语法
    copy [/d] [/v] [/n] [/y | /-y] [/z] [/a | /b] <source> [/a | /b] [+<source> [/a | /b] [+ ...]] [<destination> [/a | /b]]
````
### office认证密钥
````
# 查看密钥信息
cscript "C:\Program Files\Microsoft Office\Office16\OSPP.VBS" /dstatus
# 删除密钥
cscript "C:\Program Files\Microsoft Office\Office16\OSPP.VBS" /unpkey:Last 5 characters of installed product key
````
### 密钥
````
slmgr.vbs -xpr 查看过期时间
````

### 相关链接
[windows命令地址](https://docs.microsoft.com/zh-cn/windows-server/administration/windows-commands/windows-commands)
