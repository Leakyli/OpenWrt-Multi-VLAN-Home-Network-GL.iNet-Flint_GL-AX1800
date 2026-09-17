# OpenWrt Multi-VLAN Home Network_GL.iNet Flint (GL-AX1800)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Enterprise-grade traffic isolation on consumer hardware: four isolated broadcast domains on a single GL.iNet Flint running OpenWrt, with the upstream TIME Fiber (Malaysia) GPON line terminated directly on customer hardware.

- **Router:** GL.iNet Flint (GL-AX1800) - Qualcomm IPQ6000, 512 MB RAM, 128 MB NAND
- **Uplink:** TIME Fiber Malaysia (GPON) - Huawei HG8145X6-10 in bridge mode, PPPoE over VLAN 499
- **DNS:** AdGuard Home - Quad9 (DoT/DoH) with targeted conditional bypass routing

## Network Topology

```mermaid
graph TB
    subgraph ISP["ISP - TIME Fiber Malaysia"]
        ONT["Huawei HG8145X6-10<br/>(GPON, bridge mode)<br/>VLAN 499 passthrough on LAN1"]
    end

    ONT -->|Cat6| WAN["eth0 - WAN<br/>PPPoE / VLAN 499"]
    WAN --> BR["br-lan<br/>802.1Q filtered switch"]

    BR --> V1["VLAN 1 : lan<br/>192.168.8.0/24<br/>eth1 + Wi-Fi<br/>SSID: Admin"]
    BR --> V20["VLAN 20 : iot<br/>192.168.20.0/24<br/>Wi-Fi only (2.4 GHz)<br/>SSID: IoT"]
    BR --> V30["VLAN 30 : housemates<br/>192.168.30.0/24<br/>eth2-eth4 + Wi-Fi<br/>SSID: Housemates"]
    BR --> V40["VLAN 40 : guest<br/>192.168.40.0/24<br/>Wi-Fi only<br/>SSID: Guests"]

    V1 -.->|OOB management| MODEM["Huawei gateway<br/>192.168.100.1<br/>(admin VLAN only)"]
    V1 --> ADG["AdGuard Home<br/>:53 / :3000<br/>Quad9 DoT/DoH upstream"]
```

## Interactive model (Cisco Packet Tracer)

A working Packet Tracer model of this topology - four VLANs, 802.1Q trunking to the router, per-VLAN subinterfaces, DHCP pools, and the firewall ACLs. Open it with [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (free via Cisco Networking Academy).

- **Model file:** [flint-multivlan.pkt](diagrams/flint-multivlan.pkt)
- **Topology:** ![Topology](diagrams/topology-realtime.png)
- **Firewall in action** - guest VLAN denied at the router's ACL: ![ACL drop](diagrams/verification-acl-drop.png)
- **WAN egress** - the same guest client reaches the simulated internet: ![WAN pass](diagrams/verification-wan-pass.png)

Wi-Fi SSIDs and passphrases in the model are placeholders; production credentials are not included.

### Model-to-production mapping

| Production (OpenWrt) | Packet Tracer model |
|---|---|
| br-lan 802.1Q bridge, VLANs 1/20/30/40 | 2960 switch, 802.1Q trunk to router |
| br-lan.1 / .20 / .30 / .40 logical interfaces | Router subinterfaces Gi0/0/1.1 / .20 / .30 / .40 |
| Firewall zones + admin-port drop rules | Extended ACLs applied inbound on each SVI |
| Per-VLAN DHCP (dnsmasq) | `ip dhcp pool` per VLAN |
| Four SSIDs bound to VLANs | Four AccessPoint-PT, one per VLAN access port |
| PPPoE over VLAN 499 (TIME Fiber) | Simulated WAN peer at 10.10.0.1 |
| Wired clients on eth1 / eth2-eth4 | PCs on switch access ports in the matching VLAN |

### Verified in the model

- All clients obtain DHCP leases in the correct subnet
- All VLANs - including untrusted ones - reach the WAN
- Untrusted VLANs cannot reach the router's administration plane
- Guest, housemates and IoT VLANs cannot reach each other, nor the admin VLAN
- Devices within the same VLAN communicate normally

Wireless-layer inspection (`iwinfo`, `iw dev`), the Huawei out-of-band management plane, and the `sysupgrade` backup/restore procedure are exercised on the physical device and documented in [docs/verification.md](docs/verification.md) - they cannot be reproduced in a simulator.

## What this deployment does

- **Real fiber termination on customer hardware**: the Huawei GPON is switched from NAT router to transparent Layer 2 bridge; the Flint runs PPPoE on VLAN 499 itself.
- **Layer 2 tenant isolation**: physical ports and virtual access points are partitioned into VLANs on a single `br-lan` bridge with 802.1Q filtering; each tenant gets its own broadcast domain.
- **Inter-VLAN Firewalls**: untrusted zones reach the Internet but inter-VLAN forwarding is rejected, and router admin ports (22/80/443/8080) are dropped. The Huawei management plane is NAT-masqueraded and reachable only from the admin VLAN.
- **Segregated wireless**: per-VLAN SSIDs, a 2.4 GHz-only IoT band, BSSID-level guest isolation, and driver-generated virtual MACs (no hardcoded BSSIDs, which break VAP startup on this platform).
- **Filtered DNS**: AdGuard Home with community blocklists, Quad9 DoT/DoH upstreams, and conditional exemption routing for university gateways.
- **Documented Issues w/ Solutions**: 12 documented troubleshooting cases covering ONT migration, LuCI rollback loops, DHCP starvation, netfilter limits, and firmware-upgrade wireless disruption.

## Hardware

| Role | Model | Notes |
|---|---|---|
| Core router | GL.iNet Flint (GL-AX1800) | Qualcomm IPQ6000 (quad-core Cortex-A53 @ 1.2 GHz, NPU 1.5 GHz), 512 MB DDR3L, 128 MB NAND |
| Modem/ONT | Huawei HG8145X6-10 | GPON terminal, bridge mode, VLAN 499 passthrough |
| Uplink | TIME Fiber Malaysia | PPPoE over 802.1Q VLAN 499 |

## VLAN matrix

| VLAN | Interface | Subnet | Wired ports | Wi-Fi | Trust level |
|---|---|---|---|---|---|
| 1 | lan | 192.168.8.0/24 | eth1 (1G) | 2.4 GHz + 5 GHz | Admin - unrestricted, modem access |
| 20 | iot | 192.168.20.0/24 | - | 2.4 GHz only | Internet only, inter-VLAN blocked |
| 30 | housemates | 192.168.30.0/24 | eth2-eth4 | 2.4 GHz + 5 GHz | Internet only, inter-VLAN blocked, ad-block exempt |
| 40 | vlan_guest | 192.168.40.0/24 | - | 2.4 GHz + 5 GHz | Internet only, strict client isolation |
| - | modem (OOB) | 192.168.100.0/24 | eth0 alias | - | Management plane, admin VLAN only |

## Repository layout

```
config/                        OpenWrt /etc/config files (network, dhcp, firewall, wireless)
docs/network-architecture.md   Hardware, topology, ONT migration & full configuration reference
docs/troubleshooting.md        12 case studies from the real deployment
docs/verification.md           Security audit commands + disaster recovery protocol
```

## Deploying from scratch

1. Migrate the Huawei ONT to bridge mode (docs/network-architecture.md).
2. Copy the four files from `config/` to `/etc/config/` on the router.
3. Replace every placeholder below with your own values.
4. `uci commit` + `reload_config`, then `wifi reload`.
5. Verify the boundaries using the command checklist in docs/verification.md.

## Placeholders - replace before deployment

| Placeholder | Used in | Replace with |
|---|---|---|
| `YOUR_TIME_PPPOE_USER` | config/network | TIME Fiber PPPoE username |
| `YOUR_TIME_PPPOE_PASSWORD` | config/network | TIME Fiber PPPoE password |
| `YOUR_PRIVATE_WIFI_PASSPHRASE` | config/wireless | Admin VLAN Wi-Fi passphrase (WPA2/WPA3) |
| `YOUR_IOT_WIFI_PASSPHRASE` | config/wireless | IoT VLAN passphrase |
| `YOUR_HOUSEMATES_WIFI_PASSPHRASE` | config/wireless | Housemates VLAN passphrase |
| `YOUR_GUEST_WIFI_PASSPHRASE` | config/wireless | Guest VLAN passphrase |

## Notes

Although TIME Malaysia was used here, this setup should be applicable for other Internet Service Providers, btw VLAN 499 is used here because TIME uses IEEE 802.1Q traffic tagging to separate and route different network services over a single fiber-optic line. So before doing any of these, you should check your ISP's VLAN tag. Some uses VLAN 500, 600, or 621 or untagged.

## License

MIT