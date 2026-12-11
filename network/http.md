# HTTP 报文与连接

按原笔记保留章节编号。EdgeHub 的解析、上传和连接实现见 [项目笔记](../projects/edgehub/http-request-and-upload.md)。Socket API 见 [Socket 与非阻塞 I/O](socket-io.md)。

## 一、HTTP 到底是什么？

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

## 二、HTTP 请求报文长什么样？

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

## 三、请求行三个部分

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

## 四、GET 和 POST 有什么区别？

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

## 五、什么叫幂等？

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

## 六、DELETE 是不是幂等？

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

## 七、HTTP Response 长什么样？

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

## 八、常见 HTTP 状态码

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

## 九、3xx 重定向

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

## 十、4xx 客户端错误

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

## 十一、5xx 服务器错误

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

## 十二、Content-Length 是什么？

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

## 十八、HTTP Chunked Transfer Encoding 是什么？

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

## 十九、Chunked 和你的 Streaming Upload 是一回事吗？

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

## 二十、HTTP Keep-Alive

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

## 二十一、HTTP/1.0 和 HTTP/1.1 的 Keep-Alive

面试常见简化回答：

HTTP/1.0：

> 默认倾向短连接，可通过 `Connection: keep-alive` 请求持久连接。

HTTP/1.1：

> 默认使用持久连接语义，通常通过 `Connection: close` 表示本次之后关闭。

不过实际工程中还要根据协议规范和客户端/服务端实现处理。

---

## 二十三、HTTP/1.1 Pipelining 是什么？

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

## 二十四、HTTP/2 做了什么？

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

## 二十五、HTTP/2 完全解决队头阻塞了吗？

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

## 二十六、HTTP 和 HTTPS 有什么区别？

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

## 二十七、HTTPS 是不是“HTTP 加密一下”？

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
