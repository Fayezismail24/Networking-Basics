# Wireless basics

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

### Two wireless systems

MikroTik has two, with **different menus and commands**. Check yours first.

| | `wireless` (older) | `wifi` (newer) |
| --- | --- | --- |
| Menu | `/interface wireless` | `/interface wifi` |
| Interface name | `wlan1` | `wifi1` |
| Devices | hAP lite, hAP, hAP ac lite, and most older ones | Wi-Fi 6 and 7, such as hAP ax² and hAP ax³ |
| Best security | WPA2 | WPA3 |

Some Wi-Fi 5 devices, such as the hAP ac² and hAP ac³, can use either. The other pages in this folder are about `wireless`, which is what the MTCNA course notes use.

### Bands

| | 2.4 GHz | 5 GHz |
| --- | --- | --- |
| Range | Longer, better through walls | Shorter |
| Speed | Slower | Faster |
| Crowded | Very | Less |

| Standard | Band | Maximum speed |
| --- | --- | --- |
| 802.11b | 2.4 GHz | 11 Mbps |
| 802.11g | 2.4 GHz | 54 Mbps |
| 802.11a | 5 GHz | 54 Mbps |
| 802.11n | 2.4 and 5 GHz | 600 Mbps |
| 802.11ac | 5 GHz | 6933 Mbps |

These are limits on paper. Real speed is much lower.

### Channels

On 2.4 GHz the channels overlap. Use only **1, 6 and 11**, which don't touch each other:

| Channel | Frequency |
| --- | --- |
| 1 | 2412 MHz |
| 6 | 2437 MHz |
| 11 | 2462 MHz |

![2.4 GHz channels and how they overlap](https://github.com/user-attachments/assets/04ba4c31-16d7-4943-adfd-f6e16e353e2e)

On 5 GHz, the 20 MHz channels don't overlap:

| Channels | Frequencies |
| --- | --- |
| 36, 40, 44, 48 | 5180, 5200, 5220, 5240 MHz |
| 52, 56, 60, 64 | 5260, 5280, 5300, 5320 MHz |
| 100, 104 and so on up to 140 | 5500, 5520 and so on up to 5700 MHz |

MikroTik asks for the frequency, not the channel. To work it out on 5 GHz: **5000 + channel × 5**. Channel 36 is 5000 + 180 = 5180. Your country setting decides which ones you may use, and some must [check for radar](power-frequency.md) first.

**Channel width:** wider is faster, but picks up more interference. Use 20 MHz on 2.4 GHz. On 5 GHz, 40 or 80 MHz is fine when the air is quiet.

## Commands

### An access point with `wireless`

```routeros
/interface wireless security-profiles add name=home mode=dynamic-keys authentication-types=wpa2-psk wpa2-pre-shared-key=ChangeMe-12345

# Change country to your own
/interface wireless set wlan1 mode=ap-bridge ssid=Office band=2ghz-b/g/n channel-width=20mhz frequency=2437 country=latvia security-profile=home wps-mode=disabled disabled=no

# Join it to the LAN
/interface bridge port add bridge=LAN interface=wlan1
```

### An access point with `wifi`

```routeros
# Change country to your own
/interface wifi set [find default-name=wifi1] configuration.mode=ap configuration.ssid=Office configuration.country=Latvia security.authentication-types=wpa2-psk,wpa3-psk security.passphrase=ChangeMe-12345 disabled=no
/interface bridge port add bridge=LAN interface=wifi1
```

`LAN` is the bridge from [the LAN page](../2-ip/lan-dhcp.md). With the default configuration, the Wi-Fi is already in the bridge.

### Radio name

A label for the device, so you can recognise it in the [registration table](tools.md) of other MikroTik devices. Phones and laptops don't show it. They only show the SSID.

```routeros
/interface wireless set wlan1 radio-name=AP-Office-1
```

## How to check

```routeros
/interface wireless monitor wlan1 once
/interface wireless registration-table print
```

- The status is `running-ap`.
- Your phone connects, gets an address and opens a website.

## Common mistakes

- **Copying `/interface wireless` commands to a Wi-Fi 6 router.** That router uses `/interface wifi`.
- **Using channels like 3 or 8.** They overlap two clean channels and make both worse.
- **Using 40 MHz on 2.4 GHz.** It covers most of the band.
- **Forgetting to add Wi-Fi to the bridge.** Phones connect but get no address.
- **Leaving the `default` security profile.** It has **no password**.
- **A Wi-Fi password shorter than 8 characters.** WPA2 doesn't accept it.

Next: [Modes](modes.md) · [Security and lists](security-lists.md) · [Power and frequency](power-frequency.md) · [Tools](tools.md)

Manual: [Which wireless section is for my device?](https://manual.mikrotik.com/docs/wireless/) · [Wireless interface](https://manual.mikrotik.com/docs/wireless/abgn/wireless-interface/) · [Wi-Fi 6 access point](https://manual.mikrotik.com/docs/wireless/wifi/configuring-standalone-access-point/)
