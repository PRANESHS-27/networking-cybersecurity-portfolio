# Day 03 – DNS and Network Troubleshooting Lab

## 1. Objective
To understand DNS resolution and perform basic network troubleshooting using Kali Linux.

## 2. Topics Learned
- Domain Name System (DNS)
- DNS resolution process
- DNS resolver
- A and AAAA records
- CNAME and MX records
- DNS port 53
- Network route tracing
- Network connectivity troubleshooting

## 3. Tools Used
- Kali Linux
- Terminal
- nslookup
- dig
- ping
- traceroute
- ip command

## 4. Practical Exercises

### Exercise 1 – Network Configuration
Command:
`ip -br addr`

Purpose: Identify network interfaces and IP addresses.

Observation:
[Write your actual IP address and interface.]

### Exercise 2 – DNS Configuration
Command:
`cat /etc/resolv.conf`

Purpose: Inspect DNS resolver configuration.

Observation:
[Write the DNS configuration you found.]

### Exercise 3 – DNS Lookup
Command:
`nslookup google.com`

Purpose: Resolve a domain name into an IP address.

Observation:
[Record DNS server and returned IP address.]

### Exercise 4 – DNS Investigation
Command:
`dig google.com`

Purpose: Investigate DNS response details.

Observation:
[Record query status, answer section and query time.]

### Exercise 5 – Network Connectivity
Command:
`ping -c 4 google.com`

Purpose: Test connectivity to a domain.

Observation:
[Record packets transmitted, received and packet loss.]

### Exercise 6 – Route Tracing
Command:
`traceroute -m 12 google.com`

Purpose: Identify network hops between the local machine and destination.

Observation:
[Record the number of hops and any timeouts.]

## 5. Troubleshooting Experiment

Commands:
- `ping -c 4 1.1.1.1`
- `ping -c 4 google.com`

Comparison:
[Explain whether both commands succeeded and what the results indicate.]

## 6. Key Learnings
1. DNS translates domain names into IP addresses.
2. DNS normally uses port 53.
3. nslookup and dig help investigate DNS.
4. Ping tests network reachability.
5. Traceroute helps identify network paths.

## 7. Conclusion
Successfully practised DNS investigation and basic network troubleshooting using Kali Linux.

## 8. Evidence
See the screenshots folder for practical terminal outputs.