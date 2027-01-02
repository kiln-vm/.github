<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/banner-light.svg">
  <img alt="Kiln VM: Windows and Linux VMs on a Linux PC, with real devices and CPU cores of their own" src="images/banner-light.svg" width="100%">
</picture>

English | [简体中文](README.zh-CN.md)

</div>

Kiln VM is five open-source projects for running KVM virtual machines on a Linux PC that is mostly there for them.
You describe a VM in one text file. Kiln shows you what a start will do, does it, and puts the host back when the VM stops.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/uses-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/uses-light.svg">
  <img alt="Three uses: Windows with its own graphics card on a workstation, control software on an industrial PC, more VMs for building and testing" src="images/uses-light.svg" width="100%">
</picture>

## How the parts work together

Five repositories, in the order they act:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/parts-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/parts-light.svg">
  <img alt="1 kiln-hardware-profile writes the hardware identity, 2 kiln starts the VM, 3 kiln-qemu runs it, 4 kiln-ovmf boots it, 5 kiln-vm-check checks the result inside Windows" src="images/parts-light.svg" width="100%">
</picture>

> [!TIP]
> **Recommended setup: all five.** Each part also works on its own with stock QEMU and OVMF, but only together does one
> identity reach SMBIOS, ACPI, PCI and the firmware.

## What you get

### See the plan before anything starts

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/plan-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/plan-light.svg">
  <img alt="A TOML file for the VM win11 next to the output of kiln plan win11" src="images/plan-light.svg" width="100%">
</picture>

One file per VM. `kiln plan` lists everything a start would do: the QEMU command, the CPU cores, the files and devices,
the changes to the host. It touches nothing, and a plan with errors cannot be started. The picture shows real output with
some lines left out.

### CPU cores that belong to the VM

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/cores-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/cores-light.svg">
  <img alt="A 16-core CPU with two L3 caches: win11 has six cores, debian-dev has two, the host keeps one core in each cache, the rest is free" src="images/cores-light.svg" width="100%">
</picture>

Two VMs on a Ryzen 9 7945HX. `win11` gets six whole cores that share one L3 cache, the fastest ones first; `debian-dev`
uses the cores named in its file. The host keeps one core in each L3 cache. Two switches also keep the host's programs
and interrupts off the cores of `win11`.

### Real devices in the VM

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/devices-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/devices-light.svg">
  <img alt="Graphics card, SSD and network card pass Kiln&#x27;s checks on their way into a Windows VM; USB devices are found by their ID" src="images/devices-light.svg" width="100%">
</picture>

Graphics cards, SSDs and network cards go to the VM through VFIO. Kiln first checks that the IOMMU is on, that every
device of the IOMMU group is in the VM's file, and that the host is not using it for its screen, a mounted disk or its
network connection. USB devices are found by vendor and product ID.

### A host that goes back to how it was

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/restore-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/restore-light.svg">
  <img alt="Graphics card, host programs, interrupts and CPU speed before a start, while the VM runs, and back to the old values after shutdown" src="images/restore-light.svg" width="100%">
</picture>

Kiln writes down every old value before it changes one. When the VM stops, or a start fails halfway, it puts them back in
reverse order. If Kiln itself restarts, running VMs keep running.

### One hardware identity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/identity-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/identity-light.svg">
  <img alt="One profile sets the system, ACPI tables, UEFI firmware, PCI devices, SSD and network card" src="images/identity-light.svg" width="100%">
</picture>

[kiln-hardware-profile](https://github.com/kiln-vm/kiln-hardware-profile) writes one coherent OEM identity into the plan, so that SMBIOS, ACPI,
PCI, disks, network card and firmware agree with each other. A VM gets the same values at every start.
One command, `kiln vm identity`, turns it into a computer of another brand, or back into an earlier one.
[kiln-ovmf](https://github.com/kiln-vm/kiln-ovmf) reads its part while booting, so one firmware file serves all VMs.

### QEMU with four patches

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/patches-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/patches-light.svg">
  <img alt="Four patches on stock QEMU: USB fixes are always on; hardware details, USB input and AMD virtualization are off by default" src="images/patches-light.svg" width="100%">
</picture>

[kiln-qemu](https://github.com/kiln-vm/kiln-qemu) is QEMU 11.1.4 with one patch per category. Everything new has its own option; without it, QEMU
behaves like the stock version. Only the USB fixes are always on. They correct two mistakes in QEMU, one of which turned a
short stall of the VM into two seconds of silence in a USB headset.

### A check inside Windows

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/checks-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/checks-light.svg">
  <img alt="Nine rules: brand, ACPI, PCI, case and parts, processor, memory, BIOS version, display adapters, Secure Boot and TPM" src="images/checks-light.svg" width="100%">
</picture>

[kiln-vm-check](https://github.com/kiln-vm/kiln-vm-check) is a single program for Windows x64. It needs no installation and only reads. It collects
hardware information in 12 areas, compares it with nine rules, and saves the report (in Chinese) as text and JSON.

## Repositories

| Repository | Latest | License | What it is |
| :--- | :--- | :--- | :--- |
| **[kiln](https://github.com/kiln-vm/kiln)** | `v0.11.1` | Apache-2.0 | The `kilnd` service and the `kiln` command: plan, start, CPU cores, devices, undo |
| **[kiln-qemu](https://github.com/kiln-vm/kiln-qemu)** | `v1.2.2` | GPL-2.0 | QEMU 11.1.4 with four patches, one per category |
| **[kiln-ovmf](https://github.com/kiln-vm/kiln-ovmf)** | `v1.1.1` | Apache-2.0 | UEFI firmware (`edk2-stable202611`) with Secure Boot, TPM 2.0 and its own boot logo; the identity is set per VM |
| **[kiln-hardware-profile](https://github.com/kiln-vm/kiln-hardware-profile)** | `v1.5.0` | Apache-2.0 | Kiln plugin with five OEM profiles |
| **[kiln-vm-check](https://github.com/kiln-vm/kiln-vm-check)** | `v1.2.0` | Apache-2.0 | Windows program that reports the hardware identity and whether it is consistent |

## Get started

You need an x86_64 PC with Linux, KVM and systemd, plus an IOMMU if you want to pass PCI devices through. Download the
releases and follow the [installation steps](https://github.com/kiln-vm/kiln#installation):

```bash
gh release download v0.11.1 --repo kiln-vm/kiln
gh release download v1.2.2 --repo kiln-vm/kiln-qemu
gh release download v1.1.1 --repo kiln-vm/kiln-ovmf
gh release download v1.5.0 --repo kiln-vm/kiln-hardware-profile
gh release download v1.2.0 --repo kiln-vm/kiln-vm-check
```

Then a VM takes four commands:

```bash
kiln vm apply win11.toml    # check the file and save it
kiln plan win11             # see what a start would do
kiln vm start win11
kiln vm shutdown win11
```
