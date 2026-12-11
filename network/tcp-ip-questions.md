# TCP/IP 网络协议八股

先口述，再回看 [Socket](socket-io.md)、[HTTP](http.md) 或 [EdgeHub 实现](../projects/edgehub/http-request-and-upload.md)。这份只留题目。

- TCP 和 UDP 有什么区别？
- TCP 为什么三次握手？
- 为什么不是两次？
- accept() 和三次握手是什么关系？
- 为什么 TCP 通常四次挥手？
- TIME_WAIT 是什么？为什么需要 2MSL？
- TIME_WAIT 和 CLOSE_WAIT 有什么区别？
- TCP 如何保证可靠传输？
- 序列号和 ACK 有什么作用？
- 流量控制和拥塞控制有什么区别？
- 什么是滑动窗口？
- TCP 为什么会出现所谓粘包/拆包？
- HTTP 怎么从 TCP 字节流中确定消息边界？
- recv() == 0 表示什么？
- send() 成功是否意味着对方应用已经收到？
