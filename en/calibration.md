---
title: Camera and IMU Calibration for TideSense and TideSense Nano
description: Measure an AprilGrid, record motion, calibrate a monocular or stereo camera with the IMU and apply the results to OpenVINS or SchurVINS.
---

# Camera and IMU Calibration

Both TideSense and TideSense Nano use TideConfigurator. **One motion recording covers camera calibration and joint camera–IMU calibration.** The solver first estimates the camera intrinsics and lens distortion, then the position, orientation and time offset of the camera relative to the IMU. For stereo it also estimates the relative pose of the two cameras.

Recalibrate after changing a lens, focus, camera position, resolution, crop or image orientation.

## 1. Prepare the device and workspace

Follow the [quick start](quick-tutorial.md) to connect the board, focus each lens and secure it. Prepare a ruler marked in millimeters and a flat monitor that can display the AprilGrid target clearly. The shared development image includes Kalibr.

| Board | Before recording | VIO configuration |
| --- | --- | --- |
| TideSense (stereo) | If UVC is running, click **Stop UVC** in **Settings** and wait for USB networking to return. Check both camera feeds. | SchurVINS · `schurvins.yaml` |
| TideSense Nano (monocular) | Insert a FAT32 SD card with the board powered off. After boot, check the available space. In **VIO deployment**, upload and deploy `openvins-nano.tar.gz`. Use native **640 × 400** for calibration and VIO. | OpenVINS · `openvins-calibration.zip` |

Stop any running VIO session under **VIO deployment**. Keep the lenses, cameras and IMU fixed relative to one another throughout recording.

## 2. Select the lens model and capture resolution

Under **Camera calibration → Calibration settings**, the lens model defaults to **Fisheye**. For standard or wide-angle lenses, select **Wide angle**. Use the same resolution you will use for VIO.

| Lens model | Distortion model | Use for |
| --- | --- | --- |
| Wide angle | Radtan (`pinhole-radtan`) | Standard or wide-angle lenses |
| Fisheye | Equidistant (`pinhole-equi`) | Fisheye lenses |

Click **Start preview** and check that the black and white edges on the target are sharp in each view. The right camera on the stereo board is mounted 180° from the left, so the two images may have different orientations. Keep the image orientation settings consistent between recording and operation.

Use bright, even lighting and avoid glare and overexposure. The automatic exposure limit defaults to 500 µs.

## 3. Display and measure the target

1. Secure the monitor and open **On-screen target**. If you plan to use full screen, enter that mode before measuring.
2. Measure horizontally **from the left edge of the leftmost black square to the right edge of the rightmost black square**.
3. Enter the **Measured width** in **millimeters (mm)** under **Measure the target**.
4. Keep the browser zoom, window size and displayed target dimensions unchanged after measuring.

## 4. Record motion

**Keep the target still and move the entire board.** Moving the target alone gives the IMU no corresponding motion to measure.

1. Check that the target fills a substantial part of the preview. For 640 × 400 capture, start about 40–60 cm away and adjust for target size and focus. On the stereo board, keep the target clearly visible to both cameras.
2. Start with a 60–120 second recording. Click **Start recording** and rotate the board smoothly around each of its three axes. Move forward and back, left and right, then up and down. A slow figure eight can help move the target across the center, edges and corners of the image. Avoid motion blur.
3. Wait for the timer or click **Stop recording**. For manual timing, set the duration to `0` before recording.
4. Wait for the recording to finish saving. Under **Prepare calibration**, select the recording and check the target width used during capture. If the data is still on the board, click **Download recording** and wait for the transfer to finish.

## 5. Import IMU noise parameters

Under **Prepare calibration**, click **Import IMU noise parameters** and select a YAML file for the installed IMU. These parameters determine the weight of the inertial measurements in the solver.

- **Stereo** users should check the installed IMU model. For an SC7U22, try `tide_configurator/calibration/sc7u22.yaml` for an initial test.
- **Nano** uses an LSM6DSO. For an initial test, try `tide_configurator/calibration/lsm6dso.yaml`. For [stationary IMU sampling](imu-static.md), stop recording and VIO, place the board on a vibration-free surface and click **Start sampling** under **IMU calibration**. Keep it still throughout sampling. When the result is ready, click **Use for camera calibration** or download and import `imu.yaml`.

Stationary sampling estimates noise. The solver still needs the motion recording from step 4 to estimate the relative pose and time offset. The following fields must all be finite and positive.

| Field | Meaning | Unit |
| --- | --- | --- |
| `update_rate` | Measured sample rate of the installed IMU | Hz |
| `gyroscope_noise_density` | Gyroscope white noise density | rad/s/√Hz |
| `gyroscope_random_walk` | Gyroscope bias random walk | rad/s²/√Hz |
| `accelerometer_noise_density` | Accelerometer white noise density | m/s²/√Hz |
| `accelerometer_random_walk` | Accelerometer bias random walk | m/s³/√Hz |

## 6. Run joint calibration

Click **Start calibration** and follow progress in **Calibration history**. The solver uses the same recording for monocular or stereo calibration and then for joint camera–IMU calibration. The `scale-misalignment` model estimates IMU scale factors and axis misalignment.

Keep TideConfigurator running on the computer. If a job fails, inspect its log, correct the inputs or record another sequence, then create a new job.

## 7. Review the results

**Review the quality of every completed solution.** In **Calibration history**, open the **Mono report** or **Stereo report** for your board, then the **Camera–IMU report**.

| Check | What to look for |
| --- | --- |
| Corner coverage | Each camera should have observations at the center, edges and all four corners. If points cluster near the center, add more horizontal and vertical motion. |
| Reprojection error | Review the distribution and outliers for each camera. Use 0.5 px as an initial reference. If one camera has larger errors, check its focus, reflections and lens model. |
| Inertial residuals | Check for unusual accelerometer or gyroscope residuals and confirm that the motion covered all axes. |
| Timing and repeatability | Repeat with an independent recording and compare the time offsets and extrinsics. |
| Baseline (stereo only) | The design value is 50 mm. If the estimate differs substantially, check the measured target width and image quality. Keep the estimated extrinsics. Skip this check on Nano. |

By default, results are stored under `tide_configurator/data/jobs/<job-id>/result/` on the computer. Keep the recording, measured target width, IMU noise file, reports and configuration together.

## 8. Apply the configuration and verify VIO

1. Confirm that the connected device, lenses, resolution and orientation match the recording. Stop VIO under **VIO deployment**.
2. In **Calibration history**, click **Apply to device** for the correct job. **Download VIO configuration** only saves a copy on your computer.
3. Open **VIO deployment** and click **Start VIO**.

For validation, move to a scene with clear texture and stable lighting. Initialize while stationary, then perform slow translations and rotations before returning near the starting position. Check whether tracking remains continuous and whether the pose exhibits obvious jumps or rapid divergence. Assess the results over multiple runs.
