# HP ZBook — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-5-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP ZBook** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP ZBook 14u 15u G5** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ZBook-Hackintosh-EFI/releases/download/latest/HP-ZBook-14u-15u-G5-EFI.7z) · [Details](https://ocboot.com/hp-zbook-14u-15u-g5-efi/) |
| **HP ZBook 15 17 G1** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ZBook-Hackintosh-EFI/releases/download/latest/HP-ZBook-15-17-G1-EFI.7z) · [Details](https://ocboot.com/hp-zbook-15-17-g1-efi/) |
| **HP ZBook Studio G3-15 17 G3** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ZBook-Hackintosh-EFI/releases/download/latest/HP-ZBook-Studio-G3-15-17-G3-EFI.7z) · [Details](https://ocboot.com/hp-zbook-studio-15-17-g3-efi/) |
| **HP ZBook Studio G4-15 17 G4** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ZBook-Hackintosh-EFI/releases/download/latest/HP-ZBook-Studio-G4-15-17-G4-EFI.7z) · [Details](https://ocboot.com/hp-zbook-studio-15-17-g4-efi/) |
| **HP ZBook Studio G5-15 17 G5** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-ZBook-Hackintosh-EFI/releases/download/latest/HP-ZBook-Studio-G5-15-17-G5-EFI.7z) · [Details](https://ocboot.com/hp-zbook-studio-15-17-g5-efi/) |

## Model Notes & BIOS Settings

### HP ZBook 14u 15u G5

Compatible with: EliteBook 840 G5

### HP ZBook 15 17 G1

The audio codec is IDT (uncommon, but driven with working sound).

dGPU does not work; iGPU works normally.

CPU power management, trackpad, and battery readout all work.

Both Wi-Fi and Ethernet work properly.

### HP ZBook Studio G3-15 17 G3

Compatible with 6th-gen ZBook 15/17 G3 and E3-1535M v5 variants, including 6th-gen ZBook Studio G3.

This configuration is for the 4K display model (previously tested on a 1080p model as well). In BIOS -> Advanced -> Built-In Device Options, set Video Memory (DVMT Pre-Allocated) to 128MB, and under Secure Boot disable Legacy Boot/CSM and disable Secure Boot.

In BIOS Settings, under Secure Boot options, disable Legacy Boot/CSM and disable Secure Boot.

Working: iGPU, audio, mic, Ethernet, Wi-Fi, Bluetooth, HiDPI, brightness, battery, trackpad, USB, Type-C. Card reader status unknown; external display untested.

### HP ZBook Studio G4-15 17 G4

Compatible with 7th-gen ZBook 15/17 and Studio G4 models.

This laptop has a 4K display; during setup, make sure to enter BIOS -> Device Management and set Video Memory (DVMT Pre-Allocated) to 128MB.

Set Video Memory to 128MB in BIOS settings.

### HP ZBook Studio G5-15 17 G5

4K display version.

Supports i5-8300H, i5-8400H, i7-8750H, i7-8850H, and i9-8950HK.

E-2176M and E-2186M variants are untested and compatibility is not guaranteed.

Supports both 1080p and 4K versions; setting Video Memory (DVMT Pre-Allocated) to 128MB in BIOS is strongly recommended.

BIOS setting screenshots are included in the BIOS directory for reference.

External display support is unknown and likely unavailable, as external ports are typically wired directly to the dGPU.

Generally compatible with ZBook 15 17 G5, and potentially 15 17 G6.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-ZBook-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
