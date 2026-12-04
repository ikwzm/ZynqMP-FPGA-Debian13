ZynqMP-FPGA-Debian13
====================================================================================

Overview
------------------------------------------------------------------------------------

### Introduction

This Repository provides a Linux Boot Image(U-boot, Kernel, Debian 13 RootFS) for Zynq MPSoC.

### Note

**The Linux Kernel Image and Debian13 RootFS provided in this repository is not official.**

**I modified it to my liking. Please handle with care.**


### Features

* Hardware
  + Ultra96    : Xilinx Zynq UltraScale+ MPSoC development board based on the Linaro 96Boards specification. 
  + Ultra96-V2 : updates and refreshes the Ultra96 product that was released in 2018.
  + KV260      : Kria KV260 Vision AI Startar Kit.
  + KR260      : Kria KR260 Robotics  Startar Kit.
* Boot Loader
  + FSBL(First Stage Boot Loader for ZynqMP)
  + PMU Firmware(Platform Management Unit Firmware)
  + BL31(ARM Trusted Firmware Boot Loader stage 3-1)
  + U-Boot xilinx-v2019.2 (customized)
* [Linux Kernel Version 6.12.120-zynqmp-fpga-generic](https://github.com/ikwzm/ZynqMP-FPGA-Linux-Kernel-6.12/tree/6.12.120-zynqmp-fpga-generic-1)
  + [linux-stable 6.12.120](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git//tag/?h=v6.12.120)
  + Patched equivalent to linux-xlnx v2025.1
  + Enable Device Tree Overlay with Configuration File System
  + Enable FPGA Manager
  + Enable FPGA Bridge
  + Enable FPGA Reagion
  + Enable ATWILC3000 Linux Driver for Ultra96-V2
* Debian13(trixie) Root File System
  + Installed build-essential
  + Installed device-tree-compiler
  + Installed ruby ruby-msgpack ruby-serialport
  + Installed python3 python3-numpy msgpack-rpc-python
  + Installed u-boot-tools
  + Installed Other package list -> [files/debian13-dpkg-list.txt](files/debian13-dpkg-list.txt)
* FPGA Device Drivers and Services
  + [fclkcfg    (FPGA Clock Configuration Device Driver)](https://github.com/ikwzm/fclkcfg)
  + [u-dma-buf  (User space mappable DMA Buffer)](https://github.com/ikwzm/udmabuf)

Release
------------------------------------------------------------------------------------

The main branch contains only Readme.md.     
For Linux Kernel and Debian11 RootFS, please refer to the respective release tag listed below.

| Release  | Released  | Debian Version | Linux Kernel Version           | Release Tag |
|:---------|:----------|:---------------|:-------------------------------|:------------|
| v8.0.0   | 2026-12-4 | Debian 13.8    | 6.12.120-zynqmp-fpga-generic-1 | [v8.0.0](https://github.com/ikwzm/ZynqMP-FPGA-Debian13/tree/v8.0.0)
| v7.0.0   | 2026-11-4 | Debian 13.7    | 6.12.114-zynqmp-fpga-generic-1 | [v7.0.0](https://github.com/ikwzm/ZynqMP-FPGA-Debian13/tree/v7.0.0)
| v6.0.0   | 2026-8-6  | Debian 13.6    | 6.12.100-zynqmp-fpga-generic-1 | [v6.0.0](https://github.com/ikwzm/ZynqMP-FPGA-Debian13/tree/v6.0.0)
| v3.1.0   | 2026-2-14 | Debian 13.3    | 6.12.60-zynqmp-fpga-generic-2  | [v3.1.0](https://github.com/ikwzm/ZynqMP-FPGA-Debian13/tree/v3.1.0)
| v1.0.0   | 2025-9-10 | Debian 13.1    | 6.12.45-zynqmp-fpga-generic-1  | [v1.0.0](https://github.com/ikwzm/ZynqMP-FPGA-Debian13/tree/v1.0.0)
| v0.3.0   | 2025-8-10 | Debian 13.0    | 6.12.27-zynqmp-fpga-generic-3  | [v0.3.0](https://github.com/ikwzm/ZynqMP-FPGA-Debian13/tree/v0.3.0)

Install
------------------------------------------------------------------------------------

* Install Boot Loader and Linux to SD-Card
  + [Ultra96](doc/install/ultra96.md)
  + [Ultra96-V2](doc/install/ultra96v2.md)
  + [KV260](doc/install/kv260.md)
  + [KR260](doc/install/kr260.md)


Build 
------------------------------------------------------------------------------------

* [Build Boot Loader for Ultra96](doc/build/boot-ultra96.md)
* [Build Boot Loader for Ultra96-V2](doc/build/boot-ultra96v2.md)
* [Build Linux Kernel](doc/build/linux-kernel-6.12.120-zynqmp-fpga-generic.md)
* [Build Debian13 RootFS](doc/build/debian13-rootfs.md)


Other Projects
------------------------------------------------------------------------------------

* https://github.com/ikwzm/ZynqMP-FPGA-Linux-Kernel-6.12
  + Linux Kernel (v6.12.x) Image and Device Trees for Zynq MPSoC.
* https://github.com/ikwzm/ZynqMP-U-Boot-Ultra96
  + Boot Loader(U-Boot, FSBL, PMUFW,ATF) for Ultra96
* https://github.com/ikwzm/ZynqMP-U-Boot-Ultra96-V2
  + Boot Loader(U-Boot, FSBL, PMUFW,ATF) for Ultra96-V2


Examples
------------------------------------------------------------------------------------

* https://github.com/ikwzm/ArgSort-Kv260
  + ArgSort for Kv260
* https://github.com/ikwzm/ArgSort-Ultra96
  + ArgSort for Ultra96/Ultra96-V2
* https://github.com/ikwzm/Kv260-Pmod-gpio-emio
  + Pmod-gpio(with emio) Example for Kv260
* https://github.com/ikwzm/ZynqMP-FPGA-Linux-Example-2-Ultra96
  + ZynqMP-FPGA-Linux Example (2) binary and test code for Ultra96
* https://github.com/ikwzm/ZynqMP-FPGA-Linux-Example-4-Kv260
  + ZynqMP-FPGA-Linux Example (4) binary and test code for Kv260
