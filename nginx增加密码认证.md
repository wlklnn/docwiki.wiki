# htpasswd
htpasswd是apache的一个模块，所有需要先安装apache服务。安装httpd。
## 语法
> htpasswd [ -c ]  [ -m ]  [ -D ]  passwdfile username  
> htpasswd -b [ -c ]  [ -m | -d | -p | -s ] [ -D ]  passwdfile username password  
> htpasswd -n [ -m | -d | -s | -p ]  username  
> htpasswd -nb [ -m | -d | -s | -p ]  username  password 
> - -c  创建一个新的加密密码文件
> - -n  不更新文件，显示结果
> - -m  使用MD5加密密码
> - -d  使用CRYPT加密密码（默认）
> - -p  不加密密码
> - -s  使用SHA加密密码
> - -b  直接在命令行输入密码，而不是提示后再输入密码
> - -D  删除用户 

# nginx
```
auth_basic "Restricted Access";  
auth_basic_user_file ./conf/password/htpasswd.users; // htpasswd生成的密码文件路径
```
