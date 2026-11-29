[DoDo APP](../README.md) · [Documentation](README.md)

[English](windows.md) · [Русский](windows.ru.md) · [فارسی](windows.fa.md) · [简体中文](windows.zh-CN.md)

# DoDo for Windows

**Test version (beta) 1.0.0 · 29 November 2026**

DoDo for Windows brings DoDo APP to Windows 10 and 11. It uses the same keys and subscriptions as DoDo on iPhone and Mac and runs on our new Xray-based core (beta). Version 1.0.0 is the first version of DoDo for Windows and a test version: if something does not work as expected, tell us through [feedback](https://dodoproxy.app/feedback/) or the [Telegram community](https://t.me/dododeveloper).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/windows-dark.jpg" />
  <img src="../media/windows-light.jpg" width="900" alt="DoDo for Windows with a demonstration key and servers" />
</picture>

The screenshot uses demonstration data.

## Requirements

- Windows 10 or Windows 11, 64-bit (x64).
- The installer is 53 MB.

## Download

- **Installer:** [dodo-setup-1.0.0.exe](https://github.com/Jaman003/dodo_program/releases/download/windows-v1.0.0/dodo-setup-1.0.0.exe), 53 MB.
- **Release page:** [DoDo for Windows 1.0.0 on GitHub](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.0).
- **Website guide:** [dodoproxy.app/windows](https://dodoproxy.app/windows/) (in Russian).
- **SHA-256:** `f55a0ad2d107486ec057425b769c5214018ee1c0ab29f4dc13a81bccbff41c4d`

Download DoDo only from these official links. To check the file, run this in PowerShell in the download folder:

```powershell
Get-FileHash .\dodo-setup-1.0.0.exe -Algorithm SHA256
```

The result must match the SHA-256 above.

## Install

1. Run the downloaded `dodo-setup-1.0.0.exe`.
2. Windows SmartScreen may show “Windows protected your PC”. Click **More info**, then **Run anyway**. This happens because the installer is not code-signed yet; signing comes with the Microsoft Store release.
3. Allow the installation when Windows asks. DoDo installs a VPN service and the Wintun network adapter.
4. Paste your subscription link or key on the home screen and connect.

Only skip the SmartScreen warning for an installer downloaded from the official links above.

## Features

- The same keys and subscriptions as on iPhone and Mac.
- Paste a link right on the home screen.
- crypt1 links ([protected links](crypto.md)).
- Our new Xray-based core (beta).
- Kill Switch, plus DNS and IPv6 leak protection.
- Split tunneling by program: a program can go through the VPN, bypass the VPN or be blocked.
- Server ping and “Fastest server”.
- Network settings: MTU and preferred IP.
- Tray icon, start with Windows and connect on launch.
- Automatic updates; keys and settings are kept.
- Dark and light theme.

## Not part of the Windows version

- Sharing the VPN with other devices on the local network.
- Sending a subscription to a TV.

These iPhone features are not included in DoDo for Windows.

## Not yet available, and what is coming

Links that open DoDo, such as `dodoapp://…`, do not open the Windows app yet. Copy the subscription link or key and paste it on the home screen instead. More about these links: [deep links](deep-links.md).

In the works for Windows:

- links that open DoDo;
- a subscription moving to a backup address;
- ping settings and sorting;
- then the Microsoft Store release, with a code-signed installer.

## Updates

DoDo offers to install new test versions by itself. Keys and settings are kept when you update. Changes are listed in the [release history](updates-feedback.md) and on the [GitHub release page](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.0).

## Uninstall

Open **Settings → Apps**, find **DoDo** and choose **Uninstall**. Your keys and settings stay in `%APPDATA%\DoDo`. To remove them as well, delete that folder after uninstalling. It contains your keys, so do not share its contents.

## Help

When you report a problem, include your Windows version (10 or 11), the DoDo version (1.0.0) and the steps that led to it. Never post subscription links, keys or crypt1 links.

[Feedback](https://dodoproxy.app/feedback/) · [Telegram community](https://t.me/dododeveloper) · [How to report a bug](updates-feedback.md) · [Website guide](https://dodoproxy.app/windows/) · [GitHub release](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.0)
