[DoDo APP](../README.md) · [Documentation](README.md)

[English](windows.md) · [Русский](windows.ru.md) · [فارسی](windows.fa.md) · [简体中文](windows.zh-CN.md)

# DoDo for Windows

**Test version (beta) 1.0.1 · 29 November 2026**

DoDo for Windows brings DoDo APP to Windows 10 and 11. It uses the same keys and subscriptions as DoDo on iPhone and Mac and runs on our new Xray-based core (beta). The first version, 1.0.0, came out on 29 November 2026; 1.0.1 is the current test version. If something does not work as expected, tell us through [feedback](https://dodoproxy.app/feedback/) or the [Telegram community](https://t.me/dododeveloper).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/windows-dark.jpg" />
  <img src="../media/windows-light.jpg" width="900" alt="DoDo for Windows with a demonstration key and servers" />
</picture>

The screenshot uses demonstration data.

## Requirements

- Windows 10 or Windows 11, 64-bit (x64).
- The installer is about 54 MB.

## Download

- **Installer:** [dodo-setup-1.0.1.exe](https://github.com/Jaman003/dodo_program/releases/download/windows-v1.0.1/dodo-setup-1.0.1.exe), about 54 MB.
- **Release page:** [DoDo for Windows 1.0.1 on GitHub](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1).
- **Website guide:** [dodoproxy.app/en/windows](https://dodoproxy.app/en/windows/).
- **SHA-256:** `be5b71741b0e175e74f9e72d6e768f9e527fc2de0e536be4ec30ecdcb886ca40`

If DoDo 1.0.0 is already installed, you do not need to download anything: it updates itself to 1.0.1.

Download DoDo only from these official links. To check the file, run this in PowerShell in the download folder:

```powershell
Get-FileHash .\dodo-setup-1.0.1.exe -Algorithm SHA256
```

The result must match the SHA-256 above.

## Install

1. Run the downloaded `dodo-setup-1.0.1.exe`.
2. Windows SmartScreen may show “Windows protected your PC”. Click **More info**, then **Run anyway**. This happens because the installer is not code-signed yet; signing comes with the Microsoft Store release.
3. Allow the installation when Windows asks. DoDo installs a VPN service and the Wintun network adapter.
4. Paste your subscription link or key on the home screen, or open a `dodoapp://` link from your provider's website or Telegram bot. Then connect.

Only skip the SmartScreen warning for an installer downloaded from the official links above.

## Features

- The same keys and subscriptions as on iPhone and Mac.
- Paste a link right on the home screen, or open a `dodoapp://` link from the browser or Telegram: DoDo opens and adds the key. A link never turns the VPN on. More about these links: [deep links](deep-links.md).
- crypt1 links ([protected links](crypto.md)).
- Our new Xray-based core (beta).
- Kill Switch, plus DNS and IPv6 leak protection.
- Split tunneling by program: a program can go through the VPN, bypass the VPN or be blocked.
- Provider and link routing rules apply when connecting.
- Server ping and “Fastest server”, a Ping page with the test address and timeout, and sorting a key's servers by ping or by name.
- Network settings: MTU and preferred IP.
- Tray icon, start with Windows and connect on launch.
- Automatic updates; keys and settings are kept.
- Dark and light theme.

## New in 1.0.1

- `dodoapp://` links from the browser and Telegram open DoDo and add the key. A link never turns the VPN on.
- A subscription moves to its new address by itself: through the provider's backup addresses, a download through the VPN or DoDo's signed move directory.
- When a key can't be added, DoDo explains why and offers **Try again** and a button to contact the provider's support. Stray text around a pasted key is removed.
- The chosen server is kept after a refresh, and the list scrolls to it.
- A Ping page (test address, timeout); a key's servers can be sorted by ping or by name.
- Provider and link routing rules apply when connecting.

## Not part of the Windows version

- Sharing the VPN with other devices on the local network.
- Sending a subscription to a TV.

These iPhone features are not included in DoDo for Windows.

## In the works for Windows

- The Microsoft Store release, with a code-signed installer.
- Later: the provider's own geodata files and refreshing subscriptions when DoDo starts.

## Updates

DoDo offers to install new test versions by itself; version 1.0.0 updates itself to 1.0.1. Keys and settings are kept when you update. Changes are listed in the [release history](updates-feedback.md) and on the [GitHub release page](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1).

## Uninstall

Open **Settings → Apps**, find **DoDo** and choose **Uninstall**. Your keys and settings stay in `%APPDATA%\DoDo`. To remove them as well, delete that folder after uninstalling. It contains your keys, so do not share its contents.

## Help

When you report a problem, include your Windows version (10 or 11), the DoDo version (for example 1.0.1) and the steps that led to it. Never post subscription links, keys or crypt1 links.

[Feedback](https://dodoproxy.app/feedback/) · [Telegram community](https://t.me/dododeveloper) · [How to report a bug](updates-feedback.md) · [Website guide](https://dodoproxy.app/en/windows/) · [GitHub release](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1)
