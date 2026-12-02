# Network Discovery and Port Scanning Report

## 1. Introduction

This report documents a network discovery and port scanning exercise performed using Nmap on Ubuntu Linux.

Nmap is an open-source network scanning tool used to discover hosts, identify open ports, and detect services running on network devices.

## 2. Project Objectives

1. Identify active devices.
2. Discover open network ports.
3. Identify running services.
4. Understand TCP port states.
5. Document scanning results.

## 3. Environment

| Component 	   | Details  	      |
|------------------|------------------|
| Operating System | Ubuntu Linux     |
| Tool 		   | Nmap 	      |
| Scanner 	   | Nmap 	      |
| Target 	   | Localhost / authorised lab |
| IP Address 	   | Add actual IP |

## 4. Methodology

### Step 1: Installation

Installed Nmap using the Ubuntu package manager.

Command:

```bash
sudo apt install nmap -y
```

### Step 2: Host Discovery

Command:

```bash
nmap -sn TARGET_SUBNET
```

Purpose: Discover responsive hosts without performing a port scan.

### Step 3: Port Scanning

Command:

```bash
nmap 127.0.0.1
```

Purpose: Identify common TCP ports on the local machine.

### Step 4: Service Detection

Command:

```bash
nmap -sV 127.0.0.1
```

Purpose: Identify services and their versions where possible.

## 5. Results

Record your actual results below.

| Port 		    | State 	       | Service     | Version     |
|-------------------|------------------|-------------|-------------|
| Add actual result | Add actual state | Add service | Add version |

## 6. Port State Explanation

- Open: A service is listening on the port.
- Closed: The port is reachable but no application is listening.
- Filtered: Filtering prevents Nmap from determining the port state.

## 7. Security Observations

- Identify unnecessary exposed services.
- Check whether remote access services are required.
- Review firewall configurations.
- Keep running services updated.
- Restrict access to sensitive services.

## 8. Conclusion

This practical exercise provided experience with Nmap, network discovery, TCP port scanning, and service identification.

It improved understanding of network visibility and basic network security assessment.

## 9. Author

Name: Yerramsetty Purandeshwar

Project: Nmap Network Discovery and Port Scanning

Technology: Ubuntu Linux and Nmap
