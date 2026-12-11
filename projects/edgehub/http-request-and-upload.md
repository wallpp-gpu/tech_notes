# EdgeHub：请求处理与流式上传

按原笔记保留章节编号。这是项目读码和面试笔记，背景知识见 [HTTP](../../network/http.md) 与 [Socket](../../network/socket-io.md)；笔记中的设计讨论不等于当前分支已实现所有协议特性。

## 十三、这正是 EdgeHub 增量 Parser 的逻辑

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

## 十四、那大文件上传怎么办？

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

## 十五、所以 EdgeHub 为什么需要 Streaming Upload？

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

## 十六、为什么 Header 后已经收到的 Body 不能丢？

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

## 十七、为什么上传先写 `.part`？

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

## 二十二、Keep-Alive 对 EdgeHub 意味着什么？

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

## 三十三、为什么 EdgeHub 用 accept4()？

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

## 四十一、EdgeHub 怎么处理？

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

## 四十五、Connection 在整个 HTTP Server 中到底负责什么？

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

## 四十六、HTTP Parser 和 Connection 为什么要分开？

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

## 四十七、面试官开始拷打你的 HTTP Server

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

## 四十八、本讲必须拿下的 18 题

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
