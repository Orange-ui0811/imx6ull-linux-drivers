# i.MX6ULL Linux 驱动学习

正点原子 ALPHA 开发板个人学习副本。例程和 Linux 内核摘录保留原作者信息及许可。板上环境为 ARMv7、Linux 4.1.15，串口 115200 8N1。

## 从点灯开始

1. [裸机 LED](baremetal/02_ledc/main.c) 和 [启动代码](baremetal/02_ledc/start.S) 可配合 [实验日志](notes/2026-11-23-imx6ull-led.md) 阅读。先找 GPIO1_DR 的第 3 位。
2. 对比 [寄存器映射](drivers/03_newchrled/newchrled.c)、[设备树 reg](drivers/04_dtsled/dtsled.c)、[GPIO 接口](drivers/05_gpioled/gpioled.c)、[蜂鸣器](drivers/06_beep/beep.c)。从 [应用](drivers/05_gpioled/ledApp.c) 的 write 跟到驱动回调。应用写入一个二进制字节，1 开、0 关。
3. [驱动例程](drivers/) 07–10 看并发，11–16 看按键、定时器、中断和等待队列，17–20 看平台匹配和输入子系统，21–28 看总线与其他子系统。另有 [入门笔记](notes/linux-driver-basics.docx) 和 [裸机例程](baremetal/)。
4. 从 [字符设备打开流程](linux-reference/fs/char_dev.c) 跟到 [GPIO 框架](linux-reference/drivers/gpio/gpiolib.c) 和 [i.MX 控制器](linux-reference/drivers/gpio/gpio-mxc.c)。[设备树](linux-reference/arch/arm/boot/dts/) 来自教程 ALPHA V2.4 及以后版本配套 linux-imx-rel_imx_4.1.15_2.1.0_ga_alientek 源码包，仅作对照。实际板型、内核配置和启动 DTB 要在板上确认。

## 在另一台电脑上学习

登录有权限的 GitHub 账号后克隆。部分源码注释采用 GBK，乱码时在 VS Code 用 GBK 重新打开。建议在 Linux 或 WSL 的 Linux 文件系统中构建。

```sh
git clone https://github.com/Orange-ui0811/imx6ull-linux-drivers.git
cd imx6ull-linux-drivers/drivers/05_gpioled
arm-linux-gnueabihf-gcc -Wall ledApp.c -o ledApp
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- KERNELDIR=/path/to/prepared-linux-imx
```

将 KERNELDIR 换成与板上内核匹配、已配置和构建的完整内核目录。另备 ARM 交叉工具链、板卡原理图和实际启动的 DTS/DTB。内核摘录缺少完整编译依赖。加载例程前检查以下信息。

```sh
uname -a
cat /proc/device-tree/model
ls /proc/device-tree/gpioled /proc/device-tree/beep
```

05 和 06 按路径查找节点，分别读取 led-gpio 和 beep-gpio，需配套引脚复用。先检查当前 DTB 是否包含实验节点。例程保留教学原貌，重点复查 write 长度、用户拷贝返回值和资源释放。工具目录保留 imxdownload 源码，镜像和编译产物另行生成。
