# 更新与反馈

[DoDo APP](../README.zh-CN.md) · [文档](README.zh-CN.md)

[English](updates-feedback.md) · [Русский](updates-feedback.ru.md) · [فارسی](updates-feedback.fa.md) · [简体中文](updates-feedback.zh-CN.md)

## 版本历史

[官方更新记录](https://dodoproxy.app/updates/)提供平台筛选与搜索。源代码改动、测试构建、签名下载和商店发布是不同阶段；一个平台上线，不代表其他平台也已上线。

| 平台 | 版本与日期 | 改动与状态 |
| --- | --- | --- |
| Windows | [1.0.1（Beta）· 2026 年 11 月 29 日](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1) | 来自浏览器和 Telegram 的 `dodoapp://` 链接会打开 DoDo 并添加密钥，链接永远不会开启 VPN。订阅会自动迁移到新地址：通过服务商的备用地址、经由 VPN 下载或 DoDo 签名的迁移目录。无法添加密钥时，DoDo 会说明原因，并提供“重试”和联系服务商客服的按钮；粘贴密钥时前后多余的文字会被移除。刷新后保留所选服务器，列表会滚动到该服务器。新增“延迟检测”页面（测试地址、超时），密钥的服务器可按延迟或名称排序。连接时应用服务商和链接中的路由规则。1.0.0 版会自动更新。[Windows 版指南](windows.zh-CN.md) · [网站安装说明](https://dodoproxy.app/zh-CN/windows/)。 |
| Windows | [1.0.0（Beta）· 2026 年 11 月 29 日](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.0) | DoDo Windows 版的第一个版本，适用于 Windows 10 和 11（64 位）的测试版：与 iPhone 和 Mac 使用相同的密钥和订阅，搭载我们基于 Xray 的新内核（Beta），提供 Kill Switch、DNS 与 IPv6 泄漏防护、按程序分流、服务器延迟检测和“最快的服务器”、托盘图标及自动更新。安装程序尚未进行代码签名。[Windows 版指南](windows.zh-CN.md) · [网站安装说明](https://dodoproxy.app/zh-CN/windows/)。 |
| iOS / iPadOS | [2.5.4（127）· 2026 年 11 月 26 日](https://apps.apple.com/app/id6759006686) | 已在 App Store 上架。在服务商为俄罗斯网站和其他网站分别设置 DNS 的配置中，DNS 查询不再绕过 VPN；修复了服务商留空部分设置的服务器出现“此配置暂不受内核支持”的问题；“自动选择”会跳过不可用或配置错误的服务器；带额外流量伪装的 XHTTP 服务器现在可以连接并显示延迟；支持更多 Remnawave 面板的服务器设置（带数据包范围的分片、链接中的 mKCP 和 WebSocket 参数、带多路复用的 Hysteria）；基于 Xray 的新内核（Beta）与 Xray 26.11.9 的一致性进一步提高。 |
| iOS / iPadOS | [2.5.2（124）· 2026 年 11 月 25 日](https://dodoproxy.app/zh-CN/updates/#ios-2-5-2-124) | 已在 App Store 上架。搭载我们基于 Xray 的新内核（Beta）的重大更新：DoDo 助手、DoDo 备用通道、Kill Switch、主屏幕和锁定屏幕小组件、控制中心开关、更快的延迟检测、服务商更换订阅地址时订阅自动迁移、新的 `dodoapp://add/…` 链接标准、在同一 Wi-Fi 网络中共享 VPN，以及将订阅发送到 Android TV。已移除：VPN 连接和断开通知，以及 iPhone 上的 WireGuard 密钥。适用于 iOS 15 及更新版本；小组件和 Live Activity 需要 iOS 16.1。 |
| iOS / iPadOS | [2.2.2（113）· 2026 年 11 月 12 日](ios-2.2.2.zh-CN.md) | 已在 App Store 上架。改进完整 JSON 的 env/version、HTTP GET/HEAD、Hysteria2 地理数据、DNS/有限 FakeDNS、FinalMask 和分片。 |
| iOS / iPadOS | [2.2.1 · 2026 年 11 月 9 日](https://apps.apple.com/app/id6759006686) | 改进密钥添加和更新；修复部分完整 Xray 配置导入。App Store 元数据于 2026 年 11 月 11 日核验。 |
| iOS / iPadOS | [2.2.0 · 2026 年 11 月 6 日](https://dodoproxy.app/updates/#ios-2-2-0) | 核心与连接稳定性、密钥导入和更新、完整配置、受保护链接、DNS/网络设置及 QR/界面修复。要求 iOS 15 或更新版本。 |
| Android | [APK 2.2.0 (2107) · 2026 年 11 月 10 日](https://dodoproxy.app/updates/#android-2-2-0-2107) | 紧凑圆形控件、改进动画和卡片、明显加载提示、QR/剪贴板快捷操作、原始 TCP 和完整配置检查、crypt1/AGE1、备用地址、网络设置及经同意的诊断。 |

Android 记录指网站上的签名 APK，并不表示 Google Play 已开始新一轮发布。[下载 APK 2.2.0 (2107)](https://dodoproxy.app/downloads/DoDo-APP-Android-2.2.0-2107.apk)。从 Google Play 安装的用户请通过商店更新，因为签名可能不同。不要为了绕过 APK 签名不匹配而卸载应用或删除配置。

部分 HUAWEI 设备仍可能无法识别包含受保护链接的密集二维码，请使用剪贴板或手动输入。Android 服务商动态及定向 push 尚未启用。

基于新内核、带 Kill Switch 的 DoDo Mac 版更新正在准备中，不能根据 iOS 版本推断其已在 Mac App Store 发布。新版 DoDo Android 正在开发中。DoDo Windows 版是从 GitHub 下载的测试版（[发布页面](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1) · [网站安装说明](https://dodoproxy.app/zh-CN/windows/)），之后将上架 Microsoft Store 并提供代码签名的安装程序。[兼容性页面](compatibility.zh-CN.md)区分可用、部分支持和计划中的功能。服务商注册和控制台仍处于抢先体验；2.2.1 本身不能证明新的 provider-ID 统计已上线。

## 想法、错误与集成请求

请使用 [DoDo 反馈板](https://dodoproxy.app/feedback/)。先搜索已有内容，可按平台或状态筛选；如果已有请求描述了你的问题，可以支持它。

新提交会进入审核，**不会立即公开显示**。发布需要你的许可和审核人员的决定。团队可以回复、更改状态或隐藏帖子。状态包括：

- 新建。
- 研究中。
- 已计划。
- 进行中。
- 已完成。
- 已关闭。

这些是工作流标签，不是承诺的交付日期。支持数按浏览器身份计数，不是经过验证的独立人数。

有效的错误报告应包含：

1. 设备型号、系统版本和 DoDo 版本。
2. 准确步骤以及问题能否重复。
3. 预期行为和实际结果。
4. 错误代码、发生的大致时间（如有）。
5. 相关服务商名称或不含路径的域名。

不要提交真实密钥、秘密访问 URL、密码、HWID、私钥或完整配置。分享截图和日志前请遮盖敏感信息。初版表单不支持文件上传，请使用演示数据描述问题。

密钥付款、到期、设备限制和服务器可用性通常应联系服务商支持。导入失败、崩溃和应用界面问题请反馈给 DoDo。延迟正常不代表服务商整条连接正常，参见[诊断](diagnostics.zh-CN.md)。

## 关注我们

[DoDo 社区 — @dododeveloper](https://t.me/dododeveloper) · [新闻 — @dodoproxy](https://t.me/dodoproxy)

来源：[更新记录](https://dodoproxy.app/updates/) · [反馈板](https://dodoproxy.app/feedback/) · [App Store](https://apps.apple.com/app/id6759006686) · [GitHub 上的 DoDo Windows 版](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1)
