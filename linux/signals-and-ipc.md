# Linux 信号与进程间通信

进程和 fork/exec 见 [Linux 进程与线程](process-and-thread.md)。

## 信号
一个进程或内核向目标进程发送一个事件通知，告诉它发生了某件事情。
信号	编号（常见 Linux）	含义
SIGINT	2	Ctrl+C
SIGKILL	9	强制终止
SIGSEGV	11	非法内存访问
SIGPIPE	13	向无读端的管道等写入
SIGALRM	14	定时器信号
SIGTERM	15	请求终止
SIGCHLD	17	子进程状态变化（常见 x86 Linux）

```cpp
#include <signal.h>
#include <stdio.h>
#include <string.h>

void handler(int signo)
{
    // 这里只使用异步信号安全操作
}

int main(void)
{
    struct sigaction sa;

    memset(&sa, 0, sizeof(sa));

    sa.sa_handler = handler;
    sigemptyset(&sa.sa_mask);

    sa.sa_flags = 0;

    sigaction(SIGINT, &sa, NULL);

    while (1)
    {
        pause();
    }

    return 0;
}
```

## pipe
通过内核通道传递数据，用于父子进程，而sock不需要父子进程，都可以，像网络通信。
比较	pipe	socketpair
通信方向	通常单向	双向
通信对象	常用于父子进程	可用于不同进程
数据形式	字节流	取决于 Socket 类型
网络通信	不支持	AF_UNIX，不走网络
