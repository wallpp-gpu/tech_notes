# GDB高级调试与多线程死锁定位
## Linux多线程底层的运行
```
C++ std::thread
       ↓
POSIX pthread
       ↓
glibc / pthread_create()
       ↓
Linux clone / clone3 等机制
       ↓
Linux 内核任务调度
```
对于一共进程TGID = 3000, 主线程 TID = 3000， 工作线程 TID = 3001

> 死锁的四个必要条件 ：互斥条件，请求与保持状态，不可抢占状态，循环等待条件
查看线程`info threads`

---

## 深入理解mutex与futex的关系
> 无竞争在用户态完成，有竞争则进入内核等待，可能调用futex；减少用户态与内核态的切换。
### 什么是futex
futex是fast userspace mutex的缩写，是linux内核提供的等待与唤醒机制，
常见两个操作：`FUTEX_WAIT`当用户态内存值符合预期时，尝试阻塞线程
             `FUTEX_WAKE`唤醒线程

围绕用户态共享内存的一个整数值展开，线程可能因为futex陷入休眠。

---
## GDB核心命令：查看所有线程调用栈
`thread apply all bt`对所有线程执行bt，输出各种调用栈。
可能输出
```
Thread 3:

#0 futex_wait(...)
#1 pthread_mutex_lock(...)
#2 std::mutex::lock()
#3 std::unique_lock<std::mutex>::lock()
#4 workerB()
```
`info locals`查看当前函数中GDB能恢复的局部变量

---

## 修复死锁
> 使用`std::scoped_lock lock(mutex1, mutex2);`

**例如**
```cpp
#include <iostream>
#include <thread>
#include <mutex>

std::mutex mutex1;
std::mutex mutex2;

void workerA()
{
    std::scoped_lock lock(mutex1, mutex2);

    std::cout << "A acquired both locks\n";
}

void workerB()
{
    std::scoped_lock lock(mutex1, mutex2);

    std::cout << "B acquired both locks\n";
}

int main()
{
    std::thread t1(workerA);
    std::thread t2(workerB);

    t1.join();
    t2.join();
}
```
## scheduler-locking(尽量在调试一个线程的时候，停止其他线程)
**命令**
`set scheduler-locking on`
**常见设置**

|选项|含义|
|:---|:---|
|off|不限制其他线程调度|
|on|运行时尽量只让当前线程执行|
|step|单步执行尽量只运行当前线程|

> 如果当前线程需要等待另一个线程释放锁，而你又禁止另一个线程运行，调试过程本身就可能卡住。

---

## Core Dump:程序崩溃后怎么调试

Core Dump 是程序异常终止时，操作系统根据配置生成的进程状态转储。

通常包含：
- 内存映像的相关部分
- CPU 寄存器状态
- 线程信息
- 进程映射信息
它可以帮助我们在程序退出后分析当时的状态。

但 Core 文件并不总是包含进程全部内存，具体内容由系统策略、转储配置和资源限制决定。
**启用Core Dump**
`ulimit -c unlimited`
`ulimit -c`
启用后可以尝试
`coredumpctl list`
`coredumpctl debug`
后面就可以开始分析

---