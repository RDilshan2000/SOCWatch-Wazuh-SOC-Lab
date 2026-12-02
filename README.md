# SOCWatch – Wazuh SOC Monitoring Lab

![Cybersecurity](https://img.shields.io/badge/Focus-Cybersecurity-6A5ACD)
![SIEM](https://img.shields.io/badge/Platform-Wazuh-2563EB)
![Cloud](https://img.shields.io/badge/Cloud-AWS%20EC2-FF9900)
![Project](https://img.shields.io/badge/Type-Hands--on%20Lab-16A34A)

A hands-on Security Operations Centre (SOC) monitoring lab built with **Wazuh on AWS EC2**. The lab brings security telemetry from Linux and Windows endpoints into a central monitoring platform for event review and investigation.

> **Project scope:** This repository documents the lab configuration and the evidence captured for the monitoring use cases listed below. It is an educational lab, not a production SOC deployment.

## Project at a glance

- **Central platform:** Wazuh Manager, Wazuh Indexer and Wazuh Dashboard
- **Cloud environment:** AWS EC2
- **Endpoints:** Ubuntu Linux, Rocky Linux and Windows Server
- **Monitoring focus:** log ingestion, file integrity monitoring, vulnerability findings and authentication failures
- **Evidence:** nine labelled screenshots in [`evidence/`](evidence/)

## Architecture

The lab follows a central-manager design: three endpoint agents send telemetry to one Wazuh server. The Wazuh Manager processes events, the Indexer stores searchable security data, and the Dashboard provides the analyst interface.

```mermaid
flowchart TB
    subgraph AWS["AWS Cloud"]
        subgraph VPC["One VPC / one subnet"]
            subgraph MANAGER["Wazuh Manager EC2 – Ubuntu"]
                WM["Wazuh Manager<br/>Agent enrolment and event analysis"]
                WI["Wazuh Indexer<br/>Security data storage and search"]
                WD["Wazuh Dashboard<br/>Analyst web interface"]
                WM -->|"Processed alerts / events"| WI
                WI -->|"Search and visualisation"| WD
            end

            subgraph ENDPOINTS["Monitored endpoint EC2 instances"]
                UB["Ubuntu Linux<br/>Wazuh Agent"]
                RK["Rocky Linux 9<br/>Wazuh Agent"]
                WS["Windows Server 2022<br/>Wazuh Agent"]
            end

            UB -->|"TCP 1514 – security events<br/>TCP 1515 – enrolment"| WM
            RK -->|"TCP 1514 – security events<br/>TCP 1515 – enrolment"| WM
            WS -->|"TCP 1514 – security events<br/>TCP 1515 – enrolment"| WM
        end
    end

    ANALYST["SOC Analyst / Web Browser"] -->|"HTTPS 443"| WD
```

See [`docs/architecture.md`](docs/architecture.md) for the architecture notes and network-port summary.

## Lab components

| Component | Role | Operating system |
|---|---|---|
| Wazuh Manager | Central manager, indexer and dashboard host | Ubuntu Linux |
| Agent 001 | Endpoint monitoring | Ubuntu Linux |
| Agent 002 | Endpoint monitoring | Rocky Linux 9 |
| Agent 003 | Endpoint monitoring | Windows Server 2022 |

The project brief specifies one manager and three endpoint instances in the same VPC and subnet. The manager is deployed as an all-in-one Wazuh node. Confirm the actual AWS instance and security-group settings in the AWS console before using them as configuration evidence.

## Implemented monitoring use cases

| Use case | What was checked | Evidence |
|---|---|---|
| Agent enrolment and health | Three endpoint agents shown as active in Wazuh | [03 – Three active agents](evidence/03-three-agents-active.png) |
| Ubuntu log ingestion | Linux events arriving from the Ubuntu endpoint | [04 – Ubuntu log ingestion](evidence/04-ubuntu-log-ingestion.png) |
| Rocky Linux log ingestion | Linux events arriving from the Rocky endpoint | [09 – Rocky log ingestion](evidence/09-rocky-log-ingestion.png) |
| Windows event monitoring | Windows Event Channel data visible in Wazuh | [08 – Windows event log](evidence/08-windows-event-log.png) |
| File Integrity Monitoring | A monitored file change detected by Wazuh FIM | [05 – Real-time FIM](evidence/05-fim-realtime.png) |
| Vulnerability detection | Vulnerability findings displayed by the Wazuh vulnerability view | [06 – Vulnerability detection](evidence/06-vulnerability-detection.png) |
| SSH authentication monitoring | Failed SSH login activity captured for investigation | [07 – Failed SSH login](evidence/07-failed-ssh-login.png) |
| Dashboard overview | Wazuh dashboard interface | [01 – AWS Wazuh dashboard](evidence/01-aws-wazuh-dashboard.png) |
| Ubuntu agent status | Ubuntu endpoint agent status | [02 – Ubuntu agent active](evidence/02-ubuntu-agent-active.png) |

**Evidence note:** The Windows screenshot is presented as Windows event-log ingestion evidence. It should not be described as proof of a malicious Windows attack unless a separate detection event supports that claim.

## Technologies and tools

- **Cloud:** AWS EC2
- **Security monitoring:** Wazuh
- **Operating systems:** Ubuntu Linux, Rocky Linux 9, Windows Server 2022
- **Protocols and access:** HTTPS, SSH, RDP, Wazuh agent communication
- **Version control:** Git and GitHub

## Key learning outcomes

- Deploying and understanding a centralised Wazuh monitoring environment
- Enrolling and checking the health of Linux and Windows agents
- Reviewing endpoint logs through a central dashboard
- Testing File Integrity Monitoring
- Reviewing vulnerability findings and CVE information
- Investigating failed SSH authentication activity
- Organising technical evidence for a security project

## Repository structure

```text
SOCWatch-Wazuh-SOC-Lab/
├── README.md
├── .gitignore
├── docs/
│   └── architecture.md
└── evidence/
    ├── 01-aws-wazuh-dashboard.png
    ├── 02-ubuntu-agent-active.png
    ├── 03-three-agents-active.png
    ├── 04-ubuntu-log-ingestion.png
    ├── 05-fim-realtime.png
    ├── 06-vulnerability-detection.png
    ├── 07-failed-ssh-login.png
    ├── 08-windows-event-log.png
    └── 09-rocky-log-ingestion.png
```

## Security considerations

- Do not commit AWS access keys, passwords, private SSH keys, tokens or other secrets.
- Keep administrative access (SSH, HTTPS dashboard and RDP) restricted to the administrator's trusted public IP.
- Keep Wazuh agent communication ports accessible only within the lab network, according to the project brief.
- Do not publish live credentials, sensitive instance details or unrestricted management endpoints.

## Project limitations

- This repository presents an educational monitoring lab and its captured evidence.
- The evidence demonstrates monitoring and alert review; it does not claim that every attack is automatically blocked.
- Active Response was treated as an optional extension in the project brief and is not listed here as an implemented feature.
- AWS network rules and instance details should be verified against the live environment before presenting them as completed configuration.

## Acknowledgement

Prepared as a practical cybersecurity / SOC monitoring project using the supplied internship project brief as the scope reference.

---

**Author:** Ramesh Dilshan  
**Repository:** [SOCWatch-Wazuh-SOC-Lab](https://github.com/RDilshan2000/SOCWatch-Wazuh-SOC-Lab)
