# Network-Port-Scanning
TASK 1

# Task 1: Scan Your Local Network for Open Ports

## Overview
This project demonstrates basic network reconnaissance and security assessment using **Nmap**. The objective was to discover active devices on a local network, identify open ports, understand the services running on those ports, and evaluate potential security risks.

The practical was performed in an authorized local network environment for educational purposes.

## Objective
- Discover active devices on a local network.
- Identify open TCP ports using Nmap.
- Understand services associated with discovered ports.
- Analyze potential security risks.
- Save scan results and document the findings.

## Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Nmap | Network discovery and port scanning |
| Windows CMD | Executing network commands |
| Wireshark (Optional) | Network packet analysis |
| GitHub | Documentation and submission |

## Practical Implementation

### 1. Nmap Installation
Nmap was downloaded and installed from its official website.

Official Website: https://nmap.org/

The installation was verified using:

```bash
nmap --version
```

### 2. Identifying the Local Network
The `ipconfig` command was used to identify the local network configuration, including the IPv4 address and subnet mask.

```cmd
ipconfig
```

Sensitive network information has been masked in the screenshots uploaded to this repository to maintain privacy.

### 3. Discovering Active Devices
Nmap host discovery was performed to identify active devices on the local network.

```bash
nmap -sn [NETWORK_RANGE]
```

### 4. TCP SYN Port Scanning
A TCP SYN scan was performed to identify open ports and associated services on the authorized local network.

```bash
nmap -sS [NETWORK_RANGE]
```

### 5. Saving Scan Results
The scan results were exported into a text file for documentation and further analysis.

```bash
nmap -sS -oN scan_results.txt [NETWORK_RANGE]
```

## Understanding Common Ports and Services

| Port | Service | Description |
|---|---|---|
| 21 | FTP | File Transfer Protocol |
| 22 | SSH | Secure Shell |
| 23 | Telnet | Remote access protocol |
| 53 | DNS | Domain Name System |
| 80 | HTTP | Hypertext Transfer Protocol |
| 443 | HTTPS | Secure web communication |
| 445 | SMB | Server Message Block |
| 3389 | RDP | Remote Desktop Protocol |

These are common examples for reference. Their presence does not imply that all these ports were found during the practical.

## Security Analysis

Open ports may introduce security risks depending on the services running and their configurations.

Some potential risks include:

- Unencrypted communication through insecure protocols.
- Unauthorized remote access.
- Weak authentication mechanisms.
- Misconfigured file-sharing services.
- Exposure of unnecessary network services.

**Note:** An open port does not necessarily indicate a security vulnerability. Proper configuration, authentication, and security updates are important for protecting network services.

## Screenshots & Evidence

Screenshots demonstrating the practical implementation are available in the `Screenshots` directory.

The evidence includes:

1. Nmap installation and version verification.
2. Local network configuration.
3. Active device discovery.
4. TCP SYN port scanning.
5. Scan result generation.

Sensitive network identifiers and personal information have been redacted from publicly shared screenshots.

## Learning Outcomes

Through this practical, I learned:

- Basics of network reconnaissance.
- How to identify local IP addresses and network ranges.
- How to use Nmap for network discovery.
- How TCP SYN port scanning works.
- How to identify common ports and services.
- How to recognize potential network security risks.
- How to document and preserve cybersecurity assessment evidence.

## Conclusion

This practical provided hands-on experience with Nmap and basic network security assessment. I learned how to discover active devices, identify open ports, understand network services, and evaluate potential security exposures.

It also improved my understanding of network reconnaissance and the importance of securing unnecessary or improperly configured services.

## Privacy & Disclaimer

- All scanning activities were performed on an authorized local network.
- Sensitive IP addresses, MAC addresses, and personal network information have been removed from public screenshots.
- This project is intended strictly for educational and cybersecurity learning purposes.
