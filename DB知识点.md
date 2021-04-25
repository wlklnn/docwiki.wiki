# Mysql知识点

## 索引类型
* 前缀索引
* 多列索引
* 聚簇索引
* 覆盖索引
* 

### 使用技巧

## 登录超时
 库中表过多时，加载表数据过慢使用
 mysql -hhostname -uusername -ppassword -Pport -A  
 Reading table information for completion of table and column names  
 * skip-name-resolve         跳过DNS反向解析过程.（这样就不能使用主机名连接mysql了，只能使用ip连接）
 * skip-grant-tables           跳过授权表（当mysql登陆密码忘记时的解决办法）
 * skip-networking             跳过TCP/IP连接
 * skip-host-cache             禁用主机名缓存;要想清除主机名缓存，执行FLUSH HOSTS语句或执行mysqladmin flush-hosts命令
 
## 默认身份验证插件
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

## 查看系统参数
```` 
show global variables like '%%';
````

## SQL执行时间
````
set profiling=0;
set profiling=1; -- 在information_schema中建立表PROFILING来记录执行时间
````

## ibatis
````
# 两端带上''，防注入
$ 两端不会带上''
````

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