## Connecor
### Transport Connector
````
transport Connector负责client和broker的连接，称为client-to-broker communication；
````

### Network Connector 
````
Network Connector负责broker和broker之间的连接，称为broker-to-broker
````

### 队列长度
````
获取队列长度只能通过JMX方式。
````

### 配置固定rmi端口
````
1、配置 <managementContext createConnector="true" connectorPort="1099" rmiServerPort="11099"/>
2、访问 service:jmx:rmi://172.27.6.74:11099/jndi/rmi://hlsmsMqCore:1099/jmxrmi
````