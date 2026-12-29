# Torch

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

Torch shows the traffic passing through one interface **right now**: who is talking, to where, on which port, and how fast.

Use it to answer "who is using all the internet?"

On the **LAN** interface:

| Column | Meaning |
| --- | --- |
| `SRC-ADDRESS` | The device on your LAN |
| `DST-ADDRESS` | What it is talking to |
| `TX` | The device's **download** |
| `RX` | The device's **upload** |

This feels backwards, but it is from the router's side: the router *sends* what the device downloads.

## Commands

`LAN` is the bridge from [the LAN page](../2-ip/lan-dhcp.md). Press Ctrl+C to stop.

```routeros
# Everything on the LAN
/tool torch interface=LAN

# One device
/tool torch interface=LAN src-address=192.168.10.55/32

# Only web traffic
/tool torch interface=LAN ip-protocol=tcp port=443
```

In WinBox: **Tools > Torch**. You can also right-click an interface, or use the **Torch** button inside a queue.

### Find who is using the line

1. Run Torch on the LAN bridge.
2. Sort by `TX` in WinBox, or look for the highest value.
3. Note the `SRC-ADDRESS`.
4. Find its name in `/ip dhcp-server lease print`.
5. Limit it with a [simple queue](simple-queues.md).

## How to check

Start a download on your own PC, then find its IP in Torch. `TX` should be close to your download speed.

## Common mistakes

- **Running Torch on the WAN.** After NAT, every device shows as the router's public IP. Use the LAN side.
- **Using Torch to prove a queue works.** Torch turns FastTrack **off** while it runs. The queue can work while you watch, then stop when you close Torch. Check with a speed test and Torch closed.
- **Filtering a LAN device with `dst-address`.** Use `src-address` on the LAN interface.
- **Seeing traffic in Torch and thinking the firewall let it in.** Torch shows incoming packets **before** the firewall drops them.
- **Looking for "invalid" connections in Torch.** Torch doesn't show connection states. Use the counters in `/ip firewall filter print stats`.
- **Looking for old traffic.** Torch only shows the present. It has no history.

Manual: [Torch](https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/torch/)
