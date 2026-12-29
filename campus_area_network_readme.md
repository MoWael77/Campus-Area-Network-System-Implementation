# Campus Area Network (CAN) Design & Implementation

A scalable, secure, and high-availability Campus Area Network designed and implemented to provide full end-to-end connectivity across both wired and wireless segments. This project focuses on efficient IP address management, automated host configuration, external internet access, and encrypted remote communications.

## 📌 Project Overview

This project simulates/implements a multi-department Campus Area Network (CAN) engineered to handle diverse traffic requirements across campus buildings. By integrating dynamic IP assignment, optimized subnetting, and secure tunneling protocols, the network ensures seamless internal communication while maintaining strong perimeter security and controlled external access.

### Key Objectives

* Achieve full end-to-end connectivity between all https://github.com/MoWael77/Campus-Area-Network-System-Implementationwired and wireless subnets.

* Eliminate IP address wastage using Variable Length Subnet Masking (VLSM).

* Automate network configuration for end devices to reduce administrative overhead.

* Enable secure external internet access and encrypted site-to-site/remote communication.

## 🚀 Features & Technologies Implemented

* **Wired & Wireless Integration:** Unified network topology connecting end-user workstations, servers, and Wireless Access Points (WAPs) with seamless routing between segments.

* **VLSM (Variable Length Subnet Masking):** Custom subnetting scheme tailored to each department's specific host requirements, maximizing IPv4 address space efficiency and leaving room for future scalability.

* **DHCP (Dynamic Host Configuration Protocol):** Automated dynamic assignment of IP addresses, subnet masks, default gateways, and DNS server details across client segments.

* **NAT (Network Address Translation):** Configured at the edge router to translate private internal IP addresses to public IP addresses, enabling secure external internet access while conserving public IPv4 space.

* **IPsec VPN:** Implemented encrypted IPsec VPN tunnels to ensure confidential, integrity-checked, and authenticated communication for remote access and external branch/campus links.

## 🏗️ Network Architecture & Topology

*(Tip: Replace the placeholder below with an image of your network topology, e.g., from Cisco Packet Tracer, GNS3, or EVE-NG.)*

```
[ Remote User / Branch ] <--- (IPsec VPN Tunnel) ---> [ Edge Router (NAT / DHCP) ] ---> [ ISP / Internet ]
                                                              |
                                                     [ Core Layer Switch ]
                                                     /          |          \
                                         [ Building A ]   [ Building B ]   [ Server Farm ]
                                        (Wired/Wireless) (Wired/Wireless)   (DNS / Web)

```

## 📊 IP Addressing Scheme (VLSM)

Below is a template table you can fill in with your exact VLSM calculations:

| Subnet / Department | Required Hosts | Network Address | Subnet Mask (CIDR) | Usable IP Range | Default Gateway | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **Department A (Wired)** | *e.g., 100* | `192.168.10.0` | `/25` (`255.255.255.128`) | `192.168.10.1` – `.126` | `192.168.10.1` | 
| **Department B (Wireless)** | *e.g., 50* | `192.168.10.128` | `/26` (`255.255.255.192`) | `192.168.10.129` – `.190` | `192.168.10.129` | 
| **Server Farm** | *e.g., 10* | `192.168.10.192` | `/28` (`255.255.255.240`) | `192.168.10.193` – `.206` | `192.168.10.193` | 
| **WAN / Point-to-Point** | `2` | `192.168.10.208` | `/30` (`255.255.255.252`) | `192.168.10.209` – `.210` | `N/A` | 

## 🛠️ Tools & Equipment Used

* **Simulation / Lab Environment:** *(e.g., Cisco Packet Tracer / GNS3 / EVE-NG)*

* **Protocols:** IPv4, VLSM, DHCP, NAT/PAT, IPsec VPN, *(add routing protocols used, e.g., OSPF, EIGRP, Static Routing)*, IEEE 802.11 (Wi-Fi)

* **Hardware / Virtual Devices:** Routers, Layer 2/Layer 3 Switches, Wireless Access Points (WAPs), Servers, End-user PCs/Laptops

## 📂 Repository Structure

```
├── configs/              # Device running-config backups (Routers, Switches)
├── docs/                 # VLSM calculations, IP plans, and documentation
├── images/               # Network topology diagrams and verification screenshots
├── topology.pkt          # Project simulation file (update extension if needed)
└── README.md             # Project documentation

```

## ✅ Testing & Verification

The network was verified using the following tests:

1. **End-to-End Connectivity:** Verified via `ping` and `traceroute` between all wired, wireless, and server subnets.

2. **DHCP Lease Verification:** Confirmed dynamic IP allocation on client devices using `ipconfig /all` and router checks (`show ip dhcp binding`).

3. **NAT Translation:** Validated internal-to-external translation using `show ip nat translations` while accessing simulated external resources.

4. **IPsec VPN Tunnel:** Verified encrypted traffic and active security associations using `show crypto isakmp sa` and `show crypto ipsec sa`.

## 🚀 Getting Started

1. Clone this repository:

   ```
   git clone https://github.com/your-username/your-repo-name.git
   
   ```

2. Open the simulation file (e.g., `topology.pkt`) in your preferred network simulator.

3. Allow a few moments for routing tables, DHCP pools, and wireless associations to converge.

4. Test connectivity using the verification commands listed above.

## 👤 Author

**Your Name**

* GitHub: [@your-username](https://github.com/your-username)

* LinkedIn: [Your LinkedIn Profile](https://linkedin.com/in/your-profile)