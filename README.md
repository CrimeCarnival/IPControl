# IPControl

一套键鼠，在 Windows 和 Mac 之间切换。把两台电脑接入同一可信局域网，配对后就能跨屏操作、同步剪贴板，或把文件发送到另一台电脑。

[项目网站](https://CROUS.top) · [全部版本](https://github.com/CrimeCarnival/IPControl/releases) · [开发仓库](https://github.com/CrimeCarnival/IPControl-Dev)

## 下载 v1.0.11

根据每台电脑的系统和芯片选择对应的 ZIP。三个压缩包均自带 .NET 8 运行时。

| 系统 | 下载 | 解压后打开 |
| --- | --- | --- |
| Windows 64 位，Intel 或 AMD | [Windows x64](https://github.com/CrimeCarnival/IPControl/releases/download/v1.0.11/IPControl-1.0.11-win-x64.zip) | `IPControl.Host.exe` |
| macOS 12 及以上，Apple 芯片 | [macOS arm64](https://github.com/CrimeCarnival/IPControl/releases/download/v1.0.11/IPControl-1.0.11-macos-arm64.zip) | `IPControl Agent.app` |
| macOS 12 及以上，Intel 芯片 | [macOS x64](https://github.com/CrimeCarnival/IPControl/releases/download/v1.0.11/IPControl-1.0.11-macos-x64.zip) | `IPControl Agent.app` |

[版本详情](https://github.com/CrimeCarnival/IPControl/releases/tag/v1.0.11) · [SHA-256 校验文件](https://github.com/CrimeCarnival/IPControl/releases/download/v1.0.11/SHA256SUMS.txt)

Windows 版未进行 Authenticode 签名。Mac 版使用临时签名，未使用 Developer ID 签名，未通过 Apple 公证。系统可能提示风险或阻止启动。请先确认下载来源和校验值，保留系统安全保护。已有正式签名的 Mac 版本时，请勿用临时签名包覆盖。

## 第一次连接

1. **启动两端。** Windows 请完整解压并保留同目录依赖。Mac 请解压应用，在确认来源后打开。如已运行旧版本，请先从托盘或菜单栏退出。
2. **授权 Mac。** 在「系统设置 → 隐私与安全性 → 辅助功能」中允许正在使用的 IPControl Agent。若无法采集键盘输入，再检查「输入监控」。
3. **配对。** 在 Windows 按 `F5` 扫描，或按 `Ctrl+N` 手动添加。核对设备和配对码后再连接。
4. **排列屏幕。** 按桌面上的实际位置拖动屏幕块。打开键鼠共享，移动指针到相邻屏幕边缘。Windows 按 `Ctrl+Alt+Backspace` 可释放控制权。

### 用妙控板操作 Windows

妙控板连接到 Mac。启用 Mac 对 Windows 的控制后，把指针移入 Windows。双指上下滑动会转发为纵向滚动。要用双指轻点打开右键菜单，请先在 Mac 触控板设置中启用轻点，并将辅助点按设为双指操作。

### 使用范围

只在可信局域网中连接自己信任的设备。连接可能传递键鼠输入、剪贴板和文件。默认通信使用 TCP 47477，发现设备使用 UDP 47478。请勿将端口直接开放到公网。

## 构建信息

本仓库提供分发包和使用说明。三个版本均来自 [IPControl-Dev 同一源码提交](https://github.com/CrimeCarnival/IPControl-Dev/commit/8a61d53845002d2b9b74f70eac2ba50afaf7b658)。本次发布已检查压缩包完整性、程序架构和 Mac 临时签名，未做双机实测。依赖许可随压缩包提供。
