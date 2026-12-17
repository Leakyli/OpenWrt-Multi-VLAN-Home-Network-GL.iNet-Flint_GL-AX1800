# Network Architecture & Deployment Documentation

**Target Environment:** Phase 2 Homelab Multi-VLAN Architecture — GL.iNet Flint (`GL-AX1800`, Firmware `v4.8.x` / `OpenWrt 23.05-SNAPSHOT`) + Huawei `S5700-28P-LI-AC` (`VRP V200R001`, legacy L2 build) + Upstream TIME Fiber Malaysia (`Huawei HG8145X6-10` Bridge Mode)

A printable minimalist black-and-white version of this guide is available at [homelab-upgrade-architecture.pdf](homelab-upgrade-architecture.pdf).

> **OPSEC & Redaction Notice:** To avoid exposing reconnaissance details in a public repository, `XX` represents an unrouted Native VLAN ID (`!= 1`), `XXX` represents a distinct Parking VLAN ID (`!= XX` and `!= 1`), `192.168.8.X/.Y/.Z` represent static Admin IPs chosen inside `.2–.99`, and `ethX`/`ethY`/`ethZ` represent illustrative physical LAN ports (`eth1` is shown as the reference trunk). Replace all placeholders with your chosen values when deploying.

---

## 1. Hardware Specifications & Environmental Context

This infrastructure separates Layer 3 routing/firewalling/wireless on the GL.iNet Flint from wired Layer 2 distribution on a managed Huawei S5700-28P-LI-AC Gigabit switch connected via a pruned 802.1Q trunk.

- **Core Router:** GL.iNet Flint (`GL-AX1800`)
  - **SoC / RAM / Flash:** Qualcomm IPQ6000 (Quad-Core ARM Cortex-A53 @ 1.2 GHz), 512 MB DDR3L RAM, 128 MB NAND Flash
  - **Operating System:** GL.iNet `v4.8.x` (`OpenWrt 23.05-SNAPSHOT`, `Linux 5.x`, `netifd` + `bridge-vlan` filtering + `fw4`/nftables)
  - **Physical Ports (Illustrative Reference):**
    - `eth0`: 1.0 Gbps WAN (`pppoe-wan`) + OOB `modem` alias (`192.168.100.2/24`)
    - `eth1`: 1.0 Gbps **802.1Q Trunk** to Huawei trunk port (tagged VLANs `10, 30`; native PVID `XX`)
    - `ethY`, `ethZ`: Parked / unused LAN ports (untagged VLAN `XXX`, `local '0'`)
    - `ethX`: **Admin Rescue Port** (untagged VLAN `10`)
  - **Wireless Radios (`ath11k`):** `radio0` (5 GHz, HE80, ch 44) and `radio1` (2.4 GHz, HE20, ch 6)
- **Distribution Switch:** Huawei `S5700-28P-LI-AC`
  - **Software:** `VRP V200R001 (legacy L2 build)`
  - **Interfaces:** 24× 1G RJ45 (`GE0/0/1–24`) + 4× 1G SFP (`GE0/0/25–28`)
  - **Hardware Spec Note:** `S5700-LI` on `V200R001` enforces a 1-`Vlanif` limit; default `Vlanif1` must be deleted (`undo interface Vlanif 1`) before creating `Vlanif10`.
- **Upstream Modem/ONT:** Huawei `HG8145X6-10` (GPON Bridge Mode, VLAN `499` passthrough on `LAN1`, OOB IP `192.168.100.1/24`)

---

## 2. Network Topology & Addressing Matrix

![Homelab Upgrade Topology](../diagrams/homelab-upgrade-topology.png)

| VLAN ID | Name / Interface | Subnet / CIDR | Switch & Router Ports | Wireless SSID (Band) | Security Policy & Routing |
|---|---|---|---|---|---|
| **10** *(was 1)* | `ADMIN` / `lan` (`br-lan.10`) | `192.168.8.1/24` | **Huawei:** `GE0/0/1` (Admin PC), `GE0/0/2` (Server `.Y`), `Vlanif10` (`.X`), `GE0/0/24` trunk<br>**Flint:** `eth1:t`, `ethX:u*` rescue | `Admin` (2.4 + 5 GHz) | Full Admin access (LuCI, SSH, Switch SVI, Server), OOB modem, WAN, one-way access to untrusted zones |
| **20** | `IOT` / `iot` (`br-lan.20`) | `192.168.20.1/24` | Not on trunk | `IoT` (2.4 GHz only) | WAN only; inter-VLAN rejected; admin ports (`22/80/443/3000/8080`) dropped |
| **30** | `HOUSEMATES` / `housemates` (`br-lan.30`) | `192.168.30.1/24` | **Huawei:** `GE0/0/3–5` (3 wired ports), `GE0/0/24` trunk<br>**Flint:** `eth1:t` | `Housemates` (2.4 + 5 GHz) | WAN only; inter-VLAN rejected; admin ports (`22/80/443/3000/8080`) dropped |
| **40** | `GUEST` / `vlan_guest` (`br-lan.40`) | `192.168.40.1/24` | Not on trunk | `Guests` (2.4 + 5 GHz, `isolate=1`) | WAN only; strict BSSID client isolation; inter-VLAN & admin ports dropped |
| **`XX`** | `NATIVE_UNUSED` | None (`local '0'`) | Flint `eth1:u*` ↔ Huawei `GE0/0/24` PVID `XX` | None | Unrouted trunk native VLAN (`!= 1`); prevents untagged VLAN-1 hopping |
| **`XXX`** | `PARKING` | None (`local '0'`) | **Huawei:** `GE0/0/6–23`, `GE0/0/25–28` (`shutdown`)<br>**Flint:** `ethY:u*`, `ethZ:u*` | None | Blackhole VLAN (`!= XX` and `!= 1`) for unused ports; never allowed on trunk |
| **—** | `modem` | `192.168.100.2/24` | Flint `eth0` alias | None | OOB management access to `192.168.100.1`; reachable only from VLAN `10` |

### Static IP Plan in Admin VLAN `10` (`192.168.8.0/24`)

Dynamic DHCP (`dnsmasq`) starts at `.100` (`192.168.8.100–.249`), leaving `.1–.99` free for static infrastructure:

| IP Address | Host / Interface | Role |
|---|---|---|
| `192.168.8.1` | GL.iNet Flint (`br-lan.10`) | Default Gateway, `fw4`, AdGuard Home (`:53` / `:3000`) |
| `192.168.8.X` | Huawei S5700-28P-LI-AC (`Vlanif10`) | Managed Switch SSH (`STelnet`, static IP in `.2–.99`) |
| `192.168.8.Y` | Homelab Server (`GE0/0/2`) | Reserved static IP inside Admin VLAN `10` (`.2–.99`) |
| `192.168.8.Z` | Admin Staging Workstation | Reserved static IP for offline switch/router maintenance (`.2–.99`) |
| `192.168.8.100–249` | `dnsmasq` DHCP Pool | Dynamic Admin wired (`GE0/0/1`) and Wi-Fi leases |

---

## 3. Upstream ONT Configuration (Huawei HG8145X6-10)

1. Retrieve your ISP PPPoE username and password (via ISP self-care portal).
2. Convert the `2_INTERNET_R_VID_499` profile from `Route WAN` to `Bridge WAN` (`IP_Bridged`, VLAN `499`, `802.1p: 0`, bound strictly to `LAN1` so `LAN2–LAN4` stay available for local OOB diagnostics).
3. Disable the ONT's 2.4 GHz and 5 GHz Wi-Fi radios.
4. Connect Cat6 from ONT `LAN1` → Flint `eth0` (WAN).

---

## 4. Huawei S5700-28P-LI-AC (`VRP V200R001`) Setup

Configure and bench-test the switch via serial console (`9600 8N1`) **before** modifying the Flint. The complete reference script is in [config/huawei-s5700.cfg](../config/huawei-s5700.cfg). Key design choices:

- **1-`Vlanif` Limit (`V200R001`):** Run `undo interface Vlanif 1` before creating `interface Vlanif 10` (`192.168.8.X/24`).
- **SSH (`STelnet`) & AAA Hardening:**
  - Generate a 2048-bit RSA key pair (`rsa local-key-pair create`).
  - Use `password cipher` (not `irreversible-cipher`, which requires V200R005+) and set `service-type ssh terminal` so `console 0` AAA remains accessible.
  - Enable `stelnet server enable`, disable SSHv1 compatibility (`undo ssh server compatible-ssh1x enable`), and disable Telnet/HTTP (`undo telnet server enable`, `undo http server enable`).
- **Pruned Trunk (`GE0/0/24`):** `port link-type trunk`, `port trunk pvid vlan XX` (redacted unused ID `!= 1`), `undo port trunk allow-pass vlan 1`, `port trunk allow-pass vlan 10 30`.
- **Edge & Unused Ports:** `GE0/0/1–2` in VLAN `10`, `GE0/0/3–5` in VLAN `30` with `stp edged-port enable` and global `stp bpdu-protection`. Ports `GE0/0/6–23` and `GE0/0/25–28` are placed in VLAN `XXX` (distinct unused ID `!= XX` and `!= 1`) and `shutdown`.

### Modern OpenSSH Client Workaround for Legacy `VRP V200R001`

Legacy `VRP V200R001` builds use older SSHv2 KEX/host-key/cipher/MAC algorithms disabled by default in modern OpenSSH. Add this scoped block to `~/.ssh/config` (inspect `ssh -vv` against your switch to keep only the algorithms your client/switch require):

```sshconfig
Host huawei-switch
    HostName 192.168.8.X
    User admin
    KexAlgorithms +diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1
    HostKeyAlgorithms +ssh-rsa
    PubkeyAcceptedAlgorithms +ssh-rsa
    Ciphers +aes128-cbc,aes256-cbc
    MACs +hmac-sha1
```

---

## 5. GL.iNet Flint (`OpenWrt 23.05`) Lockout-Safe CLI Procedure

> **Important:** On GL.iNet firmware `v4.8.x`, `/etc/config/network` also holds factory `switch0`, MAC, and GL.iNet VPN policy-routing rules. Do **not** overwrite the file wholesale — apply targeted `uci` commands instead (see [config/network](../config/network) for the clean bridge layout). Replace `XX`, `XXX`, `ethX`, `ethY`, `ethZ`, and `.Z` with your actual values.

1. **Connect via Admin Wi-Fi** (not `eth1`) with static IP `192.168.8.Z/24`, gateway `192.168.8.1`.
2. **Back up & check index:**
   ```sh
   sysupgrade -b /tmp/pre-upgrade-backup.tar.gz
   cp /etc/config/network /root/network.bak
   uci show network | grep -E "(\.name='br-lan'|bridge-vlan|network\.lan)"
   ```
   *(Download off-router using `scp -O root@192.168.8.1:/tmp/pre-upgrade-backup.tar.gz .` — `-O` is required because Dropbear lacks `sftp-server`.)*
3. **Arm 120-second BusyBox auto-rollback watchdog:**
   ```sh
   touch /tmp/net_rollback.armed
   ( trap '' HUP; sleep 120; if [ -f /tmp/net_rollback.armed ]; then cp /root/network.bak /etc/config/network; /etc/init.d/network reload; wifi reload; rm -f /tmp/net_rollback.armed; fi ) </dev/null >/dev/null 2>&1 &
   ```
4. **Stage atomic UCI changes:**
   ```sh
   while uci -q delete network.@bridge-vlan[0]; do :; done
   uci set network.@device[0].vlan_filtering='1'

   uci set network.vlan10='bridge-vlan'
   uci set network.vlan10.device='br-lan'
   uci set network.vlan10.vlan='10'
   uci add_list network.vlan10.ports='eth1:t'
   uci add_list network.vlan10.ports='ethX:u*'  # Redacted: physical Admin rescue port

   uci set network.vlan20='bridge-vlan'
   uci set network.vlan20.device='br-lan'
   uci set network.vlan20.vlan='20'

   uci set network.vlan30='bridge-vlan'
   uci set network.vlan30.device='br-lan'
   uci set network.vlan30.vlan='30'
   uci add_list network.vlan30.ports='eth1:t'

   uci set network.vlan40='bridge-vlan'
   uci set network.vlan40.device='br-lan'
   uci set network.vlan40.vlan='40'

   # Redacted Native VLAN (XX): choose any unused VLAN ID != 1
   uci set network.vlanXX='bridge-vlan'
   uci set network.vlanXX.device='br-lan'
   uci set network.vlanXX.vlan='XX'
   uci set network.vlanXX.local='0'
   uci add_list network.vlanXX.ports='eth1:u*'

   # Redacted Parking VLAN (XXX): distinct unused VLAN ID != XX and != 1
   uci set network.vlanXXX='bridge-vlan'
   uci set network.vlanXXX.device='br-lan'
   uci set network.vlanXXX.vlan='XXX'
   uci set network.vlanXXX.local='0'
   uci add_list network.vlanXXX.ports='ethY:u*'
   uci add_list network.vlanXXX.ports='ethZ:u*'

   uci set network.lan.device='br-lan.10'
   ```
5. **Audit, commit, delta-reload & disarm:**
   ```sh
   uci changes network
   uci commit network && /etc/init.d/network reload
   # Once confirmed reachable over Admin Wi-Fi or ethX rescue:
   rm -f /tmp/net_rollback.armed
   ```

---

## 6. Firewall, DNS & Remote Access Behind CGNAT

- **Firewall (`fw4` / [config/firewall](../config/firewall)):** Untrusted zones (`iot_zone`, `housemates`, `guest_zone`) have `input 'ACCEPT'` (DHCP/DNS), `forward 'REJECT'`, `-> wan` forwarding only, and `DROP` rules on TCP/UDP ports `80 443 8080 3000 22` (blocking LuCI, SSH, and the AdGuard Home UI). `lan` (VLAN `10`) has exclusive access to the `modem` zone (`192.168.100.1`).
- **AdGuard Home (`192.168.8.1:53/:3000`):** Parallel requests to Quad9 (`tls://dns.quad9.net`, `https://dns.quad9.net/dns-query`) with conditional bypass (`[/example.edu/] 1.1.1.1`) and 64 MB optimistic caching.
- **Remote Access Behind CGNAT (Tailscale):** Because TIME Fiber assigns a CGNAT PPPoE address (`100.64.0.0/10`), direct port forwarding does not work. Running Tailscale in a dedicated lightweight VM/LXC on the Homelab Server (`192.168.8.Y`) advertising `192.168.8.0/24` provides superior throughput, upstream patching, and scalability compared to running it on the Flint (`512 MB` RAM), while the Flint can optionally serve as a low-bandwidth out-of-band failover node.
