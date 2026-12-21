---
title: Flash TideSense Nano over UART with HiSilicon BurnTool
description: Connect a 3.3 V USB-to-TTL adapter to UART0, load the Nano SPI NOR partition table in ToolPlatform on Windows and verify the first boot.
---

# Flash TideSense Nano over UART with HiSilicon BurnTool

[简体中文](../nano-serial-flashing.md)

This guide covers **TideSense Nano (Hi3516CV610)**. Use BurnTool in ToolPlatform 5.7.14 on Windows to write the firmware to the onboard SPI NOR flash through UART0. You can flash the board without an SD card or Ethernet cable.

> **Flashing overwrites the system and configuration on NOR. Back up any files you need first.** Keep the USB-to-TTL adapter connected to the PC and leave the Nano powered off until you click **Burn**.

## 1. Prepare the tools and firmware

1. Get a USB-to-TTL serial adapter with **3.3 V logic levels**, jumper wires and a USB-C cable to power the Nano.
2. Download [HiSilicon ToolPlatform 5.7.14](https://gitcode.com/HiSpark/Hi3516CV610/releases/download/Tools_V1.0.1/ToolPlatform.tar.gz). Extract the archives until you find `ToolPlatform-CAM-5.7.14-win32-x86_64.zip`. Extract the entire ZIP, keeping the files and folders alongside `ToolPlatform.exe`.
3. Download `tidesense-nano-<version>-nor.tar.gz` from [TideSense releases](https://github.com/HumpbackLab/tidesense/releases/latest). Extract it to a short path with ASCII characters and no spaces, such as `E:\NanoGuide\`. Keep `nor_burn_table.xml` and the four images below together in the `image` folder.

| Partition | Image file | Start offset | Partition size |
| --- | --- | --- | --- |
| boot | `boot_image.bin` | 0 | 512 KiB |
| env | `nor_env.bin` | 512 KiB | 512 KiB |
| kernel | `uImage` | 1 MiB | 4 MiB |
| rootfs | `rootfs_hi3516cv610_64k.jffs2` | 5 MiB | 10 MiB |

If the release includes `openvins-nano.tar.gz`, leave it compressed. To install OpenVINS later, insert an SD card, boot the Nano and upload that archive on the **VIO Deployment** page in TideConfigurator. BurnTool only needs the files in `image`.

## 2. Connect UART0 and identify the COM port

Disconnect USB-C and any other power source from the Nano. Locate **U10 (UART0)** on the board. Connect the three wires by pin number, crossing TX and RX as shown below.

| Nano U10 pin | USB-to-TTL adapter |
| --- | --- |
| 1 · VDD5V | **Leave disconnected**. Leave VCC on the adapter disconnected too. |
| 2 · GND | GND |
| 3 · UART0_RX | TXD |
| 4 · UART0_TX | RXD |

Do not use 5 V logic or an RS-232 interface. In this procedure USB-C supplies power to the Nano and U10 carries the firmware data.

1. Plug the adapter into the PC. Keep the Nano powered off.
2. Press `Win + X`, then open **Device Manager → Ports (COM & LPT)**. Note the adapter's COM port. If several ports appear, unplug and reconnect the adapter to see which entry disappears and returns. The screenshots use `COM5` as an example.
3. Close any serial terminal using that port. Leave the adapter plugged into the PC.

## 3. Select the chip and open BurnTool

Run `ToolPlatform.exe`. In **Chip Selection**, ① choose **Hi3516CV610**, then ② click **OK**. If the main window opens directly, check the chip in the title bar. To change it, choose **Device → Switch Device**.

<img src="../images/nano-burntool/en-chip.png" width="522" alt="Select Hi3516CV610 in the Chip list and click OK">

If the interface is in Chinese, select ① **文件** → ② **语言** → ③ **English**. ToolPlatform restarts. Select **Hi3516CV610** again if prompted.

On the Welcome page, click **BurnTool** in the red box.

<img src="../images/nano-burntool/en-open.png" width="545" alt="BurnTool on the ToolPlatform Welcome page">

## 4. Configure serial transfer

1. Under **Transfer Mode**, select **Serial**. This applies even when the adapter plugs into a USB port on your PC.
2. Under **Local PC Config → Serial Port**, select the COM port you identified in Device Manager.
3. Under **Serial Config**, check **Baud Rate** `115200`, **Stop Bit** `1bit` and **Parity** `no parity check`. Leave the network settings alone.

<img src="../images/nano-burntool/en-serial.png" width="500" alt="Step 1 selects Serial and step 3 checks the baud rate, stop bit and parity">

<img src="../images/nano-burntool/en-port.png" width="365" alt="Step 2 selects the adapter's serial port under Local PC Config, shown here as COM5">

## 5. Load the partition table and flash the board

[![Burn by Partition with numbered controls for the tab, XML path, Browse button, four partitions and Burn button](../images/nano-burntool/en-burn.png)](../images/nano-burntool/en-burn.png)

1. Select the **Burn by Partition** tab.
2. Check **Use XML's parent path as default**.
3. Click **Browse** on the **Partition Table File** row, select `image\nor_burn_table.xml` and click **Open**. Leave **Programmer File** on the next row empty.
4. Check that **boot, env, kernel and rootfs** are all selected. Each row should show `spi nor` under **Device Type** and the matching file from section 1. Keep the start offsets and lengths loaded from the XML.
5. **With the Nano still powered off**, click **Burn** once. Avoid the adjacent **Erase** and **Erase all** buttons.
6. As soon as BurnTool reports that the serial port is connected and asks you to power on the board, plug the USB-C power cable into the Nano. Power it on **within 15 seconds of clicking Burn**. See the [HiSilicon BurnTool guide (Chinese)](https://docs.hisilicon.com/projects/Hi3516CV610/main/tools/ToolPlatform/BurnTool%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97/BurnTool%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97.html).

## 6. Verify completion and boot

Serial transfer takes time. Keep the PC awake and both cables connected. The progress indicator can reach 100% for an individual partition while others are still pending. Wait for the following message in the log before disconnecting power or the adapter.

```text
Partition burnt completed!
```

Close BurnTool to release the COM port. To check the first boot, open the same port in a serial terminal at `115200 8N1`, power-cycle the Nano and look for U-Boot followed by the Linux boot log.

Next, connect the Nano to your computer with a USB-C data cable. Continue from [USB RNDIS in the quick start](quick-tutorial.md#usb-rndis) to set up networking and launch TideConfigurator. Select **TideSense Nano** and connect to `192.168.123.98` to preview the camera without an SD card.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The port selector is disabled or BurnTool cannot open the port | Select **Serial** under **Transfer Mode**. Check that the adapter appears in Device Manager and close any other application using the port. |
| The log shows `hand shake fail.` or the power-on prompt times out | Disconnect all power from the Nano and keep the adapter connected to the PC. Check U10, the common ground, the crossed TX/RX wires and the COM port. Click **Burn** again and power on when prompted, within 15 seconds. |
| BurnTool cannot find an image after loading the XML | Extract all four images and the XML from the same release into one folder. Check **Use XML's parent path as default**, then browse to the XML again. |
