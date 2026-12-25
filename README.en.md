<div align="center">

<img src="assets/icon.png" width="128" height="128" alt="Glaude icon" />

# Glaude

**All-round protection for your Claude environment**

Network, proxy, browser and system. Set up once, protected continuously.<br>
Secure browsing built in, with no embedded browser to install. Native and lightweight: about a 10 MB download.

[简体中文](README.md) | **English**

[![Download](https://img.shields.io/badge/Download-latest-2ea44f?style=flat&logo=apple&logoColor=white)](https://github.com/Rex-xingjl/Glaude-releases/releases/latest) [![Release](https://img.shields.io/github/v/release/Rex-xingjl/Glaude-releases?style=flat&label=version&color=D97757)](https://github.com/Rex-xingjl/Glaude-releases/releases/latest) [![Downloads](https://img.shields.io/github/downloads/Rex-xingjl/Glaude-releases/total?style=flat&label=downloads&color=blue)](https://github.com/Rex-xingjl/Glaude-releases/releases) ![macOS](https://img.shields.io/badge/macOS-14%2B-000000?style=flat&logo=apple&logoColor=white) ![Apple Silicon](https://img.shields.io/badge/Apple%20Silicon-arm64-555555?style=flat) ![Size](https://img.shields.io/badge/download-~10%20MB-8A2BE2?style=flat)

</div>

## All-round protection

Glaude lives in the macOS menu bar and guards every layer of your Claude environment that could leak:

| | Layer | What Glaude guards |
|:---:|---|---|
| 🛡️ | **Network** | A PF protection daemon blocks direct connections to protected networks, closes public IPv6 bypasses on physical interfaces, and logs every block |
| 🧭 | **Proxy** | Checks DNS, STUN port 3478 rules and egress, alerts on drift right away, and applies minimal fixes once you confirm |
| 🌐 | **Secure browser** | Isolated profiles in the browsers you already have: separate data directory, aligned time zone and language, blocked geolocation, fingerprint obfuscation; plus WebRTC / DoH leak-prevention policies for mainstream browsers |
| 💻 | **System** | Aligns time zone, region and language, and finds and cleans up local Claude credential entries |
| 🔄 | **Always on** | Live status in the menu bar; automatic re-checks and self-healing after network changes and wake from sleep; launches at login |
| 🩺 | **Check-up** | Staged checks of host, proxy, browsers and protection, listing risks and helping you fix them |

### Secure browsing, no extra browser

Glaude does not embed a browser engine. It launches the Microsoft Edge, Brave, Vivaldi or Google Chrome you already have, in an isolated profile kept fully separate from your everyday browsing data, and never modifies the browser itself. Google Chrome does not support fingerprint obfuscation; the other isolation features still apply.

### Native and lightweight

Glaude is written natively in Swift and bundles no browser or runtime, so the download is only about 10 MB. It lives quietly in the menu bar.

## Install

1. Open the [latest release](https://github.com/Rex-xingjl/Glaude-releases/releases/latest) and download `Glaude-<version>.dmg`.
2. Open the disk image and drag **Glaude** into **Applications**.
3. Launch Glaude from Applications. It stays in the menu bar.
4. During first-time setup, enter your administrator password when prompted to install the protection daemon.

If you are on 1.0.3 or earlier, download the latest disk image and replace the old app in Applications. From 1.0.4 onward, Glaude updates itself in the app.

> [!NOTE]
> The app interface is currently in Simplified Chinese. Menu names below are given in English with the Chinese label in parentheses.

## Getting started

1. Open and start your local proxy client first. Glaude recognizes FlClash, Clash Verge, Mihomo Party, ClashX, ClashX Pro, Clash Nyanpasu and custom Mihomo setups.
2. Open the Glaude main window and run **One-click setup** (一键环境配置). It covers the protection daemon, protected networks, physical-interface IPv6, proxy DNS and port 3478 rules, egress check, system environment and launch at login.
3. For secure browsing, create an isolated profile on the **Browser** (浏览器) page. Any installed Microsoft Edge, Brave, Vivaldi or Google Chrome works.
4. Use **Check-up** (体检) later to review your environment, and follow the on-screen guidance for any risks.

## Updates

Glaude checks for a new version once a day, or immediately from **Settings → Software Update** (设置 → 软件更新). Updates install only after you confirm.

## Uninstall

1. Open Glaude, go to the **Kernel** (内核) page and uninstall the daemon. This restores `/etc/pf.conf`.
2. If you installed the browser leak-prevention policy, remove it on the **Browser** (浏览器) page.
3. Quit Glaude and move it from Applications to the Trash.

Uninstall the daemon before deleting the app, so no PF rules are left on the system.

## FAQ

**Does it support Intel Macs or macOS 13 and earlier?**  
No. Glaude currently requires Apple Silicon and macOS 14 or later.

**Why does it need my administrator password?**  
The protection daemon runs as a system daemon and writes PF rules. Installing, upgrading and uninstalling it all require your approval.

**Does Glaude replace my proxy client?**  
No. Glaude works alongside your existing Clash / Mihomo client. It reads the controller and configuration, checks rules and egress, and applies minimal fixes only after you confirm.

**What if an update fails?**  
Make sure GitHub is reachable, then retry from **Settings → Software Update**. If it still fails, download the latest disk image and drag Glaude into Applications to replace the installed copy.

**Where do I report problems?**  
Open an [issue](https://github.com/Rex-xingjl/Glaude-releases/issues) with your macOS version, Glaude version and steps to reproduce.
