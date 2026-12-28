# ARP

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

ARP finds the **MAC address** that belongs to an **IP address** on the same network. A device asks "who has 192.168.10.1?" and the owner answers with its MAC. The router keeps the answers in its ARP table.

| Entry | How it is made |
| --- | --- |
| Dynamic | Learned by itself, and it can change |
| Static | You add it, and it stays until you remove it |

Each interface also has an **ARP mode**:

| Mode | The router answers |
| --- | --- |
| `enabled` | Everyone. This is the default |
| `reply-only` | Only devices that have a **static entry** in its table |
| `proxy-arp` | Also on behalf of devices in other networks |
| `disabled` | Nobody |

Static entries and `reply-only` work as a pair: the entry is the guest list, and `reply-only` is the guard at the door.

## Commands

**Turn on Safe Mode first (Ctrl+X).** `reply-only` can lock you out.

### Option A: add each device by hand

```routeros
# Add your own PC first
/ip arp add address=192.168.10.50 mac-address=AA:BB:CC:DD:EE:FF interface=LAN

# Then switch the mode
/interface bridge set LAN arp=reply-only
```

In WinBox you can also open a dynamic entry in **IP > ARP** and click **Make Static**:

![Make Static in the ARP list](https://github.com/user-attachments/assets/2e4a1eef-c355-41dc-bd6b-78342b34d5c1)

### Option B: let DHCP add them

```routeros
/ip dhcp-server set lan-dhcp add-arp=yes
/interface bridge set LAN arp=reply-only
```

Devices need to renew their address after this. Now a device that types its own IP by hand gets no access.

To allow **only devices you know**, make their leases static, then stop giving addresses to new ones:

```routeros
/ip dhcp-server set lan-dhcp address-pool=static-only
```

## How to check

```routeros
/ip arp print
/interface bridge print
```

- Entries added by DHCP have the `H` flag.
- Change your PC's IP by hand and ping the router or `8.8.8.8`. It should time out:

![Ping fails after changing the IP by hand](https://github.com/user-attachments/assets/4c54202f-6228-4cc9-afa8-c290c707808b)

## Common mistakes

- **Turning on `reply-only` before adding your own PC.** You lose access by IP. Connect by MAC address in WinBox to fix it.
- **Thinking option B blocks unknown devices.** With a normal pool, any device that asks DHCP still gets in. It only blocks IPs typed by hand, unless you add `static-only`.
- **Thinking static ARP stops all spoofing.** It protects the **router's** table only. A PC can still be fooled, and an attacker can copy an allowed MAC address.
- **Replacing a network card and forgetting the entry.** The new MAC address doesn't match, so the device goes offline.
- **Setting the mode on `ether2` when it is in a bridge.** Set it on the bridge.

Good for cameras, IP phones and small fixed networks. Avoid it where devices change often.

Manual: [ARP table](https://manual.mikrotik.com/docs/cli-reference/ip/arp/) · [Bridge ARP modes](https://manual.mikrotik.com/docs/cli-reference/interface/bridge/) · [DHCP server](https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-server/)
