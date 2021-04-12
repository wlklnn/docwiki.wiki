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
 