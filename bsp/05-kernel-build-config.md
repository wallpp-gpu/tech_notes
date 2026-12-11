# ARM64 内核构建和板级配置

## arch/arm64:arm64内核启动
启动阶段使用汇编，c语言程序运行环境还没有完全建立，arch/arm64/kernel/head.S*建立内核运行条件*->start_kernel()->rest_init()*创建后续初始化任务并启动调度流程*->kernel_init*完成初始化并启动用户空间*.
内核启动失败，需要分析是start_kernel()之前：可能涉及早期启动，内存分布，mmu，估计交接；
                      start_kernel()之后，可能涉及内核子系统，驱动初始化，根文件系统等。

---

## drivers：设备目录
> 控制器驱动：iic `drivers/i2c/busses/`
> 外设驱动：mpu6050 `drivers/iio/imu/inv_mpu6050/`
> 基础资源驱动：`drivers/clk/,drivers/pinctrl/,drivers/regulator/,drivers/reset/`

---

## 设备树源码位置
> 常见位置`arch/arm64/boot/dts/`
**不同厂商会有不同的子目录**
DTS和DTSI关系：
```text
SoC.dtsi
   │
   ├── 描述 SoC 通用硬件
   │
   └── Board.dts
          └── 描述开发板具体连接方式
```
.dtsi主要描述可复用的Soc硬件
.dts主要描述具体开发板
.dtb是编译后的二进制设备树
这是linuxbsp适配能够复用大量已有代码的原因
因为同一个 SoC 可以被用于不同的开发板。
SoC 内部控制器通常相同，但开发板上的外设连接、引脚使用和电源设计可能不同。

---

## Kconfig,Makefile,defconfig的作用
要让linux支持一个新的i2c控制器驱动，只把文件放进`drivers/i2c/busses/`还不够
1. 还要在Kconfig中声明配置选项
2. 在Makefile中加入编译规则
3. 在内核配置中启用对应驱动（将驱动加入内核）
4. 在设备树中描述硬件
5. 确认运行时资源和驱动匹配正常

---

## 真正做BSP移植时，先修改什么目录
一般不需要从头修改head.S
更合理顺序是：

1. 确认内核版本和SoC支持情况，arch/arm64/，drivers/
2. 确认开发板设备树，arch/arm64/boot/dts/
3. 配置内核功能与驱动，Kconfig，defconfig
4. 编译Kernel，DTB，模块，顶层Makefile
5. 配合U-Boot启动，U-Boot启动配置
6. 分析日志和硬件资源，dmesg，sysfs，debugfs

---

## CONFIG_MY_DRIVER=y、m、n 有什么区别？

这里的 CONFIG_MY_DRIVER 可以有三种状态。
|配置|含义|编译结果|
|:---|:---|:---|
|y|内建驱动|编译进 Linux 内核|
|m|模块驱动|生成 .ko 内核模块|
|n|不启用|不编译该驱动|

> y挂载根文件系统前，m系统启动后，n不需要编译
