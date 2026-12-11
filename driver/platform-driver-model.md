# Linux 驱动模型：以 platform 总线为例

> 下文的 `platform_device` 匹配链路是 platform 设备示例。I²C 芯片由 I²C 子系统枚举为 `i2c_client`，与 `i2c_driver` 匹配；不是所有设备树节点都直接变成 platform 设备。板级启动资料见 [BSP](../bsp/01-bsp-overview.md)。

**设备树 (描述硬件) → 转换为 platform_device → 注册到平台总线 → 与 platform_driver 匹配 → 调用 probe → 在 probe 中初始化硬件并注册字符设备 (或其他子系统接口) → 用户空间通过 /dev 节点和 file_operations 访问硬件；移除时调用 remove 清理。**

> 总线 (Bus)：一个虚拟的“中介”或“匹配器”。它维护着两条链表：一条挂载所有注册的设备，另一条挂载所有注册的驱动。当有新的设备或驱动加入时，总线负责判断二者是否匹配。

> 设备 (Device)：描述硬件资源的数据结构，例如寄存器的物理地址、中断号、时钟等。它“声明”了硬件的存在和规格。

> 驱动 (Driver)：操作硬件的代码逻辑，包含初始化、读写、控制硬件的函数。它“声明”了自己能支持哪些设备。

> bus如何识别deviceTree 如然后转化为platform_device，注册到bus上面，compatible是设备身份证，驱动通过匹配这个字符认领设备

> probe是驱动接管设备的时刻，可以获取设备资源，初始化硬件，向内核注册字符设备，让用户能访问硬件，remove则是清理，当设备移除是，内核调用remove。

> platform_driver与字符设备的关系，底层为驱动，负责硬件相关操作；上层为字符设备驱动，负责软件接口，实现file_operations(open, read, write, ioctl),向用户空间提供/dev/xxx设备节点访问操作，而read/write最终调用底层的platform_driver提供的硬件收发函数。

> probe是连接两层的桥梁，probe初始化后，会注册一个字符设备，（通过cdev_add），将底层硬件暴露给用户空间

> cdev的核心作用是充当file_operations与设备号之间的中间人，绑定cdev与file_operations`cdev_init(&my_cdev, &my_fops);`,将cdev与设备号加入内核`cdev_add(&my_cdev, dev, 1);`，于是建立设备号dev->cdev->my_fops,在probe中完成。

> 用户空间->dev_t->内核根据设备号找到cdev->内核根据cdev找到ops指针，找到函数指针

```cpp
/* ===== 1. 驱动私有数据结构 ===== */
struct my_dev {
    void __iomem *reg_base;   // probe 中映射的寄存器基址
    int irq;
    struct cdev cdev;
    dev_t dev_num;
    struct class *class;
    // ... 其他硬件资源
};

/* ===== 2. open/read/write/release 函数实现（独立函数） ===== */
static int my_open(struct inode *inode, struct file *file)
{
    struct my_dev *dev = container_of(inode->i_cdev, struct my_dev, cdev);
    file->private_data = dev;           // 让 read/write 也能拿到 dev
    // 可选的硬件准备操作
    return 0;
}

static ssize_t my_read(struct file *file, char __user *buf,
                       size_t count, loff_t *ppos)
{
    struct my_dev *dev = file->private_data;
    // 使用 dev->reg_base 等资源读硬件
    return count;
}

static ssize_t my_write(struct file *file, const char __user *buf,
                        size_t count, loff_t *ppos)
{
    struct my_dev *dev = file->private_data;
    // 写硬件
    return count;
}

static int my_release(struct inode *inode, struct file *file)
{
    return 0;
}

/* ===== 3. file_operations 实例（独立定义） ===== */
static const struct file_operations my_fops = {
    .owner   = THIS_MODULE,
    .open    = my_open,
    .read    = my_read,
    .write   = my_write,
    .release = my_release,
};

/* ===== 4. probe / remove（只做资源管理和注册） ===== */
static int my_platform_probe(struct platform_device *pdev)
{
    struct my_dev *dev;
    int ret;

    // 分配驱动私有数据
    dev = devm_kzalloc(&pdev->dev, sizeof(*dev), GFP_KERNEL);
    if (!dev)
        return -ENOMEM;

    // 映射寄存器、申请中断等硬件资源
    dev->reg_base = devm_platform_ioremap_resource(pdev, 0);
    if (IS_ERR(dev->reg_base))
        return PTR_ERR(dev->reg_base);

    // 分配设备号
    ret = alloc_chrdev_region(&dev->dev_num, 0, 1, "my_dynamic_device");
    if (ret < 0)
        return ret;

    // 初始化 cdev 并绑定 my_fops（这里只是"引用"my_fops）
    cdev_init(&dev->cdev, &my_fops);
    dev->cdev.owner = THIS_MODULE;
    ret = cdev_add(&dev->cdev, dev->dev_num, 1);
    if (ret < 0) {
        unregister_chrdev_region(dev->dev_num, 1);
        return ret;
    }

    // 创建设备节点
    dev->class = class_create(THIS_MODULE, "my_class");
    device_create(dev->class, NULL, dev->dev_num, NULL, "my_dynamic_device");

    // 把 dev 挂到 platform_device 上，remove 时能取回
    platform_set_drvdata(pdev, dev);

    return 0;
}

static int my_platform_remove(struct platform_device *pdev)
{
    struct my_dev *dev = platform_get_drvdata(pdev);

    device_destroy(dev->class, dev->dev_num);
    class_destroy(dev->class);
    cdev_del(&dev->cdev);
    unregister_chrdev_region(dev->dev_num, 1);
    return 0;
}

/* ===== 5. 平台驱动注册 ===== */
static const struct of_device_id my_of_match[] = {
    { .compatible = "myvendor,mydevice" },
    { }
};
MODULE_DEVICE_TABLE(of, my_of_match);

static struct platform_driver my_platform_driver = {
    .probe  = my_platform_probe,
    .remove = my_platform_remove,
    .driver = {
        .name = "my_platform_device",
        .of_match_table = my_of_match,
    },
};
module_platform_driver(my_platform_driver);
```
