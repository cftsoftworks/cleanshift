<div align="center">
  <img src="logo.png" alt="CleanShift Logo" width="88" />
  <h1>CleanShift</h1>
  <p><strong>Clean Smarter. Run Faster.</strong></p>
  <p>
    A fast, lightweight, ad-free native Windows program uninstaller, deep residual cleaner, and software maintenance suite — built for performance and precision.
  </p>

  <p>
    <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-1DA890?style=flat-square&logo=windows" />
    <img alt="License" src="https://img.shields.io/badge/License-Freeware-10B981?style=flat-square" />
    <img alt="Version" src="https://img.shields.io/badge/Latest-v0.9.8-0EA5E9?style=flat-square" />
    <img alt="No Bloat" src="https://img.shields.io/badge/Ads%20%26%20Telemetry-None-64748B?style=flat-square" />
  </p>
</div>

---

## Overview

**CleanShift** goes beyond the standard Windows uninstaller. It cleanly removes desktop programs and Microsoft Store (UWP / MSIX) apps, tracks child uninstaller processes until completion, and hunts down leftover files, folders, shortcuts, scheduled tasks, and registry entries that ordinary uninstallers leave behind.

Designed as a pure native desktop application with zero WebView or Electron overhead, CleanShift launches instantly and stays light on memory and CPU.

---

## Key Features

### Smart Uninstaller & Deep Residual Cleaner
- **Fast Program Discovery:** Scans 64-bit, 32-bit, per-user, and Microsoft Store (UWP / MSIX) apps in parallel, automatically identifying installer types (MSI, Inno Setup, NSIS, WiX Burn, InstallShield, Squirrel, MSIX) and broken/orphaned entries.
- **Process-Tree Aware Uninstalling:** Automatically applies quiet/silent arguments where supported and monitors child uninstaller processes so leftover scanning begins only after uninstallation truly finishes.
- **Force Uninstall:** Cleanly removes stubborn or broken applications whose built-in uninstaller is missing or unresponsive — terminating locked processes, removing related services, deleting installation folders, and scrubbing registry traces.
- **Deep Leftover Scanner:** Scans across user profiles (`AppData\Roaming`, `Local`, `LocalLow`, `Programs`), `ProgramData`, `Temp`, `Prefetch`, shortcuts (`.lnk`), scheduled tasks, firewall rules, context menu entries, and 12+ registry locations, presenting results in a clear, selectable tree.
- **Batch Uninstalling:** Select multiple programs at once and remove them in a single streamlined workflow.

### Built-in Safety Protections
- **System Restore Point:** Optional one-click Windows System Restore Point creation before uninstalling.
- **Automatic Registry Backups (`.reg`):** Automatically exports deleted registry keys as UTF-16 `.reg` backups that can be restored directly from **Settings → History & Backups**.
- **Reboot-Safe Locked File Removal:** Schedules locked files for safe deletion on the next Windows restart.
- **Strict System Root Guards:** Protects critical Windows directories (`C:\Windows`, `Program Files`, `Users`, etc.) and skips NTFS Junctions / Symlinks during deletion.

---

## Toolbox (10 Built-in Utilities)

| Tool | Description |
| :--- | :--- |
| **Install Monitor** | Captures a system snapshot before and after installing software to log all added directories and registry keys. |
| **Software Updater** | Checks for outdated applications via Windows Package Manager (`winget`) and updates them with one click. |
| **Software Health** | Scans crash dumps, old temporary files, leftover setup files, broken uninstall entries, notification sources, and risky extensions with per-item detail inspection and selective fixing. |
| **Browser Extensions** | Lists and removes extensions across Chrome, Edge, Brave, Opera, Opera GX, Vivaldi, and Firefox while highlighting high-permission add-ons. |
| **Stubborn Program Remover** | Detects and purges orphaned or broken uninstall entries directly. |
| **File Shredder** | Permanently destroys sensitive files and folders using 1-pass, 3-pass (DoD 5220.22-M), or 7-pass overwriting. |
| **Software Relocator** | Moves large installed programs to another drive and creates a transparent NTFS Junction so apps continue working seamlessly. |
| **Bloatware Remover** | Identifies preinstalled Windows / OEM Store apps and removes selected ones in bulk. |
| **Uninstall Windows Updates** | Lists installed Windows KB updates and lets you uninstall problematic ones. |
| **Startup Manager** | Enables, disables, or removes Windows startup programs (`Run` keys and Startup folders) with native `StartupApproved` support. |

---

## Modern Native Desktop Experience

- **Light & Dark Themes:** Instant theme switching with a clean emerald accent palette.
- **Multi-Language Support:** Built-in **English** and **Turkish** UI with instant switching (or automatic System Default detection).
- **Windows 11 Integration:** Rounded DWM window corners, native Windows 11 Taskbar progress indicator during operations, single-instance protection, persistent window size/position memory, and an optional **Skip UAC Prompt** mode via Windows Task Scheduler.

---

## Download & Installation

Download the latest release from the [**Releases**](../../releases) page:

### Option 1: Windows Installer *(Recommended)*
1. Download `cleanshift-<version>-windows-x64.exe`.
2. Run the installer and follow the setup wizard (available in English and Turkish).
3. Launch **CleanShift** from the Start Menu or Desktop shortcut.

### Option 2: Portable Edition
1. Download and extract the portable archive (`CleanShift.exe` + `locale/`).
2. Run `CleanShift.exe` directly — no installation required.

> **Note on Windows SmartScreen:** Because CleanShift is an independent freeware project signed with a local CFTools certificate rather than a paid EV certificate, Windows SmartScreen may show a warning on first launch. You can click **More info → Run anyway**, or optionally install the included `CFToolsSecurity.cer` certificate during setup.

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit / x64)
- **Privileges:** Administrator rights (required for uninstalling system apps, removing services, cleaning `HKLM` registry keys, and creating restore points)

---

## Feedback & Bug Reports

Found a bug or have a feature suggestion? Please open an issue on the [**Issues**](../../issues) tab with your Windows version and steps to reproduce.

---

## About

- **Part of:** Completely Free Tools (CFT)
- **Author:** Osman ERGİN
- **Availability:** 100% Free — No ads, no subscriptions, no telemetry.
