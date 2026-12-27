<!-- source-language: zh-CN -->
[English](https://github.com/Project-CMCC-M811/.github/blob/main/profile/README.en.md) · [寒辰旧安项目](https://github.com/Project-HanChen-Legacy-Android)

# Project-CMCC-M811

**UNOFFICIAL · Experimental · 仅源码，无可安装版本。请勿刷写。**

一台中国移动 M811（LT7423 v1）完成首次设置并进入桌面。正常操作时，摄像头附近明显烫手。原因未明，实机测试已暂停。其他硬件批次未经验证。

刷写可能导致数据丢失、无法启动或硬件损坏，恢复无法保证。通话和移动数据未经验证。请勿用于日常使用、紧急通信或保存重要数据。

## 版本与实测范围

| 组件 | 版本 | 已知情况 |
|---|---|---|
| 系统 | LineageOS 14.1 · Android 7.1.2 | 触摸可用，熄屏背光可关闭。亮度固定，部分界面畸变，电源键偶发失效。 |
| Recovery | TWRP 2.8.1.0 | 样机保留此版本，未验证完整还原。本项目未发布恢复镜像。 |
| 内核 | Linux 3.4 | 随实验系统启动。温控与充电安全待验证，无独立发布包。 |
| 工具 | 随源码提供的脚本 | 用于准备本地构建输入，无独立版本或刷机工具。 |

## 源码与反馈

[LineageOS 14.1 状态与已知问题](https://github.com/Project-CMCC-M811/LineageOS/blob/main/versions/14.1/README.md) · [构建说明](https://github.com/Project-CMCC-M811/LineageOS/blob/main/versions/14.1/BUILD.md) · [报告问题](https://github.com/Project-CMCC-M811/LineageOS/issues)

[产品页](https://github.com/Project-CMCC-M811/LineageOS) · [固定版本清单](https://github.com/Project-CMCC-M811/android_local_manifests) · [机型配置](https://github.com/Project-CMCC-M811/android_device_cmcc_m811) · [内核源码](https://github.com/Project-CMCC-M811/android_kernel_cmcc_m811) · [原厂组件提取工具](https://github.com/Project-CMCC-M811/android_vendor_cmcc_m811)

进入桌面的是仓库拆分前的系统。当前公开的源码组合尚未完成整套编译或实机验证。仓库不含原厂组件或可刷写的镜像。

反馈时请注明硬件版本、源码提交和现象，勿附原始日志、设备标识、个人信息或固件。项目与厂商及 LineageOS 官方无隶属关系，不承诺修复期限。

## 参与者

[正在打電動的寒辰（ZZDDDD_HanChen）](https://github.com/ZZDDDDHanChen)发起项目，负责路线决策、TWRP 适配与实机验证。OpenAI Codex 和 DeepSeek Flash 参与内核、设备适配和故障排查。感谢 AOSP、LineageOS、Linux、Qualcomm CAF 和 LG MSM8226 内核贡献者。
