
[手册](http://nginx.org/en/docs/http/ngx_http_rewrite_module.html#return)
# return 
 Syntax:	
> * return code [text];
> * return code URL;
> * return URL;

`return 301 https://$host$request_uri;`

# rewrite
 Syntax:
	
> * rewrite regex replacement [flag];`

`rewrite ^(.*)$ https://$host permanent;`

# 区别
* return 指令简单高效，建议尽量使用 return，而不是 rewrite。