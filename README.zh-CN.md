**简体中文** | [English](README.md)

> **AI 处理说明：** 本仓库及文档由 **DeepSeek V4.1 Flash 1214** 整理与处理。

# proprietary_vendor_xiaomi_muyu

小米平板 7 Pro（muyu）的 LineageOS 风格 vendor 仓库。**这里不包含任何专有 blobs 或固件。**

**底包：** 官方 **HyperOS 4.0.4.0.XOYCNXM 国内（国行/CN）fastboot 包**。参考构建直接使用该包的 vendor/ODM 预编译镜像；设备树需要提取到 `vendor/xiaomi/muyu` 的官方 blobs。因版权原因不分发小米/高通专有二进制，本仓库只保留提取元数据和辅助脚本：

- `proprietary-files.txt` — `extract-files.py` 使用的 blob 清单
- `proprietary-firmware.txt` — 固件清单
- `extract-files.py`、`setup-makefiles.py` — 上游提取辅助脚本
- `CHANGES.md`、`CREDITS.md` — 项目修改/来源

## 使用方式

1. 获取自己的官方 **HyperOS 4.0.4.0.XOYCNXM** fastboot 包。
2. 用上游脚本从自己的 dump 提取 vendor blobs 到 `vendor/xiaomi/muyu`（按源码树路径调整）。
3. 准备官方镜像放入 `device/xiaomi/muyu/prebuilt/`：
   `boot.img`、`vendor_boot.img`、`init_boot.img`、`dtbo.img`、`vendor.img`、`odm.img`、`system_dlkm.img`、`vendor_dlkm.img`。
4. 用构建仓库脚本替换 firmware 并更新 SHA1：

   ```bash
   python3 scripts/update-official-firmware-sha1.py \
     --lineage-root /path/to/lineage \
     --official-images /path/to/hyperos/hyperos/hyperos/images
   ```

5. 从官方 `system_ext` 提取 Hypsys 并安装：

   ```bash
   python3 scripts/install-hypsys-from-official.py --system-ext-dir /path/to/extracted/system_ext
   ```

构建文档、补丁和 Release 在 [muyu-lineageos-24](https://github.com/codecoldcoke/muyu-lineageos-24)。完整修改见 [CHANGES.md](CHANGES.md)，致谢见 [CREDITS.md](CREDITS.md)。
