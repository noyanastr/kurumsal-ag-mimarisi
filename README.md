# Enterprise Multi-Floor Network Architecture (Cisco Packet Tracer)

A scalable, segmented 4-floor enterprise network architecture designed and simulated in Cisco Packet Tracer. Built around a hierarchical star topology, this project connects 7 corporate departments, dedicated server infrastructure, and centralized IT management across 9 isolated VLANs.

---

## Network Topology

### 3D Architectural Overview
![4-Floor Enterprise Network Architecture](images/topology-3d-v1.png)

### Cisco Packet Tracer Logical View
![Packet Tracer Logical Topology](images/packet-tracer-logical.png)

---

## Hardware Inventory & Architecture

The network uses a **Hierarchical Star Topology** to ensure scalability, fault isolation, and centralized traffic management.

| Layer | Device Name | Model | Quantity | Role |
| :--- | :--- | :--- | :---: | :--- |
| **Gateway / Edge** | `Temsili-FortiGate` | Cisco 2911 Router | 1 | Inter-VLAN Routing (Router-on-a-Stick) & Centralized DHCP Server |
| **Core / Distribution** | `SW-Core` | Cisco Catalyst 3560-24PS | 1 | Central backbone aggregation, Server & IT Admin connectivity |
| **Access Layer** | `SW-Kat1-A` – `SW-Kat4-A` | Cisco Catalyst 2960-24TT | 7 | Floor/Department access switches (2 per floor on Floors 1–3, 1 on Floor 4) |
| **Server Infrastructure** | `Sunucu-AD-DNS`, `Sunucu-Dosya` | Server-PT | 2 | Internal Active Directory/DNS and File Services |
| **IT Management** | `IT-Admin-1` – `IT-Admin-3` | PC-PT | 3 | Dedicated network administration workstations |
| **End Devices** | Department Workstations | PC-PT | 90+ | Departmental client PCs across 4 floors (15 per switch on Floors 1–3, plus Floor 4) |

### Cabling Standards
- **End Devices to Switches:** Copper Straight-Through
- **Core Switch (`SW-Core`) to Router (`Temsili-FortiGate`):** Copper Straight-Through
- **Access Switches (`Gi0/1`) to Core Switch (`Fa0/17–23`):** Copper Cross-Over

---

## VLAN Segmentation & IP Addressing Plan

The `10.10.0.0/16` address space is segmented into nine `/24` subnets to minimize broadcast domains and isolate departmental traffic.

| VLAN ID | VLAN Name | Department / Role | Location / Switch | Subnet | Default Gateway | IP Allocation Method & Range |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `PAZARLAMA` | Marketing | 1st Floor Left (`SW-Kat1-A`) | `10.10.10.0/24` | `10.10.10.1` | **DHCP:** `10.10.10.21 – .254` |
| **20** | `DESTEK` | Support | 1st Floor Right (`SW-Kat1-B`) | `10.10.20.0/24` | `10.10.20.1` | **DHCP:** `10.10.20.21 – .254` |
| **30** | `AR_GE` | R&D | 2nd Floor Left (`SW-Kat2-A`) | `10.10.30.0/24` | `10.10.30.1` | **DHCP:** `10.10.30.21 – .254` |
| **40** | `INSAN_KAYNAKLARI` | Human Resources | 2nd Floor Right (`SW-Kat2-B`) | `10.10.40.0/24` | `10.10.40.1` | **DHCP:** `10.10.40.21 – .254` |
| **50** | `FINANS` | Finance | 3rd Floor Left (`SW-Kat3-A`) | `10.10.50.0/24` | `10.10.50.1` | **DHCP:** `10.10.50.21 – .254` |
| **60** | `UST_YONETIM` | Executive Management | 3rd Floor Right (`SW-Kat3-B`) | `10.10.60.0/24` | `10.10.60.1` | **DHCP:** `10.10.60.21 – .254` |
| **70** | `HUKUK` | Legal | 4th Floor (`SW-Kat4-A`) | `10.10.70.0/24` | `10.10.70.1` | **DHCP:** `10.10.70.21 – .254` |
| **99** | `IT_MGMT` | IT Management | All Switches + 3 Admin PCs | `10.10.99.0/24` | `10.10.99.1` | **Static:** Switches (`.2`, `.11–.17`), Admins (`.10`, `.20`, `.30`) |
| **100** | `SERVERS` | Server Room | Connected to `SW-Core` | `10.10.100.0/24` | `10.10.100.1` | **Static:** AD/DNS (`.10`), File Server (`.11`) |

*Note: The first 20 IP addresses (`10.10.X.1 – 10.10.X.20`) in all seven departmental DHCP pools are excluded via `ip dhcp excluded-address` for gateways and static reservations.*

---

## Physical Port Mapping

### Core Switch (`SW-Core` — Cisco 3560-24PS)
- `Fa0/1 – Fa0/2`: Server Room (`Sunucu-AD-DNS`, `Sunucu-Dosya`) — `Access VLAN 100`, `PortFast`
- `Fa0/11 – Fa0/13`: IT Admin Workstations — `Access VLAN 99`, `PortFast`
- `Fa0/17`: Uplink to 4th Floor Access Switch (`SW-Kat4-A`) — `802.1Q Trunk` (Allowed VLANs: `70,99`)
- `Fa0/18 – Fa0/23`: Uplinks to Floors 1–3 Access Switches (`SW-Kat1-A` – `SW-Kat3-B`) — `802.1Q Trunk`
- `Fa0/24`: Uplink to `Temsili-FortiGate` (`Gi0/0`) — `802.1Q Trunk` (Allowed VLANs: `10,20,30,40,50,60,70,99,100`)

### Access Switches (`SW-Kat1-A` through `SW-Kat4-A` — Cisco 2960-24TT)
- `Gi0/1`: Uplink to `SW-Core` — `802.1Q Trunk` (Allowed VLANs: respective Department VLAN + `VLAN 99`)
- `Fa0/1 – Fa0/24`: End-user workstation ports — `Access` mode locked to the respective department VLAN with `spanning-tree portfast`

---

## Key Technical Implementations

1. **802.1Q Trunking & VLAN Pruning:** Access switch uplinks strictly allow only their assigned department VLAN and management `VLAN 99` to prevent unnecessary broadcast propagation.
2. **Spanning Tree Optimization:** `spanning-tree portfast` is configured on all workstation, admin, and server access ports to bypass the 30-second STP listening/learning delay.
3. **Dedicated Management Plane (`VLAN 99`):** All 8 switches (`SW-Core` and `SW-Kat1-A` through `SW-Kat4-A`) are configured with dedicated SVIs (`10.10.99.2` and `10.10.99.11 – .17`) and default gateway `10.10.99.1`.
4. **Router-on-a-Stick Inter-VLAN Routing:** Nine logical subinterfaces (`Gi0/0.10` through `Gi0/0.100`) on `Temsili-FortiGate` handle inter-subnet routing via `encapsulation dot1Q`.
5. **Centralized DHCP Distribution:** Seven isolated DHCP pools (`VLAN 10` – `VLAN 70`) automatically distribute IP addresses, subnet masks, default gateways, and the internal DNS server address (`10.10.100.10`).
6. **CLI Best Practices:** Disabled accidental DNS lookups (`no ip domain-lookup`) across all network devices and saved running configurations to NVRAM (`write memory`).

---

## Verification & Testing

The following baseline tests were executed and verified in Cisco Packet Tracer:
- **Trunk Negotiation:** Confirmed active `dot1q` trunking across `Fa0/17–24` on `SW-Core` and `Gi0/1` on all 7 access switches via `show interfaces trunk`.
- **Management Plane Connectivity:** Verified ICMP reachability between IT Admin workstations, `SW-Core` (`10.10.99.2`), and all 7 access switches (`10.10.99.11 – .17`).
- **Dynamic Addressing:** Confirmed successful DHCP lease acquisition across all 7 departmental subnets (`10.10.10.21` – `10.10.70.21+`).
- **Inter-VLAN & Server Reachability:** Verified end-to-end routing between departmental VLANs and static servers (`10.10.100.10`, `10.10.100.11`).

![DHCP and Ping Verification](images/dhcp-ping-verification.png)

---

## Repository Structure

```text
.
├── README.md
├── images/
│   ├── topology-3d-v1.jpg
│   ├── packet-tracer-logical.png
│   └── dhcp-ping-verification.png
├── topology/
│   └── enterprise-network-v1.pkt
└── configs/
    ├── Router-FortiGate.txt
    ├── SW-Core.txt
    └── SW-Kat4-A.txt
