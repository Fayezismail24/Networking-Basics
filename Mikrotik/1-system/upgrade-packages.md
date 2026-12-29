# Upgrade, downgrade and packages

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

RouterOS is installed from **packages** (`.npk` files). On v7, one main package called `routeros` holds almost everything, including WireGuard. Extra features are separate packages.

**Channels** decide which version you are offered:

| Channel | Use it for |
| --- | --- |
| `long-term` | Only the most critical fixes. The most careful choice |
| `stable` | Normal use, with new features |
| `testing` | Labs only, never production |
| `development` | Raw changes, for trying things out |
| `upgrade` | On v6 only: moves the router **from v6 to v7** |

Common extra packages: `wireless` (older Wi-Fi), `wifi-qcom` (newer Wi-Fi), `user-manager`, `container`, `dude`, `zerotier`, `ups`, `gps`.

On v6 it was different. These were separate packages:

| v6 package | What it does |
| --- | --- |
| `system` | The basics: static routing, firewall, bridging |
| `advanced-tools` | Netwatch, Wake-on-LAN |
| `dhcp` | DHCP client and server |
| `hotspot` | Login page for guests |
| `ipv6` | IPv6 |
| `ppp` | PPP, PPPoE, PPTP and L2TP, client and server |
| `routing` | Dynamic routing: RIP, OSPF, BGP |
| `security` | IPsec, SSH, secure WinBox |
| `wireless` | Wi-Fi and CAPsMAN |

(This table is from a course slide. The current manual describes only v7.)

## Commands

**Make a [backup](backup-export.md) first.**

### Online upgrade

```routeros
/system package update set channel=stable
/system package update check-for-updates
/system package update install
```

The router reboots by itself. Then upgrade the boot loader (RouterBOOT) on MikroTik hardware:

```routeros
/system routerboard upgrade
/system reboot
```

### Offline upgrade

1. Find the architecture: `/system resource print`, line `architecture-name`.
2. On [mikrotik.com/download](https://mikrotik.com/download), pick that architecture and download `routeros`, plus every extra package you already use.
3. Drag the `.npk` files into **Files** in WinBox. Put them in the main folder, not in a subfolder.
4. Reboot.

![Download page: choose the architecture and channel](https://github.com/user-attachments/assets/7e6e5815-e675-43d2-b088-bf9896df4c67)

### Downgrade

Upload the older `routeros` package and matching versions of all your extra packages, then run:

```routeros
/system package downgrade
```

## How to check

```routeros
/system package print
/system routerboard print
/log print where message~"install"
```

`current-firmware` and `upgrade-firmware` should show the same version.

## Common mistakes

- **Rebooting to downgrade.** A normal reboot ignores older packages. Only `downgrade` installs them.
- **Choosing the `upgrade` channel for a normal update.** On v6 it takes you to v7.
- **Switching to `long-term` without looking.** It can offer an *older* version than yours.
- **Forgetting the extra packages.** They must match the RouterOS version.
- **Forgetting RouterBOOT.** Upgrading RouterOS doesn't upgrade it unless `auto-upgrade=yes` is set.

Manual: [Upgrade](https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/upgrade/) · [Packages](https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/packages/)
