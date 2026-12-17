# OpenWrt Multi-VLAN Homelab Network — GL.iNet Flint (GL-AX1800) + Huawei S5700-28P-LI-AC

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Enterprise-style traffic isolation for a home lab on consumer + surplus enterprise hardware: four routed broadcast domains (`VLAN 10 / 20 / 30 / 40`), an unrouted trunk native VLAN (`VLAN XX` — redacted), a blackhole parking VLAN (`VLAN XXX` — redacted), a managed **Huawei S5700-28P-LI-AC** Layer 2 switch connected over a pruned **802.1Q trunk**, and an upstream TIME Fiber (Malaysia) GPON line terminated directly on customer hardware.

- **Core Router:** GL.iNet Flint (`GL-AX1800`) — Firmware `v4.8.x` (`OpenWrt 23.05-SNAPSHOT`), Qualcomm IPQ6000, 512 MB RAM, 128 MB NAND
- **Distribution Switch:** Huawei `S5700-28P-LI-AC` — `VRP V200R001 (legacy L2 build)`, 24× 1G RJ45 + 4× 1G SFP
- **Uplink:** TIME Fiber Malaysia (GPON) — Huawei HG8145X6-10 in bridge mode, PPPoE over VLAN `499` (CGNAT)
- **DNS:** AdGuard Home — Quad9 DoT/DoH with conditional bypass routing
- **Architecture PDF:** [homelab-upgrade-architecture.pdf](docs/homelab-upgrade-architecture.pdf)

> **OPSEC & Redaction Note:** For security hygiene, this public repository redacts internal reconnaissance identifiers: `XX` = unused Native VLAN (`!= 1`), `XXX` = distinct unused Parking VLAN (`!= XX` and `!= 1`), `192.168.8.X/.Y/.Z` = static hosts in `.2–.99`, and `ethX`/`ethY`/`ethZ` = illustrative physical port placeholders (with `eth1` shown as the reference trunk). Replace these with your own values before deploying.

---

## Network Topology

![Homelab Upgrade Topology](diagrams/homelab-upgrade-topology.png)

```mermaid
graph TB
    subgraph ISP["ISP - TIME Fiber Malaysia"]
        ONT["Huawei HG8145X6-10<br/>(GPON, bridge mode)<br/>VLAN 499 passthrough on LAN1"]
    end

    ONT -->|Cat6 eth0| WAN["GL.iNet Flint (GL-AX1800)<br/>OpenWrt 23.05 (netifd + fw4)<br/>br-lan 802.1Q Switch Core"]

    WAN -->|Wi-Fi 2.4+5G + ethX rescue| V10["VLAN 10 : lan (Admin)<br/>192.168.8.0/24"]
    WAN -->|Wi-Fi 2.4G only| V20["VLAN 20 : iot<br/>192.168.20.0/24"]
    WAN -->|Wi-Fi 2.4+5G| V30["VLAN 30 : housemates<br/>192.168.30.0/24"]
    WAN -->|Wi-Fi 2.4+5G isolated| V40["VLAN 40 : vlan_guest<br/>192.168.40.0/24"]
    WAN -.->|eth0 OOB alias| MODEM["Huawei ONT Mgmt<br/>192.168.100.1<br/>(Admin VLAN 10 only)"]
    WAN -->|eth1: 802.1Q Trunk<br/>Tag 10,30 / Native PVID XX| SW["Huawei S5700-28P-LI-AC<br/>GE0/0/24 Trunk<br/>Vlanif10: 192.168.8.X"]

    SW -->|GE0/0/1| ADM["Admin PC<br/>VLAN 10 (DHCP)"]
    SW -->|GE0/0/2| SRV["Homelab Server<br/>VLAN 10 (192.168.8.Y)"]
    SW -->|GE0/0/3-5| HM["Housemates (3 Ports)<br/>VLAN 30 (DHCP)"]
    SW -.->|GE0/0/6-23, 25-28| PARK["VLAN XXX (Parking)<br/>22 Ports Shutdown"]
```

---

## What This Deployment Does

- **Real fiber termination on customer hardware**: the Huawei GPON ONT is switched from NAT router to transparent Layer 2 bridge; the Flint runs PPPoE on VLAN `499` itself.
- **Pruned 802.1Q Router-to-Switch Trunk**: Flint `eth1` connects to Huawei `GE0/0/24` carrying only **VLAN 10 (Admin)** and **VLAN 30 (Housemates)**. IoT (`20`) and Guests (`40`) remain local to the Flint's wireless radios.
- **VLAN 1 Retirement & Native VLAN Hardening**: Admin (`lan`) is migrated from default VLAN `1` → **VLAN 10** (`192.168.8.0/24`). Trunk untagged PVID traffic is moved to an unrouted, IP-less **VLAN `XX`** (`local '0'`, redacted unused VLAN ID `!= 1`), VLAN `1` is stripped from the trunk (`undo port trunk allow-pass vlan 1`), and `Vlanif1` is deleted.
- **Unused Port Parking**: All 22 unused ports on the Huawei switch (`GE0/0/6–23` + `GE0/0/25–28`) and unused Flint ports (`ethY`, `ethZ`) are placed in blackhole **VLAN `XXX`** (`local '0'`, distinct unused ID `!= XX` and `!= 1`, not on trunk) and shut down on the switch.
- **Lockout-Safe Management**: One Flint port (`ethX`) stays an untagged Admin VLAN `10` rescue port; Huawei management (`Vlanif10` at `192.168.8.X`) is locked to SSHv2 (`STelnet`) with Telnet and HTTP disabled.
- **Inter-VLAN Firewall (`fw4`)**: Untrusted zones (`iot_zone`, `housemates`, `guest_zone`) reach the Internet only; inter-VLAN forwarding is rejected, and router admin ports (`22, 80, 443, 3000 [AdGuard], 8080`) are dropped.
- **Filtered DNS**: AdGuard Home (`192.168.8.1:53/:3000`) with Quad9 DoT/DoH upstreams and conditional exemption routing.
- **Documented Real-World Troubleshooting**: 20 case studies covering ONT migration, OpenWrt upgrade quirks, Huawei `S5700-LI` 1-`Vlanif` limits, VRP `V200R001` OpenSSH negotiation, and Dropbear `scp -O`.

---

## Hardware

| Role | Model | Notes |
|---|---|---|
| Core router | GL.iNet Flint (`GL-AX1800`) | Qualcomm IPQ6000 (quad-core Cortex-A53 @ 1.2 GHz), 512 MB DDR3L, 128 MB NAND, Firmware `v4.8.x` (`OpenWrt 23.05-SNAPSHOT`) |
| Distribution switch | Huawei `S5700-28P-LI-AC` | `VRP V200R001 (legacy L2 build)`, 24× 1G RJ45 + 4× 1G SFP, L2 managed |
| Homelab server | Reserved (`GE0/0/2`) | Static `192.168.8.Y/24` inside Admin VLAN `10` (chosen from `.2–.99`) |
| Modem/ONT | Huawei `HG8145X6-10` | GPON terminal, bridge mode, VLAN `499` passthrough |

---

## VLAN & Port Matrix

| VLAN | Interface | Subnet | Switch / Router Ports | Wi-Fi | Trust Level |
|---|---|---|---|---|---|
| **10** | `lan` *(was VLAN 1)* | `192.168.8.0/24` | Huawei `GE0/0/1` (Admin PC), `GE0/0/2` (Server `.Y`), `Vlanif10` (`.X`), `GE0/0/24` trunk; Flint `eth1:t`, `ethX:u*` rescue | 2.4 + 5 GHz (`Admin`) | Admin — unrestricted, server, switch SSH, ONT OOB |
| **20** | `iot` | `192.168.20.0/24` | None (not on trunk) | 2.4 GHz only (`IoT`) | Internet only, inter-VLAN & admin ports blocked |
| **30** | `housemates` | `192.168.30.0/24` | Huawei `GE0/0/3–5` (3 ports), `GE0/0/24` trunk; Flint `eth1:t` | 2.4 + 5 GHz (`Housemates`) | Internet only, inter-VLAN & admin ports blocked |
| **40** | `vlan_guest` | `192.168.40.0/24` | None (not on trunk) | 2.4 + 5 GHz (`Guests`) | Internet only, strict BSSID client isolation |
| **`XX`** | `NATIVE_UNUSED` | None (`local '0'`) | Flint `eth1:u*` ↔ Huawei `GE0/0/24` PVID `XX` | — | Unrouted trunk native VLAN (redacted ID `!= 1`) |
| **`XXX`** | `PARKING` | None (`local '0'`) | Huawei `GE0/0/6–23`, `GE0/0/25–28` (`shutdown`); Flint `ethY:u*`, `ethZ:u*` | — | Blackhole for unused ports, never on trunk (redacted ID `!= XX`) |
| **—** | `modem` (OOB) | `192.168.100.0/24` | Flint `eth0` alias (`192.168.100.2` → `192.168.100.1`) | — | Management plane, Admin VLAN `10` only |

---

## Repository Layout

```text
config/                                  Sanitized OpenWrt & Huawei VRP reference configs
  network                                OpenWrt 23.05 br-lan 802.1Q config (apply via uci)
  firewall                               fw4 zone & admin-port drop rules (incl. port 3000)
  dhcp                                   Per-VLAN dnsmasq pools (start .100, static .1-.99)
  wireless                               7 VAPs across radio0 (5G) and radio1 (2.4G)
  huawei-s5700.cfg                       Huawei S5700-28P-LI-AC VRP V200R001 CLI reference
diagrams/
  homelab-upgrade-topology.png           Phase 2 Homelab topology diagram (B&W)
  flint-multivlan.pkt                    [Legacy Phase 1] Packet Tracer model
  topology-realtime.png                  [Legacy Phase 1] Packet Tracer topology
  verification-acl-drop.png              [Legacy Phase 1] Packet Tracer ACL check
  verification-wan-pass.png              [Legacy Phase 1] Packet Tracer WAN check
docs/
  homelab-upgrade-architecture.pdf       Printable B&W architecture & CLI guide
  network-architecture.md                Full architecture, lockout-safe UCI & Huawei VRP guide
  troubleshooting.md                     20 real-world case studies (OpenWrt + Huawei S5700)
  verification.md                        Security audit, bench tests & backup/recovery protocol
```

*(Note: Personal SSIDs, MAC addresses, credentials, and host-specific configs are stored in a local `.gitignore`d `private/` directory and are never committed to this public repository.)*

---

## Placeholders — Replace Before Deployment

| Placeholder | Used In | Replace With |
|---|---|---|
| `YOUR_TIME_PPPOE_USER` | `config/network` | TIME Fiber PPPoE username |
| `YOUR_TIME_PPPOE_PASSWORD` | `config/network` | TIME Fiber PPPoE password |
| `YOUR_SWITCH_ADMIN_PASSWORD` | `config/huawei-s5700.cfg` | Huawei S5700 SSH/Console password |
| `XX` / `XXX` | `config/network`, `config/huawei-s5700.cfg` | Unused Native VLAN ID (`!= 1`) and distinct Parking VLAN ID (`!= XX`) |
| `192.168.8.X` / `.Y` / `.Z` | `config/huawei-s5700.cfg`, docs | Static switch SVI, server, and staging IPs chosen from `.2–.99` |
| `ethX` / `ethY` / `ethZ` | `config/network`, docs | Physical Flint LAN ports for Admin rescue and parked interfaces |
| `YOUR_PRIVATE_WIFI_PASSPHRASE` | `config/wireless` | Admin VLAN Wi-Fi passphrase (WPA2/WPA3) |
| `YOUR_IOT_WIFI_PASSPHRASE` | `config/wireless` | IoT VLAN passphrase |
| `YOUR_HOUSEMATES_WIFI_PASSPHRASE` | `config/wireless` | Housemates VLAN passphrase |
| `YOUR_GUEST_WIFI_PASSPHRASE` | `config/wireless` | Guest VLAN passphrase |

---

## Legacy / Phase 1 Archive (Cisco Packet Tracer)

Before upgrading to the physical Huawei S5700-28P-LI-AC switch, the initial single-router 4-VLAN design (`VLAN 1 / 20 / 30 / 40`) was modeled and verified in Cisco Packet Tracer:

- **Model file:** [flint-multivlan.pkt](diagrams/flint-multivlan.pkt)
- **Phase 1 Topology:** [topology-realtime.png](diagrams/topology-realtime.png)
- **Phase 1 Firewall ACL Drop:** [verification-acl-drop.png](diagrams/verification-acl-drop.png)
- **Phase 1 WAN Egress Pass:** [verification-wan-pass.png](diagrams/verification-wan-pass.png)

## License

MIT
