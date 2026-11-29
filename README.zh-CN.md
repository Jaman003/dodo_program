<div align="center">

<img src="media/dodo-astronaut.png" width="112" alt="DoDo astronaut" />

# DoDo APP

**你的密钥，你的连接。**

[English](README.md) · [Русский](README.ru.md) · [فارسی](README.fa.md) · [简体中文](README.zh-CN.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/hero-dark.svg" />
  <img src="media/hero-light.svg" width="900" alt="DoDo APP — Your keys. Your connection." />
</picture>

<p>
<a href="https://apps.apple.com/app/id6759006686"><img src="media/app-store.svg" width="210" alt="iPhone and iPad — App Store" /></a>
<a href="https://play.google.com/store/apps/details?id=app.dodo.jaman"><img src="media/google-play.svg" width="210" alt="Android — Google Play" /></a>
<a href="https://apps.apple.com/app/id6759006686"><img src="media/mac-app-store.svg" width="210" alt="macOS — Mac App Store" /></a>
<a href="https://github.com/Jaman003/dodo_program/releases/download/windows-v1.0.1/dodo-setup-1.0.1.exe"><img src="media/windows.svg" width="210" alt="Windows — GitHub（测试版）" /></a>
</p>

**Windows 10 和 11 · Beta：**[下载 DoDo Windows 版 1.0.1](https://github.com/Jaman003/dodo_program/releases/download/windows-v1.0.1/dodo-setup-1.0.1.exe) · [GitHub 发布页](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1) · [网站安装说明](https://dodoproxy.app/zh-CN/windows/)

[官网](https://dodoproxy.app/) · [文档](docs/README.zh-CN.md) · [更新记录](docs/updates-feedback.zh-CN.md) · [反馈](https://dodoproxy.app/feedback/)

</div>

## 在一个应用中管理连接配置

添加连接密钥，选择服务器，查看连接状态。DoDo 是基于 Xray 的客户端，用于连接 VPN 服务商或自建服务器。应用本身不销售 VPN 服务，也不提供免费服务器。

### 下载

| 设备 | 官方下载渠道 |
| --- | --- |
| iPhone 和 iPad | [App Store](https://apps.apple.com/app/id6759006686) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=app.dodo.jaman) · [GitHub 签名 APK](https://github.com/Jaman003/dodo_program/releases/latest/download/DoDo-Android.apk) · [备用下载](https://dodoproxy.app/#download) |
| Mac | [Mac App Store](https://apps.apple.com/app/id6759006686) |
| Windows | **测试版（Beta）1.0.1：**[GitHub 安装程序](https://github.com/Jaman003/dodo_program/releases/download/windows-v1.0.1/dodo-setup-1.0.1.exe) · [发布页面](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1) · [网站安装说明](https://dodoproxy.app/zh-CN/windows/) |

如果你通过 Google Play 安装了 DoDo，请通过商店更新。直接下载的 APK 可能使用不同签名。**不要为了安装 APK 而卸载应用或删除数据。**

**DoDo Windows 版 1.0.1 是测试版（Beta）**，适用于 Windows 10 和 11（64 位）。安装程序尚未进行代码签名，因此 Windows SmartScreen 可能会显示“Windows 已保护你的电脑”：请点击“更多信息”，然后点击“仍要运行”。上架 Microsoft Store 时将提供签名。安装、功能和卸载方法见 [Windows 版指南](docs/windows.zh-CN.md)。

### 最新动态

- **iPhone 和 iPad：DoDo 2.5.4 已在 App Store 上架**（构建版本 127，2026 年 11 月 26 日）。自 2.5 版起，DoDo 使用我们基于 Xray 的新内核（Beta），并带来 DoDo 助手、DoDo 备用通道、Kill Switch、小组件和更快的延迟检测。2.5.4 版中，在服务商分流 DNS 的配置里 DNS 查询不再绕过 VPN，“自动选择”会跳过不可用的服务器，并支持更多 Remnawave 面板的服务器设置。
- **Windows：DoDo Windows 版 1.0.1 测试版（Beta）**（2026 年 11 月 29 日）。首个 Windows 版本 1.0.0 于同一天发布：与 iPhone 和 Mac 使用相同的密钥和订阅，搭载我们基于 Xray 的新内核（Beta），提供 Kill Switch、DNS 与 IPv6 泄漏防护以及按程序分流。1.0.1 版中，来自浏览器和 Telegram 的 `dodoapp://` 链接可以打开 DoDo，订阅会自动迁移到新地址，无法添加密钥时会给出更清楚的说明，并新增“延迟检测”页面以及按延迟或名称排序服务器；1.0.0 会自动更新。[Windows 版指南](docs/windows.zh-CN.md) · [GitHub 发布页](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1) · [网站安装说明](https://dodoproxy.app/zh-CN/windows/)

详情见[版本更新记录](docs/updates-feedback.zh-CN.md)。

### 正在准备

- DoDo iOS 2.5.5 正在测试：连接更快，修复网络切换后以及按域名连接的应用出现的问题，并在达到设备数量上限时给出提示。
- 基于新内核、带 Kill Switch 的 DoDo Mac 版更新正在准备中。
- 新版 DoDo Android 正在开发中。
- Windows：上架 Microsoft Store 并提供代码签名的安装程序；之后支持服务商自己的地理数据文件，以及在 DoDo 启动时更新订阅。

## 日常使用所需的功能

- **添加自己的密钥：** 支持剪贴板、手动输入和扫描二维码。
- **保留完整配置：** 导入受支持的 URI、Base64 列表和兼容的完整 Xray JSON 配置。
- **检查连接：** 使用 TCP、HTTP GET、HTTP HEAD、ICMP 或提供估算显示值的 DoDo Ping。
- **设置路由：** 路由与 DNS 设置、内置 GeoIP/GeoSite 数据及更新检查。
- **查看关键信息：** 服务商提供时，可显示密钥状态、到期时间、流量额度和更新时间。
- **掌握应用设置：** 分享配置二维码、查看实时诊断日志、重置应用设置。
- **始终受保护：** VPN 意外断开时，Kill Switch 会阻止流量（iPhone 和 iPad 2.5 版起，以及 Windows）。
- **选择喜欢的外观：** 浅色与深色主题，以及 DoDo 头像。

VLESS / REALITY、VMess、Trojan、Shadowsocks、Hysteria2 和 SOCKS5 的说明见[协议文档](docs/protocols.zh-CN.md)。不同平台对传输方式、WireGuard 和高级配置的支持存在差异，请查看[兼容性表](docs/compatibility.zh-CN.md)。

DoDo Ping 显示的是估算值，不是原始 TCP 延迟。TCP 端口开放也不代表 VPN 身份验证或互联网访问一定正常。

## 不同设备，熟悉的界面

<table>
<tr><th align="center">iPhone · iPad</th><th align="center">Android</th></tr>
<tr>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="media/ios-dark.png" /><img src="media/ios-light.png" width="270" alt="iPhone 上的 DoDo，使用演示配置" /></picture></td>
<td align="center"><img src="media/android-dark.png" width="270" alt="Android 上的 DoDo，准备添加配置" /></td>
</tr>
</table>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/macos-dark.jpg" />
  <img src="media/macos-light.jpg" width="900" alt="macOS 上的 DoDo，使用演示服务器" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/windows-dark.jpg" />
  <img src="media/windows-light.jpg" width="900" alt="Windows 上的 DoDo，使用演示密钥和服务器" />
</picture>

截图使用演示数据。不同平台的外观和可用功能可能不同。

## 面向 VPN 服务商

DoDo 可与 Remnawave 或自研面板配合使用，不要求使用特定面板。普通用户导入配置和连接 VPN，无需注册服务商账户或使用 DoDo API。

| 接入内容 | 文档 |
| --- | --- |
| 协议和完整 JSON 配置 | [格式与兼容性](docs/integration.zh-CN.md) |
| 在机器人或网站中添加按钮 | [深度链接](docs/deep-links.zh-CN.md) |
| 服务名称、Logo、客服和设备数量限制 | [HTTP 响应头与 HWID](docs/integration.zh-CN.md) |
| 预先提供的备用配置地址 | [fallback-url](docs/fallback.zh-CN.md) |
| DoDo 加密链接 | [crypt1](docs/crypto.zh-CN.md) |
| 路由规则和内置数据 | [路由](docs/routing.zh-CN.md) · [GeoIP / GeoSite](docs/routing.zh-CN.md) |

服务商控制台目前提供**免费抢先体验**。品牌外观、公开动态及其他接入功能有各自的使用条件和发布状态，详见[服务商页面](docs/provider-console.zh-CN.md)。公开服务商 ID 和 DNS 验证不能证明用户已支付 VPN 服务费用。

**Android crypt1 提示：** 支持通过剪贴板或手动输入添加链接。部分设备对高密度 crypt1 二维码的相机识别仍需改进，包括已测试的 HUAWEI 设备。如果扫描无响应，请使用剪贴板或手动输入。

## 更新、反馈与社区

- [版本更新记录](docs/updates-feedback.zh-CN.md)
- [反馈问题与建议](https://dodoproxy.app/feedback/)
- [Telegram 交流社区 · @dododeveloper](https://t.me/dododeveloper)
- [Telegram 更新频道 · @dodoproxy](https://t.me/dodoproxy)
- [诊断与数据设置](docs/diagnostics.zh-CN.md)

请勿在公开反馈中发布个人配置地址、crypt1 链接、密码、HWID 或未经脱敏的日志。技术错误报告会在获得许可后发送；你可以在应用中关闭发送或删除报告。

---

本仓库仅用于介绍应用、展示截图和提供官方链接，**不公开应用源代码。**

<div align="center">

**by Jaman Developer**

[English](README.md) · [Русский](README.ru.md) · [فارسی](README.fa.md) · [简体中文](README.zh-CN.md)

</div>
