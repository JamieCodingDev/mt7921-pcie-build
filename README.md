# MT7921 PCIe Driver Backport for Linux / Jetson

这是一个用于在较旧 Linux 内核上构建 MediaTek MT7921 / MT7922 Wi-Fi 驱动的 backport 版本，重点适配 **PCIe/M.2 内置网卡** 所需的 `mt7921e` 模块。

适合这类情况：

- 系统可以通过 `lspci` 检测到 MT7921 PCIe 网卡，例如 `14c3:7961`
- 已经安装过 USB 外接 Wi-Fi 驱动 `mt7921u`
- 但是系统里没有 PCIe 驱动 `mt7921e`
- `ip link` / `iw dev` 看不到无线接口

USB 外接版本和 PCIe 内置版本不是同一个模块：

```text
USB  Wi-Fi: mt7921u
PCIe Wi-Fi: mt7921e
```

本仓库的改动会强制构建 PCIe 版本 `mt7921e.ko`，用于补齐只安装了 USB 版本驱动时缺失的 PCIe 支持。

## 已验证环境

- NVIDIA Jetson / L4T
- Ubuntu 22.04
- Kernel `5.15.148-tegra`
- MediaTek MT7921 PCIe Wireless Adapter `[14c3:7961]`
- AzureWave MT7921 module `[1a3b:4680]`

成功后 `lspci -nnk` 应显示：

```text
Kernel driver in use: mt7921e
Kernel modules: mt7921e
```

并且 `ip link` / `iw dev` 会出现类似 `wlan0`、`wlp...`、`wlP...` 的无线接口。

## 安装依赖

先确认当前系统有内核 headers：

```bash
ls /lib/modules/$(uname -r)/build
```

Jetson / L4T 一般安装：

```bash
sudo apt update
sudo apt install build-essential nvidia-l4t-kernel-headers
```

普通 Ubuntu 一般安装：

```bash
sudo apt update
sudo apt install build-essential linux-headers-$(uname -r)
```

## 编译安装

```bash
git clone <your-repo-url> mt7921-pcie-build
cd mt7921-pcie-build

make clean
make
sudo make install
sudo depmod -a
sudo modprobe mt7921e
```

## 验证

检查模块是否安装：

```bash
modinfo mt7921e
```

检查 PCIe 网卡是否被驱动接管：

```bash
lspci -nnk | grep -A4 -i mediatek
```

检查无线接口：

```bash
ip link show
iw dev
```

如果看到 `Kernel driver in use: mt7921e`，并且出现无线接口，说明安装成功。

## 重启后验证

建议安装后重启一次：

```bash
sudo reboot
```

重启后再次检查：

```bash
lspci -nnk | grep -A4 -i mediatek
ip link show
iw dev
```

## 卸载

```bash
sudo make uninstall
sudo depmod -a
```

## 常见问题

### 1. `modinfo mt7921e` 显示找不到模块

说明 PCIe 版本没有安装成功。重新执行：

```bash
make clean
make
sudo make install
sudo depmod -a
```

### 2. `lspci` 能看到网卡，但没有无线接口

先确认驱动是否接管设备：

```bash
lspci -nnk | grep -A4 -i mediatek
```

如果没有 `Kernel driver in use: mt7921e`，手动加载：

```bash
sudo modprobe mt7921e
```

### 3. 系统升级内核后 Wi-Fi 又没了

内核模块和内核版本绑定。升级内核后需要重新编译安装：

```bash
cd mt7921-pcie-build
make clean
make
sudo make install
sudo depmod -a
sudo modprobe mt7921e
```

### 4. 缺少 firmware

MT7921 常用固件文件路径：

```text
/lib/firmware/mediatek/WIFI_RAM_CODE_MT7961_1.bin
/lib/firmware/mediatek/WIFI_MT7961_patch_mcu_1_2_hdr.bin
```

如果驱动能加载但设备初始化失败，可以检查固件是否存在。

## 说明

本仓库基于 Linux mt76 / MT7921 backport 驱动代码整理，主要目的是让缺少 `mt7921e` 的系统可以为 PCIe/M.2 MT7921 网卡构建可用模块。

请保留原始版权和许可证信息。驱动代码来自上游 Linux/mt76 相关实现，本仓库只做构建适配和安装说明整理。
