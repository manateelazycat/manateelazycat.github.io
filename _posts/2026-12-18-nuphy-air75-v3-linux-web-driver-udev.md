---
layout: post
title: Linux 下解决 NuPhy Air75 V3 网页驱动无法连接的问题
categories: [Linux, Hardware]
---

在 Linux（Arch / Omarchy）下使用 Google Chrome 打开 NuPhy 网页驱动（`https://next.nunphyio.com/my-devieces`）连接 **NuPhy Air75 V3**（USB VID: `19F5`，PID: `1028`）时，可能会遇到无法连接设备的问题。本文记录具体报错原因与基于 `udev` 规则的解决方法。

#### 问题现象

在浏览器中尝试通过 WebHID / WebUSB 连接键盘时，控制台会持续输出如下报错：

```text
Error during write and read command: 1000 Array(8) NotAllowedError: Failed to open the device.
[connection] 读取设备失败 hid-1 Error: Read device report error! Failed after maximum retries.
Uncaught (in promise) NotAllowedError: Failed to open the device.
```

#### 原因分析

Linux 默认将 `/dev/hidraw*`（权限 `crw------- root:root`）和 `/dev/bus/usb/*`（权限 `crw-rw-r-- root:root`）限制为仅 `root` 可写。以普通用户权限运行的浏览器无法直接通过 WebHID / WebUSB 打开对应设备节点进行读写通信，因此会抛出 `NotAllowedError: Failed to open the device.`。

#### 解决方法：配置 udev 规则

创建 `/etc/udev/rules.d/69-nuphy.rules`，添加以下规则：

```udev
# NuPhy keyboards (WebHID & WebUSB)
KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="19f5", MODE="0660", TAG+="uaccess"
SUBSYSTEM=="usb", ATTR{idVendor}=="19f5", MODE="0660", TAG+="uaccess"
```

> 注意：规则文件编号需要小于 `70`，确保在 systemd 的 `70-uaccess.rules` / `73-seat-late.rules` 之前执行，否则 `TAG+="uaccess"` 不会生效。

保存后执行以下命令重载并触发 udev 规则：

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=hidraw --subsystem-match=usb
```

规则生效后，重新插拔键盘或刷新网页驱动页面即可正常连接。
