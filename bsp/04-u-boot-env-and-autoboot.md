# U-Boot启动参数、环境变量与自动启动机制
> 开发板上电后，U-Boot如何找到内核、设备树和根文件系统，并启动linux

## bootcmd和bootargs:两个最重要的启动变量
> bootcmd是U-Boot自动执行的启动命令，U-Boot使用
> bootargs是传递给linux内核的启动参数，kernel使用

命令`setenv bootcmd 'mmc dev 0; fatload mmc 0:1 ${kernel_addr_r} Image; fatload mmc 0:1 ${fdt_addr_r} board.dtb; booti ${kernel_addr_r} - ${fdt_addr_r}'`
含义是：选择mmc设备，读取镜像，读取dtb，执行booti，启动linux。
`run bootcmd`表示执行保存的命令。
命令`setenv bootargs 'console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait rw'`
表示设置linux控制台，指定根文件系统，等待根设备出现，以读写方式挂载根文件系统。

---

## U-Boot环境变量存储在哪里
> 不一定保存在某个普通文件中

---

## boot.scr:通过脚本自动启动linux
> 如果启动命令越来越多，全部写在 bootcmd 里就不方便维护。
> U-Boot可以使用启动脚本
比如
```bash
echo "Starting Linux..."

setenv bootargs 'console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait rw'

fatload mmc 0:1 ${kernel_addr_r} Image
fatload mmc 0:1 ${fdt_addr_r} board.dtb

booti ${kernel_addr_r} - ${fdt_addr_r}
```
在linux主机上面使用mkimage将其封装为U-Boot脚本镜像：
```bash
mkimage -A arm64 -T script -C none \
  -n "Linux boot script" \
  -d boot.cmd boot.scr
```
mkimage通常来自u-boot-tools
生成boot.scr不是普通纯文本文件，是带有U-Boot镜像头的脚本
可以类似方式执行
```bash
fatload mmc 0:1 ${scriptaddr} boot.scr
source ${scriptaddr}
```

---

## extlinux.conf:更容易维护的启动配置
例如：`/extlinux/extlinux.conf`
典型配置
```text
DEFAULT linux
TIMEOUT 30

LABEL linux
    LINUX /Image
    FDT /dtb/board.dtb
    APPEND console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait rw
```
LINUX 指定内核镜像。
FDT 指定设备树。
APPEND 指定内核启动参数。
DEFAULT 指定默认启动项。
TIMEOUT 设置菜单等待时间，单位通常为十分之一秒。

---

## FIT Image:把多个启动组件组织在一起
前面看到kernel和dtb是两个独立文件，但有些使用FIT(Flattened Image Tree)格式，多个组件组织为一个镜像
例如：
```text
fitImage
├── Kernel
├── DTB A
├── DTB B
└── initramfs（可选）
```

---

接下来：[ARM64 内核构建和板级配置](05-kernel-build-config.md)。
