
[手册](http://nginx.org/en/docs/http/ngx_http_rewrite_module.html#return)
# return 
 Syntax:	
> * return code [text];
> * return code URL;
> * return URL;

`return 301 https://$host$request_uri;`

# rewrite
 Syntax:	
> * rewrite regex replacement [flag];

flag

* last
>    stops processing the current set of ngx_http_rewrite_module directives and starts a search for a new location matching the changed URI;
* break
>    stops processing the current set of ngx_http_rewrite_module directives as with the break directive;
* redirect
>    returns a temporary redirect with the 302 code; used if a replacement string does not start with “http://”, “https://”, or “$scheme”;
* permanent
>    returns a permanent redirect with the 301 code.

`rewrite ^(.*)$ https://$host permanent;`

# 区别
* return 指令简单高效，建议尽量使用 return，而不是 rewrite。