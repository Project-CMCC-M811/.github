<!-- source-language: zh-CN -->
[English](https://github.com/Project-CMCC-M811/.github/blob/main/profile/README.en.md) · [寒辰旧安项目](https://github.com/Project-HanChen-Legacy-Android)

# Project-CMCC-M811

CMCC M811 · LT7423 V1 · Qualcomm MSM8926

项目发起人　[正在打電動的寒辰（ZZDDDD_HanChen）](https://github.com/ZZDDDDHanChen)

> **仅源码，请勿刷写。** 样机在正常使用时严重发热，实机测试已暂停。暂无安装包。

### 操作系统

| 系统 | 版本 | Android | 状态 | 资源 |
|---|---|---|---|---|
| [LineageOS](https://github.com/Project-CMCC-M811/LineageOS) | 14.1 | 7.1.2 | 实验阶段 | [实测记录](https://github.com/Project-CMCC-M811/LineageOS/blob/main/versions/14.1/README.md) · [源码清单](https://github.com/Project-CMCC-M811/LineageOS/blob/main/versions/14.1/sources.json) |

### Recovery

| 项目 | 版本 | 状态 | 资源 |
|---|---|---|---|
| TWRP | 2.8.1.0 | 样机已安装，完整恢复未验证 | 暂未发布 |

### 内核

| 内核 | 架构 | 状态 | 资源 |
|---|---|---|---|
| Linux 3.4 | ARMv7-A | 实验阶段 | [源码](https://github.com/Project-CMCC-M811/android_kernel_cmcc_m811) · [配置](https://github.com/Project-CMCC-M811/android_kernel_cmcc_m811/blob/m811-3.4/arch/arm/configs/m811_experimental_defconfig) |

### 源码

| 仓库 | 用途 |
|---|---|
| [android_device_cmcc_m811](https://github.com/Project-CMCC-M811/android_device_cmcc_m811) | 机型配置、分区与启动规则 |
| [android_kernel_cmcc_m811](https://github.com/Project-CMCC-M811/android_kernel_cmcc_m811) | Linux 内核与硬件驱动 |
| [android_vendor_cmcc_m811](https://github.com/Project-CMCC-M811/android_vendor_cmcc_m811) | 原厂组件提取工具与图形配置 |
| [android_local_manifests](https://github.com/Project-CMCC-M811/android_local_manifests) | 固定源码版本与主机工具清单 |

### 文档

- [开发状态与已知问题](https://github.com/Project-CMCC-M811/LineageOS/blob/main/versions/14.1/README.md)
- [构建说明与文件系统故障记录](https://github.com/Project-CMCC-M811/LineageOS/blob/main/versions/14.1/BUILD.md)
- [准备主机工具](https://github.com/Project-CMCC-M811/android_local_manifests/blob/main/README.md) · [提取原厂组件](https://github.com/Project-CMCC-M811/android_vendor_cmcc_m811/blob/cm-14.1/README.md)

### 项目

- **反馈**　[系统](https://github.com/Project-CMCC-M811/LineageOS/issues) · [机型](https://github.com/Project-CMCC-M811/android_device_cmcc_m811/issues) · [内核](https://github.com/Project-CMCC-M811/android_kernel_cmcc_m811/issues) · [提取工具](https://github.com/Project-CMCC-M811/android_vendor_cmcc_m811/issues) · [清单](https://github.com/Project-CMCC-M811/android_local_manifests/issues)
- **参与者**　寒辰负责 TWRP 适配、实测与部分决策。OpenAI Codex 和 DeepSeek Flash 参与系统与内核适配、故障排查。
- **许可**　[内核](https://github.com/Project-CMCC-M811/android_kernel_cmcc_m811/blob/m811-3.4/COPYING) · [机型配置](https://github.com/Project-CMCC-M811/android_device_cmcc_m811/blob/cm-14.1/LICENSE) · [提取工具](https://github.com/Project-CMCC-M811/android_vendor_cmcc_m811/blob/cm-14.1/LICENSE) · [清单工具](https://github.com/Project-CMCC-M811/android_local_manifests/blob/main/LICENSE)

非官方研究项目，仅在一台样机上测试过拆仓前的版本。当前源码组合尚未完整编译或实测。刷写可能造成数据丢失、无法启动或硬件损坏。请勿用于日常通信、紧急呼叫或保存重要数据。

反馈前请移除个人信息和设备标识，勿上传原始日志或固件。项目不承诺回复、修复时限或持续维护。
