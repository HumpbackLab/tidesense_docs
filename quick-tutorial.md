# TideSense 与 TideSense Nano 快速入门

两款设备共用 USB 网络、开发环境和 TideConfigurator。按板型烧写固件后，从 [USB RNDIS](#usb-rndis) 继续。已有可启动的设备可以跳过烧写。

## 选择固件

装好镜头座和镜头，从 [TideSense 发布页](https://github.com/HumpbackLab/tidesense/releases/latest) 下载对应的文件。

| 板型 | 发布文件 | 烧写与启动 |
| --- | --- | --- |
| TideSense（SG2002，双目） | `tidesense-<版本号>-sdcard.img.xz` | 解压后用 balenaEtcher 等工具将 `.img` 写入 SD 卡，插卡启动。 |
| TideSense Nano（Hi3516CV610，单目） | `tidesense-nano-<版本号>-nor.tar.gz` | 按[串口烧写教程](nano-serial-flashing.md)写入板载 SPI NOR。仅预览时无需 SD 卡。 |

## USB RNDIS

1. 用支持数据传输的 USB 线将设备接到电脑，等系统启动。两款设备都会出现一块 RNDIS 网卡。Windows 10/11 未识别网卡时，按[安装 RNDIS 驱动](#windows-rndis-驱动安装)操作。
2. 在运行 TideConfigurator 的电脑上检查 USB 网卡的 IPv4 地址。若未获得同网段地址，可将**电脑的 USB 网卡**设为 `192.168.123.1`，子网掩码 `255.255.255.0`，网关和 DNS 留空。Windows 可按 `Win + R`，输入 `ncpa.cpl`，右键 RNDIS 网卡，打开 **属性 → Internet 协议版本 4 (TCP/IPv4) → 属性**。
3. 在准备运行配置器的终端中，按下表测试连接。收到回复后按 `Ctrl + C` 停止测试。

| 配置器板型 | 设备 SSH 地址 | 连通性测试 |
| --- | --- | --- |
| TideSense | `192.168.123.99` | `ping 192.168.123.99` |
| TideSense Nano | `192.168.123.98` | `ping 192.168.123.98` |

双目版默认还会出现 [UVC 摄像头](uvc.md)。只想对焦时，可直接打开 Windows **相机** 查看左右画面。Nano 使用下方的网页预览。

## TideConfigurator

配置器运行在电脑上。两款板共用同一个服务，使用发布固件时无需编译板端 SDK。以下以 Ubuntu 24.04 和 Podman 为例，其他安装方式见[共用开发环境](development-environment.md)。

**首次启动**时，在电脑上执行以下命令。已有源码可跳过对应的 `git clone`。在 `tidesense` 根目录拉取最新开发镜像，再进入容器。

```bash
sudo apt update
sudo apt install -y git podman
git clone https://github.com/HumpbackLab/tidesense.git
cd tidesense
git clone https://github.com/HumpbackLab/tide_configurator.git
podman pull ghcr.io/humpbacklab/tidesense-dev:ubuntu24.04
./setup.sh
```

首次进入容器时，看到 `Preparing bundled Kalibr environment` 请等待初始化完成。出现命令提示符后，联网构建网页并启动服务。

```bash
cd tide_configurator
npm --prefix frontend ci
npm --prefix frontend run build
./run.sh
```

**以后启动**时，在电脑的 `tidesense` 根目录执行一条命令即可。

```bash
./setup.sh -lc './tide_configurator/run.sh'
```

保持终端运行，浏览器打开 <http://127.0.0.1:8765>。选择上表中的板型，核对 SSH 地址，输入用户名 `root` 和发布固件的默认密码 `tidesense`，点击 **连接设备**。切换板型时先断开当前连接，无需重启配置器。

## 预览和对焦

1. **双目版**若正在运行 UVC，先关闭 Windows 相机，在配置器的 **设置** 页点击 **停止当前 UVC**，等待 USB 网络重新连接。要关闭开机自动预览，在 **开机启动** 中将 **启动程序** 设为 **None（不启动）**，点击 **保存开机设置**，下次开机生效。**Nano** 直接进入下一步。
2. 打开 **数据录制** 或 **相机标定**，点击 **启动预览**。双目版检查左右两幅图，Nano 检查单幅图。
3. 转动镜头直至画面清晰，再拧紧固定圈。双目版需分别调整两颗镜头。

## 试跑 VIO（可选）

- **TideSense** 使用 SD 卡预装的 SchurVINS。在 **VIO 部署** 勾选 **ROS 2 VIO 消息**，选择输出坐标系并按实际安装方向填写双目安装角，点击 **启动 VIO** 查看轨迹。另见[接收 ROS 2 与串口 MAVLink 数据](vio-output.md)。
- **TideSense Nano** 录制数据或运行 OpenVINS 时需要 SD 卡。关机后插入 FAT32 格式的 SD 卡，重新上电并连接。在 **VIO 部署 → 选择本地发布包** 选中 Nano 发布包内的 `openvins-nano.tar.gz`，保持压缩状态，点击 **上传并部署**，完成后点击 **启动 VIO**。

随包标定仅供试跑。正式使用前，请按[相机与 IMU 标定](calibration.md)为本机重新标定并应用结果。Nano 运行 OpenVINS 时使用原生 640×400 模式，标定时请选择相同模式。

## Windows RNDIS 驱动安装

两款设备在 Windows 10/11 上的安装步骤相同。如果 USB 网卡已被识别，可直接返回 [USB RNDIS](#usb-rndis) 检查 IP 地址。

1. 保持设备与电脑连接，按 `Win + X`，打开“设备管理器”。
2. 在“其他设备”或“网络适配器”中找到对应的 USB 网络设备。无法确认时，可拔插 USB
   观察哪一项随之消失和出现。
3. 右键该设备，选择“更新驱动程序”。
4. 选择“浏览我的电脑以查找驱动程序”。
5. 选择“让我从计算机上的可用驱动程序列表中选取”。
6. 如果 Windows 要求选择设备类型，选择“网络适配器”。
7. 制造商选择“Microsoft”，型号选择“Remote NDIS Compatible Device”或
   “USB RNDIS Adapter”，然后点击“下一步”。
8. 如果出现兼容性警告，确认所选型号为 RNDIS 网络适配器后继续安装。
9. 安装完成后，设备应移动到“网络适配器”分类。拔插一次 USB，等待网络重新连接。
