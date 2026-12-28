# Wireless modes

> Checked against the MikroTik manual. Not lab-tested yet.

> These commands are for the older `wireless` package. For newer devices, see [Wireless basics](basics.md).

## What it is

The mode decides if the radio **gives** Wi-Fi or **connects to** Wi-Fi.

| Mode | What it does | Use it for |
| --- | --- | --- |
| `ap-bridge` | Access point, many clients | Normal Wi-Fi |
| `station` | Normal Wi-Fi client | Getting internet from another Wi-Fi |
| `station-bridge` | Client that works like a cable | Linking two buildings, MikroTik on both sides |
| `station-pseudobridge` | A workaround for the same job | Last choice, when the access point isn't MikroTik |

The difference is what happens to devices **behind** the station:

- **`station`**: can't be used in a bridge. The router uses NAT or routing instead.
- **`station-bridge`**: real Layer 2 link. Devices behind it get addresses from the main DHCP server.
- **`station-pseudobridge`**: changes MAC addresses to fake a bridge. IPv4 mostly works, other things may not.

## Commands

The security profile `home` is made in [Wireless basics](basics.md). It must be the same on both sides.

### Link two buildings like a cable

**Building 1 (access point)**

```routeros
/interface wireless set wlan1 mode=ap-bridge ssid=Link security-profile=home disabled=no
/interface bridge port add bridge=LAN interface=wlan1
```

**Building 2 (station)**

```routeros
/interface wireless set wlan1 mode=station-bridge ssid=Link security-profile=home disabled=no
/interface bridge port add bridge=LAN interface=wlan1
```

In building 2, turn off the DHCP server and don't use NAT. Everything comes from building 1. Give its bridge a different management address from building 1.

### Get internet from another Wi-Fi

```routeros
/interface wireless set wlan1 mode=station ssid=Other-WiFi security-profile=home disabled=no
/ip dhcp-client add interface=wlan1 disabled=no
/interface list member add list=WAN interface=wlan1
```

NAT is already on the `WAN` list: see [Getting internet](../2-ip/internet-wan.md).

## How to check

```routeros
/interface wireless monitor wlan1 once
/interface wireless registration-table print
```

- The station shows `connected-to-ess`.
- **Building link:** a PC in building 2 gets an address from building 1.
- **Internet from Wi-Fi:** `/ip dhcp-client print` shows `bound`.

## Common mistakes

- **Putting a `station` interface in a bridge.** It doesn't work properly. Use `station-bridge`.
- **Using `station-bridge` with another brand.** It works only with a MikroTik access point.
- **Thinking `station-bridge` needs WDS.** It doesn't. It only needs `bridge-mode=enabled` on the access point, which is the default.
- **Mixing old and new packages.** A `wireless` station can't use `station-bridge` with a `wifi` access point.
- **Leaving two DHCP servers on.** After linking the buildings they are one network, so keep only one.
- **Setting the frequency on the station.** It has no effect. The access point decides.

Manual: [Station modes](https://manual.mikrotik.com/docs/wireless/user-guides/wireless-station-modes/)
