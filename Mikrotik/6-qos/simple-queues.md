# Simple queues

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

A simple queue limits the speed of a **target**: one device, a network or an interface.

Values are written **upload/download**, as seen from the target. `max-limit=5M/25M` means 5 Mbps upload and 25 Mbps download.

| Setting | Meaning |
| --- | --- |
| `max-limit` | The most it can use |
| `limit-at` | The speed it is promised when the line is full. Needs a parent queue |
| `priority` | Who gets the **spare** speed first. 1 is highest, 8 is lowest |
| `parent` | The bigger queue that shares its speed |

Two rules to remember:

1. Queues are read **from top to bottom**, and a packet uses the first one that matches.
2. **FastTrack skips simple queues.** The MikroTik default configuration has it turned on.

## Commands

### Step 1: Turn off FastTrack

```routeros
/ip firewall filter disable [find action=fasttrack-connection]
```

An empty router has no FastTrack rule, so this changes nothing there. The router's CPU works harder without FastTrack.

### Limit one device

```routeros
/queue simple add name=pc-55 target=192.168.10.55/32 max-limit=3M/3M
```

![Simple queue in WinBox](https://github.com/user-attachments/assets/115f5512-6a80-447e-9d6b-091477ae658d)

### Guarantee speed for one device

The line here is 20 Mbps upload and 100 Mbps download. The server always gets at least 5M/20M, and more when the line is quiet.

```routeros
/queue simple add name=line target=192.168.10.0/24 max-limit=20M/100M
/queue simple add name=server parent=line target=192.168.10.20/32 limit-at=5M/20M max-limit=20M/100M priority=1/1
/queue simple add name=others parent=line target=192.168.10.0/24 limit-at=15M/80M max-limit=20M/100M priority=8/8
```

The `limit-at` values together must not be more than the parent's `max-limit`. Here 5+15=20 and 20+80=100.

## How to check

```routeros
/queue simple print stats
/ip firewall filter print where action=fasttrack-connection
```

- Run a speed test on the device. It should stop near the limit.
- The queue's counters must grow. **If they stay at 0, the queue isn't catching the traffic.**
- The FastTrack rule must show `X` (disabled).

Icon colours in WinBox:

| Colour | Use of `max-limit` |
| --- | --- |
| Green | 0 to 50% |
| Yellow | 51 to 75% |
| Red | 76 to 100% |

![Parent queue in red, child queues in green and yellow](https://github.com/user-attachments/assets/183d3a11-4559-4859-9fa3-b7fe5f87c041)

(The colours are from course notes. The current manual doesn't list them.)

## Common mistakes

- **Leaving FastTrack on.** The queue looks right but limits almost nothing.
- **Setting `limit-at` without a parent.** It has no effect. The router must know the total speed before it can promise a part of it.
- **Typing `2` instead of `2M`.** `2` means 2 bits per second.
- **Putting the whole-network queue above the single-device queue.** The device never reaches its own queue.
- **Setting the parent's `max-limit` above the real line speed.** The provider's router then decides who waits, not yours. Set it slightly below.
- **Thinking `priority` gives more speed.** It only decides who gets the spare speed first.
- **Testing on a free CHR.** The licence limits it to 1 Mbps. See [Licence](../1-system/licence.md).

Manual: [Simple queue](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/simple-queue/) · [limit-at and priority](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket/)
