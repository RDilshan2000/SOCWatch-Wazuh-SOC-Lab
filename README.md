# SOCWatch – Wazuh SOC Monitoring Lab

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-purple)
![Platform](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Cloud](https://img.shields.io/badge/Cloud-AWS-orange)
![Status](https://img.shields.io/badge/Status-Implemented-success)

## Project Overview

SOCWatch is an eight-week practical cybersecurity project focused on building a Security Operations Center (SOC) monitoring environment using Wazuh SIEM on AWS.

The lab provides centralized security monitoring across Linux and Windows endpoints, allowing security events, file modifications, vulnerabilities, and authentication failures to be monitored and analysed through a central dashboard.

## Lab Architecture

The environment consists of one central Wazuh server and three endpoint agents.

| Component | Operating System |
|---|---|
| Wazuh Manager | Ubuntu |
| Agent 001 | Ubuntu 22.04 |
| Agent 002 | Rocky Linux 9.8 |
| Agent 003 | Windows Server 2022 |

## Technologies & Tools

- AWS EC2
- Wazuh SIEM
- Ubuntu Linux
- Rocky Linux
- Windows Server
- File Integrity Monitoring (FIM)
- Vulnerability Detection
- SSH Authentication Monitoring
- Git & GitHub

## Implemented Security Use Cases

### 1. Linux Log Monitoring
Collected and monitored Linux system events through the Wazuh dashboard.

### 2. Windows Event Monitoring
Monitored Windows Event Channel logs and system events.

### 3. File Integrity Monitoring
Configured real-time file monitoring to detect file modifications and integrity changes.

### 4. Vulnerability Detection
Reviewed detected software vulnerabilities and CVE findings through Wazuh.

### 5. SSH Authentication Monitoring
Generated failed SSH authentication attempts and examined the resulting security events.

### 6. Multi-Agent Monitoring
Successfully enrolled and monitored three endpoint agents across different operating systems.

## Project Evidence

Screenshots demonstrating the implementation are available in the `evidence/` directory.

## Learning Outcomes

- Practical experience with SIEM implementation.
- Linux and Windows endpoint monitoring.
- Security event analysis.
- File integrity monitoring.
- Vulnerability assessment.
- Authentication monitoring.
- Cloud-based security infrastructure.

## Project Information

**Project:** SOCWatch – Wazuh SOC Monitoring Lab

**Domain:** Cybersecurity / Security Operations Centre

**Platform:** AWS and Wazuh

**Project Type:** Practical Internship Project

## Disclaimer

This project was developed for educational and cybersecurity learning purposes in a controlled lab environment. Sensitive credentials and private keys must not be included in this repository.