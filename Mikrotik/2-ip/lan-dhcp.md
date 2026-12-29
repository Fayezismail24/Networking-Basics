# Giving addresses to the LAN (bridge and DHCP server)

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

- A **bridge** joins several ports into one network, like a switch inside the router.
- A **DHCP server** gives each device an IP address, a gateway and a DNS server.

Easy rule: **the WAN asks for an IP (DHCP client), the LAN gives IPs (DHCP server).**

A DHCP server needs four parts:

| Part | What it does |
| --- | --- |
| IP address on the bridge | The gateway for your devices |
| Pool | The addresses to give out |
| Network | The gateway and DNS sent to devices |
| Server | Joins the bridge and the pool |

## Commands

> A router with the MikroTik default configuration already has a bridge and a DHCP server on `192.168.88.0/24`. These commands are for an **empty** router.

```routeros
# 1. Bridge the LAN ports
/interface bridge add name=LAN
/interface bridge port add bridge=LAN interface=ether2
/interface bridge port add bridge=LAN interface=ether3

# 2. Give the router its LAN address
/ip address add address=192.168.10.1/24 interface=LAN

# 3. Pool, network and server
/ip pool add name=lan-pool ranges=192.168.10.10-192.168.10.254
/ip dhcp-server network add address=192.168.10.0/24 gateway=192.168.10.1 dns-server=192.168.10.1
/ip dhcp-server add name=lan-dhcp interface=LAN address-pool=lan-pool disabled=no

# 4. Let the router answer DNS for the LAN
/ip dns set allow-remote-requests=yes
```

To add Wi-Fi to the same network, add its interface to the bridge too. It is called `wlan1` on older devices and `wifi1` on newer ones.

**Step 4 opens port 53 on every interface.** Block it from the internet: see [DNS](dns.md).

Shortcut: `/ip dhcp-server setup` asks questions and does part 3 for you.

### Always give a device the same IP

Useful for printers, cameras and servers. In WinBox: **IP > DHCP Server > Leases**, right-click the device, **Make Static**.

```routeros
/ip dhcp-server lease make-static [find mac-address=AA:BB:CC:DD:EE:FF]
/ip dhcp-server lease set [find mac-address=AA:BB:CC:DD:EE:FF] address=192.168.10.50
```

![Make Static in the Leases tab](https://github.com/user-attachments/assets/8a33f33b-6389-4cc5-ad86-81552cc21a90)

## How to check

```routeros
/interface bridge port print
/ip address print
/ip dhcp-server print
/ip dhcp-server lease print
```

- The LAN address is on the **bridge**, not on `ether2`.
- The DHCP server has no `I` (invalid) flag.
- Your PC is in the lease list with the status `bound`.
- On Windows, `ipconfig /all` shows an address from the pool.

## Common mistakes

- **Putting the IP address or DHCP server on `ether2` instead of the bridge.** Once a port is in a bridge, the bridge is the interface to use.
- **Putting the router's own IP in the pool.** Start the pool after it.
- **Forgetting the network part.** Devices get an IP but no gateway, so they have no internet.
- **Creating a server without a pool.** The default is `static-only`, so only devices with a static lease get an IP.
- **Having two DHCP servers on one LAN**, for example a second Wi-Fi router. Some devices get the wrong gateway.
- **Typing a second `/` in a command**, like `/ip dhcp-server /print`. The second `/` jumps back to the top menu. Write `/ip dhcp-server print`.

Manual: [DHCP server](https://manual.mikrotik.com/docs/network-management/dhcp/server/) · [Default configurations](https://manual.mikrotik.com/docs/getting-started/configuration-management/default-configurations/)
