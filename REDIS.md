## REDIS
### 库概念
<p>
对于Redis来说，用命名空间的方式理解Redis提供的db0~db15数据库会更合适，且一个Redis实例不适合存储多个应用程序的数据。比如，我们可以这么做：使用db0数据库存储应用程序在生产环境的数据，用db1数据库存储测试环境的数据。但是，不适合用db0数据库存储应用程序A的数据，用db1存储应用程序B的数据。****不同的应用程序应使用不同的Redis实例。此外，我们不必担心使用过多的Redis实例造成数据库服务压力过大，因为Redis是非常轻量级的，一个空的Redis实例占用的内存只有1MB左右。
</p>

### 部署 CLUSTER DOCKER/NAT support
cluster-announce-ip 公网ip
cluster-announce-bus-port Redis总线端口，用于与其它节点通信
````
cluster-announce-ip 10.1.1.5
cluster-announce-port 6379
cluster-announce-bus-port 6380
````

### 集群命令
````
redis-cli -c -a [CLUSTER_AUTH] --cluster call [CLUSTER_IP:CLUSTER_POPRT] keys \*
````
### expire命令
redis仅提供

### AOF && RDB
```
config set appendfsync no 
config set save ""

Save 900 1
Save 300 10    
Save 60 10000  

# 查看RDB是否关闭
config get save
# 查看AOF是否关闭
config get appendfsync
````

### INFO
````
INFO command
    > server : 一般Redis服务器信息
    > clients : 已连接客户端信息
    > memory : 内存信息
    > persistence : RDB 和 AOF 的相关信息
    > stats : 一般统计信息
    > replication : 主/从复制信息
    > cpu : CPU 计算量统计信息
    > commandstats : Redis 命令统计信息
    > cluster : Redis 集群信息
    > keyspace : 数据库相关的统计信息
````

### 6379端口16379
````
Redis群集节点都需要打开两个TCP连接。
> 用于为客户端提供服务的普通Redis TCP端口，例如6379，
> 加上通过向数据端口添加10000获得的端口，因此示例中为16379。

高端口用于集群总线，即使用二进制协议的节点到节点通信通道。
节点使用群集总线进行故障检测，配置更新，故障转移授权等。
客户端永远不应尝试与群集总线端口通信，但始终使用正常的Redis命令端口
命令端口和集群总线端口偏移是固定的，始终为10000。
```` 

### 慢日志
````
# 停止慢日志 0：停止；1：启动。
SET GLOBAL SLOW_QUERY_LOG=0;
# 获取最新几条慢日志
SLOWLOG GET N
# 重置慢日志
SLOWLOG RESET
# 获取慢日志长度
SLOWLOG LEN 
# 慢日志时间 默认10ms 单位微妙
CONFIG  SET  slowlog-log-slower-than  num
# 最大日志数 默认128
CONFIG  SET  slowlog-max-len  num 
1: 慢查询唯一标识（每个慢查询实体的ID都是唯一的，而且不会被重新设置，只会在redis重启后才会被重置）；
2: 处理完命令后的，Unix 时间戳；
3: 执行命令所需要的时间，单位微秒；
4: 命令的参数列表，是个数组类型；
5: 发起请求的客户端IP和端口；
6: 客户端的名称（通过client setname client1 设置的客户端的名称）。
````

### 最大内存设置
````
不设置maxmemory或者设置为0
64位系统不限制内存、32位系统最多使用3GB内存

没有带单位尾巴的为字节数，以B结尾的表示相应的大小。
但需要注意KB和K、MB和M、GB和G是不同的，如1K表示1000字节，而1KB则为1024字节。
maxmemory 1048576   1048576B
maxmemory 1048576B  1048576B
maxmemory 1000KB    1024000B 
maxmemory 1000K     1000000B
maxmemory 100MB     100048576B
maxmemory 100M      100000000B
maxmemory 1GB       1073741824‬B
maxmemory 1G        1000000000B
````

### 重置日志文件


### INFO
````
info commandstats 查看命令执行了多少次，执行命令所耗费的毫秒数(每个命令的总时间和平均时间)查看命令执行了多少次，执行命令所耗费的毫秒数(每个命令的总时间和平均时间)
    calls: 次数
    usec: 总时间
    usec_per_call:平均时间
````

### 查看大键
redis-cli -a 'authKey' --bigkeys
memory usage phone_change_oper
UNLINK key [key ...]

### 官方网站
[https://redis.io]("https://redis.io/") 