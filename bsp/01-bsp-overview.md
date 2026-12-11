# 什么是bsp
## 1.bsp与驱动开发区别

> bsp开发解决linux内核如何成功运行，正确识别硬件，让操作系统适配具体硬件平台的软件与配置

## 2.linux BSP 的整体结构
**启动结构**
*Soc Boot ROM -> 早期启动固件 -> U-BOOT/Bootloader -> linux kernel + device tree -> rootfs + init -> 应用程序*

## 3.内核与设备树的配合

> 驱动匹配成功后，通常会执行 probe()，获取寄存器、中断、时钟等资源，完成设备初始化。

BSP 关注设备树描述设备，status有没有允许启动，compatible是否匹配，probe是否成功，驱动是否编译进内核

```dts
uart0: serial@10000000 {
    compatible = "vendor,soc-uart";
    reg = <0x10000000 0x1000>;
    interrupts = <0 32 4>;
    status = "okay";
};
```