# Configuration of oneAPI FPGA Runtime for DE10-Agilex

**Author:** Ce Guo

**Date:** 3 July 2025

## Very important information

You can only use Ubuntu 22.04.2 LTS with Linux kernel 5.8. We need to use Linux kernel 5.8 because:

- Any Linux kernel earlier than 5.8 will break the Quartus FPGA synthesis toolchain for oneAPI.
- Any Linux kernel later than 5.8 will break the Intel/Altera PCIe driver.
- The hacked PCIe driver I developed earlier for OpenCL can support kernel 6.X, but it is incompatible with oneAPI.

Since we can only use kernel 5.8, please do not use the latest motherboards or CPUs, because the kernel will not support the following hardware out of the box:

- Most on-board Ethernet for motherboards released after 2022
- Most on-board Wi-Fi on motherboards released after 2021
- Most Intel integrated graphics released after 2022
- Most AMD integrated graphics released after 2023

Please do not try to support the above hardware by compiling the drivers, because compilers that can compile these drivers are likely to conflict with the oneAPI FPGA compilation toolchain, and the installation of the driver can conflict with the Intel/Altera PCIe driver.

Please use a CPU with older integrated graphics or a motherboard with on-board VGA, because using a discrete graphics card will cause the FPGA PCIe interface to malfunction.

We need to be very careful about Linux updates because:

- After installing the PCIe driver, any kernel update — including automated ones — will break all kernel images including 5.8 and the updated version. Linux will not boot, and it is very difficult to rescue.
- The Ubuntu auto-update feature will automatically update the kernel to 5.15 without your awareness.

## How to keep using Linux kernel 5.8

During installation, please do not select “download and apply updates during installation”. This will install Linux kernel 5.15 without preserving 5.8, and it will be very difficult to downgrade.

Note that it is very difficult to avoid the update. For example, using DPKG to avoid kernel updates or remove unused kernels will break the PCIe driver for the FPGA card. Also, the following commands will NOT stop APT from updating the kernel:

```bash
sudo apt-mark hold 5.8.0-41-generic
sudo apt remove linux-{image,headers}-generic-hwe-*
```

The only workaround that we discovered is to (i) do an update before installing the PCIe driver and (ii) prevent Linux from using the updated kernel. After the update, edit `/boot/grub/grub.cfg` to enable the GRUB menu:

```
#GRUB_TIMEOUT_STYLE=hidden
GRUB_TIMEOUT=5
```

Also, enable `SAVEDEFAULT` so the kernel you select on your next boot will be used by default in the future:

```
GRUB_SAVEDEFAULT=true
GRUB_DEFAULT=saved
```

Then update GRUB in the shell:

```bash
sudo update-grub
```

Reboot and select kernel 5.8 in GRUB. In the future, Linux will load kernel 5.8 by default.


## Installing Intel oneAPI Base Toolkit

Download the offline installer for Intel oneAPI Base Toolkit and execute it as follows:

```bash
sudo sh ./l_BaseKit_p_2022.1.2.146_offline.sh
```

Follow the on-screen instructions. Make sure to accept the license agreement and proceed with the default settings unless specific configuration is needed.

## Installing Intel FPGA Add-on for oneAPI Base Toolkit

Download and unzip the add-on:

```bash
unzip intel-fpga-addon-for-oneapi-base-kit-for-custom-platforms-quartus21.2-linux.zip
cd intel-fpga-addon-for-oneapi-base-kit-for-custom-platforms-quartus21.2-linux/
cd l_intel_fpga_dpcpp-custom-platforms-quartus21.2-2021.4.0/
sudo ./setup.sh
```

Follow the prompts to complete the installation.

## Installing Additional Libraries and Tools

Some samples and build systems require development tools not included in the base toolkit. Install the following:

```bash
sudo apt update
sudo apt -y install cmake pkg-config build-essential libtinfo5 libncurses5
```

## Installing USB Blaster II Driver

To enable the USB Blaster II device:

```bash
sudo gedit /etc/udev/rules.d/51-usbblaster.rules
```

Add the following lines:

```
# USB-Blaster
ENV{ID_BUS}=="usb", ENV{ID_VENDOR_ID}=="09fb", ENV{ID_MODEL_ID}=="6001", MODE="0666"
ENV{ID_BUS}=="usb", ENV{ID_VENDOR_ID}=="09fb", ENV{ID_MODEL_ID}=="6002", MODE="0666"
ENV{ID_BUS}=="usb", ENV{ID_VENDOR_ID}=="09fb", ENV{ID_MODEL_ID}=="6003", MODE="0666"
# USB-Blaster II
ENV{ID_BUS}=="usb", ENV{ID_VENDOR_ID}=="09fb", ENV{ID_MODEL_ID}=="6010", MODE="0666"
ENV{ID_BUS}=="usb", ENV{ID_VENDOR_ID}=="09fb", ENV{ID_MODEL_ID}=="6810", MODE="0666"
```

Then reload udev rules or reboot.

## Installing the DE10-Agilex Board Support Package (BSP)

Unzip the BSP and move it to the oneAPI board directory:

```bash
unzip -q DE10_Agilex_revC_linux_BSP_21.2.zip
sudo mkdir -p /opt/intel/oneapi/intelfpgadpcpp/latest/board/
sudo mv de10_agilex/ /opt/intel/oneapi/intelfpgadpcpp/latest/board/
```

## Setting up the Board and Environment

Source the oneAPI environment:

```bash
source /opt/intel/oneapi/setvars.sh
```

Run the bring-up script:

```bash
cd /opt/intel/oneapi/intelfpgadpcpp/latest/board/de10_agilex/bringup/B2E2_8GBx4/
./bringup_fpga.sh
```

Verify PCIe device visibility:

```bash
lspci -d 1172:
aocl diagnose
```

## Compiling and Running a Sample

Use `oneapi-cli` to download samples. Then:

```bash
cd vector-add/
gedit Makefile.fpga
```

Add:

```
-Xsboard=de10_agilex:B2E2_8GBx4
```

Compile and run:

```bash
make -f Makefile.fpga hw
make -f Makefile.fpga run_hw
```
