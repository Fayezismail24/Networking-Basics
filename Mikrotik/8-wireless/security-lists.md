# Wireless security, access list and connect list

> Checked against the MikroTik manual. Not lab-tested yet.

> These commands are for the older `wireless` package. For newer devices, see [Wireless basics](basics.md).

## What it is

| Setting | Used by | Question it answers |
| --- | --- | --- |
| Security profile | Both | What is the password and encryption? |
| Access list | Access point | Which devices may join **me**? |
| Connect list | Station | Which access points may **I** join? |
| `default-authentication` | Both | What happens if no rule matches? |
| `default-forwarding` | Access point | Can Wi-Fi devices talk to each other? |

Both lists are read from top to bottom, and only the first matching rule is used.

What `default-authentication` does on an access point:

| Setting | Device has a rule | Device has no rule |
| --- | --- | --- |
| `yes` (default) | The rule decides | **Can join**, with the password |
| `no` | The rule decides | **Can't join** |

## Commands

### Security profile

Use WPA2 with AES only:

```routeros
/interface wireless security-profiles add name=home mode=dynamic-keys authentication-types=wpa2-psk unicast-ciphers=aes-ccm group-ciphers=aes-ccm wpa2-pre-shared-key=ChangeMe-12345
/interface wireless set wlan1 security-profile=home
```

### Allow only known devices

**Do this from a cable, or add your own device first.**

```routeros
/interface wireless access-list add interface=wlan1 mac-address=AA:BB:CC:DD:EE:FF comment="Laptop"
/interface wireless set wlan1 default-authentication=no
```

### Block one device

```routeros
/interface wireless access-list add interface=wlan1 mac-address=AA:BB:CC:DD:EE:01 authentication=no comment="Blocked"
```

### Refuse weak signals

Pushes far-away devices to look for a closer access point:

```routeros
/interface wireless access-list add interface=wlan1 signal-range=-75..120
/interface wireless access-list add interface=wlan1 signal-range=-120..-76 authentication=no
```

You need **both** rules. The first matches good signals, so the router keeps watching the device after it joins.

### Allow a device only at certain times

This laptop gets Wi-Fi from Monday to Friday, 09:00 to 17:00:

```routeros
/interface wireless access-list add interface=wlan1 mac-address=AA:BB:CC:DD:EE:03 time=9h-17h,mon,tue,wed,thu,fri comment="Work hours"
/interface wireless access-list add interface=wlan1 mac-address=AA:BB:CC:DD:EE:03 authentication=no comment="Blocked at other times"
```

You need **both** rules. Outside those hours the first one doesn't match, and without the second the device can still join. Check `/system clock print` first.

### Give one device its own password

Everyone else keeps the normal password. If this device is lost, you change only this one.

```routeros
/interface wireless access-list add interface=wlan1 mac-address=AA:BB:CC:DD:EE:04 private-pre-shared-key=ChangeMe-67890 comment="Printer"
```

### Guest Wi-Fi: devices can't see each other

```routeros
/interface wireless set wlan1 default-forwarding=no
```

This only separates devices on the **same** Wi-Fi interface. To keep guests away from your LAN, use a [VLAN and firewall rule](../3-vlans/vlans.md).

### Station: connect only to my access point

```routeros
/interface wireless connect-list add interface=wlan1 mac-address=AA:BB:CC:DD:EE:02 connect=yes security-profile=home
/interface wireless set wlan1 default-authentication=no
```

Put your preferred access point at the top and the backup under it.

To leave an access point when its signal gets weak, add a signal range to the rule:

```routeros
/interface wireless connect-list set [find mac-address=AA:BB:CC:DD:EE:02] signal-range=-70..120
```

Don't do this on a remote link with no backup. If the signal drops below `-70`, the station disconnects.

![Connect list rule in WinBox](https://github.com/user-attachments/assets/3abec09e-77b9-4247-846a-60bb54288e15)

### Company login (WPA2 Enterprise)

Each person logs in with their own username instead of one shared password. The access point doesn't check the login itself. It asks a **RADIUS** server, for example MikroTik User Manager.

This is only the access point side. `192.168.10.5` is the RADIUS server:

```routeros
/radius add address=192.168.10.5 secret=ChangeMe-Radius1 service=wireless
/interface wireless security-profiles add name=company mode=dynamic-keys authentication-types=wpa2-eap
/interface wireless set wlan1 security-profile=company
```

The server also needs users and a certificate. The manual has the [full guide](https://manual.mikrotik.com/docs/wireless/user-guides/enterprise-wireless-security-user/).

## How to check

```routeros
/interface wireless security-profiles print
/interface wireless access-list print
/interface wireless registration-table print
```

- An allowed device connects, and one without a rule doesn't.
- The registration table shows the comment of the rule that let the device in.

## Common mistakes

- **Looking for WPA3 here.** The `wireless` package has only WPA and WPA2. WPA3 needs the `wifi` package.
- **Ticking WPA and TKIP "for compatibility".** They are old and weak. Use WPA2 and AES.
- **Setting an SSID in the connect list and seeing no effect.** It only works when the SSID on the interface itself is **empty**.
- **Trusting a MAC address list as security.** A MAC address can be copied. It is an extra, not a replacement for the password.
- **Changing the access list in working hours.** Everyone on that access point is disconnected for a moment and joins again.
- **Phones that stop matching their rule.** Many phones use a random MAC address. Turn that off for this network.
- **Turning off `default-authentication` on a remote link first.** You lose the link. Add the other side to the list before that.
- **Using only the first signal rule.** With `default-authentication=yes`, weak devices still join.
- **Looking for client isolation in the security profile.** It isn't there. It is `default-forwarding` on the interface, or `forwarding` in the access list.

Manual: [Access list, connect list and security profiles](https://manual.mikrotik.com/docs/wireless/abgn/wireless-interface/)
