# Nusantara 10 manifest for the ASUS ZenFone Max M1 (X00P / X00PD)

The [Nusantara Project manifest](https://github.com/NusantaraProject-ROM/android_manifest), branch `10`, with two extra files:

| File | Purpose |
|---|---|
| `nad-10-pinned.xml` | All 727 source repositories at the exact commits of the tested build from 28 December 2026 |
| `x00pd.xml` | Local manifest that adds the device tree, the vendor files and the 4.9 kernel |

## Getting the source

The X00PD repositories are private, so log in to GitHub first, for example with `gh auth login` and `gh auth setup-git`.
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
- LineageOS and the Android Open Source Project
