# PPP and VPN basics

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

PPP connects two points with a **username and password**. PPPoE, SSTP, L2TP and PPTP are all built on it, so on MikroTik they are set up almost the same way.

You always build four parts, in this order:

| Part | What it does | Menu |
| --- | --- | --- |
| 1. Pool | The addresses to give out | `/ip pool` |
| 2. Profile | Shared settings: gateway, pool, speed | `/ppp profile` |
| 3. Secret | One user: name, password, profile | `/ppp secret` |
| 4. Server | Turns the service on | Different for each service |

### Which one to use?

| Protocol | Port | Encrypted | Use it for |
| --- | --- | --- | --- |
| PPPoE | None, it works on the local network only | Not by default | Internet providers and their customers |
| SSTP | TCP 443 | Yes, but use a certificate | Networks that block other VPNs |
| L2TP with IPsec | UDP 500, 4500, 1701 and ESP | Yes | Windows, phones, office to office |
| L2TP alone | UDP 1701 | **No** | Avoid it over the internet |
| PPTP | TCP 1723 and GRE | **Weak** | Exam questions only. Don't use it |
| WireGuard | One UDP port you choose | Yes | New VPNs. Fast and simple |

WireGuard is built into v7, but it uses keys, not PPP users.

### How the password is checked

| Method | How it works | Use it? |
| --- | --- | --- |
| PAP | Sends the password as plain text | No |
| CHAP | Proves the password without sending it | Better than PAP |
| MSCHAPv2 | Microsoft's version of CHAP. MPPE encryption needs it | Yes, choose this one |

**MPPE** is the encryption built into PPP. PPTP uses it, and it is weak today. You turn it on with `use-encryption=yes` in the profile, or use the built-in profile `default-encryption`. SSTP ignores this setting because it uses TLS.

### PPTP and NAT

PPTP sends its data over GRE, which has no port numbers, so NAT needs help to follow it. That is the **NAT helper** called `pptp`, in `/ip firewall service-port`. It matters only when PPTP goes through your router's NAT.

### Full tunnel or split tunnel?

| | Full tunnel | Split tunnel |
| --- | --- | --- |
| What goes through the VPN | Everything, including the internet | Only the office networks |
| Good | You control and protect all traffic | Faster, and less load on the office line |
| Bad | Slower | Other traffic isn't protected by the VPN |
| On a MikroTik client | `add-default-route=yes` | `add-default-route=no` plus a [static route](../4-routing/static-routes.md) |

## Commands

The first three parts. This profile works for SSTP or L2TP:

```routeros
/ip pool add name=vpn-pool ranges=172.16.1.10-172.16.1.50
/ppp profile add name=vpn local-address=172.16.1.1 remote-address=vpn-pool
/ppp secret add name=user1 password=ChangeMe-123 service=sstp profile=vpn
```

Useful extras in the profile:

```routeros
# 5 Mbps upload and 10 Mbps download for each user
/ppp profile set vpn rate-limit=5M/10M

# One connection at a time for each user
/ppp profile set vpn only-one=yes
```

`rate-limit` creates a simple queue, so [FastTrack](../6-qos/simple-queues.md) must be off.

See the NAT helpers:

```routeros
/ip firewall service-port print
```

Next, turn on a server: [PPPoE](pppoe.md) or [SSTP](sstp.md).

## How to check

```routeros
/ppp active print
/ppp secret print
/log print where topics~"ppp"
```

`/ppp active print` shows who is connected now, and from where.

## Common mistakes

- **Making a pool but not putting it in the profile.** Users connect without an address, or not at all.
- **Using a pool for `local-address`.** The router's own tunnel address then changes with each connection, and static routes break. Use one fixed address.
- **Putting `local-address` inside the pool range.** The router could give its own address to a user.
- **Writing the server's name in `service=`.** It must be the type: `pppoe`, `sstp`, `l2tp`, `pptp`, `ovpn` or `any`.
- **Looking for WinBox or Wi-Fi users in Secrets.** Secrets are only for PPP services. Router users are in `/user`.
- **Using the `default` profile for PPTP or L2TP and thinking it is encrypted.** It isn't. Use IPsec with L2TP, and don't use PPTP.
- **Changing a profile and seeing no difference.** The user has to disconnect and connect again.

Manual: [PPP users and profiles](https://manual.mikrotik.com/docs/authentication-authorization-accounting/ppp-aaa/) · [L2TP and IPsec](https://manual.mikrotik.com/docs/virtual-private-networks/l2tp/) · [WireGuard](https://manual.mikrotik.com/docs/virtual-private-networks/wireguard/) · [PPTP](https://manual.mikrotik.com/docs/virtual-private-networks/pptp/) · [NAT helpers](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/nat/)
