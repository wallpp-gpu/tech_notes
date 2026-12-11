# Socket 与非阻塞 I/O

按原笔记保留章节编号。回顾 TCP 基础可用 [TCP/IP 自测题](tcp-ip-questions.md)；项目中的 Socket / epoll 具体读法见 [EdgeHub 源码随记](../projects/edgehub/source-reading.md)。

## 二十八、进入 Socket API

你的 EdgeHub 最基本的服务器流程：

```cpp
socket()
   ↓
setsockopt()
   ↓
bind()
   ↓
listen()
   ↓
accept()
   ↓
recv()
   ↓
send()
   ↓
close()
```

配合 epoll 后：

```text
socket
 ↓
bind
 ↓
listen
 ↓
epoll_ctl(listen_fd)
 ↓
epoll_wait
 ↓
accept4
 ↓
epoll_ctl(client_fd)
 ↓
recv / send
```

---

## 二十九、socket() 做了什么？

例如：

```cpp
int fd = socket(
    AF_INET,
    SOCK_STREAM,
    0
);
```

其中：

```text
AF_INET
```

表示：

> IPv4。

```text
SOCK_STREAM
```

通常表示：

> 字节流 Socket，配合 AF_INET 默认对应 TCP。

UDP：

```cpp
socket(
    AF_INET,
    SOCK_DGRAM,
    0
);
```

---

## 三十、bind() 做什么？

```cpp
bind(fd, ...);
```

把 Socket 与本地：

```text
IP
+
Port
```

绑定。

例如 EdgeHub：

```text
0.0.0.0:8080
```

表示监听本机所有合适的 IPv4 接口上的：

```text
8080
```

如果绑定：

```text
127.0.0.1:8080
```

通常只能本机访问。

这个问题在部署开发板时非常常见。

---

## 三十一、listen() 做什么？

```cpp
listen(fd, backlog);
```

把 Socket 转成：

> 监听 Socket。

之后内核 TCP 协议栈可以处理连接建立，并维护相应的连接队列。

注意：

```text
backlog
```

不要简单背成：

> “最多能连接多少客户端。”

更准确：

> 它与内核维护的待处理连接队列上限相关，实际行为还受到操作系统实现和内核参数影响。

---

## 三十二、accept() 做什么？

```cpp
int client_fd =
    accept(listen_fd, ...);
```

从内核中取得一个已经建立的连接，并返回：

```text
新的 connected socket fd
```

所以：

```text
listen_fd
```

继续监听。

而：

```text
client_fd
```

负责具体客户端通信。

---

## 三十四、O_NONBLOCK 是什么？

我们已经学过。

非阻塞 Socket：

```cpp
recv()
```

没有数据：

```text
-1
errno = EAGAIN / EWOULDBLOCK
```

不会让 Reactor 卡在那里。

EdgeHub：

```text
epoll
+
NONBLOCK
+
ET
```

必须配套理解。

---

## 三十五、SOCK_CLOEXEC 是什么？

这是工程上很好的细节。

假设服务器：

```text
fd = 10
```

之后：

```cpp
fork();
exec(...);
```

默认情况下，一些没有设置 close-on-exec 的 FD 可能被新程序继承。

这可能导致：

```text
Socket意外泄漏
文件意外泄漏
资源生命周期异常
```

设置：

```text
FD_CLOEXEC
```

或者创建时：

```cpp
SOCK_CLOEXEC
```

表示：

> 成功 exec 新程序时自动关闭该描述符。

所以：

```cpp
SOCK_NONBLOCK | SOCK_CLOEXEC
```

是很典型的服务器工程写法。

---

## 三十六、SO_REUSEADDR 是什么？

服务器常见：

```cpp
int opt = 1;

setsockopt(
    fd,
    SOL_SOCKET,
    SO_REUSEADDR,
    &opt,
    sizeof(opt)
);
```

它的准确语义比“解决 TIME_WAIT”复杂，受地址绑定情况和系统实现影响。

面试建议这样回答：

> SO_REUSEADDR 调整本地地址复用规则，使服务器在符合条件的情况下可以重新绑定本地地址，常用于服务重启等场景；不能简单理解成“删除 TIME_WAIT”或者“任何情况下都能占用同一个端口”。

不要说：

> `SO_REUSEADDR` 可以消灭 TIME_WAIT。

**不能。**

---

## 三十七、SO_REUSEPORT 又是什么？

Linux 中还经常看到：

```cpp
SO_REUSEPORT
```

允许符合条件的多个 Socket：

> 绑定相同 IP:Port。

常用于：

```text
多个 Worker / 进程监听同一端口
```

让内核进行连接/数据分发。

例如一些多进程服务器架构。

你现在 EdgeHub 不需要为了炫技加这个。

知道区别即可：

```text
SO_REUSEADDR
≠
SO_REUSEPORT
```

---

## 三十八、TCP_NODELAY 是什么？

涉及：

> Nagle Algorithm。

Nagle 的目标之一：

> 减少大量很小 TCP Segment 的发送。

对于大量小数据：

```text
A
B
C
D
```

可能适当等待、合并。

但某些低延迟应用：

```text
交互式控制
游戏
RPC
```

更关心延迟。

可以：

```cpp
setsockopt(
    fd,
    IPPROTO_TCP,
    TCP_NODELAY,
    ...
);
```

禁用 Nagle。

---

## 三十九、是不是所有服务器都应该 TCP_NODELAY？

不是。

这是典型的：

> Trade-off。

如果业务：

```text
大量小消息
+
强实时/低延迟
```

可能适合。

如果：

```text
吞吐优先
+
大量连续数据
```

不一定需要。

所以面试不要说：

> TCP_NODELAY 能提高 TCP 性能。

应该说：

> 它主要改变小包发送策略，通常用于降低某些交互式场景的等待延迟，但可能增加小包数量，需要根据业务选择。

---

## 四十、SIGPIPE 为什么服务器必须注意？

假设客户端已经关闭连接。

服务器：

```cpp
send(fd, data, size, 0);
```

在某些情况下可能产生：

```text
SIGPIPE
```

其默认动作可能终止进程。

这对服务器非常危险：

```text
一个客户端断开
 ↓
服务器 send
 ↓
SIGPIPE
 ↓
整个服务器退出
```

---

## 四十二、recv 出现哪些情况？

你必须条件反射。

```cpp
ssize_t n =
    recv(fd, buf, sizeof(buf), 0);
```

## `n > 0`

```text
收到 n bytes
```

---

## `n == 0`

```text
对端有序关闭发送方向
```

普通 HTTP Server 通常进入连接关闭流程。

---

## `n == -1 && EINTR`

```text
被信号中断
```

根据上下文重试。

---

## `n == -1 && EAGAIN`

```text
当前已经没有数据可读
```

ET 模式下：

> 本轮读取结束，回到 epoll。

---

## 其他 errno

连接异常：

```text
关闭/错误处理
```

---

## 四十三、send 呢？

```cpp
ssize_t n =
    send(fd, data, remaining, MSG_NOSIGNAL);
```

### n > 0

只表示：

```text
成功提交 n bytes
```

如果：

```text
n < remaining
```

发生：

> Short Write。

更新：

```cpp
offset += n;
```

---

### EAGAIN

Socket 发送缓冲区暂时无法继续接收更多数据。

此时：

```text
保留 SendBuffer
 ↓
注册 EPOLLOUT
 ↓
返回 Reactor
```

以后 Socket 可写：

```text
EPOLLOUT
 ↓
继续 send
```

---

## 四十四、为什么不能一直监听 EPOLLOUT？

因为 TCP Socket 在正常情况下：

> 很多时候都是可写的。

如果永久注册：

```text
EPOLLOUT
```

epoll 可能频繁通知：

```text
可写
可写
可写
可写
...
```

即使：

```text
根本没有数据要发送
```

产生无意义 wakeup。

所以：

```text
SendBuffer empty
        ↓
不要关注 EPOLLOUT

出现 short write / EAGAIN
        ↓
打开 EPOLLOUT

SendBuffer 清空
        ↓
关闭 EPOLLOUT
```

这就是你的 EdgeHub 设计。

---
