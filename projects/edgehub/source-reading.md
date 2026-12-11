# EdgeHub：源码疑问与随记

未解问题和阅读记录。协议与接口部分见 [Socket 与非阻塞 I/O](../../network/socket-io.md)。

```cpp
if(::setsockopt(fd_, SOL_SOCKET, SO_REUSEADDR, &reuse, sizeof(reuse)) < 0){
        return false;
    }
```
**这个的作用是什么**

---

```cpp
return ::bind(fd_, reinterpret_cast<sockaddr*>(&addr), sizeof(addr)) == 0;
```
**这么写的意义何在，不被更改吗**

---

`const epoll_event& eventAt(std::size_t index) const;`
**const的各种意义**

---

`Epoll(const Epoll&) = delete;Epoll& operator=(const Epoll&) = delete;`
**左值右值加深理解，有点忘记了**

---

`release()`转交所有权

---

**Worker 不操作 Socket、不操作 epoll、不删除 Connection。这些全部由 Reactor 线程负责。**

`auto connection = std::make_unique<Connection>(std::move(socket), nextGeneration_++)`这个make_unique像一个构造函数，智能指针是个指针，指向一个构造好的对象，有点意思，靠这个智能指针来管理好构建好的内存对象。

eventfd是可以被epoll监听的线程通知铃铛，当线程worker任务完成，在eventfd写一下，内核表示eventfd可读，epoll：EPOLLIN，reactor醒来

**EPOLLONESHOT**

```cpp
if(result == ParseResult::Incomplete){
                epoll_.modify(clientFd, EPOLLIN | EPOLLRDHUP | EPOLLONESHOT);
                return;
            }
```
为啥这么写

---

```cpp
void HttpServer::handleCompletions(){
    std::uint64_t value;
    while(true){
        ssize_t n = ::read(completionEventFd_, &value, sizeof(value));
        if(n == sizeof(value)){
            break;
        }
        if(n < 0 && errno == EINTR){
            continue;
        }
        if(n < 0 && (errno == EAGAIN || errno == EWOULDBLOCK)){
            break;
        }
        break;
    }
    Completion completion;

    while(completionQueue_.tryPop(completion)){
        handleCompletion(std::move(completion));
    }
}
```
为什么要写value
---
没有数据发送
↓
只监听 EPOLLIN


有 sendBuffer
↓
监听 EPOLLOUT


发送完成
↓
取消 EPOLLOUT
↓
恢复 EPOLLIN

---
很多c风格api只接受const char*，c风格的字符串，所以需要c_str, 比如：
```cpp
::open(path.c_str(), O_RDONLY);          // open 要 const char*
::fopen(path.c_str(), "rb");              // fopen 要 const char*
::unlink(path.c_str());                   // unlink 要 const char*
std::ifstream file(path.c_str());         // 老式 ifstream 构造
```

```cpp
std::string path = "/tmp/upload/abc.jpg";
const char* p = path.c_str();   // p 指向 "..../abc.jpg\0"
```
这两个是一个作用。

---
```cpp
std::istringstream s("GET /api/status HTTP/1.1");

std::string a, b, c;
s >> a;   // a = "GET"
s >> b;   // b = "/api/status"
s >> c;   // c = "HTTP/1.1"
```
istringstream是讲字符串转成类似cin的字节流，>>会跳过空格。
1. 跳过前导空白（空格、\t、\n、\r）
2. 读取直到下一个空白
3. 遇到空白就停，不消耗那个空白（下次读会跳过）
   
---

```cpp
unlink(upload_.path.c_str());
```

```cpp
#pragma once

extern "C"
{
#include "device.h"
#include "storage.h"
#include "system_monitor.h"
}
```
告诉编译器，这些函数按照 C linkage 处理。

---

`dlopen` / dlsym 是插件系统
可以通过
```cpp
dlopen(
    "./plugins/motor.so",
    RTLD_NOW
);
```
加载动态库
```cpp
dlsym(
    handle,
    "create_plugin"
);
```
寻找符号
EdgeHub核心程序
      ↓
扫描plugins/
      ↓
dlopen motor.so
      ↓
dlsym
      ↓
统一DevicePlugin接口

---

EdgeHub 实际有两套事件驱动机制。网络层使用 epoll，Socket 可读、可写以及 eventfd 都作为事件进入 Reactor；业务层使用 MessageBus 和 EventCenter，设备状态变化、系统监控和告警以 Event 的形式异步发布，由 EventWorker 消费后再分发给 SQLite、Alert 等订阅者。因此网络 I/O 和业务事件都采用了事件驱动方式，但两者属于不同层次。
