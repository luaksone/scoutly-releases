# Scoutly

[![Windows](https://img.shields.io/badge/Windows-1.12.42-0078D4?logo=windows11&logoColor=white)](https://github.com/luaksone/scoutly-releases/releases/latest)
[![Android](https://img.shields.io/badge/Android-1.4.42-3DDC84?logo=android&logoColor=white)](https://github.com/luaksone/scoutly-releases/releases/latest)
[![License](https://img.shields.io/badge/License-Freeware-4B5563)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/luaksone/scoutly-releases?label=Latest%20release&color=675CFF)](https://github.com/luaksone/scoutly-releases/releases/latest)

Scoutly is a local-first website monitor and price tracker for Windows and Android. It watches product pages and other web content, keeps a history of observed values, and alerts you when something changes.

This repository contains the official compiled releases. The application source code is not distributed here.

New to Scoutly? See the [getting-started guide](GETTING_STARTED.md) ([suomeksi](GETTING_STARTED_FI.md)) for creating a monitor and configuring ntfy notifications and encrypted Supabase synchronization.

## Latest package update

This release reads prices from more shops, lets you show Scoutly the price on Android, and makes sync lighter and both apps smoother. See the [full release notes](https://github.com/luaksone/scoutly-releases/releases/tag/v1.12.42). Both apps offer this release as an in-app update from 1.12.41 / 1.4.41.

- **Android:** when Scoutly cannot read a price, the editor says what went wrong and opens the shop's page inside the app: tap the price, and Scoutly uses that spot for its checks. Taps show at once, deleted alerts can be brought back, and notifications of several monitors are grouped. At the first start, repeated identical checks are removed from the phone's history once; price changes and charts stay the same. The APK uses version code 57 and the existing upgrade-compatible signing certificate.
- **Windows:** monitors open at once, unsaved edits are never dropped silently, checks that failed because the connection was down are tried again soon, and one damaged record no longer stops the app from opening.
- **Both:** member, business, VAT-free, crossed-out and related products' prices are no longer taken for the product's price; failed checks say what to do next; editing a monitor on one device no longer brings back an old price on another.

**Supabase users:** no SQL change; the 1.12.34 SQL is current. If you have not run it yet, run [the complete Free Plan SQL upgrade](https://github.com/luaksone/scoutly-releases/releases/download/v1.12.42/Scoutly-Supabase-Free-Plan-1.12.42.sql) once in the existing project's SQL Editor: it adds step-by-step clearing for workspace deletion and pairing resets. Restarting the apps and pairing again are not needed, and apps from 1.12.25 / 1.4.25 keep working with it. [The SQL bundle and setup guide](https://github.com/luaksone/scoutly-releases/releases/download/v1.12.42/Scoutly-Supabase-1.12.42.zip) includes usage queries.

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
| Windows | [Installer](https://github.com/luaksone/scoutly-releases/releases/download/v1.12.42/Scoutly-Setup-1.12.42-x64.exe) | 1.12.42 |
| Windows | [Portable application](https://github.com/luaksone/scoutly-releases/releases/download/v1.12.42/Scoutly-Portable-1.12.42-x64.exe) | 1.12.42 |
| Android | [APK](https://github.com/luaksone/scoutly-releases/releases/download/v1.12.42/Scoutly-Mobile-1.4.42-release.apk) | 1.4.42 |

The Windows installer adds Scoutly to the system normally. The portable build can be run without installation. Android may require permission to install applications from the browser or file manager used to open the APK.

## Data and privacy

Scoutly stores monitoring data locally. Network requests are made to the pages you choose to monitor and, when configured, to the location of your encrypted synchronization file. Scoutly does not require an account.

Website owners may restrict automated requests. You are responsible for configuring reasonable check intervals and using Scoutly in accordance with the terms and applicable rules of each website.

## Verifying downloads

SHA-256 hashes for the current packages are listed in [SHA256SUMS.txt](SHA256SUMS.txt).

On Windows, a downloaded file can be checked with PowerShell:

```powershell
Get-FileHash .\Scoutly-Setup-1.12.42-x64.exe -Algorithm SHA256
```

Compare the reported hash with the corresponding entry in `SHA256SUMS.txt`. Versions 1.12.18 / 1.4.19 also verify future releases against the publisher key embedded in the app and [signed release manifest](scoutly-release-manifest.json).

## License

Scoutly is distributed as freeware under the [Scoutly End User License Agreement](LICENSE). The agreement permits use of the compiled application and restricts reverse engineering, modification, and redistribution.
