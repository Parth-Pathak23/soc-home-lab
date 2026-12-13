# SOC Home Lab: Wazuh, NetAlertX, Grafana and AI Analysis

## Overview
A virtual security-monitoring lab built entirely in VirtualBox. A Windows endpoint sends security and file-integrity events to a Wazuh server, NetAlertX tracks devices on the network, Grafana shows both on one dashboard, and an AI agent summarises file-integrity alerts. I'm building it to learn SOC analyst skills hands-on.

Based on [The Social Dork's guide](https://www.youtube.com/watch?v=OqQLKnHtWy0). I'm adapting it, and the changes are listed below.

## Architecture
Diagram coming once the base build works.

| VM | Role | Address |
|---|---|---|
| Ubuntu Server 24.04 | Wazuh manager, indexer, NetAlertX, AI helper | 192.168.0.50 |
| Windows 11 | Wazuh agent, Grafana | 192.168.0.40 |
| Kali Linux | Attacker for detection exercises | TBD |

## Technologies Used
- VirtualBox 7.2 (NAT Network)
- Wazuh 4.14
- NetAlertX
- Grafana
- Ubuntu Server 24.04, Windows 11, Kali Linux

## Changes From the Original Guide
- Uses an isolated VirtualBox NAT Network instead of bridged networking, so scans never touch my home network.
- Pins Wazuh to 4.14, because version 5 changes the architecture the guide relies on.
- Runs all three machines on a single 16 GB host, so VM memory is tight.

## Progress Log
- 13 Dec 2026: VirtualBox, lab network, and Ubuntu VM created.

## What I Learned
Added as I go.

## What I'd Improve
Added as I go.
