---
title: TideSense and TideSense Nano Quick Start
description: Choose firmware, connect either board over USB RNDIS, start TideConfigurator in Podman, focus the cameras and try VIO.
---

# TideSense and TideSense Nano Quick Start

Both boards share the same USB networking setup, development environment and TideConfigurator service. If your board already boots, skip to [USB RNDIS](#usb-rndis).

## Choose the firmware

Install the lens holders and lenses. Download the file for your board from [TideSense releases](https://github.com/HumpbackLab/tidesense/releases/latest).

| Board | Release file | Flash and boot |
| --- | --- | --- |
| TideSense (SG2002, stereo) | `tidesense-<version>-sdcard.img.xz` | Extract the `.img` file, write it to an SD card with a tool such as balenaEtcher, then insert the card and power on. |
| TideSense Nano (Hi3516CV610, monocular) | `tidesense-nano-<version>-nor.tar.gz` | Follow the [UART flashing guide](nano-serial-flashing.md) to write the onboard SPI NOR. Preview works without an SD card. |

## USB RNDIS

1. Connect the board to your computer with a USB data cable and wait for it to boot. Both boards expose an RNDIS network adapter. If Windows 10 or 11 does not recognize it, follow [Windows RNDIS driver installation](#windows-rndis-driver-installation).
2. Check the USB adapter's IPv4 address on the computer running TideConfigurator. If it has no address on the board's subnet, set **the computer's USB adapter** to `192.168.123.1` with subnet mask `255.255.255.0`. Leave the gateway and DNS blank. On Windows, press `Win + R`, enter `ncpa.cpl`, right-click the RNDIS adapter and open **Properties → Internet Protocol Version 4 (TCP/IPv4) → Properties**.
3. Run the matching command below in the terminal you will use for TideConfigurator. Press `Ctrl + C` after you receive a reply.

| Board in TideConfigurator | Device SSH address | Connection test |
| --- | --- | --- |
| TideSense | `192.168.123.99` | `ping 192.168.123.99` |
| TideSense Nano | `192.168.123.98` | `ping 192.168.123.98` |

The stereo board also exposes a [UVC camera](uvc.md) by default. For a quick focus check, open **Camera** in Windows to see the left and right images. For Nano, use the web preview below.

## TideConfigurator

TideConfigurator runs on your computer. One service works with both boards. With release firmware you can skip building the board SDK. These steps use Ubuntu 24.04 and Podman. See the [shared development environment](development-environment.md) for other options.

**For the first launch**, run these commands on your computer. Skip `git clone` for any repository you already have. Pull the latest development image and enter the container from the `tidesense` root.

```bash
sudo apt update
sudo apt install -y git podman
git clone https://github.com/HumpbackLab/tidesense.git
cd tidesense
git clone https://github.com/HumpbackLab/tide_configurator.git
podman pull ghcr.io/humpbacklab/tidesense-dev:ubuntu24.04
./setup.sh
```

On first launch, you may see `Preparing bundled Kalibr environment`. Wait for the container prompt, then build the web interface and start the service. The first build downloads dependencies.

```bash
cd tide_configurator
npm --prefix frontend ci
npm --prefix frontend run build
./run.sh
```

**For later launches**, run this single command from the `tidesense` root on your computer.

```bash
./setup.sh -lc './tide_configurator/run.sh'
```

Leave the terminal open and visit <http://127.0.0.1:8765>. Select the board, check the SSH address against the table above, enter username `root` and the release firmware's default password `tidesense`, then click **Connect device**. To switch boards, disconnect the current device and select the other model in the same session.

## Preview and focus

1. **Stereo board** users running UVC should close Windows Camera, click **Stop UVC** in **Settings** and wait for the USB network to reconnect. To disable UVC at boot, go to **Startup**, set **Startup program** to **None (disabled)** and click **Save startup settings**. The change takes effect at the next boot. **Nano** users can go straight to step 2.
2. Open **Recording** or **Camera calibration** and click **Start preview**. Check both images on the stereo board or the single image on Nano.
3. Rotate each lens until the image is sharp, then tighten the locking ring.

## Try VIO (optional)

- **TideSense** ships with SchurVINS on the SD card. In **VIO deployment**, enable **ROS 2 VIO**, choose the output frame and enter the stereo mounting angles. Click **Start VIO** to view the trajectory. See [Receive ROS 2 and serial MAVLink data](vio-output.md).
- **TideSense Nano** needs an SD card for recording or OpenVINS. Power off, insert a FAT32 SD card, power on and reconnect. In **VIO deployment → Choose a local package**, select `openvins-nano.tar.gz` from the Nano release. Leave this archive compressed. Click **Upload and deploy**, then **Start VIO** when installation finishes.

Use the bundled calibration for an initial test. Before regular use, follow the [camera and IMU calibration guide](calibration.md) and apply the results for your unit. For Nano, select the same native 640×400 mode that OpenVINS uses.

## Windows RNDIS driver installation

Both boards use the same Windows 10/11 driver. If the network adapter already appears, return to [USB RNDIS](#usb-rndis) to check the IP address.

1. Keep the board connected to your computer. Press `Win + X` and open Device Manager.
2. Find the corresponding USB network device under Other devices or Network adapters. If you are unsure which entry it is, unplug and reconnect the USB cable and watch which entry disappears and reappears.
3. Right-click the device and select Update driver.
4. Select Browse my computer for drivers.
5. Select Let me pick from a list of available drivers on my computer.
6. If Windows asks you to select a device type, choose Network adapters.
7. Select Microsoft as the manufacturer, then choose Remote NDIS Compatible Device or USB RNDIS Adapter as the model and click Next.
8. If a compatibility warning appears, confirm that you selected an RNDIS network adapter before continuing with installation.
9. Once installation finishes, the device should appear under Network adapters. Unplug and reconnect the USB cable once, then wait for the network connection to return.
