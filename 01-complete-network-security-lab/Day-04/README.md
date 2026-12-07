# Day 04 – Network Packet Analysis Using Wireshark

## 1. Objective

To understand how network communication works at the packet level by capturing and analyzing network traffic using Wireshark.

The main objective was to inspect ICMP, DNS, and TCP packets, understand their communication patterns, and practice Wireshark display filters.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Host Operating System | Windows |
| Virtualization | Oracle VirtualBox |
| Guest Operating System | Kali Linux Rolling 2026.3 |
| Network Interface | eth0 |
| Kali IP Address | 10.0.2.15 |
| Network Configuration | NAT |
| Packet Analyzer | Wireshark |

## 3. Initial Network Verification

Before starting packet analysis, network connectivity was verified.

### Commands Used

Check network interfaces:

```bash
ip -br addr
```

Test internet connectivity:

```bash
ping -c 4 google.com
```

### Observations

- Network interface `eth0` was active.
- Kali Linux received the IP address `10.0.2.15/24`.
- Successfully resolved `google.com`.
- Received all 4 ICMP replies.
- Packet loss: 0%.

## 4. Wireshark Installation and Setup

Updated the Kali Linux package repository:

```bash
sudo apt update
```

Installed Wireshark:

```bash
sudo apt install wireshark -y
```

Checked the installation:

```bash
wireshark --version
```

Started Wireshark:

```bash
sudo wireshark
```

Selected the `eth0` network interface to capture live network traffic.

## 5. Practical Experiments

### Experiment 1 – ICMP Packet Analysis

**Objective:** Capture and analyze ICMP Echo Request and Echo Reply packets.

Command used:

```bash
ping -c 5 8.8.8.8
```

Wireshark display filter:

```text
icmp
```

**Observations:**

- Source IP: `10.0.2.15`
- Destination IP: `142.251.43.142`
- Protocol: ICMP
- Packet length: 98 bytes
- Observed Echo Request and Echo Reply packets.
- Wireshark displayed 8 matching ICMP packets.

**Result:**

Successfully captured and identified ICMP request and response packets. Understood how ping uses ICMP to test network connectivity.

### Experiment 2 – DNS Packet Analysis

**Objective:** Capture and inspect DNS queries and responses.

Command used:

```bash
nslookup example.com
```

Wireshark display filter:

```text
dns
```

**Observations:**

- Source IP observed: `10.0.2.15`
- DNS resolver observed: `172.16.16.16`
- DNS protocol: UDP
- Destination port for DNS queries: 53
- Observed DNS query and response packets.
- Inspected the DNS response inside the packet details panel.
- Wireshark displayed 11 matching DNS packets in the captured session.

**Result:**

Successfully captured DNS traffic and understood how a client communicates with a DNS resolver to resolve domain names into IP addresses.

### Experiment 3 – TCP Packet Analysis

**Objective:** Capture and understand TCP communication.

Command used:

```bash
curl http://example.com
```

Wireshark display filter:

```text
tcp
```

Additional filter:

```text
tcp.flags.syn == 1
```

**Observations:**

- Captured TCP communication between the Kali machine and remote hosts.
- Observed TCP traffic using destination port 80.
- Identified TCP SYN and SYN-ACK packets.
- Observed ACK packets in the TCP capture.
- Identified HTTP GET request.
- Observed HTTP/1.1 200 OK response.

**TCP Three-Way Handshake:**

1. SYN – Client requests a connection.
2. SYN-ACK – Server acknowledges the request.
3. ACK – Client acknowledges the server.

**Result:**

Successfully captured TCP and HTTP traffic and identified the packets involved in TCP connection establishment.

### Experiment 4 – Packet Structure Analysis

**Objective:** Understand the different protocol layers inside a network packet.

Selected captured packets and expanded their protocol details in Wireshark.

Inspected:

1. Frame
2. Ethernet II
3. Internet Protocol Version 4
4. User Datagram Protocol
5. Transmission Control Protocol
6. Domain Name System

**Result:**

Understood how Wireshark displays packet information and how different network protocol layers are structured.

## 6. Wireshark Display Filters Practiced

| Display Filter | Purpose |
|---|---|
| `icmp` | Display ICMP packets |
| `dns` | Display DNS packets |
| `tcp` | Display TCP packets |
| `udp` | Display UDP packets |
| `arp` | Display ARP packets |
| `http` | Display HTTP packets |
| `ip.addr == 8.8.8.8` | Display traffic involving a specific IPv4 address |
| `tcp.flags.syn == 1` | Display TCP SYN packets |
| `dns.qry.name == "example.com"` | Display DNS queries for example.com |

## 7. Key Concepts Learned

### ICMP
Internet Control Message Protocol is used for network diagnostics and error reporting. The ping command uses ICMP Echo Request and Echo Reply messages.

### DNS
Domain Name System translates domain names into IP addresses so devices can communicate with the correct servers.

### TCP
Transmission Control Protocol provides reliable, connection-oriented communication between devices.

### TCP Three-Way Handshake
The TCP connection establishment process uses SYN, SYN-ACK, and ACK packets.

### Packet Capture
Packet capture is the process of collecting network traffic for inspection, troubleshooting, and security analysis.

### Wireshark Display Filters
Display filters help isolate specific network protocols, IP addresses, and packet characteristics during traffic analysis.

## 8. Security Relevance

Packet analysis is an important skill in cybersecurity and network security.

It can help security analysts:

- Investigate unusual network traffic.
- Understand communication between devices.
- Identify suspicious DNS requests.
- Troubleshoot network connectivity.
- Inspect TCP connection behavior.
- Investigate potential network security incidents.

Note: HTTP traffic is unencrypted. Packet captures may expose transmitted information, so only authorized lab traffic should be captured and shared.

## 9. Screenshots

The following screenshots document the practical experiments:

| Screenshot | Description |
|---|---|
| 01-wireshark-interface.png | Wireshark running and capturing on eth0 |
| 02-icmp-packet-capture.png | ICMP Echo Request and Echo Reply |
| 03-dns-packet-analysis.png | DNS queries, responses, and packet details |
| 04-tcp-packet-analysis.png | TCP and HTTP traffic analysis |
| 05-tcp-syn-filter.png | TCP SYN display filter |

## 10. Challenges and Observations

- Learned how to select the correct network interface for packet capture.
- Practiced generating network traffic from a separate terminal.
- Understood the difference between DNS, ICMP, and TCP traffic.
- Learned how to apply Wireshark display filters.
- Explored packet details and protocol layers.
- Observed a desktop integration warning when launching Wireshark, but packet capture continued successfully.

## 11. Learning Outcomes

After completing this lab, I learned:

- How to install and launch Wireshark.
- How to capture live network traffic.
- How to analyze ICMP packets.
- How DNS queries and responses work.
- How to identify TCP connection establishment packets.
- How to inspect HTTP requests and responses.
- How to use Wireshark display filters.
- How packet analysis supports cybersecurity investigations.

## 12. Conclusion

Successfully completed a practical network packet analysis lab using Wireshark on Kali Linux.

Captured and analyzed ICMP, DNS, and TCP traffic, explored packet structures, and practiced different display filters.

This lab provided practical experience in understanding network communication and introduced an important skill used in network troubleshooting, cybersecurity monitoring, and security analysis.

---

**Learning Path:** Networking & Cybersecurity Home Lab

**Day:** 04

**Tool:** Wireshark

**Status:** Practical experiments completed