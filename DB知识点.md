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

## ibatis
````
# 两端带上''，防注入
$ 两端不会带上''
````
### selectKey
将insert的数据的主键返回，直接拿到新增数据的主键，以便后续使用。

## SQL
###
+ 分组排序功能
````
ROW_NUMBER() OVER(partition by 分组列 order by 排序列 [|ASC]DESC)
````

## navicate
### 快捷键
* Ctrl + /        ： 添加  注释 - 
* Ctrl + Shift + / : 取消注释 
### 命名结果选项卡
    在查询编辑器的每句 SELECT 语句前添加“-- NAME:tab_name”或“/*NAME:tab_name*/”
 
## REDIS
### 库概念
<p>
对于Redis来说，用命名空间的方式理解Redis提供的db0~db15数据库会更合适，且一个Redis实例不适合存储多个应用程序的数据。比如，我们可以这么做：使用db0数据库存储应用程序在生产环境的数据，用db1数据库存储测试环境的数据。但是，不适合用db0数据库存储应用程序A的数据，用db1存储应用程序B的数据。****不同的应用程序应使用不同的Redis实例。此外，我们不必担心使用过多的Redis实例造成数据库服务压力过大，因为Redis是非常轻量级的，一个空的Redis实例占用的内存只有1MB左右。
</p>