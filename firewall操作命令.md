# NAT
## 开启 NAT 转发
`firewall-cmd --permanent --zone=public --add-masquerade`
## 检查是否允许 NAT 转发
`firewall-cmd --query-masquerade`
## 禁止防火墙 NAT 转发
`firewall-cmd --remove-masquerade`
  

# 修改网卡的zone
`firewall-cmd --permanent --zone=external --change-interface=ens33(出口网卡)`

# 端口操作
## 开放端口
````
sudo firewall-cmd --add-port=53/udp --permanent --zone=public
sudo firewall-cmd --add-port=53/udp --add-port=80/tcp --add-port=443/tcp --add-port=500/udp --add-port=4500/udp --add-port=1701/udp  --add-port=22/tcp --permanent --zone=public
````

## 关闭端口
`sudo firewall-cmd --remove-port=53/udp --permanent --zone=public`

# 重新加载配置
`firewall-cmd --reload`

# 查看当前开放端口
`firewall-cmd --list-ports`
# 查看当前配置
`firewall-cmd --list-all`

# 配置文件
firewalld默认配置文件有两个：/usr/lib/firewalld/ （系统配置，尽量不要修改）和 /etc/firewalld/ （用户配置地址）
