# Firewall: filter rules and address lists

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

A filter rule has two parts: **what to match** and **what to do**.

| Action | What happens | The sender sees | Use it for |
| --- | --- | --- | --- |
| `accept` | Lets the packet in | It works | Traffic you trust |
| `drop` | Deletes it silently | Request timed out | The internet side |
| `reject` | Deletes it and sends an error | An error straight away | Your own LAN |

An **address list** is a group of IPs with a name. You write one rule for the list, then change the list instead of the rule.

Ports you will use often:

| Service | Port |
| --- | --- |
| SSH, Telnet, FTP | TCP 22, 23, 21 |
| WinBox | TCP 8291 |
| WebFig (HTTP, HTTPS) | TCP 80, 443 |
| API, API-SSL | TCP 8728, 8729 |
| DNS | UDP and TCP 53 |
| DHCP | UDP 67, 68 |
| SNMP | UDP 161 |
| Remote Desktop | TCP 3389 |

## Commands

Set up the [basic firewall](chains-states.md) first.

### Only IT can open WinBox

You need **both** rules, in this order. **Add your own IP to the list first, or you lock yourself out.**

```routeros
/ip firewall address-list add list=IT_Admins address=192.168.10.15
/ip firewall filter add chain=input protocol=tcp dst-port=8291 src-address-list=IT_Admins action=accept comment="WinBox for IT"
/ip firewall filter add chain=input protocol=tcp dst-port=8291 action=drop comment="WinBox blocked for others"
```

![Address list in WinBox](https://github.com/user-attachments/assets/16b427d7-35d0-49ad-b1d2-e2c64ef637f0)

### Turn off services you don't use

A service that is off needs no firewall rule.

```routeros
/ip service disable telnet,ftp,www,api,api-ssl
```

![Services and their ports](https://github.com/user-attachments/assets/02227f68-62e9-4d38-b3e3-e71dcc6485fe)

### Keep a department away from a server

```routeros
/ip firewall address-list add list=Finance address=192.168.1.54
/ip firewall address-list add list=Finance address=192.168.1.55
/ip firewall filter add chain=forward src-address-list=Finance dst-address=192.168.7.5 protocol=tcp dst-port=80,443 action=reject reject-with=tcp-reset comment="Finance can't open the server"
```

![Rule that uses an address list](https://github.com/user-attachments/assets/559bb02a-77bc-4ee1-b70f-16267f2aa540)

### Block a website by name

The router looks up the name and keeps the IPs in the list.

```routeros
/ip firewall address-list add list=Facebook address=facebook.com
/ip firewall address-list add list=Facebook address=www.facebook.com
/ip firewall filter add chain=forward src-address-list=Finance dst-address-list=Facebook action=drop comment="No Facebook for Finance"
```

### Block at certain times

The days go **inside** `time=`. This blocks Finance from the internet on weekends:

```routeros
/ip firewall filter add chain=forward src-address-list=Finance out-interface-list=WAN time=0s-1d,sat,sun action=drop comment="No internet on weekends"
```

Check `/system clock print` first. With a wrong clock, the rule works on the wrong day.

### Stop password guessing (brute force)

A rule can **fill an address list by itself** and remove the address after a timeout. That is how you block someone who keeps trying SSH.

**Do you need this?** With the basic firewall, SSH is already closed from the internet, so no. Keeping it closed and using a VPN is safer. Use these rules only if SSH must stay open.

Each new connection moves the sender one list further. The fourth one puts it on the blacklist for a day:

```routeros
# Your own address first, so you never block yourself (203.0.113.7 is an example)
/ip firewall address-list add list=Trusted address=203.0.113.7
/ip firewall filter add chain=input protocol=tcp dst-port=22 src-address-list=Trusted action=accept comment="SSH trusted" place-before=[find comment="Drop the rest from WAN"]

# The stages, last one first
/ip firewall filter add chain=input in-interface-list=WAN protocol=tcp dst-port=22 connection-state=new src-address-list=ssh3 action=add-src-to-address-list address-list=ssh_blacklist address-list-timeout=1d comment="SSH 4th try" place-before=[find comment="Drop the rest from WAN"]
/ip firewall filter add chain=input in-interface-list=WAN protocol=tcp dst-port=22 connection-state=new src-address-list=ssh2 action=add-src-to-address-list address-list=ssh3 address-list-timeout=1h comment="SSH 3rd try" place-before=[find comment="Drop the rest from WAN"]
/ip firewall filter add chain=input in-interface-list=WAN protocol=tcp dst-port=22 connection-state=new src-address-list=ssh1 action=add-src-to-address-list address-list=ssh2 address-list-timeout=15m comment="SSH 2nd try" place-before=[find comment="Drop the rest from WAN"]
/ip firewall filter add chain=input in-interface-list=WAN protocol=tcp dst-port=22 connection-state=new action=add-src-to-address-list address-list=ssh1 address-list-timeout=5m comment="SSH 1st try" place-before=[find comment="Drop the rest from WAN"]

# Everyone who is not on the blacklist may try
/ip firewall filter add chain=input in-interface-list=WAN protocol=tcp dst-port=22 src-address-list=!ssh_blacklist action=accept comment="SSH if not blacklisted" place-before=[find comment="Drop the rest from WAN"]
```

The rule "Drop the rest from WAN" then blocks the blacklist.

- **Why last stage first?** Adding to a list doesn't stop the packet, it continues to the next rule. In the other order, one connection would go through all the stages at once.
- **The rules count connections, not wrong passwords.** Four good logins block you too. That is why your own address comes first.
- **They stop fast guessing only.** Someone who waits more than 5 minutes between tries is not caught.
- Entries with a timeout show a `D` (dynamic). They go away when the time ends or the router reboots.

### Lab: drop or reject?

Block ping from one PC, then change the action and compare.

```routeros
/ip firewall filter add chain=input src-address=192.168.0.21 protocol=icmp action=drop comment="Ping lab"
/ip firewall filter set [find comment="Ping lab"] action=reject reject-with=icmp-host-unreachable
```

In the basic firewall, "Accept ping" comes first, so move the lab rule above it.

With `drop`, the PC waits:

![Ping with drop: request timed out](https://github.com/user-attachments/assets/56b3a1bd-d1b2-43b8-a133-76b2c3bae444)

With `reject`, it gets an answer straight away:

![Ping with reject: destination host unreachable](https://github.com/user-attachments/assets/c78e78eb-3f3f-4a0e-96b3-ffef58cf7ff8)

## How to check

```routeros
/ip firewall filter print stats
/ip firewall address-list print
/ip service print
```

- Try the blocked thing, then look at the counter of your rule. **If it stays at 0, the rule never matched.**
- For a website list, check that the IPs are real. `127.0.0.1` means something is wrong.

## Common mistakes

- **Adding only the `accept` rule for WinBox.** Without the `drop` rule under it, everyone still gets in.
- **Using port 80 for WinBox.** Port 80 is WebFig. WinBox is 8291.
- **Typing an IP address in the address *list* field.** That field takes a list name. For one IP, use Src. Address or Dst. Address.
- **Blocking a website in DNS and in the firewall together.** A static DNS entry of `127.0.0.1` fills the address list with `127.0.0.1`, so the firewall rule blocks nothing.
- **Expecting a website block to be perfect.** Big sites use many names and IPs, and a VPN goes around it.
- **Writing `days=sat,sun`.** That setting doesn't exist. Use `time=0s-1d,sat,sun`.
- **Expecting a blacklisted address to be free after one day.** If it keeps trying, the day starts again. To unblock it now, remove it from all the `ssh` lists.
- **Adding a new rule at the bottom.** It goes under your drop rules. Drag it up in WinBox, or use `place-before`.

Manual: [Filter](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/filter/) · [Address lists](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/address-lists/) · [Brute-force protection](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/user-guides/bruteforce-prevention/) · [Services](https://manual.mikrotik.com/docs/cli-reference/ip/service/)
