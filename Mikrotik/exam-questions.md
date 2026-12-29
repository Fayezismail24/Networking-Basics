# Exam questions

> Answers checked against the MikroTik manual. Try to answer before you open them.

- [Questions from the course](#questions-from-the-course)
- [Practice questions](#practice-questions)

If your exam is based on RouterOS v6, remember one difference: a v6 export shows passwords unless you add `hide-sensitive`. On v7 they are hidden.

## Questions from the course

### 1. Which option should you use to block **one specific address** from your router's web interface?

- A. Group setting for System users
- B. Firewall filter, chain input
- C. Firewall filter, chain forward
- D. WWW service in IP Services

<details>
<summary>Answer</summary>

**B. Firewall filter, chain input**

The web interface is on the router itself, so the traffic is `input`. The WWW service can only list who **is** allowed, not block one address.

See [Chains and states](5-firewall/chains-states.md).

</details>

### 2. Which settings are necessary in `/queue simple` to limit bandwidth?

- A. Target address, max-limit, dst-address
- B. Max-limit
- C. Target address, dst-address
- D. Target address, max-limit

<details>
<summary>Answer</summary>

**D. Target address and max-limit**

The queue needs to know **who** to limit and **how much**. `dst-address` is optional.

See [Simple queues](6-qos/simple-queues.md).

</details>

### 3. Which users are listed in the Secrets window of the PPP menu? Choose all that apply.

- A. PPTP users
- B. WinBox users
- C. L2TP users
- D. Wireless users
- E. PPPoE users
- F. HotSpot users

<details>
<summary>Answer</summary>

**A, C and E. PPTP, L2TP and PPPoE users**

Secrets are only for PPP services. WinBox users are in `/user`, and HotSpot users are in `/ip hotspot user`.

See [PPP basics](7-vpn/ppp-basics.md).

</details>

### 4. You have an 802.11b/g wireless card. Which frequencies can you use? Choose all that apply.

- A. 5800 MHz
- B. 2412 MHz
- C. 5210 MHz
- D. 2422 MHz
- E. 2327 MHz

<details>
<summary>Answer</summary>

**B and D. 2412 and 2422 MHz**

802.11b/g works only on 2.4 GHz. 2327 MHz is outside the Wi-Fi channels.

See [Wireless basics](8-wireless/basics.md).

</details>

### 5. What is the wireless `connect-list` used for? Choose all that apply.

- A. Preventing communication between clients
- B. Specifying access points **not** to connect to
- C. Configuring the SSID on the interface
- D. Specifying access points to connect to

<details>
<summary>Answer</summary>

**B and D**

Each rule has `connect=yes` or `connect=no`. The interface's SSID is set on the interface itself. Blocking client-to-client traffic is `default-forwarding`.

(The old course note also marked C. The manual doesn't support that.)

See [Security and lists](8-wireless/security-lists.md).

</details>

### 6. Netinstall can be used to... True or false?

- A. Install a package for a different hardware architecture
- B. Reinstall RouterOS without losing the licence
- C. Keep the configuration but reset a lost admin password
- D. Install a different RouterOS version, newer or older

<details>
<summary>Answer</summary>

**A false, B true, C false, D true**

C is false because the users are part of the configuration. If you keep the configuration, you keep the lost password too.

See [Reset and Netinstall](1-system/reset-netinstall.md).

</details>

## Practice questions

Written from these notes. They are **not** real exam questions.

**System**

### 7. You need to move a configuration to a **different** MikroTik model. Backup or export?

<details>
<summary>Answer</summary>

**Export**

A backup is meant for the same router. An export is plain text that you can edit for the new model.

See [Backup and export](1-system/backup-export.md).

</details>

### 8. What is the licence of a MikroTik router tied to?

- A. MAC address
- B. Serial number
- C. Software ID
- D. IP address

<details>
<summary>Answer</summary>

**C. Software ID**

It is linked to the router's storage. On CHR it is the System ID.

See [Licence](1-system/licence.md).

</details>

### 9. You upgraded RouterOS. What else should you upgrade on MikroTik hardware?

<details>
<summary>Answer</summary>

**RouterBOOT, the boot loader**

Use `/system routerboard upgrade`, then reboot.

See [Upgrade and packages](1-system/upgrade-packages.md).

</details>

**IP services**

### 10. You set `allow-remote-requests=yes`. What must you block from the internet?

<details>
<summary>Answer</summary>

**Port 53, both UDP and TCP**

The router now answers DNS on every interface, including the WAN.

See [DNS](2-ip/dns.md).

</details>

### 11. An interface has `arp=reply-only`. Which devices can use the router?

<details>
<summary>Answer</summary>

**Only devices with a static ARP entry, or one added by DHCP**

The router doesn't learn new devices by itself in this mode.

See [ARP](2-ip/arp.md).

</details>

### 12. DHCP gives devices an IP address, but no gateway. What is missing?

<details>
<summary>Answer</summary>

**The DHCP network**

Add it in `/ip dhcp-server network`, with `gateway` and `dns-server`.

See [LAN and DHCP](2-ip/lan-dhcp.md).

</details>

**VLANs and routing**

### 13. Which bridge port setting puts untagged incoming traffic into VLAN 20?

<details>
<summary>Answer</summary>

**`pvid=20`**

It works only when the bridge has `vlan-filtering=yes`.

See [VLANs](3-vlans/vlans.md).

</details>

### 14. A packet goes to `192.168.90.135`. Which route is used?

- A. `192.168.90.0/24` through 1.2.3.4
- B. `192.168.90.128/25` through 5.6.7.8

<details>
<summary>Answer</summary>

**B**

Both match, but `/25` is more specific. The most specific route wins.

See [Static routes](4-routing/static-routes.md).

</details>

### 15. Two default routes have distance 1 and distance 2. Which one is used?

<details>
<summary>Answer</summary>

**Distance 1**

The lowest distance wins. The other is used only if the first one stops working.

See [Static routes](4-routing/static-routes.md).

</details>

**Firewall**

### 16. A packet matches **no** filter rule. What happens?

- A. It is dropped
- B. It is accepted
- C. It is rejected

<details>
<summary>Answer</summary>

**B. It is accepted**

That is why a firewall needs a drop rule at the end.

See [Chains and states](5-firewall/chains-states.md).

</details>

### 17. You want to stop users from opening a website. Which chain?

<details>
<summary>Answer</summary>

**`forward`**

The traffic goes **through** the router, not to it.

See [Chains and states](5-firewall/chains-states.md).

</details>

### 18. Which NAT chain is used for `action=redirect`?

- A. srcnat
- B. dstnat

<details>
<summary>Answer</summary>

**B. dstnat**

`redirect` changes the destination to the router itself.

See [NAT](5-firewall/nat.md).

</details>

**QoS**

### 19. Which queue priority is the highest?

- A. 0
- B. 1
- C. 8

<details>
<summary>Answer</summary>

**B. 1**

8 is the lowest, and the default.

See [Simple queues](6-qos/simple-queues.md).

</details>

### 20. Your simple queue doesn't limit anything on a router with the default configuration. Why?

<details>
<summary>Answer</summary>

**FastTrack is on**

FastTracked traffic skips simple queues.

See [Simple queues](6-qos/simple-queues.md).

</details>

### 21. `burst-limit=4M`, `burst-threshold=2M`, `burst-time=16s`. How long is the longest burst?

<details>
<summary>Answer</summary>

**8 seconds**

Threshold x time / limit: 2 x 16 / 4 = 8.

See [Burst and PCQ](6-qos/burst-pcq.md).

</details>

**VPN**

### 22. What must the firewall allow for PPTP?

<details>
<summary>Answer</summary>

**TCP port 1723 and GRE (IP protocol 47)**

GRE is a protocol, not a port. PPTP is not secure, so learn it for the exam only.

See [PPP basics](7-vpn/ppp-basics.md).

</details>

### 23. Which port does SSTP use?

- A. UDP 1701
- B. TCP 443
- C. TCP 1723

<details>
<summary>Answer</summary>

**B. TCP 443**

The same as HTTPS, so it passes most firewalls.

See [SSTP](7-vpn/sstp.md).

</details>

**Wireless**

### 24. Which 2.4 GHz channels don't overlap?

<details>
<summary>Answer</summary>

**1, 6 and 11**

2412, 2437 and 2462 MHz.

See [Wireless basics](8-wireless/basics.md).

</details>

### 25. Which signal is stronger: -50 dBm or -70 dBm?

<details>
<summary>Answer</summary>

**-50 dBm**

Closer to 0 is stronger.

See [Power and frequency](8-wireless/power-frequency.md).

</details>

### 26. You want to link two buildings at Layer 2 with two MikroTik radios. Which modes?

<details>
<summary>Answer</summary>

**`ap-bridge` on one side, `station-bridge` on the other**

`station-bridge` works only with a MikroTik access point.

See [Modes](8-wireless/modes.md).

</details>

### 27. `default-authentication=no` on an access point. Who can join?

<details>
<summary>Answer</summary>

**Only devices that a rule in the access list allows**

They still need the password.

See [Security and lists](8-wireless/security-lists.md).

</details>
