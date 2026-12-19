# OpenCore EFI — Dell OptiPlex 9020 MT — macOS Tahoe (26.x)

A working OpenCore EFI for the **Dell OptiPlex 9020 Mini Tower** running **macOS Tahoe 26.x**
(tested on macOS 26.7.4, build 25G429).

**This EFI is sanitised.** It contains no serial number, no MLB and no SystemUUID — you must
generate your own (see [Before you boot](#before-you-boot)). Everything else is the tested
configuration, including the SMBIOS model that makes iMessage, AirDrop and Apple Music DRM work.

---

## What's inside

| | |
|---|---|
| OpenCore | 1.0.8 (release build) |
| SMBIOS | `iMacPro1,1` |
| Boot-args | `keepsyms=1 -wegnoegpu agdpmod=vit9696 -lilubetaall -amfipassbeta debug=0x100 -no_compat_check -alcbeta` |
| `csr-active-config` | `03080000` (SIP partially disabled — required by AMFIPass) |
| `SecureBootModel` | `Disabled` |
| ACPI | `SSDT-EC`, `SSDT-HPET`, `SSDT-PLUG`, `SSDT-Bridge`, `SSDT-USB-Reset`, `SSDT-USBX`, `SSDT-XOSI`, `SSDT-PMC` |
| Kexts | Lilu, VirtualSMC, SMCProcessor, SMCSuperIO, SMCDellSensors, WhateverGreen, AppleALC, AppleALCU, IntelMausi, FeatureUnlock, CryptexFixup, AMFIPass, USBMap, SimpleBCM |
| Drivers | `HfsPlus.efi`, `OpenRuntime.efi`, `OpenCanopy.efi` |

## Hardware it was built for

- Dell OptiPlex 9020 MT (Haswell, Q87 chipset, HD Graphics 4600 / `0x0412`)
- Display: internal DP/DVI, iGPU only (`-wegnoegpu`, `ig-platform-id 0x0d220003`)
- Audio: Realtek ALC on-board, layout-id `13` (`AppleALC` + `AppleALCU`)
- Ethernet: Intel I217-LM (`IntelMausi`)
- Wi-Fi/BT: Broadcom BCM94360-family combo card (`SimpleBCM` for AirDrop/Continuity)
- SMC: Dell sensors (`SMCDellSensors`)

If your 9020 has different Wi-Fi (Intel) or a dGPU, you will need to adjust the kexts and
`DeviceProperties` accordingly.

---

## Before you boot

### 1. Generate your own SMBIOS identity

Open `EFI/OC/config.plist` in **OpenCore Configurator** (or ProperTree) and go to
`PlatformInfo → Generic`:

1. Set `SystemProductName` to `iMacPro1,1`.
2. Press **Generate** next to `SystemSerialNumber` (this also fills `MLB`).
3. Press **Generate** next to `SystemUUID`.
4. Press **Generate** next to `ROM` (or paste your Ethernet MAC without separators).
5. Keep `SpoofVendor = True`, `UpdateSMBIOSMode = Create`, `UpdateDataHub = True`,
   `UpdateNVRAM = True`, `UpdateSMBIOS = True`.
6. Save.

> **Do not share your generated serial/MLB/UUID with anyone.** They are tied to your
> Apple ID's iMessage and DRM identity.

### 2. USB map

`USBMap.kext` was made for this machine's ports and the `iMacPro1,1` SMBIOS. If your 9020's
USB ports differ (front/rear headers, add-in cards), re-map them with
[USBMap](https://github.com/corpnewt/USBMap) and replace the kext.

### 3. Install macOS Tahoe

1. Create a Tahoe USB installer (e.g. `createinstallmedia`).
2. Mount the USB's EFI partition and copy this `EFI` folder to it (replace the existing one).
3. Boot the USB, pick **Install macOS Tahoe**.
4. After install, copy the same `EFI` folder to the internal disk's EFI partition.

---

## Notes and known quirks

### iMessage / AirDrop / Apple Music

With `iMacPro1,1` **and your own generated serial/MLB/UUID pair**, iMessage sign-in, AirDrop
and Apple Music (including DRM-protected streaming) all work. This was the single most
important finding while building this EFI: with the older `iMac20,2` SMBIOS, Apple Music
stalled at 0:00 with `TimeoutMediaStart (5400)` / `-15842` key-request errors.

**AirDrop comes and goes.** This is a radio-coexistence limit, not a broken AirDrop: AWDL
(AirDrop's transport) shares the Wi-Fi card with Bluetooth A2DP and normal Wi-Fi. To make it
reliable:

- disconnect Bluetooth audio (speakers/headphones) while AirDropping,
- use 5 GHz Wi-Fi,
- keep both screens awake,
- AirDrop from the Finder **Share** menu rather than the AirDrop window.

### SIP / AMFIPass

`csr-active-config` is `03080000` and `AMFIPass.kext` is loaded — that combination is what
lets AMFI run with SIP partially disabled. Do not "fix" SIP with `csrutil enable` in Recovery:
OpenCore writes `csr-active-config` back at every boot, so it will not stick, and it is not
needed.

### OpenCore log files

OpenCore writes `opencore-*.txt` logs to the EFI root. They are harmless; delete them if you
like a tidy EFI.

---

## Credits / upstream

- [OpenCore](https://github.com/acidanthera/OpenCorePkg) and the Acidanthera kexts (Lilu,
  VirtualSMC, WhateverGreen, AppleALC, FeatureUnlock, CryptexFixup, …)
- [AMFIPass](https://github.com/dhinakg/AMFIPass) by dhinakg
- [SimpleBCM](https://github.com/laobamac/SimpleBCM) by laobamac
- [USBMap](https://github.com/corpnewt/USBMap) by corpnewt

## Disclaimer

Hackintosh is not supported by Apple. Use at your own risk; keep a backup and a working
installer USB. This EFI is provided as-is, with no warranty.
