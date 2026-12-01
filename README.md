# ASRock Desktop AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ASRock Desktop AMD** (Desktop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ASRock AB350M-HDV** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASRock-Desktop-AMD-Hackintosh-EFI/releases/download/latest/ASRock-AB350M-HDV-EFI.7z) · [Details](https://ocboot.com/asrock-ab350m-hdv-efi/) |
| **ASRock X300M-STX** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASRock-Desktop-AMD-Hackintosh-EFI/releases/download/latest/ASRock-X300M-STX-EFI.7z) · [Details](https://ocboot.com/asrock-x300m-stx-efi/) |
| **ASRock X570 Steel Legend Radeon VII** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASRock-Desktop-AMD-Hackintosh-EFI/releases/download/latest/ASRock-X570-Steel-Legend-Radeon-VII-EFI.7z) · [Details](https://ocboot.com/asrock-x570-steel-legend-radeon-efi/) |

## Model Notes & BIOS Settings

### ASRock AB350M-HDV

Ryzen 5 5500GT iGPU-only build. You must configure the BIOS according to the instructions in the EFI package's BIOS settings guide; otherwise, macOS will not install or boot properly.

### ASRock X300M-STX

STX mini-PC form factor build.

AMD iGPU-only installation: the iGPU is accelerated, but hardware video decoding is not supported, and there is no working microphone. Be sure to update the BIOS to the latest version (1.80F was the latest at the time of installation).

- BIOS must be updated to the latest version (1.80F at the time of testing)
- AMD iGPU-only setup; no hardware video decoding
- No microphone

### ASRock X570 Steel Legend Radeon VII

It is recommended to flash the BIOS to the latest version first.

Notes: In "About This Mac", the processor name cannot be customized to show the actual CPU model; this is purely cosmetic and does not affect performance. Additionally, there is a shutdown-causes-reboot issue with no known fix at this time.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ASRock-Desktop-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
