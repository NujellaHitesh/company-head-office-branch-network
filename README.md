# Company Head Office and Branch Network

## Project Overview

Designed and implemented a medium-sized enterprise network using **Cisco Packet Tracer**, connecting a Head Office and a Branch Office through an ISP router.

This project demonstrates practical CCNA networking concepts, including VLAN segmentation, inter-VLAN routing, DHCP, WAN connectivity, static routing, NAT/PAT, Access Control Lists (ACLs), and SSH device management.

## Network Architecture

The network consists of:

- 3 Cisco 2911 routers (HQ, Branch, ISP)
- 2 Cisco 2960 switches
- 6 PCs
- 1 Server
- 1 Network Printer

### Network Topology

![Network Topology](Screenshots/01-Network-Topology.png)

## Technologies and Concepts

- Cisco Packet Tracer
- VLAN configuration and segmentation
- IEEE 802.1Q trunking
- Router-on-a-Stick
- Inter-VLAN routing
- DHCP configuration
- WAN connectivity
- Static routing
- Network Address Translation (NAT)
- Port Address Translation (PAT)
- Extended Access Control Lists (ACLs)
- SSH remote device management
- Network troubleshooting and verification

## IP Addressing Plan

### Head Office

| VLAN | Department | Network | Default Gateway |
|---|---|---|---|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Finance | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Servers | 192.168.40.0/24 | 192.168.40.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |

### Branch Office

| VLAN | Department | Network | Default Gateway |
|---|---|---|---|
| 110 | HR | 192.168.110.0/24 | 192.168.110.1 |
| 120 | IT | 192.168.120.0/24 | 192.168.120.1 |
| 130 | Sales | 192.168.130.0/24 | 192.168.130.1 |
| 199 | Management | 192.168.199.0/24 | 192.168.199.1 |

### WAN Addressing

| Connection | Interface | IP Address |
|---|---|---|
| HQ to ISP | R1 G0/1 | 10.0.0.1/30 |
| ISP to HQ | R3 G0/0 | 10.0.0.2/30 |
| Branch to ISP | R2 G0/1 | 10.0.0.5/30 |
| ISP to Branch | R3 G0/1 | 10.0.0.6/30 |

## Key Implementations

### 1. VLAN Segmentation

Created separate VLANs for departments at both offices to logically segment the network.

### 2. Inter-VLAN Routing

Configured Router-on-a-Stick using IEEE 802.1Q subinterfaces to enable communication between permitted VLANs.

### 3. DHCP

Configured DHCP pools on both office routers to automatically assign IP addresses, default gateways, and DNS settings.

### 4. WAN and Static Routing

Connected both offices through an ISP router and configured static routes for communication between office networks.

### 5. NAT and PAT

Configured NAT overload on both office routers to allow internal devices to access an external test destination.

Implemented NAT exemption rules to preserve private IP addresses for inter-office communication.

### 6. Access Control Lists

Implemented extended ACL security policies:

- HQ: Block HR VLAN 10 from accessing Finance VLAN 30.
- Branch: Block HR VLAN 110 from accessing Sales VLAN 130.
- Permit other traffic according to the configured policies.

### 7. SSH Management

Configured SSH version 2 for secure remote management of network devices.

## Verification and Testing

The following tests were performed:

- Verified VLAN creation and access-port assignments.
- Verified trunk links.
- Verified router subinterfaces.
- Confirmed DHCP address allocation.
- Tested inter-VLAN connectivity.
- Tested HQ-to-Branch communication.
- Tested Branch-to-HQ communication.
- Verified NAT/PAT translations on both office routers.
- Tested ACL restrictions and permitted traffic.
- Verified connectivity to the ISP test destination.

## Screenshots

The following screenshots document the project configuration and verification process.

1. [Network Topology](Screenshots/01-Network-Topology.png)
2. [HQ VLAN Configuration](Screenshots/02-HQ-VLAN-Configuration.png)
3. [Branch VLAN Configuration](Screenshots/03-Branch-VLAN-Configuration.png)
4. [Inter-VLAN Routing](Screenshots/04-Inter-VLAN-Routing.png)
5. [DHCP Verification](Screenshots/05-DHCP-Verification.png)
6. [Static Routing](Screenshots/06-Static-Routing.png)
7. [NAT Configuration](Screenshots/07-NAT-Configuration.png)
8. [PAT Verification](Screenshots/08-PAT-Verification.png)
9. [ACL Verification](Screenshots/09-ACL-Verification.png)
10. [SSH Verification](Screenshots/10-SSH-Verification.png)
11. [End-to-End Connectivity](Screenshots/11-End-to-End-Connectivity.png)

## Project Structure

```text
company-head-office-branch-network/
│
├── Company-HQ-Branch-Network.pkt
├── README.md
│
└── Screenshots/
    ├── 01-Network-Topology.png
    ├── 02-HQ-VLAN-Configuration.png
    ├── 03-Branch-VLAN-Configuration.png
    ├── 04-Inter-VLAN-Routing.png
    ├── 05-DHCP-Verification.png
    ├── 06-Static-Routing.png
    ├── 07-NAT-Configuration.png
    ├── 08-PAT-Verification.png
    ├── 09-ACL-Verification.png
    ├── 10-SSH-Verification.png
    └── 11-End-to-End-Connectivity.png
```

## Learning Outcomes

Through this project, I gained practical experience in:

- Designing an enterprise network topology.
- Configuring routers and switches.
- Implementing VLANs and inter-VLAN routing.
- Configuring WAN connectivity and static routes.
- Implementing NAT/PAT and ACL-based security.
- Troubleshooting network connectivity.
- Verifying network configurations using Cisco IOS commands.

## Author

**Nujella Hitesh Babu**

GitHub: https://github.com/NujellaHitesh

**Project Repository:**  
https://github.com/NujellaHitesh/company-head-office-branch-network