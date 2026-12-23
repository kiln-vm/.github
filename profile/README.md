# Kiln VM

English | [简体中文](README.zh-CN.md)

A modular Linux KVM/VFIO virtualization platform and coherent OEM firmware/hardware toolchain built for dedicated workstations and industrial hosts.

![Kiln VM Ecosystem Architecture](ecosystem.svg)

## Repositories

| Repository | Latest Release | License | Role |
| :--- | :--- | :--- | :--- |
| **[kiln](https://github.com/kiln-vm/kiln)** | `v0.9.3` | Apache-2.0 | Core orchestration daemon (`kilnd`), CLI (`kiln`), and web gateway — direct QMP, dry-run Plan v2, exclusive CPU pinning, VFIO passthrough, USB auto-replug, undo-journal rollback, and crash takeover |
| **[kiln-hardware-profile](https://github.com/kiln-vm/kiln-hardware-profile)** | `v1.2.1` | Apache-2.0 | Deterministic Plan v2 plugin providing 5 coherent OEM presets, byte-aligned battery `.aml` tables, SMBIOS/ACPI/PCI/NVMe/real-OUI MAC synthesis, and `-fw_cfg` firmware sync |
| **[kiln-ovmf](https://github.com/kiln-vm/kiln-ovmf)** | `v1.1.0` | Apache-2.0 | Universal dynamic OEM UEFI firmware based on `edk2-stable202611` (`4 MB + SMM + Secure Boot + TPM 2.0`), custom boot logo, and offline NVRAM cleaner |
| **[kiln-vm-check](https://github.com/kiln-vm/kiln-vm-check)** | `v1.2.0` | Apache-2.0 | Zero-dependency single-file Windows x64 hardware & 9-rule cross-source coherence diagnostic tool (`vm-check.exe`) |

## End-to-End Boot & Verification Flow

```mermaid
flowchart LR
    A["vm.toml + host.toml"] --> B["kiln plan / vm start"]
    B --> C["kiln-hardware-profile<br/>Synthesize OEM Plan + -fw_cfg"]
    C --> D["QEMU / KVM<br/>Launch Isolated VFIO Guest"]
    C -. "opt/org.kiln/*" .-> E["kiln-ovmf<br/>Dynamic PEI PCDs + Secure Boot"]
    E --> D
    D --> F["Windows 11 Guest"]
    F --> G["kiln-vm-check (vm-check.exe)<br/>13-Dimension Coherence Audit"]
```

## Quick Artifact Download

```bash
gh release download v0.9.3 --repo kiln-vm/kiln
gh release download v1.1.0 --repo kiln-vm/kiln-ovmf
gh release download v1.2.1 --repo kiln-vm/kiln-hardware-profile
gh release download v1.2.0 --repo kiln-vm/kiln-vm-check
```
