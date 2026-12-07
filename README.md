<div align="center">

<img src="docs/logo.png" alt="NIGHT ROOT" width="112" />

# NIGHT ROOT

A desktop workspace for the Kali Linux terminal, for Kali Linux and Windows.

English | [العربية](README.ar.md)

[![Release](https://img.shields.io/github/v/release/amor1r00/night-root-releases?include_prereleases&label=release&color=2fd3a5)](https://github.com/amor1r00/night-root-releases/releases)
[![Platforms](https://img.shields.io/badge/platforms-Kali%20Linux%20%7C%20Windows-1f2328)](#installation)
[![Downloads](https://img.shields.io/github/downloads/amor1r00/night-root-releases/total?color=1f2328)](https://github.com/amor1r00/night-root-releases/releases)

<img src="docs/screenshots/en-main.png" alt="NIGHT ROOT main workspace" width="100%" />

</div>

## Overview

NIGHT ROOT places a real Kali Linux terminal next to a curated, documented library of security tools. Each command comes with a plain explanation of what it does and of every option it uses. Selecting a command inserts it into the terminal for review; nothing runs until you press Enter.

The application is available in two editions built from the same code base:

| Edition | Package | How it runs |
| --- | --- | --- |
| Kali Linux | `.deb` and `AppImage` | Directly on Kali Linux, using your own shell. |
| Windows 10 and 11 | `x64-setup.exe` | On an official Kali Linux system that the application installs and manages on WSL 2. |

The terminal, tools and files are Kali in both editions. On Windows, the application installs its own private copy of Kali Linux, kept separate from any other WSL distributions, so no virtual machine or separate Kali window is needed.

## Features

### Terminal

- A real Kali terminal with multiple tabs, the standard zsh shell and the familiar Kali prompt.
- Commands are inserted for review and never executed on their own.
- Terminal sessions keep running in the background while you switch tabs.
- Organized output: one button turns a session's output into cards per command, with structured results for tools such as Nmap, Gobuster, ffuf, Hydra, Hashcat and John the Ripper, and exports them as a Markdown report.

### Command library

- 57 tools and 404 ready-made commands across seven groups: network scanning, passwords, web discovery, exploitation, networking, wireless and system basics.
- Every command and option is explained, with a target field that fills commands in automatically.
- Each tool shows its official Kali icon.

### Building and understanding commands

- Command builder: select options from a list and the full command is assembled for you.
- Command explainer: paste any command to see each part explained.
- Search across all commands by task, tool or option, in English or Arabic.

### Learning

- A learning page for each tool: what it does, when to use it, examples with real output, and common mistakes.
- Eight ready-made recipes that walk through common tasks step by step, from host discovery to hash cracking.

### Workspace

- Favorites, custom commands, custom tools and custom recipes.
- A file explorer and text editor that open the Kali file system directly.
- Quick file search by name, in the open folder or across the whole system.
- Most-used and recently used commands, resizable panels, list or grid layouts, and adjustable density.

### Personalization

- Three interface languages: Arabic, English, and English with Arabic command notes.
- Eight color themes, adjustable interface scale and terminal font.

### Updates

- Built-in updates from Settings, then Updates. Every update is cryptographically signed, and the application refuses any file whose signature does not match.

## Screenshots

| Command builder | Learning pages |
| --- | --- |
| <img src="docs/screenshots/en-builder.png" alt="Command builder" /> | <img src="docs/screenshots/en-academy.png" alt="Learning page" /> |
| Command search | Kali file system |
| <img src="docs/screenshots/en-search.png" alt="Command search" /> | <img src="docs/screenshots/en-files.png" alt="File explorer" /> |

## Windows edition

On first launch, the application prepares everything itself:

1. It installs the official Kali Linux image on WSL 2 as NIGHT ROOT's own private distribution.
2. It creates your user account with the password you choose, using zsh, the standard Kali home folders and Kali's default groups.
3. It configures the system with systemd, a clean Kali PATH and no Windows drives mounted inside Kali.
4. Optionally, it installs the tools used by NIGHT ROOT, showing live download and installation progress.

If WSL itself is missing, the application installs it with your permission and offers to restart the computer. Common problems, such as disabled virtualization, an interrupted download, insufficient disk space or an outdated WSL version, are explained in plain language, and an interrupted setup resumes where it stopped.

<img src="docs/screenshots/en-setup.png" alt="Windows setup" width="100%" />

Notes on the Windows edition:

- Password cracking with hashcat can use NVIDIA graphics cards through WSL 2 (CUDA).
- Wireless tools that require monitor mode, such as wifite, kismet and reaver, are not available on Windows, because WSL 2 has no direct access to Wi-Fi adapters. They remain fully available in the Kali Linux edition.

## Installation

Download the files for your system from the [Releases](https://github.com/amor1r00/night-root-releases/releases) page.

### Kali Linux

Install the `.deb` package, which also installs its dependencies:

```bash
sudo apt install ./night-root_*_amd64.deb
```

NIGHT ROOT then appears in the applications menu. Alternatively, run the AppImage without installing:

```bash
chmod +x night-root_*.AppImage
./night-root_*.AppImage
```

### Windows

1. Download `night-root_*_x64-setup.exe` and run it.
2. Open NIGHT ROOT and follow the setup screen. Choose a Kali username and password, and keep the tools option selected.

Windows may display a SmartScreen notice because the installer is new. Select More info, then Run anyway.

### Verifying downloads

Each release includes SHA-256 checksums. On Kali Linux:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

On Windows, in PowerShell, compare the output with `SHA256SUMS-windows.txt`:

```powershell
Get-FileHash .\night-root_*_x64-setup.exe -Algorithm SHA256
```

## System requirements

| | Kali Linux | Windows |
| --- | --- | --- |
| Operating system | Kali Linux (rolling), x86-64 | Windows 10 version 2004 or later, or Windows 11, x86-64 |
| Virtualization | Not required | Must be enabled in the BIOS or UEFI settings |
| Download size | About 3 MB (`.deb`) or 106 MB (`AppImage`) | About 2 MB for the installer |
| Disk space | A few megabytes for the application | About 2 GB for Kali, about 7 GB with all tools |
| Internet | For updates | For setup and updates |

## Responsible use

NIGHT ROOT provides access to powerful security tools. Use them only on systems you own or have explicit written permission to test. Unauthorized scanning, access or interception is illegal in most countries. Each tool's learning page includes this notice.

## Release history

See [CHANGELOG.md](CHANGELOG.md) for the history of all versions, and the [Releases](https://github.com/amor1r00/night-root-releases/releases) page for full release notes.

## Feedback

Report problems or suggestions through the [Issues](https://github.com/amor1r00/night-root-releases/issues) page.

---

This repository hosts official releases only. The source code is private.

Copyright NIGHT ROOT team. All rights reserved.
