# 第 2 讲：GDB 调试 C/C++ 程序
## 2.1 GDB工作原理
> 程序执行流程：C++源代码，GCC/G++编译，ELF可执行文件，Linux加载运行
> 使用GDB时，调试器通过linux提供的ptrace机制控制调试进程

它可以：
- 暂停与恢复程序
- 读取和修改寄存器
- 查看内存
- 设置断点
- 获取线程状态

### 2.1.1 需要-g
编译命令：g++ -g main.cpp -o app
将源代码与调试器对应，知道位置，才能调试
学习推荐`g++ -std=c++17 -O0 -g main.cpp -o app`
-O0可以关闭常规编译优化

---

## 2.2 GDB基础断点与单步调试
next 执行函数，但是不进入函数
step 执行函数，并且进入函数
break 断点(b简写)
run 运行
finish 运行到当前函数返回
continue 继续运行，直到遇到下一个停止
print 查看变量
display 每次程序暂停时，GDB都会尝试显示这些变量

---

## 2.3断点系统
### 1条件断点
```cpp
for (int i = 0; i < 1000; ++i)
{
    handleRequest(i);
}
```
不能设置普通断点，否则频繁停下，设置`break handleRequest if i == 500`。
### 2监控变量被修改
有一个`int device_status = 0;`,运行一段时间状态变成错误值，可以使用`watch device_status`，当值变化时，GDB会尝试停下。

> delete 1 删除编号为1的断点
> disable 1 暂时禁用断点
> enable 1 重新启用断点
> info breakpoints 查看所有断点

---

## 2.4 利用调用栈定位程序崩溃
>`bt`是backtrace，表示查看当前线程的调用栈
>我们能知道程序在哪里出错，又是通过什么调用路径到达这里的

---
## 2.5 GDB调试正在运行的linux服务器
先找到进程pid `pgreq -a server`，再执行`gdb -p 1234`，GDB会尝试附加该进程，附加成功后会暂停，然后可以开始调试，通过`continue`让程序继续运行，退出时`detach``quit`,detach表示解除调试关系，让程序独立运行。
查看线程`info threads`

---