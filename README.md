# ARCH-ICOM Android 版（基础版修改版）

本仓库是基于 [bg2ga/ARCH-ICOM](https://github.com/bg2ga/ARCH-ICOM) **main 分支（基础版 v1.2.22 / versionCode 34）**
修改的 Android 应用，在原基础版上新增 **SDR 风格频谱/瀑布** 与 **语音记录（微信式聊天界面）** 功能。
修改声明见 [NOTICE.md](NOTICE.md)，第三方组件许可见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)，
本仓库整体按 **GNU GPL v3.0（`GPL-3.0-only`）** 分发，完整条款见 [LICENSE](LICENSE)。

相关仓库：macOS 桌面移植版 [BG5WDZ/ARCH-ICOM-macOS](https://github.com/BG5WDZ/ARCH-ICOM-macOS)。

> 本项目与 Icom Inc. 及其他设备厂商无隶属、赞助、认证或授权关系。

## 功能

### 原基础版功能

- 手机直接连接 IC-705、IC-7300MK2 或 IC-9700 的内置网络接口，不使用第三方中转服务器。
- IC-705 / IC-7300MK2 / IC-9700 标准 CI-V 控制、音频、频谱、S 表、PTT、频率、模式和常用控制。
- IC-9700 双接收机型同时轮询并显示 VFO A/B 两路频率和模式，并提供双频接收开关。
- 主界面标题显示当前电台型号；后台常驻使用低功耗锁保持连接，息屏或切换 App 后可直接恢复控制页。
- IC-7300 原版没有内置 LAN/WiFi，不提供手机网络直连；无内置 LAN 的 USB 机型可通过 RS-BA1 Server 网关接入。
- 多电台档案、登录信息持久化、自动登录、频道存储、通信日志、后台驻留、悬浮 PTT 和在线更新。
- 不包含手机端 SDR/DSP 数字语音或数据模式解码器。

### 本修改版新增

- **SDR 风格频谱/瀑布**（`ui/SpectrumStyle.kt`、`ui/WaterfallImage.kt`，重写 `ui/IcomScopeView.kt`）：
  平滑轨迹 + 渐变填充 + 辉光、峰值保持、相对 dB 网格、对齐 MHz 频率刻度、4 套调色板（经典/Turbo/绿色/紫色）、
  平滑档位（关/低/中/高）与刷新率设置（30/20/15/10/5 FPS），与 macOS 版同款。
- **语音记录**（`core/AudioChatCore.kt`、`core/AudioChat.kt`、`ui/AudioChatScreen.kt`）：
  - 自动录制电台接收音频，按语音/静音分段（自适应底噪 VAD），保存为 16 kHz 单声道 WAV；
  - 索引 `index.tsv` 记录频率、模式、开始时间、时长、已听状态；默认保留最近 300 条 / 300 MB；
  - 微信式聊天界面：日期分隔（今天/昨天/日期）、语音气泡（时长、静态波形、未听红点）、点击播放/停止并显示进度、
    长按删除确认；顶部可关闭自动录制（设置项 `audioChatEnabled`，默认开启）；
  - 控制台顶部新增「语音」入口，存在未听录音时显示红点；
  - 录音文件保存在应用数据目录 `filesDir/audio_chat/`，不离开本机。

## 构建

工程配置：`compileSdk 37`、AGP 9.4.1、Gradle 9.8.0 Wrapper、Kotlin 2.4.20；需要 JDK 17、
Android SDK Platform 37 与 Build-Tools 36/37。详见 [BUILD-INSTRUCTIONS.md](BUILD-INSTRUCTIONS.md)
与 [SOURCE-CODE.md](SOURCE-CODE.md)。

```bash
printf 'sdk.dir=/path/to/android-sdk\n' > local.properties   # 本机 SDK 路径，不提交
./gradlew :app:testDebugUnitTest          # 90 个单元测试
./gradlew :app:assembleDebug              # app/build/outputs/apk/debug/app-debug.apk
./gradlew :app:assembleRelease            # 需要正式签名环境
```

- **单元测试**：90 个（含新增 `AudioChatTest`、`SpectrumStyleTest`）全部通过；Debug APK 可正常构建。
- **实机说明**：Android 端改动完成了编译与单元测试，但尚未在真实 Android 手机 + 真实 Icom 电台上验证
  实时录音与播放，安装后请在设备上验收。
- **签名**：沿用上游签名方式（通过环境变量 `IC705_KEYSTORE`、`IC705_KEYSTORE_PASSWORD`、`IC705_KEY_ALIAS`、
  `IC705_KEY_PASSWORD` 提供）；**请勿**把密钥、签名文件、APK/AAB 或 `local.properties` 提交到仓库
  （见 [SECURITY.md](SECURITY.md)）。仓库中的 Release 附件为 debug 签名构建，正式分发请使用你自己的签名密钥重新构建。

## 目录结构

- `app/`：Android 应用模块（`app/src/main/java/uk/hamdigital/` 为应用源码，`ui/` 为界面，`core/` 为核心逻辑，
  `audio/` 为音频输入输出，`rig/` 为 Icom 控制逻辑，`icom/` 为 LAN/UDP 协议实现；测试位于 `app/src/test/`）。
- `docs/`：上游开发过程文档。
- `gradle/`、`gradlew`、`build.gradle.kts`、`settings.gradle.kts`、`gradle.properties`：Gradle 构建配置。
- `BUILD-INSTRUCTIONS.md`、`SOURCE-CODE.md`：构建与源码说明。

## 数据与隐私

- 电台档案、账号、密码、频道、通联日志与语音记录均保存在本机应用数据目录；除原版已有的 `cty.dat` 下载与
  更新检查外，不会主动上传个人数据。
- 请勿在公开 issue 中粘贴密码、密钥、公网地址或个人信息。

## 许可证与来源

- 本仓库整体按 **GNU GPL v3.0** 发布（SPDX：`GPL-3.0-only`），完整条款见 [LICENSE](LICENSE)。
- 上游项目：[ARCH-ICOM](https://github.com/bg2ga/ARCH-ICOM)（作者 BG2GA），基于其 `main` 分支提交
  `cc91021484`（v1.2.22 / versionCode 34，2026-12-12）修改；修改内容见 [NOTICE.md](NOTICE.md)。
- 第三方组件与许可证（含 hamdigital-android、FT8CN Icom Wi-Fi 协议、kappanhang/rsba1-core、Kotlin、Compose 等）
  见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 及源码目录内保留的许可证文件。
- 如再分发本作品的二进制（APK 等），请按 GPL-3.0 同时提供对应源代码及修改声明，并保留所有许可证与声明文件。

## 免责声明

本软件为业余无线电远程控制工具，按“现状”提供，不附带任何明示或默示担保。使用者须自行遵守所在国家/地区的
无线电法规、频率与功率限制及执照要求；远程发射必须在电台端启用 TX Time-out Timer、确认天线或假负载与 SWR，
并保持有人值守。作者、贡献者、分发者及原上游作者不对因使用本软件产生的任何直接、间接或后果性损失承担责任。
