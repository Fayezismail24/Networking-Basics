# Getting internet (WAN)

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

The WAN port is the one connected to your internet provider. There are three ways to get internet on it. **Your provider decides which one.**

| Type | Use it when | You need |
| --- | --- | --- |
| DHCP client | The provider's modem gives you an IP by itself | Nothing |
| PPPoE client | The provider gave you a username and password | Username and password |
| Static IP | The provider gave you a fixed address | IP, mask, gateway, DNS |

After that, **NAT** lets the devices on your LAN share that connection.

## Commands

> A router with the MikroTik default configuration already has the `WAN` list, a DHCP client on `ether1` and NAT. These commands are for an **empty** router.

### Step 1: Make a WAN list

```routeros
/interface list add name=WAN
/interface list member add list=WAN interface=ether1
```

### Step 2: Choose one connection type

**DHCP client**

```routeros
/ip dhcp-client add interface=ether1 disabled=no
```

**PPPoE client**

```routeros
/interface pppoe-client add name=pppoe-out1 interface=ether1 user=isp-user password=ChangeMe-123 add-default-route=yes use-peer-dns=yes disabled=no
/interface list member add list=WAN interface=pppoe-out1
```

![PPPoE client in WinBox](https://github.com/user-attachments/assets/31d8f7c6-9d0d-4ab5-9d44-e70f0e243fec)

Fields you normally leave alone:

| Field | What it does | When to use it |
| --- | --- | --- |
| `service-name` | Connects only to a server with this service | Only if the provider gave you one |
| `ac-name` | Connects only to the provider router with this name (AC = access concentrator) | Only if the provider gave you one |
| `dial-on-demand` | Connects only when there is traffic | Leave it off for normal internet |

**Static IP**

```routeros
/ip address add address=192.168.0.26/24 interface=ether1
/ip route add dst-address=0.0.0.0/0 gateway=192.168.0.1
/ip dns set servers=1.1.1.1,8.8.8.8
```

![Static IP, default route and ping in WinBox](images/static-ip-winbox.png)

### Step 3: Add NAT for the LAN

```routeros
/ip firewall nat add chain=srcnat out-interface-list=WAN action=masquerade
```

## How to check

Test in this order. The first test that fails shows you where the problem is.

| Test | If it fails, look at |
| --- | --- |
| `/ip dhcp-client print` shows `bound`, or `/interface pppoe-client monitor pppoe-out1 once` shows `connected` | Cable, port, username and password |
| `/ip route print` shows a route to `0.0.0.0/0` | The gateway |
| `/ping 8.8.8.8` | The provider or the route |
| `/ping google.com` | DNS |
| Ping from a PC on the LAN | NAT, or the PC's own IP settings |

If nothing answers at all, look at who is on the other end of the cable:

```routeros
/ip neighbor print
```

It lists devices that announce themselves (MikroTik, Cisco and others). **An empty list doesn't prove the cable is bad.** Many provider modems announce nothing.

## Common mistakes

- **Leaving PPPoE out of the `WAN` list.** The internet leaves through `pppoe-out1`, not `ether1`. The router can ping, but the LAN has no internet.
- **Typing something in `service-name` or `ac-name` "to fill it in".** If it doesn't match the provider's, PPPoE stays disconnected. Leave both empty.
- **Forgetting DNS with a static IP.** `8.8.8.8` answers but websites don't open. DHCP gives you DNS by itself, a static IP doesn't.
- **Pages load slowly or not at all on PPPoE, but ping works.** This is usually the MTU. PPPoE allows 1492 bytes, not 1500.
- **Saving a backup to "keep" the configuration.** RouterOS saves every change straight away. A backup is for recovery only.
- **Having no firewall on the WAN.** An empty router has no firewall rules. Add them before you connect it to the internet.

Manual: [DHCP client](https://manual.mikrotik.com/docs/network-management/dhcp/client/) · [PPPoE](https://manual.mikrotik.com/docs/virtual-private-networks/pppoe/) · [Neighbors](https://manual.mikrotik.com/docs/system-information-and-utilities/neighbor-discovery/) · [NAT](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/nat/)
