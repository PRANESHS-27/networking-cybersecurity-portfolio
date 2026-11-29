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

Executed the following commands in the Kali terminal.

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

Executed:

```bash
ip addr
```

**Observation:**
- Network interface: `eth0`
- IPv4 address: `10.0.2.15/24`
- Loopback interface: `lo`

Checked routing:

```bash
ip route
```

**Observation:**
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

## 8. Security and Configuration Notes

- Changed the default Kali Linux password.
- Kept the VM network adapter in NAT mode for internet access.
- Created a separate workspace for cybersecurity lab files.
- Virtual machine files are stored locally and are not included in this GitHub repository.

## 9. Challenges and Learning

- Learned how to import a prebuilt Kali Linux virtual machine.
- Understood basic VirtualBox resource allocation.
- Practiced checking Linux system information.
- Identified the network interface, IPv4 address, and default gateway.
- Verified internet connectivity and DNS resolution.

## 10. Day 1 Progress

- [x] Installed VirtualBox.
- [x] Created cybersecurity workspace.
- [x] Imported Kali Linux.
- [x] Configured VM resources.
- [x] Booted Kali Linux successfully.
- [x] Changed default password.
- [x] Checked network interface and routing.
- [x] Tested IP connectivity.
- [x] Tested DNS resolution.

## 11. Next Practical Tasks

- Inspect the local network gateway.
- Examine the ARP/neighbour table.
- Identify listening network ports.
- Understand the difference between network interfaces, ports, and services.

---

**Project:** Personal Network & Cybersecurity Home Lab  
**Day:** 01  
**Status:** Initial environment setup completed; practical network inspection is pending.s