# RouterOS licence

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

Every RouterOS installation has a licence level. The level mostly limits **how many tunnel and HotSpot users** you can have. MikroTik hardware comes with a licence already installed.

A licence never expires, includes software upgrades, and **can't be moved to another device**.

| Runs on | Licence is tied to |
| --- | --- |
| MikroTik hardware and x86 PC | **Software ID** (linked to the storage, not the MAC address) |
| CHR (virtual router) | **System ID** |

### Hardware and x86 levels

| Level | Name | PPPoE, PPTP or L2TP tunnels (each) | HotSpot users |
| --- | --- | --- | --- |
| 0 | Trial | 24-hour trial | 24-hour trial |
| 1 | Free demo | 1 | 1 |
| 3 | WISP CPE (wireless client) | 200 | 1 |
| 4 | WISP | 200 | 200 |
| 5 | WISP | 500 | 500 |
| 6 | Controller | Unlimited | Unlimited |

Level 2 is an old licence that is no longer sold.

### CHR levels (EVE-NG labs)

| Level | Speed limit per interface, sent traffic |
| --- | --- |
| Free | 1 Mbps |
| P1 | 1 Gbps |
| P10 | 10 Gbps |
| P-Unlimited | No limit |

You can try any paid CHR level free for 60 days.

## Commands

```routeros
/system license print
```

To raise the level, buy a key for your Software ID, paste it into the terminal (or **System > License > Paste Key** in WinBox), then reboot.

## How to check

After the reboot, run `/system license print` again. `nlevel` shows the level on hardware, and `level` shows it on CHR.

## Common mistakes

- **Thinking a backup file carries the licence to another router.** It doesn't. The licence stays with the device.
- **Running a speed test on a free CHR** and blaming your queue or firewall. The 1 Mbps limit is the licence.
- **Mixing up Level 1 and Level 4.** Level 1 is only a demo. Home and office routers usually ship with Level 4 or higher.

Manual: [Licence keys](https://manual.mikrotik.com/docs/getting-started/routeros-licensing/) · [Hardware levels](https://manual.mikrotik.com/docs/getting-started/routeros-licensing/mikrotik-hardware/) · [CHR levels](https://manual.mikrotik.com/docs/getting-started/routeros-licensing/chr/chr-licensing/)
