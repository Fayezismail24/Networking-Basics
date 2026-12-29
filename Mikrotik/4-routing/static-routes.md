# Static routes

> Checked against the MikroTik manual. The two-router lab was run on RouterOS 7.20.7 (screenshots below). The failover example is not lab-tested yet.

## What it is

A route tells the router: **to reach this network, send the packet to this next router.**

| Route | Where it comes from |
| --- | --- |
| Connected | Added by itself when you put an IP address on an interface |
| Static | You add it |
| Default (`0.0.0.0/0`) | Used when nothing else matches. Usually the internet |

When several routes match, the router chooses in this order:

1. **The most specific network wins.** `/25` beats `/24`, and `/24` beats `/0`.
2. If two routes are for the same network, **the lowest distance wins.**

Example: a packet is going to `192.168.90.135`.

| Route | Gateway | Result |
| --- | --- | --- |
| `192.168.90.0/24` | 1.2.3.4 | Matches, but less specific |
| `192.168.90.128/25` | 5.6.7.8 | **Used** |

## Commands

### Lab: connect two networks

```text
LAN 1                R1                        R2                LAN 2
1.1.1.0/24 --- [B1  1.1.1.1]              [B2  2.2.2.2] --- 2.2.2.0/24
               [ether2  192.168.2.1] --- [ether2  192.168.2.2]
```

`B1` and `B2` are bridges that act as the LAN of each router.

**On R1**

```routeros
/interface bridge add name=B1
/ip address add address=1.1.1.1/24 interface=B1
/ip address add address=192.168.2.1/24 interface=ether2
/ip route add dst-address=2.2.2.0/24 gateway=192.168.2.2
```

**On R2**

```routeros
/interface bridge add name=B2
/ip address add address=2.2.2.2/24 interface=B2
/ip address add address=192.168.2.2/24 interface=ether2
/ip route add dst-address=1.1.1.0/24 gateway=192.168.2.1
```

The gateway is always **the other router's IP on the shared link**.

### Backup internet line

Two default routes with different distances. The second is used only when the first one stops working. If your main line uses DHCP or PPPoE, its route already exists, so add only the second one.

```routeros
/ip route add dst-address=0.0.0.0/0 gateway=192.168.0.1 distance=1 check-gateway=ping
/ip route add dst-address=0.0.0.0/0 gateway=192.168.100.1 distance=2
```

## How to check

```routeros
/ip route print

# From R1, using its LAN address as the source
/ping 2.2.2.2 src-address=1.1.1.1
/tool traceroute 2.2.2.2
```

The letters next to each route:

| Letter | Meaning |
| --- | --- |
| `A` | Active, in use |
| `S` or `s` | Static |
| `C` or `c` | Connected |
| `D` | Added automatically |
| `d` | Came from DHCP |

The new route must show `A` and `S`. If the `A` is missing, the router can't reach the gateway, or a better route exists.

R1 routes:

![R1 route list with the static route to 2.2.2.0/24](images/r1-routes.png)

R2 routes:

![R2 route list with the static route to 1.1.1.0/24](images/r2-routes.png)

Ping from R1 with the source address set:

![Ping from 1.1.1.1 to 2.2.2.2 works](images/r1-ping.png)

## Common mistakes

- **Adding the route on one router only.** The packet arrives, but the reply can't come back. Always add both directions.
- **Using your own IP as the gateway.** Use the other router's IP.
- **Pinging without `src-address`.** The router uses its link address, so the ping works even when the return route to your LAN is missing.
- **Using public addresses for a LAN.** `1.1.1.0/24` is fine in a closed lab, but it belongs to Cloudflare. R1 can't use the DNS server `1.1.1.1` here, because that is its own address. On a real network use `192.168.x.x`, `10.x.x.x` or `172.16.x.x` to `172.31.x.x`.
- **Trusting `check-gateway` to test the internet.** It only tests the next router. If the provider fails further away, the route stays active.
- **Giving both default routes the same distance.** The router then shares traffic between both lines instead of keeping one as a backup.

Manual: [How routes are chosen](https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/routing-decision/) · [Route settings](https://manual.mikrotik.com/docs/cli-reference/ip/route/)
