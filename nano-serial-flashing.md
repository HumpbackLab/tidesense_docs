# 使用海思 BurnTool 通过串口烧写 TideSense Nano 固件

[English](en/nano-serial-flashing.md)

本文适用于 **TideSense Nano（Hi3516CV610）**。在 Windows 上使用 ToolPlatform 5.7.14 自带的 BurnTool，通过 UART0 将固件写入板载 SPI NOR，无需 SD 卡或网线。

> **烧写会覆盖 NOR 上的系统和配置，请先备份需要保留的文件。** 接线后让 Nano 保持断电，USB 转串口模块保持连接电脑。点击“烧写”后再给 Nano 上电。

## 一、准备工具和固件

1. 准备一个 **3.3 V 逻辑电平**的 USB 转 TTL 串口模块、连接线和一根给 Nano 供电的 USB-C 线。
2. 下载[海思 ToolPlatform 5.7.14](https://gitcode.com/HiSpark/Hi3516CV610/releases/download/Tools_V1.0.1/ToolPlatform.tar.gz)。逐层解压，找到并完整解压 `ToolPlatform-CAM-5.7.14-win32-x86_64.zip`，保留 `ToolPlatform.exe` 旁的文件和目录。
3. 在 [TideSense 发布页](https://github.com/HumpbackLab/tidesense/releases/latest)下载 `tidesense-nano-<版本号>-nor.tar.gz`。解压到不含中文和空格的目录，例如 `E:\NanoGuide\`。确认 `image` 目录中有 `nor_burn_table.xml` 和下表中的四个镜像，保持它们在同一目录。

| 分区 | 镜像文件 | 起始地址 | 分区大小 |
| --- | --- | --- | --- |
| boot | `boot_image.bin` | 0 | 512 KiB |
| env | `nor_env.bin` | 512 KiB | 512 KiB |
| kernel | `uImage` | 1 MiB | 4 MiB |
| rootfs | `rootfs_hi3516cv610_64k.jffs2` | 5 MiB | 10 MiB |

如果发布包中还有 `openvins-nano.tar.gz`，请保留原压缩包。需要 OpenVINS 时，插入 SD 卡并启动 Nano，再通过 TideConfigurator 的“VIO 部署”页上传。BurnTool 只需要 `image` 目录中的文件。

## 二、连接 UART0，确认串口号

断开 Nano 的 USB-C 和其他电源。找到板上的 **U10（UART0）**，按引脚号连接下表中的三根信号线。TX 和 RX 要交叉连接。

| Nano 的 U10 引脚 | USB 转 TTL 模块 |
| --- | --- |
| 1 · VDD5V | **悬空**，模块的 VCC 也不接 |
| 2 · GND | GND |
| 3 · UART0_RX | TXD |
| 4 · UART0_TX | RXD |

请勿使用 5 V 逻辑电平或 RS-232 电平的串口。Nano 的 USB-C 在本流程中只负责供电，烧写数据经 U10 传输。

1. 将串口模块插入电脑，Nano 暂不上电。
2. 按 `Win + X`，依次打开 **设备管理器 → 端口（COM 和 LPT）**，记下模块对应的 COM 号。可以拔插模块，观察哪个端口随之消失和出现。截图以 `COM5` 为例。
3. 关闭占用该端口的串口终端，保持模块连接电脑。

## 三、选择芯片，打开 BurnTool

运行 `ToolPlatform.exe`。在“芯片选择”窗口中，① 选择 **Hi3516CV610**，② 点击 **确定**。如果直接进入主界面，检查标题栏中的芯片型号，型号不符时从 **芯片** 菜单切换。

<img src="images/nano-burntool/zh-chip.png" width="522" alt="芯片选择窗口，先选 Hi3516CV610，再点击确定">

如果界面为英文，依次点击 ① **File** → ② **Language** → ③ **中文**。ToolPlatform 会重启，若再次提示选择芯片，仍选 **Hi3516CV610**。

在欢迎页点击红框中的 **BurnTool**。

<img src="images/nano-burntool/zh-open.png" width="545" alt="ToolPlatform 中文欢迎页中的 BurnTool 入口">

## 四、设置串口传输

1. 在 **传输方式** 中选择 **串口**。即使模块通过 USB 接入电脑，这里也要选“串口”。
2. 在 **本地 PC 配置 → 串口** 中选上一步查到的 COM 号。
3. 在 **串口配置** 中确认波特率为 `115200`、停止位为 `1bit`、奇偶校验为 `no parity check`。无需填写网络参数。

<img src="images/nano-burntool/zh-serial.png" width="500" alt="步骤 1 选择串口，步骤 3 核对波特率、停止位和奇偶校验">

<img src="images/nano-burntool/zh-port.png" width="365" alt="步骤 2 在本地 PC 配置中选择实际串口号，图中以 COM5 为例">

## 五、导入分区表并烧写

[![按分区烧写，红色编号依次标出了选项卡、XML 路径选项、浏览按钮、四个分区和烧写按钮](images/nano-burntool/zh-burn.png)](images/nano-burntool/zh-burn.png)

1. 切换到 **按分区烧写**。
2. 勾选 **默认采用XML所在路径**。
3. 点击 **分区表文件** 这一行右侧的 **浏览**，选中 `image\nor_burn_table.xml`，点击 **打开**。下方的 **Programmer文件** 留空。
4. 确认 **boot、env、kernel、rootfs** 四行均已勾选，器件类型均为 `spi nor`，文件与第一节的表格一致。地址和长度由 XML 自动填入，保持原值。
5. **确认 Nano 仍然断电**，点击一次 **烧写**。不要点击旁边的“擦除”或“擦除全器件”。
6. 看到“串口已经连接，请给单板上电”提示后，立即接入 Nano 的 USB-C 电源。请在点击“烧写”后的 **15 秒内**完成上电。详见[海思 BurnTool 工具使用指南](https://docs.hisilicon.com/projects/Hi3516CV610/main/tools/ToolPlatform/BurnTool%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97/BurnTool%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97.html)。

## 六、确认烧写完成

串口传输较慢，请保持电脑唤醒，电源和串口线都不要拔。某个分区达到 100% 后，BurnTool 还会继续处理其他分区。等日志中出现以下整组分区的完成提示，再断电或拔线。

```text
Partition burnt completed!
```

关闭 BurnTool 释放串口。要检查启动情况，可用串口终端以 `115200 8N1` 打开同一 COM 口，给 Nano 断电再上电，确认能看到 U-Boot 和 Linux 启动日志。

接下来用 USB-C 数据线把 Nano 连接到电脑，按[快速入门中的 USB RNDIS 步骤](quick-tutorial.md#usb-rndis)配置网络并启动 TideConfigurator。选择 **TideSense Nano**，连接 `192.168.123.98` 即可预览，无需插 SD 卡。

## 常见问题

| 现象 | 处理方法 |
| --- | --- |
| 串口下拉框是灰色的，或端口打不开 | 先选“串口”传输方式。在设备管理器中确认模块已被识别，关闭占用该 COM 口的其他程序。 |
| 出现 `hand shake fail.` 或等待上电超时 | 让 Nano 完全断电，保持模块连接电脑。检查 U10、共地、TX/RX 交叉接线和 COM 号。重新点击“烧写”，按提示在 15 秒内上电。 |
| 导入 XML 后找不到镜像 | 确认已完整解压同一版固件，四个镜像与 XML 同目录。勾选“默认采用XML所在路径”后，重新浏览并打开 XML。 |
