# ARM Soc 上电启动流程
## 完整启动流程

> 典型启动流程：Boot ROM片内固化程序，寻找可启动程序 -> SPL早期加载器，初始化DDR，加载后续启动组件 -> TF-A建立EL3安全运行时服务 -> U-Boot,加载kernel，dtb，initramfs -> 内核 -> 用户空间

---

## BootROM:CPU上电的第一段程序
存在一小块只读区域，保存芯片写入的启动代码，cpu复位，会自动执行，其任务包括
- 判断启动模式
- 确定从sd卡，emmc，spiflash哪些设备寻找启动程序
- 按照芯片规定的格式读取早期启动镜像
- 将控制权给下一阶段

> 不是内核也不是U-BOOT，为固化代码

刚开始不直接加载内核，因为要先初始化嘛，早期资源比较有限

---

## SPL为什么需要初始化DDR
SPL 是 Secondary Program Loader，常见于 U-Boot 启动体系。它通常比完整的 U-Boot 小得多，可以在片内 SRAM 中运行。
通过spl初始化DDR，SPL早期可以初始化时钟和串口，将后续组件加载到合适的内存地址，转交执行控制权
DDR不能直接使用，因为它需要一系列的初始化工作

---

## TF-A:ARM64的异常级别与安全固件
**TF-A是Trusted Firware-A**

ARM64的异常级别示例
- EL3 安全监控与固件：典型TF-A运行级别 *cpu电源管理：低功耗*
- EL2 虚拟化管理：hypervisor
- EL1 操作系统内核：lernel运行
- EL0 用户空间：普通应用程序

---

## U-Boot:真正负责启动linux的组件
到了U-Boot阶段，DDR通常可以使用了
U-Boot可以实现：
- 初始化必要外设
- 访问sd卡,emmc,网络等启动介质
- 读取linuxkernel镜像
- 读取dtb
- 设置启动参数
- 将控制权交给linux内核

### U-Boot如何启动内核
可以使用`booti ${kernel_addr_r} - ${fdt_addr_r}`,kernel_addr_r 内核镜像在内存中的地址，fdt_addr_r DTB在内存中的地址。
### kernel与dtb为什么分开

> Kernel 包含操作系统的通用内核逻辑。DTB 描述板级硬件信息

---

## Linux Kernel从哪里开始运行
对于ARM64，内核会先执行架构相关的入口代码，中间还有异常级别处理、页表准备、MMU 配置和运行环境建立等步骤，具体符号与流程也会随内核版本变化。
start_kernel()负责启动linux内核的大量核心子系统，包括：内存管理，中断调度，定时器，驱动模型，后续初始化流程。