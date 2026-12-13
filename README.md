
<p align="center">
  <img src="./images/logos/servicenow.png" width="230" alt="ServiceNow"/>
  &nbsp;&nbsp;&nbsp;
  <img src="./images/logos/azure.png" width="115" alt="Microsoft Azure"/>
  &nbsp;&nbsp;&nbsp;
  <img src="./images/logos/wireshark.png" width="115" alt="Wireshark"/>
</p>

<h1 align="center">
Network Connectivity Troubleshooting & ServiceNow Incident Management
</h1>

<h3 align="center">
IT Support | Enterprise Networking | Incident Management | Technical Troubleshooting
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/ServiceNow-ITSM-003366?style=for-the-badge" alt="ServiceNow"/>
  <img src="https://img.shields.io/badge/Microsoft-Azure-0078D4?style=for-the-badge" alt="Azure"/>
  <img src="https://img.shields.io/badge/Wireshark-Packet_Analysis-003366?style=for-the-badge" alt="Wireshark"/>
  <img src="https://img.shields.io/badge/Windows-11-0078D4?style=for-the-badge" alt="Windows 11"/>
  <img src="https://img.shields.io/badge/Active-Directory-003366?style=for-the-badge" alt="Active Directory"/>
  <img src="https://img.shields.io/badge/PowerShell-Automation-0078D4?style=for-the-badge" alt="PowerShell"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project_Status-In_Progress-E67E22?style=for-the-badge" alt="Project Status"/>
  <img src="https://img.shields.io/badge/Environment-Enterprise_Simulation-003366?style=for-the-badge" alt="Environment"/>
  <img src="https://img.shields.io/badge/Support_Level-Tier_1-0078D4?style=for-the-badge" alt="Support Level"/>
</p>

---

## Project Overview

This hands-on project simulates an enterprise IT support environment where employees experience common network connectivity problems. Using ServiceNow, Microsoft Azure, Windows networking tools, Wireshark, and PowerShell, I will investigate, troubleshoot, resolve, and document eight realistic support incidents.

The project builds upon my previous experience with Active Directory, Microsoft Entra ID, Azure, and osTicket while introducing enterprise IT service management, packet analysis, and automated network diagnostics.

To maintain continuity with my previous projects, I will continue using my fictional organization, **Westeros Enterprises**, with employees inspired by Game of Thrones.

Even the Night's Watch needs a reliable internet connection.

The goal is to understand not only how to resolve technical problems, but also how to identify their root causes, communicate with employees, document findings, and recognize when an issue requires escalation.

> **Project Status:** This project is currently in progress. Planned exercises, expected outcomes, and AI-assisted documentation will be updated with actual hands-on results and verified screenshot evidence as the lab progresses.

---

## Project Objectives

- Configure an enterprise support environment in ServiceNow.
- Demonstrate the complete incident management lifecycle.
- Establish a healthy network configuration baseline.
- Diagnose and resolve common network connectivity problems.
- Troubleshoot DNS, DHCP, IP addressing, and routing.
- Investigate Active Directory connectivity and access permissions.
- Differentiate network failures from authentication and authorization issues.
- Investigate Windows Firewall and Azure Network Security Groups.
- Analyze network traffic using Wireshark.
- Automate network diagnostics using PowerShell.
- Create reusable technical knowledge documentation.
- Demonstrate professional communication and incident escalation.

---

## At a Glance

| Scenario | Reported Problem | Technical Focus | Status |
|---|---|---|---|
| NET-001 | No internet connection | Network adapters and Wi-Fi | Planned |
| NET-002 | Websites will not load | DNS resolution | Planned |
| NET-003 | Limited network connectivity | DHCP and APIPA | Planned |
| NET-004 | Cannot reach external networks | Default gateway and routing | Planned |
| NET-005 | Cannot locate company domain | Active Directory and DNS | Planned |
| NET-006 | Access denied to shared folder | SMB, NTFS and security groups | Planned |
| NET-007 | Internal application unavailable | Firewall, NSG and TCP ports | Planned |
| NET-008 | Department-wide network outage | Incident prioritization and escalation | Planned |

NET-001 through NET-008 are project scenario identifiers. Actual ServiceNow incident numbers will be recorded during implementation.

---

## Technologies and Tools

| Technology | Purpose |
|---|---|
| ServiceNow | Incident management, escalation and knowledge management |
| Microsoft Azure | Cloud-based enterprise infrastructure |
| Windows Server 2022 | Active Directory, DNS and file services |
| Windows 11 | Employee workstation environment |
| Hyper-V or VirtualBox | Isolated network troubleshooting |
| Active Directory | Domain authentication and security groups |
| Wireshark | Network packet capture and analysis |
| PowerShell | Network diagnostics and automation |
| Command Prompt | Windows networking commands |
| Windows Defender Firewall | Host-based traffic filtering |
| Azure Network Security Groups | Cloud network traffic filtering |
| Remote Desktop | Remote system administration |
| GitHub | Technical documentation and portfolio presentation |

---

## Table of Contents

- [Lab Environment](#lab-environment)
- [Network Architecture](#network-architecture)
- [Troubleshooting Methodology](#troubleshooting-methodology)
- [Part 1 - ServiceNow Configuration](#part-1---servicenow-configuration)
- [Part 2 - Network Infrastructure](#part-2---network-infrastructure)
- [Part 3 - Healthy Network Baseline](#part-3---healthy-network-baseline)
- [Part 4 - Network Troubleshooting Incidents](#part-4---network-troubleshooting-incidents)
- [Part 5 - Wireshark Packet Analysis](#part-5---wireshark-packet-analysis)
- [Part 6 - PowerShell Automation](#part-6---powershell-automation)
- [Part 7 - Knowledge Management and SLA Awareness](#part-7---knowledge-management-and-sla-awareness)
- [Part 8 - Incident Review and Cleanup](#part-8---incident-review-and-cleanup)
- [Networking Reference](#networking-reference)
- [Skills Demonstrated](#skills-demonstrated)
- [Project Completion Checklist](#project-completion-checklist)
- [What I Learned](#what-i-learned)
- [Personal Reflection](#personal-reflection)
- [Related Projects](#related-projects)
- [Additional Resources](#additional-resources)
- [Author](#author)

---

## Lab Environment

### Westeros Enterprises

| Property | Configuration |
|---|---|
| Organization | Westeros Enterprises |
| IT Department | Information Technology |
| Tier 1 Support | Westeros IT Service Desk |
| Tier 2 Support | Westeros Network Operations |
| Ticketing Platform | ServiceNow |
| Environment | Authorized personal development lab |

### Employee Accounts

| Employee | Department | Job Title |
|---|---|---|
| Jon Snow | Security | Security Analyst |
| Arya Stark | Operations | Operations Specialist |
| Tyrion Lannister | Finance | Financial Analyst |
| Sansa Stark | Human Resources | HR Manager |
| Samwell Tarly | Administration | Administrative Assistant |
| Davos Seaworth | Information Technology | Network Administrator |
| David Peralta | Information Technology | IT Support Technician |

### Proposed Infrastructure

| System | Operating System | Purpose |
|---|---|---|
| DC-01 | Windows Server 2022 | Active Directory, DNS and file services |
| CLIENT-01 | Windows 11 | Domain-joined employee workstation |
| LOCAL-CLIENT-01 | Windows 11 | Isolated network troubleshooting |
| APP-01 | Optional lab member server | Internal application testing |
| ServiceNow PDI | Brazil release | Incident and knowledge management |

The final infrastructure configuration will be recorded after deployment.

A local virtual machine will be used for disruptive network tests to avoid accidentally losing Remote Desktop access to Azure virtual machines.

---

## Network Architecture

The following diagram represents the proposed enterprise lab environment.

```mermaid
flowchart TB
    USER["Westeros Enterprises Employees"]
    SN["ServiceNow ITSM"]
    TECH["Tier 1 IT Service Desk"]
    ESC["Tier 2 Network Operations"]

    USER --> SN
    SN --> TECH
    TECH --> ESC

    subgraph AZURE["Microsoft Azure Virtual Network"]
        NSG["Network Security Group"]
        DC["DC-01<br/>Active Directory / DNS"]
        CLIENT["CLIENT-01<br/>Windows 11"]
        SHARE["Department File Shares"]
        APP["Internal Test Application"]

        NSG --- CLIENT
        CLIENT --> DC
        CLIENT --> APP
        DC --> SHARE
    end

    subgraph LOCAL["Isolated Local Network"]
        VM["LOCAL-CLIENT-01"]
        DHCP["Virtual Network / DHCP"]
        VM --> DHCP
    end

    TECH --> CLIENT
    TECH --> VM

    WS["Wireshark"]
    PS["PowerShell Diagnostics"]

    VM -. Packet Analysis .-> WS
    VM -. Diagnostics .-> PS
    CLIENT -. Diagnostics .-> PS

    classDef navy fill:#003366,color:#FFFFFF,stroke:#0078D4
    classDef blue fill:#0078D4,color:#FFFFFF,stroke:#003366
    classDef green fill:#228B22,color:#FFFFFF

    class SN,TECH,ESC navy
    class DC,CLIENT,SHARE,APP,VM,DHCP,NSG blue
    class WS,PS green
```

---

## Troubleshooting Methodology

Every incident will follow a structured troubleshooting process.

```mermaid
flowchart TD
    A["Identify the Problem"]
    B["Determine Scope and Business Impact"]
    C["Establish a Possible Cause"]
    D["Test the Possible Cause"]
    E{"Root Cause Identified?"}
    F["Implement an Authorized Solution"]
    G["Verify Full Functionality"]
    H{"Problem Resolved?"}
    I["Document and Resolve Incident"]
    J["Escalate with Technical Findings"]

    A --> B --> C --> D --> E
    E -->|Yes| F --> G --> H
    E -->|Continue Investigation| C
    E -->|Beyond Support Scope| J
    H -->|Yes| I
    H -->|No| C

    classDef red fill:#D32F2F,color:#FFFFFF
    classDef blue fill:#0078D4,color:#FFFFFF
    classDef green fill:#228B22,color:#FFFFFF
    classDef purple fill:#7952B3,color:#FFFFFF

    class A red
    class B,C,D,F,G blue
    class I green
    class J purple
```

### Network Troubleshooting Ladder

| Step | Diagnostic Test | Purpose |
|---|---|---|
| 1 | `Get-NetAdapter` | Check network adapter status |
| 2 | `ipconfig /all` | Inspect IP configuration |
| 3 | `ping 127.0.0.1` | Test the local TCP/IP stack |
| 4 | Ping the default gateway | Test local gateway reachability |
| 5 | `ping 8.8.8.8` | Test external ICMP reachability |
| 6 | `nslookup microsoft.com` | Test DNS resolution |
| 7 | `tracert -d 8.8.8.8` | Examine available routing hops |
| 8 | `Test-NetConnection` | Test specific TCP service connectivity |

A failed ping does not automatically indicate a network failure. Some systems block ICMP traffic, so additional diagnostic tests are necessary.

---

## Part 1 - ServiceNow Configuration

<h3>
  <img src="https://img.shields.io/badge/STEP_01-PROVISION_SERVICENOW_INSTANCE-0078D4?style=for-the-badge&labelColor=003366" alt="Step 1"/>
</h3>

### Objective

Provision a ServiceNow Personal Developer Instance for enterprise incident management.

### Implementation

- Register for the ServiceNow Developer Program.
- Request a Personal Developer Instance.
- Verify that the instance is online.
- Identify the installed ServiceNow release.

**Current Status:** Personal Developer Instance provisioned successfully.

<!--
![ServiceNow Personal Developer Instance](images/servicenow/01-servicenow-instance.png)
-->

**Screenshot:** `01-servicenow-instance.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_02-NAVIGATE_SERVICENOW-0078D4?style=for-the-badge&labelColor=003366" alt="Step 2"/>
</h3>

### Objective

Become familiar with the ServiceNow interface and locate the modules required for IT support.

### Planned Activities

- Explore the main interface.
- Locate the application navigation menu.
- Locate Incident Management.
- Locate Users, Groups, and Companies.
- Understand lists, records, and forms.

<!--
![ServiceNow interface and navigation](images/servicenow/02-servicenow-navigation.png)
-->

**Screenshot:** `02-servicenow-navigation.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_03-CONFIGURE_WESTEROS_ENTERPRISES-0078D4?style=for-the-badge&labelColor=003366" alt="Step 3"/>
</h3>

### Objective

Create a fictional organization and employee accounts for realistic support scenarios.

### Planned Activities

- Create Westeros Enterprises.
- Configure departments where supported.
- Create employee user records.
- Associate employees with the organization.
- Create Tier 1 and Tier 2 technician accounts.

<!--
![Westeros Enterprises company record](images/servicenow/03-westeros-enterprises.png)

![Westeros Enterprises employee accounts](images/servicenow/04-employee-accounts.png)
-->

**Screenshots:**

- `03-westeros-enterprises.png`
- `04-employee-accounts.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_04-CONFIGURE_ASSIGNMENT_GROUPS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 4"/>
</h3>

### Objective

Establish incident ownership and escalation responsibilities.

| Assignment Group | Responsibility |
|---|---|
| Westeros IT Service Desk | Tier 1 troubleshooting and incident intake |
| Westeros Network Operations | Advanced network troubleshooting |

### Planned Activities

- Create both assignment groups.
- Assign the appropriate technicians.
- Configure required incident management roles.
- Verify group membership and permissions.
- Use the `itil` role where appropriate.

<!--
![ServiceNow assignment groups](images/servicenow/05-assignment-groups.png)

![Technician group membership and roles](images/servicenow/06-group-members-and-roles.png)
-->

**Screenshots:**

- `05-assignment-groups.png`
- `06-group-members-and-roles.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_05-UNDERSTAND_INCIDENT_MANAGEMENT-0078D4?style=for-the-badge&labelColor=003366" alt="Step 5"/>
</h3>

### Objective

Understand how ServiceNow manages incidents from initial reporting through resolution.

### Incident Lifecycle

```mermaid
flowchart LR
    A["New"] --> B["In Progress"]
    B --> C["On Hold"]
    C --> B
    B --> D["Resolved"]
    D --> E["Closed"]
    D -->|Reopened if necessary| B

    classDef blue fill:#0078D4,color:#FFFFFF
    classDef green fill:#228B22,color:#FFFFFF
    classDef orange fill:#E67E22,color:#FFFFFF

    class A,B blue
    class C orange
    class D,E green
```

<details>
<summary><strong>ServiceNow Incident Fields</strong></summary>

| Field | Purpose |
|---|---|
| Number | Unique incident identifier |
| Caller | Employee reporting the problem |
| Category | General incident classification |
| Subcategory | Specific incident classification |
| Short Description | Brief summary |
| Description | Detailed symptoms |
| Impact | Extent of business disruption |
| Urgency | How quickly action is required |
| Priority | Importance based on impact and urgency |
| Assignment Group | Responsible support team |
| Assigned To | Responsible technician |
| State | Current incident stage |
| Work Notes | Internal technical documentation |
| Additional Comments | Employee-facing communication |
| Resolution Notes | Final explanation of the solution |

</details>

<details>
<summary><strong>Incident Priority Examples</strong></summary>

| Priority | Example |
|---|---|
| P1 - Critical | Organization-wide critical service outage |
| P2 - High | Department-wide network outage |
| P3 - Moderate | Individual employee unable to work |
| P4 - Low | Minor issue with a workaround |
| P5 - Planning | Nonurgent issue, where supported |

Actual priorities will follow the configured ServiceNow impact and urgency matrix.

</details>

<!--
![ServiceNow incident management form](images/servicenow/07-incident-form.png)
-->

**Screenshot:** `07-incident-form.png`

---

## Part 2 - Network Infrastructure

<h3>
  <img src="https://img.shields.io/badge/STEP_06-CONFIGURE_AZURE_INFRASTRUCTURE-0078D4?style=for-the-badge&labelColor=003366" alt="Step 6"/>
</h3>

### Objective

Establish a controlled enterprise network environment using Microsoft Azure.

### Planned Activities

- Create or reuse a dedicated resource group.
- Configure an Azure virtual network and subnet.
- Review Network Security Group rules.
- Deploy or reuse Windows Server and Windows 11 systems.
- Configure Active Directory and DNS.
- Join the employee workstation to the domain.
- Verify connectivity between lab resources.

<!--
![Azure virtual machines and resources](images/azure/08-azure-infrastructure.png)

![Azure virtual network and NSG](images/azure/09-virtual-network-nsg.png)

![Domain-joined workstation](images/azure/10-domain-joined-workstation.png)
-->

**Screenshots:**

- `08-azure-infrastructure.png`
- `09-virtual-network-nsg.png`
- `10-domain-joined-workstation.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_07-CONFIGURE_LOCAL_VIRTUAL_MACHINE-0078D4?style=for-the-badge&labelColor=003366" alt="Step 7"/>
</h3>

### Objective

Create an isolated workstation for safely reproducing disruptive network failures.

### Planned Activities

- Verify local virtualization support.
- Configure Hyper-V or VirtualBox.
- Create a Windows 11 virtual machine.
- Establish a functioning virtual network.
- Verify direct console access.
- Create a checkpoint or snapshot where supported.

<!--
![Local Windows virtual machine](images/local-vm/11-local-virtual-machine.png)

![Local virtual network configuration](images/local-vm/12-local-network-configuration.png)
-->

**Screenshots:**

- `11-local-virtual-machine.png`
- `12-local-network-configuration.png`

---

## Part 3 - Healthy Network Baseline

<h3>
  <img src="https://img.shields.io/badge/STEP_08-ESTABLISH_NETWORK_BASELINE-0078D4?style=for-the-badge&labelColor=003366" alt="Step 8"/>
</h3>

### Objective

Document a working network configuration before introducing connectivity failures.

### Command Prompt

```cmd
hostname
ipconfig /all
ping 127.0.0.1
ping 8.8.8.8
nslookup microsoft.com
route print
```

### PowerShell

```powershell
Get-NetAdapter
Get-NetIPConfiguration
Get-DnsClientServerAddress
Test-NetConnection microsoft.com -Port 443
```

### Baseline Configuration

| Configuration | Observed Result |
|---|---|
| Computer Name | Pending |
| Network Adapter | Pending |
| IPv4 Address | Pending |
| Subnet Mask | Pending |
| Default Gateway | Pending |
| DNS Server | Pending |
| DHCP Configuration | Pending |
| DNS Resolution | Pending |
| HTTPS Connectivity | Pending |
| Domain Connectivity | Pending |

Separate baseline configurations will be recorded for the Azure workstation and local virtual machine.

<!--
![Healthy IP configuration](images/baseline/13-healthy-ip-configuration.png)

![Successful network connectivity tests](images/baseline/14-healthy-connectivity-tests.png)

![PowerShell network diagnostics](images/baseline/15-powershell-network-baseline.png)
-->

**Screenshots:**

- `13-healthy-ip-configuration.png`
- `14-healthy-connectivity-tests.png`
- `15-powershell-network-baseline.png`

---

## Part 4 - Network Troubleshooting Incidents

Each incident will include a reported problem, simulated fault, diagnostic investigation, corrective action, verification, and ServiceNow documentation.

Expected root causes are planned outcomes and will be replaced with actual findings after testing.

---

<h3>
  <img src="https://img.shields.io/badge/NET_001-NO_INTERNET_CONNECTION-0078D4?style=for-the-badge&labelColor=003366" alt="NET-001"/>
</h3>

| Incident Information | Details |
|---|---|
| Caller | Jon Snow |
| Department | Security |
| Category | Network |
| Technical Focus | Network adapter and Wi-Fi |
| ServiceNow Number | Pending |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "I can't access any websites or online applications. Everything was working earlier."

<details>
<summary><strong>View Troubleshooting Procedure</strong></summary>

### Simulated Fault

Disable the network adapter inside the isolated local virtual machine while maintaining console access.

### Diagnostic Investigation

```cmd
ipconfig /all
```

```powershell
Get-NetAdapter
Get-NetIPConfiguration
```

- Determine whether one or multiple employees are affected.
- Inspect the network adapter.
- Review the workstation's IP configuration.
- Compare the results with the healthy baseline.

### Expected Root Cause

The network adapter is disabled.

### Planned Solution

Re-enable the correct network adapter.

```powershell
Enable-NetAdapter -Name "Ethernet" -Confirm:$false
```

The actual adapter name must be confirmed before running this command.

### Verification

```powershell
Get-NetAdapter
Test-NetConnection microsoft.com -Port 443
```

Confirm that the workstation has a valid network configuration and can access websites.

### Wi-Fi Troubleshooting Extension

Where a physical wireless adapter is available, inspect its status without disrupting the host computer.

```cmd
netsh wlan show interfaces
netsh wlan show profiles
```

Review:

- Wireless adapter status.
- Connected wireless network.
- Signal strength.
- Authentication and connection status.
- IP configuration.

### Ticket Documentation

Record the reported symptoms, diagnostic results, corrective action, and successful connectivity verification.

</details>

<!--
![NET-001 incident created](images/net-001/16-incident-created.png)

![NET-001 adapter failure diagnosed](images/net-001/17-adapter-diagnosis.png)

![NET-001 connectivity restored](images/net-001/18-connectivity-restored.png)

![NET-001 resolved incident](images/net-001/19-incident-resolved.png)

![Wireless adapter diagnostics](images/net-001/20-wifi-diagnostics.png)
-->

**Screenshot Evidence:**

- `16-incident-created.png`
- `17-adapter-diagnosis.png`
- `18-connectivity-restored.png`
- `19-incident-resolved.png`
- `20-wifi-diagnostics.png` — where applicable

<!--
[View Full Incident Documentation](incidents/NET-001-Network-Adapter.md)
-->

---

<h3>
  <img src="https://img.shields.io/badge/NET_002-DNS_RESOLUTION_FAILURE-0078D4?style=for-the-badge&labelColor=003366" alt="NET-002"/>
</h3>

| Incident Information | Details |
|---|---|
| Caller | Arya Stark |
| Department | Operations |
| Category | Network |
| Technical Focus | DNS resolution |
| ServiceNow Number | Pending |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "My computer says I'm connected, but none of the websites I normally use will open."

<details>
<summary><strong>View Troubleshooting Procedure</strong></summary>

### Simulated Fault

Configure an unavailable DNS server on the isolated lab workstation.

### Diagnostic Investigation

```cmd
ipconfig /all
ping 8.8.8.8
nslookup microsoft.com
```

```powershell
Get-DnsClientServerAddress
Test-NetConnection 1.1.1.1 -Port 443
```

Compare IP-based connectivity with hostname resolution.

### Expected Root Cause

The workstation is configured to use an incorrect or unavailable DNS server.

### Planned Solution

Restore the approved DNS configuration and clear the local DNS cache.

```cmd
ipconfig /flushdns
```

### Verification

```cmd
nslookup microsoft.com
```

```powershell
Test-NetConnection microsoft.com -Port 443
```

Confirm successful hostname resolution and website access.

### Ticket Documentation

Explain why working IP connectivity does not necessarily mean DNS is functioning.

</details>

<!--
![NET-002 incident created](images/net-002/21-incident-created.png)

![NET-002 DNS failure diagnosed](images/net-002/22-dns-diagnosis.png)

![NET-002 DNS resolution restored](images/net-002/23-dns-restored.png)

![NET-002 resolved incident](images/net-002/24-incident-resolved.png)
-->

**Screenshot Evidence:**

- `21-incident-created.png`
- `22-dns-diagnosis.png`
- `23-dns-restored.png`
- `24-incident-resolved.png`

<!--
[View Full Incident Documentation](incidents/NET-002-DNS.md)
-->

---

<h3>
  <img src="https://img.shields.io/badge/NET_003-DHCP_AND_APIPA_FAILURE-0078D4?style=for-the-badge&labelColor=003366" alt="NET-003"/>
</h3>

| Incident Information | Details |
|---|---|
| Caller | Samwell Tarly |
| Department | Administration |
| Category | Network |
| Technical Focus | DHCP and APIPA |
| ServiceNow Number | Pending |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "My computer says I have limited connectivity, and I can't access the internet."

<details>
<summary><strong>View Troubleshooting Procedure</strong></summary>

### Simulated Fault

Connect the local virtual machine to an isolated network without a functioning DHCP server.

### Diagnostic Investigation

```cmd
ipconfig /all
ipconfig /release
ipconfig /renew
```

```powershell
Get-NetIPConfiguration
Get-NetAdapter
```

Inspect the workstation for a 169.254.x.x IPv4 address.

### Expected Root Cause

The workstation cannot obtain a DHCP lease and assigns itself an APIPA link-local address.

### Planned Solution

Reconnect the virtual machine to a functioning DHCP-enabled network.

```cmd
ipconfig /renew
ipconfig /all
```

### Verification

- Confirm a valid DHCP-assigned address.
- Confirm the subnet mask.
- Confirm the default gateway.
- Confirm DNS configuration.

```powershell
Test-NetConnection microsoft.com -Port 443
```

### Ticket Documentation

Record the DHCP failure, APIPA address, corrective action, and restored network configuration.

</details>

<!--
![NET-003 incident created](images/net-003/25-incident-created.png)

![NET-003 DHCP and APIPA diagnosis](images/net-003/26-apipa-diagnosis.png)

![NET-003 valid IP configuration restored](images/net-003/27-dhcp-restored.png)

![NET-003 resolved incident](images/net-003/28-incident-resolved.png)
-->

**Screenshot Evidence:**

- `25-incident-created.png`
- `26-apipa-diagnosis.png`
- `27-dhcp-restored.png`
- `28-incident-resolved.png`

<!--
[View Full Incident Documentation](incidents/NET-003-DHCP.md)
-->

---

<h3>
  <img src="https://img.shields.io/badge/NET_004-DEFAULT_GATEWAY_FAILURE-0078D4?style=for-the-badge&labelColor=003366" alt="NET-004"/>
</h3>

| Incident Information | Details |
|---|---|
| Caller | Tyrion Lannister |
| Department | Finance |
| Category | Network |
| Technical Focus | Default gateway and routing |
| ServiceNow Number | Pending |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "I can access some local resources, but I can't connect to anything outside our network."

<details>
<summary><strong>View Troubleshooting Procedure</strong></summary>

### Simulated Fault

Configure an incorrect default gateway on the isolated local virtual machine.

### Diagnostic Investigation

```cmd
ipconfig /all
route print
tracert -d 8.8.8.8
```

```powershell
Get-NetRoute -DestinationPrefix "0.0.0.0/0"
```

Compare the default gateway and routing information with the healthy baseline.

### Expected Root Cause

The workstation is attempting to reach external networks through an incorrect gateway.

### Planned Solution

Restore the approved network configuration.

If the original configuration uses DHCP, restore automatic IP configuration.

### Verification

```cmd
ipconfig /all
route print
```

```powershell
Test-NetConnection microsoft.com -Port 443
```

### Ticket Documentation

Record the incorrect gateway, routing evidence, restored configuration, and successful external connectivity.

</details>

<!--
![NET-004 incident created](images/net-004/29-incident-created.png)

![NET-004 routing failure diagnosed](images/net-004/30-routing-diagnosis.png)

![NET-004 gateway restored](images/net-004/31-gateway-restored.png)

![NET-004 resolved incident](images/net-004/32-incident-resolved.png)
-->

**Screenshot Evidence:**

- `29-incident-created.png`
- `30-routing-diagnosis.png`
- `31-gateway-restored.png`
- `32-incident-resolved.png`

<!--
[View Full Incident Documentation](incidents/NET-004-Default-Gateway.md)
-->

---

<h3>
  <img src="https://img.shields.io/badge/NET_005-ACTIVE_DIRECTORY_CONNECTIVITY-0078D4?style=for-the-badge&labelColor=003366" alt="NET-005"/>
</h3>

| Incident Information | Details |
|---|---|
| Caller | Sansa Stark |
| Department | Human Resources |
| Category | Network / Authentication |
| Technical Focus | Active Directory and internal DNS |
| ServiceNow Number | Pending |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "I can access public websites, but I can't connect to company resources."

<details>
<summary><strong>View Troubleshooting Procedure</strong></summary>

### Simulated Fault

Configure the domain-joined workstation to use public DNS instead of the approved internal Active Directory DNS server.

A recovery method will be established before changing DNS settings.

### Diagnostic Investigation

```cmd
ipconfig /all
nslookup microsoft.com
echo %USERDNSDOMAIN%
nltest /dsgetdc:%USERDNSDOMAIN%
```

```powershell
Get-DnsClientServerAddress
Test-ComputerSecureChannel -Verbose
```

Additional DNS SRV record queries will be performed using the actual lab domain name.

### Expected Root Cause

The workstation cannot locate private Active Directory DNS records required for domain controller discovery.

### Planned Solution

Restore the approved internal DNS server.

```cmd
ipconfig /flushdns
nltest /dsgetdc:%USERDNSDOMAIN%
gpupdate /force
```

### Verification

```powershell
Test-ComputerSecureChannel -Verbose
```

- Confirm internal DNS resolution.
- Confirm domain controller discovery.
- Verify the domain secure channel.
- Confirm access to authorized domain resources.

A cached Windows sign-in alone will not be considered proof of restored domain connectivity.

### Ticket Documentation

Explain how DNS configuration affects Active Directory authentication and access to enterprise resources.

</details>

<!--
![NET-005 incident created](images/net-005/33-incident-created.png)

![NET-005 domain DNS diagnosis](images/net-005/34-domain-dns-diagnosis.png)

![NET-005 domain connectivity restored](images/net-005/35-domain-connectivity-restored.png)

![NET-005 resolved incident](images/net-005/36-incident-resolved.png)
-->

**Screenshot Evidence:**

- `33-incident-created.png`
- `34-domain-dns-diagnosis.png`
- `35-domain-connectivity-restored.png`
- `36-incident-resolved.png`

<!--
[View Full Incident Documentation](incidents/NET-005-Active-Directory.md)
-->

---

<h3>
  <img src="https://img.shields.io/badge/NET_006-SHARED_FOLDER_ACCESS_DENIED-0078D4?style=for-the-badge&labelColor=003366" alt="NET-006"/>
</h3>

| Incident Information | Details |
|---|---|
| Caller | Sansa Stark |
| Department | Human Resources |
| Category | Network / Access Management |
| Technical Focus | SMB, NTFS and authorization |
| ServiceNow Number | Pending |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "I can connect to the company network, but I receive an Access Denied message when opening the HR shared folder."

<details>
<summary><strong>View Troubleshooting Procedure</strong></summary>

### Simulated Fault

Remove the test employee from the authorized HR security group and refresh the employee's sign-in session.

### Diagnostic Investigation

```cmd
whoami
whoami /groups
net use
```

```powershell
Test-NetConnection DC-01 -Port 445
```

Review:

- Server name resolution.
- SMB connectivity.
- Active Directory group membership.
- Share permissions.
- NTFS permissions.
- Effective access.

### Expected Root Cause

Network connectivity is functioning, but the employee lacks the required authorization.

### Planned Solution

Confirm that access is authorized and restore the appropriate security group membership.

Have the employee sign out and sign back in to refresh the security token.

### Verification

```cmd
whoami /groups
```

- Confirm authorized group membership.
- Verify access to the HR folder.
- Verify the intended permission level.
- Confirm unauthorized users remain restricted.

### Ticket Documentation

Explain the difference between network connectivity, authentication, and authorization.

</details>

<!--
![NET-006 incident created](images/net-006/37-incident-created.png)

![NET-006 network and permission diagnosis](images/net-006/38-permission-diagnosis.png)

![NET-006 authorized folder access restored](images/net-006/39-folder-access-restored.png)

![NET-006 resolved incident](images/net-006/40-incident-resolved.png)
-->

**Screenshot Evidence:**

- `37-incident-created.png`
- `38-permission-diagnosis.png`
- `39-folder-access-restored.png`
- `40-incident-resolved.png`

<!--
[View Full Incident Documentation](incidents/NET-006-Shared-Folder.md)
-->

---

<h3>
  <img src="https://img.shields.io/badge/NET_007-FIREWALL_AND_TCP_PORT_FAILURE-0078D4?style=for-the-badge&labelColor=003366" alt="NET-007"/>
</h3>

| Incident Information | Details |
|---|---|
| Caller | Jon Snow |
| Department | Security |
| Category | Network / Application |
| Technical Focus | Firewall, NSG and TCP ports |
| ServiceNow Number | Pending |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "The company network is working, but the internal web application won't load."

<details>
<summary><strong>View Troubleshooting Procedure</strong></summary>

### Simulated Fault

Establish a working internal test application on TCP port 8080.

Create a narrowly scoped lab firewall rule that blocks access to the test service.

### Diagnostic Investigation

Example client-side tests:

```powershell
Resolve-DnsName APP-01
Test-NetConnection APP-01 -Port 8080
```

Example server-side tests:

```powershell
Get-NetTCPConnection -LocalPort 8080 -State Listen

Get-NetFirewallRule -Enabled True -Direction Inbound -Action Block
```

### Azure Network Security Group Investigation

- Review applicable inbound and outbound rules.
- Inspect source and destination addresses.
- Review protocol and destination port.
- Review rule priority.
- Inspect effective security rules where available.

### Expected Root Cause

A specific firewall rule is blocking access to the internal application.

### Planned Solution

Remove or disable only the intentionally created blocking rule.

Do not disable the entire firewall or expose the application publicly.

### Verification

```powershell
Test-NetConnection APP-01 -Port 8080
```

Expected result:

```text
TcpTestSucceeded : True
```

Confirm that the application loads and the firewall remains enabled.

### Ticket Documentation

Record the failed port test, firewall investigation, authorized correction, and successful application access.

</details>

<!--
![NET-007 incident created](images/net-007/41-incident-created.png)

![NET-007 TCP and firewall diagnosis](images/net-007/42-firewall-diagnosis.png)

![NET-007 Azure NSG investigation](images/net-007/43-nsg-investigation.png)

![NET-007 application connectivity restored](images/net-007/44-application-restored.png)

![NET-007 resolved incident](images/net-007/45-incident-resolved.png)
-->

**Screenshot Evidence:**

- `41-incident-created.png`
- `42-firewall-diagnosis.png`
- `43-nsg-investigation.png`
- `44-application-restored.png`
- `45-incident-resolved.png`

<!--
[View Full Incident Documentation](incidents/NET-007-Firewall.md)
-->

---

<h3>
  <img src="https://img.shields.io/badge/NET_008-NETWORK_OUTAGE_AND_ESCALATION-0078D4?style=for-the-badge&labelColor=003366" alt="NET-008"/>
</h3>

| Incident Information | Details |
|---|---|
| Caller | Tyrion Lannister |
| Department | Finance |
| Category | Network |
| Technical Focus | Business impact and escalation |
| Initial Assignment | Westeros IT Service Desk |
| Escalation Group | Westeros Network Operations |
| ServiceNow Number | Pending |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "Several employees in Finance have lost access to network resources and cannot complete their work."

<details>
<summary><strong>View Investigation and Escalation Procedure</strong></summary>

### Simulated Fault

Simulate a shared network service interruption affecting multiple fictional employees.

Additional employee reports will be identified as simulated if only one test workstation is available.

### Diagnostic Investigation

- Determine the number of affected employees.
- Establish the scope of the outage.
- Determine business impact and urgency.
- Compare affected and unaffected resources.
- Perform authorized connectivity tests.
- Review related incidents.
- Determine whether the issue exceeds Tier 1 responsibilities.

### Escalation Procedure

- Configure impact and urgency.
- Review the resulting priority.
- Document diagnostic findings.
- Notify affected employees.
- Reassign the incident to Network Operations.
- Provide a clear technical handoff.

### Example Employee Communication

> Hi Tyrion, we have identified that this issue may be affecting multiple employees in Finance. Our Network Operations team will investigate further. I will provide an update as soon as additional information becomes available.

### Verification

Confirm that:

- The correct escalation group owns the incident.
- Business impact and priority are documented.
- Technical findings are available in the work notes.
- Employee communication has been recorded.
- Incident ownership has been transferred.

A simulated Tier 2 resolution will be documented separately if performed.

</details>

<!--
![NET-008 incident priority and business impact](images/net-008/46-incident-priority.png)

![NET-008 technical investigation notes](images/net-008/47-technical-work-notes.png)

![NET-008 employee communication](images/net-008/48-employee-communication.png)

![NET-008 escalation to Network Operations](images/net-008/49-network-operations-escalation.png)
-->

**Screenshot Evidence:**

- `46-incident-priority.png`
- `47-technical-work-notes.png`
- `48-employee-communication.png`
- `49-network-operations-escalation.png`

<!--
[View Full Incident Documentation](incidents/NET-008-Escalation.md)
-->

---

## Part 5 - Wireshark Packet Analysis

<h3>
  <img src="https://img.shields.io/badge/STEP_09-NETWORK_PACKET_ANALYSIS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 9"/>
</h3>

### Objective

Use Wireshark to understand how network devices communicate and how packet analysis supports troubleshooting.

| Exercise | Display Filter | Purpose |
|---|---|---|
| ICMP | `icmp` | Observe echo requests and replies |
| DNS | `dns` | Observe hostname queries and responses |
| DHCP | `dhcp` | Observe IP address assignment |
| TCP | `tcp.port == 443` | Observe TCP connection establishment |

<details>
<summary><strong>ICMP and DNS Analysis</strong></summary>

### ICMP

```cmd
ping 8.8.8.8
```

Observe:

- ICMP Echo Request.
- ICMP Echo Reply, if permitted.
- Source and destination addresses.
- Request and response timing.

### DNS

```cmd
ipconfig /flushdns
nslookup microsoft.com
```

Observe:

- DNS query.
- DNS response.
- Requested hostname.
- Returned DNS records.
- DNS server address.

</details>

<details>
<summary><strong>DHCP DORA Process</strong></summary>

```mermaid
sequenceDiagram
    participant C as Windows Client
    participant S as DHCP Server

    C->>S: DHCP Discover
    S->>C: DHCP Offer
    C->>S: DHCP Request
    S->>C: DHCP Acknowledge
```

| Message | Purpose |
|---|---|
| Discover | Client searches for a DHCP server |
| Offer | Server offers an IP configuration |
| Request | Client requests the offered configuration |
| Acknowledge | Server confirms the lease |

Commands will only be executed inside the local virtual machine.

```cmd
ipconfig /release
ipconfig /renew
```

A complete DORA exchange will be captured where possible. Lease renewal may produce a shorter exchange.

</details>

<details>
<summary><strong>TCP Three-Way Handshake</strong></summary>

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: SYN
    S->>C: SYN-ACK
    C->>S: ACK
```

```powershell
Test-NetConnection microsoft.com -Port 443
```

Observe:

- SYN packet.
- SYN-ACK packet.
- ACK packet.
- Source and destination ports.
- Established TCP connection.

</details>

<!--
![Wireshark ICMP packet capture](images/wireshark/50-icmp-packet-capture.png)

![Wireshark DNS query and response](images/wireshark/51-dns-packet-capture.png)

![Wireshark DHCP packet capture](images/wireshark/52-dhcp-packet-capture.png)

![Wireshark TCP handshake](images/wireshark/53-tcp-handshake.png)
-->

**Screenshot Evidence:**

- `50-icmp-packet-capture.png`
- `51-dns-packet-capture.png`
- `52-dhcp-packet-capture.png`
- `53-tcp-handshake.png`

---

## Part 6 - PowerShell Automation

<h3>
  <img src="https://img.shields.io/badge/STEP_10-AUTOMATE_NETWORK_DIAGNOSTICS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 10"/>
</h3>

### Objective

Develop and validate a reusable PowerShell script that collects network diagnostic information for technical investigations.

### Planned Script

`Network-Diagnostics.ps1`

### Planned Functionality

- Record the date and time.
- Identify the computer name.
- Collect network adapter information.
- Collect IP configuration.
- Identify DNS servers.
- Review default routes.
- Test DNS resolution.
- Test TCP connectivity.
- Record diagnostic errors.
- Export results to a text report.

The script will be read-only and will not modify network settings, disable adapters, change firewall rules, or collect credentials.

### Validation

| Test Scenario | Expected Result | Actual Result |
|---|---|---|
| Healthy network | Successful connectivity checks | Pending |
| Disabled adapter | Adapter failure identified | Pending |
| Incorrect DNS | DNS resolution failure identified | Pending |
| Unreachable TCP service | Failed port connectivity identified | Pending |
| Report generation | Diagnostic report created | Pending |

The initial script may be developed with AI assistance. I will review, execute, test, and explain its functionality before describing the automation exercise as completed.

<!--
![PowerShell network diagnostics script](images/powershell/54-network-diagnostics-script.png)

![Generated network diagnostics report](images/powershell/55-diagnostics-report.png)
-->

**Screenshot Evidence:**

- `54-network-diagnostics-script.png`
- `55-diagnostics-report.png`

<!--
[View PowerShell Script](scripts/Network-Diagnostics.ps1)
-->

---

## Part 7 - Knowledge Management and SLA Awareness

<h3>
  <img src="https://img.shields.io/badge/STEP_11-CREATE_KNOWLEDGE_ARTICLE-0078D4?style=for-the-badge&labelColor=003366" alt="Step 11"/>
</h3>

### Objective

Convert a resolved technical incident into reusable documentation that other support technicians can follow.

### Planned Knowledge Article

**Troubleshooting DNS Resolution Failures on Windows Workstations**

The article will include:

- Common symptoms.
- Possible causes.
- Diagnostic commands.
- Step-by-step troubleshooting.
- Corrective actions.
- Verification procedures.
- Escalation criteria.

The article will be based on the verified results of NET-002.

<!--
![ServiceNow DNS troubleshooting knowledge article](images/knowledge/56-dns-knowledge-article.png)
-->

**Screenshot:** `56-dns-knowledge-article.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_12-UNDERSTAND_SERVICE_LEVEL_AGREEMENTS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 12"/>
</h3>

### Objective

Understand how Service Level Agreements influence incident handling and support responsibilities.

### Concepts

| Concept | Purpose |
|---|---|
| Response Target | Expected time before initial response |
| Resolution Target | Expected time to restore service |
| Business Hours | Time periods used for SLA calculations |
| SLA Breach | Failure to meet an applicable service target |
| Priority | Helps determine incident handling requirements |

Existing ServiceNow SLA records will be reviewed where available.

The project does not require a complete custom SLA implementation.

<!--
![ServiceNow incident SLA information](images/knowledge/57-incident-sla.png)
-->

**Screenshot:** `57-incident-sla.png`

---

## Part 8 - Incident Review and Cleanup

<h3>
  <img src="https://img.shields.io/badge/STEP_13-FINAL_INCIDENT_REVIEW-0078D4?style=for-the-badge&labelColor=003366" alt="Step 13"/>
</h3>

### Objective

Verify that all incidents have been investigated, documented, resolved, or escalated appropriately.

### Final Incident Summary

| Scenario | ServiceNow Number | Confirmed Root Cause | Final State |
|---|---|---|---|
| NET-001 | Pending | Pending validation | Planned |
| NET-002 | Pending | Pending validation | Planned |
| NET-003 | Pending | Pending validation | Planned |
| NET-004 | Pending | Pending validation | Planned |
| NET-005 | Pending | Pending validation | Planned |
| NET-006 | Pending | Pending validation | Planned |
| NET-007 | Pending | Pending validation | Planned |
| NET-008 | Pending | Pending investigation | Planned |

<!--
![Final ServiceNow incident list](images/reporting/58-final-incident-list.png)
-->

**Screenshot:** `58-final-incident-list.png`

---

<h3>
  <img src="https://img.shields.io/badge/OPTIONAL-INCIDENT_REPORTING_DASHBOARD-0078D4?style=for-the-badge&labelColor=003366" alt="Optional Reporting"/>
</h3>

### Objective

Explore ServiceNow reporting capabilities if supported by the Personal Developer Instance.

### Planned Reports

- Incidents by category.
- Incidents by priority.
- Incidents by state.
- Incidents by assignment group.
- Resolved and escalated incidents.

Reports will be filtered to Westeros Enterprises lab incidents.

<!--
![ServiceNow incident dashboard](images/reporting/59-incident-dashboard.png)
-->

**Optional Screenshot:** `59-incident-dashboard.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_14-SECURITY_AND_RESOURCE_CLEANUP-0078D4?style=for-the-badge&labelColor=003366" alt="Step 14"/>
</h3>

### Security Practices

- Perform testing only in authorized personal lab environments.
- Use fictional employee accounts.
- Protect passwords and authentication credentials.
- Avoid exposing API tokens or access keys.
- Apply least privilege.
- Avoid unnecessary administrative access.
- Never disable an entire firewall to resolve a specific connectivity issue.
- Maintain a recovery method before modifying network settings.
- Capture only authorized network traffic.
- Review screenshots and reports for sensitive information.

### Cleanup Activities

- Restore modified network settings.
- Remove temporary firewall rules.
- Remove unnecessary test applications.
- Preserve verified project documentation.
- Deallocate Azure virtual machines when not in use.
- Review remaining Azure resources and costs.
- Delete dedicated lab resources when no longer needed.
- Release the ServiceNow instance after preserving project evidence.

Azure storage, public IP addresses, and other resources may continue to incur costs after virtual machines are deallocated.

<!--
![Azure resource cleanup](images/cleanup/60-resource-cleanup.png)
-->

**Screenshot:** `60-resource-cleanup.png`

---

## Networking Reference

<details>
<summary><strong>OSI and TCP/IP Models</strong></summary>

### OSI Model

| Layer | Name | Troubleshooting Examples |
|---|---|---|
| 7 | Application | DNS, HTTP, SMB |
| 6 | Presentation | Encryption and data formatting |
| 5 | Session | Communication sessions |
| 4 | Transport | TCP, UDP and ports |
| 3 | Network | IP addressing and routing |
| 2 | Data Link | MAC addresses and Ethernet |
| 1 | Physical | Cables, signals and physical interfaces |

### TCP/IP Model

| Layer | Examples |
|---|---|
| Application | DNS, HTTP, DHCP, SMB |
| Transport | TCP and UDP |
| Internet | IP and ICMP |
| Network Access | Ethernet and Wi-Fi |

These models provide a structured way to understand where network communication problems may occur.

</details>

<details>
<summary><strong>Essential Command Prompt Commands</strong></summary>

| Command | Purpose |
|---|---|
| `hostname` | Display computer name |
| `ipconfig /all` | Display detailed IP configuration |
| `ipconfig /release` | Release DHCP configuration |
| `ipconfig /renew` | Renew DHCP configuration |
| `ipconfig /flushdns` | Clear DNS resolver cache |
| `ipconfig /displaydns` | Display cached DNS records |
| `ping` | Test ICMP reachability |
| `nslookup` | Test DNS resolution |
| `tracert` | Examine routing hops |
| `route print` | Display routing table |
| `arp -a` | Display cached IP-to-MAC mappings |
| `netstat -ano` | Display network connections and process IDs |
| `net use` | Display network connections |
| `whoami /groups` | Display security group membership |
| `gpupdate /force` | Refresh Group Policy |
| `gpresult /r` | Display applied Group Policy |
| `nltest /dsgetdc:DOMAIN` | Locate a domain controller |
| `netsh wlan show interfaces` | Inspect wireless connection status |

</details>

<details>
<summary><strong>Essential PowerShell Commands</strong></summary>

| Command | Purpose |
|---|---|
| `Get-NetAdapter` | Inspect network adapters |
| `Get-NetIPConfiguration` | Inspect IP configuration |
| `Get-NetIPAddress` | Display IP addresses |
| `Get-DnsClientServerAddress` | Inspect DNS servers |
| `Resolve-DnsName` | Perform DNS queries |
| `Get-NetRoute` | Inspect network routes |
| `Test-NetConnection` | Test network and TCP connectivity |
| `Get-NetTCPConnection` | Display TCP connections |
| `Get-NetFirewallRule` | Inspect firewall rules |
| `Test-ComputerSecureChannel` | Test domain secure channel |
| `Get-Date` | Record diagnostic timestamps |

</details>

<details>
<summary><strong>Common Network Ports</strong></summary>

| Port | Protocol | Service |
|---|---|---|
| 22 | TCP | SSH |
| 53 | TCP/UDP | DNS |
| 67/68 | UDP | DHCPv4 |
| 80 | TCP | HTTP |
| 88 | TCP/UDP | Kerberos |
| 123 | UDP | NTP |
| 135 | TCP | RPC Endpoint Mapper |
| 389 | TCP/UDP | LDAP / CLDAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 636 | TCP | LDAPS |
| 3389 | TCP/UDP | Remote Desktop |
| 8080 | TCP | Example alternative HTTP service |

</details>

<details>
<summary><strong>Optional VPN Troubleshooting Reference</strong></summary>

A VPN troubleshooting investigation should consider:

- Local internet connectivity.
- VPN client configuration.
- User authentication.
- MFA requirements.
- VPN server name resolution.
- Routing configuration.
- Internal DNS configuration.
- Access to authorized internal resources.

This section is a conceptual reference unless a separate hands-on VPN exercise is completed.

</details>

---

## Incident Documentation Template

<details>
<summary><strong>View Standard Incident Documentation Template</strong></summary>

```text
Incident Number:
Scenario Identifier:
Caller:
Department:
Category:
Assignment Group:
Assigned Technician:

Reported Problem:

Business Impact:

Urgency:

Initial Investigation:

Diagnostic Commands:

Diagnostic Results:

Confirmed Root Cause:

Authorized Corrective Action:

Verification Results:

Employee Communication:

Escalation Details:

Resolution Notes:

Final Incident State:
```

</details>

---

## Skills Demonstrated

The following skills are targeted by this project and will be supported by verified practical evidence.

| Skill Area | Competencies |
|---|---|
| IT Service Management | ServiceNow, incident lifecycle, ticket prioritization and escalation |
| Network Troubleshooting | TCP/IP, DNS, DHCP, APIPA, gateways and routing |
| Windows Support | Network adapters, connectivity diagnostics and Wi-Fi |
| Cloud Infrastructure | Azure virtual networks and Network Security Groups |
| Identity Management | Active Directory connectivity and security groups |
| Access Management | SMB, NTFS permissions and authorization |
| Network Security | Firewall rules and TCP port investigation |
| Packet Analysis | Wireshark, ICMP, DNS, DHCP and TCP |
| Automation | PowerShell diagnostics and report generation |
| Knowledge Management | Knowledge articles and technical documentation |
| Professional Support | Employee communication, verification and escalation |

---

## Project Completion Checklist

### ServiceNow

- [x] Provision Personal Developer Instance
- [ ] Navigate ServiceNow
- [ ] Create Westeros Enterprises
- [ ] Create employee and technician accounts
- [ ] Configure assignment groups and roles
- [ ] Understand incident fields and lifecycle

### Network Infrastructure

- [ ] Configure Azure infrastructure
- [ ] Configure Active Directory and DNS
- [ ] Configure domain-joined workstation
- [ ] Configure local virtual machine
- [ ] Establish healthy network baseline

### Incident Scenarios

- [ ] NET-001 - Network adapter failure
- [ ] NET-002 - DNS resolution failure
- [ ] NET-003 - DHCP and APIPA failure
- [ ] NET-004 - Default gateway failure
- [ ] NET-005 - Active Directory connectivity
- [ ] NET-006 - Shared folder access denied
- [ ] NET-007 - Firewall and TCP port failure
- [ ] NET-008 - Network outage and escalation

### Advanced Exercises

- [ ] Complete Wi-Fi diagnostics where applicable
- [ ] Inspect Azure Network Security Groups
- [ ] Analyze ICMP traffic
- [ ] Analyze DNS traffic
- [ ] Analyze DHCP traffic
- [ ] Analyze TCP handshake
- [ ] Create PowerShell diagnostic script
- [ ] Test and validate diagnostic automation

### Documentation and Completion

- [ ] Create ServiceNow knowledge article
- [ ] Review SLA functionality where available
- [ ] Review final incident states
- [ ] Verify screenshot evidence
- [ ] Complete individual incident documentation
- [ ] Complete personal reflection
- [ ] Perform resource cleanup

### Optional Enhancements

- [ ] Create ServiceNow reporting dashboard
- [ ] Complete separate hands-on VPN troubleshooting exercise

---

## Repository Structure

```text
Network-Connectivity-Troubleshooting/
│
├── README.md
│
├── incidents/
│   ├── NET-001-Network-Adapter.md
│   ├── NET-002-DNS.md
│   ├── NET-003-DHCP.md
│   ├── NET-004-Default-Gateway.md
│   ├── NET-005-Active-Directory.md
│   ├── NET-006-Shared-Folder.md
│   ├── NET-007-Firewall.md
│   └── NET-008-Escalation.md
│
├── documentation/
│   ├── ServiceNow-Configuration.md
│   ├── Network-Baseline.md
│   └── Wireshark-Analysis.md
│
├── scripts/
│   └── Network-Diagnostics.ps1
│
└── images/
    ├── logos/
    ├── servicenow/
    ├── azure/
    ├── local-vm/
    ├── baseline/
    ├── net-001/
    ├── net-002/
    ├── net-003/
    ├── net-004/
    ├── net-005/
    ├── net-006/
    ├── net-007/
    ├── net-008/
    ├── wireshark/
    ├── powershell/
    ├── knowledge/
    ├── reporting/
    └── cleanup/
```

The repository structure represents the planned final organization. Supporting files will be created as exercises are completed.

---

## What I Learned

This section will be updated throughout the project with actual technical findings and lessons learned.

Areas of focus include:

- Distinguishing connectivity failures from DNS failures.
- Using a healthy network baseline to identify configuration changes.
- Understanding DHCP, APIPA and default gateways.
- Recognizing the relationship between Active Directory and DNS.
- Differentiating network connectivity from access permissions.
- Understanding Windows Firewall and Azure NSGs.
- Using packet captures to investigate network communication.
- Recognizing when an incident requires escalation.
- Creating reusable technical documentation.
- Using PowerShell to improve troubleshooting efficiency.

---

## Personal Reflection

I chose this project because network connectivity is one of the fundamental responsibilities of an IT support technician. I wanted to move beyond memorizing networking commands and understand how they work together when investigating technical problems.

My previous projects introduced me to ticketing systems, Active Directory, Azure, and Microsoft Entra ID. This project brings those skills together while introducing ServiceNow, Wireshark, and PowerShell automation.

My goal is to become more comfortable investigating unfamiliar problems, communicating with employees, and documenting solutions in a way that another technician can understand and follow.

This reflection will be updated after completing the practical exercises.

---

## Related Projects

<table>
  <tr>
    <td width="140" align="center">
      <img src="https://i.imgur.com/Clzj7Xs.png" width="120" alt="osTicket"/>
    </td>
    <td>
      <strong>osTicket Help Desk Ticketing System</strong>
      <br/><br/>
      Installation, configuration, ticket management, escalation, and incident lifecycle documentation.
      <br/><br/>
      <a href="https://github.com/DavidDanielz/osticket-prereqs">View Project →</a>
    </td>
  </tr>
  <tr>
    <td width="140" align="center">
      <img src="https://i.imgur.com/pU5A58S.png" width="120" alt="Active Directory"/>
    </td>
    <td>
      <strong>Active Directory Enterprise Lab</strong>
      <br/><br/>
      Domain configuration, user administration, Group Policy, account lockouts, password resets, and authentication troubleshooting.
      <br/><br/>
      <a href="https://github.com/DavidDanielz/configure-ad">View Project →</a>
    </td>
  </tr>
  <tr>
    <td width="140" align="center">
      <img src="https://img.shields.io/badge/Microsoft-Entra_ID-0078D4?style=for-the-badge" alt="Microsoft Entra ID"/>
    </td>
    <td>
      <strong>Microsoft Entra ID User Support Lab</strong>
      <br/><br/>
      Cloud identity management, user provisioning, security groups, MFA recovery, session revocation, and sign-in log analysis.
      <br/><br/>
      <a href="https://github.com/DavidDanielz/Entra-ID-User-Support-Lab">View Project →</a>
    </td>
  </tr>
</table>

---

## Additional Resources

| Resource | Documentation |
|---|---|
| ServiceNow Developer Program | [ServiceNow Developers](https://developer.servicenow.com/) |
| ServiceNow Documentation | [ServiceNow Documentation](https://www.servicenow.com/docs/) |
| Microsoft Azure | [Azure Documentation](https://learn.microsoft.com/en-us/azure/) |
| Windows Server | [Windows Server Documentation](https://learn.microsoft.com/en-us/windows-server/) |
| PowerShell | [PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/) |
| Windows Commands | [Microsoft Windows Commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands) |
| Wireshark | [Wireshark Official Website](https://www.wireshark.org/) |
| Wireshark User Guide | [Wireshark Documentation](https://www.wireshark.org/docs/wsug_html_chunked/) |

---

## Author

### David Peralta

**IT Support | Help Desk | Active Directory | Microsoft Entra ID | Azure | DNS & Networking**

I am an aspiring IT support professional developing practical experience in enterprise infrastructure, identity management, network troubleshooting, and technical support through hands-on projects.

<p align="left">
  <a href="https://github.com/DavidDanielz">
    <img src="https://img.shields.io/badge/GitHub-DavidDanielz-181717?style=for-the-badge&logo=github" alt="GitHub"/>
  </a>
  <a href="https://www.linkedin.com/in/daviddperalta/">
    <img src="https://img.shields.io/badge/LinkedIn-David_Peralta-0077B5?style=for-the-badge&logo=linkedin" alt="LinkedIn"/>
  </a>
  <a href="mailto:DavidPeralta.Tech@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-003366?style=for-the-badge&logo=gmail" alt="Email"/>
  </a>
</p>

---

<p align="center">
  <strong>Westeros Enterprises IT Service Desk</strong>
  <br/>
  Keeping the Seven Kingdoms Connected.
</p>
