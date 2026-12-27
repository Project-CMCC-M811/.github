<!-- source-language: zh-CN -->
[简体中文](https://github.com/Project-CMCC-M811/.github/blob/main/profile/README.md) · [HanChen’s legacy Android projects](https://github.com/Project-HanChen-Legacy-Android)

# Project-CMCC-M811

CMCC M811 · LT7423 V1 · Qualcomm MSM8926

Project initiated by [正在打電動的寒辰 (ZZDDDD_HanChen)](https://github.com/ZZDDDDHanChen)

> **Source only. Do not flash.** Severe heat during normal use has halted device testing. No installation package is available.

### Operating Systems

| Distribution | Version | Android | Status | Resources |
|---|---|---|---|---|
| [LineageOS](https://github.com/Project-CMCC-M811/LineageOS/blob/main/README.en.md) | 14.1 | 7.1.2 | Experimental | [Test results](https://github.com/Project-CMCC-M811/LineageOS/blob/main/versions/14.1/README.en.md) · [Source pins](https://github.com/Project-CMCC-M811/LineageOS/blob/main/versions/14.1/sources.json) |

### Recovery

| Project | Version | Status | Resources |
|---|---|---|---|
| TWRP | 2.8.1.0 | Installed on the test unit. Full restore unverified. | Unpublished |

### Kernel

| Kernel | Architecture | Status | Resources |
|---|---|---|---|
| Linux 3.4 | ARMv7-A | Experimental | [Source](https://github.com/Project-CMCC-M811/android_kernel_cmcc_m811) · [Config](https://github.com/Project-CMCC-M811/android_kernel_cmcc_m811/blob/m811-3.4/arch/arm/configs/m811_experimental_defconfig) |

### Source Code

| Repository | Description |
|---|---|
| [android_device_cmcc_m811](https://github.com/Project-CMCC-M811/android_device_cmcc_m811) | Device configuration, partitions and startup rules |
| [android_kernel_cmcc_m811](https://github.com/Project-CMCC-M811/android_kernel_cmcc_m811) | Linux kernel and hardware drivers |
| [android_vendor_cmcc_m811](https://github.com/Project-CMCC-M811/android_vendor_cmcc_m811) | Stock file extractor and graphics configuration |
| [android_local_manifests](https://github.com/Project-CMCC-M811/android_local_manifests) | Pinned source revisions and host tool manifest |

### Documentation

- [Development status and known issues](https://github.com/Project-CMCC-M811/LineageOS/blob/main/versions/14.1/README.en.md)
- [Build notes and filesystem failure analysis](https://github.com/Project-CMCC-M811/LineageOS/blob/main/versions/14.1/BUILD.en.md)
- [Host tool setup](https://github.com/Project-CMCC-M811/android_local_manifests/blob/main/README.en.md) · [Stock file extraction](https://github.com/Project-CMCC-M811/android_vendor_cmcc_m811/blob/cm-14.1/README.en.md)

### Project

- **Issues** · [System](https://github.com/Project-CMCC-M811/LineageOS/issues) · [Device](https://github.com/Project-CMCC-M811/android_device_cmcc_m811/issues) · [Kernel](https://github.com/Project-CMCC-M811/android_kernel_cmcc_m811/issues) · [Extractor](https://github.com/Project-CMCC-M811/android_vendor_cmcc_m811/issues) · [Manifests](https://github.com/Project-CMCC-M811/android_local_manifests/issues)
- **Contributors** · HanChen ported TWRP, tested the device and helped set the direction. OpenAI Codex and DeepSeek Flash contributed to the system and kernel ports and troubleshooting.
- **Licenses** · [Kernel](https://github.com/Project-CMCC-M811/android_kernel_cmcc_m811/blob/m811-3.4/COPYING) · [Device configuration](https://github.com/Project-CMCC-M811/android_device_cmcc_m811/blob/cm-14.1/LICENSE) · [Extractor](https://github.com/Project-CMCC-M811/android_vendor_cmcc_m811/blob/cm-14.1/LICENSE) · [Manifest helper](https://github.com/Project-CMCC-M811/android_local_manifests/blob/main/LICENSE)

Unofficial research project. Only a build predating the split was tested on one unit. The current source set awaits a full build and device testing. Flashing could erase data, prevent boot or damage hardware. Do not rely on this system for daily communication, emergency calls or important data.

Remove personal details and device identifiers before reporting issues. Omit raw logs and firmware. Replies, timelines for fixes and ongoing maintenance are not guaranteed.
