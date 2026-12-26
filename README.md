<div align="center">

<img src="docs/logo.png" alt="OWL ROOT" width="112" />

# OWL ROOT

A desktop workspace for the Kali Linux terminal, for Kali Linux and Windows. By the NIGHT ROOT team.

**Documentation: [owl-root.github.io](https://owl-root.github.io/)**

English | [العربية](README.ar.md)

[![Release](https://img.shields.io/github/v/release/amor1r00/night-root-releases?include_prereleases&label=release&color=f5a51d)](https://github.com/amor1r00/night-root-releases/releases)
[![Platforms](https://img.shields.io/badge/platforms-Kali%20Linux%20%7C%20Windows-1f2328)](#installation)
[![Downloads](https://img.shields.io/github/downloads/amor1r00/night-root-releases/total?color=1f2328)](https://github.com/amor1r00/night-root-releases/releases)

<img src="docs/screenshots/en-main.png" alt="OWL ROOT main workspace" width="100%" />

</div>

## Overview

OWL ROOT places a real Kali Linux terminal next to a documented library of security tools. Every command explains what it does and what each option means. A command you choose is inserted into the terminal for review, and it runs only when you press Enter.

| Edition | Package | How it runs |
| --- | --- | --- |
| Kali Linux | `.deb` and `AppImage` | Directly on Kali Linux, with your own shell |
| Windows 10 and 11 | `x64-setup.exe` | On an official Kali Linux system that the application installs and manages on WSL 2 |

The application is in beta. It was called NIGHT ROOT in its first versions, and the packages for Kali keep that name.

## Features

- Terminal: a real Kali shell with tabs and split panes. Organized output turns results from tools such as Nmap, Gobuster and Hydra into cards, and exports them as a report.
- Command library: 112 tools and 540 commands with explanations in English and Arabic, a command builder, and an explainer for any command you paste.
- Learning: a page for every tool with examples and common mistakes, and ready-made recipes for common tasks.
- Smart automation: strategies that run inside the scope you define. The scope is checked before every step, and a step outside it is blocked; only a strategy you wrote yourself may go outside it, after you approve that step. Intrusive steps ask first, and an audit log records each decision.
- AI, optional: an assistant that uses your own provider key, and a connection for AI applications on your computer through MCP. Both are off until you set them up.
- Content packs: add tools, recipes and themes from a reviewed store or from a file. A pack is data only, and every command is shown before installing.
- Workspace: Kali's files and graphical applications, a text editor, a built-in browser, favorites, and your own tools and recipes.
- Appearance: twelve themes, terminal colour schemes and fonts, and an interface in English or Arabic.

| Smart automation | Recipes |
| --- | --- |
| <img src="docs/screenshots/en-automation.png" alt="Smart automation" /> | <img src="docs/screenshots/en-recipes.png" alt="Recipes" /> |

<img src="docs/screenshots/en-academy.png" alt="Learning page" width="100%" />

## Installation

Download the files for your system from the [latest release](https://github.com/amor1r00/night-root-releases/releases).

### Kali Linux

```bash
sudo apt install ./night-root_*_amd64.deb
```

Or run the AppImage without installing:

```bash
chmod +x night-root_*.AppImage
./night-root_*.AppImage
```

### Windows

1. Run `OWL-ROOT_*_x64-setup.exe`. It installs for all accounts and asks for administrator approval.
2. Open OWL ROOT and follow the setup screen. It installs WSL if it is missing, then a private copy of Kali, separate from any other WSL distribution.

Windows may show a SmartScreen notice, because the installer has no publisher certificate that Windows recognizes. Check the file first, as described below. Then select More info and Run anyway.

Wireless tools that need monitor mode do not work on Windows, because WSL 2 has no direct access to Wi-Fi adapters. They work in the Kali edition.

### Verifying downloads

On Kali Linux:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

On Windows, compare the result with `SHA256SUMS-windows.txt`:

```powershell
Get-FileHash .\OWL-ROOT_*_x64-setup.exe -Algorithm SHA256
```

Updates inside the application are signed, and it refuses a file whose signature does not match.

## System requirements

| | Kali Linux | Windows |
| --- | --- | --- |
| Operating system | Kali Linux (rolling), x86-64 | Windows 10 version 2004 or later, or Windows 11, x86-64 |
| Virtualization | Not required | Enabled in the BIOS or UEFI settings |
| Download | About 7 MB (`.deb`) or 110 MB (`AppImage`) | About 5 MB, then Kali during setup |
| Free disk space | About 120 MB | About 16 GB with all tools, or 4 GB without them |

## Responsible use

Use OWL ROOT only on systems you own or have written permission to test. Unauthorized scanning or access is illegal in most countries.

## More

- [Changelog](CHANGELOG.md): what changed in every version.
- [Content packs](https://github.com/amor1r00/owl-root-packs): the reviewed packs the store offers.
- [Issues](https://github.com/amor1r00/night-root-releases/issues): problems and suggestions.

This repository holds the official releases. The source code is private.

Copyright NIGHT ROOT team. All rights reserved.
