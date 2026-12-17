# NOTICE — 修改声明（GPL-3.0）

本仓库 `ARCH-ICOM-Android` 是 **ARCH-ICOM** 的修改版本（基础版修改版）。原项目信息：

- 名称：ARCH-ICOM（ARCH-705 基础版）
- 上游地址：https://github.com/bg2ga/ARCH-ICOM
- 原作者：BG2GA
- 上游版本：`main` 分支提交 `cc91021484`（v1.2.22 / versionCode 34，2026-12-12）
- 许可证：GNU General Public License v3.0（`GPL-3.0-only`）

修改时间：**2026 年 12 月**。修改内容：

1. **SDR 风格频谱/瀑布**：新增 `app/src/main/java/uk/hamdigital/ui/SpectrumStyle.kt`、
   `ui/WaterfallImage.kt`，重写 `ui/IcomScopeView.kt`（平滑曲线 + 渐变填充 + 峰值保持 + 相对 dB/频率网格 +
   4 套调色板），并在 `core/SettingsStore.kt`、`ui/SettingsScreen.kt`、`ui/ControlScreen.kt` 中加入配色、
   峰值保持、平滑与刷新率设置。
2. **语音记录功能**：新增 `core/AudioChatCore.kt`（16 kHz 重采样、VAD 分段、WAV 写入、TSV 索引、保留策略）、
   `core/AudioChat.kt`（自动录制电台接收音频，保存到应用数据目录 `audio_chat/clips`）、
   `ui/AudioChatScreen.kt`（日期分隔 + 微信式语音气泡，点击播放/停止，长按删除确认），并接入
   `audio/AudioIn.kt`、`HamDigitalApp.kt`、`MainActivity.kt`、`MainViewModel.kt`、`ui/AppScreens.kt`、
   `ui/ControlScreen.kt`（「语音」入口与未听红点）、`core/SettingsStore.kt`（自动录制开关）。
3. 新增单元测试 `core/AudioChatTest.kt`、`ui/SpectrumStyleTest.kt`，并更新构建/源码说明文档。

本仓库最初作为跨平台仓库 `ARCH-ICOM-ports` 的 Android 部分创建（2026-12-16），后于 2026-12-17 拆分为独立仓库
`ARCH-ICOM-Android`；macOS 部分见 https://github.com/BG5WDZ/ARCH-ICOM-macOS 。

除上述修改外，上游代码的版权归原作者及其他权利人所有。所有修改后的文件及本衍生作品继续按
**GNU GPL v3.0（`GPL-3.0-only`）** 分发，完整许可证见 [LICENSE](LICENSE)。
如再分发本作品的二进制形式（APK 等），请按 GPL-3.0 第 6 条同时提供对应源代码（本仓库相应版本）
及本修改声明，并不得移除任何许可证、版权与第三方声明文件（包括上游保留的 `icom/LICENSE-FT8CN`、
`ANDROID_CHANGES.txt` 等）。

本仓库与 Icom Inc. 及其他设备厂商没有隶属、赞助、认证或授权关系。
