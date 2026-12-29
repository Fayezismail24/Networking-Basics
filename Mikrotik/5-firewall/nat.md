# NAT

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

NAT changes the IP address inside a packet as it passes through the router.

| Goal | Chain | Action |
| --- | --- | --- |
| LAN to internet, public IP can change | `srcnat` | `masquerade` |
| LAN to internet, fixed public IP | `srcnat` | `src-nat` |
| Internet to a server on the LAN (port forwarding) | `dstnat` | `dst-nat` |
| Send traffic to the router itself | `dstnat` | `redirect` |

Easy rule: **`srcnat` changes who sent it, `dstnat` changes where it goes.**

NAT is not a firewall. You still need [filter rules](chains-states.md).

## Commands

### Internet for the LAN

```routeros
/ip firewall nat add chain=srcnat out-interface-list=WAN action=masquerade comment="LAN to internet"
```

You only need this once. If you followed [Getting internet](../2-ip/internet-wan.md), you already have it.

**Masquerade or `src-nat`?** When the WAN link goes down or its IP changes, masquerade removes all its connections from the router's list. That is what you want when the public IP changes. If your public IP is fixed, `src-nat` is the better choice.

### One device uses its own public IP

`203.0.113.21` is an example. The rule must be **above** the masquerade rule.

```routeros
/ip firewall nat add chain=srcnat src-address=192.168.10.17 out-interface-list=WAN action=src-nat to-addresses=203.0.113.21 comment="Server public IP" place-before=[find comment="LAN to internet"]
```

### Port forwarding

Open one port to a web server at `192.168.10.20`:

```routeros
/ip firewall nat add chain=dstnat in-interface-list=WAN protocol=tcp dst-port=443 action=dst-nat to-addresses=192.168.10.20 to-ports=443 comment="Web server"
```

Lab with three routers. The PC behind R3 opens `10.128.100.131` on R2, and R2 sends it to the server at `192.168.0.10`:

![Topology with R1, R2, R3, a server and a PC](https://github.com/user-attachments/assets/fe4a4a77-8117-4c3d-90e3-ce6f135bc5c3)

```routeros
/ip firewall nat add chain=dstnat dst-address=10.128.100.131 protocol=tcp dst-port=80 action=dst-nat to-addresses=192.168.0.10 comment="Lab web server"
```

### Force the LAN to use the router's DNS

`redirect` is a type of **dstnat**. This catches devices that use their own DNS, such as `8.8.8.8`. Here `LAN` is the bridge from [the LAN page](../2-ip/lan-dhcp.md).

```routeros
/ip firewall nat add chain=dstnat in-interface=LAN protocol=udp dst-port=53 action=redirect to-ports=53 comment="DNS to the router"
/ip firewall nat add chain=dstnat in-interface=LAN protocol=tcp dst-port=53 action=redirect to-ports=53 comment="DNS to the router"
```

The router must be allowed to answer: see [DNS](../2-ip/dns.md).

## How to check

```routeros
/ip firewall nat print stats
/ip firewall connection print
```

- The counter goes up by one for each **new connection**, not for each packet.
- Test port forwarding from **outside**, for example a phone on mobile data.
- Test the DNS redirect from a PC: `nslookup nas.lan 8.8.8.8` should give your own static name.

## Common mistakes

- **Using `srcnat` for `redirect`.** It must be `dstnat`.
- **Port forwarding without a port.** With only an address, **every** port goes to the server, including the ones you use to manage the router.
- **Leaving out `out-interface-list=WAN` on masquerade.** Traffic between your own networks gets changed too.
- **Testing a port forward from inside the LAN.** It fails even when the rule is right, because the server answers the PC directly. The manual calls the fix "hairpin NAT".
- **Forwarding Remote Desktop or a camera to the whole internet.** Limit it with `src-address-list`, or better, use a VPN.
- **Changing a rule and seeing no difference.** Open connections keep the old NAT. Remove them or wait.
- **Using masquerade with two internet lines and an unstable main line.** When the main line comes back, some connections can leave without NAT. The manual's fix is a blackhole route as a backup.
- **Thinking `redirect` catches all DNS.** Browsers can use DNS over HTTPS, which looks like normal web traffic.

Manual: [NAT](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/nat/)
