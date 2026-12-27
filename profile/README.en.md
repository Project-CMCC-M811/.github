<!-- source-language: zh-CN -->
[简体中文](https://github.com/Project-CMCC-M811/.github/blob/main/profile/README.md) · [HanChen’s legacy Android projects](https://github.com/Project-HanChen-Legacy-Android)

# Project-CMCC-M811

**UNOFFICIAL · Experimental · Source only. No installable release. Do not flash.**

One CMCC M811 (LT7423 v1) completed setup and reached the home screen. The area near the camera became very hot during normal use. Device testing is on hold until we understand the cause of the excessive heat. Other hardware revisions are untested.

Flashing can erase data, prevent boot or damage hardware. Recovery is uncertain. Calls and mobile data are unverified. Do not rely on this build for daily use, emergency calls or important data.

## Versions and test coverage

| Component | Version | Status |
|---|---|---|
| System | LineageOS 14.1 · Android 7.1.2 | Touch works and the backlight turns off when the screen sleeps. Brightness is fixed. Some UI elements appear distorted and the power button occasionally fails. |
| Recovery | TWRP 2.8.1.0 | Retained on the test device. A full restore remains unverified. This project has not released a recovery image. |
| Kernel | Linux 3.4 | Boots with the experimental system. Thermal controls and charging safety remain unverified. No standalone release. |
| Tools | Scripts included with the source | Prepare local build inputs. No standalone release or flashing tool. |

## Source and feedback

[LineageOS 14.1 status and known issues](https://github.com/Project-CMCC-M811/LineageOS/blob/main/versions/14.1/README.en.md) · [Build notes](https://github.com/Project-CMCC-M811/LineageOS/blob/main/versions/14.1/BUILD.en.md) · [Report an issue](https://github.com/Project-CMCC-M811/LineageOS/issues)

[Product](https://github.com/Project-CMCC-M811/LineageOS) · [Source manifests](https://github.com/Project-CMCC-M811/android_local_manifests) · [Device tree](https://github.com/Project-CMCC-M811/android_device_cmcc_m811) · [Kernel](https://github.com/Project-CMCC-M811/android_kernel_cmcc_m811) · [Vendor extraction tools](https://github.com/Project-CMCC-M811/android_vendor_cmcc_m811)

The phone reached the home screen before the repository split. The current source set has not been built or tested on the device as a whole. No stock files or installable images are included.

For reports, include the hardware revision, source commit and symptoms. Omit raw logs, device identifiers, personal details and firmware. This project is independent of the manufacturers and the LineageOS team. There is no guaranteed timeline for fixes.

## Contributors

[正在打電動的寒辰 (ZZDDDD_HanChen)](https://github.com/ZZDDDDHanChen) started the project, directed development, ported TWRP and tested the device. OpenAI Codex and DeepSeek Flash contributed to kernel and device integration and troubleshooting. Thanks to the contributors to AOSP, LineageOS, Linux, Qualcomm CAF and the LG MSM8226 kernel.
