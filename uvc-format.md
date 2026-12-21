---
title: 从 UVC 视频提取 IMU 数据
description: 用 Python 直接读取 TideSense 双目 UVC 原始 JPEG 中的时间戳、三轴加速度和三轴角速度。
---

# 从 UVC 视频提取 IMU 数据

TideSense 双目版在每帧 JPEG 开头插入一个 **APP15** 段，把这一帧对应的 IMU 样本放在里面。只要拿到原始 JPEG 字节，就能在解码图像之前读出 IMU。以 40 fps 视频、400 Hz IMU 为例，平均每帧约有 10 条样本，实际条数以帧头为准。

在 Linux 电脑上使用[默认 UVC 档位](uvc.md)抓一帧。将 `/dev/video0` 换成实际设备路径。请保留原始数据，重新编码 JPEG 可能丢失 IMU 信息。

```bash
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1280,height=400,pixelformat=MJPG \
  --stream-mmap --stream-count=1 --stream-to=frame.jpg
```

将下面的代码保存为 `read_imu.py`，在 `frame.jpg` 所在目录运行 `python3 read_imu.py`。只需 Python 标准库。

**解码分两步。** 先跳过 JPEG 起始标记 `FF D8` 和 APP15 标记 `FF EF`，按大端序读取段长。段长包含长度字段自身的 2 字节，所以从偏移 6 开始取出 `length - 2` 字节。再从 `TIDESNS\x00` 开始按小端序读取头长、样本数和换算系数，跳过头部后每 32 字节读一条样本。

```python
import struct
from pathlib import Path

def read_imu(jpeg):
    if not jpeg.startswith(b"\xff\xd8\xff\xef"):
        raise ValueError("Missing TideSense APP15")
    length = int.from_bytes(jpeg[4:6], "big")
    data = jpeg[6:4 + length]
    if len(data) < 96 or not data.startswith(b"TIDESNS\x00"):
        raise ValueError("Invalid TideSense header")

    header_size, sample_size = struct.unpack_from("<HH", data, 10)
    count, = struct.unpack_from("<I", data, 56)
    accel_scale, gyro_scale = struct.unpack_from("<dd", data, 76)
    if sample_size != 32 or len(data) != header_size + count * 32:
        raise ValueError("Invalid IMU batch")

    for seq, ns, ax, ay, az, gx, gy, gz, flags in struct.iter_unpack(
        "<QQ6hI", data[header_size:]
    ):
        accel = (ax * accel_scale, ay * accel_scale, az * accel_scale)
        gyro = (gx * gyro_scale, gy * gyro_scale, gz * gyro_scale)
        yield ns, accel, gyro

for ns, accel, gyro in read_imu(Path("frame.jpg").read_bytes()):
    print(ns, accel, gyro)
```

`<QQ6hI` 依次表示样本序号、时间戳、六个有符号的轴读数和状态标志。前 3 轴乘以加速度系数，后 3 轴乘以角速度系数。每行输出 **时间戳（ns）、加速度 XYZ（m/s²）、角速度 XYZ（rad/s）**。

实时采集时，每收到一帧完整的 MJPEG 压缩数据，就把该帧的原始字节传给 `read_imu()`。
