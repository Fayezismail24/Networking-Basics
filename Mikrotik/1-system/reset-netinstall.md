# Reset and Netinstall

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

| | Reset | Netinstall |
| --- | --- | --- |
| What it does | Removes the configuration | Formats the router and reinstalls RouterOS |
| Needs a PC | No | Yes, with a cable |
| Works if the router won't boot | No | **Yes** |
| Changes the RouterOS version | No | Yes, up or down |
| Files on the router | Kept | **Erased** |
| Licence | Kept | Kept |

Think of a reset as "restore default settings", and Netinstall as "format and reinstall Windows".

**Try a reset first.** Use Netinstall when the router doesn't boot or RouterOS is damaged.

## Commands

### Reset from RouterOS

```routeros
# Back to the MikroTik default configuration
/system reset-configuration

# Completely empty: no IP address, no DHCP, no firewall
/system reset-configuration no-defaults=yes
```

### Reset button

Unplug the power, hold the button, plug the power back in, and watch the LED:

| Release when | Result |
| --- | --- |
| About 3 seconds have passed | Starts with the backup boot loader |
| The LED **starts flashing** | Configuration reset |
| About 5 seconds later, the LED is **solid** | CAPs mode (managed access point) |
| The LED goes **off** | Netinstall mode |

### Netinstall on Windows

1. Download **Netinstall** and the `routeros` package for your router's architecture from [mikrotik.com/download](https://mikrotik.com/download).
2. Disable every network adapter except Ethernet, including Wi-Fi, VPN and virtual ones.
3. Give the PC a static IP: `192.168.88.2`, mask `255.255.255.0`.
4. Connect the PC directly to **ether1**, or to the port marked **BOOT**.
5. Run Netinstall as administrator. If Windows Firewall asks, allow **Public** networks.
6. Click **Net booting**, tick **Boot Server enabled**, and enter a free IP such as `192.168.88.3`. Don't use the PC's own IP.

   ![Net booting settings](https://github.com/user-attachments/assets/a8edc7ee-1d82-4545-9e27-3a22220e5db1)

7. Put the router in Netinstall mode with the reset button. It appears in the list.
8. Select the router, click **Browse**, and choose the folder with the package.
9. Check the **Keep old configuration** box (see the first mistake below), tick the package, and click **Install**.

   ![Router detected and package selected](https://github.com/user-attachments/assets/90ce149a-8343-4fad-ac6e-8aa30e2627f4)

## How to check

- WinBox finds the router, and you can log in.
- `/system package print` shows the version you installed.
- `/system license print` shows the same level as before.

**Login after a reset:** user `admin`. Newer devices use the password on the **sticker**. Older ones have no password, and ask you to set one.

## Common mistakes

- **Not checking "Keep old configuration".** Netinstall can keep the configuration, users included. Leave the box unticked for a clean install or a forgotten password.
- **Thinking a reset has no undo.** The router first saves `auto-before-reset.backup` in Files, so you can restore it.
- **Using `no-defaults=yes` and then looking for the router by IP.** It has none. Connect by MAC address in WinBox.
- **Router not detected.** Look for a second active adapter or a firewall block. A small switch between the PC and the router also helps with some USB adapters.

Manual: [Reset](https://manual.mikrotik.com/docs/getting-started/configuration-management/routeros-configuration-reset/) · [Netinstall for Windows](https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/netinstall/netinstall-windows/) · [Default passwords](https://manual.mikrotik.com/docs/getting-started/configuration-management/default-configuration-passwords/)
