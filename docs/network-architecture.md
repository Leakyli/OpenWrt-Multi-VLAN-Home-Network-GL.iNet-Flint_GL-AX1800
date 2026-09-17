# Network Architecture & Deployment Documentation

**Target Environment:** Isolated Multi-VLAN Network on GL.iNet Flint (GL-AX1800) with Upstream TIME Fiber Malaysia (Huawei HG8145X6-10 Bridge Mode)

## 1. Hardware Specifications & Environmental Context

This infrastructure deploys an enterprise-grade, isolated multi-VLAN architecture that isolates private systems, smart home hardware, housemates, and temporary guests on dedicated broadcast domains while terminating the fiber internet stream directly on customer hardware.

### Hardware & Platform Specifications

- **Core Router:** GL.iNet Flint (GL-AX1800)
  - **SoC:** Qualcomm IPQ6000 (Quad-Core ARM Cortex-A53 @ 1.2 GHz + 1.5 GHz NPU)
  - **Memory & Storage:** 512 MB DDR3L RAM, 128 MB NAND Flash
  - **Physical Network Ports:**
    - eth0: 1.0 Gbps RJ45 (Dedicated WAN)
    - eth1, eth2, eth3, eth4: 1.0 Gbps RJ45 (LAN 1 through LAN 4)
  - **Wireless Transceivers (Physical SoC Paths):**
    - radio0 (`platform/soc/c000000.wifi`): 5 GHz 802.11ax/ac/n 2x2 (HE80)
    - radio1 (`platform/soc/c000000.wifi+1`): 2.4 GHz 802.11ax/b/g/n 2x2 (HE20/HE40)
  - **Operating System:** OpenWrt (Proprietary GL.iNet Kernel/Overlay v4.x, Qualcomm ath11k wireless driver stack)
- **Upstream Modem/ONT:** Huawei HG8145X6-10 (GPON Terminal, TIME Fiber Malaysia)
- **Uplink Standard:** PPPoE over 802.1Q VLAN ID 499

## 2. Network Topology & Addressing Matrix

```text
┌─────────────────────────────────┐
│   Huawei HG8145X6-10 (Bridge)   │
│   VLAN 499 Passthrough on LAN 1 │
└─────────────────────────────────┘
              │
      (Cat6 Patch to eth0 / WAN)
              ▼
┌─────────────────────────────────┐
│  GL.iNet Flint (GL-AX1800)      │
│  802.1Q Filtered Switch (br-lan)│
└─────────────────────────────────┘
              │
    ┌─────────┼──────────┬─────────┐
    ▼         ▼          ▼         ▼
┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
│VLAN 1  │ │VLAN 20 │ │VLAN 30 │ │VLAN 40 │
│lan     │ │iot     │ │house   │ │guest   │
└────────┘ └────────┘ └────────┘ └────────┘
```

| VLAN ID | Interface Name | Subnet / CIDR | Assigned Physical Ports | Broadcast SSID (Band) | Security Policy & Routing |
|---|---|---|---|---|---|
| **1** | lan | 192.168.8.1/24 | eth1 (1G LAN) | Admin (2.4 GHz + 5 GHz) | Full Administrative Access (LuCI, SSH, GL GUI); Unrestricted WAN; Access to Modem |
| **20** | iot | 192.168.20.1/24 | None (Wi-Fi Dedicated) | IoT (2.4 GHz Only) | WAN Only; Inter-VLAN Blocked; Router Admin Ports Dropped; Client Isolation Optional |
| **30** | housemates | 192.168.30.1/24 | eth2, eth3, eth4 | Housemates (2.4 GHz + 5 GHz) | WAN Only; Inter-VLAN Blocked; Router Admin Ports Dropped; Ad-Block Filtering Bypassed |
| **40** | vlan_guest | 192.168.40.1/24 | None (Wi-Fi Dedicated) | Guests (2.4 GHz + 5 GHz) | WAN Only; Inter-VLAN Blocked; Router Admin Ports Dropped; Strict BSSID Client Isolation |
| **N/A** | modem | 192.168.100.2/24 | eth0 (Alias on WAN) | N/A | Out-of-band management link to Huawei gateway; Accessible strictly from VLAN 1 |

## 3. Upstream ONT Configuration (Huawei HG8145X6-10)

The ISP gateway must be switched from a routing NAT gateway to a transparent Layer 2 bridging device.

1. **(Try to) Extract Hidden PPPoE Credentials**
   - Navigate a browser to <http://192.168.100.1> and authenticate.
   - Go to WAN > 2_INTERNET_R_VID_499.
   - Right-click the masked password field, select Inspect Element, and change `type="password"` to `type="text"`. Document the revealed username and password.
   - On some browsers, this may or may not work. In the end, I recommend to just go to whichever ISP's website and try to directly request for your PPPoE's credential. Usually they will provide.
2. **Convert Profile to Bridge WAN**
   - Set Encapsulation Mode: IPoE or PPPoE as dictated by profile, changing the operational Mode from Route WAN to Bridge WAN.
   - Set Bridge Type: IP_Bridged.
   - Check Enable VLAN and confirm VLAN ID: 499. (Check your ISP's VLAN ID)
   - Set 802.1p Policy: Use the specified value with 802.1p: 0.
   - Under Binding Options, check LAN1 only. Ensure LAN2, LAN3, and LAN4 remain unchecked to allow out-of-band diagnostic access.
   - Click Apply.
3. **Deactivate Wireless Radios**
   - Navigate to WLAN and uncheck Enable 2.4 GHz internal radio and Enable 5 GHz internal radio to eliminate RF pollution.
4. **Physical Interconnect**
   - Run a Cat6 patch cable from Huawei LAN1 to Flint WAN (eth0).

## 4. Bridge & 802.1Q Switch Core Configuration

OpenWrt handles VLAN segmentation using a unified switch bridge device (`br-lan`) with 802.1Q filtering. Physical switch ports are partitioned at Layer 2 directly within `/etc/config/network`.

### Production Network Configuration (`/etc/config/network`)

```uci
config device
	option name 'br-lan'
	option type 'bridge'
	list ports 'eth1'
	list ports 'eth2'
	list ports 'eth3'
	list ports 'eth4'

# --- 802.1Q Bridge VLAN Filtering ---
config bridge-vlan
	option device 'br-lan'
	option vlan '1'
	list ports 'eth1:u*'

config bridge-vlan
	option device 'br-lan'
	option vlan '20'

config bridge-vlan
	option device 'br-lan'
	option vlan '30'
	list ports 'eth2:u*'
	list ports 'eth3:u*'
	list ports 'eth4:u*'

config bridge-vlan
	option device 'br-lan'
	option vlan '40'

# --- Logical Layer 3 Interfaces ---
config interface 'lan'
	option device 'br-lan.1'
	option proto 'static'
	option ipaddr '192.168.8.1'
	option netmask '255.255.255.0'

config interface 'iot'
	option device 'br-lan.20'
	option proto 'static'
	option ipaddr '192.168.20.1'
	option netmask '255.255.255.0'

config interface 'housemates'
	option device 'br-lan.30'
	option proto 'static'
	option ipaddr '192.168.30.1'
	option netmask '255.255.255.0'

config interface 'vlan_guest'
	option device 'br-lan.40'
	option proto 'static'
	option ipaddr '192.168.40.1'
	option netmask '255.255.255.0'

# --- Out-of-Band Modem Access ---
config interface 'modem'
	option device 'eth0'
	option proto 'static'
	option ipaddr '192.168.100.2'
	option netmask '255.255.255.0'

# --- WAN PPPoE Uplink ---
config interface 'wan'
	option device 'eth0'
	option proto 'pppoe'
	option username 'YOUR_TIME_PPPOE_USER'
	option password 'YOUR_TIME_PPPOE_PASSWORD'
	option ipv6 'auto'
```

> **Note:** Replace the PPPoE credential placeholders inside the file.

## 5. DHCP Infrastructure (`/etc/config/dhcp`)

Each interface provides DHCP leasing, internal domain resolution, and dynamic lease allocation while blocking upstream lease confusion.

```uci
config dhcp 'lan'
	option interface 'lan'
	option start '100'
	option limit '150'
	option leasetime '12h'
	option dhcpv4 'server'

config dhcp 'iot'
	option interface 'iot'
	option start '100'
	option limit '150'
	option leasetime '12h'
	option dhcpv4 'server'

config dhcp 'housemates'
	option interface 'housemates'
	option start '100'
	option limit '150'
	option leasetime '12h'
	option dhcpv4 'server'

config dhcp 'vlan_guest'
	option interface 'vlan_guest'
	option start '100'
	option limit '150'
	option leasetime '12h'
	option dhcpv4 'server'
```

## 6. Firewall & Traffic Isolation Architecture (`/etc/config/firewall`)

The security perimeter enforces three policies:

1. Untrusted zones (`iot_zone`, `housemates`, `guest_zone`) can route outward to wan, but cannot forward into other local zones.
2. Untrusted zones maintain input 'ACCEPT' to receive DHCP (port 67) and DNS (port 53), but are blocked from reaching router administrative services (80, 443, 8080, 22).
3. The Huawei modem management plane (192.168.100.1) is isolated behind a NAT-masqueraded firewall zone that accepts forward traffic only from lan.

```uci
# ==========================================
# ZONE DEFINITIONS
# ==========================================
config zone
	option name 'lan'
	option input 'ACCEPT'
	option output 'ACCEPT'
	option forward 'ACCEPT'
	list network 'lan'

config zone
	option name 'wan'
	option input 'REJECT'
	option output 'ACCEPT'
	option forward 'REJECT'
	option masq '1'
	option mtu_fix '1'
	list network 'wan'
	list network 'wan6'

config zone
	option name 'iot_zone'
	option input 'ACCEPT'
	option output 'ACCEPT'
	option forward 'REJECT'
	list network 'iot'

config zone
	option name 'housemates'
	option input 'ACCEPT'
	option output 'ACCEPT'
	option forward 'REJECT'
	list network 'housemates'

config zone
	option name 'guest_zone'
	option input 'ACCEPT'
	option output 'ACCEPT'
	option forward 'REJECT'
	list network 'vlan_guest'

config zone
	option name 'modem'
	option input 'REJECT'
	option output 'ACCEPT'
	option forward 'REJECT'
	option masq '1'
	option mtu_fix '1'
	list network 'modem'

# ==========================================
# ZONE FORWARDING RULES
# ==========================================
config forwarding
	option src 'lan'
	option dest 'wan'

config forwarding
	option src 'iot_zone'
	option dest 'wan'

config forwarding
	option src 'housemates'
	option dest 'wan'

config forwarding
	option src 'guest_zone'
	option dest 'wan'

# Allow VLAN 1 (Admin) exclusively to access the Huawei Modem
config forwarding
	option src 'lan'
	option dest 'modem'

# ==========================================
# ADMINISTRATIVE ACCESS BLOCK RULES
# ==========================================
config rule
	option name 'Drop-IoT-to-Admin'
	option src 'iot_zone'
	option dest_port '80 443 8080 22'
	option proto 'tcp udp'
	option target 'DROP'

config rule
	option name 'Drop-Housemates-to-Admin'
	option src 'housemates'
	option dest_port '80 443 8080 22'
	option proto 'tcp udp'
	option target 'DROP'

config rule
	option name 'Drop-Guests-to-Admin'
	option src 'guest_zone'
	option dest_port '80 443 8080 22'
	option proto 'tcp udp'
	option target 'DROP'
```

## 7. Wireless Subsystem Architecture (`/etc/config/wireless`)

The Qualcomm ath11k wireless driver (exposed through mac80211-style UCI configuration on GL.iNet firmware) dynamically generates and assigns physical Virtual Access Points (VAPs) and unique BSSIDs.

Hardcoded interface parameters (`option ifname`) or static MAC parameters (`option macaddr`) must not be manually set in the configuration file, as doing so leads to configuration overwrites.

### Validated Wireless Configuration

```uci
config wifi-device 'radio0'
	option type 'mac80211'
	option path 'platform/soc/c000000.wifi'
	option band '5g'
	option channel '44'
	option htmode 'HE80'
	option country 'MY'
	option cell_density '0'
	option disabled '0'

config wifi-device 'radio1'
	option type 'mac80211'
	option path 'platform/soc/c000000.wifi+1'
	option band '2g'
	option channel '6'
	option htmode 'HE20'
	option country 'MY'
	option cell_density '0'
	option disabled '0'

# --- 1. Admin Network: Admin (VLAN 1 / lan) ---
config wifi-iface 'priv_5g'
	option device 'radio0'
	option mode 'ap'
	option ssid 'Admin'
	option network 'lan'
	option encryption 'sae-mixed'
	option key 'YOUR_PRIVATE_WIFI_PASSPHRASE'

config wifi-iface 'priv_2g'
	option device 'radio1'
	option mode 'ap'
	option ssid 'Admin'
	option network 'lan'
	option encryption 'sae-mixed'
	option key 'YOUR_PRIVATE_WIFI_PASSPHRASE'

# --- 2. IoT Network: IoT (VLAN 20 / iot - 2.4 GHz Only) ---
config wifi-iface 'iot_2g'
	option device 'radio1'
	option mode 'ap'
	option ssid 'IoT'
	option network 'iot'
	option encryption 'psk2'
	option key 'YOUR_IOT_WIFI_PASSPHRASE'

# --- 3. Housemates Network: Housemates (VLAN 30 / housemates) ---
config wifi-iface 'hm_5g'
	option device 'radio0'
	option mode 'ap'
	option ssid 'Housemates'
	option network 'housemates'
	option encryption 'sae-mixed'
	option key 'YOUR_HOUSEMATES_WIFI_PASSPHRASE'

config wifi-iface 'hm_2g'
	option device 'radio1'
	option mode 'ap'
	option ssid 'Housemates'
	option network 'housemates'
	option encryption 'sae-mixed'
	option key 'YOUR_HOUSEMATES_WIFI_PASSPHRASE'

# --- 4. Guest Network: Guests (VLAN 40 / vlan_guest) ---
config wifi-iface 'gst_5g'
	option device 'radio0'
	option mode 'ap'
	option ssid 'Guests'
	option network 'vlan_guest'
	option isolate '1'
	option encryption 'sae-mixed'
	option key 'YOUR_GUEST_WIFI_PASSPHRASE'

config wifi-iface 'gst_2g'
	option device 'radio1'
	option mode 'ap'
	option ssid 'Guests'
	option network 'vlan_guest'
	option isolate '1'
	option encryption 'sae-mixed'
	option key 'YOUR_GUEST_WIFI_PASSPHRASE'
```

> **Note:** All Wi-Fi passphrases are placeholders.

## 8. DNS Architecture & Content Filtering (AdGuard Home + Quad9)

DNS queries are filtered through a multi-tier resolution process:

```text
[Local Client Query]
        │
        ▼
[AdGuard Home on GL.iNet Flint (Port 3000 / Local Port 53)]
        ├── Matches Ad/Tracker Blocklist ─────────────> [0.0.0.0 Drop]
        ├── Matches Conditional Domain (*.xmu.edu.my) ──> Forward to Cloudflare (1.1.1.1)
        └── Standard Clean Query ─────────────────────> Forward to Quad9 (DoT / DoH)
```
If you're a student like me, some university websites are blocked on quad 9, the solution is pretty simple, just forward to cloudflare or google dns servers. If even after applying these solutions and you are still unable to access the university websites, it might be due to them blocking access only to their private wifi networks. For some reason, using cellular data also works to access the unversity sites.

### 1. AdGuard Home Core Configuration

- Access interface via <http://192.168.8.1:3000>.
- **Upstream DNS Servers:**
  - `tls://dns.quad9.net`
  - `https://dns.quad9.net/dns-query`
  - `[/xmu.edu.my/] 1.1.1.1`
  - `[/xmu.edu.my/] https://cloudflare-dns.com/dns-query`
- **Bootstrap DNS Servers:**
  - `9.9.9.9`
  - `149.112.112.112`
  - `2620:fe::fe`
  - `2620:fe::9`
- **Performance & Integrity Adjustments:**
  - **Upstream Mode:** Parallel requests (queries all servers simultaneously to reduce latency).
  - **DNSSEC:** Checked (validates cryptographic authority).
  - **Optimistic Caching:** Enabled.
  - **Cache Size:** 67108864 bytes (64 MB).
  - **Private Reverse DNS Resolvers:** `127.0.0.1:53` (resolves internal hostnames through local dnsmasq).

### 2. Housemate Subnet Ad-Blocking Exemption (Optional)

This is optional because I personally think it is still better to have AdGuard blocklist applied over the entire network, since it mostly blocks ads and phishing links.

To resolve issues where housemates cannot open affiliate tracking links or sponsored search results:

1. Navigate to **Settings > Client settings > Add client**.
2. **Name:** Housemates Subnet
3. **Identifier:** 192.168.30.0/24
4. Uncheck **Use global blocklists**.
5. Save changes. This keeps Quad9 security intelligence active for that subnet while bypassing cosmetic element blocking.