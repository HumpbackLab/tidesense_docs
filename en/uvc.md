---
title: Stereo UVC and Simulated Events on TideSense
description: Select a stereo MJPEG profile, reduce flicker, try simulated events at 50 or 210 fps and keep the IMU samples embedded in each frame.
---

# UVC and Simulated Events

The stereo TideSense board exposes a **UVC camera** and an **RNDIS network adapter** over one USB data cable. In the default mode, select TideSense in a camera app to see a 1280 × 400 grayscale image at 40 fps. Each camera contributes a 640 × 400 image, with the left view on the left and the right view on the right.

A camera app is enough for viewing. To read synchronized IMU samples, keep the original MJPEG bytes and follow [Extract IMU Data from UVC Video](uvc-format.md). This guide covers the SG2002 stereo board with an SC7U22 and UVC firmware.

## Switch profiles

1. Close any app using the USB camera. Follow the [quick start](quick-tutorial.md#tideconfigurator) to connect to the stereo board at `192.168.123.99`. Stop web preview, recording, VIO and any depth process.
2. In **Settings → Startup**, set **Startup program** to **UVC**. Choose the resolution and frame rate under **UVC profile (per camera)**. The USB image is twice as wide as the selected per-camera resolution.
3. Click **Save startup settings** and reboot to use the profile at startup. For 50 fps auto exposure and both simulated event modes, the **Start** button also lets you switch immediately without changing the saved startup settings.
4. Wait for USB to reconnect and reopen the camera app. The board advertises one profile at a time. If the app offers format controls, choose **MJPEG** and the corresponding USB image size below.

| Profile | Per camera | USB image | Rate | Use |
| --- | --- | --- | --- | --- |
| `400p40` | 640 × 400 | 1280 × 400 | 40 fps | Default preview and focusing |
| `400p50-ae` | 640 × 400 | 1280 × 400 | 50 fps | Synchronized auto exposure with optional phase lock |
| `800p60` | 1280 × 800 | 2560 × 800 | 60 fps | Fine detail |
| `480p180` | 640 × 480 | 1280 × 480 | 180 fps | High-speed grayscale |
| `400p210` | 640 × 400 | 1280 × 400 | 210 fps | High-speed grayscale |
| `events50` | 640 × 400 | 1280 × 400 | 50 fps | Simulated events with auto exposure and phase lock |
| `events210` | 640 × 400 | 1280 × 400 | 210 fps | Simulated events with fixed exposure |

The 180 and 210 fps profiles require the matching VI front-end driver. Use bright, stable lighting for short exposures. The rate your software can record also depends on USB bandwidth and host processing speed.

## Reduce flicker under indoor lighting

Select the 50 fps auto exposure profile to use the same exposure and gain on both cameras. Select **Enable phase lock** to use `400p50-ae-lock`. The board measures flicker and adjusts the frame period so successive exposures fall at a similar point in the lighting cycle. Auto exposure continues if phase lock fails.

Expand **Light metering and exposure simulation (optional)** to view the brightness waveform and frequency and compare exposure times. You can start the profile without manual metering.

## Simulated event camera {#events}

The OV9281 sensors capture successive grayscale frames. The board compares each pixel with a reference brightness. White marks a significant increase, black marks a decrease and gray marks little change.

Try moving a white card to the right against a dark background. Its leading edge covers the dark background and appears white. Its trailing edge reveals the background and appears black. When the card stops, the image settles back to gray.

- **50 fps** works well indoors. The board compensates for changes in overall brightness, suppresses isolated noise and attempts to lock to the lighting cycle.
- **210 fps** captures fast motion at about 4.76 ms per frame. It uses fixed exposure without phase lock.

The output remains a stereo MJPEG stream. Each frame carries a synchronization timestamp and a batch of IMU samples. There are no individual pixel event timestamps or counts. Use the decoded `event_image` field to distinguish simulated events from grayscale frames.

## Return to web preview or VIO

Close the camera app and click **Stop UVC** in **Settings**. Wait for the USB network adapter to reconnect before starting preview, recording, calibration or VIO. To keep UVC off at the next boot, set **Startup program** to **None (disabled)** and save.
