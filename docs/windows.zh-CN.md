[DoDo APP](../README.zh-CN.md) · [文档](README.zh-CN.md)

[English](windows.md) · [Русский](windows.ru.md) · [فارسی](windows.fa.md) · [简体中文](windows.zh-CN.md)

# DoDo Windows 版

**测试版（Beta）1.0.0 · 2026 年 11 月 29 日**

DoDo Windows 版将 DoDo APP 带到 Windows 10 和 11。它与 iPhone 和 Mac 上的 DoDo 使用相同的密钥和订阅，并搭载我们基于 Xray 的新内核（Beta）。1.0.0 是 DoDo Windows 版的第一个版本，也是测试版：如果遇到问题，请通过[反馈](https://dodoproxy.app/feedback/)或 [Telegram 社区](https://t.me/dododeveloper)告诉我们。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/windows-dark.jpg" />
  <img src="../media/windows-light.jpg" width="900" alt="Windows 上的 DoDo，使用演示密钥和服务器" />
</picture>

截图使用演示数据。

## 系统要求

- Windows 10 或 Windows 11，64 位（x64）。
- 安装程序大小为 53 MB。

## 下载

- **安装程序：**[dodo-setup-1.0.0.exe](https://github.com/Jaman003/dodo_program/releases/download/windows-v1.0.0/dodo-setup-1.0.0.exe)，53 MB。
- **发布页面：**[GitHub 上的 DoDo Windows 版 1.0.0](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.0)。
- **网站安装说明：**[dodoproxy.app/windows](https://dodoproxy.app/windows/)（俄语）。
- **SHA-256：**`f55a0ad2d107486ec057425b769c5214018ee1c0ab29f4dc13a81bccbff41c4d`

请只通过以上官方链接下载 DoDo。如需校验文件，请在下载文件夹中用 PowerShell 运行：

```powershell
Get-FileHash .\dodo-setup-1.0.0.exe -Algorithm SHA256
```

结果应与上方的 SHA-256 一致。

## 安装

1. 运行下载的 `dodo-setup-1.0.0.exe`。
2. Windows SmartScreen 可能会显示“Windows 已保护你的电脑”。请点击“更多信息”，然后点击“仍要运行”。这是因为安装程序尚未进行代码签名；上架 Microsoft Store 时将提供签名。
3. Windows 请求确认时，请允许安装。DoDo 会安装一个 VPN 服务和 Wintun 网络适配器。
4. 在主屏幕上粘贴订阅链接或密钥，然后连接。

请仅对从以上官方链接下载的安装程序跳过 SmartScreen 警告。

## 功能

- 与 iPhone 和 Mac 使用相同的密钥和订阅。
- 可直接在主屏幕上粘贴链接。
- 支持 crypt1 链接（[加密链接](crypto.zh-CN.md)）。
- 我们基于 Xray 的新内核（Beta）。
- Kill Switch，以及 DNS 和 IPv6 泄漏防护。
- 按程序分流：每个程序可以走 VPN、不走 VPN 或被阻止。
- 服务器延迟检测和“最快的服务器”。
- 网络设置：MTU 和首选 IP。
- 托盘图标、开机自启和启动时自动连接。
- 自动更新，密钥和设置会被保留。
- 深色和浅色主题。

## Windows 版不包含的功能

- 与本地网络中的其他设备共享 VPN。
- 将订阅发送到电视。

这些 iPhone 功能不包含在 DoDo Windows 版中。

## 暂不支持的功能与后续计划

可打开 DoDo 的链接（例如 `dodoapp://…`）暂时无法打开 Windows 版应用。请复制订阅链接或密钥，然后粘贴到主屏幕。关于这些链接，请参阅[深度链接](deep-links.zh-CN.md)。

Windows 版正在准备：

- 可打开 DoDo 的链接；
- 订阅迁移到备用地址；
- 延迟检测设置与排序；
- 之后上架 Microsoft Store，并提供代码签名的安装程序。

## 更新

DoDo 会主动提示安装新的测试版本。更新时密钥和设置会被保留。改动见[版本更新记录](updates-feedback.zh-CN.md)和 [GitHub 发布页面](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.0)。

## 卸载

打开“设置 → 应用”，找到 DoDo 并选择“卸载”。密钥和设置会保留在 `%APPDATA%\DoDo` 文件夹中。如需一并删除，请在卸载后删除该文件夹。其中保存着你的密钥，请勿将其内容分享给他人。

## 帮助

报告问题时，请注明 Windows 版本（10 或 11）、DoDo 版本（1.0.0）以及操作步骤。请勿公开订阅链接、密钥或 crypt1 链接。

[反馈](https://dodoproxy.app/feedback/) · [Telegram 社区](https://t.me/dododeveloper) · [如何报告问题](updates-feedback.zh-CN.md) · [网站安装说明](https://dodoproxy.app/windows/) · [GitHub 发布页面](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.0)
