# Kiln VM

[English](README.md) | 简体中文

面向工作站与工控场景的模块化 Linux KVM/VFIO 虚拟化平台，以及一套让 OEM 固件与硬件身份保持一致的工具。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ecosystem-zh-dark.svg">
  <img alt="kiln-vm 生态：kiln-hardware-profile、kiln、kiln-qemu、kiln-ovmf 与 kiln-vm-check" src="images/ecosystem-zh-light.svg" width="100%">
</picture>

> [!TIP]
> **推荐搭配：整套组件。** 用 [Kiln](https://github.com/kiln-vm/kiln) 管理虚拟机，用 [kiln-qemu](https://github.com/kiln-vm/kiln-qemu) 作为 QEMU、[kiln-ovmf](https://github.com/kiln-vm/kiln-ovmf) 作为 UEFI 固件，加上 [kiln-hardware-profile](https://github.com/kiln-vm/kiln-hardware-profile) 生成一致的 OEM 硬件身份，最后在 Windows 里用 [kiln-vm-check](https://github.com/kiln-vm/kiln-vm-check) 核对。各组件也能单独搭配原版 QEMU 和 OVMF 使用，但只有整套配合，同一份身份才能贯穿 SMBIOS、ACPI、PCI 和固件。

## 仓库

| 仓库 | 最新版本 | 许可证 | 作用 |
| :--- | :--- | :--- | :--- |
| **[kiln](https://github.com/kiln-vm/kiln)** | `v0.10.0` | Apache-2.0 | 编排器：`kilnd` 守护进程 + `kiln` 命令行。直连 QMP、Plan v2 预演、独占绑核、VFIO 直通、USB 自动回插、回滚日志、崩溃接管 |
| **[kiln-qemu](https://github.com/kiln-vm/kiln-qemu)** | `v1.2.2` | GPL-2.0 | QEMU 11.1.4 加按类别划分的补丁：SMBIOS 机箱与内存字段、ACPI 表头参数、PCI/NVMe ID 覆盖、HDA 编解码器厂商、USB 直通修复与输入控制、AMD 虚拟化 |
| **[kiln-ovmf](https://github.com/kiln-vm/kiln-ovmf)** | `v1.1.1` | Apache-2.0 | 一份 UEFI 固件，经 `fw_cfg` 切换任意 OEM 身份（`edk2-stable202611`，4 MB + SMM + Secure Boot + TPM 2.0），自定义开机 Logo，离线 NVRAM 清理 |
| **[kiln-hardware-profile](https://github.com/kiln-vm/kiln-hardware-profile)** | `v1.4.0` | Apache-2.0 | Plan v2 插件：5 套 OEM 预设，确定性生成 SMBIOS/ACPI/PCI/NVMe/MAC 身份、电池 `.aml`，以及给 kiln-ovmf 的固件键 |
| **[kiln-vm-check](https://github.com/kiln-vm/kiln-vm-check)** | `v1.2.0` | Apache-2.0 | 零依赖 Windows x64 工具（`vm-check.exe`），报告客户机的硬件身份与跨来源一致性 |

## 启动与核对流程

```mermaid
flowchart LR
    A["vm.toml + host.toml"] --> B["kiln plan / vm start"]
    B --> C["kiln-hardware-profile<br/>OEM 身份 + -fw_cfg 键"]
    C --> D["kiln-qemu + KVM<br/>带 VFIO 设备的客户机"]
    C -. "opt/org.kiln/*" .-> E["kiln-ovmf<br/>固件应用身份"]
    E --> D
    D --> F["Windows 11 客户机"]
    F --> G["kiln-vm-check<br/>身份与一致性报告"]
```

## 下载发行版

```bash
gh release download v0.10.0 --repo kiln-vm/kiln
gh release download v1.2.2 --repo kiln-vm/kiln-qemu
gh release download v1.1.1 --repo kiln-vm/kiln-ovmf
gh release download v1.4.0 --repo kiln-vm/kiln-hardware-profile
gh release download v1.2.0 --repo kiln-vm/kiln-vm-check
```
