### history保存条数
```
sed -i 's/^HISTSIZE=1000/HISTSIZE=200/' /etc/profile  
source /etc/profile
```
### find
```
语法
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
### 查看系统版本
* uname -a 查看版本当前操作系统内核信息
* cat /proc/version 查看当前操作系统版本信息
* cat /etc/issue 查看版本当前操作系统发行信息 
* cat /etc/centos-release 查看版本当前操作系统发行信息 
* cat /etc/system-release 查看版本当前操作系统发行信息 

### 输出到黑洞
2 > /dev/null

### 命令行上传现在文件
````
yum install lrzsz -y
rz 上传文件  (Receive ZMODEM)
sz 下载文件  (Send ZMODEM)
-b --binary     binary transfer以二进制方式，默认为文本方式
-e --escape     Escape control characters (Z)对所有控制字符转义
-r --resume     try to resume interrupted file transfer (Z) 中断重传
````
### 统计命令：awk
````
语法
`awk` [选项参数] 'script' var=value file(s)
或
awk [选项参数] -f scriptfile var=value file(s)
grep 'OK' execute.log | awk 'NR==1{sum+=$4}END{print sum}' |less
awk 'BEGIN{sumMem=0;}{sumMem+=$6}END{sumMem=sumMem/1024;print sumMem}'
````

### 压缩命令: tar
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

### ntpdate 时间同步
````
ntp可用服务器地址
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

### grep [[菜鸟教程](https://www.runoob.com/linux/linux-comm-grep.html)]
````
语法
grep [-abcEFGhHilLnqrsvVwxy][-A<显示行数>][-B<显示列数>][-C<显示列数>][-d<进行动作>][-e<范本样式>][-f<范本文件>][--help][范本样式][文件或目录...]
grep -E 'A|B|C' 或 
grep -v 'A\|B\|C' 
grep $'\t'  转义字符
````
````
     参数
    -a 或 --text : 不要忽略二进制的数据。
    -A<显示行数> 或 --after-context=<显示行数> : 除了显示符合范本样式的那一列之外，并显示该行之后的内容。
    -b 或 --byte-offset : 在显示符合样式的那一行之前，标示出该行第一个字符的编号。
    -B<显示行数> 或 --before-context=<显示行数> : 除了显示符合样式的那一行之外，并显示该行之前的内容。
    -c 或 --count : 计算符合样式的列数。
    -C<显示行数> 或 --context=<显示行数>或-<显示行数> : 除了显示符合样式的那一行之外，并显示该行之前后的内容。
    -d <动作> 或 --directories=<动作> : 当指定要查找的是目录而非文件时，必须使用这项参数，否则grep指令将回报信息并停止动作。
    -e<范本样式> 或 --regexp=<范本样式> : 指定字符串做为查找文件内容的样式。
    -E 或 --extended-regexp : 将样式为延伸的正则表达式来使用。
    -f<规则文件> 或 --file=<规则文件> : 指定规则文件，其内容含有一个或多个规则样式，让grep查找符合规则条件的文件内容，格式为每行一个规则样式。
    -F 或 --fixed-regexp : 将样式视为固定字符串的列表。
    -G 或 --basic-regexp : 将样式视为普通的表示法来使用。
    -h 或 --no-filename : 在显示符合样式的那一行之前，不标示该行所属的文件名称。
    -H 或 --with-filename : 在显示符合样式的那一行之前，表示该行所属的文件名称。
    -i 或 --ignore-case : 忽略字符大小写的差别。
    -l 或 --file-with-matches : 列出文件内容符合指定的样式的文件名称。
    -L 或 --files-without-match : 列出文件内容不符合指定的样式的文件名称。
    -n 或 --line-number : 在显示符合样式的那一行之前，标示出该行的列数编号。
    -o 或 --only-matching : 只显示匹配PATTERN 部分。
    -q 或 --quiet或--silent : 不显示任何信息。
    -r 或 --recursive : 此参数的效果和指定"-d recurse"参数相同。
    -s 或 --no-messages : 不显示错误信息。
    -v 或 --invert-match : 显示不包含匹配文本的所有行。
    -V 或 --version : 显示版本信息。
    -w 或 --word-regexp : 只显示全字符合的列。
    -x --line-regexp : 只显示全列符合的列。
    -y : 此参数的效果和指定"-i"参数相同。
````
### less [[菜鸟教程](https://www.runoob.com/linux/linux-comm-less.html)]
````
语法
less [参数] 文件 
或 -E 'A|B|C'
g 第一行
G 最后一行
````
### 参数
    参数说明：
    -b <缓冲区大小> 设置缓冲区的大小
    -e 当文件显示结束后，自动离开
    -f 强迫打开特殊文件，例如外围设备代号、目录和二进制文件
    -g 只标志最后搜索的关键词
    -i 忽略搜索时的大小写
    -m 显示类似more命令的百分比
    -N 显示每行的行号
    -o <文件名> 将less 输出的内容在指定文件中保存起来
    -Q 不使用警告音
    -s 显示连续空行为一行
    -S 行过长时间将超出部分舍弃
    -x <数字> 将"tab"键显示为规定的数字空格
    /字符串：向下搜索"字符串"的功能
    ?字符串：向上搜索"字符串"的功能
    n：重复前一个搜索（与 / 或 ? 有关）
    N：反向重复前一个搜索（与 / 或 ? 有关）
    b 向上翻一页
    d 向后翻半页
    h 显示帮助界面
    Q 退出less 命令
    u 向前滚动半页
    y 向前滚动一行
    空格键 滚动一页
    回车键 滚动一行
    [pagedown]： 向下翻动一页
    [pageup]： 向上翻动一页

### 新建用户
````
groupadd groupname
useradd username -g groupname
passwd username
````

### sed
````
语法
sed [-hnV][-e<script>][-f<script文件>][文本文件]
-i 直接修改文件
````
1. 在最后一行插入 sed -i '$a content'  filePatten
2. sed -i 's/要被取代的字串/新的字串/g' filePatten
3. sed -i '/^匹配字符串$/d' filePatten 删除匹配行

### su 
1. su - root，产生一个登录shell去执行后面的指令。登录 shell 执行的是shell 登录的流程，会执行 /etc/profile，/etc/profile.d/下定义的*.sh都会执行。
2. su root，产生一个非登录交互shell，非登录交互shell，只执行 用户家目录下 .profile等配置文件。

### runuser
runuser -l nexus -c 'nexus restart'

### libxml-devel 
Debian系的才是libxml2-dev，RHEL系的应该是libxml2-devel。

### 下载yum安装包
yum install -y nc --downloadonly 

### 列出OpenSSL支持的加密算法
openssl ciphers -v 
openssl ciphers -v 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE:ECDH:AES:HIGH:!NULL:!aNULL:!MD5:!ADH:!RC4:!3DES'

### cp
````
cp -d 默认copy链接文件是复制链接指向的源文件，-d 复制链接文件本身
cp -L 保存链接所指向的文件
cp -r 是递归，可复制目录
cp -R 仅仅是复制目录
````

### 系统进程数上限
实际的系统进程数上限受到3个配置项的影响：
1. threads-max (/proc/sys/kernel/threads-max)  
    这个值表示物理内存决定的系统进程数上限，fork_init中有：  
    max_threads = mempages / (THREAD_SIZE/PAGE_SIZE) / 8
2. pid_max (/proc/sys/kernel/pid_max)  
    这个值表示进程ID的上限。为了兼容旧版，默认为32768(即两个字节)。
    echo 4194303 > /proc/sys/kernel/pid_max
3. RLIMIT_NPROC (ulimit -u 或者 getrlimit)  
    这个值表示单个用户允许的最大进程数上限。系统默认为threads-max的一半：
    init_task.rlim[RLIMIT_NPROC].rlim_cur = max_threads/2;


### ipcs
    多进程间通信常用的技术手段包括共享内存、消息队列、信号量等等，Linux系统下自带的ipcs命令是一个极好的工具，可以帮助我们查看当前系统下以上三项的使用情况，从而利于定位多进程通信中出现的通信问题

### sha256sum Checksum
````
# 生成sha256文件校验文件
sha256sum 文件名 > 文件名.sha256sum

# 使用sha256sum校验文件一致性
sha256sum -c 文件名.sha256sum
文件名: OK

# 直接使用哈希值 中间为2个空格
echo "sha256哈希值  文件名" | sha256sum --check
文件名: OK
````

### jobs
````
# 查看任务，返回任务编号n和进程号
jobs
# 将编号为n的任务转后台运行
bg %n 
# 将编号为n的任务转前台运行
fg %n
# 挂起当前任务
ctrl+z
# 结束当前任务
ctrl+c
````

### rsync
````
rsync -avz --port 27668 SLE-12-SP5-Server-DVD-x86_64-GM-DVD1.iso root@101.201.57.21:/root/
````

### hdparm
````
测算硬盘速度
hdparm -t /dev/vda1
/dev/vda1:
 Timing buffered disk reads: 326 MB in  3.01 seconds = 108.27 MB/sec
````

### systemd
````
systemctl status mysqld（查看系统线程限制）
# Tasks: 353 (limit: 65535)
# 编辑 /etc/systemd/system.conf,修改DefaultTasksMax默认为512
systemctl daemon-reload

systemctl show --property DefaultTasksMax
systemctl status mysqld.service |grep -e Tasks
ps -xH|grep tomcat |wc -l
ps u |awk 'BEGIN{sumMem=0;}{sumMem+=$6}END{sumMem=sumMem/1024;print sumMem}'
````
### sshd
````
# 打开sshd_config配置文件
vi /etc/ssh/sshd_config 
# 输入/UseDNS找到该配置项位置 
# 修改UseDNS yes 为 no 
UseDNS no
# 保存退出后重启sshd
systemctl restart sshd
````

### systemctl cat sshd
````
查看服务启动配置
````

### 获取当前文件目录
````
$(cd $(dirname $0); pwd)

$0会获取当前执行的文件名称
dirname会返回文件所在目录的名称
pwd会返回完整路径
````

### 附带结果头 
````
ss -tln | head -1;ss -tna|grep 7890
````

### /var/run 与 /run
```
/run 目录是一个临时文件系统, 存储是启动以来的信息.当系统重启时，这个目录下的文件应该被删掉或清除.如果你的系统上有/var/run目录，应该让它指向run.
```

### VIM替换
````
:%s/dev/prod/g 替换所有行 
```` 

### 升级
+ yum -y update 升级所有包同时也升级软件和系统内核
+ yum -y upgrade 只升级所有包，不升级软件和系统内核

### top
````
+ VIRT 进程使用的虚拟内存总量，单位kb。VIRT=SWAP+RES
+ SWAP 进程使用的虚拟内存中，被换出的大小，单位kb。 
+ RES 进程使用的、未被换出的物理内存大小，单位kb
+ SHR 共享内存大小，单位kb
````

### 排序
````
ls -lrt 按时间升序排序
````

### curl
````
curl -H "Content-Type: application/json" -X POST -d '{"startDate":"2021-12-03","endDate":"2021-12-03"}' "http://127.0.0.1:10006/trans/task/remove"
````

### systemd
````
systemd有系统和用户区分：
系统（/user/lib/systemd/system/）
用户（/etc/lib/systemd/user/）
````

### 查看公网IP
````
curl ifconfig.co
curl icanhazip.com
curl cip.cc
curl ip.sb
````

### 释放缓存
````
echo 3 > /proc/sys/vm/drop_caches
````

### 合并文件内容
````
find ./ *.html |xargs cat >> code.txt
````