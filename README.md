# Multi-Branch Company Network Design

## Project Overview
This project involves designing and simulating a multi-branch company network using **Cisco Packet Tracer**. The company consists of four branches located in Cairo, Alexandria, Aswan, and Port Said, with each branch hosting a separate department.

The network is designed to provide communication between all branches while ensuring that each branch has its own IP addressing scheme, DHCP server, wireless connectivity, and network infrastructure.

## 1. Company Structure

The company consists of four branches:

| Branch | Department | Maximum Hosts |
|---|---|---:|
| Alexandria | IT | Not specified |
| Cairo | Finance | 300 |
| Aswan | Marketing | 20 |
| Port Said | Human Resources (HR) | Not specified |

## 2. Network Requirements

The network design satisfies the following requirements:

- Each branch has its own IP network.
- IP addressing is selected according to the required number of hosts and suitable network class.
- Each branch contains:
  - One router.
  - At least two switches.
  - At least two connected devices with unique IP addresses.
  - One open wireless access point with at least one connected Wi-Fi device.
  - One DHCP server to dynamically assign IP addresses to connected devices.
- Alexandria branch hosts:
  - A Web Server.
  - A DNS Server.
- The company website hosted in Alexandria must be accessible from all four branches using its domain name.

## 3. Network Topology

The network follows a hierarchical multi-branch topology, with Alexandria acting as the central branch.

The branch connections are organized as follows:

- **Alexandria:** Central branch connected directly to Cairo and Port Said.
- **Cairo:** Connected directly to Alexandria and acts as an intermediate connection for Aswan.
- **Aswan:** Connected to Alexandria through Cairo.
- **Port Said:** Connected directly to Alexandria.

This topology allows all four branches to communicate through the interconnected routers.

## 4. IP Addressing

Each branch uses a separate IP addressing network to ensure proper network segmentation.

The addressing scheme considers the maximum number of hosts required by each branch:

- **Aswan:** A network supporting at least 20 hosts.
- **Cairo:** A network supporting at least 300 hosts.
- **Alexandria and Port Said:** Separate networks with addresses appropriate to their requirements.

Network classes A, B, and C are considered when selecting the appropriate addressing ranges.

## 5. Network Services

### DHCP
Each branch has its own DHCP server responsible for automatically assigning IP addresses to devices within its local network.

### DNS
A DNS server is configured in Alexandria to resolve the company's website domain name into the Web Server's IP address.

### Web Server
The Web Server is hosted in Alexandria. Users from all four branches can access the company website using its configured domain name.

### Wireless Connectivity
Each branch includes an open Wi-Fi access point, allowing wireless devices to connect to the network and obtain IP addresses through DHCP.

## 6. Connectivity and Testing

The following functionalities are implemented and tested in Cisco Packet Tracer:

- Communication between devices within the same branch.
- Communication between devices across different branches.
- DHCP address assignment in all four branches.
- Wireless connectivity in every branch.
- DNS domain name resolution.
- Access to the Alexandria Web Server using its domain name from all four branches.
- Routing between branches according to the specified topology.

## 7. Tools Used

- **Cisco Packet Tracer** – Network design, configuration, and simulation.
- **Networking Concepts** – IP addressing, subnetting, DHCP, DNS, routing, and switching.

## 8. Project File

The repository includes the Cisco Packet Tracer project file:

- `Company_Network.pkt` – Complete network topology and configurations.

## 9. Expected Outcome

A fully connected multi-branch company network where all four branches operate on separate IP networks while maintaining communication with each other. All users can obtain IP addresses automatically, connect through wired or wireless devices, and access the company's website hosted in Alexandria using its domain name.

---

**Project Type:** Computer Networks  
**Implementation:** Cisco Packet Tracer
