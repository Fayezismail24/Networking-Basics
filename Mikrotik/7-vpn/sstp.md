# SSTP

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

SSTP is a VPN that travels inside HTTPS, on **TCP port 443**. It works in hotels and offices that block other VPNs, and Windows has it built in.

| Connection | Certificate |
| --- | --- |
| MikroTik to MikroTik | Works without one, but only safe for a lab |
| Windows to MikroTik | **Required.** Windows always checks it |

Without a certificate the traffic is encrypted, but a fake server could pretend to be yours.

SSTP is slower than UDP-based VPNs such as WireGuard.

## Commands

### Lab: connect a branch to the main office

| | Main office (server) | Branch (client) |
| --- | --- | --- |
| Address the other side can reach | 192.168.0.30 | 192.168.0.19 |
| LAN | 192.168.50.0/24 | 192.168.60.0/24 |
| Tunnel address | 172.16.1.1 | 172.16.1.2 |

**On the server**

```routeros
/ip pool add name=sstp-pool ranges=172.16.1.10-172.16.1.50
/ppp profile add name=sstp-profile local-address=172.16.1.1 remote-address=sstp-pool

# The branch gets a fixed address, and the route to its LAN appears when it connects
/ppp secret add name=branch1 password=ChangeMe-123 service=sstp profile=sstp-profile remote-address=172.16.1.2 routes="192.168.60.0/24 172.16.1.2 1"

/interface sstp-server server set enabled=yes default-profile=sstp-profile authentication=mschap2
```

![SSTP server settings in WinBox](https://github.com/user-attachments/assets/fb9d423b-e170-4654-b99b-1c0632005f68)

Allow it in the firewall, **above** the rule that drops everything from the WAN. This uses the [basic firewall](../5-firewall/chains-states.md):

```routeros
/ip firewall filter add chain=input in-interface-list=WAN protocol=tcp dst-port=443 action=accept comment="Accept SSTP" place-before=[find comment="Drop the rest from WAN"]
```

**On the client**

```routeros
/interface sstp-client add name=sstp-out1 connect-to=192.168.0.30 user=branch1 password=ChangeMe-123 disabled=no
/ip route add dst-address=192.168.50.0/24 gateway=sstp-out1
```

This is a [split tunnel](ppp-basics.md): only traffic for the office LAN uses the VPN.

### With a certificate

Create the certificate first (see the manual link below), then:

```routeros
# Server
/interface sstp-server server set certificate=sstp-server

# MikroTik client
/interface sstp-client set sstp-out1 verify-server-certificate=yes
```

The name in `connect-to` must be the same as the name in the certificate.

## How to check

On the server:

```routeros
/ppp active print
/ip route print where dst-address=192.168.60.0/24
```

![Connected branch in Active Connections](https://github.com/user-attachments/assets/f120a828-1fcd-49dc-8880-1d2dc126680f)

On the client:

```routeros
/interface sstp-client monitor sstp-out1 once
/ip route print
/ping 172.16.1.1
```

Then ping from a PC in one LAN to a PC in the other. The route must show `A` (active).

## Common mistakes

- **Using your own tunnel address as the gateway.** The route shows `U` or `I` and never works. Use the tunnel interface, or the **other** side's address.
- **Using the pool for `local-address`.** The addresses change after each reconnect, and the route breaks.
- **Writing the network as `192.168.50.0/32`.** `/32` is a single address. A LAN is `/24`.
- **Adding the route on one side only.** Both routers need to know the other LAN.
- **Using the same LAN on both sides**, for example `192.168.88.0/24`. The routers can't tell them apart.
- **Using port 443 twice.** A port forward for a web server, or WebFig over HTTPS, takes the same port. Change one of them.
- **A wrong clock on the router.** The certificate then looks expired or not valid yet. Check `/system clock print`.

Manual: [SSTP](https://manual.mikrotik.com/docs/virtual-private-networks/sstp/) · [Certificates](https://manual.mikrotik.com/docs/authentication-authorization-accounting/certificates/)
