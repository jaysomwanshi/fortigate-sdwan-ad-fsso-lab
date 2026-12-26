\# 🛡️ Enterprise FortiGate Dual-ISP SD-WAN \& Active Directory FSSO Lab



!\[EVE-NG](https://shields.io)

!\[FortiGate](https://shields.io)

!\[Cisco IOL](https://shields.io)

!\[Active Directory](https://shields.io)



\## 📌 Project Overview

This project simulates a resilient \*\*Dual-Homed Enterprise Branch Perimeter\*\* built in \*\*EVE-NG\*\*. It integrates a \*\*FortiGate Next-Generation Firewall (NGFW)\*\* with dual independent ISPs (`ISP-01` and `ISP-02`), automated \*\*SD-WAN Performance SLA failover\*\*, and \*\*Windows Server Active Directory (FSSO)\*\* identity-based security enforcement.



\### 🎯 Key Engineering Objectives

\* \*\*High-Availability WAN Architecture:\*\* Bundled dual `/30` ISP uplinks into a logical SD-WAN Zone (`virtual-wan-link`) to eliminate single points of failure.

\* \*\*Proactive Path Steering \& Failover:\*\* Configured active ICMP Performance SLAs (`8.8.8.8`) measuring latency, jitter, and packet loss to detect upstream ISP black-hole outages within 3 seconds.

\* \*\*Out-of-Band (OOB) Management \& Hardening:\*\* Isolated administrative `HTTPS`/`SSH` access to a dedicated management interface (`port4`), restricting public-facing WAN ports strictly to `PING`.

\* \*\*Identity-Based Zero-Trust Policies:\*\* Integrated FortiGate with Windows Server Active Directory via LDAP and FSSO polling to enforce role-based firewall rules (`IT-Admins` vs. `Standard-Users`) rather than static IP policies.



\---



\## 🏗️ Network Topology \& IP Addressing Plan



!\[Network Topology](19-diagram-overview-lab.png)



| Device | Interface | Role / Zone | IP Address / Mask | Gateway / Next-Hop |

| :--- | :--- | :--- | :--- | :--- |

| \*\*FortiGate (`FGT1`)\*\* | `port1` | WAN1 (`ISP-01`) | `10.1.1.2/30` | `10.1.1.1` |

| \*\*FortiGate (`FGT1`)\*\* | `port2` | WAN2 (`ISP-02`) | `10.2.2.2/30` | `10.2.2.1` |

| \*\*FortiGate (`FGT1`)\*\* | `port3` | Internal LAN | `192.168.10.1/24` | — |

| \*\*FortiGate (`FGT1`)\*\* | `port4` | OOB Management | `DHCP` | Management Cloud |

| \*\*Cisco IOL (`ISP-01`)\*\* | `Ethernet0/0` / `Lo0` | Primary ISP | `10.1.1.1/30` / `8.8.8.8/32` | Return route to `192.168.10.0/24` |

| \*\*Cisco IOL (`ISP-02`)\*\* | `Ethernet0/0` / `Lo0` | Backup ISP | `10.2.2.1/30` / `8.8.8.8/32` | Return route to `192.168.10.0/24` |

| \*\*LAN Client (`VPC`)\*\* | `eth0` | Internal Host | `192.168.10.10/24` | `192.168.10.1` |



\---



\## 📸 Step-by-Step Build \& Deployment Walkthrough



\### Phase 1: EVE-NG Topology \& Node Provisioning

\* \*\*Nodes Deployed:\*\* 1x Fortinet FortiGate (`FGT1`), 2x Cisco IOL L3 Routers (`ISP-01`, `ISP-02`), 1x Cisco IOL L2 Switch (`LAN-SW`), 1x Virtual PC (`VPC`), and 1x `Management Cloud`.

\* \*\*Complete Wiring \& Boot Verification:\*\*



| Complete Topology Wiring | All Nodes Powered On \& Running |

| :---: | :---: |

| !\[Topology Wiring](16-topology-wiring.png) | !\[Up and Running](17-up-and-running.png) |



| Management Cloud Connection | LAN Client IP \& Gateway Verification |

| :---: | :---: |

| !\[Management Cloud](12-fortigate-to-management-cloud.png) | !\[VPC Static IP](18-vpc-static-ip%20set-and-overview.png) |



<details>

<summary>📂 <b>Click to expand full EVE-NG provisioning screenshots (Steps 01–15)</b></summary>

<br>



1\. \*\*EVE-NG Workspace Setup:\*\* !\[01](01-Eve-ng-01.png)

2\. \*\*Adding FortiGate \& Cisco Nodes:\*\* !\[02](02-add-node-02.png) !\[03](03-add-node-description-03.png) !\[04](04-node-added-04.png)

3\. \*\*Provisioning Dual ISPs \& L2 LAN Switch:\*\* !\[05](05-add-second-node-cisco-05.png) !\[06](06-add-node-l3-06.png) !\[07](07-LAN-SW-overview.png)

4\. \*\*Adding OOB Management Cloud:\*\* !\[08](08-Management-cloud-add.png) !\[09](09-diagram-overview-without-cables-connected.png)

5\. \*\*Connecting WAN \& LAN Links:\*\* !\[10](10-fortigate-to-r1.png) !\[11](11-fortigate-to-r2.png) !\[13](13-add-vpc.png) !\[14](14-vpc-overview.png) !\[15](15-vpc-connect-lan-sw.png)



</details>



\---



\## ⚙️ Core Implementation Highlights



\### 1. Dual-ISP SD-WAN \& Performance SLA Configuration

\* Configured `port1` and `port2` as SD-WAN members inside `virtual-wan-link`.

\* Deployed `Google\_DNS\_SLA` health-check probes (`interval 1000ms`, `failtime 3`, `recoverytime 3`) with thresholds set to \*\*100ms latency\*\*, \*\*30ms jitter\*\*, and \*\*5% packet loss\*\*.

\* Built an SLA-driven steering rule prioritizing `ISP-01` under normal conditions and automatically shifting traffic to `ISP-02` during link degradation or upstream outage.



\### 2. Simulated ISP Outage \& Failover Validation

\* \*\*Test Scenario:\*\* Initiated a continuous ICMP stream (`ping 8.8.8.8 -t`) from the LAN client (`192.168.10.10`) and shut down `Loopback0` on `ISP-01` to simulate an upstream provider black hole while keeping the physical link up.

\* \*\*Result:\*\* Within \*\*3 seconds\*\*, `diagnose sys sdwan health-check` flagged `member(1)` (`port1`) as `state(dead)` and seamlessly rerouted active traffic through `member(2)` (`port2`) with automatic failback upon recovery.



\---



\## 🔍 Verification \& Troubleshooting Commands

```bash

\# Verify SD-WAN member health, latency, jitter, and packet loss

diagnose sys sdwan health-check



\# Verify active SD-WAN steering rules and preferred egress member

diagnose sys sdwan service



\# Verify Active Directory FSSO authenticated user sessions

diagnose debug authd fsso list



\# Live packet capture confirming failover egress interface

diagnose sniffer packet any 'host 8.8.8.8 and icmp' 4 5

```



\---



\## 👨‍💻 Author

\*\*Jay Somwanshi\*\* — Network \& Cloud Security Engineer  

🔗 \[GitHub Portfolio](https://github.com)





