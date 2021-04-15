# Servlet
## web.xml配置
### load-on-startup
````
在web应用程序启动时就进行加载，即调用其init()方法。
值越小优先级越高,值没有或为负值时被请求时再加载，
````