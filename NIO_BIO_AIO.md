# BIO(Blocking I/O 同步阻塞I/O模式)
## 传统 BIO
一个链路需要一个线程，由一个独立的Acceptor线程负责监听客户端的连接。一般通过在 while(true) 循环中调用 accept() 方法等待客户端连接的方式监听请求，请求一旦接收到一个连接请求，就可以建立通信套接字在这个通信套接字上进行读写操作。  
**BIO 通信模型**要同时处理多个客户端请求，就必须使用多线程（主要原因是`socket.accept()`、`socket.read()`、`socket.write()` 涉及的三个主要函数都是同步阻塞的）。
## 伪异步 IO
通过一个线程池来处理多个客户端的请求接入，形成客户端个数M：线程池最大线程数N的比例关系，其中M可以远远大于N.通过线程池可以灵活地调配线程资源，设置线程的最大值，防止由于海量并发接入导致线程耗尽。  
采用线程池和任务队列可以实现一种叫做伪异步的 I/O 通信框架，它的模型图如上图所示。当有新的客户端接入时，将客户端的 Socket 封装成一个Task（该任务实现java.lang.Runnable接口）投递到后端的线程池中进行处理，JDK 的线程池维护一个消息队列和 N 个活跃线程，对消息队列中的任务进行处理

# NIO(Non-Blocking I/O 同步非阻塞)
服务器实现模式为一个线程可以处理多个请求（连接），客户端发送的连接请求都会注册到 多路复用器 selector 上，多路复用器轮询到连接有 IO 请求就进行处理。  

NIO 有三大核心组件：Channel（通道）、Buffer（缓冲区）、Selector（选择器）,
> * 每个 channel 对应一个 buffer，buffer 底层就是个数组；
> * channel 会注册到 selector 上，由 selector 根据 channel 读写事件的发生将其交由某个空闲的线程处理；
> * selector 可以对应一个或多个线程，用于使用处理多个通道；
> * NIO 的 Buffer 和 channel 既可以读也可以写

NIO服务端程序详细分析：
> 1. 创建一个 ServerSocketChannel 和 Selector ，并将 ServerSocketChannel 注册到 Selector 上；
> 2. Selector 通过 select() 方法监听 channel 事件，当客户端连接时，selector 监听到连接事件，获取到 ServerSocketChannel 注册时绑定的 selectionKey；
> 3. selectionKey 通过 channel() 方法可以获取绑定的 ServerSocketChannel；
> 4. ServerSocketChannel 通过 accept() 方法得到 SocketChannel;
> 5. 将 SocketChannel 注册到 Selector 上，关心 read 事件；
> 6. 注册后返回一个 SelectionKey，会和该 SocketChannel 关联；
> 7. Selector 继续通过 select() 方法监听事件，当客户端发送数据给服务端，Selector 监听到 read 事件，获取到 SocketChannel 注册时绑定的 SelectionKey;
> 8. SelectionKey 通过 channel() 方法可以获取绑定的 socketChannel;
> 9. 将 socketChannel 里的数据读取出来；
> 10. 用 socketChannel 将服务端数据写回客户端。

NIO 方式适用于连接数目多且连接比较短（轻操作）的架构

# AIO(Asynchronous I/O 异步非阻塞I/O模型)
即NIO 2，Java 7引入，是基于事件和回调机制实现的。  
AIO 方式适用于连接数目多且连接比较长（重操作）的架构。