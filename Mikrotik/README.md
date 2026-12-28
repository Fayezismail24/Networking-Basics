---
title: Mikrotik - RouterOS notes and labs for MTCNA
aliases: [Mikrotik README]
---

# Mikrotik - RouterOS notes and labs for MTCNA

What this is: short, simple MikroTik notes for daily work and for the MTCNA exam.

Every page has the same four parts: **what it is, commands, how to check, common mistakes**.

> The facts are checked against the [MikroTik manual](https://manual.mikrotik.com/). Most pages are **not lab-tested yet**, and each page says so at the top. Try commands on a lab router first, with Safe Mode on (Ctrl+X).

## Pages

| Folder | Page | What you learn |
| --- | --- | --- |
| **1-system** | [Identity and users](1-system/identity-users.md) | Name the router, create users with limited rights |
| | [Licence](1-system/licence.md) | Licence levels, and the CHR speed limit |
| | [Upgrade and packages](1-system/upgrade-packages.md) | Upgrade, downgrade, choose a channel |
| | [Backup and export](1-system/backup-export.md) | Save and restore a configuration |
| | [Reset and Netinstall](1-system/reset-netinstall.md) | Start again, or save a dead router |
| **2-ip** | [Getting internet](2-ip/internet-wan.md) | DHCP, PPPoE or static IP on the WAN |
| | [LAN and DHCP](2-ip/lan-dhcp.md) | Bridge the ports, give out addresses |
| | [DNS](2-ip/dns.md) | Use the router as a DNS server, safely |
| | [ARP](2-ip/arp.md) | IP and MAC addresses, allow only known devices |
| **3-vlans** | [VLANs](3-vlans/vlans.md) | Split one network into several |
| **4-routing** | [Static routes](4-routing/static-routes.md) | Connect two networks, add a backup line |
| **5-firewall** | [Chains and states](5-firewall/chains-states.md) | How the firewall thinks, and a basic firewall |
| | [Filter rules](5-firewall/filter-rules.md) | Allow, drop, reject, address lists |
| | [NAT](5-firewall/nat.md) | Internet sharing, port forwarding, redirect |
| **6-qos** | [Simple queues](6-qos/simple-queues.md) | Limit or guarantee speed |
| | [Burst and PCQ](6-qos/burst-pcq.md) | Short speed boosts, fair sharing |
| | [Torch](6-qos/torch.md) | See who is using the line |
| **7-vpn** | [PPP basics](7-vpn/ppp-basics.md) | Pool, profile, secret, and which VPN to use |
| | [PPPoE server](7-vpn/pppoe.md) | Give customers a login, like a provider |
| | [SSTP](7-vpn/sstp.md) | VPN between two offices |
| **8-wireless** | [Basics](8-wireless/basics.md) | Bands, channels, create an access point |
| | [Modes](8-wireless/modes.md) | Access point, station, link two buildings |
| | [Security and lists](8-wireless/security-lists.md) | Password, access list, connect list |
| | [Power and frequency](8-wireless/power-frequency.md) | Signal, power, radar channels |
| | [Tools](8-wireless/tools.md) | See clients, scan, snooper, WPS |

Test yourself: [Exam questions](exam-questions.md)

## Where to start

New router, from empty to working:

1. [Getting internet](2-ip/internet-wan.md)
2. [LAN and DHCP](2-ip/lan-dhcp.md)
3. [DNS](2-ip/dns.md)
4. [Basic firewall](5-firewall/chains-states.md)
5. [Save a backup](1-system/backup-export.md)

Something is broken:

| Problem | Go to |
| --- | --- |
| No internet | [Test table in Getting internet](2-ip/internet-wan.md#how-to-check) |
| Devices get no IP address | [LAN and DHCP](2-ip/lan-dhcp.md#common-mistakes) |
| Websites don't open, but ping to 8.8.8.8 works | [DNS](2-ip/dns.md#how-to-check) |
| Internet is slow | [Torch](6-qos/torch.md) |
| Speed limit doesn't work | [Simple queues](6-qos/simple-queues.md#common-mistakes) |
| Firewall rule does nothing | [Filter rules](5-firewall/filter-rules.md#how-to-check) |
| VPN is connected, but the other LAN doesn't answer | [SSTP](7-vpn/sstp.md#common-mistakes) |
| Router doesn't start | [Reset and Netinstall](1-system/reset-netinstall.md) |

## Revision checklist for the exam

- [ ] [Access list and connect list](8-wireless/security-lists.md)
- [ ] [Simple queues: target and priority](6-qos/simple-queues.md)
- [ ] [Packages and what they do](1-system/upgrade-packages.md)
- [ ] [Licence levels](1-system/licence.md)
- [ ] [NAT: dst-nat, masquerade, redirect](5-firewall/nat.md)
- [ ] [Routing table and its flags](4-routing/static-routes.md#how-to-check)
- [ ] [Connection tracking](5-firewall/chains-states.md)
- [ ] [Netinstall](1-system/reset-netinstall.md)

## Old notes

The first version of these notes is still in the `MTCNA` and `MTCRE` folders. Some of it is wrong. Use the pages above.
