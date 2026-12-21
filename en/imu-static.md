---
title: Stationary IMU Sampling on TideSense Nano
description: Record stationary LSM6DSO data in TideConfigurator, review Allan deviation for all six axes and export imu.yaml for camera and IMU calibration.
---

# Stationary IMU Sampling

**This feature is currently available only on TideSense Nano.** TideConfigurator records three axes of angular velocity and three axes of acceleration from the LSM6DSO while the board is still. It estimates noise density and bias random walk from Allan deviation. The computer stores the data, so sampling works without an SD card or OpenVINS.

## Record a session

1. Follow the [quick start](quick-tutorial.md#tideconfigurator) to connect to **TideSense Nano** (`192.168.123.98`). Stop recording and VIO. Let the board reach a stable temperature and place it on a flat surface away from vibration sources such as fans and speakers. Secure the USB cable.
2. Open **IMU calibration** and set **Sampling duration**. Try one minute first and check that both gyroscope and accelerometer sample counts keep increasing. For a full session, keep the board still for 15–24 hours. The default is 900 minutes.
3. Click **Start sampling**. The camera preview closes automatically. You can close the browser tab, but keep the computer awake, TideConfigurator running and USB networking connected. Allow about 24 MB per hour on the computer.
4. Wait for automatic analysis at the end of the session or click **Stop and analyze**. Clicking **Cancel sampling** during the first ten seconds discards the short run.

## Check the result

Under **Analysis**, confirm the device address and duration. Review the three Allan deviation curves for each sensor. A short test can confirm data collection but rarely captures enough long-term behavior to estimate random walk.

| Status | What to do |
| --- | --- |
| All six axes passed the fit | Check the curves and warnings. Each parameter uses the largest of the three axis values. |
| Preliminary model with estimated random walk | Use it for an initial test. Collect a longer stationary recording before regular use. |
| For analysis only. Unavailable for joint calibration. | Check the warnings, vibration, duration and data continuity before repeating the session. |

When the result is available, click **Use for camera calibration** or **Download IMU YAML** to save `imu.yaml`. Raw data and analysis results are stored on the computer under `tide_configurator/data/imu-allan/<job-id>/` by default.

## Next step

Stationary sampling estimates IMU noise. To determine the camera's position, orientation and time offset relative to the IMU, follow [camera and IMU calibration](calibration.md). Move the board while recording the AprilGrid and use the measured noise parameters under **Prepare calibration**.
