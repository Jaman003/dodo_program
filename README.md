<div align="center">

<img src="media/dodo-astronaut.png" width="112" alt="DoDo astronaut" />

# DoDo APP

**Your keys. Your connection.**

[English](README.md) · [Русский](README.ru.md) · [فارسی](README.fa.md) · [简体中文](README.zh-CN.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/hero-dark.svg" />
  <img src="media/hero-light.svg" width="900" alt="DoDo APP — Your keys. Your connection." />
</picture>

<p>
<a href="https://apps.apple.com/app/id6759006686"><img src="media/app-store.svg" width="210" alt="iPhone and iPad — App Store" /></a>
<a href="https://play.google.com/store/apps/details?id=app.dodo.jaman"><img src="media/google-play.svg" width="210" alt="Android — Google Play" /></a>
<a href="https://apps.apple.com/app/id6759006686"><img src="media/mac-app-store.svg" width="210" alt="macOS — Mac App Store" /></a>
<a href="https://github.com/Jaman003/dodo_program/releases/download/windows-v1.0.1/dodo-setup-1.0.1.exe"><img src="media/windows.svg" width="210" alt="Windows — GitHub (beta)" /></a>
</p>

**Windows 10 and 11 · beta:** [Download DoDo for Windows 1.0.1](https://github.com/Jaman003/dodo_program/releases/download/windows-v1.0.1/dodo-setup-1.0.1.exe) · [GitHub release](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1) · [Website guide](https://dodoproxy.app/en/windows/)

[Website](https://dodoproxy.app/) · [Documentation](docs/README.md) · [Updates](docs/updates-feedback.md) · [Feedback](https://dodoproxy.app/feedback/)

</div>

## One app for your configurations

Add your connection keys, choose a server and keep an eye on your connection. DoDo is an Xray-based client for configurations supplied by your VPN provider or your own server. It does not sell VPN access or include free servers.

### Download

| Device | Official download |
| --- | --- |
| iPhone and iPad | [App Store](https://apps.apple.com/app/id6759006686) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=app.dodo.jaman) · [Signed APK on GitHub](https://github.com/Jaman003/dodo_program/releases/latest/download/DoDo-Android.apk) · [Backup download](https://dodoproxy.app/#download) |
| Mac | [Mac App Store](https://apps.apple.com/app/id6759006686) |
| Windows | **Test version (beta) 1.0.1:** [Installer on GitHub](https://github.com/Jaman003/dodo_program/releases/download/windows-v1.0.1/dodo-setup-1.0.1.exe) · [Release page](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1) · [Website guide](https://dodoproxy.app/en/windows/) |

If you installed DoDo through Google Play, update it through the store. A directly downloaded APK may use a different signing key. **Do not uninstall the app or delete its data to work around a signature mismatch.**

**DoDo for Windows 1.0.1 is a test version (beta)** for Windows 10 and 11, 64-bit. The installer is not code-signed yet, so Windows SmartScreen may show “Windows protected your PC”: click **More info**, then **Run anyway**. Signing comes with the Microsoft Store release. Installation, features and removal are described in the [Windows guide](docs/windows.md).

### What's new

- **iPhone and iPad: DoDo 2.5.4 is on the App Store** (build 127, 26 November 2026). Since version 2.5, DoDo runs on our new Xray-based core (beta) and adds the DoDo helper, the DoDo rescue channel, Kill Switch, widgets and faster ping. In 2.5.4, DNS queries no longer bypass the VPN in profiles where the provider splits DNS, Auto-select skips a server that is unavailable, and more Remnawave server settings are supported.
- **Windows: DoDo for Windows 1.0.1, test version (beta)** (29 November 2026). The first Windows version, 1.0.0, came out the same day with the same keys and subscriptions as on iPhone and Mac, our new Xray-based core (beta), Kill Switch, DNS and IPv6 leak protection and split tunneling by program. Version 1.0.1 adds `dodoapp://` links that open DoDo from the browser and Telegram, subscriptions that move to a new address by themselves, clearer messages when a key can't be added, a Ping page and sorting servers by ping or by name; 1.0.0 updates itself. [Windows guide](docs/windows.md) · [GitHub release](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1) · [Website guide](https://dodoproxy.app/en/windows/)

Details are in the [release history](docs/updates-feedback.md).

### In the works

- DoDo for iOS 2.5.5 is in testing: faster connection, fixes after a network change and for apps that connect by domain name, and a hint when the device limit is reached.
- An update of DoDo for Mac on the new core, with Kill Switch, is being prepared.
- A new version of DoDo for Android is in development.
- Windows: the Microsoft Store release with a code-signed installer; later, the provider's own geodata files and refreshing subscriptions when DoDo starts.

## Made for everyday use

- **Bring your keys.** Import supported links from the clipboard, enter them manually or scan a QR code.
- **Keep full profiles together.** Supported URI formats, Base64 lists and compatible complete Xray JSON profiles.
- **Check the connection.** TCP, HTTP GET, HTTP HEAD, ICMP and the estimated DoDo Ping display mode.
- **Set your route.** Routing and DNS settings, bundled GeoIP/GeoSite data and checked updates.
- **Find the useful details.** Configuration status, expiry date, traffic allowance and update information when supplied by your provider.
- **Keep control.** Share a configuration QR code, view live diagnostic logs or reset the app settings.
- **Stay protected.** Kill Switch blocks traffic if the VPN disconnects unexpectedly (iPhone and iPad from version 2.5, Windows).
- **Make it yours.** Light and dark themes, plus the DoDo avatar collection.

VLESS / REALITY, VMess, Trojan, Shadowsocks, Hysteria2 and SOCKS5 are covered in the [protocol guide](docs/protocols.md). Support for transports, WireGuard and advanced options varies by platform and profile. Check the [compatibility table](docs/compatibility.md) rather than assuming every Xray configuration is supported.

DoDo Ping is an estimated display value, not raw TCP latency. An open TCP port alone does not prove that VPN authentication or internet access works.

## A familiar interface on your devices

<table>
<tr><th align="center">iPhone · iPad</th><th align="center">Android</th></tr>
<tr>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="media/ios-dark.png" /><img src="media/ios-light.png" width="270" alt="DoDo on iPhone with Demo User configuration" /></picture></td>
<td align="center"><img src="media/android-dark.png" width="270" alt="DoDo on Android, ready to add a configuration" /></td>
</tr>
</table>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/macos-dark.jpg" />
  <img src="media/macos-light.jpg" width="900" alt="DoDo on macOS with demonstration server profiles" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/windows-dark.jpg" />
  <img src="media/windows-light.jpg" width="900" alt="DoDo for Windows with a demonstration key and servers" />
</picture>

Screens use demonstration data. Appearance and available features differ by platform.

## For VPN providers

Use Remnawave or your own panel. A specific panel, provider account or DoDo API is not required for ordinary configuration import and VPN use.

The documentation includes:

| Integration | Guide |
| --- | --- |
| Client protocols and full JSON profiles | [Formats and compatibility](docs/integration.md) |
| Buttons in your bot or website | [Deep links](docs/deep-links.md) |
| Provider name, logo, support and device limits | [HTTP headers and HWID](docs/integration.md) |
| A previously supplied backup configuration address | [fallback-url](docs/fallback.md) |
| DoDo encrypted links and compatible encrypted responses | [crypt1](docs/crypto.md) |
| Routing rules and bundled data | [Routing](docs/routing.md) · [GeoIP / GeoSite](docs/routing.md) |

The optional provider console is in **free early access**. Branding, public stories and other integrations have separate requirements and rollout status. See the [provider page](docs/provider-console.md) before planning a production integration. Public provider IDs and DNS verification do not prove that a user has paid for a VPN service.

**Android crypt1 note:** clipboard and manual input are supported. Camera recognition of dense crypt1 QR codes still needs improvement on some devices, including the tested HUAWEI. Use clipboard or manual input if scanning does not work.

## Help, updates and community

- [Version history](docs/updates-feedback.md)
- [Report an issue or suggest a feature](https://dodoproxy.app/feedback/)
- [Telegram community · @dododeveloper](https://t.me/dododeveloper)
- [Telegram news · @dodoproxy](https://t.me/dodoproxy)
- [Diagnostics and data settings](docs/diagnostics.md)

Never post personal configuration URLs, crypt1 links, passwords, HWIDs or unredacted logs in public feedback. Technical error reports are sent with your permission; the app includes controls for disabling delivery and deleting reports.

---

This is DoDo’s public information repository: product details, screenshots and official links. **The application source code is not published here.**

<div align="center">

**by Jaman Developer**

[English](README.md) · [Русский](README.ru.md) · [فارسی](README.fa.md) · [简体中文](README.zh-CN.md)

</div>
