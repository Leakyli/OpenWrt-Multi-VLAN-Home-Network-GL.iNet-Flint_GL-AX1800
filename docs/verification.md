# Verification, Audit & Diagnostic Commands

Run these commands from a workstation or an SSH terminal to verify security boundaries and network performance.

## 1. Wireless Subsystem Verification (SSH)

```bash
# Verify active transmit power and 802.11ax operation
iwinfo

# Confirm all 7 virtual access points are broadcasting
iw dev | grep -E 'Interface|addr|ssid|channel'
```

## 2. Administrative Isolation Audit (PowerShell from Untrusted Subnets)

Connect a client device to Housemates (VLAN 30) or Guests (VLAN 40) and test the firewall drop rules:

```powershell
# These tests must all return: TcpTestSucceeded : False
Test-NetConnection -ComputerName 192.168.8.1 -Port 80
Test-NetConnection -ComputerName 192.168.8.1 -Port 443
Test-NetConnection -ComputerName 192.168.8.1 -Port 8080
Test-NetConnection -ComputerName 192.168.8.1 -Port 22
```

## 3. Cross-VLAN Route Leak Verification

From a client on Housemates (192.168.30.x), verify that private devices cannot be reached:

```powershell
# Must return: Request timed out (100% loss)
ping 192.168.8.50
```

## 4. Huawei Modem Out-of-Band Reachability

- From **Admin** (VLAN 1): Navigate to <http://192.168.100.1> → **Loads successfully**.
- From **Housemates** or **Guests**: Navigate to <http://192.168.100.1> → **Times out**.

## 5. Disaster Recovery & Backup Protocol

Make sure you frequently create backup files for your configuration.

To preserve this deployment state against configuration corruption or future firmware update issues, maintain an encrypted configuration archive:

1. **Generate Configuration Backup Archive (SSH):**

   ```bash
   sysupgrade -b /tmp/flint2_hardened_vlan_backup.tar.gz
   ```

2. **Download Backup to Management Workstation (Local PowerShell):**

   ```powershell
   scp root@192.168.8.1:/tmp/flint2_hardened_vlan_backup.tar.gz C:\Users\YourUser\Documents\NetworkBackups\
   ```

3. **Restore Backup Following a Clean Installation (SSH):**

   ```bash
   sysupgrade -r /tmp/flint2_hardened_vlan_backup.tar.gz
   reboot
   ```