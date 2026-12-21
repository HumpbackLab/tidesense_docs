---
title: Extract IMU Data from UVC Video
description: Read timestamps, three-axis acceleration and angular velocity directly from a raw TideSense stereo UVC JPEG using Python.
---

# Extract IMU Data from UVC Video

Stereo TideSense inserts an **APP15** segment at the start of each JPEG to carry the IMU samples for that frame. You can read them directly from the original JPEG bytes before decoding the image. At 40 fps with a 400 Hz IMU, expect about ten samples per frame. Read the actual count from the header.

Capture one frame on Linux using the [default UVC profile](uvc.md). Replace `/dev/video0` with your video device. Keep the original bytes because re-encoding the image can discard the IMU data.

```bash
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1280,height=400,pixelformat=MJPG \
  --stream-mmap --stream-count=1 --stream-to=frame.jpg
```

Save the code below as `read_imu.py` and run `python3 read_imu.py` in the directory containing `frame.jpg`. It uses only the Python standard library.

**Decoding takes two steps.** Skip the JPEG start marker `FF D8` and APP15 marker `FF EF`, then read the big-endian segment length. It includes the two length bytes, so take `length - 2` bytes starting at offset 6. Starting at `TIDESNS\x00`, read the header size, sample count and scale factors in little-endian order. Skip the header and read one sample every 32 bytes.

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

`<QQ6hI` reads the sample sequence number, timestamp, six signed axis readings and status flags, in that order. Apply the acceleration scale to the first three axes and the angular velocity scale to the last three. Each line prints **timestamp (ns), XYZ acceleration (m/s²) and XYZ angular velocity (rad/s)**.

For live capture, pass the original bytes of each complete JPEG frame to `read_imu()` as it arrives.
