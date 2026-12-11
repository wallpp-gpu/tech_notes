# U-Boot 源码结构与手动启动

环境变量和自动启动见 [下一篇](04-u-boot-env-and-autoboot.md)。
## U-Boot源码目录结构

|目录|作用|
|:---|:---|
|arch/|ARM、RISC-V 等架构相关代码|
|board/|开发板特定初始化和配置代码|
|common/|通用启动流程及命令相关代码|
|configs/|各种开发板的 defconfig|
|drivers/|UART、MMC、SPI、GPIO 等驱动|
|dts/|U-Boot 使用的设备树相关文件|
|env/|环境变量存储与管理|
|include/|头文件及部分板级配置|
|lib/|通用库和辅助功能|
|tools/|镜像制作等主机端工具|

---

## U-Boot如何选择开发板
常见入口`make <board_name>_defconfig`，执行配置后，构建系统生成`.config`
defconfig,Kconfig,Makefile的关系：configs/xxx_defconfig(开发板基础配置) -> Kconfig到.config(解析配置项及其依赖关系) -> Makefile(根据配置选择编译目标) -> U-Boot编译产物

---

## U-Boot常用命令
> U-Boot提供命令行环境，通常通过串口中断自动启动流程后进入，典型提示符`=>`。、

|命令|作用|
|:---|:---|
|help|查看支持命令|
|version|看版本|
|printenv|看环境变量|
|setenv|修改当前运行环境的变量|
|mmc list|查看MMC控制器|
|mmc dev|查看MMC设备|
|mmc part|查看分区信息|
|fatload|从FAT文件系统加载文件|
|ext4load|从ext4文件系统加载文件|
|booti|启动arm64 linux lmage|
|bootm|启动支持的封装镜像|

- bootcmd:自动启动时执行的命令
- bootargs:传递给linux的内核启动参数
- kernel_addr_r:常用内核加载地址变量
- fdt_addr_r:常用设备树加载地址变量

---

## U-Boot如何加载Linux内核
假设使用sd卡，内核镜像和dtb位于一个FAT分区中，一个简化的加载流程可能是：
> MMC 驱动（U-Boot）从 SD/eMMC 等介质读取镜像
```
mmc dev 0   选择MMC设备
fatload mmc 0:1 ${kernel_addr_r} Image   将内核镜像加载到内存
fatload mmc 0:1 ${fdt_addr_r} board.dtb   将设备树加载到内存
booti ${kernel_addr_r} - ${fdt_addr_r}   启动linux内核
```

---

## bootargs:U-Boot如何告诉linux根文件系统在哪

`setenv bootargs 'console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait rw'`
这条命令设置了内核启动参数
console=ttyS0,115200:指定内核控制台及其波特率
root=/dev/mmcblk0p2:指定根文件系统所在设备
rootwait:等待根设备出现
rw:尝试以读写方式挂载根文件系统

---
