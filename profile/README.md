<div align="center">

# ZeroOne OS

**A custom Android 17 ROM based on LineageOS 24.0**

Rolling release · built for the POCO F7 (`onyx`)

[Source manifest](https://github.com/ZeroOne-OS/android) ·
[Changelog](https://github.com/ZeroOne-OS/OTA/blob/zero-17/changelog/onyx.md) ·
[ZeroOne Hub](https://github.com/ZeroOne-OS/android_packages_apps_ZeroOneHub)

</div>

---

## Status

In development. **No builds have been released yet.** Releases will be listed in the
[OTA repository](https://github.com/ZeroOne-OS/OTA).

## In the source

Features in the `zero-17` branch. Some are still being tested.

| | |
|---|---|
| **Look** | Quick Settings and Control Center styles, tile styles, lock screen clocks, boot animation and transition styles, Dynamic Bar |
| **Multitasking** | Floating windows, dual apps |
| **Privacy** | Cloax private space, app lock |
| **Tools** | ZeroOne Hub, per-app refresh rate, Quick Tap, face unlock, Smartspacer, bypass charging |

## Getting the source

```bash
repo init -u https://github.com/ZeroOne-OS/android.git -b zero-17 --git-lfs
repo sync
```

This syncs the platform source. Device trees are not part of the manifest.

## Repositories

| Area | Repositories |
|---|---|
| Platform | [manifest](https://github.com/ZeroOne-OS/android) · [frameworks_base](https://github.com/ZeroOne-OS/android_frameworks_base) · [Settings](https://github.com/ZeroOne-OS/android_packages_apps_Settings) · [vendor_lineage](https://github.com/ZeroOne-OS/android_vendor_lineage) |
| Apps | [ZeroOne Hub](https://github.com/ZeroOne-OS/android_packages_apps_ZeroOneHub) · [Cloax](https://github.com/ZeroOne-OS/android_packages_apps_Cloax) · [LMOFreeform](https://github.com/ZeroOne-OS/android_packages_apps_LMOFreeform) |
| POCO F7 | [kernel](https://github.com/ZeroOne-OS/android_kernel_xiaomi_sm8735) · [modules](https://github.com/ZeroOne-OS/android_kernel_xiaomi_sm8735-modules) · [devicetrees](https://github.com/ZeroOne-OS/android_kernel_xiaomi_sm8735-devicetrees) |
| Releases | [OTA](https://github.com/ZeroOne-OS/OTA) |

## Credits

ZeroOne OS builds on the work of others. Authorship is kept in each repository's history and
file headers.

- [LineageOS](https://github.com/LineageOS), the base
- [AxionOS](https://github.com/AxionAOSP): Cloax, app lock, dual apps
- [LMODroid](https://github.com/LMODroid): floating windows, lock screen clocks
- [DerpFest](https://github.com/DerpFest-AOSP): ported features
- [Paranoid Android](https://github.com/AOSPA): Paranoid Sense
- [TheParasiteProject](https://github.com/TheParasiteProject): Columbus (Quick Tap)
- [Kieron Quinn](https://github.com/KieronQuinn): Smartspacer
- [PixelOS](https://github.com/PixelOS-AOSP): Google apps packaging

---

<div align="center">

Maintained by Fakhri Adi Saputra

</div>
