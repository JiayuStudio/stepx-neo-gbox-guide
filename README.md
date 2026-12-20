# STEPX Neo 免 ROOT 使用 Google Play：GBox 手机操作教程

> [!IMPORTANT]
> **许可更新｜MIT + No Claude（MITNC-1.0）**
>
> JIAYU STUDIO 对本项目自有且有权重新授权的内容采用 [MITNC-1.0](https://github.com/the-shop/mitnc/blob/main/LICENSE) 作为重新发行的许可，范围包括经核实后重新发布的历史版本，不只限于今后开发的版本。请以每份发行包随附的许可文件为准。已依法取得的旧版副本仍适用取得时的许可，第三方组件继续适用各自的许可。
>
> **Licensing update:** MITNC-1.0 applies to newly issued copies of eligible JIAYU STUDIO material, including historical versions when reissued with the new license. This notice does not revoke existing grants or change third-party licenses.

适用于希望在 STEPX Neo 上登录 Google 账号、通过 Play 商店安装应用的用户。使用 **GBox 容器**，操作步骤在手机上完成，不要求电脑、USB 调试、ROOT、Bootloader 解锁或刷机。

Google 账号与应用运行在 **GBox 容器内**；宿主系统的原生 GMS 状态不变。

归属：[StepX Neo 研究所](https://github.com/JiayuStudio/stepx-neo-lab)。

教程版本：**v1.0.2 · 2026-10-18**。实测设备：STEPX Neo（系统型号 StepX PZ261A），Android 16 / StepAOS 1.0.0.2，GBox 1.8.4.02。

> **验证范围：** 一台实机已完成 Google 登录和应用安装，删除先前失败的宿主 Google 组件后仍可打开容器内 Play。初次安装由电脑 ADB 辅助，之后使用手机自身网络；下面的纯手机安装入口依据 Android 安装流程与同版本向导整理，**尚未在恢复出厂的 Neo 上独立走完整轮**。其他系统版本请按实际结果反馈。

## 从这里开始

- [详细手机安装教程](docs/手机安装教程.md)：下载、安装权限、初始化、登录、安装应用、验收。
- [常见问题](docs/常见问题.md)：连接 Google 卡住、黑白屏、下载等待、通知、卸载失败组件。
- [实测记录与边界](docs/实测记录.md)：哪些通过、哪些没有测过，以及历史试验对复现的影响。
- [下载与安装包核验](downloads/README.md)：官网入口、版本、大小、SHA-256、签名指纹。
- [手机离线阅读版](https://github.com/JiayuStudio/stepx-neo-gbox-guide/releases/download/v1.0.2/STEPX-Neo-GBox-Guide-v1.0.2.html)：下载后用支持本地 HTML 的浏览器打开；阅读不用联网，下载和登录仍需联网。

## 最短操作路线

1. 先让**手机本身**能够访问 Google；在手机浏览器打开 [Google 登录页](https://accounts.google.com/)，确认能加载。
2. 手机浏览器进入 [GBox 官网](https://www.gboxlab.com/)，下载稳定版。本次通过的是 **1.8.4.02**。
3. 打开下载的 APK，按手机提示仅为当前浏览器或文件管理器允许“安装未知应用”，安装 GBox。
4. 打开 GBox，阅读协议，完成媒体/文件权限和后台运行设置。本次没有安装可选 HMS Core。
5. 在 **GBox 首页**打开 Google Play 商店，输入自己的 Google 账号并完成验证。
6. 在该商店搜索一个应用并安装，从 GBox“已安装应用”打开；退出重开后再检查一次。

初次配置只需要 **一个 GBox APK**。无需按顺序在手机系统里安装 Google 服务框架、Google Play 服务、Play 商店三个独立 APK，也不用安装本项目早期的改包实验。

## 下载

GBox 使用 [官网安装包](https://www.gboxlab.com/)，Release 提供离线教程、版本信息与校验值。[第三方说明](THIRD_PARTY_NOTICES.md)

## 反馈

反馈时填写设备型号、系统版本、GBox 版本、操作步骤与错误文字。见 [反馈模板](docs/反馈模板.md)。
