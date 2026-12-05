# HTTP + Socket 八股专项


# 一、HTTP 到底是什么？

HTTP：

> **HyperText Transfer Protocol，超文本传输协议。**

它属于：

> **应用层协议。**

HTTP 本身规定：

```text
请求长什么样
响应长什么样
Header 怎么写
Body 怎么描述
状态码是什么意思
```

而 HTTP/1.1、HTTP/2 通常通过 TCP 进行传输。

所以：

```text
HTTP
 ↓
TCP
 ↓
IP
 ↓
Ethernet / Wi-Fi
```

你的 EdgeHub 本质上就是：

```text
浏览器
   │
   │ HTTP
   ▼
TCP Socket
   │
   ▼
EdgeHub HttpParser
   │
   ▼
业务逻辑
```

---

# 二、HTTP 请求报文长什么样？

假设浏览器请求：

```http
GET /api/status HTTP/1.1
Host: 192.168.137.50:8080
Connection: keep-alive
User-Agent: Mozilla/5.0

```

一个 HTTP 请求可以分成：

```text
请求行
Header
空行
Body（可选）
```

即：

```text
GET /api/status HTTP/1.1\r\n
Host: 192.168.137.50:8080\r\n
Connection: keep-alive\r\n
\r\n
```

注意：

HTTP/1.x 行结束通常使用：

```text
\r\n
```

Header 结束：

```text
\r\n\r\n
```

这就是你的 HttpParser 为什么会搜索：

```cpp
"\r\n\r\n"
```

---

# 三、请求行三个部分

例如：

```http
GET /api/status HTTP/1.1
```

拆开：

```text
GET             Method

/api/status     Request Target

HTTP/1.1        Version
```

你的 Parser 最终可能构造：

```cpp
struct HttpRequest
{
    std::string method;
    std::string path;
    std::string version;

    std::unordered_map<
        std::string,
        std::string
    > headers;

    std::string body;
};
```

当然，大文件上传不能简单把整个 body 都放进：

```cpp
std::string body;
```

这个我们后面讲。

---

# 四、GET 和 POST 有什么区别？

这是经典 HTTP 八股。

## GET

通常用于：

> 获取资源。

例如 EdgeHub：

```http
GET /api/status HTTP/1.1
```

```http
GET /api/device/status HTTP/1.1
```

```http
GET /api/files HTTP/1.1
```

---

## POST

通常用于：

> 提交数据、触发处理或创建资源。

例如：

```http
POST /api/device/start HTTP/1.1
```

---

## 面试不要这样回答

> GET 参数在 URL，POST 参数在 Body。

这不是两者最本质的区别。

GET 也可以有请求体，只是语义和生态支持上通常不这么使用；POST 的参数也不一定只能放 Body。

更好的回答：

> GET 和 POST 首先是 HTTP 方法语义不同。GET 通常用于获取资源，并被定义为安全、幂等的方法；POST 通常用于提交数据或触发服务器状态变化，一般不保证幂等。参数具体放在哪里由协议和接口设计决定。

---

# 五、什么叫幂等？

这个词面试非常喜欢。

幂等：

> 对同一操作执行一次和执行多次，对服务器目标资源产生的预期效果相同。

例如：

```http
GET /api/status
```

执行：

```text
1次
10次
100次
```

不应该因为“读取状态”本身改变设备状态。

所以 GET 是幂等的。

---

假设：

```http
PUT /device/1
```

内容：

```json
{
    "speed": 100
}
```

执行多次：

```text
speed = 100
```

最终效果还是：

```text
speed = 100
```

因此 PUT 按 HTTP 语义是幂等的。

---

POST：

```http
POST /orders
```

每执行一次：

```text
创建一个新订单
```

可能：

```text
第一次 → Order 1001
第二次 → Order 1002
```

所以 POST 通常不保证幂等。

---

# 六、DELETE 是不是幂等？

HTTP 语义上：

> DELETE 是幂等的。

第一次：

```text
DELETE /device/1

设备删除
```

第二次：

```text
DELETE /device/1

设备已经不存在
```

虽然：

```text
HTTP响应状态码
```

可能不同，但资源最终状态仍然是：

```text
device 1 不存在
```

所以幂等讨论的是：

> **服务器资源状态效果**

不是要求：

> 每次 Response 必须完全一样。

---

# 七、HTTP Response 长什么样？

EdgeHub 返回：

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 42
Connection: keep-alive

{"status":"running","speed":100}
```

结构：

```text
状态行
Header
空行
Body
```

状态行：

```text
HTTP/1.1 200 OK
```

拆成：

```text
HTTP/1.1
200
OK
```

---

# 八、常见 HTTP 状态码

这部分建议直接记。

## 1xx

信息类。

一般实习面试不会深入。

---

## 2xx 成功

### 200 OK

最常见：

```http
GET /api/status
```

成功。

### 201 Created

成功创建资源。

### 204 No Content

成功，但是 Response 没有 Body。

---

# 九、3xx 重定向

### 301

永久重定向。

### 302

临时重定向的常见状态码。

### 304 Not Modified

非常重要。

表示：

> 客户端缓存的资源仍然有效，可以继续使用缓存。

注意：

```text
304
```

不是：

> “服务器没修改成功。”

而是：

> Not Modified，常用于缓存验证。

---

# 十、4xx 客户端错误

### 400 Bad Request

请求格式有问题。

例如：

```text
HTTP Header 格式错误
Content-Length 非法
```

你的 Parser：

```text
ParseResult::Error
```

可以对应：

```text
400
```

---

### 401 Unauthorized

更准确地说：

> 缺少有效的身份认证凭据。

---

### 403 Forbidden

服务器理解请求，但：

> 拒绝授权访问。

---

### 404 Not Found

EdgeHub：

```http
GET /abc
```

没有路由：

```text
404
```

---

### 405 Method Not Allowed

例如接口：

```text
/api/status
```

只允许 GET。

用户：

```http
POST /api/status
```

可以返回：

```text
405
```

---

# 十一、5xx 服务器错误

### 500 Internal Server Error

服务器内部异常。

### 502 Bad Gateway

代理/网关从上游服务器得到无效响应。

### 503 Service Unavailable

服务暂时不可用。

### 504 Gateway Timeout

代理/网关等待上游超时。

你作为 Linux 服务端开发，至少应该能区分：

```text
400
401
403
404
405
500
502
503
504
```

---

# 十二、Content-Length 是什么？

非常重要。

例如：

```http
POST /upload HTTP/1.1
Content-Length: 1000000

<1000000 bytes>
```

表示：

> HTTP Body 长度为 1,000,000 字节。

Parser 看到：

```text
\r\n\r\n
```

只能说明：

> Header 完整。

不能说明：

> 整个 HTTP Request 完整。

还必须：

```text
解析 Content-Length
        ↓
body 是否已经达到指定长度？
```

---

# 十三、这正是 EdgeHub 增量 Parser 的逻辑

例如：

第一次 recv：

```text
POST /api/test HTTP/1.1\r\n
Host: xxx\r\n
Content-Len
```

Parser：

```text
Incomplete
```

第二次：

```text
gth: 10\r\n\r\n
12345
```

现在 Header 完整。

但：

```text
Content-Length = 10
```

只有：

```text
5 bytes
```

Body。

所以仍然：

```text
Incomplete
```

第三次：

```text
67890
```

才得到：

```text
Complete
```

所以你的 Parser：

```text
Complete
Incomplete
Error
```

这种设计非常合理。

---

# 十四、那大文件上传怎么办？

现在出现问题了。

假设：

```text
Content-Length: 536870912
```

也就是：

> 512 MB。

如果你的 HttpParser：

```cpp
request.body.resize(contentLength);
```

然后整个文件全部接收完才：

```cpp
write(file_fd, request.body.data(), ...);
```

服务器 RSS 可能直接增加几百 MB。

10 个并发上传：

```text
10 × 512MB
≈ 5GB
```

显然不合理。

---

# 十五、所以 EdgeHub 为什么需要 Streaming Upload？

你的方案是：

```text
Header
 ↓
解析 Content-Length
 ↓
识别 /upload
 ↓
Connection 状态切换

Parsing
   ↓
Uploading
```

之后：

```text
recv 64KB
 ↓
write 64KB
 ↓
recv 64KB
 ↓
write 64KB
 ↓
...
```

内存：

```text
O(file_size)
```

变成近似：

```text
O(chunk_size)
```

这就是大文件流式上传的核心价值。

---

# 十六、为什么 Header 后已经收到的 Body 不能丢？

这是一个很容易写错的地方。

假设：

```cpp
recv(fd, buffer, 64 * 1024, 0);
```

一次得到：

```text
HTTP Header
+
前 30KB Body
```

Parser 找到：

```text
\r\n\r\n
```

然后切换：

```text
state = Uploading
```

如果直接开始下一次：

```cpp
recv()
```

那么：

> 前面已经进入 recvBuffer 的 30KB Body 就被你忽略了。

因此必须：

```text
解析 Header
 ↓
找到 Header End
 ↓
检查 recvBuffer 中 Header 后还有多少 Body
 ↓
先写入文件
 ↓
再继续 recv
```

这个细节如果面试官问出来，你答得出来会非常加分。

---

# 十七、为什么上传先写 `.part`？

例如用户上传：

```text
video.mp4
```

不要一开始直接生成：

```text
video.mp4
```

更安全：

```text
video.mp4.part
```

上传完成：

```text
rename
 ↓
video.mp4
```

如果中途：

```text
断网
客户端退出
磁盘错误
服务器退出
```

就：

```text
unlink(video.mp4.part)
```

这样业务层不会把一个：

> 只上传了一半的文件

误认为完整文件。

---

# 十八、HTTP Chunked Transfer Encoding 是什么？

HTTP/1.1 中还有一种消息体传输方式：

```http
Transfer-Encoding: chunked
```

它不依赖提前知道整个 Body 的 Content-Length。

数据类似：

```text
4\r\n
Wiki\r\n

5\r\n
pedia\r\n

0\r\n
\r\n
```

其中：

```text
4
```

表示下一块：

```text
4 bytes
```

然后：

```text
5
```

表示下一块 5 bytes。

最后：

```text
0
```

表示 chunked body 结束。

---

# 十九、Chunked 和你的 Streaming Upload 是一回事吗？

**不是。**

这个区别一定要理解。

### HTTP Chunked

属于：

> HTTP 报文 framing / 传输编码机制。

解决：

> 发送方事先不知道完整 Body 长度怎么办？

---

### EdgeHub Streaming Upload

属于：

> 服务器内部处理策略。

即使请求有：

```http
Content-Length: 500000000
```

服务器也可以：

```text
64KB → disk
64KB → disk
64KB → disk
```

所以：

```text
HTTP chunked
≠
服务器分块处理
```

你的 EdgeHub 当前主要思路是：

> **Content-Length + 流式写盘。** 

面试不要说成：

> “我用了 HTTP chunked 上传。”

除非你的 Parser 确实实现了 `Transfer-Encoding: chunked` 请求体解析。

---

# 二十、HTTP Keep-Alive

第 5 讲提到过，现在详细讲。

早期思路可以简单理解成：

```text
TCP连接
 ↓
HTTP Request
 ↓
HTTP Response
 ↓
关闭
```

下一个 Request：

```text
重新 TCP 握手
```

开销比较大。

Keep-Alive：

```text
建立 TCP
   ↓
Request 1
Response 1
   ↓
Request 2
Response 2
   ↓
Request 3
Response 3
   ↓
最终关闭
```

这样可以复用 TCP Connection。

---

# 二十一、HTTP/1.0 和 HTTP/1.1 的 Keep-Alive

面试常见简化回答：

HTTP/1.0：

> 默认倾向短连接，可通过 `Connection: keep-alive` 请求持久连接。

HTTP/1.1：

> 默认使用持久连接语义，通常通过 `Connection: close` 表示本次之后关闭。

不过实际工程中还要根据协议规范和客户端/服务端实现处理。

---

# 二十二、Keep-Alive 对 EdgeHub 意味着什么？

意味着：

```text
一个 Connection
```

不等于：

```text
一个 HttpRequest
```

而是：

```text
Connection
 │
 ├── Request 1
 │      ↓
 │   Response 1
 │
 ├── Request 2
 │      ↓
 │   Response 2
 │
 └── Request 3
        ↓
     Response 3
```

因此发送完 Response 后：

如果：

```text
keepAlive == true
```

应该：

```text
重新等待 EPOLLIN
```

而不是：

```text
close(fd)
```

这也是 Connection 需要持久状态的原因。

---

# 二十三、HTTP/1.1 Pipelining 是什么？

理论上客户端可以：

```text
Request 1
Request 2
Request 3
```

不等 Response 1 就连续发送。

服务器按照请求顺序返回响应。

但 HTTP/1.1 Pipelining 实际使用并不广泛，其中一个问题就是：

> Head-of-Line Blocking。

前面一个请求处理很慢：

```text
Request 1：500ms
Request 2：1ms
Request 3：1ms
```

后面的 Response 仍可能被前面的响应顺序阻塞。

---

# 二十四、HTTP/2 做了什么？

面试知道核心即可。

HTTP/2：

> 一个 TCP 连接中使用多个逻辑 Stream，实现二进制分帧和多路复用。

概念：

```text
TCP Connection
       │
 ┌─────┼─────┐
 ▼     ▼     ▼
S1     S3    S5
```

不像 HTTP/1.1 那样简单依赖文本请求顺序。

主要特点：

```text
二进制分帧
多路复用
Header 压缩 HPACK
Stream
```

---

# 二十五、HTTP/2 完全解决队头阻塞了吗？

没有。

它解决了 HTTP/1.x 应用层请求/响应层面的一类 HOL 问题，但：

> HTTP/2 仍然通常运行在一条 TCP 连接上。

如果 TCP 层发生丢包：

```text
TCP Byte Stream
```

后续数据仍可能等待丢失数据重传。

这就是：

> TCP 层 Head-of-Line Blocking。

HTTP/3 使用 QUIC：

```text
HTTP/3
 ↓
QUIC
 ↓
UDP
```

其中一个重要目标就是改善这一问题。

---

# 二十六、HTTP 和 HTTPS 有什么区别？

HTTPS 可以简单理解：

```text
HTTP
 ↓
TLS
 ↓
TCP
 ↓
IP
```

TLS 提供的核心能力：

```text
机密性
完整性
身份认证
```

也就是：

### 加密

别人截获流量不能直接读明文。

### 完整性

防止数据被无声篡改。

### 身份认证

通过证书体系等机制确认通信对象身份。

---

# 二十七、HTTPS 是不是“HTTP 加密一下”？

面试可以这么解释：

> HTTPS 是 HTTP 运行在 TLS 提供的安全通道之上。TLS 负责握手、密钥协商、加密、完整性保护以及服务器身份认证等安全能力，HTTP 的应用层语义本身仍然存在。

现代 TLS 通常结合：

```text
非对称密码学
+
对称加密
```

非对称机制主要参与：

```text
身份认证 / 密钥协商
```

真正大量应用数据通常使用：

> 对称加密

因为效率更高。

---

# 二十八、进入 Socket API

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

# 二十九、socket() 做了什么？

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

# 三十、bind() 做什么？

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

# 三十一、listen() 做什么？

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

# 三十二、accept() 做什么？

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

# 三十三、为什么 EdgeHub 用 accept4()？

例如：

```cpp
accept4(
    listen_fd,
    ...,
    SOCK_NONBLOCK |
    SOCK_CLOEXEC
);
```

相比：

```cpp
accept()
```

之后再：

```cpp
fcntl()
```

可以在创建新 Socket FD 时直接设置：

```text
NONBLOCK
CLOEXEC
```

更方便，也避免某些多线程场景中“先创建、后设置”的时间窗口。

---

# 三十四、O_NONBLOCK 是什么？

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

# 三十五、SOCK_CLOEXEC 是什么？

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

# 三十六、SO_REUSEADDR 是什么？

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

# 三十七、SO_REUSEPORT 又是什么？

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

# 三十八、TCP_NODELAY 是什么？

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

# 三十九、是不是所有服务器都应该 TCP_NODELAY？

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

# 四十、SIGPIPE 为什么服务器必须注意？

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

# 四十一、EdgeHub 怎么处理？

我们之前发送使用：

```cpp
send(
    fd,
    data,
    size,
    MSG_NOSIGNAL
);
```

作用：

> 避免本次 send 因断开的 Socket 触发 SIGPIPE 杀掉整个进程。

然后检查：

```cpp
send() == -1
```

以及：

```cpp
errno
```

正常处理错误。

这也是非常好的项目面试点。

---

# 四十二、recv 出现哪些情况？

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

# 四十三、send 呢？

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

# 四十四、为什么不能一直监听 EPOLLOUT？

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

# 四十五、Connection 在整个 HTTP Server 中到底负责什么？

现在你已经可以完整回答。

```text
Connection
│
├── Socket
│      fd资源
│
├── recvBuffer
│      TCP未解析字节
│
├── HttpParser状态
│      增量解析
│
├── SendBuffer
│      未发送响应
│
├── UploadState
│      大文件上传
│
├── FileSendState
│      文件下载
│
└── generation
       防止fd复用
```

所以：

> Connection 不是简单包装一个 fd。

它实际上代表：

> **一个 TCP 连接在应用层的完整生命周期和状态。**

这是你项目里非常重要的设计。

---

# 四十六、HTTP Parser 和 Connection 为什么要分开？

这是一个不错的架构题。

如果全部塞进 Connection：

```text
Connection
 ├ 网络I/O
 ├ HTTP语法
 ├ 路由
 ├ SQLite
 ├ Device
 └ File
```

很快变成巨型类。

分开：

```text
Connection
    │
    │ 保存字节和连接状态
    ▼
HttpParser
    │
    │ 负责HTTP语法
    ▼
HttpRequest
```

职责清晰：

```text
Connection
负责连接状态

HttpParser
负责协议解析

ThreadPool
负责业务执行

Reactor
负责I/O与生命周期
```

这就是比“一个 while + recv + sscanf”成熟很多的地方。

---

# 四十七、面试官开始拷打你的 HTTP Server

### 面试官：

> 你的 HTTP Server 怎么判断一个请求收完整了？

你：

> TCP 是字节流，所以不能假设一次 recv 对应一个 HTTP 请求。我为每个 Connection 保存 recvBuffer，Parser 先寻找 `\r\n\r\n` 判断 Header 是否完整，再根据 Content-Length 等消息 framing 信息判断 Body 是否完整；数据不足就返回 Incomplete，等待下一次 EPOLLIN。

---

### 面试官：

> 那上传 500MB 文件是不是 recvBuffer 要存 500MB？

你：

> 不会。普通小请求可以完整解析，但大文件上传在 Header 完整后会进入 Uploading 状态，根据 Content-Length 记录剩余长度，之后固定大小分块 recv 并直接写文件，因此内存占用与文件大小基本解耦。

---

### 面试官：

> 一次 recv 已经把 Header 和一部分 Body 都读进来了怎么办？

你：

> Header 后已经进入 recvBuffer 的 Body 数据必须先消费并写入文件，然后才能继续从 Socket 接收，否则会丢掉这部分数据。

---

### 面试官：

> 上传到一半客户端断了？

你：

> 上传先写 `.part` 临时文件，断连或失败时关闭文件并删除 `.part`；完整接收后再 rename 成最终文件，避免业务层看到不完整文件。

---

### 面试官：

> send 一次没发完怎么办？

你：

> 把剩余数据保存在 SendBuffer 中，开启 EPOLLOUT；后续 Socket 可写时继续发送，全部发送完成后取消 EPOLLOUT。

---

### 面试官：

> Worker 线程可以直接 send 吗？

你：

> 不让 Worker 操作 Socket。Worker 只执行业务，结果放入 CompletionQueue，通过 eventfd 唤醒 Reactor，最终仍由 Reactor 完成发送和 Connection 生命周期管理。

---

### 面试官：

> 为什么这么麻烦？

你：

> 这样可以保证 Socket I/O 和 Connection 生命周期只有 Reactor 一个 owner，避免 Worker 与 Reactor 同时操作 fd 造成关闭竞争、状态竞争，以及 fd 被复用后旧任务误操作新连接的问题。

这个答案已经开始进入第 7 讲内容了。

---

# 四十八、本讲必须拿下的 18 题

你现在应该能够直接回答：

1. HTTP 属于哪一层？
2. HTTP Request/Response 结构是什么？
3. GET 和 POST 的核心区别？
4. 什么叫幂等？
5. 200/201/204/301/302/304/400/401/403/404/405/500/502/503/504 分别是什么？
6. Content-Length 有什么作用？
7. 为什么一次 recv 不一定得到完整 HTTP Request？
8. 如何判断 HTTP Header 完整？
9. HTTP Keep-Alive 是什么？
10. HTTP Keep-Alive 和 TCP Keepalive 有什么区别？
11. HTTP Chunked 和服务器内部流式上传有什么区别？
12. HTTP/1.1 和 HTTP/2 核心区别？
13. HTTP 和 HTTPS 区别？
14. `socket → bind → listen → accept` 分别做什么？
15. `SO_REUSEADDR` 是什么？
16. `TCP_NODELAY` 是什么？
17. `recv == 0`、`EAGAIN` 分别表示什么？
18. 为什么 EdgeHub 需要 Connection + HttpParser + SendBuffer？