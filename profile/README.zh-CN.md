# Kiln VM

[English](README.md) | 简体中文

面向工作站与工控场景的模块化 Linux KVM/VFIO 虚拟化平台与全链路 OEM 固件/硬件一致化工具集。

![Kiln VM 生态架构图](ecosystem.svg)

## 开源仓库总览

| 仓库 | 最新版本 | 许可证 | 职责 |
| :--- | :--- | :--- | :--- |
| **[kiln](https://github.com/kiln-vm/kiln)** | `v0.9.3` | Apache-2.0 | 核心编排平台（`kilnd` 守护进程 + `kiln` CLI + Web 网关）：直连 QMP、确定性 Plan v2 预览、L3 感知独占绑核、VFIO 直通、USB 自动回插、回滚日志与崩溃接管 |
| **[kiln-hardware-profile](https://github.com/kiln-vm/kiln-hardware-profile)** | `v1.2.1` | Apache-2.0 | 确定性 Plan v2 硬件身份插件：内置 5 套 OEM 预设、同步电池 `.aml`、SMBIOS/ACPI/PCI/NVMe/真实 OUI MAC 合成与 `-fw_cfg` 动态固件联动 |
| **[kiln-ovmf](https://github.com/kiln-vm/kiln-ovmf)** | `v1.1.0` | Apache-2.0 | 基于 `edk2-stable202611` 的通用动态 OEM UEFI 固件（`4 MB + SMM + Secure Boot + TPM 2.0`），内置自定义开机 Logo 与离线 NVRAM 清理脚本 |
| **[kiln-vm-check](https://github.com/kiln-vm/kiln-vm-check)** | `v1.2.0` | Apache-2.0 | 零依赖单文件 Windows x64 硬件信息与 9 项整机跨源一致性体检工具（`vm-check.exe`） |

## 端到端启动与验收流程

```mermaid
flowchart LR
    A["vm.toml + host.toml"] --> B["kiln plan / vm start"]
    B --> C["kiln-hardware-profile<br/>合成 OEM 计划与 -fw_cfg"]
    C --> D["QEMU / KVM<br/>拉起隔离态 VFIO 客户机"]
    C -. "opt/org.kiln/*" .-> E["kiln-ovmf<br/>PEI 动态 PCD 与 Secure Boot"]
    E --> D
    D --> F["Windows 11 客户机"]
    F --> G["kiln-vm-check (vm-check.exe)<br/>13 维度一致性验收体检"]
```

## 快速拉取成品

```bash
gh release download v0.9.3 --repo kiln-vm/kiln
gh release download v1.1.0 --repo kiln-vm/kiln-ovmf
gh release download v1.2.1 --repo kiln-vm/kiln-hardware-profile
gh release download v1.2.0 --repo kiln-vm/kiln-vm-check
```
