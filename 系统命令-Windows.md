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

### 认证配置
````
Win+R输入：msconfig 打开系统配置
点击”服务”标签卡，勾选”隐藏所有的 Microsoft 服务”，然后点击全部禁用（若您启用了指纹识别功能，请不要关闭相关服务）
点击”启动”标签卡, 点击”打开任务管理器”，然后禁用全部启动项并确定
重启设备。
````
### windows update
````
net Start wuauserv
net start cryptSvc
net Start bits
net start msiserver
  
扫描 Windows 映像文件中损坏的部分
  DISM /Online /Cleanup-Image /Scanhealth
扫描 Windows 映像文件中损坏的部分, 并在扫描到错误之后会自动尝试进行修复
  DISM /Online /Cleanup-Image /CheckHealth
如果还是不行的问题，可能需要您尝试通过Windows 11的系统镜像文件来实现版本的升级了：
  https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewiso
````

### 查看电池健康度
````
powercfg /batteryreport
````

### 相关链接
[windows命令地址](https://docs.microsoft.com/zh-cn/windows-server/administration/windows-commands/windows-commands)
