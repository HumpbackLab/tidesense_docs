---
title: 'Receive TideSense VIO Data over ROS 2 or Serial MAVLink'
description: Subscribe to ROS 2 pose, tracking and stereo image topics or connect TideSense to a MAVLink flight controller over UART.
---

# Receive TideSense VIO data over ROS 2 or serial MAVLink

The stereo TideSense runs SchurVINS on board. A computer or robot can subscribe to ROS 2 topics over USB networking. A flight controller or serial receiver can read MAVLink 2 on U10. Both outputs can run together and share the same pose and coordinate frame. A serial-only receiver needs no ROS installation.

**Requires TideSense firmware v0.2.0 or later.**

## Enable outputs in TideConfigurator

Connect the device using the [quick start](quick-tutorial.md) and [calibrate it](calibration.md). On **VIO Deployment**, stop any running VIO session and select the outputs you need.

| Option | What the receiver gets |
| --- | --- |
| ROS 2 VIO messages | Pose and tracking status |
| ROS 2 stereo images | Left and right JPEG streams. Enable ROS 2 VIO messages first. |
| Serial MAVLink | One `ODOMETRY` stream. With only serial enabled the web interface has no live trajectory. |

Choose an output frame, enter the stereo mounting angles and click **Start VIO**. Starting also saves the settings. To start at boot, click **Save VIO Configuration** and select VIO under **Settings → Startup**.

## Subscribe with ROS 2

### Discover the board and read one sample

TideSense uses multicast to discover ROS 2 nodes on the USB network and sends topic data over unicast. Once VIO is running, connect the receiver to the USB network to subscribe. Use the same `ROS_DOMAIN_ID` as the board (default `0`).

For Ubuntu 22.04 with ROS 2 Humble, run the following commands in a fresh terminal.

```bash
source /opt/ros/humble/setup.bash
ros2 topic list --no-daemon --spin-time 3 -t
ros2 topic echo --no-daemon /tidesense/tracking std_msgs/msg/Bool --qos-reliability best_effort --once
ros2 topic echo --no-daemon /tidesense/pose geometry_msgs/msg/PoseStamped --qos-reliability best_effort --once
```

With tracking active, expect `data: true` followed by a pose message with `header.frame_id`, position and orientation. Omit `--once` to keep reading and press Ctrl+C to exit. If no poses arrive, check that `tracking` is `true`. All four publishers use **best effort**. Use `qos_profile_sensor_data` in your subscriber.

| Topic | Message type | Contents |
| --- | --- | --- |
| `/tidesense/tracking` | `std_msgs/msg/Bool` | Pose publication pauses while `data=false` |
| `/tidesense/pose` | `geometry_msgs/msg/PoseStamped` | `pose.position` in meters and `pose.orientation` as a quaternion in x, y, z, w order |
| `/tidesense/cam0/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | Left image, `cam0_optical_frame` |
| `/tidesense/cam1/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | Right image, `cam1_optical_frame` |

With stereo output enabled, check the left image header and format. Replace `cam0` with `cam1` for the right image.

```bash
ros2 topic echo --no-daemon /tidesense/cam0/image_raw/compressed sensor_msgs/msg/CompressedImage --qos-reliability best_effort --no-arr --once
```

### If no topics appear

- Check that the USB network is up and ROS 2 VIO messages are enabled. Make sure both ends use the same ROS domain and the firewall allows multicast. Check whether the terminal restricts ROS 2 to localhost or still loads an old static peer configuration.
- On a computer with several network adapters, Cyclone DDS may choose a different interface. Use `ip -br addr` to find the USB interface. If needed, install `ros-humble-rmw-cyclonedds-cpp` and run the following with your interface name in place of `eth3`. Then retry the topic commands.

```bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export CYCLONEDDS_URI='<CycloneDDS><Domain><General><Interfaces><NetworkInterface name="eth3"/></Interfaces><AllowMulticast>spdp</AllowMulticast></General></Domain></CycloneDDS>'
```

### Subscribe in Python

Save this as `read_ros.py` and run `python3 read_ros.py` in the configured terminal. Remove the `for` loop if you only need pose and tracking.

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

`bytes(msg.data)` contains a complete JPEG in the sensor's mounting orientation, without distortion correction. After `import cv2, numpy`, use `cv2.imdecode(numpy.frombuffer(msg.data, numpy.uint8), cv2.IMREAD_GRAYSCALE)` in `on_image` to decode it. Pair images by proximity of their `header.stamp` values. Each camera has its own timestamp and the pose also includes the calibrated camera-to-IMU time offset.

## Receive MAVLink 2 over UART

### Wiring and settings

Power down and verify compatible UART logic levels before wiring. For a bench test, use a USB-to-TTL adapter. Connect just these two wires for one-way reception and leave the adapter's power pin disconnected.

| TideSense U10 | USB serial adapter or flight controller |
| --- | --- |
| UART1 TX | RX |
| GND | GND |

- The board uses `/dev/ttyS1`.
- Select 8N1 with flow control off. Both ends must use the same baud rate. Choices are 115200, 230400, 460800 and 921600. The defaults are 115200 baud and system ID 1.
- TideSense sends [MAVLink 2 ODOMETRY (message ID 331)](https://mavlink.io/en/messages/common.html#ODOMETRY) with component ID 197. Read messages directly. **Skip `wait_heartbeat()`** because this link sends no heartbeat.

### Connect to PX4 or another MAVLink flight controller

Choose **FRD** and set the system ID to match the flight controller. On PX4, follow the [serial setup guide](https://docs.px4.io/main/en/peripherals/mavlink_peripherals) to assign MAVLink to the connected port and set the same baud rate as TideSense. Remove the propellers and run `listener vehicle_visual_odometry 5` in the PX4 console. Move the vehicle and check that the reported position changes in the expected direction.

**Receiving messages does not confirm that EKF2 is fusing them.** The [PX4 external vision guide](https://docs.px4.io/main/en/ros/external_position_estimation) recommends 30–50 Hz. We recommend enabling IMU prediction to raise the pose output rate from 20 Hz to 40 Hz by estimating poses between visual updates.
