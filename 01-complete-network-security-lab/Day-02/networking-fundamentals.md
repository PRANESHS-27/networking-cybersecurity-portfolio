# Day 02 – Networking Fundamentals & Practical Lab

## 1. Objective
Learn networking fundamentals and inspect network interfaces, routing tables, connectivity, active connections and neighbor discovery using Kali Linux.

## 2. Environment
- OS: Kali Linux
- Virtualization: Oracle VirtualBox
- Network mode: VirtualBox NAT
- Interface: eth0
- IPv4: 10.0.2.15/24
- Gateway: 10.0.2.2

## 3. Topics Learned
- OSI 7-layer model
- TCP/IP model
- TCP vs UDP
- IPv4 addressing and subnetting
- Default gateway and routing
- Common network ports
- DHCP
- MAC addresses and ARP
- Network troubleshooting

## 4. Practical Commands

| Command | Purpose | Result |
|---|---|---|
| ip addr | Inspect interfaces and IP addresses | Successful |
| ip route | Inspect routing table | Successful |
| ping -c 4 10.0.2.2 | Test gateway connectivity | 0% packet loss |
| ping -c 4 8.8.8.8 | Test external connectivity | 50% packet loss |
| ss -tunap | Inspect network sockets | Successful |
| ip neigh | Inspect neighbor cache | Successful |

## 5. Observations
- Kali network interface eth0 was UP.
- VirtualBox assigned IPv4 address 10.0.2.15.
- Default gateway was 10.0.2.2.
- Gateway connectivity was successful.
- DHCP-related UDP communication was visible.
- Gateway MAC address was present in the neighbor table.
- External connectivity showed packet loss and requires further investigation.

## 6. Challenges
External ping testing produced 50% packet loss and one duplicate response. Further troubleshooting is required.

## 7. Conclusion
Successfully performed basic network inspection and connectivity testing using Kali Linux. Practiced Linux networking commands and learned how virtual network interfaces communicate through a NAT gateway.
