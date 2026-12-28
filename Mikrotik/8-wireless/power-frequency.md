# Wireless power and frequency

> Checked against the MikroTik manual. Not lab-tested yet.

> These commands are for the older `wireless` package. For newer devices, see [Wireless basics](basics.md).

## What it is

### Frequency mode: which rules does the radio follow?

| Mode | Channels | Power | Use it |
| --- | --- | --- | --- |
| `regulatory-domain` (default) | Allowed in your country | Limited by your country | **Always** |
| `manual-txpower` | Allowed in your country | **No limit** | Only if you know the legal limit |
| `superchannel` | Everything the card can do | No limit | Closed labs only. Usually illegal |

Set the right `country`, or these limits mean nothing.

### Signal strength

Measured in dBm. **Closer to 0 is stronger.**

| Signal | Quality |
| --- | --- |
| -30 to -50 | Excellent |
| -50 to -60 | Good |
| -60 to -70 | Fair |
| -70 to -80 | Weak |
| Below -80 | Barely usable |

Two different numbers:

- **TX power** is how loud the radio talks, for example `20 dBm`. It is normally a **positive** number.
- **RX signal** is how loud the other side sounds when it arrives, for example `-55 dBm`. It is a **negative** number.

### Chains (MIMO)

A chain is one path for sending and receiving. More chains mainly give more **speed**. The speed is set by the weaker side: a phone with 1 chain uses 1 chain.

What `tx-power=20` means depends on the radio:

| Radio | Chains | Power per chain | Total power |
| --- | --- | --- | --- |
| 802.11n | 1 | 20 dBm | 20 dBm |
| 802.11n | 2 | 20 dBm | 23 dBm |
| 802.11n | 3 | 20 dBm | 25 dBm |
| 802.11ac | 1 | 20 dBm | 20 dBm |
| 802.11ac | 2 | 17 dBm | 20 dBm |
| 802.11ac | 3 | 15 dBm | 20 dBm |

So on 802.11n you set the power **per chain**, and on 802.11ac you set the **total**.

### DFS: sharing 5 GHz with radar

Some 5 GHz channels are also used by weather and airport radar. The access point must listen before it uses them, and leave if it hears radar.

| Channels | Radar check |
| --- | --- |
| 36 to 48 | No |
| 52 to 64, and 100 to 144 | Yes |
| 149 and up | Usually no, but not allowed in every country |

The check normally takes about 1 minute. Around 5600 to 5650 MHz (channels 120 to 128) it can take up to **10 minutes**.

The channel rules come from your country, so check yours.

## Commands

```routeros
# Follow the law (change country to your own)
/interface wireless set wlan1 frequency-mode=regulatory-domain country=latvia

# Which channels and power are allowed here?
/interface wireless info allowed-channels wlan1

# 5 GHz: choose a channel by itself, but skip the radar ones
/interface wireless set wlan2 frequency=auto skip-dfs-channels=all
```

Lower the power when access points are close together:

```routeros
/interface wireless set wlan1 tx-power-mode=all-rates-fixed tx-power=15
```

**Never set it above what the card supports. It can damage the card.** To go back:

```routeros
/interface wireless set wlan1 tx-power-mode=default
```

## How to check

```routeros
/interface wireless monitor wlan1 once
/interface wireless registration-table print stats
```

- `monitor` shows the channel and power in use.
- Look at `signal-strength` in the registration table while you stand where people work.

## Common mistakes

- **Thinking `manual-txpower` keeps you legal.** It removes the power limit. You are responsible for it.
- **Turning the power up to fix weak Wi-Fi.** The phone hears the router, but the router can't hear the phone. Add an access point instead.
- **Reading `-70` as better than `-50`.** It is weaker.
- **Panicking when 5 GHz doesn't start straight away.** It may be checking for radar. Wait, or skip the DFS channels.
- **Expecting more chains to fix a bad signal.** They mainly add speed.
- **Using `superchannel` to "get more channels".** It can disturb radar and other services.

Manual: [Wireless interface](https://manual.mikrotik.com/docs/wireless/abgn/wireless-interface/) · [All settings](https://manual.mikrotik.com/docs/cli-reference/interface/wireless/)
