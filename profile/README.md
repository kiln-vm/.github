# Kiln VM

English | [简体中文](README.zh-CN.md)

A modular Linux KVM/VFIO virtualization platform with a coherent OEM firmware and hardware identity toolchain, built for dedicated workstations and industrial hosts.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ecosystem-dark.svg">
  <img alt="The kiln-vm ecosystem: kiln-hardware-profile, kiln, kiln-qemu, kiln-ovmf and kiln-vm-check" src="images/ecosystem-light.svg" width="100%">
</picture>

> [!TIP]
> **Recommended setup: the full stack.** Run VMs with [Kiln](https://github.com/kiln-vm/kiln), use [kiln-qemu](https://github.com/kiln-vm/kiln-qemu)
> as the QEMU binary and [kiln-ovmf](https://github.com/kiln-vm/kiln-ovmf) as the UEFI firmware, add
> [kiln-hardware-profile](https://github.com/kiln-vm/kiln-hardware-profile) for a coherent OEM hardware identity, and check
> the result inside Windows with [kiln-vm-check](https://github.com/kiln-vm/kiln-vm-check). Each part also works on its own
> with stock QEMU and OVMF, but only together does one identity reach SMBIOS, ACPI, PCI and the firmware.

## Repositories

| Repository | Latest | License | Role |
| :--- | :--- | :--- | :--- |
| **[kiln](https://github.com/kiln-vm/kiln)** | `v0.10.0` | Apache-2.0 | Orchestrator: `kilnd` daemon + `kiln` CLI. Direct QMP, dry-run Plan v2, exclusive CPU pinning, VFIO passthrough, USB auto-replug, undo-journal rollback, crash takeover |
| **[kiln-qemu](https://github.com/kiln-vm/kiln-qemu)** | `v1.2.2` | GPL-2.0 | QEMU 11.1.4 with patches by category: SMBIOS chassis and memory fields, ACPI header options, PCI/NVMe ID overrides, HDA codec vendor, USB passthrough fixes and input control, AMD virtualization |
| **[kiln-ovmf](https://github.com/kiln-vm/kiln-ovmf)** | `v1.1.1` | Apache-2.0 | One UEFI firmware for any OEM identity, set through `fw_cfg` (`edk2-stable202611`, 4 MB + SMM + Secure Boot + TPM 2.0), custom boot logo, offline NVRAM cleaner |
| **[kiln-hardware-profile](https://github.com/kiln-vm/kiln-hardware-profile)** | `v1.4.0` | Apache-2.0 | Plan v2 plugin: 5 OEM presets, deterministic SMBIOS/ACPI/PCI/NVMe/MAC identity, battery `.aml`, firmware keys for kiln-ovmf |
| **[kiln-vm-check](https://github.com/kiln-vm/kiln-vm-check)** | `v1.2.0` | Apache-2.0 | Zero-dependency Windows x64 tool (`vm-check.exe`) that reports the guest's hardware identity and cross-source consistency |

## Boot and verification flow

```mermaid
flowchart LR
    A["vm.toml + host.toml"] --> B["kiln plan / vm start"]
    B --> C["kiln-hardware-profile<br/>OEM identity + -fw_cfg keys"]
    C --> D["kiln-qemu + KVM<br/>guest with VFIO devices"]
    C -. "opt/org.kiln/*" .-> E["kiln-ovmf<br/>firmware applies the identity"]
    E --> D
    D --> F["Windows 11 guest"]
    F --> G["kiln-vm-check<br/>identity and consistency report"]
```

## Download the releases

```bash
gh release download v0.10.0 --repo kiln-vm/kiln
gh release download v1.2.2 --repo kiln-vm/kiln-qemu
gh release download v1.1.1 --repo kiln-vm/kiln-ovmf
gh release download v1.4.0 --repo kiln-vm/kiln-hardware-profile
gh release download v1.2.0 --repo kiln-vm/kiln-vm-check
```
