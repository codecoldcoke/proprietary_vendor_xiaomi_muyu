**English** | [简体中文](README.zh-CN.md)

> **AI processing note:** This repository and its documentation were prepared and are maintained with **DeepSeek V4.1 Flash 1214** on behalf of the device owner.

# proprietary_vendor_xiaomi_muyu

LineageOS-style vendor repository for the Xiaomi Pad 7 Pro (`muyu`). **No proprietary blobs or firmware are committed here.**

The official **HyperOS 4.0.4.0.XOYCNXM China (CN / domestic) fastboot package** is the reference base; its vendor/ODM prebuilts are used as-is; the device tree only needs the extracted vendor blob layout under `vendor/xiaomi/muyu`. Redistributing Xiaomi/Qualcomm proprietary binaries is not appropriate, so this repo contains the extraction metadata and helper scripts only:

- `proprietary-files.txt` — blob list used by `extract-files.py`
- `proprietary-firmware.txt` — firmware list
- `extract-files.py`, `setup-makefiles.py` — upstream extraction helpers (kept for convenience)
- `CHANGES.md`, `CREDITS.md` — project changes and attribution

## What to do

1. Obtain your own official **HyperOS 4.0.4.0.XOYCNXM** fastboot package for `muyu`.
2. Extract the official vendor blobs into `vendor/xiaomi/muyu` (using the upstream extraction scripts and your own dump; adjust paths to match your source tree).
3. Provide the official prebuilt images to `device/xiaomi/muyu/prebuilt/`:
   `boot.img`, `vendor_boot.img`, `init_boot.img`, `dtbo.img`, `vendor.img`, `odm.img`, `system_dlkm.img`, `vendor_dlkm.img`.
4. Replace firmware and update SHA1s with the build repo script:

   ```bash
   python3 scripts/update-official-firmware-sha1.py \
     --lineage-root /path/to/lineage \
     --official-images /path/to/hyperos/hyperos/hyperos/images
   ```

5. Extract the Hypsys files from the official `system_ext` with the build repo script:

   ```bash
   python3 scripts/install-hypsys-from-official.py --system-ext-dir /path/to/extracted/system_ext
   ```

See the build repo (`muyu-lineageos-24`) for build notes, framework patches, scripts and release assets, and `CHANGES.md` for the complete list of modifications.

## Credits

Device tree base and extraction lists come from the PixelOS-muyu device tree; official binaries belong to Xiaomi/Qualcomm. See [CREDITS.md](CREDITS.md).
