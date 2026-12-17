# Verification, Audit & Diagnostic Commands

Run these commands from an Admin workstation, OpenWrt SSH (`root@192.168.8.1`), or Huawei switch SSH/Console (`admin@192.168.8.X`) to verify Phase 2 trunking, isolation, and backups.

## 1. GL.iNet Flint Verification (SSH — OpenWrt 23.05 / GL.iNet v4.8.x)

*(Note: GL.iNet `v4.8.x` does not ship the `bridge` binary, so inspect kernel VLAN filtering via `sysfs`, `ip`, `ubus`, and `uci`.)*

```sh
# 1. Confirm 802.1Q VLAN filtering is active (must print 1)
cat /sys/class/net/br-lan/bridge/vlan_filtering

# 2. Confirm br-lan.10/20/30/40 are UP (and br-lan.1, .XX, .XXX do NOT exist)
ip -br link show | grep br-lan
ip -br -4 addr show | grep br-lan

# 3. Confirm eth0 has OOB modem IP 192.168.100.2/24 and ONT responds
ip -br -4 addr show dev eth0
ping -c 3 192.168.100.1

# 4. Confirm logical 'lan' is bound to br-lan.10 and all bridge-vlan blocks exist
ubus call network.interface.lan status | grep -E '"l3_device"|"up"|"address"'
uci show network | grep -E "network\.vlan|vlan_filtering|network\.lan\.device"

# 5. Confirm wireless radios & all 7 VAPs are broadcasting
iwinfo
iw dev | grep -E 'Interface|addr|ssid|channel'
```

## 2. Huawei S5700-28P-LI-AC Verification (SSH / Console)

```text
# 1. Verify trunk PVID XX (redacted), allowed VLANs (10, 30), and VLAN 1 stripped
display port vlan GigabitEthernet 0/0/24

# 2. Verify only GE0/0/1-5 & GE0/0/24 can come UP; GE0/0/6-23 & 25-28 are *down
display interface brief

# 3. Verify SSHv2 STelnet server & user bindings
display ssh server status
display ssh user-information

# 4. Verify MAC learning across VLAN 10 and VLAN 30 over the trunk
display mac-address
```

## 3. Administrative & Cross-VLAN Isolation Audit (PowerShell from Untrusted Subnets)

Connect a client to **Housemates** (Huawei `GE0/0/3–5` or Housemates Wi-Fi), **IoT**, or **Guests** and verify all router admin ports (including AdGuard Home `:3000`) and Admin VLAN targets are blocked:

```powershell
# All 5 admin ports must return TcpTestSucceeded : False
Test-NetConnection -ComputerName 192.168.8.1 -Port 80
Test-NetConnection -ComputerName 192.168.8.1 -Port 443
Test-NetConnection -ComputerName 192.168.8.1 -Port 8080
Test-NetConnection -ComputerName 192.168.8.1 -Port 3000
Test-NetConnection -ComputerName 192.168.8.1 -Port 22

# Huawei Switch SVI (.X) and Homelab Server (.Y) must time out (100% loss)
ping 192.168.8.X
ping 192.168.8.Y
```

## 4. Huawei ONT Out-of-Band Reachability

- From **Admin (VLAN 10)**: `http://192.168.100.1` → **Loads successfully**.
- From **Housemates / IoT / Guests**: `http://192.168.100.1` → **Times out**.

## 5. Disaster Recovery & Backup Protocol

Modern Windows OpenSSH `scp` defaults to SFTP, which fails against OpenWrt Dropbear (`sftp-server: not found`). Always pass **`-O`** (legacy SCP protocol):

1. **Generate OpenWrt Backup Archive (SSH):**
   ```sh
   sysupgrade -b /tmp/flint_homelab_backup.tar.gz
   ```
2. **Download Backup to Workstation (PowerShell — use `-O`):**
   ```powershell
   scp -O root@192.168.8.1:/tmp/flint_homelab_backup.tar.gz C:\Path\To\Backups\
   ```
3. **Restore OpenWrt Backup (SSH):**
   ```sh
   sysupgrade -r /tmp/flint_homelab_backup.tar.gz
   reboot
   ```
4. **Save Huawei S5700 Startup Flash (SSH/Console):**
   ```text
   <HUAWEI-S5700> save
   ```
