\# 🛡️ Enterprise FortiGate Dual-ISP SD-WAN \& Active Directory FSSO Lab



!\[EVE-NG](https://shields.io)

!\[FortiGate](https://shields.io)

!\[Cisco IOL](https://shields.io)

!\[Active Directory](https://shields.io)



\## 📌 Architecture Overview

End-to-end \*\*EVE-NG enterprise network security lab\*\* simulating a dual-homed corporate branch perimeter protected by a \*\*FortiGate NGFW\*\*, featuring dual ISP redundancy, automated SD-WAN SLA failover, and Windows Active Directory FSSO policies.



!\[Master Topology](Lab-01-Topology-Setup/19-diagram-overview-lab.png)



\## 📂 Lab Modules

1\. \*\*\[Lab 01: Topology Design, OOB Hardening \& Base Connectivity](./Lab-01-Topology-Setup)\*\* — EVE-NG node provisioning, `/30` WAN links, Layer 2/3 LAN switching, and Out-of-Band management isolation.

2\. \*\*\[Lab 02: Dual-ISP SD-WAN \& Automated Failover](./Lab-02-SDWAN-Failover)\*\* \*(In Progress)\* — `virtual-wan-link` zone setup, `Google\_DNS\_SLA` probes (`8.8.8.8`), and live 3-second ISP black-hole failover validation.

3\. \*\*\[Lab 03: Active Directory \& FSSO Identity Policies](./Lab-03-AD-FSSO)\*\* \*(Upcoming)\* — Windows Server LDAP/FSSO polling and group-based zero-trust firewall enforcement.



