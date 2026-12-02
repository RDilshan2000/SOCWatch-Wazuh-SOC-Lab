# SOCWatch – Lab Architecture

## Overview

SOCWatch uses a central Wazuh server to collect and review security telemetry from three endpoint agents. The lab design in the internship brief places the manager and the three endpoints in one AWS VPC and subnet.

## Architecture diagram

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

## Components

| Component | Responsibility |
|---|---|
| Wazuh Manager | Receives agent data, processes events and generates alerts |
| Wazuh Indexer | Stores and indexes security data for searching |
| Wazuh Dashboard | Displays monitoring data and alerts to the analyst |
| Ubuntu Agent | Sends Ubuntu endpoint telemetry |
| Rocky Linux Agent | Sends Rocky Linux endpoint telemetry |
| Windows Agent | Sends Windows endpoint telemetry |
| SOC Analyst | Reviews dashboard information and investigates events |

The manager, indexer and dashboard are shown together because the project brief specifies an all-in-one Wazuh deployment on the central server.

## Network-port summary

The following access model is specified by the internship brief. Check the live AWS Security Group before claiming that each rule was applied exactly as shown.

| Port | Protocol | Purpose | Intended source restriction |
|---|---|---|---|
| 22 | TCP / SSH | Linux administration | Administrator public IP `/32` |
| 443 | TCP / HTTPS | Wazuh Dashboard access | Administrator public IP `/32` |
| 3389 | TCP / RDP | Windows administration | Administrator public IP `/32` |
| 1514 | TCP | Wazuh agent security-event communication | VPC CIDR only |
| 1515 | TCP | Wazuh agent enrolment | VPC CIDR only |

## Event flow

1. Wazuh agents run on the Ubuntu, Rocky Linux and Windows endpoints.
2. Agents send security-event data to the Wazuh Manager over TCP 1514.
3. Agent enrolment uses TCP 1515.
4. The Wazuh Manager processes the incoming data and sends relevant information to the Indexer.
5. The Wazuh Dashboard queries the indexed data and presents it for analyst review over HTTPS.
6. The SOC Analyst reviews events and investigates findings.

## Security notes

- Use the manager's private IP for agent communication within the VPC.
- Do not expose SSH, HTTPS administration or RDP to `0.0.0.0/0`.
- Restrict agent communication ports to the lab VPC CIDR.
- Never store passwords, access keys, tokens or private SSH keys in this repository.
- Replace or redact live public IP addresses and sensitive infrastructure details before publishing evidence.
