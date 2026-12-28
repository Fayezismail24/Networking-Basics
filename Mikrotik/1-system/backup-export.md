# Backup and export

> Checked against the MikroTik manual. Not lab-tested yet.

## What it is

There are two ways to save a configuration. Use both.

| | Backup (`.backup`) | Export (`.rsc`) |
| --- | --- | --- |
| Best for | Recovering the **same** router | Reading, editing, moving to **another** router |
| Format | Binary, can't be edited | Plain text commands |
| Router users and their passwords | Included | **Not included** |
| Other passwords (PPP, Wi-Fi, VPN) | Included | Hidden on v7 unless you add `show-sensitive` |
| Can be encrypted | Yes, by setting a password | No |
| Restoring it | Replaces everything and reboots | Adds to what is already there |

Neither one contains the licence, or the databases of The Dude and User Manager.

## Commands

### Backup

```routeros
/system backup save name=R1-before-change password=ChangeMe-123
/system backup load name=R1-before-change password=ChangeMe-123
```

![Backup window in WinBox](https://github.com/user-attachments/assets/0a99e7e8-1fe4-4463-a8c8-7dd7b67c0d0c)

![Restore window in WinBox](https://github.com/user-attachments/assets/e0b42727-add3-4ef9-b484-69e501d67971)

### Export

```routeros
# Everything, without secrets
/export file=R1-config

# Everything, with secrets (keep this file private)
/export file=R1-config-full show-sensitive

# Only one part, for example NAT
/ip firewall nat export file=R1-nat
```

A partial export is easy to read:

![NAT rules exported as text](https://github.com/user-attachments/assets/f38b7253-264f-480c-b3d5-86dcf3fb9132)

### Import

```routeros
# Test the file first: this changes nothing
/import R1-config.rsc verbose=yes dry-run

# Then import it
/import R1-config.rsc
```

## How to check

1. `/file print` shows the new file.
2. **Copy the file to your PC.** A backup that exists only on the router is lost with the router.
3. After a restore, check `/ip address print` and test the internet.

## Common mistakes

- **Saving a backup without a password.** It isn't encrypted, so anyone with the file can read your secrets.
- **Restoring a backup on a different router.** It copies MAC addresses and breaks certificates. Use an export instead.
- **Restoring on a different RouterOS version.** Use the same version the backup was made on.
- **Importing onto a router that already has a configuration.** The import stops at the first conflict, and the lines before it stay applied.
- **Sharing an export from v6.** v6 shows passwords by default, so add `hide-sensitive` there. (This one is from experience, the v7 manual doesn't cover it.)

> **Tip:** for a risky change, turn on **Safe Mode** (Ctrl+X in the terminal). If you lose your connection, the router undoes the change by itself. This can take up to about 15 minutes.

Manual: [Backup](https://manual.mikrotik.com/docs/getting-started/configuration-management/backup/) · [Export, import and safe mode](https://manual.mikrotik.com/docs/getting-started/configuration-management/)
