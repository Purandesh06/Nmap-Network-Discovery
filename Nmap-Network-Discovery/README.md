# Nmap Network Discovery and Port Scanning

## Project Overview

This project demonstrates network discovery and port scanning using Nmap (Network Mapper).

The objective is to identify active devices, discover open ports, detect running services, and understand network exposure in an authorised lab environment.

## Objectives

- Discover active hosts on a local network.
- Identify open and closed ports.
- Detect running network services.
- Perform service version detection.
- Understand TCP port states.
- Generate and document scan results.

## Tools and Technologies

- Operating System: Ubuntu Linux
- Network Scanner: Nmap
- Terminal: Linux Terminal
- Documentation: Markdown
- Version Control: Git and GitHub

## Practical Implementation

### 1. Nmap Installation

```bash
sudo apt update
sudo apt install nmap -y
```

### 2. Check Nmap Version

```bash
nmap --version
```

### 3. Host Discovery

```bash
nmap -sn 192.168.1.0/24
```

Replace the example subnet with your authorised local network.

### 4. Localhost Port Scanning

```bash
nmap 127.0.0.1
```

### 5. Service Version Detection

```bash
nmap -sV 127.0.0.1
```

### 6. Specific Port Scanning

```bash
nmap -p 22,80,443 127.0.0.1
```

### 7. Save Scan Results

```bash
nmap -sV 127.0.0.1 -oN scan_results.txt
```

## Project Structure

```text
Nmap-Network-Discovery/
├── README.md
├── scan_results.txt
├── screenshots/
│   ├── installation.png
│   ├── host_discovery.png
│   └── port_scan.png
└── report/
    └── network_scan_report.md
```

## Learning Outcomes

- Understanding network discovery.
- Understanding TCP ports and services.
- Learning Nmap scanning techniques.
- Understanding network exposure.
- Practising Linux networking commands.

## Conclusion

This project provides practical experience in network discovery, port scanning, and service identification using Nmap.

## Disclaimer

All scans are performed only against systems and networks owned by me or where explicit permission has been granted.
