# DNS

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

DNS turns names (`google.com`) into IP addresses. The router can do two separate jobs:

1. **Look up names for itself**, for example to check for updates.
2. **Answer the devices on your LAN** and remember the answers (cache). This is off by default.

`allow-remote-requests` turns on job 2. "Remote" means **any device other than the router**, so your own LAN needs it too.

When it is on, the router answers on **all** its interfaces, **including the WAN**. Block port 53 from the internet, or strangers can use your router to attack others.

## Commands

### Use the router as the DNS server for the LAN

```routeros
/ip dns set servers=1.1.1.1,8.8.8.8 allow-remote-requests=yes

# Block DNS from the internet (WAN is your interface list)
/ip firewall filter add chain=input in-interface-list=WAN protocol=udp dst-port=53 action=drop comment="Drop DNS from WAN"
/ip firewall filter add chain=input in-interface-list=WAN protocol=tcp dst-port=53 action=drop comment="Drop DNS from WAN"
```

These drop rules must be **above** any rule that would accept the same traffic. The `WAN` list is made in [Getting internet](internet-wan.md).

Your devices also need to know the router is their DNS server. That is `dns-server` in the [DHCP network](lan-dhcp.md).

### Static entries

```routeros
# Give a local server a name
/ip dns static add name=nas.lan address=192.168.10.20

# Simple website block
/ip dns static add name=facebook.com address=127.0.0.1
```

![Static DNS entry in WinBox](https://github.com/user-attachments/assets/37ccca65-0987-4d9b-a917-19cb1c95462d)

On v7, add `match-subdomain=yes` to include names such as `www.facebook.com`.

### Send one domain to another DNS server

Useful when a company has its own DNS server, for example behind a VPN. Only names under `office.lan` go there. Everything else uses the normal servers.

```routeros
# On v7
/ip dns static add name=office.lan type=FWD forward-to=192.168.20.10 match-subdomain=yes
```

## How to check

```routeros
/ip dns print
/ip dns static print
:put [:resolve google.com]
```

From a PC on the LAN, ask the router directly:

```powershell
nslookup nas.lan 192.168.10.1
```

## Common mistakes

- **Turning on `allow-remote-requests` without blocking port 53 on the WAN.** This is the most dangerous mistake on this page.
- **Blocking only UDP.** DNS also uses TCP, so you need both rules.
- **Trusting a static entry to block a website.** A device that uses `8.8.8.8` directly skips your router. To stop that, see `redirect` in [NAT](../5-firewall/nat.md).
- **Testing too soon after a change.** Old answers stay in the cache. Clear the router with `/ip dns cache flush`, and Windows with `ipconfig /flushdns`.

Manual: [DNS](https://manual.mikrotik.com/docs/network-management/dns/)
