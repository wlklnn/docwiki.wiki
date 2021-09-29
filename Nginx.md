## 重定向
[手册](http://nginx.org/en/docs/http/ngx_http_rewrite_module.html#return)
### return
功能
> * 停止处理请求，直接返回响应码或重定向到其他URL
> * 执行return指令后，location中后续指令将不会被执行
 
语法
> * return code [text];  
> * return code URL;  
> * return URL;

`return 301 https://$host$request_uri;`  
### rewrite
功能
> * 根据匹配的正则表达式，重写URL。

语法
> * rewrite regex replacement [flag];  

flag  
> * last  
    停止处理当前的 ngx_http_rewrite_module 指令集，并开始对匹配更改后的 URI 的新 location 进行搜索（再从 server 走一遍匹配流程）。此时对于当前 server 或 > location 上下文，不再处理 ngx_http_rewrite_module 重写模块的指令。
> * break  
    停止处理当前的 ngx_http_rewrite_module 指令集。
> * redirect  
    返回包含 302 代码的临时重定向，在替换字符串不以“http://”，“https://”或“$scheme”开头时使用。
> * permanent  
    返回包含 301 代码的永久重定向。

`rewrite ^(.*)$ https://$host permanent;`

### 区别
* return 指令简单高效，建议尽量使用 return，而不是 rewrite。
* rewrite 指令只能返回代码 301 或 302。要返回其他代码，需要在 rewrite 指令后面包含 return 指令。
* rewrite 指令不一定会暂停 NGINX 对请求的处理，因为它不一定会发送重定向到客户端。除非明确指出（使用 flag 或 URL 的语法）你希望 NGINX 停止处理或发送重定向，否则它将在整个配置中运行，查找在重写模块中定义的指令（break、if、return、rewrite 和 set），并按顺序处理。如果重写的 URL 与 Rewrite 模块中的后续指令匹配，NGINX 会对重写的 URL 执行指定的操作（通常会重新写入）。

## 增加密码认证
### htpasswd
htpasswd是apache的一个模块，所有需要先安装apache的httpd服务s。  
语法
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

### Nginx配置
```
auth_basic "Restricted Access";  
auth_basic_user_file ./conf/password/htpasswd.users; // htpasswd生成的密码文件路径
```

### Nginx轮询
````
nginx默认的健康监测机制为被动检测
max_fails 2
fail_timeout 10
每10s内如果失效次数到达2次，则任务后端服务不可用，判定为不可用，会将其从后端列表中摘除，10s再次加入后端服务器列表
nginx_upstream_check_module模块，就可以主动进行心跳检测了。
````
> 1. 轮询（默认）
> 1. weight（几率查询，weight越大, 负载的权重就越大）
> 1. ip_hash（按照访问ip的hash结果进行固定访问）
> 1. fair（根据页面大小、加载时间长短智能的进行负载均衡）
> 1. url_hash（默认），按访问url的hash结果来分配请求


### 增加密码认证
````
yum install httpd-tools
htpasswd -c -b htpasswd.users test 123456

server {
        ···

        location / {
                ···
                auth_basic "Restricted Access";
                auth_basic_user_file /usr/local/nginx/conf/password/htpasswd.users;
                ···
        }
}
````