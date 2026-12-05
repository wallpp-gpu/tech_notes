# Linux 系统编程八股专项
## fd
文件描述符是 Linux 系统调用使用的整数；C 标准库中的 FILE* 是一个用户态流对象，内部通常封装了文件描述符，并管理缓冲区等状态。

---

## dup,dup2,dup3
int newfd = dup(3);通常返回最小可以fd，两者指向同一个 Open File Description。共享偏移量，文件状态标志，关闭一个 FD，不会自动关闭另一个 FD。
dup2(oldfd, newfd);让newfd指向oldfd，并且关闭oldfd。
dup3(oldfd, newfd, O_CLOEXEC);支持设置O_CLOEXEC。

---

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
## exec
用一个新进程替代一个旧进程，但是pid不变
**fork+exec**
```cpp
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void)
{
    pid_t pid = fork();

    if (pid < 0)
    {
        perror("fork");
        return -1;
    }

    if (pid == 0)
    {
        execlp("ls", "ls", "-l", NULL);

        // 只有 exec 失败才会执行到这里
        perror("execlp");
        _exit(127);
    }

    int status;

    waitpid(pid, &status, 0);

    if (WIFEXITED(status))
    {
        printf(
            "Child exit code: %d\n",
            WEXITSTATUS(status)
        );
    }

    return 0;
}
```
僵尸进程，子进程死了但是没有wait回收，孤儿进程，父进程死了，Linux 会将它重新托管给合适的 reaper 进程，通常是 PID 1 或配置的 subreaper。
wait是等待回收pid，waitpid等待指定pid
EAGAIN 和 EWOULDBLOCK 是当前无法操作，稍后再尝试
EINTR是中断

## read与mmap
read/write	mmap
通过系统调用读写	通过内存地址访问
数据通常经过用户缓冲区	建立虚拟内存映射
需要显式读写	可以直接通过指针访问
适合一般文件 I/O	适合随机访问、共享映射等场景

---

MAP_SHARED：共享映射，修改可以反映到底层文件。
MAP_PRIVATE：私有映射，写入采用写时复制语义，不会作为文件修改写回。

**重点再看看mmap**

---

## pipe
通过内核通道传递数据，用于父子进程，而sock不需要父子进程，都可以，像网络通信。
比较	pipe	socketpair
通信方向	通常单向	双向
通信对象	常用于父子进程	可用于不同进程
数据形式	字节流	取决于 Socket 类型
网络通信	不支持	AF_UNIX，不走网络