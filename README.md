
<p align="center">
  <img src="images/logos/servicenow.png" width="230" alt="ServiceNow"/>
  &nbsp;&nbsp;&nbsp;
  <img src="images/logos/azure.png" width="115" alt="Microsoft Azure"/>
  &nbsp;&nbsp;&nbsp;
  <img src="images/logos/wireshark.png" width="115" alt="Wireshark"/>
</p>

<h1 align="center">
Network Connectivity Troubleshooting & ServiceNow Incident Management
</h1>

<h3 align="center">
IT Support | Help Desk | Network Diagnostics | IT Service Management
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/ServiceNow-ITSM-003366?style=for-the-badge" alt="ServiceNow"/>
  <img src="https://img.shields.io/badge/Microsoft-Azure-0078D4?style=for-the-badge" alt="Azure"/>
  <img src="https://img.shields.io/badge/Wireshark-Packet_Analysis-003366?style=for-the-badge" alt="Wireshark"/>
  <img src="https://img.shields.io/badge/Windows-11-0078D4?style=for-the-badge" alt="Windows 11"/>
  <img src="https://img.shields.io/badge/Windows-Server_2022-003366?style=for-the-badge" alt="Windows Server"/>
  <img src="https://img.shields.io/badge/Active-Directory-0078D4?style=for-the-badge" alt="Active Directory"/>
  <img src="https://img.shields.io/badge/PowerShell-Automation-003366?style=for-the-badge" alt="PowerShell"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project_Status-In_Progress-E67E22?style=for-the-badge" alt="Project Status"/>
  <img src="https://img.shields.io/badge/Environment-Personal_Lab-003366?style=for-the-badge" alt="Lab Environment"/>
  <img src="https://img.shields.io/badge/Support_Level-Tier_1-0078D4?style=for-the-badge" alt="Support Level"/>
</p>

---

## Project Overview

This hands-on project simulates an enterprise IT support environment where employees experience common network connectivity problems. Each incident is logged in ServiceNow, investigated using Windows networking tools, resolved or escalated appropriately, and documented throughout its lifecycle.

The project builds upon my previous experience with Active Directory, Microsoft Azure, Microsoft Entra ID, and osTicket while introducing ServiceNow, Wireshark, and PowerShell-based network diagnostics.

To keep the project consistent with my previous identity management lab, I will continue using my fictional company, **Westeros Enterprises**, with employees inspired by Game of Thrones.

Even the Night's Watch needs a reliable internet connection.

The goal is not simply to memorize networking commands, but to understand why problems occur, how to isolate their root causes, and how to communicate and document solutions professionally.

> **Project Status:** This lab is currently in progress. The scenarios below describe planned exercises. Actual findings, incident numbers, screenshots, and verified results will be added as each exercise is completed.

---

## Project Objectives

- Configure a ServiceNow Personal Developer Instance.
- Create a fictional enterprise support environment.
- Configure employees, technicians, and assignment groups.
- Understand incident impact, urgency, and priority.
- Demonstrate the complete IT support ticket lifecycle.
- Establish a healthy network configuration baseline.
- Diagnose common network connectivity failures.
- Troubleshoot DNS, DHCP, IP addressing, and routing.
- Investigate Active Directory connectivity problems.
- Differentiate network failures from permission issues.
- Troubleshoot firewall rules and TCP ports.
- Analyze network traffic using Wireshark.
- Automate basic network diagnostics using PowerShell.
- Escalate incidents beyond Tier 1 support responsibilities.
- Create an incident reporting dashboard.
- Document technical findings and employee communications.

---

## Incidents at a Glance

| Scenario | Reported Problem | Technical Focus | Status |
|---|---|---|---|
| NET-001 | No internet connection | Network adapter | Planned |
| NET-002 | Websites will not load | DNS resolution | Planned |
| NET-003 | Limited network connectivity | DHCP and APIPA | Planned |
| NET-004 | Cannot reach external networks | Default gateway and routing | Planned |
| NET-005 | Cannot locate company domain | Active Directory and DNS | Planned |
| NET-006 | Access denied to shared folder | SMB, NTFS and security groups | Planned |
| NET-007 | Internal application unavailable | Firewall and TCP ports | Planned |
| NET-008 | Department-wide network outage | Incident prioritization and escalation | Planned |

> NET-001 through NET-008 are project scenario identifiers. ServiceNow will generate its own unique incident numbers, which will be recorded during each exercise.

---

## Technologies and Tools

| Technology | Purpose |
|---|---|
| ServiceNow | Incident management and IT service management |
| Microsoft Azure | Cloud-based enterprise infrastructure |
| Windows Server 2022 | Active Directory, DNS and file services |
| Windows 11 | Employee workstation environment |
| Hyper-V or VirtualBox | Local virtual machine troubleshooting |
| Active Directory | User accounts, groups and domain authentication |
| DNS | Hostname and domain name resolution |
| DHCP | Automatic IP address configuration |
| Wireshark | Network packet capture and analysis |
| PowerShell | Network diagnostics and automation |
| Command Prompt | Windows networking commands |
| Windows Defender Firewall | Network traffic filtering |
| Remote Desktop | Remote system administration |
| GitHub | Technical documentation and portfolio presentation |

---

## Table of Contents

- [Lab Environment](#lab-environment)
- [Network Architecture](#network-architecture)
- [Troubleshooting Methodology](#troubleshooting-methodology)
- [Part 1 - ServiceNow Configuration](#part-1---servicenow-configuration)
- [Part 2 - Network Lab Configuration](#part-2---network-lab-configuration)
- [Part 3 - Healthy Network Baseline](#part-3---healthy-network-baseline)
- [Part 4 - Network Troubleshooting Incidents](#part-4---network-troubleshooting-incidents)
- [Part 5 - Wireshark Packet Analysis](#part-5---wireshark-packet-analysis)
- [Part 6 - PowerShell Diagnostics Automation](#part-6---powershell-diagnostics-automation)
- [Part 7 - ServiceNow Reporting](#part-7---servicenow-reporting)
- [Part 8 - Lab Security and Cleanup](#part-8---lab-security-and-cleanup)
- [Essential Networking Commands](#essential-networking-commands)
- [Skills Demonstrated](#skills-demonstrated)
- [Project Completion Checklist](#project-completion-checklist)
- [What I Learned](#what-i-learned)
- [Personal Reflection](#personal-reflection)
- [Related Projects](#related-projects)
- [Additional Resources](#additional-resources)
- [Author](#author)

---

## Lab Environment

### Fictional Organization

| Property | Configuration |
|---|---|
| Company | Westeros Enterprises |
| Industry | Fictional enterprise |
| IT Department | Information Technology |
| Support Team | Westeros IT Service Desk |
| Support Level | Tier 1 |
| Escalation Team | Westeros Network Operations |
| Ticketing Platform | ServiceNow |
| Environment | Personal development and testing lab |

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

### Infrastructure

| System | Operating System | Purpose |
|---|---|---|
| DC-01 | Windows Server 2022 | Active Directory, DNS and file services |
| CLIENT-01 | Windows 11 | Domain-joined employee workstation |
| LOCAL-CLIENT-01 | Windows 11 | Isolated network troubleshooting |
| APP-01 | Lab member server, if required | Internal application and firewall testing |
| ServiceNow PDI | ServiceNow Brazil | Incident management |

The final infrastructure configuration will be documented after deployment.

### Why Use Two Environments?

Azure provides a realistic cloud-based enterprise environment for Active Directory, DNS, file sharing, and application connectivity.

However, disabling a network adapter or changing an IP address on an Azure virtual machine can interrupt Remote Desktop access.

A local virtual machine provides direct console access, allowing network faults to be introduced and repaired without relying on a working remote connection.

---

## Network Architecture

The following diagram represents the proposed lab architecture.

```mermaid
flowchart TB
    USER["Westeros Enterprises Employees"]
    SN["ServiceNow Incident Management"]
    TECH["Tier 1 IT Support Technician"]
    ESC["Network Operations / Tier 2"]

    USER --> SN
    SN --> TECH
    TECH --> ESC

    subgraph AZURE["Microsoft Azure Virtual Network"]
        DC["DC-01<br/>Active Directory / DNS"]
        CLIENT["CLIENT-01<br/>Windows 11"]
        APP["APP-01<br/>Optional Test Application"]
        SHARE["Department File Shares"]

        CLIENT --> DC
        CLIENT --> APP
        DC --> SHARE
    end

    subgraph LOCAL["Local Virtual Lab"]
        VM["LOCAL-CLIENT-01<br/>Windows 11"]
        VNET["Virtual Network / DHCP"]
        VM --> VNET
    end

    TECH --> CLIENT
    TECH --> VM

    WS["Wireshark"]
    PS["PowerShell Diagnostics"]

    VM -. Packet Capture .-> WS
    CLIENT -. Diagnostics .-> PS
    VM -. Diagnostics .-> PS

    classDef blue fill:#0078D4,color:#FFFFFF,stroke:#003366
    classDef navy fill:#003366,color:#FFFFFF,stroke:#0078D4
    classDef green fill:#228B22,color:#FFFFFF,stroke:#176B17

    class SN,TECH navy
    class DC,CLIENT,APP,VM,VNET,SHARE blue
    class WS,PS green
```

---

## Troubleshooting Methodology

Each incident will follow a structured troubleshooting process rather than relying on random changes or guesswork.

```mermaid
flowchart TD
    A["Identify the Reported Problem"]
    B["Determine Scope and Impact"]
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
    E -->|No - Continue Testing| C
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

| Step | Diagnostic Test | What It Determines |
|---|---|---|
| 1 | `Get-NetAdapter` | Whether the network adapter is enabled and connected |
| 2 | `ipconfig /all` | IP address, subnet mask, gateway and DNS configuration |
| 3 | `ping 127.0.0.1` | Whether the local TCP/IP stack responds |
| 4 | Ping the default gateway | Whether the local gateway responds |
| 5 | `ping 8.8.8.8` | Whether an external IP responds to ICMP |
| 6 | `nslookup microsoft.com` | Whether DNS resolution works |
| 7 | `tracert -d 8.8.8.8` | Available routing information |
| 8 | `Test-NetConnection` | Whether a specific TCP service is reachable |

A failed ping does not automatically prove that a network connection is unavailable. Some systems and firewalls block ICMP traffic. Findings must be confirmed using additional diagnostic tests.

### Common Symptoms and Possible Causes

| Symptom | Possible Cause |
|---|---|
| Network adapter disabled | Adapter configuration |
| IP address begins with 169.254 | DHCP failure or unavailable DHCP server |
| External IP reachable but names fail | DNS configuration or service failure |
| Local resources work but external resources fail | Default gateway or routing issue |
| Public websites work but domain resources fail | Incorrect internal DNS configuration |
| Hostname resolves but TCP connection fails | Firewall, routing or unavailable service |
| TCP connection works but access is denied | Authentication or authorization issue |

---

## Part 1 - ServiceNow Configuration

<h3>
  <img src="https://img.shields.io/badge/STEP_01-ACCESS_SERVICENOW_INSTANCE-0078D4?style=for-the-badge&labelColor=003366" alt="Step 1"/>
</h3>

### Objective

Provision a ServiceNow Personal Developer Instance to serve as the incident management platform for the lab.

### Implementation

- Register for the ServiceNow Developer Program.
- Request a Personal Developer Instance.
- Confirm the instance is online.
- Identify the installed ServiceNow release.
- Access the instance using administrator credentials.

### Current Progress

The ServiceNow Personal Developer Instance has been provisioned successfully and is running the Brazil release.

### Screenshot Evidence

<!--
![ServiceNow Personal Developer Instance](images/servicenow/01-servicenow-instance.png)
-->

**Screenshot:** `01-servicenow-instance.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_02-NAVIGATE_SERVICENOW-0078D4?style=for-the-badge&labelColor=003366" alt="Step 2"/>
</h3>

### Objective

Become familiar with the ServiceNow application and locate the modules required for incident management.

### Planned Activities

- Access the main ServiceNow interface.
- Explore the application navigation menu.
- Locate Incident Management.
- Locate Users, Groups, and Companies.
- Identify incident lists and record forms.

<!--
![ServiceNow main interface](images/servicenow/02-servicenow-interface.png)

![ServiceNow application navigator](images/servicenow/03-application-navigator.png)
-->

**Screenshots:**

- `02-servicenow-interface.png`
- `03-application-navigator.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_03-CREATE_WESTEROS_ENTERPRISES-0078D4?style=for-the-badge&labelColor=003366" alt="Step 3"/>
</h3>

### Objective

Create a fictional organization to simulate an enterprise IT support environment.

### Planned Activities

- Create Westeros Enterprises.
- Configure organizational information.
- Create departments where supported.
- Associate employee accounts with the organization.

<!--
![Westeros Enterprises company record](images/servicenow/04-company-created.png)
-->

**Screenshot:** `04-company-created.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_04-CREATE_EMPLOYEE_ACCOUNTS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 4"/>
</h3>

### Objective

Create fictional employees who will submit network-related support incidents.

### Planned Activities

- Create employee user records.
- Assign departments and job titles.
- Associate users with Westeros Enterprises.
- Create an IT support technician account.
- Create a network administrator account.

<!--
![Employee user configuration](images/servicenow/05-employee-user-created.png)

![Westeros Enterprises employee list](images/servicenow/06-employee-list.png)
-->

**Screenshots:**

- `05-employee-user-created.png`
- `06-employee-list.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_05-CONFIGURE_ASSIGNMENT_GROUPS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 5"/>
</h3>

### Objective

Configure support groups responsible for incident ownership and escalation.

### Planned Assignment Groups

| Group | Responsibility |
|---|---|
| Westeros IT Service Desk | Tier 1 troubleshooting and incident intake |
| Westeros Network Operations | Advanced network troubleshooting and escalations |

### Planned Activities

- Create both assignment groups.
- Add the appropriate support technicians.
- Assign the required incident-management roles.
- Use the `itil` role through group membership where appropriate.
- Verify group membership and role assignments.

<!--
![Tier 1 assignment group](images/servicenow/07-service-desk-group.png)

![Network Operations assignment group](images/servicenow/08-network-operations-group.png)

![Support technician role and membership](images/servicenow/09-group-members-and-roles.png)
-->

**Screenshots:**

- `07-service-desk-group.png`
- `08-network-operations-group.png`
- `09-group-members-and-roles.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_06-UNDERSTAND_INCIDENT_MANAGEMENT-0078D4?style=for-the-badge&labelColor=003366" alt="Step 6"/>
</h3>

### Objective

Understand the information required to create, assign, prioritize, investigate, and resolve an incident.

### Incident Fields

| Field | Purpose |
|---|---|
| Number | Unique ServiceNow-generated incident identifier |
| Caller | Employee reporting the problem |
| Category | General type of incident |
| Subcategory | More specific incident classification |
| Short Description | Brief summary of the problem |
| Description | Detailed symptoms and circumstances |
| Impact | Extent of the business disruption |
| Urgency | How quickly the issue requires attention |
| Priority | Calculated or assigned importance |
| Assignment Group | Team responsible for the incident |
| Assigned To | Technician responsible for investigation |
| State | Current stage of the incident |
| Work Notes | Internal technical documentation |
| Additional Comments | Employee-facing communication |
| Resolution Notes | Explanation of the final resolution |

### Example Incident Priority

| Priority | Example |
|---|---|
| P1 - Critical | Organization-wide outage affecting critical services |
| P2 - High | Department-wide network outage |
| P3 - Moderate | Individual employee unable to work |
| P4 - Low | Minor connectivity issue with a workaround |
| P5 - Planning | Nonurgent issue, where supported |

Actual priority values will follow the configured ServiceNow impact and urgency matrix.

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

### Documentation Standards

**Work Notes:** Technical findings, commands executed, diagnostic results, and changes made.

**Additional Comments:** Clear, professional updates intended for the employee.

**Resolution Notes:**

- Symptom
- Root cause
- Implemented solution
- Verification
- Final outcome

<!--
![ServiceNow incident form](images/servicenow/10-incident-form.png)
-->

**Screenshot:** `10-incident-form.png`

---

## Part 2 - Network Lab Configuration

<h3>
  <img src="https://img.shields.io/badge/STEP_07-CONFIGURE_AZURE_NETWORK-0078D4?style=for-the-badge&labelColor=003366" alt="Step 7"/>
</h3>

### Objective

Establish an isolated Azure virtual network for enterprise network troubleshooting.

### Planned Activities

- Create or reuse a dedicated resource group.
- Configure the virtual network and subnet.
- Review network security group settings.
- Restrict remote administration to authorized access.
- Confirm connectivity between lab resources.

<!--
![Azure resource group](images/azure/11-resource-group.png)

![Azure virtual network](images/azure/12-virtual-network.png)
-->

**Screenshots:**

- `11-resource-group.png`
- `12-virtual-network.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_08-CONFIGURE_ENTERPRISE_SYSTEMS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 8"/>
</h3>

### Objective

Establish a Windows domain environment for enterprise connectivity, authentication, and permission troubleshooting.

### Planned Activities

- Deploy or reuse a Windows Server domain controller.
- Configure Active Directory and DNS.
- Deploy a Windows 11 client.
- Configure the client to use the approved domain DNS server.
- Join the workstation to the domain.
- Create a test employee account and security group.
- Verify domain connectivity.

<!--
![Azure virtual machines](images/azure/13-virtual-machines.png)

![Active Directory and DNS configuration](images/azure/14-domain-controller-dns.png)

![Domain-joined Windows workstation](images/azure/15-domain-joined-client.png)
-->

**Screenshots:**

- `13-virtual-machines.png`
- `14-domain-controller-dns.png`
- `15-domain-joined-client.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_09-CONFIGURE_LOCAL_VIRTUAL_MACHINE-0078D4?style=for-the-badge&labelColor=003366" alt="Step 9"/>
</h3>

### Objective

Create a safe environment for simulating network adapter, DHCP, and default gateway failures.

### Planned Activities

- Confirm local virtualization support.
- Configure Hyper-V or VirtualBox.
- Create a Windows 11 virtual machine.
- Configure a working virtual network.
- Verify direct console access.
- Create a checkpoint or snapshot where supported.

<!--
![Local Windows virtual machine](images/local-vm/16-local-virtual-machine.png)

![Virtual network configuration](images/local-vm/17-virtual-network-configuration.png)
-->

**Screenshots:**

- `16-local-virtual-machine.png`
- `17-virtual-network-configuration.png`

---

## Part 3 - Healthy Network Baseline

<h3>
  <img src="https://img.shields.io/badge/STEP_10-ESTABLISH_NETWORK_BASELINE-0078D4?style=for-the-badge&labelColor=003366" alt="Step 10"/>
</h3>

### Objective

Document a healthy network configuration before introducing simulated connectivity failures.

### Command Prompt Diagnostics

```cmd
hostname
ipconfig /all
ping 127.0.0.1
ping 8.8.8.8
nslookup microsoft.com
route print
```

### PowerShell Diagnostics

```powershell
Get-NetAdapter
Get-NetIPConfiguration
Get-DnsClientServerAddress
Test-NetConnection microsoft.com -Port 443
```

### Baseline Configuration

| Configuration | Observed Value |
|---|---|
| Computer Name | Pending |
| Network Adapter | Pending |
| IPv4 Address | Pending |
| Subnet Mask | Pending |
| Default Gateway | Pending |
| DNS Server | Pending |
| DHCP Enabled | Pending |
| DNS Resolution | Pending |
| HTTPS Connectivity | Pending |
| Domain Connectivity | Pending |

Separate baseline values will be recorded for the Azure workstation and local virtual machine.

<!--
![Healthy IP configuration](images/baseline/18-healthy-ip-configuration.png)

![Healthy connectivity and DNS tests](images/baseline/19-healthy-connectivity-tests.png)

![PowerShell network baseline](images/baseline/20-powershell-network-baseline.png)
-->

**Screenshots:**

- `18-healthy-ip-configuration.png`
- `19-healthy-connectivity-tests.png`
- `20-powershell-network-baseline.png`

---

## Part 4 - Network Troubleshooting Incidents

Each scenario will be reproduced within the controlled lab environment and documented in ServiceNow.

The expected root causes and resolutions described below are planned outcomes. Actual results will be recorded after testing.

---

<h3>
  <img src="https://img.shields.io/badge/NET_001-NO_INTERNET_CONNECTION-0078D4?style=for-the-badge&labelColor=003366" alt="NET-001"/>
</h3>

| Incident Information | Details |
|---|---|
| Scenario | NET-001 |
| ServiceNow Incident Number | Pending |
| Caller | Jon Snow |
| Department | Security |
| Category | Network |
| Environment | Local Windows 11 VM |
| Assignment Group | Westeros IT Service Desk |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "I can't access any websites or online applications. Everything was working earlier."

<p>
  <img src="https://img.shields.io/badge/SIMULATED_FAULT-E67E22?style=for-the-badge" alt="Simulated Fault"/>
</p>

Disable the network adapter inside the local virtual machine while retaining direct console access.

<p>
  <img src="https://img.shields.io/badge/DIAGNOSTIC_PROCEDURE-0078D4?style=for-the-badge" alt="Diagnostic Procedure"/>
</p>

- Determine whether one or multiple users are affected.
- Inspect the network connection status.
- Review IP configuration.
- Check the network adapter state.

```cmd
ipconfig /all
```

```powershell
Get-NetAdapter
Get-NetIPConfiguration
```

<p>
  <img src="https://img.shields.io/badge/EXPECTED_ROOT_CAUSE-7952B3?style=for-the-badge" alt="Expected Root Cause"/>
</p>

The network adapter is disabled, preventing the workstation from communicating with the network.

<p>
  <img src="https://img.shields.io/badge/PLANNED_SOLUTION-228B22?style=for-the-badge" alt="Planned Solution"/>
</p>

Re-enable the correct network adapter using Windows settings or authorized PowerShell commands.

```powershell
Get-NetAdapter
Enable-NetAdapter -Name "Ethernet" -Confirm:$false
```

The actual adapter name must be confirmed before executing the command.

<p>
  <img src="https://img.shields.io/badge/VERIFICATION-00897B?style=for-the-badge" alt="Verification"/>
</p>

- Confirm adapter status is Up.
- Verify valid IP configuration.
- Test DNS resolution.
- Test HTTPS connectivity.
- Confirm websites and applications are accessible.

```powershell
Get-NetAdapter
Test-NetConnection microsoft.com -Port 443
```

<p>
  <img src="https://img.shields.io/badge/TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Ticket Documentation"/>
</p>

Record the initial symptoms, diagnostic findings, adapter configuration change, verification results, and employee communication in ServiceNow.

### Screenshot Evidence

<!--
![NET-001 incident created](images/net-001/21-incident-created.png)

![NET-001 connectivity failure](images/net-001/22-connectivity-failure.png)

![NET-001 disabled adapter diagnosis](images/net-001/23-disabled-adapter-diagnosis.png)

![NET-001 adapter restored](images/net-001/24-adapter-restored.png)

![NET-001 connectivity verified](images/net-001/25-connectivity-verified.png)

![NET-001 resolved incident](images/net-001/26-incident-resolved.png)
-->

**Screenshots:**

- `21-incident-created.png`
- `22-connectivity-failure.png`
- `23-disabled-adapter-diagnosis.png`
- `24-adapter-restored.png`
- `25-connectivity-verified.png`
- `26-incident-resolved.png`

---

<h3>
  <img src="https://img.shields.io/badge/NET_002-DNS_RESOLUTION_FAILURE-0078D4?style=for-the-badge&labelColor=003366" alt="NET-002"/>
</h3>

| Incident Information | Details |
|---|---|
| Scenario | NET-002 |
| ServiceNow Incident Number | Pending |
| Caller | Arya Stark |
| Department | Operations |
| Category | Network |
| Environment | Azure Windows 11 VM |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "My computer says I'm connected, but none of the websites I normally use will open."

<p>
  <img src="https://img.shields.io/badge/SIMULATED_FAULT-E67E22?style=for-the-badge" alt="Simulated Fault"/>
</p>

Configure an incorrect DNS server on the lab workstation after establishing a recovery method.

<p>
  <img src="https://img.shields.io/badge/DIAGNOSTIC_PROCEDURE-0078D4?style=for-the-badge" alt="Diagnostic Procedure"/>
</p>

```cmd
ipconfig /all
ping 8.8.8.8
nslookup microsoft.com
ipconfig /displaydns
```

```powershell
Get-DnsClientServerAddress
Test-NetConnection 1.1.1.1 -Port 443
```

Compare IP-based connectivity with hostname resolution.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_ROOT_CAUSE-7952B3?style=for-the-badge" alt="Expected Root Cause"/>
</p>

The workstation is configured to use an unavailable or incorrect DNS server.

<p>
  <img src="https://img.shields.io/badge/PLANNED_SOLUTION-228B22?style=for-the-badge" alt="Planned Solution"/>
</p>

Restore the approved DNS configuration and clear the local DNS resolver cache.

```cmd
ipconfig /flushdns
```

<p>
  <img src="https://img.shields.io/badge/VERIFICATION-00897B?style=for-the-badge" alt="Verification"/>
</p>

```cmd
nslookup microsoft.com
```

```powershell
Test-NetConnection microsoft.com -Port 443
```

Confirm that DNS resolution and website access have been restored.

<p>
  <img src="https://img.shields.io/badge/TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Ticket Documentation"/>
</p>

Document the distinction between working IP connectivity and failed DNS resolution.

<!--
![NET-002 incident created](images/net-002/27-incident-created.png)

![NET-002 DNS failure](images/net-002/28-dns-failure.png)

![NET-002 DNS configuration diagnosis](images/net-002/29-dns-diagnosis.png)

![NET-002 DNS settings restored](images/net-002/30-dns-restored.png)

![NET-002 successful DNS resolution](images/net-002/31-dns-verified.png)

![NET-002 resolved incident](images/net-002/32-incident-resolved.png)
-->

**Screenshots:**

- `27-incident-created.png`
- `28-dns-failure.png`
- `29-dns-diagnosis.png`
- `30-dns-restored.png`
- `31-dns-verified.png`
- `32-incident-resolved.png`

---

<h3>
  <img src="https://img.shields.io/badge/NET_003-DHCP_AND_APIPA_FAILURE-0078D4?style=for-the-badge&labelColor=003366" alt="NET-003"/>
</h3>

| Incident Information | Details |
|---|---|
| Scenario | NET-003 |
| ServiceNow Incident Number | Pending |
| Caller | Samwell Tarly |
| Department | Administration |
| Category | Network |
| Environment | Local Windows 11 VM |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "My computer says I have limited connectivity, and I can't access the internet."

<p>
  <img src="https://img.shields.io/badge/SIMULATED_FAULT-E67E22?style=for-the-badge" alt="Simulated Fault"/>
</p>

Connect the local virtual machine to an isolated virtual network without an available DHCP server.

<p>
  <img src="https://img.shields.io/badge/DIAGNOSTIC_PROCEDURE-0078D4?style=for-the-badge" alt="Diagnostic Procedure"/>
</p>

```cmd
ipconfig /all
ipconfig /release
ipconfig /renew
```

```powershell
Get-NetIPConfiguration
Get-NetAdapter
```

Inspect the workstation for an automatically assigned 169.254.x.x IPv4 address.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_ROOT_CAUSE-7952B3?style=for-the-badge" alt="Expected Root Cause"/>
</p>

The workstation cannot obtain an IPv4 lease from a DHCP server and assigns itself an APIPA link-local address.

APIPA can support limited communication with compatible devices on the same local link, but it does not normally provide routed internet connectivity.

<p>
  <img src="https://img.shields.io/badge/PLANNED_SOLUTION-228B22?style=for-the-badge" alt="Planned Solution"/>
</p>

Reconnect the virtual machine to a network with a functioning DHCP service and renew the IP configuration.

```cmd
ipconfig /renew
ipconfig /all
```

<p>
  <img src="https://img.shields.io/badge/VERIFICATION-00897B?style=for-the-badge" alt="Verification"/>
</p>

- Confirm a valid DHCP-assigned IPv4 address.
- Confirm the correct subnet mask.
- Confirm the default gateway and DNS server.
- Verify external connectivity.

```powershell
Test-NetConnection microsoft.com -Port 443
```

<p>
  <img src="https://img.shields.io/badge/TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Ticket Documentation"/>
</p>

Record the APIPA address, DHCP failure symptoms, corrective action, and newly assigned network configuration.

<!--
![NET-003 incident created](images/net-003/33-incident-created.png)

![NET-003 APIPA address](images/net-003/34-apipa-address.png)

![NET-003 DHCP renewal failure](images/net-003/35-dhcp-renewal-failure.png)

![NET-003 DHCP connectivity restored](images/net-003/36-dhcp-restored.png)

![NET-003 valid IP configuration](images/net-003/37-valid-ip-verified.png)

![NET-003 resolved incident](images/net-003/38-incident-resolved.png)
-->

**Screenshots:**

- `33-incident-created.png`
- `34-apipa-address.png`
- `35-dhcp-renewal-failure.png`
- `36-dhcp-restored.png`
- `37-valid-ip-verified.png`
- `38-incident-resolved.png`

---

<h3>
  <img src="https://img.shields.io/badge/NET_004-DEFAULT_GATEWAY_FAILURE-0078D4?style=for-the-badge&labelColor=003366" alt="NET-004"/>
</h3>

| Incident Information | Details |
|---|---|
| Scenario | NET-004 |
| ServiceNow Incident Number | Pending |
| Caller | Tyrion Lannister |
| Department | Finance |
| Category | Network |
| Environment | Local Windows 11 VM |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "I can access some local resources, but I can't connect to anything outside our network."

<p>
  <img src="https://img.shields.io/badge/SIMULATED_FAULT-E67E22?style=for-the-badge" alt="Simulated Fault"/>
</p>

Configure an incorrect default gateway on the isolated local virtual machine.

<p>
  <img src="https://img.shields.io/badge/DIAGNOSTIC_PROCEDURE-0078D4?style=for-the-badge" alt="Diagnostic Procedure"/>
</p>

```cmd
ipconfig /all
route print
tracert -d 8.8.8.8
```

```powershell
Get-NetRoute -DestinationPrefix "0.0.0.0/0"
Get-NetIPConfiguration
```

Compare the default route and gateway with the healthy baseline.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_ROOT_CAUSE-7952B3?style=for-the-badge" alt="Expected Root Cause"/>
</p>

The workstation is attempting to send traffic outside its local subnet through an incorrect or unavailable gateway.

<p>
  <img src="https://img.shields.io/badge/PLANNED_SOLUTION-228B22?style=for-the-badge" alt="Planned Solution"/>
</p>

Restore the original approved network configuration, including the correct default gateway.

If the baseline uses DHCP, restore automatic IP configuration.

<p>
  <img src="https://img.shields.io/badge/VERIFICATION-00897B?style=for-the-badge" alt="Verification"/>
</p>

```cmd
ipconfig /all
route print
```

```powershell
Test-NetConnection microsoft.com -Port 443
```

Confirm that the default route is correct and external services are reachable.

<p>
  <img src="https://img.shields.io/badge/TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Ticket Documentation"/>
</p>

Document the incorrect gateway, routing evidence, restored configuration, and successful connectivity tests.

<!--
![NET-004 incident created](images/net-004/39-incident-created.png)

![NET-004 incorrect gateway](images/net-004/40-incorrect-gateway.png)

![NET-004 routing diagnosis](images/net-004/41-routing-diagnosis.png)

![NET-004 gateway restored](images/net-004/42-gateway-restored.png)

![NET-004 connectivity verified](images/net-004/43-routing-verified.png)

![NET-004 resolved incident](images/net-004/44-incident-resolved.png)
-->

**Screenshots:**

- `39-incident-created.png`
- `40-incorrect-gateway.png`
- `41-routing-diagnosis.png`
- `42-gateway-restored.png`
- `43-routing-verified.png`
- `44-incident-resolved.png`

---

<h3>
  <img src="https://img.shields.io/badge/NET_005-ACTIVE_DIRECTORY_CONNECTIVITY-0078D4?style=for-the-badge&labelColor=003366" alt="NET-005"/>
</h3>

| Incident Information | Details |
|---|---|
| Scenario | NET-005 |
| ServiceNow Incident Number | Pending |
| Caller | Sansa Stark |
| Department | Human Resources |
| Category | Network / Authentication |
| Environment | Azure domain environment |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "I can access public websites, but I can't connect to company resources."

<p>
  <img src="https://img.shields.io/badge/SIMULATED_FAULT-E67E22?style=for-the-badge" alt="Simulated Fault"/>
</p>

Configure the domain-joined workstation to use public DNS instead of the approved internal Active Directory DNS server.

<p>
  <img src="https://img.shields.io/badge/DIAGNOSTIC_PROCEDURE-0078D4?style=for-the-badge" alt="Diagnostic Procedure"/>
</p>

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

<p>
  <img src="https://img.shields.io/badge/EXPECTED_ROOT_CAUSE-7952B3?style=for-the-badge" alt="Expected Root Cause"/>
</p>

The workstation is using a public DNS server that cannot resolve the private Active Directory domain records required for domain controller discovery.

<p>
  <img src="https://img.shields.io/badge/PLANNED_SOLUTION-228B22?style=for-the-badge" alt="Planned Solution"/>
</p>

Restore the approved internal DNS server and refresh the DNS cache.

```cmd
ipconfig /flushdns
nltest /dsgetdc:%USERDNSDOMAIN%
gpupdate /force
```

<p>
  <img src="https://img.shields.io/badge/VERIFICATION-00897B?style=for-the-badge" alt="Verification"/>
</p>

- Verify internal DNS resolution.
- Confirm domain controller discovery.
- Verify the computer's domain secure channel.
- Confirm access to authorized domain resources.

```powershell
Test-ComputerSecureChannel -Verbose
```

A cached Windows sign-in alone will not be treated as proof of restored domain connectivity.

<p>
  <img src="https://img.shields.io/badge/TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Ticket Documentation"/>
</p>

Record how incorrect DNS configuration affected domain discovery and access to enterprise resources.

<!--
![NET-005 incident created](images/net-005/45-incident-created.png)

![NET-005 domain connectivity failure](images/net-005/46-domain-connectivity-failure.png)

![NET-005 incorrect domain DNS](images/net-005/47-domain-dns-diagnosis.png)

![NET-005 internal DNS restored](images/net-005/48-domain-dns-restored.png)

![NET-005 domain connectivity verified](images/net-005/49-domain-connectivity-verified.png)

![NET-005 resolved incident](images/net-005/50-incident-resolved.png)
-->

**Screenshots:**

- `45-incident-created.png`
- `46-domain-connectivity-failure.png`
- `47-domain-dns-diagnosis.png`
- `48-domain-dns-restored.png`
- `49-domain-connectivity-verified.png`
- `50-incident-resolved.png`

---

<h3>
  <img src="https://img.shields.io/badge/NET_006-SHARED_FOLDER_ACCESS_DENIED-0078D4?style=for-the-badge&labelColor=003366" alt="NET-006"/>
</h3>

| Incident Information | Details |
|---|---|
| Scenario | NET-006 |
| ServiceNow Incident Number | Pending |
| Caller | Sansa Stark |
| Department | Human Resources |
| Category | Network / Access Management |
| Environment | Azure domain environment |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "I can connect to the company network, but I receive an Access Denied message when opening the HR shared folder."

<p>
  <img src="https://img.shields.io/badge/SIMULATED_FAULT-E67E22?style=for-the-badge" alt="Simulated Fault"/>
</p>

Remove the test employee from the authorized HR security group that grants access to the lab file share.

Refresh the employee's sign-in session before testing.

<p>
  <img src="https://img.shields.io/badge/DIAGNOSTIC_PROCEDURE-0078D4?style=for-the-badge" alt="Diagnostic Procedure"/>
</p>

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
- SMB port connectivity.
- Active Directory security group membership.
- Share permissions.
- NTFS permissions.
- Effective user access.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_ROOT_CAUSE-7952B3?style=for-the-badge" alt="Expected Root Cause"/>
</p>

Network connectivity is functioning, but the employee lacks the required authorization to access the shared folder.

<p>
  <img src="https://img.shields.io/badge/PLANNED_SOLUTION-228B22?style=for-the-badge" alt="Planned Solution"/>
</p>

Confirm that the employee is authorized to access the HR folder.

Restore the appropriate security group membership without granting unnecessary permissions.

Have the employee sign out and sign back in to refresh the security token.

<p>
  <img src="https://img.shields.io/badge/VERIFICATION-00897B?style=for-the-badge" alt="Verification"/>
</p>

```cmd
whoami /groups
```

- Confirm the authorized HR group is present.
- Confirm the employee can open the HR folder.
- Confirm access matches the intended permission level.
- Confirm unauthorized users remain restricted.

<p>
  <img src="https://img.shields.io/badge/TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Ticket Documentation"/>
</p>

Document why the incident was an authorization problem rather than a network connectivity failure.

<!--
![NET-006 incident created](images/net-006/51-incident-created.png)

![NET-006 access denied](images/net-006/52-access-denied.png)

![NET-006 network and permission diagnosis](images/net-006/53-permission-diagnosis.png)

![NET-006 authorized group membership restored](images/net-006/54-group-membership-restored.png)

![NET-006 shared folder access verified](images/net-006/55-folder-access-verified.png)

![NET-006 resolved incident](images/net-006/56-incident-resolved.png)
-->

**Screenshots:**

- `51-incident-created.png`
- `52-access-denied.png`
- `53-permission-diagnosis.png`
- `54-group-membership-restored.png`
- `55-folder-access-verified.png`
- `56-incident-resolved.png`

---

<h3>
  <img src="https://img.shields.io/badge/NET_007-FIREWALL_AND_TCP_PORT_FAILURE-0078D4?style=for-the-badge&labelColor=003366" alt="NET-007"/>
</h3>

| Incident Information | Details |
|---|---|
| Scenario | NET-007 |
| ServiceNow Incident Number | Pending |
| Caller | Jon Snow |
| Department | Security |
| Category | Network / Application |
| Environment | Isolated lab application service |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "The company network is working, but the internal web application won't load."

<p>
  <img src="https://img.shields.io/badge/SIMULATED_FAULT-E67E22?style=for-the-badge" alt="Simulated Fault"/>
</p>

Establish a working internal test application on TCP port 8080.

Create a narrowly scoped lab firewall rule that blocks access to that specific service.

<p>
  <img src="https://img.shields.io/badge/DIAGNOSTIC_PROCEDURE-0078D4?style=for-the-badge" alt="Diagnostic Procedure"/>
</p>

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

Determine whether the application is running, the hostname resolves, and the relevant TCP port is reachable.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_ROOT_CAUSE-7952B3?style=for-the-badge" alt="Expected Root Cause"/>
</p>

A specific firewall rule is blocking network traffic to the internal application.

<p>
  <img src="https://img.shields.io/badge/PLANNED_SOLUTION-228B22?style=for-the-badge" alt="Planned Solution"/>
</p>

Remove or disable only the intentionally created lab blocking rule after confirming the appropriate authorization.

Do not disable Windows Defender Firewall or expose the application publicly.

<p>
  <img src="https://img.shields.io/badge/VERIFICATION-00897B?style=for-the-badge" alt="Verification"/>
</p>

```powershell
Test-NetConnection APP-01 -Port 8080
```

Expected result:

```text
TcpTestSucceeded : True
```

Confirm the internal application loads and the firewall remains enabled.

<p>
  <img src="https://img.shields.io/badge/TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Ticket Documentation"/>
</p>

Record the failed port test, service status, identified firewall rule, authorized remediation, and successful application access.

<!--
![NET-007 incident created](images/net-007/57-incident-created.png)

![NET-007 application unavailable](images/net-007/58-application-unavailable.png)

![NET-007 TCP port and firewall diagnosis](images/net-007/59-firewall-diagnosis.png)

![NET-007 firewall rule corrected](images/net-007/60-firewall-rule-corrected.png)

![NET-007 application connectivity verified](images/net-007/61-application-verified.png)

![NET-007 resolved incident](images/net-007/62-incident-resolved.png)
-->

**Screenshots:**

- `57-incident-created.png`
- `58-application-unavailable.png`
- `59-firewall-diagnosis.png`
- `60-firewall-rule-corrected.png`
- `61-application-verified.png`
- `62-incident-resolved.png`

---

<h3>
  <img src="https://img.shields.io/badge/NET_008-NETWORK_OUTAGE_AND_ESCALATION-0078D4?style=for-the-badge&labelColor=003366" alt="NET-008"/>
</h3>

| Incident Information | Details |
|---|---|
| Scenario | NET-008 |
| ServiceNow Incident Number | Pending |
| Caller | Tyrion Lannister |
| Department | Finance |
| Category | Network |
| Environment | Simulated departmental outage |
| Initial Assignment | Westeros IT Service Desk |
| Escalation Group | Westeros Network Operations |
| Status | Planned |

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

> "Several employees in the Finance department have lost access to network resources and cannot complete their work."

<p>
  <img src="https://img.shields.io/badge/SIMULATED_FAULT-E67E22?style=for-the-badge" alt="Simulated Fault"/>
</p>

Simulate a shared network service interruption affecting multiple fictional employees.

Where only one test workstation is available, the additional employee reports will be explicitly identified as simulated.

<p>
  <img src="https://img.shields.io/badge/DIAGNOSTIC_PROCEDURE-0078D4?style=for-the-badge" alt="Diagnostic Procedure"/>
</p>

- Identify the number of affected employees.
- Determine whether the issue is department-wide.
- Establish business impact and urgency.
- Compare affected and unaffected resources.
- Review available network configuration.
- Perform authorized connectivity tests.
- Check for related incidents.
- Determine whether remediation exceeds Tier 1 authority.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_FINDINGS-7952B3?style=for-the-badge" alt="Expected Findings"/>
</p>

The reported symptoms suggest a shared infrastructure problem rather than an isolated workstation issue.

The root cause will remain unconfirmed until supported by diagnostic evidence.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_PROCEDURE-7952B3?style=for-the-badge" alt="Escalation Procedure"/>
</p>

- Set impact and urgency according to the simulated business disruption.
- Document the resulting incident priority.
- Record all diagnostic findings.
- Notify affected employees.
- Reassign the incident to Westeros Network Operations.
- Provide a clear technical handoff.
- Avoid unauthorized infrastructure changes.

### Example Escalation Notes

> Multiple Finance employees have reported loss of access to network resources. Initial Tier 1 diagnostics have been performed and documented. The issue appears to involve a shared network service and requires further investigation by Network Operations. Escalating with available findings and business impact information.

### Example Employee Communication

> Hi Tyrion, we have identified that this issue may be affecting multiple employees in your department. Our Network Operations team will investigate further. I will provide an update as soon as additional information becomes available.

<p>
  <img src="https://img.shields.io/badge/VERIFICATION-00897B?style=for-the-badge" alt="Verification"/>
</p>

Verify that:

- The incident is assigned to the correct escalation group.
- Impact, urgency, and priority are documented.
- Diagnostic findings are available in the work notes.
- The employee has received an appropriate update.
- Incident ownership has been transferred successfully.

If a Tier 2 resolution is simulated, document it separately and verify service restoration before resolving the incident.

<p>
  <img src="https://img.shields.io/badge/TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Ticket Documentation"/>
</p>

Document the escalation process without claiming that Tier 1 independently resolved the infrastructure failure.

<!--
![NET-008 incident created](images/net-008/63-incident-created.png)

![NET-008 impact urgency and priority](images/net-008/64-incident-priority.png)

![NET-008 technical investigation notes](images/net-008/65-technical-work-notes.png)

![NET-008 employee communication](images/net-008/66-employee-communication.png)

![NET-008 escalation to Network Operations](images/net-008/67-network-operations-escalation.png)

![NET-008 escalation verified](images/net-008/68-escalation-verified.png)
-->

**Screenshots:**

- `63-incident-created.png`
- `64-incident-priority.png`
- `65-technical-work-notes.png`
- `66-employee-communication.png`
- `67-network-operations-escalation.png`
- `68-escalation-verified.png`

---

## Part 5 - Wireshark Packet Analysis

<h3>
  <img src="https://img.shields.io/badge/STEP_11-CONFIGURE_WIRESHARK-0078D4?style=for-the-badge&labelColor=003366" alt="Step 11"/>
</h3>

### Objective

Install Wireshark and understand how network traffic can be captured and analyzed.

### Planned Activities

- Install Wireshark from its official website.
- Install the required packet capture components.
- Identify the correct lab network interface.
- Start and stop a packet capture.
- Understand source and destination addresses.
- Understand protocols and display filters.

<!--
![Wireshark interface](images/wireshark/69-wireshark-interface.png)
-->

**Screenshot:** `69-wireshark-interface.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_12-ANALYZE_ICMP_TRAFFIC-0078D4?style=for-the-badge&labelColor=003366" alt="Step 12"/>
</h3>

### Objective

Understand how ICMP echo requests and replies are used to test network reachability.

### Diagnostic Command

```cmd
ping 8.8.8.8
```

### Wireshark Display Filter

```text
icmp
```

### Expected Observations

- ICMP Echo Request.
- ICMP Echo Reply, if permitted.
- Source and destination IP addresses.
- Request and response timing.

<!--
![Wireshark ICMP packet capture](images/wireshark/70-icmp-packet-capture.png)
-->

**Screenshot:** `70-icmp-packet-capture.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_13-ANALYZE_DNS_TRAFFIC-0078D4?style=for-the-badge&labelColor=003366" alt="Step 13"/>
</h3>

### Objective

Observe how a workstation requests an IP address associated with a hostname.

### Diagnostic Commands

```cmd
ipconfig /flushdns
nslookup microsoft.com
```

### Wireshark Display Filter

```text
dns
```

### Expected Observations

- DNS query.
- DNS response.
- Requested hostname.
- Returned DNS records.
- DNS server address.

<!--
![Wireshark DNS query and response](images/wireshark/71-dns-packet-capture.png)
-->

**Screenshot:** `71-dns-packet-capture.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_14-ANALYZE_DHCP_TRAFFIC-0078D4?style=for-the-badge&labelColor=003366" alt="Step 14"/>
</h3>

### Objective

Observe how a workstation obtains its network configuration from a DHCP server.

### Diagnostic Commands

Run only inside the local virtual machine with console access.

```cmd
ipconfig /release
ipconfig /renew
```

### Wireshark Display Filter

```text
dhcp
```

### DHCP DORA Process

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

A complete DORA exchange will be captured where possible. Lease renewal may produce a shorter exchange.

<!--
![Wireshark DHCP packet capture](images/wireshark/72-dhcp-packet-capture.png)
-->

**Screenshot:** `72-dhcp-packet-capture.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_15-ANALYZE_TCP_HANDSHAKE-0078D4?style=for-the-badge&labelColor=003366" alt="Step 15"/>
</h3>

### Objective

Understand how TCP establishes a connection between a client and server.

### Diagnostic Command

```powershell
Test-NetConnection microsoft.com -Port 443
```

### Wireshark Display Filter

```text
tcp.port == 443
```

### TCP Three-Way Handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: SYN
    S->>C: SYN-ACK
    C->>S: ACK
```

### Expected Observations

- SYN packet.
- SYN-ACK packet.
- ACK packet.
- Source and destination ports.
- Established TCP connection.

<!--
![Wireshark TCP three-way handshake](images/wireshark/73-tcp-handshake.png)
-->

**Screenshot:** `73-tcp-handshake.png`

---

## Part 6 - PowerShell Diagnostics Automation

<h3>
  <img src="https://img.shields.io/badge/STEP_16-CREATE_NETWORK_DIAGNOSTICS_SCRIPT-0078D4?style=for-the-badge&labelColor=003366" alt="Step 16"/>
</h3>

### Objective

Develop a reusable PowerShell script that collects network diagnostic information and generates a report for troubleshooting and ticket documentation.

### Planned Script

`Network-Diagnostics.ps1`

The script will be stored in the `scripts` directory after development and testing.

### Planned Functionality

- Record the date and time.
- Identify the computer name.
- Collect network adapter information.
- Collect IP configuration.
- Identify DNS server addresses.
- Review default routes.
- Test DNS resolution.
- Test TCP port connectivity.
- Record diagnostic errors.
- Export results to a text report.

### Safety Considerations

The script will be diagnostic only.

It will not:

- Modify network settings.
- Disable network adapters.
- Change firewall rules.
- Modify DNS configuration.
- Reset passwords.
- Collect authentication credentials.

The initial script may be developed with AI assistance. I will review, execute, test, and explain its functionality before describing it as a completed automation exercise.

<!--
![PowerShell network diagnostics script](images/powershell/74-network-diagnostics-script.png)
-->

**Screenshot:** `74-network-diagnostics-script.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_17-TEST_AND_VALIDATE_AUTOMATION-0078D4?style=for-the-badge&labelColor=003366" alt="Step 17"/>
</h3>

### Objective

Validate the diagnostic script against both healthy and faulty network configurations.

### Planned Tests

| Test | Expected Outcome | Actual Result |
|---|---|---|
| Healthy network | Successful diagnostic checks | Pending |
| Disabled adapter | Adapter failure identified | Pending |
| Incorrect DNS | DNS resolution failure identified | Pending |
| Unreachable TCP service | Failed port connectivity identified | Pending |
| Report generation | Diagnostic report created | Pending |

<!--
![PowerShell diagnostic script execution](images/powershell/75-script-execution.png)

![Generated network diagnostics report](images/powershell/76-diagnostics-report.png)
-->

**Screenshots:**

- `75-script-execution.png`
- `76-diagnostics-report.png`

---

## Part 7 - ServiceNow Reporting

<h3>
  <img src="https://img.shields.io/badge/STEP_18-CREATE_INCIDENT_REPORTS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 18"/>
</h3>

### Objective

Use ServiceNow reporting capabilities to visualize and review incident management activity.

### Planned Reports

| Report | Purpose |
|---|---|
| Incidents by Category | Identify common support issues |
| Incidents by Priority | Understand business impact |
| Incidents by State | Monitor incident progress |
| Incidents by Assignment Group | Review workload distribution |
| Resolved and Escalated Incidents | Review support outcomes |

Reports will be filtered to the incidents created for Westeros Enterprises to avoid including unrelated ServiceNow demonstration records.

The final reporting method will depend on the features available in the Personal Developer Instance.

<!--
![ServiceNow incident reporting](images/reporting/77-incident-report.png)
-->

**Screenshot:** `77-incident-report.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_19-CREATE_INCIDENT_DASHBOARD-0078D4?style=for-the-badge&labelColor=003366" alt="Step 19"/>
</h3>

### Objective

Create a centralized view of the lab's incident management activity.

### Planned Dashboard

- Total lab incidents.
- Incidents by priority.
- Incidents by category.
- Resolved incidents.
- Escalated incidents.
- Incident assignment groups.

<!--
![ServiceNow incident management dashboard](images/reporting/78-incident-dashboard.png)
-->

**Screenshot:** `78-incident-dashboard.png`

---

<h3>
  <img src="https://img.shields.io/badge/STEP_20-FINAL_INCIDENT_REVIEW-0078D4?style=for-the-badge&labelColor=003366" alt="Step 20"/>
</h3>

### Objective

Review all project incidents and verify that each has been documented, resolved, closed, or escalated appropriately.

### Final Incident Summary

| Scenario | ServiceNow Number | Root Cause | Final Status |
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
![Final ServiceNow incident list](images/reporting/79-final-incident-review.png)
-->

**Screenshot:** `79-final-incident-review.png`

---

## Part 8 - Lab Security and Cleanup

<h3>
  <img src="https://img.shields.io/badge/STEP_21-SECURITY_AND_RESOURCE_CLEANUP-0078D4?style=for-the-badge&labelColor=003366" alt="Step 21"/>
</h3>

### Objective

Apply responsible security practices and remove unnecessary resources after completing the project.

### Security Practices

- Perform all testing within authorized personal lab environments.
- Use fictional employee accounts.
- Protect passwords and authentication credentials.
- Avoid exposing API tokens or access keys.
- Apply the principle of least privilege.
- Avoid unnecessary administrative access.
- Never disable an entire firewall to resolve a specific connectivity issue.
- Maintain a recovery method before modifying network settings.
- Capture only authorized lab network traffic.
- Avoid publishing packet captures containing sensitive information.

### Cleanup Activities

- Restore modified network settings.
- Remove temporary firewall rules.
- Remove unnecessary test applications.
- Deallocate Azure virtual machines when not in use.
- Review Azure costs and remaining resources.
- Export or preserve required documentation.
- Delete dedicated lab resources when no longer needed.
- Release the ServiceNow instance after preserving project evidence.

Azure virtual machine deallocation stops compute charges, but storage, public IP addresses, and other resources may continue to incur costs.

<!--
![Azure resource cleanup](images/cleanup/80-resource-cleanup.png)
-->

**Screenshot:** `80-resource-cleanup.png`

---

## Essential Networking Commands

### Command Prompt

| Command | Purpose |
|---|---|
| `hostname` | Display the computer name |
| `ipconfig` | Display basic IP configuration |
| `ipconfig /all` | Display detailed network configuration |
| `ipconfig /release` | Release DHCP-assigned IP configuration |
| `ipconfig /renew` | Request or renew DHCP configuration |
| `ipconfig /flushdns` | Clear the local DNS resolver cache |
| `ipconfig /displaydns` | Display cached DNS records |
| `ping 127.0.0.1` | Test local TCP/IP response |
| `ping 8.8.8.8` | Test external ICMP reachability |
| `nslookup microsoft.com` | Test DNS resolution |
| `tracert -d 8.8.8.8` | Trace available routing hops |
| `route print` | Display the routing table |
| `arp -a` | Display cached IP-to-MAC mappings |
| `netstat -ano` | Display connections, listening ports and process IDs |
| `net use` | Display network connections |
| `whoami` | Display the current user |
| `whoami /groups` | Display security group membership |
| `gpupdate /force` | Refresh Group Policy |
| `gpresult /r` | Display applied Group Policy information |
| `nltest /dsgetdc:DOMAIN` | Locate a domain controller |

### PowerShell

| Command | Purpose |
|---|---|
| `Get-NetAdapter` | Display network adapter information |
| `Get-NetIPConfiguration` | Display IP configuration |
| `Get-NetIPAddress` | Display assigned IP addresses |
| `Get-DnsClientServerAddress` | Display DNS server configuration |
| `Resolve-DnsName` | Perform DNS queries |
| `Get-NetRoute` | Display network routes |
| `Test-NetConnection` | Test network and TCP connectivity |
| `Get-NetTCPConnection` | Display TCP connections |
| `Get-NetFirewallRule` | Inspect firewall rules |
| `Test-ComputerSecureChannel` | Test a domain member's secure channel |
| `Enable-NetAdapter` | Enable a network adapter with authorization |
| `Get-Date` | Record diagnostic timestamps |

Commands that modify system settings or interrupt connectivity will only be executed in the appropriate authorized lab environment.

---

## Common Network Ports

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

---

## Incident Documentation Template

The following template will be used to maintain consistent technical documentation.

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

Escalation Details, if applicable:

Resolution Notes:

Final Incident State:
```

---

## Skills Demonstrated

The following skills are targeted by this project and will be supported by practical evidence as the lab progresses.

### IT Support and ServiceNow

- Incident creation and classification.
- Ticket assignment and ownership.
- Impact, urgency, and priority assessment.
- Incident lifecycle management.
- Internal work notes.
- Employee-facing communication.
- Technical escalation.
- Incident resolution and verification.
- Incident reporting and dashboards.

### Networking

- TCP/IP fundamentals.
- IPv4 addressing and subnet configuration.
- Network adapter troubleshooting.
- DNS resolution.
- DHCP and APIPA.
- Default gateways and routing.
- TCP port connectivity.
- SMB connectivity.
- Firewall troubleshooting.
- Network baseline documentation.

### Identity and Access Management

- Active Directory connectivity.
- Domain controller discovery.
- Domain DNS configuration.
- Security group membership.
- Share and NTFS permissions.
- Authentication versus authorization.
- Least privilege.

### Packet Analysis

- Wireshark packet capture.
- ICMP traffic analysis.
- DNS query and response analysis.
- DHCP message analysis.
- TCP three-way handshake analysis.

### Automation

- PowerShell diagnostic commands.
- Read-only diagnostic scripting.
- Automated report generation.
- Script testing and validation.

---

## Project Completion Checklist

### ServiceNow Configuration

- [x] Provision ServiceNow Personal Developer Instance
- [ ] Navigate ServiceNow interface
- [ ] Create Westeros Enterprises
- [ ] Create employee accounts
- [ ] Create IT support technician account
- [ ] Configure assignment groups
- [ ] Configure and verify appropriate roles
- [ ] Review incident management fields and lifecycle

### Network Environment

- [ ] Configure Azure virtual network
- [ ] Configure Windows Server and Active Directory
- [ ] Configure domain-joined Windows workstation
- [ ] Configure local Windows virtual machine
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

- [ ] Install and configure Wireshark
- [ ] Analyze ICMP traffic
- [ ] Analyze DNS traffic
- [ ] Analyze DHCP traffic
- [ ] Analyze TCP handshake
- [ ] Create PowerShell diagnostics script
- [ ] Test and validate automation
- [ ] Generate diagnostic report

### Reporting and Completion

- [ ] Create ServiceNow incident reports
- [ ] Create incident dashboard
- [ ] Review final incident states
- [ ] Verify screenshot documentation
- [ ] Complete personal reflection
- [ ] Perform resource cleanup

---

## What I Learned

This section will be updated throughout the project with actual technical findings, troubleshooting challenges, mistakes, and lessons learned.

Topics for reflection include:

- How to distinguish network connectivity problems from DNS failures.
- Why establishing a healthy baseline improves troubleshooting.
- How DHCP and default gateways affect connectivity.
- Why Active Directory depends on properly configured DNS.
- How to differentiate network failures from access permission issues.
- How packet captures support technical investigations.
- When an incident should be escalated rather than independently resolved.
- How ServiceNow supports enterprise incident management.

---

## Personal Reflection

I chose this project because network connectivity is one of the fundamental responsibilities of an IT support technician. I wanted to move beyond learning individual commands and understand how they are used together when troubleshooting real problems.

My previous projects introduced me to ticketing systems, Active Directory, Azure, and Microsoft Entra ID. This project brings those skills together while introducing ServiceNow, packet analysis, and PowerShell automation.

My goal is to become more comfortable investigating unfamiliar technical problems, communicating with employees, and documenting solutions in a way that another technician can understand and follow.

I will update this reflection after completing the practical exercises to describe what challenged me, what I learned, and where I improved.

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
| Microsoft PowerShell | [PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/) |
| Windows Networking Commands | [Windows Commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands) |
| Wireshark | [Wireshark Official Website](https://www.wireshark.org/) |
| Wireshark User Guide | [Wireshark Documentation](https://www.wireshark.org/docs/wsug_html_chunked/) |

---

## Author

### David Peralta

**IT Support | Help Desk | Active Directory | Microsoft Entra ID | Azure | DNS & Networking**

I am an aspiring IT support professional developing practical experience in enterprise IT infrastructure, identity management, network troubleshooting, and technical support through hands-on projects.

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
