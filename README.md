<h1 align="center">
Network Troubleshooting & ServiceNow Incident Lab
</h1>

<h3 align="center">
Help Desk | Network Diagnostics | Incident Documentation
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/ServiceNow-ITSM-003366?style=for-the-badge" alt="ServiceNow"/>
  <img src="https://img.shields.io/badge/Microsoft-Azure-0078D4?style=for-the-badge" alt="Microsoft Azure"/>
  <img src="https://img.shields.io/badge/Windows-11-0078D4?style=for-the-badge" alt="Windows 11"/>
  <img src="https://img.shields.io/badge/Windows-Server-003366?style=for-the-badge" alt="Windows Server"/>
  <img src="https://img.shields.io/badge/PowerShell-Diagnostics-003366?style=for-the-badge" alt="PowerShell"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project_Status-In_Progress-E67E22?style=for-the-badge" alt="Project status"/>
</p>

---

## Overview

This lab simulates the network tickets a help desk technician sees every day. Each problem is logged in **ServiceNow**, investigated with Windows networking tools, fixed, verified, and documented in the ticket.

The company is fictional (Westeros Enterprises, the same one from my [Microsoft Entra ID lab](https://github.com/DavidDanielz/Entra-ID-User-Support-Lab)), and I create every fault myself in my own lab. The goal is not to memorize commands. It is to read the symptoms, test in a logical order, find the root cause, fix only what is broken, and prove it is fixed.

---

## Results at a Glance

| Ticket | Problem | Skill Area | Status |
|---|---|---|---|
| NET-001 | No internet connection | Network adapter | Planned |
| NET-002 | Websites will not open by name | DNS | Planned |
| NET-003 | Computer has a 169.254 address | DHCP | Planned |
| NET-004 | Cannot reach anything outside the local network | Default gateway | Planned |
| NET-005 | Cannot find the company domain | DNS and Active Directory | Planned |
| NET-006 | Access denied to a shared folder | Permissions and SMB | Planned |
| NET-007 | Internal web app will not load | Firewall and TCP ports | Planned |

---

## Lab Environment

| Where | What | Used For |
|---|---|---|
| ServiceNow Developer Instance | Ticketing | Logging, investigating, and resolving incidents |
| Microsoft Azure | DC-01 (Windows Server, Active Directory and DNS) and CLIENT-01 (Windows 11) | DNS, domain, shared folder, and firewall incidents |
| My Windows PC | Local Windows 11 VM ([Hyper-V / VirtualBox]) | Adapter, DHCP, and gateway incidents |

**Why two environments?** Azure assigns IP addresses and gateways to its VMs, and breaking them can lock me out of remote access. A local VM with a console window is a safe place to break and fix the network card, DHCP, and gateway.

```mermaid
flowchart LR
    SN[ServiceNow tickets]
    T[Technician]
    subgraph Azure["Azure virtual network"]
        DC[DC-01 AD and DNS]
        CL[CLIENT-01 Windows 11]
    end
    L[Local Windows 11 VM]

    SN --- T
    T --> CL
    T --> L
    DC --- CL
```

---

## My Troubleshooting Ladder

For most network tickets I test from the inside out. The first step that fails shows where the problem is.

```cmd
ipconfig /all                      Do I have an IP address, gateway, and DNS server?
ping 127.0.0.1                     Is networking working on this computer?
ping <default gateway>             Can I reach my local network?
ping 8.8.8.8                       Can I reach the internet by IP address?
nslookup microsoft.com             Does name resolution (DNS) work?
Test-NetConnection <host> -Port <port>    Is one specific service reachable?
```

| What I See | Likely Cause |
|---|---|
| Adapter shows Disabled or Disconnected | Adapter off or cable and virtual switch problem |
| IP address starts with 169.254 | No DHCP server answered |
| Ping by IP works, but names fail | DNS problem |
| Cannot reach anything outside the local network | Wrong or missing default gateway |
| Internet works, but the company domain is not found | Client is not using the domain DNS server |
| Port test fails, but the name resolves | Firewall or the service is not running |
| Port test works, but access is denied | Permissions, not the network |

---

## Part 1: ServiceNow Setup

<h3>
<img src="https://img.shields.io/badge/STEP_1-ACCESS_SERVICENOW-0078D4?style=for-the-badge&labelColor=003366" alt="Step 1"/>
</h3>

Requested a ServiceNow Personal Developer Instance and signed in as the administrator.

<!-- ![ServiceNow instance](images/servicenow/01-instance.png) -->

---

<h3>
<img src="https://img.shields.io/badge/STEP_2-COMPANY_USERS_AND_SUPPORT_GROUP-0078D4?style=for-the-badge&labelColor=003366" alt="Step 2"/>
</h3>

Created the company, its employees, and the IT support group.

| Employee | Department | Role |
|---|---|---|
| Jon Snow | Security | Security Analyst |
| Arya Stark | Operations | Operations Specialist |
| Tyrion Lannister | Finance | Financial Analyst |
| Sansa Stark | Human Resources | HR Manager |
| Samwell Tarly | Administration | Administrative Assistant |
| David Peralta | Information Technology | IT Support Technician |

**Assignment group:** Westeros IT Service Desk (Tier 1). The `itil` role is given through group membership, so only support staff can work incidents (least privilege).

<!-- ![Employees in ServiceNow](images/servicenow/02-users.png) -->
<!-- ![IT Service Desk group and itil role](images/servicenow/03-assignment-group.png) -->

---

<h3>
<img src="https://img.shields.io/badge/STEP_3-HOW_I_DOCUMENT_TICKETS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 3"/>
</h3>

Every ticket follows the same rules:

- **Work notes** hold my technical findings (internal).
- **Additional comments** are plain-language updates to the employee.
- **Resolution notes** use this format:

> - **Symptom:** What the user reported.
> - **Cause:** What I found.
> - **Fix:** What I changed.
> - **Verified:** How I confirmed it works.

---

## Part 2: Network Baseline

<h3>
<img src="https://img.shields.io/badge/STEP_4-RECORD_A_WORKING_BASELINE-0078D4?style=for-the-badge&labelColor=003366" alt="Step 4"/>
</h3>

Before breaking anything, I recorded what a healthy computer looks like, so I can compare it with a broken one.

```cmd
ipconfig /all
ping 8.8.8.8
nslookup microsoft.com
route print
```

```powershell
Get-NetAdapter
Test-NetConnection microsoft.com -Port 443
```

<!-- ![Working baseline](images/baseline/04-working-baseline.png) -->

---

## Part 3: Incidents

Each incident follows the same pattern: reported problem, simulated fault, diagnosis, root cause, fix, verification.

<h3>
<img src="https://img.shields.io/badge/NET_001-NO_INTERNET_CONNECTION-0078D4?style=for-the-badge&labelColor=003366" alt="NET-001"/>
</h3>

| | |
|---|---|
| **Caller** | Jon Snow (Security) |
| **Tested on** | Local Windows 11 VM |

**Reported problem:** "I can't open any websites or apps."

**Simulated fault:** Network adapter disabled.

**Diagnosis:**

```powershell
ipconfig /all
Get-NetAdapter
```

**Root cause:** The adapter was disabled, so the computer had no network connection at all.

**Fix:** Re-enable the adapter (`Enable-NetAdapter -Name "Ethernet"` as administrator).

**Verification:** Adapter status shows Up, `ping 8.8.8.8` succeeds, and websites open.

<!-- ![NET-001 diagnosis](images/net-001/diagnostics.png) -->
<!-- ![NET-001 fix verified](images/net-001/fix-verified.png) -->
<!-- ![NET-001 resolved ticket](images/net-001/ticket-resolved.png) -->

---

<h3>
<img src="https://img.shields.io/badge/NET_002-WEBSITES_WONT_OPEN_BY_NAME-0078D4?style=for-the-badge&labelColor=003366" alt="NET-002"/>
</h3>

| | |
|---|---|
| **Caller** | Arya Stark (Operations) |
| **Tested on** | CLIENT-01 (Azure) |

**Reported problem:** "The internet is down, but my Wi-Fi says connected."

**Simulated fault:** DNS server set to an address that does not exist.

**Diagnosis:**

```cmd
ipconfig /all
ping 8.8.8.8
nslookup microsoft.com
```

**Root cause:** `ping 8.8.8.8` worked but `nslookup` timed out. The connection was fine. The computer was asking a DNS server that was not there.

**Fix:** Set DNS back to the approved DC-01 address, then clear the cache with `ipconfig /flushdns`.

**Verification:** `nslookup microsoft.com` returns an address and websites open.

<!-- ![NET-002 diagnosis](images/net-002/diagnostics.png) -->
<!-- ![NET-002 fix verified](images/net-002/fix-verified.png) -->
<!-- ![NET-002 resolved ticket](images/net-002/ticket-resolved.png) -->

---

<h3>
<img src="https://img.shields.io/badge/NET_003-DHCP_AND_169.254_ADDRESS-0078D4?style=for-the-badge&labelColor=003366" alt="NET-003"/>
</h3>

| | |
|---|---|
| **Caller** | Samwell Tarly (Administration) |
| **Tested on** | Local Windows 11 VM |

**Reported problem:** "My computer says limited or no connectivity."

**Simulated fault:** VM connected to a virtual network with no DHCP server.

**Diagnosis:**

```cmd
ipconfig /all
ipconfig /release
ipconfig /renew
```

**Root cause:** The computer had a 169.254.x.x address (APIPA). No DHCP server answered, so Windows gave itself an address that cannot reach anything else.

**Fix:** Reconnect the VM to a network that provides DHCP, then run `ipconfig /renew`.

**Verification:** A valid IP address, gateway, and DNS server are assigned, and the internet works.

<!-- ![NET-003 diagnosis](images/net-003/diagnostics.png) -->
<!-- ![NET-003 fix verified](images/net-003/fix-verified.png) -->
<!-- ![NET-003 resolved ticket](images/net-003/ticket-resolved.png) -->

---

<h3>
<img src="https://img.shields.io/badge/NET_004-WRONG_DEFAULT_GATEWAY-0078D4?style=for-the-badge&labelColor=003366" alt="NET-004"/>
</h3>

| | |
|---|---|
| **Caller** | Tyrion Lannister (Finance) |
| **Tested on** | Local Windows 11 VM |

**Reported problem:** "I can't reach anything outside our network."

**Simulated fault:** Default gateway changed to an address that does not exist.

**Diagnosis:**

```cmd
ipconfig /all
route print
tracert -d 8.8.8.8
```

**Root cause:** The default route pointed to a gateway that did not respond, so traffic could not leave the local network.

**Fix:** Set the IP configuration back to automatic (DHCP) so the correct gateway is assigned.

**Verification:** The correct gateway appears in `ipconfig /all`, `tracert` completes, and websites open.

<!-- ![NET-004 diagnosis](images/net-004/diagnostics.png) -->
<!-- ![NET-004 fix verified](images/net-004/fix-verified.png) -->
<!-- ![NET-004 resolved ticket](images/net-004/ticket-resolved.png) -->

---

<h3>
<img src="https://img.shields.io/badge/NET_005-CANNOT_FIND_THE_DOMAIN-0078D4?style=for-the-badge&labelColor=003366" alt="NET-005"/>
</h3>

| | |
|---|---|
| **Caller** | Sansa Stark (Human Resources) |
| **Tested on** | CLIENT-01 (Azure) |

**Reported problem:** "Websites work, but I can't reach company resources."

**Simulated fault:** DNS changed to a public DNS server (8.8.8.8) instead of the domain controller.

**Diagnosis:**

```cmd
ipconfig /all
nslookup DC-01
nltest /dsgetdc:%USERDNSDOMAIN%
```

**Root cause:** Public DNS does not know about the company's internal domain. Websites worked, but the computer could not find the domain controller.

**Fix:** Set DNS to the DC-01 address, run `ipconfig /flushdns`, then `gpupdate /force`.

**Verification:** `nslookup DC-01` resolves, `nltest` finds the domain controller, and domain sign-in works.

<!-- ![NET-005 diagnosis](images/net-005/diagnostics.png) -->
<!-- ![NET-005 fix verified](images/net-005/fix-verified.png) -->
<!-- ![NET-005 resolved ticket](images/net-005/ticket-resolved.png) -->

---

<h3>
<img src="https://img.shields.io/badge/NET_006-ACCESS_DENIED_TO_SHARED_FOLDER-0078D4?style=for-the-badge&labelColor=003366" alt="NET-006"/>
</h3>

| | |
|---|---|
| **Caller** | Sansa Stark (Human Resources) |
| **Tested on** | CLIENT-01 and DC-01 (Azure) |

**Reported problem:** "I can't open the HR shared folder."

**Simulated fault:** User removed from the HR security group that has permission to the share.

**Diagnosis:**

```cmd
net use
whoami /groups
```

```powershell
Test-NetConnection DC-01 -Port 445
```

**Root cause:** The network was fine (port 445 was reachable). The user was missing from the HR group, so access was denied.

**Fix:** Add the user back to the HR security group in Active Directory (least privilege, no extra permissions), then have the user sign out and back in.

**Verification:** The user can open the HR share, and `whoami /groups` shows the HR group.

<!-- ![NET-006 diagnosis](images/net-006/diagnostics.png) -->
<!-- ![NET-006 fix verified](images/net-006/fix-verified.png) -->
<!-- ![NET-006 resolved ticket](images/net-006/ticket-resolved.png) -->

---

<h3>
<img src="https://img.shields.io/badge/NET_007-INTERNAL_WEB_APP_WONT_LOAD-0078D4?style=for-the-badge&labelColor=003366" alt="NET-007"/>
</h3>

| | |
|---|---|
| **Caller** | Jon Snow (Security) |
| **Tested on** | CLIENT-01 and DC-01 (Azure) |

**Reported problem:** "The internal web page won't load."

**Simulated fault:** A Windows Defender Firewall rule blocking inbound TCP port 8080 on DC-01, where a test web page runs.

**Diagnosis:**

```powershell
nslookup DC-01
Test-NetConnection DC-01 -Port 8080
Get-NetFirewallRule -Enabled True -Direction Inbound -Action Block
```

**Root cause:** The name resolved, but the port test failed. A specific firewall rule was blocking port 8080.

**Fix:** Remove the one blocking rule. I did not turn off the firewall.

**Verification:** `Test-NetConnection` shows `TcpTestSucceeded : True` and the page loads.

<!-- ![NET-007 diagnosis](images/net-007/diagnostics.png) -->
<!-- ![NET-007 fix verified](images/net-007/fix-verified.png) -->
<!-- ![NET-007 resolved ticket](images/net-007/ticket-resolved.png) -->

---

## Bonus: Packet Analysis and Automation

<h3>
<img src="https://img.shields.io/badge/BONUS-WIRESHARK_PACKET_ANALYSIS-0078D4?style=for-the-badge&labelColor=003366" alt="Wireshark"/>
</h3>

Captured traffic on my own lab network to see what the commands were doing behind the scenes.

| Traffic | Display Filter | What I Looked For |
|---|---|---|
| Ping | `icmp` | Echo request and reply |
| DNS | `dns` | Name query and the IP address returned |
| DHCP | `dhcp` | Discover, Offer, Request, Acknowledge |
| TCP | `tcp.port == 443` | SYN, SYN-ACK, ACK handshake |

<!-- ![Wireshark captures](images/wireshark/wireshark-captures.png) -->

---

<h3>
<img src="https://img.shields.io/badge/BONUS-POWERSHELL_DIAGNOSTICS_SCRIPT-0078D4?style=for-the-badge&labelColor=003366" alt="PowerShell script"/>
</h3>

[Network-Diagnostics.ps1](scripts/Network-Diagnostics.ps1) runs the troubleshooting ladder automatically and saves the results to a text report. It is diagnostic only and does not change any settings. I started it with AI assistance, then reviewed, tested, and edited it so I can explain every line.

<!-- ![Script report](images/powershell/diagnostics-report.png) -->

---

## Skills Demonstrated

- Handling tickets in ServiceNow: assignment, work notes, user updates, and resolution notes
- Troubleshooting in a logical order with `ipconfig`, `ping`, `nslookup`, `tracert`, `route print`, and `Test-NetConnection`
- Telling DNS, DHCP, gateway, firewall, and permission problems apart
- Active Directory security groups and domain DNS
- Fixing the specific problem without disabling security controls
- Writing clear documentation another technician could follow

---

## Lab Safety Notes

- All faults were created in my own lab, never on a production network.
- I set up a way to recover (VM console access) before breaking any network setting.
- I removed the specific blocking firewall rule instead of turning the firewall off.
- I deallocated Azure VMs after each session to control cost.

---

## What I Learned

[Add 3 to 4 sentences after finishing: the hardest ticket, one mistake you made and fixed, and what you would do differently.]

---

## Related Projects

| Project | Description |
|---|---|
| [osTicket Help Desk System](https://github.com/DavidDanielz/osticket-prereqs) | Help desk ticketing setup and ticket management |
| [Active Directory Lab](https://github.com/DavidDanielz/configure-ad) | Domain setup, users, Group Policy, account lockouts |
| [Microsoft Entra ID User Support Lab](https://github.com/DavidDanielz/Entra-ID-User-Support-Lab) | Cloud identity, MFA recovery, sign-in troubleshooting |

---

## Author

### David Peralta

IT Support | Help Desk | Active Directory | Microsoft Entra ID | Azure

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
