# Nusantara 10 for the ASUS ZenFone Max M1 (X00P / X00PD)

An **unofficial** Nusantara Project Android 10 ROM with Linux 4.9. This repository holds the ROM releases and the
source manifest.

> [!WARNING]
> This ROM has only been tested on one X00PD. Back up your data first, and use it at your own risk.

## Download

Get the ROM and its changelog from the [releases page](https://github.com/xyzsteven/manifest_asus_X00PD/releases).
The zip that ends in `-KSU` includes KernelSU-Next, the other one has no root.

## Install

1. Copy the ROM zip and an Android 10 arm64 GApps zip to a micro SD card. GApps are optional.
2. In TWRP, choose **Wipe > Format Data**, then reboot to recovery again. This erases the internal storage.
3. Install the ROM zip, then the GApps zip, and reboot.

What works is listed in the [device tree README](https://github.com/xyzsteven/device_asus_X00PD#status).

## Repositories

| Repository | Content |
|---|---|
| [device_asus_X00PD](https://github.com/xyzsteven/device_asus_X00PD) | Device tree and ROM patches |
| [vendor_asus_X00PD](https://github.com/xyzsteven/vendor_asus_X00PD) | Vendor files |
| [kernel_asus_X00PD-4.9](https://github.com/xyzsteven/kernel_asus_X00PD-4.9) | Linux 4.9 kernel |
| [tools_asus_X00PD](https://github.com/xyzsteven/tools_asus_X00PD) | Build and test scripts |

## Manifest

The [Nusantara Project manifest](https://github.com/NusantaraProject-ROM/android_manifest), branch `10`, with two extra files:

| File | Purpose |
|---|---|
| `nad-10-pinned.xml` | All 727 source repositories at the exact commits of the tested build from 28 December 2026 |
| `x00pd.xml` | Local manifest that adds the device tree, the vendor files and the 4.9 kernel |

## Getting the source

The source and the build need about 150 GB.

```sh
repo init -u https://github.com/xyzsteven/manifest_asus_X00PD -b nad-10 -m nad-10-pinned.xml --depth=1
mkdir -p .repo/local_manifests
cp .repo/manifests/x00pd.xml .repo/local_manifests/
repo sync -c --no-tags -j8
```

Leave out `-m nad-10-pinned.xml` to use the newest Nusantara 10 source instead.

The compiler for the kernel (Clang r416183b) is not part of the manifest. The
[device tree README](https://github.com/xyzsteven/device_asus_X00PD) explains where it goes, how to apply the patches
and how to build.

## Credits

- [Nusantara Project](https://github.com/NusantaraProject-ROM) for the ROM and its manifest
- [CorvusRom-Devices](https://github.com/CorvusRom-Devices) and the earlier X00P maintainers for the device tree and vendor files
- [danascape](https://github.com/danascape) for the StormBreaker X00P 4.9 kernel tree
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) for the root support
- LineageOS and the Android Open Source Project
- [Claude](https://claude.com/claude-code) by Anthropic for help with debugging, development and documentation
