# Wireless tools: registration table, scan, snooper and WPS

> Checked against the MikroTik manual. Not lab-tested yet.

> These commands are for the older `wireless` package. For newer devices, see [Wireless basics](basics.md).

## What it is

| Tool | Question it answers | Disconnects users? |
| --- | --- | --- |
| Registration table | Who is connected, and how well? | No |
| Scan | Which networks are around me? | **Yes**, unless you use `background=yes` |
| Snooper | Which channel is the quietest? | **Yes** (from course notes) |
| WPS | How do I join a device without typing the password? | No |

## Commands

### Registration table

```routeros
/interface wireless registration-table print
/interface wireless registration-table print stats
```

![Registration table with two clients](https://github.com/user-attachments/assets/05e1bb70-a37d-4d95-8901-b4c3de6cf329)

In this example the first client has a signal of `-79` and receives at only 1 Mbps. The second has `-28` and works at 130 Mbps. Same access point, different distance.

On an access point the table shows the clients. On a station it shows the access point.

### Scan

```routeros
# Keeps users connected
/interface wireless scan wlan1 background=yes

# Full scan: disconnects users
/interface wireless scan wlan1
```

### Snooper

In WinBox: **Wireless > open the interface > Snooper > Start**.

```routeros
/interface wireless snooper snoop wlan1
```

| Column | Meaning |
| --- | --- |
| Of Freq. (%) | How busy the channel is. Lower is better |
| Of Traf. (%) | This network's or device's share of that traffic |
| Networks | How many Wi-Fi networks use the channel |
| Stations | How many devices use it |
| Signal | How strong they are where you stand |

(The manual does not explain these columns. They are from course notes.)

Choose the channel with the lowest use, but only from 1, 6 or 11 on 2.4 GHz.

### Noise floor

The noise floor is the background noise on the channel. **More negative is better.** About `-108` is quiet and `-85` is noisy (numbers from course notes).

```routeros
/interface wireless monitor wlan1 once
```

Look at the line `noise-floor`. What matters is the gap between signal and noise: a signal of `-60` with noise at `-107` gives 47 dB, which is good. The same `-60` with noise at `-80` gives only 20 dB. The snooper also shows the noise, in brackets in the Channel column (from course notes).

### WPS

WPS lets a device join by pushing a button. You have **2 minutes**.

```routeros
# Turn it off when you don't need it
/interface wireless set wlan1 wps-mode=disabled

# Let a printer join, using the button in software
/interface wireless set wlan1 wps-mode=push-button-virtual-only
/interface wireless wps-push-button wlan1

# The MikroTik is the client: push the button on the other router first
/interface wireless wps-client wlan1
```

## How to check

- **After changing the channel:** run the snooper again, and compare speed and signal in the registration table.
- **WPS:** the device appears in the registration table. Then turn WPS off again.

## Common mistakes

- **Scanning or snooping over the same Wi-Fi you are connected with.** You disconnect yourself. Use a cable.
- **Running the snooper in working hours.** Everyone on that radio loses Wi-Fi.
- **Looking for a WPS PIN.** MikroTik lists only the push button. There is no PIN option.
- **Not knowing WPS is already on.** Some models have it on by default: hAP lite, hAP, hAP ac lite, hAP ac and mAP lite. Anyone who can reach the button can join.
- **Judging Wi-Fi by signal only.** A strong signal on a crowded channel is still slow.

Manual: [Wireless interface](https://manual.mikrotik.com/docs/wireless/abgn/wireless-interface/) · [Troubleshooting](https://manual.mikrotik.com/docs/wireless/abgn/wireless-troubleshooting/)
