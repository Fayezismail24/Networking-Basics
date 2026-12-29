# Firewall: chains and connection states

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

The firewall reads its rules **from top to bottom**. The first rule that matches decides, and the rest are skipped.

**If no rule matches, the packet is accepted.** An empty firewall blocks nothing.

### Chains: where is the packet going?

| Chain | Traffic | Example |
| --- | --- | --- |
| `input` | **To** the router itself | Opening WinBox, pinging the router |
| `forward` | **Through** the router | A PC opening a website |
| `output` | **From** the router itself | The router checking for updates |

### Connection states: is this packet expected?

| State | Meaning | What to do |
| --- | --- | --- |
| `new` | Starts a connection | Check it with your rules |
| `established` | Part of an open connection | Accept |
| `related` | Linked to an open connection, such as FTP data or an ICMP error | Accept |
| `invalid` | Fits no connection | Drop |
| `untracked` | You told the router not to track it | Accept |

The router remembers connections with **connection tracking**. NAT needs it too.

It is on by default: the setting is `auto`, so tracking starts as soon as the router has a filter, mangle or NAT rule. Don't set it to `no`. NAT and the state rules on this page would stop working.

## Commands

A basic firewall for an **empty** router. It needs the `WAN` list from [Getting internet](../2-ip/internet-wan.md).

> A router with the MikroTik default configuration already has a good firewall. Don't add these on top of it.

**Turn on Safe Mode first (Ctrl+X).**

```routeros
# Protect the router
/ip firewall filter add chain=input connection-state=established,related,untracked action=accept comment="Accept open connections"
/ip firewall filter add chain=input connection-state=invalid action=drop comment="Drop invalid"
/ip firewall filter add chain=input protocol=icmp action=accept comment="Accept ping"
/ip firewall filter add chain=input in-interface-list=WAN action=drop comment="Drop the rest from WAN"

# Protect the LAN
/ip firewall filter add chain=forward connection-state=established,related,untracked action=accept comment="Accept open connections"
/ip firewall filter add chain=forward connection-state=invalid action=drop comment="Drop invalid"
/ip firewall filter add chain=forward in-interface-list=WAN connection-state=new connection-nat-state=!dstnat action=drop comment="Drop new from WAN unless port forwarded"
```

The fourth rule also blocks DNS from the internet, so with this firewall you don't need the two rules on the [DNS](../2-ip/dns.md) page.

## How to check

```routeros
/ip firewall filter print stats
/ip firewall connection print
/ip firewall connection tracking print
```

- The packet counters grow on the rules that match.
- Your PC can still open websites.
- From **outside**, for example a phone on mobile data, WinBox and WebFig don't open.

## Common mistakes

- **Thinking the router blocks by default.** SSH and WinBox are open until a rule drops them.
- **Mixing up `input` and `forward`.** To block a website for users, use `forward`. To protect WinBox, use `input`.
- **Putting the drop rule first.** Everything below it is never read.
- **Adding a rule and expecting open connections to stop.** They match the "accept open connections" rule. Remove them in **IP > Firewall > Connections**, or put your drop rule above it.
- **Forgetting IPv6.** These rules are for IPv4 only. IPv6 has its own firewall in `/ipv6 firewall filter`.
- **Dropping `invalid` when traffic goes out one router and returns through another.** Good traffic can look invalid there.

Next: [Filter rules](filter-rules.md) · [NAT](nat.md)

Manual: [Filter](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/filter/) · [Connection tracking](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/connection-tracking/)
