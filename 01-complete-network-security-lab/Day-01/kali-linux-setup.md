# Day 01 – Network & Cybersecurity Lab Setup

## 1. Objective

Set up a personal cybersecurity lab using VirtualBox and Kali Linux. Prepare the environment for learning networking, system administration, and practical cybersecurity.

## 2. System Information

| Component | Configuration |
|---|---|
| Host OS | Windows |
| Processor | Intel Core i5-1235U (12th Gen) |
| RAM | 16 GB |
| Virtualization | Enabled |
| VirtualBox | 7.2.22 |
| Lab Storage | E: Drive |

## 3. Lab Directory Structure

Created a dedicated workspace on the E: drive.

```text
E:\Cybersecurity-Lab\
├── VirtualMachines\
├── ISO\
├── Documentation\
├── Screenshots\
├── Configurations\
└── Reports\
```

Configured VirtualBox to store virtual machines in:

`E:\Cybersecurity-Lab\VirtualMachines`

## 4. Kali Linux Installation

- Downloaded Kali Linux 2026.3 VirtualBox image.
- Extracted the downloaded archive.
- Imported the virtual machine into Oracle VirtualBox.
- Configured virtual machine resources:
  - RAM: 3 GB
  - CPU: 2 cores
  - Network Adapter: NAT
- Successfully booted Kali Linux.
- Changed the default login password.

## 5. System Verification

### Check operating system

```bash
cat /etc/os-release
```

**Result:** Kali GNU/Linux Rolling – Version 2026.3.

### Check memory

```bash
free -h
```

**Result:** Approximately 2.9 GiB total memory available to the virtual machine.

### Check CPU

```bash
nproc
```

**Result:** 2 CPU cores allocated.

## 6. Basic Network Configuration

### Inspect network interfaces

```bash
ip addr
```

**Observations:**
- Network interface: `eth0`
- IPv4 address: `10.0.2.15/24`
- Loopback interface: `lo`

### Inspect routing table

```bash
ip route
```

**Observations:**
- Default gateway: `10.0.2.2`
- Network: `10.0.2.0/24`
- Interface: `eth0`

## 7. Network Connectivity Testing

### Test 1: IP connectivity

```bash
ping -c 4 8.8.8.8
```

**Result:** 4 packets transmitted, 4 received, 0% packet loss.

### Test 2: DNS resolution

```bash
ping -c 4 google.com
```

**Result:** Domain successfully resolved to `142.250.207.78`. All 4 packets received with 0% packet loss.

## 8. Practical Network Inspection

### Task 1: Network Interface Inspection

Command:

```bash
ip -br addr
```

**Observations:**
- `lo` is the loopback interface.
- `eth0` is the active network interface.
- Kali IPv4 address: `10.0.2.15/24`.
- Network interface status: UP.
- IPv6 addresses were also assigned to `eth0`.

### Task 2: Neighbour Table Inspection

Command:

```bash
ip neigh
```

**Initial observation:**
- Detected IPv6 link-local router address: `fe80::2`.
- Router MAC address: `52:54:00:12:35:00`.
- Initial neighbour state: STALE.

**Learning:** The neighbour table stores information about devices discovered on the local network, including their IP and MAC addresses.

### Task 3: Listening Port Inspection

Command:

```bash
ss -tuln
```

**Observation:**
- No listening TCP or UDP sockets were displayed during inspection.

**Learning:** Listening ports indicate services waiting for network connections. Identifying them helps understand a system's network attack surface.

## 9. Default Gateway Connectivity Test

### Command

```bash
ping -c 2 10.0.2.2
```

**Results:**

| Measurement | Result |
|---|---:|
| Packets transmitted | 2 |
| Packets received | 2 |
| Packet loss | 0% |
| Minimum response time | 0.370 ms |
| Average response time | 0.744 ms |
| Maximum response time | 1.118 ms |

**Conclusion:** Successfully established connectivity between Kali Linux and the VirtualBox NAT gateway.

### Neighbour Table Verification

Command:

```bash
ip neigh
```

**Observations:**
- Gateway IPv4 address: `10.0.2.2`
- Gateway IPv6 address: `fe80::2`
- Gateway MAC address: `52:54:00:12:35:00`
- IPv4 neighbour state: REACHABLE
- IPv6 neighbour state: STALE

**Learning:**
- IP addresses identify network-layer endpoints.
- MAC addresses are used for communication over the local network link.
- The IPv4 neighbour entry became REACHABLE after gateway communication.
- STALE indicates that a neighbour entry has not recently been confirmed.

## 10. Security and Configuration Notes

- Changed the default Kali Linux password.
- Kept the VM network adapter in NAT mode for internet access.
- Created a separate workspace for cybersecurity lab files.
- Virtual machine files are stored locally and are not included in this GitHub repository.

## 11. Challenges and Learning

- Learned how to import a prebuilt Kali Linux virtual machine.
- Understood basic VirtualBox resource allocation.
- Practiced checking Linux system information.
- Identified network interfaces, IPv4 addresses, and default gateways.
- Verified internet connectivity and DNS resolution.
- Inspected the neighbour table and gateway MAC address.
- Checked listening TCP and UDP ports.
- Understood basic gateway communication.

## 12. Day 1 Progress

- [x] Installed VirtualBox.
- [x] Created cybersecurity workspace.
- [x] Imported Kali Linux.
- [x] Configured VM resources.
- [x] Booted Kali Linux successfully.
- [x] Changed default password.
- [x] Checked network interface and routing.
- [x] Tested IP connectivity.
- [x] Tested DNS resolution.
- [x] Inspected network interfaces.
- [x] Examined the neighbour table.
- [x] Inspected listening ports.
- [x] Tested default gateway connectivity.
- [x] Verified gateway MAC address.

## 13. Next Practical Tasks

- Understand TCP and UDP communication.
- Learn common network ports and their services.
- Explore packet analysis using Wireshark.
- Prepare an isolated virtual network for future security experiments.

---

**Project:** Personal Network & Cybersecurity Home Lab  
**Day:** 01  
**Status:** Initial lab setup and basic network inspection completed.