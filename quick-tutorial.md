# 快速入门

> **TideSense Nano（Hi3516CV610）** 请按[使用海思 BurnTool 通过串口烧写 Nano 固件](nano-serial-flashing.md)操作。下文的 SD 卡镜像适用于 TideSense（SG2002）。

（贴片/焊接完成后，安装好镜头座与镜头）
- 下载最新SD卡发布文件，并烧录到SD卡中：https://github.com/HumpbackLab/tidesense/releases/latest
- 使用USB线缆连接设备到电脑，此时应能识别一个RNDIS设备和一个UVC设备，如果未识别，参考附录。
- 此时可以使用电脑上的相机应用（Win10/Win11），预览图像，确认硬件没问题。
- 根据预览图像拧动镜头来对焦，直到左右相机视野都足够清晰，使用固定圈固定此时镜头位置，防止松动
- 下一步开发：下载代码：https://github.com/HumpbackLab/tidesense 部署开发环境（强烈建议使用 Podman 和 TideSense 已发布的开发镜像，以确保环境一致）
- 编译并运行 [TideConfigurator](https://github.com/HumpbackLab/tide_configurator)。
- 使用网页访问TideConfigurator，连接设备: 192.168.123.99, 用户名：root, 密码：tidesense
- 后续如果要关闭UVC模式自动启动，在 开机设置  页面，将启动项设置为None 即可。重启设备生效。
- 进入 **VIO 部署** 页，勾选 **ROS 2 VIO 消息**，选择输出坐标系并按实际安装方向填写双目安装角。点击 **启动 VIO**，确认网页上能看到轨迹。SchurVINS 会使用 SD 卡上的预标定文件，安装和对焦差异可能导致轨迹发散，请为每台设备单独[标定](calibration.md)。
- 需要在自己的程序或飞控上接收数据时，参阅[接收 TideSense 的 ROS 2 和串口 MAVLink 数据](vio-output.md)。


# 附录：Win10/11安装RNDIS驱动

## 手动指定 RNDIS 驱动
如果设备出现在“其他设备”中、带有黄色感叹号，或者被识别为未知 USB 设备，可手动使用
Windows 自带的 RNDIS 驱动：

1. 保持 TideSense 与电脑连接，按 `Win + X`，打开“设备管理器”。
2. 在“其他设备”或“网络适配器”中找到 TideSense 对应设备。无法确认时，可拔插 USB
   观察哪一项随之消失和出现。
3. 右键该设备，选择“更新驱动程序”。
4. 选择“浏览我的电脑以查找驱动程序”。
5. 选择“让我从计算机上的可用驱动程序列表中选取”。
6. 如果 Windows 要求选择设备类型，选择“网络适配器”。
7. 制造商选择“Microsoft”，型号选择“Remote NDIS Compatible Device”或
   “USB RNDIS Adapter”，然后点击“下一步”。
8. 如果出现兼容性警告，确认所选型号为 RNDIS 网络适配器后继续安装。
9. 安装完成后，设备应移动到“网络适配器”分类。拔插一次 USB，等待网络重新连接。
