---
title: 'TideSense Quick Start: SD Card, UVC Preview and VIO'
description: Flash the TideSense SD card image, preview and focus the stereo cameras in Windows Camera, then connect to TideConfigurator over USB RNDIS and start VIO.
---

# Quick Start

> **TideSense Nano (Hi3516CV610)** owners should follow [Flash TideSense Nano over UART with HiSilicon BurnTool](nano-serial-flashing.md). The SD card image below is for TideSense (SG2002).

After completing component assembly and soldering, install the lens holders and lenses.

1. Download the latest SD card image and flash it to an SD card. [TideSense releases](https://github.com/HumpbackLab/tidesense/releases/latest)
2. Connect TideSense to your computer with a USB cable. The computer should detect an RNDIS network adapter and a UVC camera. If the RNDIS adapter does not appear, see the driver instructions in the appendix.
3. On Windows 10 or 11, open the **Camera** app and check that you can see images from both cameras.
4. Turn the lenses while watching the preview. Once both views are sharp, secure each lens with its locking ring.
5. To start development, download the TideSense source and set up the build environment. We recommend using Podman with the published TideSense development image to keep the environment consistent. [TideSense source](https://github.com/HumpbackLab/tidesense) · [Development environment setup](development-environment.md)
6. Build and run TideConfigurator. [TideConfigurator](https://github.com/HumpbackLab/tide_configurator)
7. Open the TideConfigurator web interface and connect to `192.168.123.99` with username `root` and password `tidesense`.
8. To disable UVC autostart, set the startup program to **None** on the **Startup Settings** page, then reboot the device.
9. On **VIO Deployment**, enable **ROS 2 VIO messages**, choose the output frame and enter the stereo mounting angles. Click **Start VIO** and check for a trajectory in the web interface. SchurVINS uses the calibration bundled on the SD card. Differences in assembly and focus can cause drift or divergence, so [calibrate each device](calibration.md).
10. To receive data in your own application or on a flight controller, see [Receive TideSense VIO data over ROS 2 or serial MAVLink](vio-output.md).

## Appendix: Installing the RNDIS Driver on Windows 10/11

### Manually Select the RNDIS Driver

If the device appears under Other devices with a yellow warning icon, or is identified as an unknown USB device, you can manually select the RNDIS driver included with Windows:

1. Keep TideSense connected to your computer. Press `Win + X` and open Device Manager.
2. Find the TideSense device under Other devices or Network adapters. If you are unsure which entry it is, unplug and reconnect the USB cable and watch which entry disappears and reappears.
3. Right-click the device and select Update driver.
4. Select Browse my computer for drivers.
5. Select Let me pick from a list of available drivers on my computer.
6. If Windows asks you to select a device type, choose Network adapters.
7. Select Microsoft as the manufacturer, then choose Remote NDIS Compatible Device or USB RNDIS Adapter as the model and click Next.
8. If a compatibility warning appears, confirm that you selected an RNDIS network adapter before continuing with installation.
9. Once installation finishes, the device should appear under Network adapters. Unplug and reconnect the USB cable once, then wait for the network connection to return.
