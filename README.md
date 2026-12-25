# JyniX Linker Releases

JyniX（原 Codex Pocket）的 macOS 与 Windows 桌面 Linker 正式安装包仓库。

最新正式版本：[0.10.60](https://github.com/lorinDev/CodexPocketBridgeReleases/releases/tag/v0.10.60)。本次发布 macOS Apple Silicon 和 Windows 11 x64 安装包，支持排队发送。

「排队发送」需将电脑端更新至 JyniX Linker 0.10.60 或更新版本；手机端配合 JyniX Android 0.11.12 或 iOS 0.10.76 使用。排队消息在当前回复结束后发起新一轮，旧版电脑端仍可使用「立即追加」。

| 平台 | 下载与状态 |
| --- | --- |
| Windows 11 x64 | [0.10.60 正式安装包](https://github.com/lorinDev/CodexPocketBridgeReleases/releases/download/v0.10.60/PocketBridge-0.10.60-Windows-x64.zip)，完整解压后使用原 Windows 账号运行 `Install-PocketBridge.cmd`；当前用户脚本安装包，内含运行时，无需管理员权限 |
| macOS Apple Silicon，macOS 14+ | [0.10.60 ARM 安装包](https://github.com/lorinDev/CodexPocketBridgeReleases/releases/download/v0.10.60/PocketBridge-0.10.60-arm64.pkg)，更新与安装包检查通过，尚未执行实际覆盖安装 |
| macOS Intel，macOS 13+ | [历史 0.10.10 Intel 安装包](https://github.com/lorinDev/CodexPocketBridgeReleases/releases/download/v0.10.10/PocketBridge-0.10.10-x86_64.pkg)，0.10.60 未发布 Intel 版本，真实 Intel 硬件尚未验证 |

安装前先在电脑安装并登录 Codex，在手机和电脑开启 Tailscale，并允许两端互访。电脑需要保持唤醒和联网。首次使用时打开 Linker，点击“添加手机”，用 JyniX 扫码并在电脑核对确认码、允许连接。覆盖升级前等待运行中的任务结束，已有配对记录保留，无需先卸载。

0.10.60 已使用真实 Codex 进程配合本地模拟回复验证三轮排队发送及取消待发消息。Mac 已通过 12 项更新及安装包检查；Windows 已完成 x64 交叉构建及安装包完整性检查，尚未在真实 Windows 上验证安装、升级、托盘、防火墙和手机接管。详细验证范围见[版本说明](https://github.com/lorinDev/CodexPocketBridgeReleases/releases/tag/v0.10.60)。

Mac 应用使用 ad hoc 签名，安装包尚未完成 Developer ID 签名与公证。首次安装可能需要在系统设置 → 隐私与安全性中单独放行。

[0.10.60 安装包校验文件 SHA256SUMS.txt](https://github.com/lorinDev/CodexPocketBridgeReleases/releases/download/v0.10.60/SHA256SUMS.txt)。其他版本见[发布列表](https://github.com/lorinDev/CodexPocketBridgeReleases/releases)。Android APK 与 Build CLI 更新目录继续位于独立的 [CodexPocketReleases](https://github.com/lorinDev/CodexPocketReleases/releases) 仓库；本仓库不发布 iOS 安装包。
