# 🛡️ Enterprise FortiGate Dual-ISP SD-WAN & Active Directory FSSO Lab

![EVE-NG](https://shields.io)
![FortiGate](https://shields.io)
![Cisco IOL](https://shields.io)
![Active Directory](https://shields.io)

## 📌 Executive Summary
This project demonstrates the end-to-end design, deployment, and validation of a **Dual-Homed Enterprise Branch Perimeter** in **EVE-NG**. Built to mirror real-world enterprise network security standards, the architecture eliminates single points of failure using **FortiGate SD-WAN Performance SLAs** across dual independent ISPs (`ISP-01` and `ISP-02`), enforces **Out-of-Band (OOB) management isolation**, and integrates **Windows Active Directory (FSSO)** for identity-based zero-trust access control.

---

## 🏗️ Final Enterprise Topology & IP Addressing Plan

![Complete Enterprise Lab Topology](19-diagram-overview-lab.png)

### Architectural Design Decisions (Why This Matters)
* **Point-to-Point `/30` WAN Subnets (`10.1.1.0/30` & `10.2.2.0/30`):** Conserves public IPv4 address space on direct firewall-to-ISP links while isolating routing domains.
* **Simulated Internet SLA Probes (`8.8.8.8/32`):** Configured `Loopback0` interfaces on both ISP routers with static return routes (`192.168.10.0/24`), enabling active ICMP health monitoring to detect upstream ISP "black-hole" failures even when physical interfaces remain up.
* **Layer 2 / Layer 3 Separation:** Deployed an L2 Cisco IOL switch (`LAN-SW`) to handle intra-VLAN MAC switching for internal endpoints (`192.168.10.0/24`), keeping the FortiGate (`192.168.10.1`) focused on Layer 3 routing, NAT, and stateful packet inspection.

| Device | Interface | Security Zone / Role | IP Address / Mask | Gateway / Next-Hop |
| :--- | :--- | :--- | :--- | :--- |
| **FortiGate (`FGT1`)** | `port1` | WAN1 (`ISP-01` Primary) | `10.1.1.2/30` | `10.1.1.1` |
| **FortiGate (`FGT1`)** | `port2` | WAN2 (`ISP-02` Backup) | `10.2.2.2/30` | `10.2.2.1` |
| **FortiGate (`FGT1`)** | `port3` | Internal LAN Gateway | `192.168.10.1/24` | — |
| **FortiGate (`FGT1`)** | `port4` | OOB Management | `DHCP` | Management Cloud |
| **Cisco IOL (`ISP-01`)** | `Ethernet0/0` / `Lo0` | Primary Upstream ISP | `10.1.1.1/30` / `8.8.8.8/32` | Route to `192.168.10.0/24` |
| **Cisco IOL (`ISP-02`)** | `Ethernet0/0` / `Lo0` | Secondary Upstream ISP | `10.2.2.1/30` / `8.8.8.8/32` | Route to `192.168.10.0/24` |
| **LAN Client (`VPC`)** | `eth0` | Internal Endpoint | `192.168.10.10/24` | `192.168.10.1` |

---

## 🛠️ Step-by-Step Build & Engineering Walkthrough

### 1. Out-of-Band (OOB) Management & Attack Surface Hardening
To prevent administrative lockout during routing changes and eliminate external brute-force exposure, management access (`HTTPS`/`SSH`) was isolated strictly to `port4` via the `Management Cloud`, while internet-facing WAN ports (`port1`/`port2`) were hardened to allow only `PING`.

| Out-of-Band Management Cloud Integration | Unwired Pre-Check & Zone Planning |
| :---: | :---: |
| ![OOB Management Cloud](12-fortigate-to-management-cloud.png) | ![Pre-Wiring Architecture](09-diagram-overview-without-cables-connected.png) |

---

### 2. Full Topology Wiring & Operational Boot Verification
All physical links were mapped cleanly across WAN, LAN, and Management zones, followed by full node initialization and Layer 2/Layer 3 interface bring-up.

| Complete Topology Interconnects | All Nodes Active & Operational |
| :---: | :---: |
| ![Complete Topology Wiring](16-topology-wiring.png) | ![Nodes Up and Running](17-up-and-running.png) |

---

### 3. Internal Endpoint Provisioning & Gateway Reachability
Configured the internal LAN client (`192.168.10.10/24`) with default gateway `192.168.10.1` (`FGT1 port3`), validating ARP resolution across `LAN-SW` and local gateway reachability before enabling WAN NAT policies.

![LAN Client Static IP and Gateway Configuration](18-vpc-static-ip%20set-and-overview.png)

<details>
<summary>📂 <b>Expand Full EVE-NG Provisioning Gallery (Steps 01–15)</b></summary>
<br>

* **Lab Initialization & FortiGate VM Setup:**  
  ![Step 01](01-Eve-ng-01.png) ![Step 02](02-add-node-02.png) ![Step 03](03-add-node-description-03.png) ![Step 04](04-node-added-04.png)
* **Cisco IOL Dual-ISP & L2 Switch Provisioning:**  
  ![Step 05](05-add-second-node-cisco-05.png) ![Step 06](06-add-node-l3-06.png) ![Step 07](07-LAN-SW-overview.png)
* **Management Cloud & Point-to-Point Link Cabling:**  
  ![Step 08](08-Management-cloud-add.png) ![Step 10](10-fortigate-to-r1.png) ![Step 11](11-fortigate-to-r2.png)
* **LAN Client Node & Switch Uplink Cabling:**  
  ![Step 13](13-add-vpc.png) ![Step 14](14-vpc-overview.png) ![Step 15](15-vpc-connect-lan-sw.png)

</details>

---

## ⚙️ Core Security & SD-WAN Capabilities Demonstrated

1. **Dual-ISP SD-WAN (`virtual-wan-link`):** Bundled `port1` and `port2` into a unified SD-WAN zone to simplify static routing (`0.0.0.0/0`) and stateful firewall policy management.
2. **Active Performance SLA Monitoring:** Configured `Google_DNS_SLA` (`8.8.8.8`) polling every `1000ms` (`failtime 3`, `recoverytime 3`) with thresholds of **100ms latency**, **30ms jitter**, and **5% packet loss**.
3. **Sub-3-Second Automated Failover:** Verified seamless traffic shift from `ISP-01` to `ISP-02` during simulated upstream black-hole outages (`Loopback0` shutdown on `ISP-01`) with automatic failback upon recovery.
4. **Identity-Based Firewalling (AD & FSSO):** Designed for integration with Windows Server Active Directory via LDAP/FSSO polling to enforce role-based security profiles (`IT-Admins` vs. `Standard-Users`).

---

## 🔍 CLI Verification & Troubleshooting Reference
```bash
# 1. Inspect real-time SD-WAN SLA health, latency, jitter, and packet loss
diagnose sys sdwan health-check

# 2. Verify active SD-WAN steering rules and preferred egress member
diagnose sys sdwan service

# 3. Audit authenticated Active Directory users via FSSO
diagnose debug authd fsso list

# 4. Run live packet sniffer to confirm egress interface during failover
diagnose sniffer packet any 'host 8.8.8.8 and icmp' 4 5
```

---

## 👨‍💻 Author
**Jay Somwanshi** — Network & Cloud Security Engineer  
🔗 [Main Portfolio](https://github.com/jaysomwanshi)
