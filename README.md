# Blue Team Internship. ITSimplera Institute

## Week 2 Task: Firewall Deployment & Network Security with pfSense

![Internship](https://img.shields.io/badge/Internship-ITSimplera%20Institute-blue) ![Track](https://img.shields.io/badge/Track-Blue%20Team%20%2F%20SOC-blue) ![Firewall](https://img.shields.io/badge/Firewall-pfSense-red) ![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

**Author:** Duaa Bint E Adnan

---

## Table of Contents

- [Overview](#overview)
- [Week 2 — Task Brief](#week-2--task-brief)
- [What I Implemented](#what-i-implemented)
- [Challenges & Troubleshooting](#challenges--troubleshooting)
- [Tools & Technologies](#tools--technologies)
- [Skills Demonstrated](#skills-demonstrated)
- [Lessons Learned](#lessons-learned)
- [Outcome](#outcome)
- [Resources](#resources)
- [Future Improvements](#future-improvements)

---

## Overview

This repository documents my work as a Blue Team / SOC Analyst Intern at ITSimplera Institute, undertaken as part of a hands-on Security Operations Center (SOC) internship program. The goal of the internship is to build practical, industry-relevant skills in defensive cybersecurity by working directly with the tools and workflows used in real-world SOC environments.

This README covers **Week 2**, in which I deployed and configured **pfSense**, an open-source firewall platform, installed and configured **pfBlockerNG**, set up **GeoIP-based country blocking**, configured **DNSBL** for website filtering, secured administrator access to the pfSense WebGUI, and validated all firewall rules through direct testing.

---

## Week 2 — Task Brief

| Detail | Info |
|---|---|
| **Task Type** | Deployment + Configuration |
| **Role** | Blue Team Intern |
| **Objective** | Deploy and configure the pfSense firewall platform to create a secure network environment, install pfBlockerNG, configure GeoIP-based country blocking and DNSBL-based website filtering, secure administrator access to the pfSense WebGUI, and validate that all firewall rules are working as expected — building on the SIEM foundation established in Week 1. |

---

## What I Implemented

- Downloaded, verified, and built a pfSense Firewall VM in VMware Workstation Pro (4 GB RAM, 20 GB disk, dual NIC)
- Installed pfSense CE 2.8.1, assigning WAN and LAN interfaces
- Diagnosed and resolved a WAN "No Carrier" issue across multiple troubleshooting stages, ultimately switching the WAN adapter to Bridged mode
- Configured a Kali Linux client on the LAN, resolving a stale DHCP lease by assigning a static IP
- Accessed the pfSense WebGUI, completed the Setup Wizard (timezone, WAN/LAN review, new admin password)
- Installed and configured pfBlockerNG-devel, including interface bindings for inbound/outbound rules
- Registered a MaxMind license key and downloaded the GeoLite2 GeoIP database
- Created a GeoIP blocking rule to deny traffic from a selected country (Netherlands)
- Built a custom DNSBL group ("SocialBlockade") to block selected domains via the Unbound resolver
- Locked down WebGUI administrator access to a single management host using firewall aliases and ordered rules
- Cross-checked pfBlockerNG logs/reports against Diagnostics > Tables to validate rule activity
- Validated all controls (DNSBL, GeoIP, admin access) through direct testing with curl, nslookup, and browser checks

---

## Challenges & Troubleshooting

### Challenge 1 — WAN Interface "No Carrier"

The WAN interface failed to detect a connection during installation, blocking access to the Netgate servers.

- Investigated: Restarted VMware NAT/DHCP services — no change
- Investigated: Updated the guest OS profile from FreeBSD 10 to FreeBSD 14 — no change
- Investigated: Verified via `ifconfig` and `ping` that there was genuinely no route to host
- Investigated: Changed the virtual NIC type from e1000 to e1000e — interface became Active, but connectivity was still unavailable
- **Resolution:** Switched the WAN adapter from NAT to Bridged mode — both WAN and LAN came up Active and installation completed successfully

### Challenge 2 — Kali Client Couldn't Reach the LAN

The Kali VM retained a stale DHCP lease from a different subnet than the new pfSense LAN.

- `dhclient` was not available on the installed Kali release
- `nmcli connection` / `nmcli device` commands failed because the interface was "strictly unmanaged"
- **Resolution:** Manually flushed and assigned a static IP (192.168.1.50/24) matching the pfSense LAN subnet

### Challenge 3 — pfBlockerNG Logging Quirk

The DNSBL Log Browser and IP Block Stats report showed no data even though blocking was confirmed working.

- **Resolution:** Identified this as a known pfBlockerNG CE limitation in nested-VM setups and cross-validated activity via Diagnostics > Tables (25,882 Netherlands IP ranges loaded) and the working DNSBL Block Stats report instead of relying on the broken widget alone

---

## Tools & Technologies

- pfSense CE 2.8.1 (firewall platform)
- pfBlockerNG-devel (GeoIP + DNSBL filtering)
- VMware Workstation Pro
- Kali Linux 2026.1 (test client)
- MaxMind GeoLite2 database
- Unbound DNS resolver
- Command-line diagnostics: `ifconfig`, `ping`, `ip`, `nmcli`, `curl`, `nslookup`, `ipconfig`

---

## Skills Demonstrated

- Deploying and hardening a firewall platform from scratch in a virtualized environment
- Diagnosing and resolving layered virtual networking issues (VM settings, adapter type, NAT vs. Bridged)
- Configuring GeoIP-based and DNSBL-based traffic filtering
- Applying least-privilege administrative access control via firewall aliases and rule ordering
- Reading and cross-validating security events across multiple logging/reporting sources
- Verifying security controls through independent command-line testing rather than trusting the UI alone
- Structuring technical troubleshooting into clear, professional documentation

---

## Lessons Learned

- Firewall rule order is critical — a more specific "allow" rule must sit above a general "block" rule or it will never be evaluated.
- GeoIP filtering blocks based on IP registration data, not a service's actual business location — CDN-hosted sites can bypass a country-level block entirely.
- Networking issues in nested virtual labs often require ruling out multiple layers (host services, guest OS profile, virtual NIC type, NAT vs. Bridged) one at a time.
- A monitoring dashboard reporting no data doesn't necessarily mean a control has failed — cross-checking against a second data source (e.g., Diagnostics > Tables) is essential before assuming failure.
- Configuring a rule is the easy part; confirming it does what you expect — and understanding where it won't — is where most of the real work happens.

---

## Outcome

By the end of Week 2, I had a fully operational pfSense firewall: WAN/LAN interfaces active and verified, pfBlockerNG installed and configured with a live GeoIP block on Netherlands traffic, a custom DNSBL group blocking selected domains through the Unbound resolver, and WebGUI administrator access restricted to a single management host — all validated through direct command-line and browser-based testing rather than configuration screens alone.

---

## Resources

- 📄 [Full Technical Report](#)
- 💼 [LinkedIn Post] (https://lnkd.in/p/dkU6asBa)

---

## Future Improvements

- Forward pfSense/pfBlockerNG logs into the Wazuh SIEM built in Week 1 for centralized monitoring
- Expand GeoIP filtering to additional high-risk countries
- Add an IDS/IPS layer (e.g., Suricata) on top of the firewall
- Configure a VPN for secure remote administrative access
- Set up automated email/webhook alerting for blocked traffic events

---

*Part of my ongoing journey into Blue Team & SOC operations, building this repository one task at a time.*
Duaa Bint E Adnan
