## Mysql知识点
### 索引类型
* 前缀索引
* 多列索引
* 聚簇索引
* 覆盖索引
### 定义变量
mysql用户变量，mysql中用户变量不用提前申明，在用的时候直接用“@变量名”使用就可以了。
* set @age=19;
* set @age:=20;

### 登录超时
 库中表过多时，加载表数据过慢使用
 mysql -hhostname -uusername -ppassword -Pport -A  
 Reading table information for completion of table and column names  
 * skip-name-resolve         跳过DNS反向解析过程.（这样就不能使用主机名连接mysql了，只能使用ip连接）
 * skip-grant-tables           跳过授权表（当mysql登陆密码忘记时的解决办法）
 * skip-networking             跳过TCP/IP连接
 * skip-host-cache             禁用主机名缓存;要想清除主机名缓存，执行FLUSH HOSTS语句或执行mysqladmin flush-hosts命令
 
### 默认身份验证插件
 * mysql_native_password
 * caching_sha2_password
 * sha256_password
````
8.X版本弃用GrANT方法创建用户，需先创建用户再赋予权限
8.X版本弃用password方法
caching_sha2_password为8.0的默认密码规则，使用com.mysql.cj.jdbc.Driver(mysql-connector-java 6特性)连接
com.mysql.jdbc.Driver和mysql-connector-java 5一起用。
com.mysql.cj.jdbc.Driver和mysql-connector-java 6 一起用。
````
### 查看系统参数
```` 
show global variables like '%%';
GROUP BY设置 show variables like '%sql_mode%'; ONLY_FULL_GROUP_BY
````
### SQL执行时间
````
set profiling=0;
set profiling=1; -- 在information_schema中建立表PROFILING来记录执行时间
````
### MYSQL自增主键机制
* 自增信息在表状态中
* 自增步长信息
    ````
    SHOW VARIABLES LIKE 'auto_inc%';
    SET @@auto_increment_increment = 10;
  ````
* 更新当前自增值（取当前ID与更新值中较大值）
    ````
  ALTER TABLE t_company_info auto_increment = 0;
  ````
### 查看表状态
SHOW TABLE STATUS LIKE 'table_name';
SHOW CREATE TABLE table_name;
DESC table_name;

### UNION / UNION ALL
1. UNION ALL 将SELECT语句结果求并集
2. UNION对UNION ALL的结果去重
  
### 8.0与5.7版本差异
1. explicit_defaults_for_timestamp
    ````
    5.7 默认为off,8.0默认为on
    explicit_defaults_for_timestamp=off，数据行更新时，timestamp类型字段更新为当前时间；
    8.0新增SET PERSIST max_connection = 500; mysql/data/mysqld-auto.cnf 
    ````
### 编码 utf8/utf8mb4(utf8 most bytes 4)
MySQL 5.5.3之后增加了utfmb4字符编码，utf8mb4是utf8的超集并完全兼容utf8，能够用四个字节存储更多的字符。
1. utf8mb4_general_ci

### 变量使用   
````
@是用户变量，@@是系统变量，GLOBAL系统变量。
设置一个GLOBAL变量的值
SET GLOBAL sort_buffer_size=value;
SET @@global.sort_buffer_size=value;

设置一个SESSION变量的
SET SESSION sort_buffer_size=value;
SET @@session.sort_buffer_size=value;
SET sort_buffer_size=value;
````
### 时区
````
GMT：Greenwich Mean Time
    格林威治标准时间 ; 英国伦敦格林威治定为0°经线开始的地方，地球每15°经度 被分为一个时区，共分为24个时区，相邻时区相差一小时；
UTC Coordinated Universal Time
    协调世界时，又称世界统一时间，世界标准时间，国际协调时间，简称UTC。
DST: Daylight Saving Time
    夏季节约时间，即夏令时；是为了利用夏天充足的光照而将时间调早一个小时
CST:
    四个不同时区的缩写：    
    Central Standard Time (USA) UT-6:00 美国标准时间
    Central Standard Time (Australia) UT+9:30 澳大利亚标准时间
    China Standard Time UT+8:00 中国标准时间
    Cuba Standard Time UT-4:00 古巴标准时间

show variables like '%time_zone%';
默认时区是CST
````
#### zeroDateTimeBehavior
````
exception：默认值，即抛出SQL state [S1009]. Cannot convert value....的异常；
convertToNull：将日期转换成NULL值；
round：替换成最近的日期即0001-01-01；
````
### serverTimezone

## ibatis
iBATIS一词来源于“internet”和“abatis”的组合，是一个由Clinton Begin在2001年发起的开放源代码项目。
### #与$
````
# 是传入mysql进行预编译，两端带上''，防注入
$ 在程序语言中已经完成编译，两端不会带上''
````
### selectKey
将insert的数据的主键返回，直接拿到新增数据的主键，以便后续使用。
### preparedStatement与Statement
preparedStatement进行了预编译，比Statement更快

## SQL
###
+ 分组排序功能
````
ROW_NUMBER() OVER(partition by 分组列 order by 排序列 [|ASC]DESC)
````

### 线程数
````
show status like  'Threads%';
Threads_connected ：这个数值指的是打开的连接数.
Threads_running ：这个数值指的是激活的连接数，这个数值一般远低于connected数值.
Threads_created ：表示创建过的线程数
/run/systemd/generator.late/mysqld.service
SET GLOBAL  max_connections = 2000;

show global variables like '%connections%';
max_connections 就是整个MySQL实例的最大连接数限制
max_user_connections 是单个用户的最大连接数，这里未指明是哪个用户，是任意一个用户。
0表示不限制用户资源

show status like 'Thread%';
show variables like 'Thread%';
show status like '%connect%';
show variables like '%connections%';
SHOW PROCESSLIST;
SELECT * FROM information_schema.PROCESSLIST WHERE db = 'qxt_user' ORDER BY TIME DESC ;
show variables like '%timeout%';
````

# 查看当前被锁表
````
SHOW OPEN TABLES WHERE in_use > 0;
````

# 查看当前执行事务
````
SELECT * FROM information_schema.innodb_trx ;
````

### 慢日志分析 
````
# 取出使用最多的10条慢查询
mysqldumpslow -s c -t 10 /var/run/mysqld/mysqld-slow.log
  -s ORDER     what to sort by (al, at, ar, c, l, r, t), 'at' is default
                al: average lock time
                ar: average rows sent
                at: average query time
                 c: count
                 l: lock time
                 r: rows sent
                 t: query time 
````

## navicate
### 快捷键
* Ctrl + /        ： 添加  注释 - 
* Ctrl + Shift + / : 取消注释 
### 命名结果选项卡
````
在查询编辑器的每句 SELECT 语句前添加“-- NAME:tab_name”或“/*NAME:tab_name*/”
````

### 从库配置
````
 # 关闭IO线程
stop slave IO_THREAD;
 # 恢复从库IO线程
start slave IO_THREAD;
 # 将复制IO写入binlog
log-slave-updates[={OFF|ON}]
````

### 查看数据库引擎信息
````
SHOW ENGINE INNODB STATUS \G;
````

### 内存分配
````
当缓冲池大小大于1G时，将innodb_buffer_pool_instances设置大于1的值可以提高服务器的可扩展性。
innodb_buffer_pool_size = innodb_buffer_pool_instances * Buffer pool size
````

### 查看是否存在从库
select * from information_schema.processlist as p where p.command = 'Binlog Dump'; 

### 关闭更新安全模式
SET SQL_SAFE_UPDATES = 0;