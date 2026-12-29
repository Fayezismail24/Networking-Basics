# VLANs

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

A VLAN splits one switch into several separate networks. Devices in different VLANs can only talk through the router, so you can control it with the firewall.

- **Access port:** belongs to one VLAN. For PCs, printers and cameras. Traffic has no tag.
- **Trunk port:** carries several VLANs. For switches and access points. Traffic is tagged.

On MikroTik, an access port needs **two** settings:

| Setting | What it does |
| --- | --- |
| `pvid` on the bridge port | Puts traffic coming **in** into the VLAN |
| `untagged` in the bridge VLAN table | Removes the tag from traffic going **out** |

Nothing works as a VLAN until you turn on `vlan-filtering` on the bridge.

If you know Cisco:

| Cisco | MikroTik |
| --- | --- |
| `switchport access vlan 20` | `pvid=20` and `untagged` |
| `switchport trunk allowed vlan 10,20` | `tagged` |
| `interface vlan 20` | `/interface vlan` |

## Commands

The example:

| VLAN | Name | Network | Port |
| --- | --- | --- | --- |
| 10 | Management | 192.168.10.0/24 | ether2 (access) |
| 20 | Users | 192.168.20.0/24 | ether3 (access) |
| 30 | Guests | 192.168.30.0/24 | ether4 (access) |
| 10, 20, 30 | Link to a switch | | ether5 (trunk) |

`ether1` is the internet port. It stays **out** of the bridge.

> These commands are for an **empty** router. Set up `ether1`, the `WAN` list and NAT first: see [Getting internet](../2-ip/internet-wan.md).

### Step 1: Bridge and ports

```routeros
/interface bridge add name=bridge1 vlan-filtering=no
/interface bridge port add bridge=bridge1 interface=ether2 pvid=10 frame-types=admit-only-untagged-and-priority-tagged
/interface bridge port add bridge=bridge1 interface=ether3 pvid=20 frame-types=admit-only-untagged-and-priority-tagged
/interface bridge port add bridge=bridge1 interface=ether4 pvid=30 frame-types=admit-only-untagged-and-priority-tagged
/interface bridge port add bridge=bridge1 interface=ether5 frame-types=admit-only-vlan-tagged
```

### Step 2: VLAN table

`bridge1` is in the tagged list so the router itself can reach each VLAN.

```routeros
/interface bridge vlan add bridge=bridge1 vlan-ids=10 tagged=bridge1,ether5 untagged=ether2
/interface bridge vlan add bridge=bridge1 vlan-ids=20 tagged=bridge1,ether5 untagged=ether3
/interface bridge vlan add bridge=bridge1 vlan-ids=30 tagged=bridge1,ether5 untagged=ether4
```

### Step 3: A gateway for each VLAN

```routeros
/interface vlan add name=vlan10 vlan-id=10 interface=bridge1
/interface vlan add name=vlan20 vlan-id=20 interface=bridge1
/interface vlan add name=vlan30 vlan-id=30 interface=bridge1

/ip address add address=192.168.10.1/24 interface=vlan10
/ip address add address=192.168.20.1/24 interface=vlan20
/ip address add address=192.168.30.1/24 interface=vlan30
```

### Step 4: DHCP for each VLAN

```routeros
/ip pool add name=pool10 ranges=192.168.10.100-192.168.10.254
/ip pool add name=pool20 ranges=192.168.20.100-192.168.20.254
/ip pool add name=pool30 ranges=192.168.30.100-192.168.30.254

/ip dhcp-server network add address=192.168.10.0/24 gateway=192.168.10.1 dns-server=1.1.1.1
/ip dhcp-server network add address=192.168.20.0/24 gateway=192.168.20.1 dns-server=1.1.1.1
/ip dhcp-server network add address=192.168.30.0/24 gateway=192.168.30.1 dns-server=1.1.1.1

/ip dhcp-server add name=dhcp10 interface=vlan10 address-pool=pool10 disabled=no
/ip dhcp-server add name=dhcp20 interface=vlan20 address-pool=pool20 disabled=no
/ip dhcp-server add name=dhcp30 interface=vlan30 address-pool=pool30 disabled=no
```

### Step 5: Turn on VLAN filtering, last

**This step can lock you out.** Check steps 1 to 4 first. The safest way is a serial console, or a port that isn't in the bridge.

```routeros
/interface bridge set bridge1 vlan-filtering=yes
```

Then plug your PC into `ether2`, renew its address, and open the router at `192.168.10.1`.

### Step 6: Keep guests away from the other VLANs

Without firewall rules, the router lets **all** VLANs talk to each other.

```routeros
# Allow replies to connections that are already open
/ip firewall filter add chain=forward connection-state=established,related action=accept

# Guests can go to the internet and nowhere else
/ip firewall filter add chain=forward in-interface=vlan30 out-interface-list=!WAN action=drop

# Guests can't open the router's login pages
/ip firewall filter add chain=input in-interface=vlan30 protocol=tcp dst-port=22,23,80,443,8291 action=drop
```

## How to check

```routeros
/interface bridge print
/interface bridge port print
/interface bridge vlan print
/ip dhcp-server lease print
```

| Test | Expected |
| --- | --- |
| PC on ether3 gets an address | `192.168.20.x` |
| Guest PC opens a website | Works |
| Guest PC pings a **PC** in VLAN 20 | Fails |
| Guest PC pings `192.168.20.1` | **Still works.** That is the router itself, not a device in VLAN 20 |

Windows Firewall blocks ping by default. Before you trust the "Fails" test, check that the VLAN 20 PC answers a ping from VLAN 10.

## Common mistakes

- **Forgetting `pvid`.** The port stays in VLAN 1 even if the VLAN table looks right.
- **Forgetting `vlan-filtering=yes`.** The configuration looks complete, but there is no separation.
- **Turning on `vlan-filtering` first.** You lose access before the VLANs are ready.
- **Leaving `bridge1` out of `tagged`.** Devices can't reach their gateway or get an address.
- **Putting two VLANs in one table entry for access ports.** Traffic leaks between them. Use one entry per VLAN.
- **Opening WinBox or SSH on `ether1` so you don't get locked out.** That puts your login page on the internet. Use the management VLAN.
- **Expecting full speed on every model.** On some devices, such as the hAP lite, hAP ac² and hAP ac³, VLAN filtering turns off the switch chip and the CPU does the work. The hEX S and RB5009 don't have this limit.

Manual: [Bridge VLAN filtering](https://manual.mikrotik.com/docs/bridging-and-switching/) · [Bridge VLAN table](https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/bridge-vlan-table/) · [VLAN on other switch chips](https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/basic-vlan-switching/)
