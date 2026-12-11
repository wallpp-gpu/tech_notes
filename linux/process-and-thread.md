# Linux 进程与线程

相关笔记：[信号与 IPC](signals-and-ipc.md)、[线程池](../cpp/thread-pool.md)。

## 进程线程区别

**进程为单独资源管理单位**
有自己的栈堆，虚拟地址，文件描述符，页表，全局变量
**线程是cpu调度基本单位**
共享：虚拟地址空间，代码段，全局变量，堆，打开的文件描述符。
有自己的：栈，寄存器上下文，程序计数器，线程 ID。

**进程是资源分配和隔离的重要单位，每个进程通常拥有独立的虚拟地址空间；线程是进程内部的执行流，同一进程中的线程共享代码段、堆、全局变量和文件描述符等资源，但每个线程拥有独立的栈、寄存器上下文和程序计数器。线程之间通信成本较低，但因为共享地址空间，也需要 mutex、原子操作等同步机制避免数据竞争。**

---

## mutex
**临界区：**多个线程访问共享资源，并且至少一个线程会修改该资源的代码区域。
死锁条件：互斥条件（一次只能被一个执行单元占用。），请求并保持（已经持有资源，同时继续等待其他资源。），不可剥夺，循环等待。
**解决方法：**`std::scoped_lock lock(mutexA, mutexB);`
**mutex与atomic区别：**atomic 更适合单个简单变量的原子操作，通常不需要线程进入阻塞等待；mutex 可以保护复杂临界区和多个共享变量的一致性。atomic 并不能简单替代所有锁。

---

## 进程
常见通信：pipe，FIFO，共享内存，消息队列，socket，signal
`pid_t pid = fork();`创建子进程，返回子进程pid，并且子进程继承父进程的地址空间内容。但是并不是全部复制过去，而是先共享一份地址，当要修改时，复制对应页码，然后修改。叫**写时复制**

**虚拟内存**可以保证内存隔离，各个进程内存不会影响，简化程序地址空间，并且可以支持mmap，内存共享，

---

## exec
用新的程序映像替换当前进程，不创建新进程，PID 不变。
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
