# Cisco-Packet-Tracer-Static-Routing
# Multi-Branch Network Configuration: Static Routing (Cisco Packet Tracer)

This project demonstrates a three-branch enterprise network connecting regional offices in **Colombo, Kandy, and Badulla** using **Cisco Packet Tracer**. It focuses on WAN serial connectivity, subnetting (`/30` for WAN links and `/24` for LANs), and manual Static Routing configuration across multiple routers.

## 🌐 Network Topology
![Network Topology](Screenshot%202026-12-09%20014822.png)

## 📋 IP Addressing Table

| Branch / Link | Device | Interface | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Colombo LAN** | Colombo Router | Fa0/0 | `192.168.1.1` | `255.255.255.0` | N/A |
| **Colombo LAN** | PC0 / PC1 | NIC | `192.168.1.2` / `.3` | `255.255.255.0` | `192.168.1.1` |
| **WAN Link 1** | Colombo Router | Se0/0/0 (DCE) | `10.10.10.1` | `255.255.255.252` | N/A |
| **WAN Link 1** | Kandy Router | Se0/0/0 (DTE) | `10.10.10.2` | `255.255.255.252` | N/A |
| **Kandy LAN** | Kandy Router | Fa0/0 | `192.168.2.1` | `255.255.255.0` | N/A |
| **Kandy LAN** | PC2 | NIC | `192.168.2.2` | `255.255.255.0` | `192.168.2.1` |
| **WAN Link 2** | Kandy Router | Se0/1/0 (DCE) | `20.20.20.1` | `255.255.255.252` | N/A |
| **WAN Link 2** | Badulla Router | Se0/0/0 (DTE) | `20.20.20.2` | `255.255.255.252` | N/A |
| **Badulla LAN** | Badulla Router | Fa0/0 | `192.168.3.1` | `255.255.255.0` | N/A |
| **Badulla LAN** | PC3 / PC4 | NIC | `192.168.3.2` / `.3` | `255.255.255.0` | `192.168.3.1` |

## ⚙️ Key Configurations Implemented
* **Hardware Expansion:** Added `HWIC-2T` serial interface cards to routers to establish point-to-point WAN connections.
* **WAN Serial Links:** Configured `/30` subnets (`10.10.10.0/30` and `20.20.20.0/30`) with `clock rate 64000` (and `2000000`) on DCE interfaces.
* **Static Routing:** Configured `ip route` tables on Colombo, Kandy, and Badulla routers to enable end-to-end communication across all remote LAN and WAN subnets.
* **Device Hardening & Documentation:** Added interface descriptions and MOTD banners (`banner motd`) across routers.

## 📂 Repository Contents
* `multi-branch-static-routing.pkt` - Complete Cisco Packet Tracer simulation file.
* `colombo-config.txt` - Running configuration (`show running-config`) for Colombo Router.
* `kandy-config.txt` - Running configuration (`show running-config`) for Kandy Router.
* `badulla-config.txt` - Running configuration (`show running-config`) for Badulla Router.
* `topology.png` - Network topology diagram.

## ✅ Verification & Testing
* **`show ip route`:** Verified that all static routes (`S`) were properly installed in the routing tables of all three routers.
* **`ping` & `tracert`:** Confirmed full end-to-end reachability and traced exact hop-by-hop packet paths between Colombo (`192.168.1.2`), Kandy (`192.168.2.2`), and Badulla (`192.168.3.2`).
