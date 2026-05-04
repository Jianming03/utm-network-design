# 🎓 UTM Campus Network Design

> A comprehensive **3-tier hierarchical campus network design** for **Universiti Teknologi Malaysia (UTM)**, built entirely with Cisco Packet Tracer and CCNA-level knowledge.

---

## 📌 Project Overview

This project simulates a **realistic enterprise campus network** for UTM, covering multiple faculties, residential colleges, a library, administrative block, and data center — all interconnected using industry-standard networking practices taught in **Cisco CCNA**.

The design follows the **3-tier hierarchical model** (Core → Distribution → Access) and demonstrates 20+ CCNA configuration topics including VLANs, inter-VLAN routing, OSPF, NAT/PAT, DHCP, ACLs, port security, and more.

---

## 🏛️ Campus Zones

| Core Switch | Zone | Facilities |
|-------------|------|------------|
| **SW-CORE-1** | Faculty Area | Faculty of Computing (FC), Faculty of Mechanical Engineering (FKA), Faculty of Electrical Engineering (FKT) |
| **SW-CORE-2** | Residential & Library | Library (LIB), Kolej Tun Dr Ismail (KTDI), Kolej Tun Razak (KTR) |
| **SW-CORE-3** | Admin & Data Center | Administration Block (ADMIN), Data Center (DC) |

---

## 🗺️ Network Topology

```
                      ┌─────────────────────┐
                      │    ISP / INTERNET    │
                      │  WAN: 203.0.113.1/30 │
                      └──────────┬──────────┘
                                 │ gi0/0
                            ┌────┴────┐
                            │  R-EDGE │  ← NAT/PAT, OSPF, ACL, SSH
                            └────┬────┘
                                 │ gi0/1 (203.0.113.2)
                         ┌───────┴────────┐
                         │   SW-CORE-1    │  ← L3, OSPF, DHCP Server, VTP Server
                         │ (Faculty Area) │    Router-ID: 2.2.2.2
                         └───┬───────┬───┘
                    Po1 (LACP)│       │Po2 (LACP)
               ┌─────────────┘       └─────────────┐
        ┌──────┴──────┐                     ┌───────┴─────┐
        │  SW-CORE-2  │ ─── trunk ───────── │  SW-CORE-3  │
        │ Residential │  10.255.4.0/30      │ Admin + DC  │
        │  + Library  │                     │             │
        └─────────────┘                     └─────────────┘

SW-CORE-1 zones:        SW-CORE-2 zones:        SW-CORE-3 zones:
  SW-FC  → PCs/Labs       SW-LIB  → PCs           SW-ADMIN → PCs
  SW-FKA → PCs/Labs       SW-KTDI → Laptops/APs   SW-DC    → Servers
  SW-FKT → PCs/Labs       SW-KTR  → Laptops/APs
```

---

## 🔢 VLAN Scheme

| VLAN | Name | Subnet | Gateway | Assigned To |
|------|------|--------|---------|-------------|
| 10 | MANAGEMENT | 10.10.10.0/24 | 10.10.10.1 | All network devices |
| 20 | STAFF | 10.20.0.0/22 | 10.20.0.1 | Faculty staff PCs |
| 30 | STUDENTS | 10.30.0.0/20 | 10.30.0.1 | Student PCs & laptops |
| 40 | DATACENTER | 10.40.0.0/24 | 10.40.0.1 | Servers (Syslog, NTP, Web, DNS, Email) |
| 50 | GUEST-WIFI | 10.50.0.0/22 | 10.50.0.1 | Guest wireless |
| 60 | LIBRARY | 10.60.0.0/23 | 10.60.0.1 | Library PCs & printers |
| 70 | ADMIN | 10.70.0.0/23 | 10.70.0.1 | Administration PCs |
| 80 | KTDI | 10.80.0.0/22 | 10.80.0.1 | KTDI residential laptops |
| 90 | KTR | 10.90.0.0/22 | 10.90.0.1 | KTR residential laptops |
| 99 | NATIVE | — | — | Native trunk VLAN |

---

## 📐 IP Addressing — Core Links (Point-to-Point)

| Link | Network | R-EDGE/Core End | Other End |
|------|---------|-----------------|-----------|
| R-EDGE ↔ ISP | 203.0.113.0/30 | 203.0.113.2 | 203.0.113.1 (ISP) |
| R-EDGE ↔ SW-CORE-1 | 10.255.1.0/30 | 10.255.1.1 | 10.255.1.2 |
| SW-CORE-1 ↔ SW-CORE-2 | 10.255.2.0/30 | 10.255.2.1 | 10.255.2.2 |
| SW-CORE-1 ↔ SW-CORE-3 | 10.255.3.0/30 | 10.255.3.1 | 10.255.3.2 |
| SW-CORE-2 ↔ SW-CORE-3 | 10.255.4.0/30 | 10.255.4.1 | 10.255.4.2 |

---

## 📚 CCNA Topics Demonstrated

### 🔵 Layer 2 — Switching

| Topic | Where Applied | Purpose |
|-------|--------------|---------|
| **VLAN** | All switches | Segment traffic by department/zone |
| **Trunk** | All uplinks (DIST → CORE) | Carry multiple VLANs across inter-switch links |
| **VTP (VLAN Trunking Protocol)** | SW-CORE-1 = Server; all others = Client | Central VLAN database management |
| **STP / Rapid-PVST** | All switches | Loop prevention; SW-CORE-1 is Root Bridge |
| **PortFast & BPDUGuard** | All access ports | Fast convergence; prevent rogue switches |
| **EtherChannel (LACP)** | CORE-1 ↔ CORE-2 (Po1), CORE-1 ↔ CORE-3 (Po2) | Link aggregation for bandwidth + redundancy |
| **Port Security** | Access switch edge ports | Restrict MAC addresses to prevent unauthorized access |
| **DHCP Snooping** | Distribution switches | Drop rogue DHCP server packets |
| **Dynamic ARP Inspection (DAI)** | Distribution switches | Prevent ARP spoofing/poisoning |

### 🟠 Layer 3 — Routing

| Topic | Where Applied | Purpose |
|-------|--------------|---------|
| **Inter-VLAN Routing (SVI)** | SW-CORE-1/2/3 | Route between VLANs using L3 switch virtual interfaces |
| **OSPF (Area 0)** | R-EDGE, SW-CORE-1/2/3 | Dynamic routing — auto-propagate routes between all devices |
| **Static Route** | R-EDGE | Default route `0.0.0.0/0` to ISP for internet |

### 🟢 Network Services

| Topic | Where Applied | Purpose |
|-------|--------------|---------|
| **DHCP Server** | SW-CORE-1 | Auto-assign IPs to all VLANs (VLAN 20/30/50/60/70/80/90) |
| **DHCP Relay (ip helper-address)** | SW-CORE-2/3 SVIs | Forward DHCP requests from remote VLANs to SW-CORE-1 |
| **NAT/PAT (Overload)** | R-EDGE | Translate all internal IPs to single public IP for internet |
| **NTP** | All devices → Server-DC-2 | Synchronize clocks across network devices |
| **Syslog** | All devices → Server-DC-1 | Centralized logging |
| **SNMP** | Core devices | Remote network monitoring |
| **CDP** | All Cisco devices | Discover directly connected Cisco neighbors |

### 🔴 Security

| Topic | Where Applied | Purpose |
|-------|--------------|---------|
| **Extended ACL** | R-EDGE (inbound WAN) | Block unauthorized traffic from internet; permit return traffic |
| **SSH** | All devices | Secure remote management (replaces Telnet) |
| **Enable Secret** | All devices | Encrypted privileged mode password |
| **Service Password-Encryption** | All devices | Encrypt all plaintext passwords in config |
| **Banner MOTD** | All devices | Legal warning message on login |
| **Console & VTY Security** | All devices | Password-protect local and remote access |

---

## 🖥️ End Devices

| Zone | Device Type | VLAN | Count |
|------|------------|------|-------|
| FC / FKA / FKT (Faculty) | PCs (Staff), Laptops (Students), Printers | 20, 30 | ~18 |
| KTDI / KTR (Residential) | Laptops, Smartphones (via AP) | 30, 80, 90 | ~12 |
| Library | PCs, Printers | 60 | ~4 |
| Admin Block | PCs, Printers | 70 | ~4 |
| Data Center | Servers (Syslog, NTP, Web, DNS, Email) | 40 | 5 |

---

## 🛠️ Tools Used

| Tool | Version | Purpose |
|------|---------|---------|
| **Cisco Packet Tracer** | 8.x | Network simulation |
| **Cisco IOS** | 15.x | Switch/Router OS |

---

## 📁 Repository Files

```
utm-network-design/
├── utm-network.pkt     ← Main Packet Tracer simulation file
└── README.md           ← This file
```

---

## 🚀 How to Open

1. Download and install **[Cisco Packet Tracer](https://www.netacad.com/resources/lab-downloads)** (free with Cisco NetAcad account)
2. Clone or download this repository
3. Open `utm-network.pkt` in Packet Tracer
4. Explore the topology and click any device to view its configuration

---

## ✅ Verification & Testing

Once loaded, you can verify the network is working by:

```
! From any end PC — test DHCP and inter-VLAN routing
ping 10.40.0.10       ! Ping Data Center server

! Test NAT — ping the ISP gateway
ping 203.0.113.1

! From R-EDGE — verify OSPF neighbors
show ip ospf neighbor

! From any switch — verify VLANs
show vlan brief

! Verify trunks are up
show interfaces trunk

! Verify EtherChannel
show etherchannel summary
```

---

## 📖 Key Design Decisions

1. **3-Core Triangle Topology** — Three core switches (CORE-1/2/3) form a triangle with EtherChannel links, providing redundancy: if one link fails, traffic reroutes automatically via OSPF.

2. **Centralized DHCP on SW-CORE-1** — All VLAN DHCP pools are on SW-CORE-1. SW-CORE-2 and SW-CORE-3 use `ip helper-address` to relay DHCP requests, reducing configuration complexity.

3. **Security-in-Depth** — Security is layered: ACLs at the WAN edge, DHCP Snooping + DAI at the distribution layer, Port Security at the access layer edge.

4. **VTP Domain** — VTP server (SW-CORE-1) distributes VLAN database to all client switches automatically, avoiding manual VLAN creation on every device.

---

## 👤 Author

**Tan Jian Ming**
- GitHub: [@Jianming03](https://github.com/Jianming03)
- Email: jianmingtan2003@gmail.com

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

*Built as a CCNA-level campus network design project for Universiti Teknologi Malaysia (UTM).*
