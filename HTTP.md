# HTTP
## HTTP1.0 3个方法
* GET
* POST
* HEAD

## HTTP1.1 9个基本方法
* GET
* PUT
* PATCH
* POST
* OPTIONS
* TRACE
* DELETE
* HEAD
* CONNECT

## 请求头Accept-Ranges
````
如果存在Accept-Ranges标题，浏览器可能会尝试恢复中断的下载，而不是从头再次开始。
````
### 指令
````
none 没有范围单位被支持，这使得它的标题相当于它自己的缺席，因此很少使用，尽管一些浏览器，如 IE9 ，它被用来禁用或删除下载管理器中的暂停按钮。
bytes 范围的单位是字节。
````