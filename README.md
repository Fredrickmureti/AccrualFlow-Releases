<p align="center">
  <img src="assets/icon.png" width="96" height="96" alt="AccrualFlow">
</p>

<h1 align="center">AccrualFlow for Windows</h1>

<p align="center">
  The AccrualFlow till and back office as a desktop app: sell, print receipts and open the cash drawer,<br>
  and keep selling when the internet is down.
</p>

<p align="center">
  <a href="#download"><b>Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#updates">Updates</a> ·
  <a href="https://github.com/Fredrickmureti/AccrualFlow-Releases/releases">All versions</a> ·
  <a href="https://accrualflow.systems">accrualflow.systems</a>
</p>

---

## Download

### Test version: 1.1.1-beta.10

Released 2026-12-27 · [What's new](https://github.com/Fredrickmureti/AccrualFlow-Releases/releases/tag/v1.1.1-beta.10)

| Download | What it is |
| --- | --- |
| **[Download AccrualFlow 1.1.1-beta.10 for Windows](https://github.com/Fredrickmureti/AccrualFlow-Releases/releases/download/v1.1.1-beta.10/AccrualFlow-Setup-1.1.1-beta.10-x64.exe)** | Setup program, 125 MB. Recommended: installs the app and keeps it up to date. |
| [Portable version](https://github.com/Fredrickmureti/AccrualFlow-Releases/releases/download/v1.1.1-beta.10/AccrualFlow-Portable-1.1.1-beta.10-x64.exe) | Single file, 124 MB. Runs without installing; does not update itself. |

> Only a test version has been published so far. It is meant for trying the app out before the first general release.

You need an AccrualFlow account to sign in. The app is the same AccrualFlow you use in the browser at [accrualflow.systems](https://accrualflow.systems), with the parts a till computer needs.

## What the desktop app adds

- **Selling without internet.** Products, prices and cashiers are kept on the computer. Sales made offline are stored safely and sent by themselves when the connection returns.
- **Till hardware.** Receipt and kitchen printers (USB, network, serial), cash drawers, barcode scanners, scales and a customer screen.
- **Updates by themselves.** New versions download in the background and install when you choose, never in the middle of a sale.
- **Your data stays protected.** What is kept on the computer is encrypted.

## Requirements

| | |
| --- | --- |
| Windows | Windows 10 or 11, 64-bit |
| Disk space | About 500 MB |
| Internet | Needed to sign in and set up the till the first time, and to send sales to your account. Selling continues without it. |

## Install

1. Download the setup program from [Download](#download).
2. Open the downloaded file. If Windows shows **"Windows protected your PC"**, choose **More info**, then **Run anyway**. This appears for versions that are not yet signed with a publisher certificate.
3. Follow the steps. No administrator rights are needed when you install for your own Windows user.
4. Open **AccrualFlow** from the Start menu and sign in.

Installing a newer version over an older one keeps everything on the computer, including sales not yet sent. Uninstalling also keeps that data unless you remove it yourself.

## Updates

The installed app checks for new versions by itself and downloads them in the background. When one is ready it shows **Restart to update**; nothing is installed while a sale, payment, print or sync is in progress. Before a new version opens the data on the computer for the first time, it makes a safety copy.

The portable version does not update itself: download the new file from this page.

## The files in a release

| File | For |
| --- | --- |
| `AccrualFlow-Setup-<version>-x64.exe` | Installing the app. This is the one to download. |
| `AccrualFlow-Portable-<version>-x64.exe` | Running without installing. |
| `latest.yml`, `.blockmap` | Used by the app to find and check updates. Not for downloading by hand. |

To check a download yourself, compare its SHA-512 with the value in `latest.yml` of the same release. In PowerShell:

```powershell
[Convert]::ToBase64String([Security.Cryptography.SHA512]::Create().ComputeHash([IO.File]::ReadAllBytes("AccrualFlow-Setup-<version>-x64.exe")))
```

## Help

- Email: [support@accrualflow.systems](mailto:support@accrualflow.systems)
- Website: [accrualflow.systems](https://accrualflow.systems)

This repository only holds the installers. Please report problems by email rather than here, and never post account details or business data in a public place.

---

<sub>This page is written by the release process each time a version is published; changes made to it by hand are replaced.</sub>
