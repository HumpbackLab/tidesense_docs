# 接收 TideSense 的 ROS 2 和串口 MAVLink 数据

双目版 TideSense 在板上运行 SchurVINS。电脑或机器人可通过 USB 网卡订阅 ROS 2，飞控或其他串口设备可从 U10 读取 MAVLink 2。两路可同时开启，共用位姿和坐标系。只用串口时，接收端无需安装 ROS 2。
(要求tidesense固件在v0.2.0以上)

## 在 TideConfigurator 开启输出

按[快速入门](quick-tutorial.md)连接设备，完成[标定](calibration.md)。在 **VIO 部署** 页停止正在运行的 VIO，按需勾选下列选项。

| 选项 | 接收端得到的数据 |
| --- | --- |
| ROS 2 VIO 消息 | 位姿和跟踪状态 |
| ROS 2 双目图像 | 左右两路 JPEG，需先开启 ROS 2 VIO 消息 |
| 串口 MAVLink | 一路 `ODOMETRY`，可单独开启。仅开串口时网页没有实时轨迹 |

选择输出坐标系，按实际安装方向填写双目安装角，再点 **启动 VIO**。启动时会自动保存。需要开机运行时，先点 **保存 VIO 配置**，再到 **设置 → 开机启动** 选择 VIO。
## 通过 ROS 2 订阅

### 自动发现并读取第一帧

新版双目固件通过 USB 网卡组播发现 ROS 2 节点，话题数据通过单播发送。VIO 运行后，接收机连上 USB 网络即可订阅。接收机的 `ROS_DOMAIN_ID` 需与设备一致，默认是 `0`。

以 Ubuntu 22.04 和 ROS 2 Humble 为例，在接收机上新开终端执行以下命令。

```bash
source /opt/ros/humble/setup.bash
ros2 topic list --no-daemon --spin-time 3 -t
ros2 topic echo --no-daemon /tidesense/tracking std_msgs/msg/Bool --qos-reliability best_effort --once
ros2 topic echo --no-daemon /tidesense/pose geometry_msgs/msg/PoseStamped --qos-reliability best_effort --once
```

正常跟踪时应看到 `data: true`，随后是带 `header.frame_id`、位置和姿态的消息。去掉 `--once` 可持续查看，按 Ctrl+C 退出。若一直等不到位姿，先检查 `tracking` 是否为 `true`。四个话题均使用 **best effort**，自编节点可使用 `qos_profile_sensor_data`。

| 话题 | 消息类型 | 内容 |
| --- | --- | --- |
| `/tidesense/tracking` | `std_msgs/msg/Bool` | `data=false` 时暂停发布位姿 |
| `/tidesense/pose` | `geometry_msgs/msg/PoseStamped` | `pose.position` 单位为米，`pose.orientation` 为四元数，顺序为 x、y、z、w |
| `/tidesense/cam0/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | 左图，`cam0_optical_frame` |
| `/tidesense/cam1/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | 右图，`cam1_optical_frame` |

开启双目图像后可用下列命令查看左图消息头和格式。将 `cam0` 换为 `cam1` 可检查右图。

```bash
ros2 topic echo --no-daemon /tidesense/cam0/image_raw/compressed sensor_msgs/msg/CompressedImage --qos-reliability best_effort --no-arr --once
```

### 如果找不到话题

- 检查 USB 网卡是否连通、是否勾选了 ROS 2 VIO 消息、两端 ROS 域是否一致，以及防火墙是否允许组播。检查终端是否启用了仅本机通信，或仍在加载旧版固定对端配置。
- 多网卡电脑上，Cyclone DDS 可能选中其他网卡。用 `ip -br addr` 查看 USB 网卡名。需要时安装 `ros-humble-rmw-cyclonedds-cpp`，将下例的 `eth3` 替换为实际网卡名，执行后再试上面的话题命令。

```bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export CYCLONEDDS_URI='<CycloneDDS><Domain><General><Interfaces><NetworkInterface name="eth3"/></Interfaces><AllowMulticast>spdp</AllowMulticast></General></Domain></CycloneDDS>'
```

### 在 Python 中接收

将以下代码保存为 `read_ros.py`，在上面配置好的终端运行 `python3 read_ros.py`。只需位姿时可删除订阅图像的 `for` 循环。

```python
import rclpy
from rclpy.qos import qos_profile_sensor_data as qos
from geometry_msgs.msg import PoseStamped
from std_msgs.msg import Bool
from sensor_msgs.msg import CompressedImage

def on_pose(msg):
    p, q = msg.pose.position, msg.pose.orientation
    print(msg.header.frame_id, "xyz", p.x, p.y, p.z, "xyzw", q.x, q.y, q.z, q.w)

def on_image(msg):
    print(msg.header.frame_id, msg.format, len(msg.data), "bytes")

rclpy.init()
node = rclpy.create_node("tidesense_reader")
node.create_subscription(Bool, "/tidesense/tracking", lambda m: print("tracking", m.data), qos)
node.create_subscription(PoseStamped, "/tidesense/pose", on_pose, qos)
for cam in ("cam0", "cam1"):
    node.create_subscription(CompressedImage, f"/tidesense/{cam}/image_raw/compressed", on_image, qos)

try:
    rclpy.spin(node)
except KeyboardInterrupt:
    pass
finally:
    node.destroy_node()
    rclpy.try_shutdown()
```

`bytes(msg.data)` 是完整 JPEG 码流，保留相机安装方向，未去畸变。可在 `on_image` 中用 `cv2.imdecode(numpy.frombuffer(msg.data, numpy.uint8), cv2.IMREAD_GRAYSCALE)` 解码，需先执行 `import cv2, numpy`。左右图各用自己的采集时间，按相近的 `header.stamp` 配对。位姿时间还应用了相机与 IMU 的标定偏移，三者时间戳可能不同。

## 通过串口接收 MAVLink 2

### 接线和参数

断电后确认两端 UART 逻辑电平兼容。台架测试可用 USB 转 TTL 串口模块。单向接收只接以下两根线，避免用串口模块给板卡供电。

| TideSense U10 | USB 转串口模块或飞控 |
| --- | --- |
| UART1 TX | RX |
| GND | GND |

- 板端设备为 `/dev/ttyS1`。
- 使用 8N1、无流控。两端波特率一致，可选 115200、230400、460800、921600。配置器默认 115200，系统 ID 默认 1。
- 板端单向发送 [MAVLink 2 ODOMETRY（消息 ID 331）](https://mavlink.io/en/messages/common.html#ODOMETRY)，组件 ID 为 197。直接读取消息，**不要调用 `wait_heartbeat()`**，该输出不发心跳。

### 接入 PX4 或者其他支持Mavlink的飞控

选择 **FRD**，系统 ID 与飞控一致。按 [PX4 串口配置](https://docs.px4.io/main/en/peripherals/mavlink_peripherals)将所接端口分配给 MAVLink，设置匹配的波特率。拆桨后在飞控控制台运行 `listener vehicle_visual_odometry 5`，检查位置变化和方向。

**收到消息不代表 EKF2 已融合。** [PX4 外部视觉指南](https://docs.px4.io/main/en/ros/external_position_estimation)建议的 30–50 Hz。建议开启IMU预测输出，将20hz的vio输出通过IMU插值预测到40hz输出。
