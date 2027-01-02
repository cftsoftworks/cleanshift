<div align="center">

<p>
  <img src="assets/logo.png" alt="CleanShift Icon" height="52" align="center" />&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand_dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/brand_light.png">
    <img alt="CleanShift" src="assets/brand_light.png" height="44" align="center">
  </picture>
</p>

<h3>Clean Smarter. Run Faster. — Modern Native Windows Program Uninstaller, Deep Residual Cleaner &amp; System Toolkit</h3>

<p>
  <a href="https://github.com/cftsoftworks/cleanshift/releases/latest">
    <img src="https://img.shields.io/github/v/release/cftsoftworks/cleanshift?style=flat-square&color=1DA890&label=Version" alt="Version">
  </a>
  <a href="https://github.com/cftsoftworks/cleanshift/releases">
    <img src="https://img.shields.io/github/downloads/cftsoftworks/cleanshift/total?style=flat-square&color=0ea5e9&label=Downloads" alt="Downloads">
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0284c7?style=flat-square&logo=windows&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/Engine-Native%20Rust%20%2B%20Slint-ea580c?style=flat-square&logo=rust&logoColor=white" alt="Engine">
  <img src="https://img.shields.io/badge/License-Freeware-16a34a?style=flat-square" alt="License">
  <img src="https://img.shields.io/badge/Ads%20%26%20Telemetry-None-64748b?style=flat-square" alt="No Ads or Telemetry">
</p>

<p>
  <strong>English</strong> · <a href="README.tr.md">Türkçe</a>
</p>

</div>

---

**CleanShift** is a fast, lightweight, ad-free native Windows desktop application built with **Rust** and **Slint** for complete program removal, deep file & registry residual cleaning, software health analysis, browser extension management, and everyday Windows maintenance.

Designed with zero Electron or WebView overhead, CleanShift launches instantly using smart incremental caching and uses native Win32 system APIs for precision and reliability.

## Screenshots

| Main Window (Light Theme) | Main Window (Dark Theme) |
| :---: | :---: |
| ![Main Window Light](docs/screenshots/main-light.png) | ![Main Window Dark](docs/screenshots/main-dark.png) |

| Built-in 10-Tool Toolbox | Software Health & Residual Cleaner |
| :---: | :---: |
| ![Toolbox](docs/screenshots/toolbox.png) | ![Software Health](docs/screenshots/health.png) |

---

## Key Features

### Smart & Force Uninstaller
- **Instant Startup with Incremental Caching:** Caches the installed programs catalog locally and checks only for additions, updates, or removals on subsequent launches.
- **Complete App Discovery:** Scans 64-bit, 32-bit, per-user, and Microsoft Store (UWP / MSIX) applications in parallel, automatically identifying installer types (MSI, Inno Setup, NSIS, WiX Burn, InstallShield, Squirrel, MSIX) and broken/orphaned entries.
- **Process-Tree Aware Removal:** Applies silent/quiet flags where supported and tracks child uninstaller processes so leftover scanning begins only after uninstallation truly finishes.
- **Force Uninstall:** Cleanly removes stubborn, portable, or broken programs whose built-in uninstaller is missing or unresponsive — terminating locked processes, removing associated Windows services, deleting installation folders, and scrubbing registry traces.
- **Batch Uninstalling:** Select multiple applications at once and remove them in a single guided workflow.

### Deep Residual Scanner & Safety Protections
- **Comprehensive Leftover Detection:** Scans `AppData\Roaming`, `Local`, `LocalLow`, `ProgramData`, `Temp`, `Prefetch`, shortcuts (`.lnk`), startup entries, scheduled tasks, firewall rules, context menus, and 12+ registry paths, displaying items in a selectable tree.
- **System Restore Point:** Optional one-click Windows System Restore Point creation before uninstalling.
- **Automatic Registry Backups (`.reg`):** Exports deleted registry keys as UTF-16 `.reg` files that can be restored anytime from **Settings → History & Backups**.
- **Reboot-Safe Locked File Deletion:** Safely queues locked files via Windows pending rename operations to delete automatically on the next restart.
- **Strict System Root Guards:** Protects critical Windows paths (`C:\Windows`, `Program Files`, `Users`, etc.) and skips NTFS Junctions / Symlinks during deletion.

### Built-in Toolbox (10 Utilities)

| Tool | Description |
| :--- | :--- |
| **Install Monitor** | Captures a system snapshot before and after installing software to log all added folders and registry keys. |
| **Software Updater** | Scans outdated desktop programs via Windows Package Manager (`winget`) and updates them with one click. |
| **Software Health** | Analyzes crash dumps, old temp files, leftover installers, broken uninstall entries, annoying notifications, high-permission browser extensions, and outdated apps with per-item detail inspection and selective fixing. |
| **Browser Extensions** | Inspects and removes extensions across Chrome, Edge, Brave, Opera, Opera GX, Vivaldi, and Firefox while highlighting high-permission add-ons. |
| **Stubborn Program Remover** | Detects and purges orphaned or broken uninstall entries directly. |
| **File Shredder** | Permanently destroys sensitive files and folders using 1-pass, 3-pass (DoD 5220.22-M), or 7-pass overwriting. |
| **Software Relocator** | Moves large installed programs to another drive and creates a transparent NTFS Junction so apps keep working seamlessly. |
| **Bloatware Remover** | Identifies preinstalled Windows / OEM Store apps and removes selected ones in bulk. |
| **Uninstall Windows Updates** | Lists installed Windows KB updates and lets you uninstall problematic ones. |
| **Startup Manager** | Enables, disables, or removes Windows startup entries (`Run` keys & Startup folders) with native `StartupApproved` support. |

### Windows 11 Integration & Built-in Auto-Updates
- **Explorer Right-Click Context Menu:** Optional *"Uninstall with CleanShift"* and *"Force Uninstall with CleanShift"* entries on desktop shortcuts (`.lnk`), executables (`.exe`), and folders.
- **Built-in GitHub Update Checker:** Automatically checks for new releases in the background, pre-downloads updates, shows an **Install Now** bar when ready, and seamlessly upgrades & relaunches both **Installed** and **Portable** editions.
- **Modern Native Experience:** Instant Light & Dark themes, **English** and **Turkish** UI, Windows 11 rounded DWM corners, native Taskbar progress indicator, persistent window size/position memory, single-instance protection, and an optional **Skip UAC Prompt** mode via Windows Task Scheduler.

---

## Download & Installation

Download the latest version from the [**Releases**](https://github.com/cftsoftworks/cleanshift/releases/latest) page:

| Package | Description |
| :--- | :--- |
| **`cleanshift-<version>-windows-x64.exe`** | **Windows Installer *(Recommended)*** — Guided setup in English & Turkish with Start Menu shortcuts, optional Desktop icon, and Explorer right-click integration. |
| **`cleanshift-<version>-windows-x64.zip`** | **Portable Edition** — Extract anywhere and run `CleanShift.exe` directly without installation. |

> **Note on Windows SmartScreen:** Because CleanShift is an independent freeware project signed with a local CFTools certificate rather than a commercial EV certificate, Windows SmartScreen may show a warning on first launch. Click **More info → Run anyway**, or optionally install the included `CFToolsSecurity.cer` certificate during setup.

---

## Localization

CleanShift includes built-in **English** (`locale/en.json`) and **Turkish** (`locale/tr.json`) dictionaries with automatic System Default detection and instant switching from **Settings → General**.

You can customize UI strings or add your own translation edits directly inside the `locale/` folder next to `CleanShift.exe` without reinstalling.

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit / x64)
- **Privileges:** Administrator rights (required for uninstalling system apps, removing services, cleaning `HKLM` registry keys, and creating system restore points)

---

## Feedback & Bug Reports

Found a bug or have a feature suggestion? Open an issue on the [**Issues**](https://github.com/cftsoftworks/cleanshift/issues) tab with your Windows version and steps to reproduce.

---

## About

- **Part of:** Completely Free Tools (CFT)
- **Author:** Osman ERGİN
- **License:** 100% Freeware — No ads, no subscriptions, no telemetry.
