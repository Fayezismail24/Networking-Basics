# PPPoE server

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

PPPoE makes customers log in with a username and password before they get internet. Internet providers use it to control each customer: address, speed, and on or off.

- **Server:** the provider's router. That is this page.
- **Client:** the customer's router. See [Getting internet](../2-ip/internet-wan.md).

PPPoE works only on the same local network (Layer 2). It is **not a VPN** and does not protect traffic.

### How a client finds the server

This happens before the username and password are checked:

| Step | Packet | Who sends it | Meaning |
| --- | --- | --- | --- |
| 1 | PADI | Client, to everyone | Is there a PPPoE server here? |
| 2 | PADO | Server | Yes, here I am |
| 3 | PADR | Client | I want to connect to you |
| 4 | PADS | Server | OK, this is your session number |

Then PPP checks the username and password and gives the address. A **PADT** packet from either side ends the session.

This helps you find a fault. If the client's `scan` shows no server, the problem is in steps 1 and 2: cable, port or VLAN. If it shows the server but the login fails, look at the username and password.

## Commands

Customers are connected to `ether3`. The provider router already has internet and [NAT](../5-firewall/nat.md) on the `WAN` list.

`ether3` must have **no IP address, no DHCP server and no bridge**. Otherwise people can get online without logging in.

```routeros
# 1. Addresses for customers
/ip pool add name=pppoe-pool ranges=10.0.0.10-10.0.0.100

# 2. One profile per speed plan (upload/download)
/ppp profile add name=plan-10M local-address=10.0.0.1 remote-address=pppoe-pool dns-server=1.1.1.1 rate-limit=5M/10M only-one=yes

# 3. One secret per customer
/ppp secret add name=customer1 password=ChangeMe-123 service=pppoe profile=plan-10M

# 4. Turn on the server
/interface pppoe-server server add service-name=internet interface=ether3 default-profile=plan-10M one-session-per-host=yes disabled=no
```

![New PPPoE service in WinBox](https://github.com/user-attachments/assets/e16839cd-2fcc-454a-97d2-4a4d115f76a0)

### Everyday jobs

```routeros
# Stop a customer who didn't pay
/ppp secret disable customer1
/ppp active remove [find name=customer1]

# Always give a customer the same address
/ppp secret set customer1 remote-address=10.0.0.200
```

## How to check

On the server:

```routeros
/ppp active print
/interface pppoe-server print
/queue simple print where dynamic
```

On the client router:

```routeros
# Which PPPoE servers can I see?
/interface pppoe-client scan ether1

/interface pppoe-client monitor pppoe-out1 once
```

The client should show `connected` and an address from the pool.

## Common mistakes

- **Putting the server on the WAN port.** It goes on the port where the **customers** are.
- **Forgetting `disabled=no`.** The server exists but doesn't answer.
- **Writing `service=` with your own service name.** In a secret it must be `service=pppoe`.
- **Only disabling the secret.** The customer stays online until the session ends. Remove the active connection too.
- **Giving a fixed address from inside the pool.** Someone else may already have it. Choose one outside the pool.
- **Pages load slowly but ping works.** PPPoE allows 1492 bytes, not 1500. Keep `change-tcp-mss` on in the profile, or leave the default.
- **Speed limits don't work.** Turn off [FastTrack](../6-qos/simple-queues.md).

Manual: [PPPoE](https://manual.mikrotik.com/docs/virtual-private-networks/pppoe/) · [PPP users and profiles](https://manual.mikrotik.com/docs/authentication-authorization-accounting/ppp-aaa/)
