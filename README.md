# JyniX Linker Releases

JyniX（原 Codex Pocket）的 macOS 与 Windows 桌面 Linker 正式安装包仓库。

最新正式版 [0.10.69](https://github.com/lorinDev/CodexPocketBridgeReleases/releases/tag/v0.10.69) 支持多 AI 协作。配合 JyniX Android 0.11.19 或 iOS 0.10.84，可在手机任务的「… → AI 协作」中分配开发、审查、修复和复核职责，保存多套方案，并设置全局或项目默认方案。

如需使用 Google Antigravity，请在运行 Linker 的电脑账户下安装并登录 Antigravity CLI。开始自动协作前请核对写入成员和项目目录。

「排队发送」需将电脑端更新至 JyniX Linker 0.10.60 或更新版本，手机端配合 JyniX Android 0.11.12 或 iOS 0.10.76 使用。排队消息在当前回复结束后发起新一轮，旧版电脑端仍可使用「立即追加」。

| 平台 | 下载与状态 |
| --- | --- |
| Windows 11 x64 | [0.10.69 正式安装包](https://github.com/lorinDev/CodexPocketBridgeReleases/releases/download/v0.10.69/PocketBridge-0.10.69-Windows-x64.zip)，完整解压后使用原 Windows 账号运行 `Install-PocketBridge.cmd`。安装包仅为当前用户安装，内含运行时，无需管理员权限 |
| macOS Apple Silicon，macOS 14+ | [0.10.69 arm64 安装包](https://github.com/lorinDev/CodexPocketBridgeReleases/releases/download/v0.10.69/PocketBridge-0.10.69-arm64.pkg)，支持在原位置覆盖安装，无需手动改名 |
| macOS Intel，macOS 13+ | [历史 0.10.43 Intel 安装包](https://github.com/lorinDev/CodexPocketBridgeReleases/releases/download/v0.10.43/PocketBridge-0.10.43-x86_64.pkg)，此后已停止维护和发布 |

安装前先在电脑安装并登录 Codex，在手机和电脑开启 Tailscale，并允许两端互访。电脑需要保持唤醒和联网。首次使用时打开 Linker，点击“添加手机”，用 JyniX 扫码并在电脑核对确认码、允许连接。覆盖升级前等待运行中的任务结束，已有配对记录保留，无需先卸载。

已在 Apple Silicon Mac 从 0.10.68 覆盖升级至 0.10.69，原有电脑身份和手机配对保留。Windows x64 已通过交叉构建和包完整性检查，尚未在 Windows 真机验证安装或升级。详细验证范围见[版本说明](https://github.com/lorinDev/CodexPocketBridgeReleases/releases/tag/v0.10.69)。

Mac 应用使用 ad hoc 签名，安装包尚未完成 Developer ID 签名与公证。首次安装可能需要在系统设置 → 隐私与安全性中单独放行。

[0.10.69 安装包校验文件 SHA256SUMS.txt](https://github.com/lorinDev/CodexPocketBridgeReleases/releases/download/v0.10.69/SHA256SUMS.txt)。其他版本见[发布列表](https://github.com/lorinDev/CodexPocketBridgeReleases/releases)。Android APK 与 Build CLI 更新目录继续位于独立的 [CodexPocketReleases](https://github.com/lorinDev/CodexPocketReleases/releases) 仓库。本仓库不发布 iOS 安装包。
