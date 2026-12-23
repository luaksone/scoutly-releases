# Scoutly

[![Windows](https://img.shields.io/badge/Windows-1.12.49-0078D4?logo=windows11&logoColor=white)](https://github.com/luaksone/scoutly-releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-1.4.49-3DDC84?logo=android&logoColor=white)](https://github.com/luaksone/scoutly-releases/releases/latest)
[![License](https://img.shields.io/badge/License-Freeware-4B5563)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/luaksone/scoutly-releases?label=Latest%20release&color=675CFF)](https://github.com/luaksone/scoutly-releases/releases/latest)

Scoutly is a local-first website monitor and price tracker for Windows and Android. It watches product pages and other web content, keeps a history of observed values, and alerts you when something changes.

This repository contains the official compiled releases. The application source code is not distributed here.

New to Scoutly? See the [getting-started guide](GETTING_STARTED.md) ([suomeksi](GETTING_STARTED_FI.md)) for creating a monitor and configuring ntfy notifications and encrypted Supabase synchronization.

## Latest package update

Every page of both apps now shares one look, shop pages are read much faster, and more prices are read right. See the [full release notes](https://github.com/luaksone/scoutly-releases/releases/tag/v1.12.49).

- Update Scoutly on both your PC and your phone, because either one can run a check. On some shop pages in Finnish, Swedish, Norwegian, Danish or German, Scoutly read the old price instead of the current one: 249 from "Norm. 249 € Nyt 199 €". If that happened to one of your monitors, its next check reports a price change although the shop has not changed its price.
- On Android, hold a monitor or an alert to see its actions. The three-dot button on the rows is gone. In Alerts, you can also swipe right to snooze. A new monitor uses the page's own currency until you choose one. The APK uses version code 64 and keeps the existing signing certificate.
- On Windows, reading a shop page holds up the window for much less time, and the splash screen follows your theme and language. The components that read web pages have been updated, because the earlier versions had known security weaknesses.
- If you're upgrading from **Scoutly for Windows 1.12.42 or earlier**, export your data first if you need every check. The history upgrade removes repeated older checks, keeps price changes and prevents earlier versions from opening the upgraded data.

The **Supabase SQL** is unchanged since 1.12.34. If you have already run it, no action is needed. Otherwise, run [the complete Free Plan SQL upgrade](https://github.com/luaksone/scoutly-releases/releases/download/v1.12.49/Scoutly-Supabase-Free-Plan-1.12.49.sql) once in the existing project's SQL Editor to enable incremental clearing for workspace deletion and pairing resets. You can keep your current pairing. The [SQL bundle and setup guide](https://github.com/luaksone/scoutly-releases/releases/download/v1.12.49/Scoutly-Supabase-1.12.49.zip) includes usage queries.

## What Scoutly does

Scoutly can be used to:

- monitor product prices and stock availability;
- track numeric values or selected content on a web page;
- retain a history of observations and display hourly, daily, or monthly changes over time;
- compare related listings from different websites;
- notify you when a monitored value changes;
- use the same encrypted workspace on Windows and Android.

Price monitoring distinguishes a product's main price from unit prices such as price per item, kilogram, or litre. Scoutly also filters page elements such as cart totals and unrelated promotional values that should not become the monitored price.

## Desktop and mobile applications

Both applications can create and manage price monitors, run checks independently, and review synchronized history. Android can discover a product price directly from its page URL without requiring a desktop browser or a CSS selector.

The Windows application also provides listing comparison, correction, and advanced site-training tools. Android provides manual and background checks, system notifications, and hourly, daily, and monthly charts. An encrypted synchronization file can share monitor and alert data between devices without requiring a Scoutly account or hosted Scoutly service.

## Downloads

| Platform | Package | Version |
| --- | --- | --- |
| Windows | [Installer](https://github.com/luaksone/scoutly-releases/releases/download/v1.12.49/Scoutly-Setup-1.12.49-x64.exe) | 1.12.49 |
| Windows | [Portable application](https://github.com/luaksone/scoutly-releases/releases/download/v1.12.49/Scoutly-Portable-1.12.49-x64.exe) | 1.12.49 |
| Android | [APK](https://github.com/luaksone/scoutly-releases/releases/download/v1.12.49/Scoutly-Mobile-1.4.49-release.apk) | 1.4.49 |

The Windows installer adds Scoutly to the system normally. The portable build can be run without installation. Android may require permission to install applications from the browser or file manager used to open the APK.

## Data and privacy

Scoutly stores monitoring data locally. Network requests are made to the pages you choose to monitor and, when configured, to the location of your encrypted synchronization file. Scoutly does not require an account.

Website owners may restrict automated requests. You are responsible for configuring reasonable check intervals and using Scoutly in accordance with the terms and applicable rules of each website.

## Verifying downloads

SHA-256 hashes for the current packages are listed in [SHA256SUMS.txt](SHA256SUMS.txt).

On Windows, a downloaded file can be checked with PowerShell:

```powershell
Get-FileHash .\Scoutly-Setup-1.12.49-x64.exe -Algorithm SHA256
```

Compare the reported hash with the corresponding entry in `SHA256SUMS.txt`. Versions 1.12.18 / 1.4.19 also verify future releases against the publisher key embedded in the app and [signed release manifest](scoutly-release-manifest.json).

## License

Scoutly is distributed as freeware under the [Scoutly End User License Agreement](LICENSE). The agreement permits use of the compiled application and restricts reverse engineering, modification, and redistribution.
