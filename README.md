# 🖧 OSPF Redistribution – Cisco Packet Tracer Project

This repository features a professional **OSPF Redistribution** configuration built with **Cisco Packet Tracer**, demonstrating how to redistribute routes between different routing protocols and areas in enterprise networks. The project focuses on redistribution setup, route verification, and maintaining routing consistency across multiple networks.

---

# 🖼️ Network Topology Preview

![OSPF Redistribution Topology](redistribute.png)

---

# 📁 Project Structure

```
single-area-ospf-redistribute/
├── (Omar Shavadze) ospf redistribution practice.pkt   # Cisco Packet Tracer topology file
├── OSPF-Network.png                                  # Network topology screenshot
└── README.md                                         # Project documentation
```

---

# ✨ Project Features

This project includes **core OSPF redistribution configurations** between different routing protocols and OSPF areas, focusing on network connectivity and dynamic route exchange.

## 1️⃣ Redistribution Configuration
Implements **OSPF route redistribution** to exchange routes between OSPF and other protocols (e.g., RIP, EIGRP) or different OSPF areas.

## 2️⃣ Router Adjacency and Route Propagation
Demonstrates OSPF neighbor relationships and how redistributed routes propagate across multiple routers.

## 3️⃣ Subnetting and IP Addressing
Uses efficient **IPv4 subnetting** to organize networks and optimize IP address allocation.

## 4️⃣ Connectivity Verification
Ensures end-to-end communication using **ICMP (ping)** tests and checks routing tables for redistributed routes.

---

# 🎛️ Verification Commands

Key Cisco CLI commands used to verify OSPF redistribution:

- `show ip route` → Displays all learned routes, including redistributed ones  
- `show ip protocols` → Confirms active routing processes and redistribution settings  
- `show ip ospf neighbor` → Verifies OSPF adjacencies  
- `ping` → Tests connectivity between hosts across redistributed networks  

---

# 📊 Technical Highlights

- **Routing Protocols:** OSPFv2, with redistribution from other protocols or areas  
- **Devices:** Cisco Routers, Switches, and PCs  
- **Addressing Scheme:** IPv4 with Subnetting  
- **Skills Demonstrated:**  
  - OSPF Redistribution Configuration  
  - Router Interface Setup  
  - Neighbor Relationship Verification  
  - Routing Table Analysis  
  - Network Troubleshooting in Packet Tracer  

---

# 🙋‍♂️ Author

- **Name:** Omar Shavadze  
- **Role:** Network Administrator  
- **GitHub:** [Omari-484](https://github.com/Omari-484)  

---

# 📌 Notes

- Built using **Cisco Packet Tracer v8.x**  
- Designed for **CCNA-level routing practice**  
- Demonstrates **dynamic routing, redistribution, subnetting, and troubleshooting skills**  
- Ideal for showcasing **network administration and routing expertise** in a professional portfolio or resume
