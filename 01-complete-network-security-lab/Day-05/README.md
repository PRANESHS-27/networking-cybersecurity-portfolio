# Day 05 – Network Scanning with Nmap

## 1. Objective
Learn network scanning using Nmap (Network Mapper). Understand host discovery, port scanning, service detection, and analysing scan results.

## 2. Tools Used
- Kali Linux
- Nmap
- Oracle VirtualBox
- Linux Terminal

## 3. Concepts Learned

### What is Nmap?
Nmap (Network Mapper) is an open-source network scanning tool used to discover hosts, identify open ports, and detect services running on network devices.

### Important Networking Terms

| Term | Description |
|---|---|
| IP Address | Identifies a device on a network |
| Port | Communication endpoint |
| Open Port | A service is accepting connections |
| Closed Port | No service is listening on the port |
| Filtered Port | A firewall or filter prevents a clear response |
| Service Detection | Identifies services running on open ports |

## 4. Practical Exercises

### Task 1 – Check Network Configuration
Command:
```bash
ip addr
```
Purpose: Identify the IP address and network interface of the Kali Linux machine.

### Task 2 – Check Nmap Installation
Command:
```bash
nmap --version
```
Purpose: Verify Nmap installation and check its version.

### Task 3 – Localhost Scanning
Command:
```bash
nmap 127.0.0.1
```
Purpose: Scan the local machine to identify open ports.

### Task 4 – Scan Kali Linux IP
Command:
```bash
nmap <KALI_IP>
```
Purpose: Scan the Kali Linux network interface IP and analyse the results.

### Task 5 – Network Host Discovery
Command:
```bash
nmap -sn 10.0.2.0/24
```
Purpose: Discover active hosts in the authorised VirtualBox network without performing a normal port scan.

### Task 6 – Service Version Detection
Command:
```bash
nmap -sV 127.0.0.1
```
Purpose: Identify services and attempt to determine their versions on open ports.

### Task 7 – Save Scan Results
Command:
```bash
mkdir -p ~/Day-05
nmap -sV 127.0.0.1 -oN ~/Day-05/nmap-results.txt
```
Purpose: Save scan results in a text file for future analysis.

## 5. Results and Observations

Record your actual scan results below:

- Kali Linux IP Address: [Add IP]
- Nmap Version: [Add version]
- Localhost Scan: [Add result]
- Kali IP Scan: [Add result]
- Active Hosts Discovered: [Add result]
- Open Ports: [Add result]
- Detected Services: [Add result]

## 6. Screenshots

Add screenshots of:

1. Network configuration using `ip addr`.
2. Nmap version verification.
3. Localhost scan.
4. Kali IP scan.
5. Network host discovery.
6. Service version detection.
7. Saved Nmap scan results.

## 7. Key Learnings

- Understood the purpose of Nmap in network security.
- Learned basic host discovery techniques.
- Understood open, closed, and filtered port states.
- Practised scanning localhost and the Kali Linux IP.
- Learned service version detection using `-sV`.
- Learned how to save scan results for documentation.

## 8. Security Note

Nmap scans were performed on my own machine and authorised lab network. Network scanning should only be performed on systems for which permission has been granted.

## 9. Conclusion

Successfully explored the fundamentals of network scanning using Nmap. Learned how to discover hosts, identify ports, detect services, and save scan results. These skills provide a foundation for further network security and penetration testing labs.

---
**Lab:** Home Network & Cybersecurity Lab  
**Day:** 05  
**Topic:** Network Scanning with Nmap