# Burst and PCQ

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

- **Burst** lets a user go faster than the limit for a few seconds, so web pages open quickly. Long downloads go back to the normal limit.
- **PCQ** gives every device its own share with **one** queue, instead of one queue per device.

**Turn off FastTrack first**, as for all [simple queues](simple-queues.md).

### Burst settings

| Setting | Meaning |
| --- | --- |
| `burst-limit` | The top speed during a burst |
| `burst-threshold` | The burst stops when the **average** speed reaches this |
| `burst-time` | How many seconds are used to calculate the average. **This is not how long the burst lasts** |

Longest burst = `burst-threshold` x `burst-time` / `burst-limit`

### PCQ settings

| Setting | Meaning |
| --- | --- |
| `pcq-classifier` | How to separate devices: `dst-address` for download, `src-address` for upload |
| `pcq-rate` | Speed for **each** device. `0` means share equally, with no fixed limit |

## Commands

### Burst

Normal speed 10 Mbps, burst up to 20 Mbps:

```routeros
/queue simple add name=pc-60 target=192.168.10.60/32 max-limit=10M/10M burst-limit=20M/20M burst-threshold=8M/8M burst-time=16s/16s
```

The burst lasts about 8 x 16 / 20 = **6 seconds**.

### PCQ: the same limit for every device

Each device gets 5 Mbps upload and 10 Mbps download:

```routeros
/queue type add name=pcq-up kind=pcq pcq-classifier=src-address pcq-rate=5M
/queue type add name=pcq-down kind=pcq pcq-classifier=dst-address pcq-rate=10M
/queue simple add name=lan-pcq target=192.168.10.0/24 queue=pcq-up/pcq-down
```

![New PCQ queue type in WinBox](https://github.com/user-attachments/assets/4711b484-8e2a-44b0-8857-ba6836d93d6a)

### PCQ: share the line equally

This uses the two built-in types, which have `pcq-rate=0`. Use it **instead of** the example above.

```routeros
/queue simple add name=lan-share target=192.168.10.0/24 max-limit=20M/100M queue=pcq-upload-default/pcq-download-default
```

One active device can use the whole line. With four busy devices, each gets about a quarter.

## How to check

```routeros
/queue simple print stats
/queue type print
```

- **Burst:** start a large download. The speed is high for a few seconds, then drops to `max-limit`.
- **PCQ:** run a speed test on two devices at the same time. `pcq-queues` shows how many devices are active.

## Common mistakes

- **Thinking `burst-time=16s` means a 16-second burst.** Use the formula above.
- **Setting `burst-threshold` above `max-limit`.** The burst keeps coming back. With `max-limit=512k`, `burst-limit=4M` and `burst-threshold=2M`, a user averages about 2 Mbps, not 512k. Keep the threshold **below** `max-limit`.
- **Swapping the PCQ classifiers.** Download is `dst-address` and upload is `src-address`. If you swap them, the speed is shared between websites, not devices.
- **Writing the queue types in the wrong order.** It is `queue=upload/download`.
- **Using `pcq-rate=0` without `max-limit`.** The router doesn't know the size of the line, so it has nothing to share.
- **Using PCQ to protect one important device.** PCQ treats everyone the same. For that, use `limit-at` in [simple queues](simple-queues.md).

Manual: [Burst](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/queue-burst/) · [PCQ example](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/pcq-example/) · [PCQ settings](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/queue-types/pcq/)
