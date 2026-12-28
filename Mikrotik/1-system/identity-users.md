# Identity and users

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

- **Identity** is the router's name. You see it in WinBox, in the CLI prompt and in neighbor discovery.
- **Users** are the accounts that manage the router. Each user belongs to one **group**.
- A group is a list of **policies** (permissions).

There are three built-in groups:

| Group | Can do |
| --- | --- |
| `full` | Everything |
| `write` | Change the configuration, but not manage users |
| `read` | View the configuration, but also reboot and see passwords |

The policies you will use most:

| Policy | Allows |
| --- | --- |
| `winbox`, `web`, `ssh`, `telnet`, `ftp`, `api`, `rest-api` | Logging in with that method |
| `local` | Logging in on the local console |
| `read` | Viewing the configuration |
| `write` | Changing the configuration (add `read` too, it is not included) |
| `policy` | Managing users. High risk |
| `sensitive` | Seeing passwords and keys |
| `password` | Changing your own password |
| `reboot` | Rebooting the router |
| `test` | Ping, traceroute, bandwidth test |
| `sniff` | Packet sniffer and torch |

## Commands

```routeros
# Name the router
/system identity set name=CORE-RTR-01

# A real read-only group and a user in it
/user group add name=readonly policy=read,winbox,ssh
/user add name=viewer group=readonly password="ChangeMe-123"

# Let a user log in only from the office network
/user set viewer address=192.168.88.0/24
```

## How to check

```routeros
/system identity print
/user print
/user group print
/user active print
```

Log in as `viewer` and try to change something. It should fail with `not enough permissions`.

## Common mistakes

- **Giving someone the `read` group and thinking it is harmless.** It includes `reboot` and `sensitive`. Make your own group.
- **Everyone sharing `admin`.** Create one account per person, so the log shows who did what.
- **Leaving every router named `MikroTik`.** You can't tell them apart in WinBox.

Manual: [User](https://manual.mikrotik.com/docs/authentication-authorization-accounting/user/) · [Identity](https://manual.mikrotik.com/docs/system-information-and-utilities/identity/)
