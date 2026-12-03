# Active-Directory-Lab
Windows Server 2022 Active Directory &amp; Cybersecurity Home Lab
# Windows Server 2022 Active Directory & Cybersecurity Home Lab

## Project Overview

This project focuses on building, administering, securing, and troubleshooting a simulated enterprise IT environment using VMware Workstation, Windows Server 2022, Windows 10, and Kali Linux.

The lab was designed to develop practical technical skills applicable to help desk, desktop support, IT infrastructure, system administration, and entry-level cybersecurity positions.

The environment simulates a small business network where an IT administrator is responsible for managing users, workstations, network services, security policies, software updates, and vulnerability assessments.

## Project Goals

- Develop real-world technical skills applicable to a help desk or IT support role.
- Gain hands-on experience with Windows Server and Active Directory.
- Understand centralized user and computer management.
- Configure and troubleshoot DNS, DHCP, TCP/IP, and network connectivity.
- Manage workstation settings through Group Policy.
- Learn centralized patch management and update approval procedures.
- Practice identifying and troubleshooting common enterprise IT issues.
- Perform authorized vulnerability assessments.
- Understand the relationship between IT administration and cybersecurity.
- Develop technical documentation and structured troubleshooting skills.

## Technologies Used

| Technology | Purpose |
|---|---|
| VMware Workstation | Virtualization and network simulation |
| Windows Server 2022 | Centralized server administration |
| Windows 10 | Domain-joined client workstations |
| Active Directory Domain Services | Identity and access management |
| DNS | Domain name resolution |
| DHCP | Automatic IP address assignment |
| RRAS | Network routing and NAT |
| Group Policy | Centralized workstation management |
| WSUS | Windows update management |
| PowerShell | Administration and troubleshooting |
| Kali Linux | Security testing |
| Nmap | Network discovery and service enumeration |
| Greenbone/OpenVAS | Vulnerability assessment |
| smbclient | SMB authentication and access testing |

## 1. Lab Architecture

The virtual environment consists of four virtual machines connected through VMware virtual networks.

| Virtual Machine | Operating System | Role |
|---|---|---|
| DC01 | Windows Server 2022 | Domain Controller, DNS, DHCP |
| CLIENT01 | Windows 10 | Domain workstation and pilot testing |
| CLIENT02 | Windows 10 | Domain workstation |
| SCANNER01 | Kali Linux | Security assessment workstation |

All machine names, domain names, and IP addresses in this documentation are illustrative. Actual environment identifiers and credentials have been excluded.

### Network Topology

```text
                   Internet
                       |
                VMware NAT Network
                       |
              Windows Server 2022
              AD DS / DNS / DHCP
                 RRAS / WSUS
                       |
               Host-Only Network
                       |
         +-------------+-------------+
         |             |             |
      CLIENT01      CLIENT02      SCANNER01
      Windows 10    Windows 10    Kali Linux
```

### Network Configuration

Two virtual networks were used to separate internal domain communication from external internet connectivity.

| Network | Type | Example Subnet |
|---|---|---|
| External Network | NAT | 192.168.100.0/24 |
| Internal Network | Host-only | 192.168.50.0/24 |

The Windows Server was configured with two network adapters:

- An external adapter for internet connectivity.
- An internal adapter for Active Directory and workstation communication.

VMware DHCP was disabled on the internal network so Windows Server could centrally manage IP address assignments.

## 2. Windows Server Configuration

Windows Server 2022 was deployed as the primary infrastructure server.

The server configuration covered:

- Operating system installation.
- Static internal IP addressing.
- Network adapter configuration.
- Server role installation.
- Active Directory Domain Services.
- DNS and DHCP services.
- Routing and Remote Access configuration.
- Centralized administrative tools.

### Example Internal Network Configuration

| Setting | Example Value |
|---|---|
| Server IP address | 192.168.50.10 |
| Subnet mask | 255.255.255.0 |
| Preferred DNS | 192.168.50.10 |
| Domain | corp.example.test |

The internal adapter does not require its own default gateway. External routing is handled through the NAT-facing adapter.

### Help Desk Relevance

Understanding server infrastructure helps support technicians identify whether an issue originates from a workstation, network configuration, authentication service, or centralized server.

## 3. Active Directory Domain Services

Active Directory was used to simulate centralized identity and computer management within an enterprise environment.

### Configuration Process

1. Install the Active Directory Domain Services role.
2. Promote Windows Server to a Domain Controller.
3. Create a new forest and domain.
4. Configure Active Directory-integrated DNS.
5. Create organizational units.
6. Create standard domain user accounts.
7. Join Windows 10 workstations to the domain.
8. Organize computer and user accounts for centralized management.

### Organizational Unit Structure

```text
corp.example.test
|
+-- Domain Controllers
|
+-- Workstations
|   +-- CLIENT01
|   +-- CLIENT02
|
+-- Users
|   +-- Standard Users
|
+-- Service Accounts
```

### Skills Developed

- Active Directory Users and Computers administration.
- Domain account management.
- Organizational unit management.
- Domain authentication.
- Understanding local versus domain accounts.
- Managing computer objects.
- Understanding administrative privileges and least privilege.

### Help Desk Relevance

Active Directory is commonly used by help desk technicians to manage accounts, troubleshoot authentication failures, reset passwords, unlock accounts, and support domain-joined computers.

This environment also provides a foundation for practicing employee onboarding, offboarding, and access management.

<img width="1280" height="760" alt="1795470436931" src="https://github.com/user-attachments/assets/587b14f7-39fb-45dd-a027-6a949fed7ee8" />

## 4. DNS Configuration

DNS was configured to support Active Directory communication and domain service discovery.

Domain-joined workstations were configured to use the Domain Controller as their primary DNS server.

This is important because Active Directory relies on DNS records to locate authentication services and Domain Controllers.

### DNS Troubleshooting Commands

```cmd
ipconfig /all
ipconfig /flushdns
ipconfig /registerdns
nslookup corp.example.test
nltest /dsgetdc:corp.example.test
```

These commands help identify:

- Incorrect DNS server assignments.
- Name resolution failures.
- Domain Controller discovery problems.
- DNS registration issues.
- Domain authentication connectivity problems.

### Help Desk Relevance

DNS issues can prevent users from signing into domain accounts, accessing network resources, receiving Group Policy settings, and connecting to internal applications.

## 5. DHCP Configuration

Windows Server DHCP was used to centrally assign network settings to client workstations.

### Example DHCP Scope

| Setting | Example Value |
|---|---|
| Network | 192.168.50.0/24 |
| Starting IP | 192.168.50.100 |
| Ending IP | 192.168.50.200 |
| DNS server | 192.168.50.10 |
| Default gateway | 192.168.50.10 |
| DNS domain | corp.example.test |

The server acts as the client default gateway only when RRAS routing and NAT are functioning.

### Configuration Process

1. Install the DHCP Server role.
2. Authorize DHCP in Active Directory.
3. Create an IPv4 scope.
4. Configure the address allocation range.
5. Configure DNS and router scope options.
6. Activate the scope.
7. Configure client workstations to obtain IP addresses automatically.
8. Verify DHCP leases and client connectivity.

### Troubleshooting Commands

```cmd
ipconfig /all
ipconfig /release
ipconfig /renew
```

### Help Desk Relevance

DHCP troubleshooting is useful when diagnosing workstations that cannot connect to a network, receive incorrect network settings, or obtain an Automatic Private IP Addressing (APIPA) address in the 169.254.0.0/16 range.

## 6. Routing and Internet Connectivity

Routing and Remote Access Service (RRAS) was explored to provide internet connectivity to the isolated internal network.

The intended configuration uses:

- A NAT-facing external network adapter.
- A host-only internal network adapter.
- Windows Server as the internal network gateway.
- Network Address Translation to support outbound connectivity.

### Troubleshooting Encountered

Internet connectivity problems occurred after configuring RRAS.

The troubleshooting process focused on:

- Verifying network adapter assignments.
- Reviewing IP addressing and subnet masks.
- Checking default gateway configuration.
- Inspecting the Windows routing table.
- Verifying VMware NAT connectivity.
- Testing external IP connectivity.
- Testing DNS resolution.
- Reviewing RRAS interface roles.

### Diagnostic Commands

```cmd
ipconfig /all
route print -4
ping 8.8.8.8
nslookup example.com
```

PowerShell was also used as an administrative troubleshooting tool.

```powershell
Get-NetIPConfiguration
Get-NetRoute -AddressFamily IPv4
Test-NetConnection example.com -Port 443
Get-Service RemoteAccess
```

### Lessons Learned

Successful network troubleshooting requires separating physical or virtual connectivity problems from routing, DNS, firewall, and application-layer issues.

## 7. Windows 10 Domain Workstations

Two Windows 10 virtual machines were used to simulate employee workstations.

The workstation configuration covered:

- Automatic IP address assignment.
- Internal DNS configuration.
- Domain membership.
- Standard domain user authentication.
- Computer organizational unit placement.
- Centralized security policies.
- Windows update management.
- Vulnerability assessment.

### Verification Commands

```cmd
hostname
whoami
ipconfig /all
nltest /dsgetdc:corp.example.test
```

### Help Desk Relevance

Domain workstation administration reflects common desktop support responsibilities, including configuring new computers, troubleshooting login issues, verifying network settings, and supporting centrally managed endpoints.

## 8. Group Policy Management

Group Policy was used to explore centralized workstation administration and security enforcement.

Separate policies were designed for user restrictions, workstation security, and Windows update management.

### Group Policy Objects

| GPO | Purpose |
|---|---|
| User Restrictions | Restrict unauthorized user configuration changes |
| Workstation Security | Apply endpoint security settings |
| Managed Windows Updates | Configure centralized patch management |

### User Restrictions

The user policy configuration included:

- Restricting access to Control Panel and Windows Settings.
- Preventing users from adding printers.
- Preventing users from deleting printers.
- Restricting Command Prompt access.
- Restricting Registry Editor access.

Example policy location:

```text
User Configuration
  > Policies
    > Administrative Templates
      > Control Panel
```

### Workstation Security

Computer-based security policies included:

- Restricting removable storage access.
- Configuring automatic workstation locking.
- Enabling Microsoft Defender protection.
- Configuring Windows Firewall.
- Restricting unnecessary local administrator access.
- Disabling unnecessary AutoPlay and AutoRun functionality.
- Reviewing printer driver installation restrictions.

Example policy location:

```text
Computer Configuration
  > Policies
    > Administrative Templates
      > System
```

These policies simulate enterprise workstation standards. Restrictions such as blocking Command Prompt or Registry Editor are administrative controls rather than complete security boundaries.

### Group Policy Troubleshooting

An issue was encountered where the Windows 10 Group Policy results displayed N/A under Applied Group Policy Objects.

The troubleshooting workflow included:

1. Checking whether the affected settings were user or computer policies.
2. Verifying domain membership.
3. Checking DNS configuration.
4. Confirming Domain Controller connectivity.
5. Reviewing computer and user organizational unit placement.
6. Verifying GPO links.
7. Reviewing security filtering and permissions.
8. Checking Group Policy event logs.
9. Testing SYSVOL accessibility.
10. Refreshing Group Policy and generating diagnostic reports.

### Diagnostic Commands

```cmd
gpupdate /force
gpresult /r
gpresult /r /scope computer
gpresult /r /scope user
gpresult /h C:\GPOReport.html /f
```

### Help Desk Relevance

Group Policy troubleshooting is directly applicable to enterprise support scenarios involving missing settings, restricted applications, printer problems, inconsistent workstation configurations, and security policy enforcement.

Final policy application was verified on both workstations.

## 9. Windows Server Update Services (WSUS)

A centralized patch management workflow was designed using Windows Server Update Services.

The objective was to prevent unreviewed updates from being automatically deployed to workstations while allowing approved updates to install during scheduled maintenance windows.

### Planned WSUS Configuration

- Synchronize available updates from Microsoft Update.
- Select relevant operating system products.
- Configure security and critical update classifications.
- Disable automatic installation approval rules.
- Review updates before approving deployment.
- Create pilot and production computer groups.
- Configure client update settings through Group Policy.
- Monitor installation status and failures.

### Update Deployment Workflow

```text
Microsoft Update
       |
WSUS Synchronization
       |
Administrator Review
       |
Pilot Group Approval
       |
Installation and Testing
       |
Production Group Approval
       |
Deployment Verification
```

### Computer Groups

| Group | Purpose |
|---|---|
| Pilot | Initial update testing |
| Production | Deployment after successful testing |

### Group Policy Configuration

The planned update policy directs workstations to the internal WSUS server and configures automatic installation of approved updates.

Example WSUS address:

```text
http://192.168.50.10:8530
```

HTTP is suitable for demonstrating the configuration in an isolated lab. A production deployment should use appropriate TLS configuration and security controls.

### Connectivity Verification

```powershell
Test-NetConnection 192.168.50.10 -Port 8530
```

### Help Desk Relevance

Patch management experience is valuable for troubleshooting failed Windows updates, identifying missing security patches, managing restart requirements, and supporting organizational maintenance procedures.

WSUS deployment, synchronization, client registration, and update installation require final validation.

## 10. Kali Linux Security Assessment

Kali Linux was incorporated into the lab to explore how security assessments complement traditional IT administration.

All security testing was limited to personally controlled virtual machines within the authorized lab environment.

### Exercise 1: Network Discovery and Enumeration

Nmap was used as the primary network reconnaissance tool.

The exercise focused on:

- Identifying reachable workstations.
- Discovering open TCP ports.
- Identifying network services.
- Reviewing unnecessary service exposure.
- Understanding the effect of Windows Firewall rules.

Example commands:

```bash
nmap -sn 192.168.50.0/24
nmap -sV 192.168.50.101
nmap -Pn -p 445 192.168.50.101
```
<img width="495" height="210" alt="Screenshot 2026-11-23 075444" src="https://github.com/user-attachments/assets/881cb7fe-c119-4c0b-81c7-c00b7fc2baa8" />

### Exercise 2: SMB Security Assessment

SMB testing focused on Windows file-sharing security and access controls.

The assessment covered:

- SMB service availability.
- Supported SMB protocol versions.
- Anonymous access restrictions.
- Authenticated access.
- Shared-folder permissions.
- SMB signing configuration.

Example commands:

```bash
nmap -p 445 --script smb-protocols 192.168.50.101
nmap -p 445 --script smb2-security-mode 192.168.50.101
smbclient -L //192.168.50.101 -U 'CORP\scanuser'
```

The example account is fictional. No actual usernames, passwords, or authentication secrets are included.

### Skills Developed

- Network service identification.
- Understanding TCP ports and protocols.
- Windows file-sharing security.
- Authentication and authorization concepts.
- Identifying unnecessary network exposure.
- Understanding firewall behavior.

<img width="777" height="681" alt="1795470437330" src="https://github.com/user-attachments/assets/143102b1-c030-417c-a64f-f78b6533d181" />

## 11. Authenticated Vulnerability Scanning with Greenbone/OpenVAS

An authenticated vulnerability assessment workflow was developed using Greenbone Vulnerability Management and OpenVAS.

Unlike unauthenticated network scans, authenticated scans can inspect additional operating system information using authorized credentials.

### Assessment Objectives

- Identify missing operating system security updates.
- Identify outdated software.
- Review exposed services.
- Detect potentially insecure configurations.
- Evaluate endpoint security controls.
- Prioritize remediation activities.

### Scanner Installation

The Kali Linux installation procedure included:

```bash
sudo apt update
sudo apt install gvm
sudo gvm-setup
sudo gvm-check-setup
sudo gvm-start
```

The Greenbone Security Assistant provides a web-based interface for managing credentials, scan targets, tasks, and reports.

### Authentication Configuration

The documented scanning workflow included:

1. Creating a dedicated Active Directory scanning account.
2. Granting local administrator access only on authorized scan targets.
3. Configuring Remote Registry access where required.
4. Restricting SMB firewall access to the scanner.
5. Creating authenticated SMB credentials in Greenbone.
6. Creating individual Windows workstation targets.
7. Configuring a Full and Fast scan.
8. Reviewing authentication and vulnerability detection results.

Domain Administrator credentials are not required for routine workstation vulnerability scanning.

Temporary administrative permissions and firewall exceptions should be removed when they are no longer needed.

### Vulnerability Prioritization

| Severity | CVSS Score | General Response |
|---|---|---|
| Critical | 9.0–10.0 | Immediate investigation and prioritized remediation |
| High | 7.0–8.9 | Prioritized remediation |
| Medium | 4.0–6.9 | Scheduled remediation |
| Low | 0.1–3.9 | Review and address as appropriate |
| Informational | 0.0 | Inventory and configuration review |

Severity scores should be considered alongside exploitability, system exposure, business impact, and detection confidence.

### Remediation Workflow

The intended remediation process connects vulnerability management with existing administrative infrastructure.

```text
Vulnerability Scan
        |
Review and Validate Findings
        |
Prioritize Security Risks
        |
Apply Patches or Group Policy
        |
Rescan Affected Workstations
        |
Document Results
```

Potential remediation methods include WSUS patch deployment, firewall configuration, SMB hardening, software updates, and Group Policy changes.

Authenticated scan results and measurable remediation outcomes require final verification. No vulnerability counts or successful exploitation results are claimed without supporting evidence.

## 12. Troubleshooting Case Studies

### Case 1: Incorrect IP Address Assignment

**Symptom:** A system receives an APIPA address or fails to communicate with the internal network.

**Investigation:** Review virtual network assignments, DHCP availability, network adapter settings, and TCP/IP configuration.

**Corrective approach:** Configure the server's static internal address and verify that client workstations receive valid DHCP leases.

**Skills demonstrated:** TCP/IP troubleshooting, DHCP administration, and virtual networking.

### Case 2: Internet Connectivity Failure After RRAS Configuration

**Symptom:** Windows Server loses internet connectivity following routing configuration changes.

**Investigation:** Review default gateways, routing tables, NAT configuration, adapter roles, and DNS resolution.

**Corrective approach:** Isolate the routing configuration and test each network connection independently.

**Skills demonstrated:** Network troubleshooting, routing fundamentals, and systematic problem isolation.

**Status:** In this case, the tried and true magical reboot resolved the connection issue.

### Case 3: Group Policy Not Applying

**Symptom:** Applied Group Policy Objects displays N/A on a Windows 10 workstation.

**Investigation:** Review domain connectivity, DNS, organizational unit placement, GPO links, security filtering, and event logs.

**Corrective approach:** Correct identified configuration issues, refresh Group Policy, and generate a detailed results report.

**Skills demonstrated:** Active Directory administration, policy troubleshooting, and diagnostic reporting.

**Status:** Policies were moved to the correct OU and application was verified.

### Case 4: Authenticated Vulnerability Scan Failure

**Scenario:** A vulnerability scan completes without successfully performing authenticated Windows checks.

**Investigation:** Verify SMB connectivity, scanning credentials, local administrator permissions, Remote Registry access, and firewall rules.

**Corrective approach:** Correct authentication or connectivity problems and repeat the scan.

**Skills practiced:** Authentication troubleshooting, service management, firewall administration, and vulnerability assessment.

## 13. Help Desk Troubleshooting Methodology

Throughout the project, the troubleshooting approach was based on a structured IT support process:

1. Identify the reported problem.
2. Gather relevant system and network information.
3. Determine the scope of the issue.
4. Establish a theory of probable cause.
5. Test the theory using appropriate diagnostic tools.
6. Implement a corrective action.
7. Verify system functionality.
8. Document findings, actions, and results.

This methodology is applicable to real-world help desk tickets and technical support escalation procedures.

## 14. Technical Skills and Competencies

| Competency | Practical Application |
|---|---|
| Active Directory | User and computer administration |
| Windows Server | Server role configuration |
| Desktop Support | Domain workstation management |
| Networking | TCP/IP, DNS, DHCP, NAT |
| Troubleshooting | Connectivity and configuration diagnosis |
| Group Policy | Centralized endpoint administration |
| Identity Management | Authentication and least privilege |
| PowerShell | Administrative diagnostics |
| Patch Management | WSUS approval and deployment workflow |
| Endpoint Security | Defender, firewall, and security policies |
| Vulnerability Management | Security assessment and remediation planning |
| Documentation | Technical procedures and troubleshooting records |
| Virtualization | VM deployment and virtual networking |

## 15. Project Status

| Component | Status |
|---|---|
| VMware lab environment | Established |
| Windows Server environment | Configured |
| Active Directory and DNS | Configured |
| DHCP configuration | Configured |
| Windows 10 workstations | Domain environment established |
| RRAS internet routing | Troubleshooting and validation |
| Group Policy | Configuration and troubleshooting |
| WSUS | Deployment workflow documented |
| Nmap and SMB testing | Security assessment exercises |
| Greenbone/OpenVAS | Authenticated scanning workflow documented |
| Vulnerability remediation | Planned verification |

This project is an ongoing learning environment. Configuration documentation and completed exercises are distinguished from components that still require final testing.

## 16. Security and Privacy Considerations

This project was conducted in a personally controlled virtual lab environment.

Security and privacy considerations include:

- No unauthorized systems were targeted.
- No production or employer infrastructure was used.
- Actual credentials and authentication secrets are excluded.
- Hostnames, domain names, and IP addresses are anonymized.
- Administrative privileges are restricted where possible.
- Security testing is limited to authorized systems.
- Sensitive vulnerability reports are not published.
- Temporary scanning permissions should be removed after testing.

Windows 10 is used for educational purposes. Standard Windows 10 support ended in October 2025, and supported releases or applicable Extended Security Updates should be used for ongoing internet-connected deployments.

WSUS is also deprecated by Microsoft but remains useful for learning traditional enterprise patch management.

## 17. Future Improvements

Future additions to this project may include:

- Practicing password resets and account unlocks.
- Simulating employee onboarding and offboarding.
- Creating security groups and managing shared-folder permissions.
- Configuring NTFS permissions.
- Implementing network drive mapping through Group Policy.
- Deploying shared printers.
- Practicing Remote Desktop support.
- Configuring Windows Local Administrator Password Solution (LAPS).
- Exploring Windows 11 domain administration.
- Implementing Windows Event Forwarding.
- Creating simulated help desk tickets.
- Practicing backup and recovery procedures.
- Completing WSUS deployment validation.
- Comparing vulnerability reports before and after remediation.
- Exploring Microsoft Intune and Entra ID.

## 18. References

- [Microsoft Windows Server Documentation](https://learn.microsoft.com/en-us/windows-server/)
- [Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
- [Microsoft Group Policy Documentation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
- [Windows Server Update Services](https://learn.microsoft.com/en-us/windows-server/administration/windows-server-update-services/get-started/windows-server-update-services-wsus)
- [Kali Linux Documentation](https://www.kali.org/docs/)
- [Nmap Documentation](https://nmap.org/book/man.html)
- [Greenbone Documentation](https://greenbone.github.io/docs/latest/)

## Conclusion

This project provided hands-on experience building and administering a simulated enterprise Windows environment while developing practical networking, troubleshooting, system administration, and cybersecurity skills.

One of the most valuable aspects of the project was working through configuration and connectivity problems that resemble issues encountered in real-world IT support environments.

By combining Active Directory administration, workstation management, Group Policy, patch management, and vulnerability assessment, this lab demonstrates an understanding of how help desk operations contribute to the reliability and security of an organization's IT infrastructure.

The project serves as a foundation for pursuing opportunities in help desk, IT support, desktop support, system administration, and cybersecurity while continuing to develop practical technical skills.
