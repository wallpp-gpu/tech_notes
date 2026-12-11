# tech_notes｜嵌入式 Linux 学习笔记

记录 C/C++、Linux 应用、BSP 和驱动的学习过程。笔记按主题归档，练习和项目复盘单独存放。

## 从哪里开始

- **实习面试：** [线程池三问](cpp/thread-pool.md) → [TCP/IP 自测](network/tcp-ip-questions.md) → [EdgeHub 请求链路](projects/edgehub/http-request-and-upload.md)。
- **上板和启动：** [BSP 概览](bsp/01-bsp-overview.md) → [ARM 启动链](bsp/02-arm-boot-flow.md) → [U-Boot 手动启动](bsp/03-u-boot-source-and-manual-boot.md) → [驱动匹配](driver/platform-driver-model.md)。
- **排查问题：** [进程监控](debug/01-process-monitoring.md) → [GDB](debug/02-gdb-basics.md) → [多线程和 core dump](debug/03-gdb-threads-and-core-dumps.md)。

## 按主题找

| 分类 | 内容 |
| --- | --- |
| C/C++ | [资源管理](cpp/resource-management.md)、[线程池](cpp/thread-pool.md) |
| Linux | [进程与线程](linux/process-and-thread.md)、[文件描述符与内存映射](linux/file-descriptors-and-memory.md)、[信号与 IPC](linux/signals-and-ipc.md) |
| 网络 | [TCP/IP 自测](network/tcp-ip-questions.md)、[HTTP](network/http.md)、[Socket 与非阻塞 I/O](network/socket-io.md) |
| 调试 | [进程监控](debug/01-process-monitoring.md)、[GDB 基础](debug/02-gdb-basics.md)、[多线程与 core dump](debug/03-gdb-threads-and-core-dumps.md) |
| BSP | [BSP 概览](bsp/01-bsp-overview.md)、[ARM 启动链](bsp/02-arm-boot-flow.md)、[U-Boot 源码和手动启动](bsp/03-u-boot-source-and-manual-boot.md)、[环境变量与自动启动](bsp/04-u-boot-env-and-autoboot.md)、[内核构建配置](bsp/05-kernel-build-config.md) |
| 驱动 | [Linux 驱动模型：platform 示例](driver/platform-driver-model.md) |
| 实战 | [内存池](labs/memory-pool.md)、[定时器](labs/timers.md)、[EdgeHub 源码随记](projects/edgehub/source-reading.md) |

自测题链接到正文，不重复维护答案。没有验证过的板端功能或性能数据，记为待验证。
