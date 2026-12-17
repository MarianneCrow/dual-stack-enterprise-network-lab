# dual-stack-enterprise-network-lab
# Dual-Stack (IPv4/IPv6) Enterprise Network & Device Hardening Lab

## Overview
Designed, configured, and validated a dual-stack enterprise network topology using **Cisco IOS CLI** and **Packet Tracer**. This lab demonstrates manual VLSM subnetting, IPv6 prefix segmentation, switch virtual interface (SVI) management, and device access hardening.

### Network Topology
* **Router (`R1`):** Cisco ISR 4321
* **Switch (`S1`):** Cisco Catalyst 2960
* **End Hosts:** 2 Workstations (`PC-A` and `PC-B`)

---

## IP Addressing & Subnetting Scheme

### IPv4 VLSM Allocation (`10.20.2.0/24`)

| Subnet | Network ID | Subnet Mask | Usable Host Range | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **Subnet A** (100 hosts) | `10.20.2.0/25` | `255.255.255.128` | `10.20.2.1` – `10.20.2.126` | `10.20.2.1` |
| **Subnet B** (20 hosts) | `10.20.2.128/27` | `255.255.255.224` | `10.20.2.129` – `10.20.2.158` | `10.20.2.129` |

### Device Interface Assignments

| Device | Interface | IPv4 Address | IPv6 Global Unicast Address | IPv6 Link-Local / Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | `G0/0/1` | `10.20.2.1/25` | `2001:dd56:baad:1::1/64` | `FE80::1` |
| **R1** | `G0/0/0` | `10.20.2.129/27` | `2001:dd56:baad:2::1/64` | `FE80::1` |
| **S1** | `VLAN 1` (SVI) | `10.20.2.2/25` | `2001:dd56:baad:1::2/64` | `FE80::1` |
| **PC-A** | `FastEthernet0` | `10.20.2.126/25` | `2001:dd56:baad:1:20a:41ff:fe8e:aa40` | `FE80::1` |
| **PC-B** | `FastEthernet0` | `10.20.2.158/27` | `2001:dd56:baad:2:2e0:8fff:fe4a:d29e` | `FE80::1` |

---

## Key Security & Configuration Tasks
* **SSH & Remote Access:** Generated 1024-bit RSA crypto keys, configured local user authentication, and restricted VTY lines to accept SSH connections only.
* **Credential Hardening:** Enforced a 10-character minimum password policy, configured encrypted privileged EXEC access, and encrypted all plaintext passwords.
* **Attack Surface Reduction:** Disabled DNS lookup, configured MOTD login banners, and administratively shut down all unused switch ports (`F0/1-4`, `F0/7-24`, `G0/1-2`).
* **Connectivity & Diagnostics:** Verified full dual-stack end-to-end reachability across all nodes and audited routing, ARP, and CDP neighbor tables via Cisco IOS CLI.

---

## Repository Contents
* `Practical Final F26.pdf` — Complete addressing tables, verification matrices, and CLI documentation.
* `M_Crow Final Skills Assessment.pkt` — Cisco Packet Tracer simulation file with saved running configurations.
