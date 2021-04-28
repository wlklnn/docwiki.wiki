## history保存条数
```
sed -i 's/^HISTSIZE=1000/HISTSIZE=200/' /etc/profile  
source /etc/profile
```
## find
### 语法
```
find   path   -option   [   -print ]   [ -exec   -ok   command ]   {} \;
参数说明 :
find 根据下列规则判断 path 和 expression，在命令列上第一个 - ( ) , ! 之前的部份为 path，之后的是 expression。如果 path 是空字串则使用目前路径，如果 expression 是空字串则使用 -print 为预设 expression。
expression 中可使用的选项有二三十个之多，在此只介绍最常用的部份。
-mount, -xdev : 只检查和指定目录在同一个文件系统下的文件，避免列出其它文件系统中的文件
-amin n : 在过去 n 分钟内被读取过
-anewer file : 比文件 file 更晚被读取过的文件
-atime n : 在过去n天内被读取过的文件
-cmin n : 在过去 n 分钟内被修改过
-cnewer file :比文件 file 更新的文件
-ctime n : 在过去n天内被修改过的文件
-empty : 空的文件-gid n or -group name : gid 是 n 或是 group 名称是 name
-ipath p, -path p : 路径名称符合 p 的文件，ipath 会忽略大小写
-name name, -iname name : 文件名称符合 name 的文件。iname 会忽略大小写
-size n : 文件大小 是 n 单位，b 代表 512 位元组的区块，c 表示字元数，k 表示 kilo bytes，w 是二个位元组。
-type c : 文件类型是 c 的文件。
d: 目录
c: 字型装置文件
b: 区块装置文件
p: 具名贮列
f: 一般文件
l: 符号连结
s: socket
-pid n : process id 是 n 的文件
你可以使用 ( ) 将运算式分隔，并使用下列运算。
exp1 -and exp2
! expr
-not expr
exp1 -or exp2
exp1, exp2
````
## 查看系统版本
* cat /proc/version 查看当前操作系统版本信息
* uname -a 查看版本当前操作系统内核信息
* cat /etc/issue 查看版本当前操作系统发行信息 
* cat /etc/centos-release 查看版本当前操作系统发行信息 

## 输出到黑洞
2 > /dev/null

## 命令行上传现在文件
````
yum install lrzsz -y
rz 上传文件  (Receive ZMODEM)
sz 下载文件  (Send ZMODEM)
````
## 统计命令：awk
````
语法
awk [选项参数] 'script' var=value file(s)
或
awk [选项参数] -f scriptfile var=value file(s)
````

## 压缩命令: tar
````
语法
tar [选项] 文件
tar -zcvf file 压缩
tar -zxvf file 解压缩
````
### 参数说明
序号	选项	说明
* -c	创建存档文件，与-x相斥（create）
* -t	列出档案文件的文件列表
* -x	解包存档文件，与-c相斥
* -A	合并存档文件
* -d	比较存档文件与源文件
* -r	追加文件到存档文件末尾
* -u	更新存档文件
* -f	指定存档文件，与其它选项同时使用时，必须在最后
* -v	显示详细处理信息
* -C	转到指定目录，常用于解开存档文件到指定目录
* -j	调用bzip2程序
* -z	调用gzip程序

## ntpdate 时间同步
### ntp可用服务器地址
````
ntp.sjtu.edu.cn 上海交通大学网络中心NTP服务器地址
s1a.time.edu.cn 北京邮电大学
s1b.time.edu.cn 清华大学
s1c.time.edu.cn 北京大学
s2m.time.edu.cn 北京大学
s1d.time.edu.cn 东南大学
s1e.time.edu.cn 清华大学
s2a.time.edu.cn 清华大学
s2b.time.edu.cn 清华大学
s2c.time.edu.cn 北京邮电大学
s2d.time.edu.cn 西南地区网络中心
s2e.time.edu.cn 西北地区网络中心
s2f.time.edu.cn 东北地区网络中心
s2g.time.edu.cn 华东南地区网络中心
s2h.time.edu.cn 四川大学网络管理中心
s2j.time.edu.cn 大连理工大学网络中心
s2k.time.edu.cn CERNET桂林主节点
````