# Android device tree for ZYB ZPD1202 (tb8788p1_64_wifi_k419)

```
#
# Copyright (C) 2025 The Android Open Source Project
# Copyright (C) 2025 SebaUbuntu's TWRP device tree generator
#
# SPDX-License-Identifier: Apache-2.0
#
```

Rebuilt device tree for the ZYB ZPD1202 tablet
(MTK MT6771 / MT8788, Android 12, product `tb8788p1_64_wifi_k419`).

## Changes vs original WUNELEZI1/android_device_zyb_p20

- `BOARD_SUPER_PARTITION_SIZE` fixed from 9126805504 (8.5 GiB) to
  **10737418240 (0x280000000 = 10 GiB)**, matching the real stock `super`
  partition backup.
- `BOARD_ZYB_DYNAMIC_PARTITIONS_SIZE` set to the same 10 GiB.
- `TARGET_SCREEN_DENSITY` fixed from 340 to **280**
  (`ro.sf.lcd_density=280` from stock `prop.default`).
- Added `system_ext` to the dynamic partition list
  (present in stock LP metadata group `main_a`).
- Prebuilt `kernel`, `dtb.img`, `dtbo.img` are now extracted from the
  **stock partition backup** (boot_a.img kernel, dtbo_a.img dtb/dtbo)
  instead of the original repo's prebuilt binaries.
- `BOARD_KERNEL_IMAGE_NAME` is `Image.gz` (the stock kernel is a plain
  gzip Image without appended dtb; DTB is supplied via `--dtb`).
- Recovery fstab rebuilt from stock `first_stage_ramdisk/fstab.mt6771`.

## Partition facts (from backup)

| Partition | Size (bytes) | Notes |
|---|---|---|
| boot_a/b   | 33554432     | boot header v2, page 2048 |
| vendor_boot_a/b | 67108864 | empty in backup (all-zero) |
| super      | 10737418240  | A/B dynamic, group `main_a` |
| dtbo_a/b   | 8388608      | dt_table_header v0 |
| vbmeta_a/b | 8388608      | AVB |
| metadata   | 33554432     | unused in stock; stock uses md_udc |
| md_udc     | 23699456     | real /metadata (ext4) |

## Building

```
source build/envsetup.sh
lunch omni_ZPD1202-eng
mka recoveryimage
```
