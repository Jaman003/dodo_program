# Updates and feedback

[DoDo APP](../README.md) · [Documentation](README.md)

[English](updates-feedback.md) · [Русский](updates-feedback.ru.md) · [فارسی](updates-feedback.fa.md) · [简体中文](updates-feedback.zh-CN.md)

## Release history

The [official update history](https://dodoproxy.app/updates/) contains platform filters and search. A source change, test build, signed download and store release are different stages; availability on one platform does not establish availability on another.

| Platform | Version and date | Changes and status |
| --- | --- | --- |
| Windows | [1.0.1 (beta) · 29 November 2026](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1) | `dodoapp://` links from the browser and Telegram open DoDo and add the key; a link never turns the VPN on. A subscription moves to its new address by itself: through the provider's backup addresses, a download through the VPN or DoDo's signed move directory. When a key can't be added, DoDo explains why, with Try again and provider-support buttons; stray text around a pasted key is removed. The chosen server is kept after a refresh, and the list scrolls to it. A Ping page (test address, timeout) and sorting a key's servers by ping or by name. Provider and link routing rules apply when connecting. Version 1.0.0 updates itself. [Windows guide](windows.md) · [Website guide](https://dodoproxy.app/en/windows/). |
| Windows | [1.0.0 (beta) · 29 November 2026](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.0) | The first version of DoDo for Windows, a test version for Windows 10 and 11 (64-bit): the same keys and subscriptions as on iPhone and Mac, our new Xray-based core (beta), Kill Switch, DNS and IPv6 leak protection, split tunneling by program, server ping and “Fastest server”, tray icon and automatic updates. The installer is not code-signed yet. [Windows guide](windows.md) · [Website guide](https://dodoproxy.app/en/windows/). |
| iOS / iPadOS | [2.5.4 (127) · 26 November 2026](https://apps.apple.com/app/id6759006686) | Available on the App Store. DNS queries no longer bypass the VPN in profiles where the provider splits DNS between Russian and other sites; fixed “This profile is not supported by the core yet” for servers whose provider left some settings empty; Auto-select skips a server that is unavailable or misconfigured; XHTTP servers with extra traffic masking connect and show their ping; more Remnawave server settings (fragmentation with a packet range, mKCP and WebSocket options in links, Hysteria with multiplexing); the new Xray-based core (beta) matches Xray 26.11.9 even more closely. |
| iOS / iPadOS | [2.5.2 (124) · 25 November 2026](https://dodoproxy.app/en/updates/#ios-2-5-2-124) | Available on the App Store. A major update on our new Xray-based core (beta): the DoDo helper, the DoDo rescue channel, Kill Switch, Home Screen and Lock Screen widgets, a Control Center switch, faster ping, subscriptions that move by themselves when the provider changes the address, the new `dodoapp://add/…` link standard, sharing the VPN on the same Wi-Fi network and sending a subscription to an Android TV. Removed: VPN connected/disconnected notifications and WireGuard keys on iPhone. For iOS 15 and later; widgets and Live Activity require iOS 16.1. |
| iOS / iPadOS | [2.2.2 (113) · 12 November 2026](ios-2.2.2.md) | Available on the App Store. Full JSON env/version, HTTP GET/HEAD, Hysteria2 geodata, DNS/limited FakeDNS, FinalMask and fragmentation. |
| iOS / iPadOS | [2.2.1 · 9 November 2026](https://apps.apple.com/app/id6759006686) | Improved adding and updating keys; fixed importing some complete Xray configurations. App Store metadata checked on 11 November 2026. |
| iOS / iPadOS | [2.2.0 · 6 November 2026](https://dodoproxy.app/updates/#ios-2-2-0) | Core and connection stability improvements; key import/update, full configurations, protected links, DNS/network settings and QR/UI fixes. Requires iOS 15 or later. |
| Android | [APK 2.2.0 (2107) · 10 November 2026](https://dodoproxy.app/updates/#android-2-2-0-2107) | Compact circular controls, revised animations and cards, visible loading, QR/clipboard shortcuts, raw TCP and full-profile checks, crypt1/AGE1, fallback, network settings and consented diagnostics. |

The Android entry is a signed APK release on the website, not confirmation of a new Google Play rollout. [Download APK 2.2.0 (2107)](https://dodoproxy.app/downloads/DoDo-APP-Android-2.2.0-2107.apk). If DoDo was installed from Google Play, update through the store: signatures can differ. Do not uninstall the app or erase configurations to bypass an APK signature mismatch.

On some HUAWEI devices, dense QR codes containing protected links still may not scan. Use clipboard or manual input. Android provider stories and targeted push are not yet enabled.

An update of DoDo for Mac on the new core, with Kill Switch, is being prepared; do not infer a Mac App Store release from the iOS version. A new version of DoDo for Android is in development. DoDo for Windows is a test version downloaded from GitHub ([release page](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1) · [website guide](https://dodoproxy.app/en/windows/)); the Microsoft Store release with a code-signed installer comes later. The [compatibility page](compatibility.md) distinguishes available, partial and planned functionality. Provider registration and its console remain early access; release 2.2.1 alone does not confirm the new provider-ID reporting rollout.

## Ideas, bugs and integration requests

Use the [DoDo feedback board](https://dodoproxy.app/feedback/). Search existing posts first, filter by platform or status, and support an existing request if it describes your issue.

New submissions enter moderation and do **not** immediately appear on the public board. Publication requires your permission and a moderator's decision. The team can reply, change status or hide a post. Statuses are:

- New.
- Reviewing.
- Planned.
- In progress.
- Done.
- Closed.

These are workflow labels, not promised delivery dates. Support counts relate to browser identities, not verified unique people.

For a useful bug report, include:

1. Device model, OS version and DoDo version.
2. Exact steps and whether the issue repeats.
3. Expected and actual behavior.
4. Error code and approximate time, if available.
5. Provider name or bare domain only, if relevant.

Never submit working keys, secret access URLs, passwords, HWIDs, private keys or complete configurations. Redact screenshots and logs before sharing. The initial feedback form has no file uploads; describe the issue using demonstration data.

A key's payment, expiry, device limit or server availability is normally a question for its provider's support. Import failures, crashes and app-interface problems belong on DoDo's feedback board. Ping alone does not prove that a provider's entire connection works; see [diagnostics](diagnostics.md).

## Stay in touch

[DoDo community — @dododeveloper](https://t.me/dododeveloper) · [News — @dodoproxy](https://t.me/dodoproxy)

Source: [Update history](https://dodoproxy.app/updates/) · [Feedback board](https://dodoproxy.app/feedback/) · [App Store](https://apps.apple.com/app/id6759006686) · [DoDo for Windows on GitHub](https://github.com/Jaman003/dodo_program/releases/tag/windows-v1.0.1)
