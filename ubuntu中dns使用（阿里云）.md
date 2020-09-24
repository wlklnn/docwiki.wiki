# 软连接
默认/etc/resolv.conf -> ../run/resolvconf/resolv.conf，由resolvconf创建。

127.0.0.53是本机的systemd-resolved服务，本机的所有dns请求均应提交至该监听端口，这样才会在解析错误时输出日志到/var/log/syslog中。

/etc/systemd/resolved.conf是systemd-resolved启动时加载配置的文件，/run/systemd/resolve/resolv.conf是systemd-resolved当前正在使用的配置文件。

# 阿里云DNS服务器
内网专有网络DNS服务器 100.100.2.136 100.100.2.138

公网DNS服务器 223.5.5.5 223.6.6.6

# 抓包记录
719	2020-09-24 03:49:49.929978	172.16.0.21	8.8.8.8	DNS	94	Standard query 0xb6aa A ntp1.cloud.aliyuncs.com OPT

721	2020-09-24 03:49:49.982134	8.8.8.8	172.16.0.21	DNS	173	Standard query response 0x3865 No such name A ntp1.cloud.aliyuncs.com SOA hidden-master.aliyun.com OPT
