<!--
SPDX-FileCopyrightText: 2026 Christopher Anders
SPDX-License-Identifier: GPL-2.0-or-later
-->

<p align="center">
  <img src="https://raw.githubusercontent.com/netmorph-app/.github/main/profile/banner.png" alt="netmorph" width="720">
</p>

<h3 align="center">Network profiles switched in one click</h3>

<p align="center">
  <a href="https://buymeacoffee.com/greenlander"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black" alt="Buy me a coffee"></a>
  <img src="https://img.shields.io/badge/license-GPL--2.0--or--later-blue" alt="License: GPL-2.0-or-later">
  <img src="https://img.shields.io/badge/status-early%20development-orange" alt="Status: early development">
</p>

## About netmorph

netmorph is an open-source network profile switcher for Windows 11. It keeps the network settings of each place in a profile: IP addresses, DNS, Wi-Fi, network drives, printer, proxy and more. One click in the tray, a command or a condition activates a profile, and another one switches everything back, for example to DHCP.

## Get netmorph

| Platform | Download | Repository |
|---|---|---|
| Windows 11 24H2 or later, x64 | ![First release: coming](https://img.shields.io/badge/first%20release-coming-0078D4)<br>[![GitHub releases](https://img.shields.io/badge/GitHub-releases-181717?logo=github&logoColor=white)](https://github.com/netmorph-app/netmorph/releases) | [netmorph-app/netmorph](https://github.com/netmorph-app/netmorph) |

## Highlights

- **One click per network:** profiles in a tree, with subprofiles that set the LAN and the Wi-Fi adapter at once, activated from the tray, the main window, the command line or a shortcut
- **Every network setting:** IPv4 and IPv6, DNS, routes, driver properties, MAC address, network category and hosts file
- **Wi-Fi:** scan with signal, channel and security, Windows profiles, quick connect from the tray
- **Workplace:** network drives, default printer, proxy, scripts and programs
- **Automatic activation:** conditions on adapters, Wi-Fi, gateway, VPN, ping or time, even before sign-in
- **Tools:** adapter details, a console for `ping`, `tracert` and others, and a network scanner
- **Safe by design:** the app runs without administrator rights, a service makes the system changes, and what netmorph did not create stays untouched
- **Private:** no account, no telemetry; passwords never leave the Windows Credential Manager
- **Open source:** GPL-2.0-or-later, written in Rust

## Projects

| Project | What it is |
|---|---|
| **[netmorph](https://github.com/netmorph-app/netmorph)** | The app, the command line and the service: Rust with GPUI for the user interface and the `windows` crate for the system. Its README lists the features and the installation, its docs the architecture and the development setup. |

## Community & support

- **Issues and ideas:** in the [issues](https://github.com/netmorph-app/netmorph/issues) of the app
- **Buy me a coffee:** [buymeacoffee.com/greenlander](https://buymeacoffee.com/greenlander)

<sub>netmorph is not affiliated with Microsoft.</sub>
