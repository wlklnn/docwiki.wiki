# htpasswd
htpasswd是apache的一个模块，所有需要先安装apache服务。安装httpd。
## 语法
> htpasswd [ -c ]  [ -m ]  [ -D ]  passwdfile username  
> htpasswd  -b  [ -c ]  [ -m | -d | -p | -s ] [ -D ]  passwdfile  username  password  
> htpasswd -n  [ -m | -d | -s | -p ]  username  
> htpasswd -nb  [ -m | -d | -s | -p ]  username  password  

# nginx
````
auth_basic "Restricted Access";  
auth_basic_user_file ./conf/password/htpasswd.users; // htpasswd生成的密码文件路径
````
