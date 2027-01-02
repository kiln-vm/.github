<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/banner-zh-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/banner-zh-light.svg">
  <img alt="Kiln VM：在 Linux 电脑上运行 Windows 和 Linux 虚拟机，能用真实的硬件，有自己的 CPU 核" src="images/banner-zh-light.svg" width="100%">
</picture>

[English](README.md) | 简体中文

</div>

Kiln VM 是五个开源项目，用来在一台主要跑虚拟机的 Linux 电脑上运行 KVM 虚拟机。每台虚拟机写一个配置文件。Kiln 先告诉你启动会做什么，再去做；虚拟机关掉以后，把主机还原。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/uses-zh-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/uses-zh-light.svg">
  <img alt="三种用法：工作站上带独立显卡的 Windows，工控机上的控制软件，旁边用来编译和测试的虚拟机" src="images/uses-zh-light.svg" width="100%">
</picture>

## 几个部分怎么配合

五个仓库，按起作用的先后排：

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/parts-zh-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/parts-zh-light.svg">
  <img alt="1 kiln-hardware-profile 写入硬件身份，2 kiln 启动虚拟机，3 kiln-qemu 运行，4 kiln-ovmf 开机，5 kiln-vm-check 在 Windows 里检查结果" src="images/parts-zh-light.svg" width="100%">
</picture>

> [!TIP]
> **推荐五个一起用。** 每个部分也能单独搭配原版 QEMU 和 OVMF 使用，但只有一起用，同一份身份才能贯穿 SMBIOS、ACPI、PCI 和固件。

## 能做什么

### 启动前先看计划

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/plan-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/plan-light.svg">
  <img alt="左边是虚拟机 win11 的 TOML 配置，右边是 kiln plan win11 的输出" src="images/plan-light.svg" width="100%">
</picture>

每台虚拟机一个文件。`kiln plan` 列出启动要做的每件事：QEMU 命令、用哪些 CPU 核、交出哪些文件和设备、要改主机的哪些设置。它什么都不动；计划里有错误，就不能启动。图里是真实的输出，省略了一些行。

### 虚拟机有自己的 CPU 核

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/cores-zh-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/cores-zh-light.svg">
  <img alt="一颗 16 核、两份 L3 缓存的处理器：win11 用六个核，debian-dev 用两个核，主机在每份缓存里留一个核，其余空闲" src="images/cores-zh-light.svg" width="100%">
</picture>

一颗 Ryzen 9 7945HX 上跑两台虚拟机。`win11` 分到六个完整的核，共用一份 L3 缓存，先挑快的；`debian-dev` 用配置里指定的核。主机在每份 L3 缓存里留一个核。再打开两个开关，主机的程序和硬件中断也不会占用 `win11` 的核。

### 把真实的硬件交给虚拟机

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/devices-zh-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/devices-zh-light.svg">
  <img alt="显卡、固态硬盘、网卡经过 Kiln 检查后交给 Windows 虚拟机；USB 设备按编号认" src="images/devices-zh-light.svg" width="100%">
</picture>

显卡、固态硬盘、网卡通过 VFIO 交给虚拟机。Kiln 先检查：IOMMU 已经打开，同一个 IOMMU 组的设备都写进了配置，主机没有在用它显示画面、挂载硬盘或上网。USB 设备按厂商和产品编号认。

### 关机后主机还原

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/restore-zh-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/restore-zh-light.svg">
  <img alt="显卡、主机的程序、硬件中断、CPU 调频在开机前、虚拟机运行中、关机后的样子，关机后恢复原来的值" src="images/restore-zh-light.svg" width="100%">
</picture>

Kiln 每次改动之前，先记下原来的值。虚拟机关掉，或者启动到一半失败，就按相反的顺序改回去。Kiln 自己重启时，正在运行的虚拟机不受影响。

### 一套前后一致的硬件身份

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/identity-zh-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/identity-zh-light.svg">
  <img alt="一份身份配置，同时写进整机信息、ACPI 表、UEFI 固件、PCI 设备、固态硬盘和网卡" src="images/identity-zh-light.svg" width="100%">
</picture>

[kiln-hardware-profile](https://github.com/kiln-vm/kiln-hardware-profile) 把一套 OEM 身份写进启动计划，让 SMBIOS、ACPI、PCI、硬盘、网卡和固件里的信息互相对得上。同一台虚拟机每次启动都一样；想换成另一个品牌的电脑，或换回以前的那台，用 `kiln vm identity` 一条命令就行。[kiln-ovmf](https://github.com/kiln-vm/kiln-ovmf) 开机时读取自己那部分，所以一份固件能给所有虚拟机用。

### 只加了四个补丁的 QEMU

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/patches-zh-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/patches-zh-light.svg">
  <img alt="官方 QEMU 上的四个补丁：USB 修复一直开；硬件信息、USB 输入、AMD 虚拟化默认关" src="images/patches-zh-light.svg" width="100%">
</picture>

[kiln-qemu](https://github.com/kiln-vm/kiln-qemu) 是 QEMU 11.1.4 加四个补丁，一类一个。新加的功能都有自己的参数，不设置就和原版一样。一直生效的只有 USB 修复，它改正了 QEMU 的两处错误，其中一处会让虚拟机只卡了一下，USB 耳机却断声两秒。

### 在 Windows 里检查结果

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/checks-zh-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/checks-zh-light.svg">
  <img alt="九条规则：品牌、ACPI、PCI、机箱和部件、处理器、内存、BIOS 版本、显示适配器、安全启动和 TPM" src="images/checks-zh-light.svg" width="100%">
</picture>

[kiln-vm-check](https://github.com/kiln-vm/kiln-vm-check) 是一个 Windows x64 程序，不用安装，只读不改。它从 12 个方面收集硬件信息，用九条规则互相核对，报告存成文本和 JSON。

## 仓库

| 仓库 | 最新版本 | 许可证 | 是什么 |
| :--- | :--- | :--- | :--- |
| **[kiln](https://github.com/kiln-vm/kiln)** | `v0.11.1` | Apache-2.0 | `kilnd` 服务和 `kiln` 命令：看计划、启动、分配 CPU 核和设备、还原主机 |
| **[kiln-qemu](https://github.com/kiln-vm/kiln-qemu)** | `v1.2.2` | GPL-2.0 | QEMU 11.1.4 加四个补丁，一类一个 |
| **[kiln-ovmf](https://github.com/kiln-vm/kiln-ovmf)** | `v1.1.1` | Apache-2.0 | UEFI 固件（`edk2-stable202611`），带安全启动、TPM 2.0 和自己的开机 Logo，身份按虚拟机设置 |
| **[kiln-hardware-profile](https://github.com/kiln-vm/kiln-hardware-profile)** | `v1.5.0` | Apache-2.0 | Kiln 插件，自带五套 OEM 身份配置 |
| **[kiln-vm-check](https://github.com/kiln-vm/kiln-vm-check)** | `v1.2.0` | Apache-2.0 | Windows 程序，报告硬件身份以及各处是否一致 |

## 开始使用

需要一台装了 Linux 的 x86_64 电脑，支持 KVM，使用 systemd；要把 PCI 设备交给虚拟机，还需要 IOMMU。下载发行版，再按[安装说明](https://github.com/kiln-vm/kiln/blob/main/README.zh-CN.md#安装)操作：

```bash
gh release download v0.11.1 --repo kiln-vm/kiln
gh release download v1.2.2 --repo kiln-vm/kiln-qemu
gh release download v1.1.1 --repo kiln-vm/kiln-ovmf
gh release download v1.5.0 --repo kiln-vm/kiln-hardware-profile
gh release download v1.2.0 --repo kiln-vm/kiln-vm-check
```

之后，一台虚拟机只要四条命令：

```bash
kiln vm apply win11.toml    # 检查配置并保存
kiln plan win11             # 看启动会做什么
kiln vm start win11
kiln vm shutdown win11
```
