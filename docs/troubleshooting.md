# Comprehensive Troubleshooting & Case Archive

Some issues that occured while implementing this design in real world application, I also included the solutions and roundabout ways I did to fix it, not so sure if it is completely correct but it does work for me.

## Case 1: WAN Transition & PPPoE Credential Recovery

- **Challenge:** Converting the Huawei ONT to Bridge WAN disabled internal routing, dropping the active PPPoE session without a recorded password.
- **Root Cause:** TIME Fiber embeds the PPPoE secret inside the uneditable `2_INTERNET_R_VID_499` profile.
- **Resolution:** Went onto TIME's Selfcare portal to retrieve personal PPPoE credential.

## Case 2: 90-Second LuCI Rollback Safety Loop

- **Challenge:** Applying bridge changes in LuCI consistently triggered: _"Failed to confirm apply within 90s, waiting for rollback..."_, reverting configuration edits.
- **Root Cause:** When OpenWrt restarts switch configurations on bridge VLAN filter commits, physical link negotiation drops for 2 to 4 seconds. Workstations set to automatic DHCP dump their IP lease and assign an APIPA address (169.254.x.x), preventing the browser from reaching 192.168.8.1 to confirm the commit.
- **Resolution:** Manually assigned a static IPv4 address (`192.168.8.Z` inside `.2–.99`, subnet `255.255.255.0`, gateway `192.168.8.1`) to the management computer during staging, maintaining browser socket connectivity during switch reboots.

## Case 3: Factory Interface and Software Bridge Collision

- **Challenge:** Creating an interface named `guest` generated backend configuration warnings and routing loop anomalies.
- **Root Cause:** Factory GL.iNet firmware installs a default guest network bound to an internal `br-guest` software bridge (192.168.9.x). Creating an interface with the same name caused firewall zone and routing namespace overlaps.
- **Resolution:** Deleted the factory interface and named the VLAN 40 logical gateway **vlan_guest**, binding it directly to `br-lan.40`.

## Case 4: Management Lockout via Switch Decoupling

- **Challenge:** Enabling 802.1Q Bridge VLAN filtering caused <http://192.168.8.1> to become unreachable, requiring a hardware factory reset.
- **Root Cause:** The default `lan` logical interface was bound to raw `br-lan`. After enabling switch VLAN filtering, physical port eth1 was set to untagged VLAN 1 (`eth1:u*`). Because the router's IP was tied to the unencapsulated bridge master rather than the VLAN 1 tag, the CPU interface and physical port ended up on separate broadcast domains.
- **Resolution:** Updated `/etc/config/network` so the `lan` interface binds directly to sub-interface **br-lan.1**, keeping CPU management and physical port eth1 in the same broadcast domain.

## Case 5: DHCP Starvation and DNS Failure on Untrusted Segments

- **Challenge:** Devices connecting to Housemates or IoT connected to Wi-Fi, but failed to obtain IP leases or resolve domains.
- **Root Cause:** Untrusted zones had their firewall **Input** policy set to REJECT. This dropped inbound DHCP broadcasts (UDP port 67) and DNS requests (UDP/TCP port 53) directed to the router.
- **Resolution:** Configured all untrusted zones with **Input: ACCEPT**, **Output: ACCEPT**, and **Forward: REJECT**. Inter-zone traversal is blocked at the forwarding stage, while router management ports are blocked using dedicated drop rules.

## Case 6: Netfilter Character Limits & Port Syntax Parsing

- **Challenge:** Firewall rules failed to compile, throwing configuration errors in system logs.
- **Root Cause:** Linux netfilter chains enforce an 11-character limit on custom zone names; `housemates_zone` exceeded this threshold. Additionally, LuCI's port parser requires space-delimited entries rather than commas.
- **Resolution:** Renamed the zone to **housemates** (10 characters) and formatted port lists using spaces: `80 443 8080 22`.

## Case 7: LuCI Multi-Selection Interface Jumping

- **Challenge:** Wi-Fi networks randomly switched VLANs or reverted to default LAN assignments.
- **Root Cause:** Toggling networks within LuCI's web interface appends `list network 'lan'`, `list network 'housemates'` entries rather than overwriting them. The wireless daemon binds only to the first listed interface.
- **Resolution:** Stopped configuring wireless interfaces through LuCI. Written and maintained `/etc/config/wireless` directly via the SSH terminal.

## Case 8: Duplicate Virtual MAC Collisions & AP Startup Failures

- **Challenge:** SSIDs showed an inactive status with the error: _"Wireless is not associated"_.
- **Root Cause:** Virtual APs shared duplicate cloned MAC addresses. The mac80211 driver refuses to bring up multiple virtual access points with identical BSSIDs on the same physical radio transceiver.
- **Resolution:** Removed all hardcoded `option macaddr` and `option bssid` entries from `/etc/config/wireless`, allowing the driver to derive sequential, non-conflicting virtual MAC addresses automatically.

## Case 9: Radio Hardware Inversion & Physical Driver Stalls

- **Challenge:** Wireless 5 GHz bands failed to broadcast or dropped down to 2.4 GHz frequencies.
- **Root Cause:** Terminal diagnostics via `uci show wireless` showed that physical radio assignments were inverted relative to common assumptions:
  - radio0 (`c000000.wifi`) is physically the **5 GHz transceiver**.
  - radio1 (`c000000.wifi+1`) is physically the **2.4 GHz transceiver**.

  Applying 2.4 GHz parameters (Channel 6, 20 MHz width) to radio0 caused driver initialization failures.
- **Resolution:** Re-mapped radio0 to 5 GHz (HE80, Channel 44) and radio1 to 2.4 GHz (HE20, Channel 6) across the wireless configuration file.

## Case 10: The Multi-Homed Offline DNS Resolution Trap

- **Challenge:** During initial staging, configuring AdGuard Home while tethered to a working home Wi-Fi network caused all internet access on the setup computer to drop.
- **Root Cause:** The computer was connected to two networks at once (working Wi-Fi and the offline Flint over Ethernet). Windows assigns physical Ethernet connections a lower route metric (higher priority) than Wi-Fi. With **Override DNS Settings for all Clients** enabled, Windows routed lookups to 192.168.8.1. Because the Flint had no active WAN connection, queries timed out, and Windows dropped connections instead of falling back to Wi-Fi DNS.
- **Resolution:** Disconnected the PC from the secondary network during offline testing, or assigned static DNS servers on the test PC until the Flint established its live PPPoE uplink.

**Note:** This is not exactly a big issue, I was setting up the router seperately while not being connected to the Internet (Huawei Router/Modem/Gateway), if you have already set up the internet, and is connected to it, this is not an issue.

## Case 11: Institutional Edge Drops vs. DNS Timeouts

- **Challenge:** A university portal (`portal.example.edu`) returned ERR_CONNECTION_TIMED_OUT.
- **Root Cause:** Diagnostics using `Test-NetConnection -ComputerName portal.example.edu -Port 443` showed that DNS resolution succeeded (`203.0.113.10`), but the TCP handshake timed out (`TcpTestSucceeded : False`). The university's edge firewall dropped packets originating from external residential ISP subnets.
- **Resolution:** Configured conditional upstream DNS routing in AdGuard Home (`[/example.edu/] 1.1.1.1`).

**Note:** This is actually not a full fix, I am able to access the majority of the university sites, except for the finance eservices portal even after applying these changes, recommended to go to university's own private network or switch to cellular data.

## Case 12: Post-Firmware Upgrade (`v4.8.x`) Wireless Disruption

- **Challenge:** After updating firmware to release **v4.8.x** with the **Keep Settings** checkbox enabled, wireless networks stopped broadcasting entirely, even though wired Ethernet and PPPoE connections remained fully operational. Running `iwinfo` reported:

  ```text
  Tx-Power: 0 dBm | HT Mode: NOHT | Access Point: Only Guests displayed
  ```

- **Root Cause:** The firmware upgrade's post-install migration script scanned the custom wireless configuration and injected internal defaults into `/etc/config/wireless`:
  1. It added static interface names to all definitions: `option ifname 'wlan1'` on all 5 GHz sections, and `option ifname 'wlan0'` on all 2.4 GHz sections. Multiple virtual access points cannot share the same interface name; each subsequent network overwrote the preceding one in memory, leaving only the last parsed network (Guests) initialized.
  2. It injected duplicate static MAC addresses (`option macaddr`), random BSSID flags (`option random_bssid '1'`), and conflicting legacy flags (`hwmode '11a'`, `hwmode '11g'`, duplicate `noscan`).
  3. These conflicting directives caused hostapd to stall during transceiver initialization, resulting in unpowered radios (Tx-Power: 0 dBm) and disabled 802.11ax high throughput (HT Mode: NOHT).
- **Resolution:** Connected via SSH and overwrote `/etc/config/wireless` with a clean configuration block free of manual `ifname`, `macaddr`, or legacy mode parameters. After executing `uci commit wireless && wifi reload`, the driver automatically generated seven non-conflicting virtual adapters (wlan0, wlan0-1, wlan0-2, wlan0-3, wlan1, etc.), restored normal transmit power, and resumed broadcasting across all SSIDs.

**Note:** This is really just me being stupid, not really a big issue, if you come across this issue, you can run `iwinfo` when you ssh into the router.

## Case 13: Connectivity Issues Regarding Old Phones

- **Challenge:** Some older phones have trouble connecting to WPA3 and this may extend to networks where security is set to WPA2/WPA3 where the WiFi may show no bar connectivity or direct disconnect.

- **Resolution:** Change the specific VLAN network where the user connects with their old model phone to WPA2-PSK only. No need to change the others.

## Case 14: Intermittent Connectivity Issues During Gaming

- **Challenge:** When connected to the WiFi (any access points), mid game it would disconnect.

- **Root Cause:** User's laptop's had to pass through multiple walls to establish a connection to the access point, this cause the laptop to initially connect to the 5 GHz band of the network, then after the signal strength deteriorated and dropped below 60% it self disconnected and rejoined the 2.4 GHz band, but intermittently it will try to reestablish connection to the 5 GHz band during gameplay which causes packets to be dropped as the disconnect occured beyond 250ms in ping tests to the gateway address.

- **Resolution:** Initially ran a traceroute to see whether connectivity issue stemmed from local or ISP issue, traceroute showed a healthy connectivity with no issues between hops, then used

```powershell
netsh wlan show interfaces
```

discovered that the wireless connection was unusually connected to the 2.4 GHz band instead of the 5.0 GHz band, also noticed that the signal strength for 2.4 GHz is very weak (57%), concluded that the issue was the physical wall.

Made some setting changes in **Device Manager -> Network Adapters -> Wireless Card (Any Model) -> Properties -> Advanced**, Set "Preferred Band" to 5 GHz, Roaming Aggresiveness to 1, Transmit to 5, and disabled power saving (MIMO). Also recommended that user connect using ethernet cable for stability.

---

## Phase 2 Homelab Upgrade Cases (Huawei S5700 + OpenWrt 23.05)

## Case 15: Huawei S5700-LI (`V200R001C00`) Maximum `Vlanif` Limit

- **Challenge:** Running `interface Vlanif 10` on the Huawei S5700-28P-LI-AC threw: `Error: Can not create this interface because the interface number of this type has reached its maximum.` even after running `shutdown` on `Vlanif1`.
- **Root Cause:** Early VRP builds (`V200R001`, legacy L2 build) on the S5700-LI (Lite) Layer 2 model enforce a hard cap of **1 `Vlanif` SVI** for management. Shutting down `Vlanif1` puts it in `*down` state, so it still exists and occupies that single slot.
- **Resolution:** Deleted `Vlanif1` first (`undo interface Vlanif 1`), then created `interface Vlanif 10` (`192.168.8.X/24`, chosen from `.2–.99`). All inter-VLAN Layer 3 routing remains on the GL.iNet Flint.

## Case 16: Huawei VRP `V200R001` CLI Differences & Console AAA Lockout Prevention

- **Challenge:** Commands written for newer VRP releases (`password irreversible-cipher`, `ssh server-source -i Vlanif 10`, `display stelnet server status`) are rejected on legacy `VRP V200R001`. Additionally, enabling `authentication-mode aaa` on `user-interface console 0` without allowing `terminal` locks out serial console access.
- **Root Cause:** `irreversible-cipher` arrived in `V200R005+`, `ssh server-source` arrived in `V200R019+`, and AAA local-users default to only the explicitly listed `service-type` protocols.
- **Resolution:** Used `password cipher`, verified status via `display ssh server status`, omitted `ssh server-source` (`V200R001` binds to `Vlanif10` automatically), and configured `service-type ssh terminal` on the AAA admin user before enforcing AAA on `console 0`.

## Case 17: Modern OpenSSH Client Negotiation Failures Against Legacy VRP

- **Challenge:** Connecting from modern OpenSSH to `192.168.8.X` failed with `no matching key exchange method`, `no matching host key type`, or `Unable to negotiate ... no matching MAC found. Their offer: hmac-sha1,hmac-sha1-96,hmac-md5,hmac-md5-96`.
- **Root Cause:** Legacy `VRP V200R001` only offers older SSHv2 KEX (`diffie-hellman-group-exchange-sha1`, `group14-sha1`), `ssh-rsa` host keys, CBC ciphers, and `hmac-sha1` MACs that modern OpenSSH disables by default.
- **Resolution:** Added a scoped `Host huawei-switch` entry in `~/.ssh/config` enabling `+diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1`, `+ssh-rsa`, `+aes128-cbc,aes256-cbc`, and `MACs +hmac-sha1`, and disabled SSHv1 compatibility on the switch (`undo ssh server compatible-ssh1x enable`).

## Case 18: Multi-Homed Windows Subnet Overlap During Switch Bench Testing

- **Challenge:** Pinging or SSHing to the offline Huawei switch (`192.168.8.X`) from a workstation with Ethernet set to `192.168.8.Z/24` timed out (`Connection timed out`) or showed `Reply from 192.168.8.x: Destination host unreachable`.
- **Root Cause:** The workstation was simultaneously connected to the router's Admin Wi-Fi (`192.168.8.0/24`) and the offline switch Ethernet (`192.168.8.0/24`), causing Windows to route ARP/SYN packets for `192.168.8.X` out the wrong adapter (or use a stale DHCP IP).
- **Resolution:** Temporarily disconnected Wi-Fi during offline switch bench testing, confirmed `192.168.8.Z/24` was active on the Ethernet adapter only (no default gateway needed for L2 same-subnet testing), and verified SSH before reconnecting Wi-Fi.

## Case 19: Modern OpenSSH `scp` Failing Against OpenWrt Dropbear

- **Challenge:** Downloading `/tmp/pre-upgrade-backup.tar.gz` from the Flint using `scp` failed with `ash: /usr/libexec/sftp-server: not found` and `Connection closed`.
- **Root Cause:** Newer OpenSSH `scp` clients default to the SFTP subsystem, which OpenWrt's lightweight Dropbear SSH daemon does not bundle by default.
- **Resolution:** Passed the legacy SCP flag (`scp -O root@192.168.8.1:/tmp/pre-upgrade-backup.tar.gz .`). Note: avoid `ssh ... cat > file.tar.gz` in Windows PowerShell 5.1, as PowerShell's `>` operator corrupts binary files with UTF-16 encoding.

## Case 20: GL.iNet `v4.8.x` Live `/etc/config/network` Drift & Missing `bridge` Binary

- **Challenge:** Overwriting `/etc/config/network` wholesale on GL.iNet `v4.8.x` risks wiping factory `switch0`, per-port MACs, and GL.iNet VPN policy-routing rules. Additionally, `bridge vlan show` returns `not found` because `ip-bridge` is not installed by default.
- **Root Cause:** GL.iNet stores platform-specific policy rules inside `/etc/config/network` and omits the optional `ip-bridge` package to save NAND flash.
- **Resolution:** Applied targeted `uci` edits (`while uci -q delete network.@bridge-vlan[0]`, named `vlan10/20/30/40/XX/XXX` sections, `network.lan.device='br-lan.10'`) under a 120-second BusyBox `ash` auto-rollback watchdog, and verified kernel state via `cat /sys/class/net/br-lan/bridge/vlan_filtering`, `ip -br link show`, and `ubus call network.interface.lan status`.