# Enterprise Multi-Floor Network Architecture — v1.0

**Version:** `v1.0` (Core Network Infrastructure)  
**Environment:** Cisco Packet Tracer  
**Scope:** 4 Floors | 7 Departments | 9 VLANs

This project is a multi-floor enterprise LAN built around a **Hierarchical Star Topology**. Version `1.0` establishes the complete core infrastructure: physical switching layers, 802.1Q VLAN segmentation, Router-on-a-Stick Inter-VLAN routing, centralized DHCP distribution, and a dedicated management plane.

![Enterprise Network Topology v1.0](images/topology-3d-v1.jpg)

---

## What Was Built (v1.0)

* **Hierarchical Switching Infrastructure:** Deployed a Layer 3 core switch (`SW-Core`) aggregating 7 Layer 2 access switches across 4 floors, separating server and IT management traffic from end-user departments.
* **VLAN Segmentation & Trunk Pruning:** Divided the `10.10.0.0/16` block into 9 isolated `/24` subnets. Configured 802.1Q trunks between `SW-Core` and access switches with strict VLAN pruning (`Department VLAN + VLAN 99` only) to minimize unnecessary broadcast traffic.
* **Inter-VLAN Routing (Router-on-a-Stick):** Configured 9 dot1Q subinterfaces (`Gi0/0.10` – `Gi0/0.100`) on the gateway router (`Temsili-FortiGate`) to handle routing across all departmental, server, and management networks.
* **Centralized DHCP Services:** Built 7 isolated DHCP pools on the gateway router for departmental workstations, excluding the first 20 addresses (`10.10.X.1 – .20`) per subnet for gateways and static reservations, and pointing clients to the internal DNS server (`10.10.100.10`).
* **Dedicated Management Plane (`VLAN 99`):** Assigned static management SVIs (`10.10.99.2` and `10.10.99.11 – .17`) and default gateway configuration across all 8 switches for centralized administration from IT Admin workstations.
* **Access Port Optimization:** Configured all workstation, admin, and server ports as static access ports with `spanning-tree portfast` enabled for immediate link-up and fast DHCP lease acquisition.
* **End-to-End Verification:** Verified trunk negotiation (`show interfaces trunk`), DHCP lease allocation across all 7 department subnets, management plane reachability across all switches, and cross-VLAN ICMP connectivity to internal servers.

---

## Hardware Architecture

| Layer | Device Name | Model | Qty | Role |
| :--- | :--- | :--- | :---: | :--- |
| **Gateway** | `Temsili-FortiGate` | Cisco 2911 Router | 1 | Inter-VLAN Routing & Centralized DHCP Server |
| **Core** | `SW-Core` | Cisco Catalyst 3560-24PS | 1 | Backbone aggregation, Server & IT Admin access |
| **Access** | `SW-Kat1-A` – `SW-Kat4-A` | Cisco Catalyst 2960-24TT | 7 | Floor switches (Floors 1–3: 2 each, Floor 4: 1) |
| **Servers** | `Sunucu-AD-DNS`, `Sunucu-Dosya` | Server-PT | 2 | Internal AD/DNS and File Server |
| **Management** | `IT-Admin-1` – `IT-Admin-3` | PC-PT | 3 | IT administration workstations |

---

## VLAN & IP Addressing Plan

| VLAN ID | Name | Department / Function | Switch / Location | Subnet | Gateway | Addressing |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `PAZARLAMA` | Marketing | `SW-Kat1-A` (Floor 1) | `10.10.10.0/24` | `10.10.10.1` | DHCP (`.21 – .254`) |
| **20** | `DESTEK` | Support | `SW-Kat1-B` (Floor 1) | `10.10.20.0/24` | `10.10.20.1` | DHCP (`.21 – .254`) |
| **30** | `AR_GE` | R&D | `SW-Kat2-A` (Floor 2) | `10.10.30.0/24` | `10.10.30.1` | DHCP (`.21 – .254`) |
| **40** | `INSAN_KAYNAKLARI` | Human Resources | `SW-Kat2-B` (Floor 2) | `10.10.40.0/24` | `10.10.40.1` | DHCP (`.21 – .254`) |
| **50** | `FINANS` | Finance | `SW-Kat3-A` (Floor 3) | `10.10.50.0/24` | `10.10.50.1` | DHCP (`.21 – .254`) |
| **60** | `UST_YONETIM` | Executive Management | `SW-Kat3-B` (Floor 3) | `10.10.60.0/24` | `10.10.60.1` | DHCP (`.21 – .254`) |
| **70** | `HUKUK` | Legal | `SW-Kat4-A` (Floor 4) | `10.10.70.0/24` | `10.10.70.1` | DHCP (`.21 – .254`) |
| **99** | `IT_MGMT` | IT Management | All Switches + 3 Admin PCs | `10.10.99.0/24` | `10.10.99.1` | Static (`.2`, `.11–.17`, `.10/.20/.30`) |
| **100** | `SERVERS` | Server Room | `SW-Core` | `10.10.100.0/24` | `10.10.100.1` | Static (AD/DNS `.10`, File `.11`) |

---

## Port Mapping Summary

**Core Switch (`SW-Core`)**
* `Fa0/1 – Fa0/2` — Servers (`Access VLAN 100`, `PortFast`)
* `Fa0/11 – Fa0/13` — IT Admin PCs (`Access VLAN 99`, `PortFast`)
* `Fa0/17` — Uplink to `SW-Kat4-A` (`802.1Q Trunk`, Allowed: `70,99`)
* `Fa0/18 – Fa0/23` — Uplinks to `SW-Kat1-A` through `SW-Kat3-B` (`802.1Q Trunk`, pruned per switch)
* `Fa0/24` — Uplink to `Temsili-FortiGate` `Gi0/0` (`802.1Q Trunk`, Allowed: `10,20,30,40,50,60,70,99,100`)

**Access Switches (`SW-Kat1-A` – `SW-Kat4-A`)**
* `Gi0/1` — Uplink to `SW-Core` (`802.1Q Trunk`, Allowed: respective Department VLAN + `99`)
* `Fa0/1 – Fa0/24` — End-user ports (`Access` mode in department VLAN, `PortFast`)
