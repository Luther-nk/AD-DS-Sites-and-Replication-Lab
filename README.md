# AD-DS-Sites-and-Replication-Lab

> **Lab Type:** Windows Server — AD DS Sites, Subnets, and Replication  
> **Author:** Luther NKAPNANG TCHATCHOUANG  
> **Role:** IT Support & Cybersecurity Analyst | Willis College, Sudbury, Ontario  
> **Course:** Willis College — Cybersecurity Analyst Diploma  
> **Assignment:** Assignment 5-1: Implementing AD DS Sites and Replication  
> **Certification Context:** CCNA | AZ-700 (in progress) | CompTIA Security+ (planned)

---

## Table of Contents

1. [Lab Overview](#1-lab-overview)
2. [Environment & Virtual Machines](#2-environment--virtual-machines)
3. [Lab Objectives](#3-lab-objectives)
4. [Exercise 1 — Modifying the Default Site](#4-exercise-1--modifying-the-default-site)
   - [Task 1 — Install the Halifax Domain Controller](#task-1--install-the-halifax-domain-controller)
   - [Task 2 — Rename the Default Site](#task-2--rename-the-default-site)
   - [Task 3 — Configure IP Subnets for EdmontonHQ](#task-3--configure-ip-subnets-for-edmontonhq)
5. [Exercise 2 — Creating Additional Sites and Subnets](#5-exercise-2--creating-additional-sites-and-subnets)
   - [Task 1 — Create AD DS Sites for Halifax](#task-1--create-ad-ds-sites-for-halifax)
   - [Task 2 — Create IP Subnets for Halifax Sites](#task-2--create-ip-subnets-for-halifax-sites)
6. [Exercise 3 — Configuring AD DS Replication](#6-exercise-3--configuring-ad-ds-replication)
   - [Task 1 — Configure Site Links](#task-1--configure-site-links)
   - [Task 2 — Move HAL-SVR1 to Halifax Site](#task-2--move-hal-svr1-to-halifax-site)
   - [Task 3 — Monitor AD DS Site Replication](#task-3--monitor-ad-ds-site-replication)
7. [Exercise 4 — Monitoring and Troubleshooting AD DS Replication](#7-exercise-4--monitoring-and-troubleshooting-ad-ds-replication)
   - [Task 1 — Produce an Error](#task-1--produce-an-error)
   - [Task 2 — Monitor Replication After the Break](#task-2--monitor-replication-after-the-break)
   - [Task 3 — Troubleshoot and Fix Replication](#task-3--troubleshoot-and-fix-replication)
8. [Troubleshooting Summary](#8-troubleshooting-summary)
9. [Key Concepts Demonstrated](#9-key-concepts-demonstrated)
10. [Screenshots Index](#10-screenshots-index)
11. [References](#11-references)

---

## 1. Lab Overview

This laboratory demonstrates the planning and implementation of **Active Directory Domain Services (AD DS) Sites and Replication** for Progreso Corporation, a growing enterprise with branch offices experiencing slow authentication and unreliable access to network resources such as Distributed File Systems (DFS).

The scenario required configuring AD DS site topology to optimize replication traffic between the Edmonton headquarters and the Halifax branch office, and then diagnosing and resolving a deliberately introduced replication failure.

**Business Problem Addressed:**

| Symptom | Root Cause | AD DS Solution |
|---|---|---|
| Slow user sign-ins at branch offices | All DCs in single site, no site-aware authentication | Create Halifax site, move HAL-SVR1 |
| Slow / unreliable DFS access | No subnet-to-site mapping | Configure subnets per site |
| Unnecessary WAN replication traffic | DEFAULTIPSITELINK replicating constantly | Configure EDM-HAL with 60-min interval |
| TestSite isolated during business hours | No schedule control | HAL-TEST link — replication not available 9AM–3PM |

---

## 2. Environment & Virtual Machines

| VM Name | Role | IP Address | Site |
|---|---|---|---|
| EDM-DC1 | Primary Domain Controller / DNS | 192.168.0.2 | EdmontonHQ |
| HAL-SVR1 | Secondary Domain Controller / DNS | 172.16.30.2 | Halifax |
| EDM-Router | Inter-site WAN Router | 192.168.0.1 / 172.16.30.1 | — |

- **Hypervisor:** Microsoft Hyper-V
- **Operating System:** Windows Server 2025
- **Domain:** Progreso.com
- 
### Final Site Topology

┌─────────────────────────────────────────────────────────────────┐

│  AD DS Forest: progreso.com                                     │

│                                                                 │

│  ┌──────────────────┐   EDM-HAL (60min)  ┌──────────────────┐  │

│  │  EdmontonHQ      │◄──────────────────►│  Halifax         │  │

│  │  192.168.0.0/24  │                    │  172.16.30.0/24  │  │

│  │  EDM-DC1         │                    │  HAL-SVR1        │  │

│  └──────────────────┘                    └────────┬─────────┘  │

│                                                   │            │

│                                          HAL-TEST │            │

│                                     (No repl      │            │

│                                      9AM-3PM)     │            │

│                                                   ▼            │

│                                         ┌──────────────────┐   │

│                                         │  TestSite        │   │

│                                         │  172.16.100.0/24 │   │

│                                         └──────────────────┘   │

└─────────────────────────────────────────────────────────────────┘

---

## 3. Lab Objectives

After completing this lab, the following competencies are demonstrated:

- Installing an additional Domain Controller in an existing AD DS domain
- Renaming and reconfiguring the default AD DS site
- Creating and associating IP subnets with AD DS sites
- Creating new AD DS sites for branch offices
- Configuring inter-site replication links with custom schedules and intervals
- Moving server objects between AD DS sites
- Monitoring replication using Repadmin and DCDiag
- Diagnosing and resolving AD DS replication failures including error 1722

---

## 4. Exercise 1 — Modifying the Default Site

---

### Task 1 — Install the Halifax Domain Controller

**Performed on: HAL-SVR1**

HAL-SVR1 was promoted as an additional Domain Controller in the existing `Progreso.com` domain, with both DNS and Global Catalog roles enabled.

```powershell
# Verify DC promotion via PowerShell after restart
Get-ADDomainController -Filter * | Select-Object Name, Site, IPv4Address
```

![Step 1 - AD DS Role Installation](images/Image1.png)

![Step 2 - DC Promotion Configuration](images/Image2.png)

![Step 3 - DC Options DNS and GC Selected](images/Image3.png)

![Step 4 - HAL-SVR1 After Restart](images/Image4.png)

---

### Task 2 — Rename the Default Site

**Performed on: EDM-DC1**

The `Default-First-Site-Name` was renamed to `EdmontonHQ` to reflect the Edmonton headquarters location.
Active Directory Sites and Services

→ Sites → Right-click Default-First-Site-Name → Rename → EdmontonHQ

![Step 1 - Active Directory Sites and Services Open](images/Image5.png)

![Step 2 - Site Renamed to EdmontonHQ](images/Image6.png)

![Step 3 - EdmontonHQ Servers Folder Showing EDM-DC1 and HAL-SVR1](images/Image7.png)

---

### Task 3 — Configure IP Subnets for EdmontonHQ

**Performed on: EDM-DC1**

The Edmonton HQ subnet `192.168.0.0/24` was associated with the EdmontonHQ site to ensure all devices in that IP range are recognized as belonging to the Edmonton site.

![Subnet 192.168.0.0/24 Associated with EdmontonHQ](images/Image8.png)

---

## 5. Exercise 2 — Creating Additional Sites and Subnets

---

### Task 1 — Create AD DS Sites for Halifax

**Performed on: EDM-DC1**

Two new sites were created to represent the Halifax branch office and its dedicated test network.

| Site Name | Purpose | Subnet |
|---|---|---|
| Halifax | Branch office production network | 172.16.30.0/24 |
| TestSite | Halifax test/lab network | 172.16.100.0/24 |

![Halifax Site Created](images/Image9.png)

![TestSite Created](images/Image10.png)

---

### Task 2 — Create IP Subnets for Halifax Sites

**Performed on: EDM-DC1**

IP subnets were created and associated with their respective sites, completing the subnet-to-site mapping for the entire domain.

![Subnet 172.16.30.0/24 Associated with Halifax](images/Image11.png)

![Subnet 172.16.100.0/24 Associated with TestSite](images/Image12.png)

![All Three Subnets Verified in Subnets Folder](images/Image13.png)

---

## 6. Exercise 3 — Configuring AD DS Replication

---

### Task 1 — Configure Site Links

**Performed on: EDM-DC1**

Two site links were configured to control replication topology:

| Link | Sites | Interval | Restriction |
|---|---|---|---|
| EDM-HAL | EdmontonHQ ↔ Halifax | 60 minutes | None — available 24/7 |
| HAL-TEST | Halifax ↔ TestSite | Default | Not available Mon–Fri 9AM–3PM |

![HAL-TEST Site Link Created](images/Image14.png)

![HAL-TEST Schedule Replication Not Available Mon-Fri 9AM-3PM](images/Image15.png)

![DEFAULTIPSITELINK Renamed to EDM-HAL](images/Image16.png)

![EDM-HAL Properties — 60 Minutes, TestSite Removed](images/Image17.png)

---

### Task 2 — Move HAL-SVR1 to Halifax Site

**Performed on: EDM-DC1**

HAL-SVR1 was moved from the EdmontonHQ site to the Halifax site, aligning the server object with its physical network location.

![HAL-SVR1 Moved to Halifax Site](images/Image18.png)

---

### Task 3 — Monitor AD DS Site Replication

**Performed on: EDM-DC1 and HAL-SVR1**

Replication health was verified using four standard AD DS diagnostic tools:

```powershell
# Recalculate inbound replication topology
Repadmin /kcc

# Display replication partners and last replication status
Repadmin /showrepl

# Display summary of replication tasks
Repadmin /replsummary

# Run comprehensive replication diagnostic
DCDiag /test:replications
```

**On EDM-DC1:**

![Repadmin /kcc on EDM-DC1](images/Image19.png)

![Repadmin /showrepl on EDM-DC1](images/Image20.png)

![Repadmin /replsummary on EDM-DC1](images/Image21.png)

![DCDiag /test:replications on EDM-DC1](images/Image22.png)

**On HAL-SVR1:**

![Repadmin /showrepl on HAL-SVR1](images/Image23.png)

![DCDiag /test:replications on HAL-SVR1](images/Image24.png)

---

## 7. Exercise 4 — Monitoring and Troubleshooting AD DS Replication

---

### Task 1 — Produce an Error

**Performed on: EDM-DC1 then HAL-SVR1**

A break script (`Lesson05Ex4.ps1`) was executed on HAL-SVR1 to simulate a replication failure by removing all site links, subnets, and corrupting DNS configuration.

```powershell
# Break script actions
# Remove all AD replication site links
Get-ADReplicationSiteLink -Filter * | Remove-ADReplicationSiteLink -Confirm:$false

# Remove all AD replication subnets
Get-ADReplicationSubnet -Filter * | Remove-ADReplicationSubnet -Confirm:$false

# Set incorrect DNS servers on HAL-SVR1
Get-DnsClient | Set-DnsClientServerAddress -ServerAddress("172.16.30.10","172.16.30.25")
```

![Replicate Now Initiated from EDM-DC1 Before Break](images/Image25.png)

![Replication Timestamp Noted Before Break](images/Image26.png)

![Break Script Lesson05Ex4.ps1 Executed on HAL-SVR1](images/Image27.png)

---

### Task 2 — Monitor Replication After the Break

**Performed on: HAL-SVR1**

After the break script ran, monitoring commands confirmed replication had failed and all site configuration objects had been deleted.

```powershell
# Replication timestamp not updating
Get-ADReplicationUpToDatenessVectorTable -Target "progreso.com"

# Returns nothing — subnets deleted
Get-ADReplicationSubnet -Filter *

# Returns nothing — site links deleted
Get-ADReplicationSiteLink -Filter *
```

![Replicate Now Showing Error After Break](images/Image28.png)

![Replication Timestamp Not Updating](images/Image29.png)

![Get-ADReplicationSubnet Returns Nothing](images/Image30.png)

![Get-ADReplicationSiteLink Returns Nothing](images/Image31.png)

---

### Task 3 — Troubleshoot and Fix Replication

**Performed on: HAL-SVR1**

A fix script (`Lesson05EX4Fix.ps1`) was executed to restore DNS, site links, and subnets.

```powershell
# Fix DNS
Get-DnsClient | Set-DnsClientServerAddress -ServerAddress("192.168.0.2")

# Recreate EDM-HAL site link
$Schedule = New-Object -TypeName System.DirectoryServices.ActiveDirectory.ActiveDirectorySchedule
$Schedule.ResetSchedule()
$Schedule.SetDailySchedule("Twelve","Zero","Sixteen","Zero")
New-ADReplicationSiteLink "EDM-HAL" -SitesIncluded EdmontonHQ,Halifax -Cost 60 -ReplicationSchedule $Schedule

# Recreate HAL-TEST site link
$Schedule = New-Object -TypeName System.DirectoryServices.ActiveDirectory.ActiveDirectorySchedule
$Schedule.ResetSchedule()
$Schedule.SetDailySchedule("Nine","Zero","Fifteen","Zero")
New-ADReplicationSiteLink "HAL-TEST" -SitesIncluded Halifax,TestSite -Cost 60 -ReplicationSchedule $Schedule

# Recreate subnets
New-ADReplicationSubnet -Name "192.168.0.0/24" -Site EdmontonHQ -Location "Edmonton, Canada"
New-ADReplicationSubnet -Name "172.16.30.0/24" -Site Halifax -Location "Halifax, Canada"
New-ADReplicationSubnet -Name "172.16.100.0/24" -Site TestSite -Location "Test, Site"
```

![ipconfig /all Showing Incorrect DNS After Break](images/Image32.png)

![Fix Script Lesson05EX4Fix.ps1 Executed](images/Image33.png)

![ipconfig /all DNS Restored to 192.168.0.2](images/Image34.png)

![EDM-HAL and HAL-TEST Site Links Restored](images/Image35.png)

![All Three Subnets Restored](images/Image36.png)

---

### Additional Troubleshooting — Error 1722 RPC Server Unavailable

After the fix script ran, one-way replication failure persisted (EDM-DC1 → HAL-SVR1) with **Error 1722: The RPC server is unavailable**.

**Root Cause:** HAL-SVR1 had a stale IPv6 loopback AAAA record (`::1`) registered in DNS. When EDM-DC1 initiated replication, RPC endpoint mapper on HAL-SVR1 returned `::1` as the dynamic port address — completely unreachable from EDM-DC1. Secondary cause was a stale `10.100.100.2` Host (A) record for EDM-DC1 in DNS.

```powershell
# Diagnostic commands used
Test-NetConnection -ComputerName 172.16.30.2 -Port 135
Resolve-DnsName HAL-SVR1.Progreso.com
Get-DnsServerResourceRecord -ZoneName "Progreso.com" -Name "HAL-SVR1" -ComputerName EDM-DC1

# Remediation
netsh advfirewall firewall set rule group="Active Directory Domain Services" new enable=yes
Start-Service RemoteRegistry
Set-Service RemoteRegistry -StartupType Automatic
# Deleted stale ::1 AAAA record and 10.100.100.2 A records via DNS Manager
ipconfig /flushdns
ipconfig /registerdns
```

![Repadmin /replsummary Showing Error 1722](images/Image37.png)

![DNS Manager Showing Stale Records](images/Image38.png)

![Final Repadmin /replsummary 0 Failures on Both Servers](images/Image39.png)

---

## 8. Troubleshooting Summary

| Step | Finding | Action Taken | Result |
|---|---|---|---|
| Repadmin /replsummary | Error 1722 — EDM-DC1 → HAL-SVR1 failing | Began systematic diagnosis | — |
| ipconfig /all on HAL-SVR1 | `::1` listed as first DNS server | Corrected DNS server order | Partial improvement |
| Test-NetConnection port 135 | TcpTestSucceeded: True | Confirmed RPC dynamic port issue | Network reachable |
| Firewall rules enabled | 17+ AD DS rules updated | Did not resolve alone | — |
| Firewall disabled entirely | Replication still failing | Confirmed not a firewall issue | — |
| All services verified | All running — RpcSs, NTDS, Netlogon | Ruled out service failures | — |
| Resolve-DnsName HAL-SVR1 | Returned `::1` AAAA record | Identified stale IPv6 loopback in DNS | Root cause found |
| DNS Manager inspection | Stale `10.100.100.2` records on EDM-DC1 | Deleted stale records | — |
| Post-cleanup replication | 0 / 5 failures on both servers | ✅ Fully resolved | Success |

---

## 9. Key Concepts Demonstrated

### AD DS Site Topology Design

AD DS sites represent the physical network topology. Proper site configuration ensures:
- **Site-aware authentication** — clients authenticate against the nearest DC
- **Replication optimization** — inter-site replication is scheduled and compressed
- **DFS referrals** — clients are directed to the nearest DFS server

### Repadmin Diagnostic Commands

| Command | Purpose |
|---|---|
| `Repadmin /kcc` | Recalculate inbound replication topology |
| `Repadmin /showrepl` | Show replication partners and last status |
| `Repadmin /replsummary` | Summary view — failures, deltas, error codes |
| `Repadmin /syncall /AdeP` | Force synchronization of all partitions |
| `DCDiag /test:replications` | Comprehensive replication health check |

### Error 1722 — Common Causes

- Stale DNS records redirecting RPC to unreachable IPs
- IPv6 loopback (`::1`) registered in DNS
- Windows Firewall blocking dynamic RPC ports (49152–65535)
- RemoteRegistry service stopped
- Network routing issues between sites

---

## 10. Screenshots Index

| File | Exercise | Task | Description |
|---|---|---|---|
| Image1.png | Ex1 | Task 1 | AD DS role installation on HAL-SVR1 |
| Image2.png | Ex1 | Task 1 | DC promotion configuration |
| Image3.png | Ex1 | Task 1 | DC options — DNS and GC selected |
| Image4.png | Ex1 | Task 1 | HAL-SVR1 after restart |
| Image5.png | Ex1 | Task 2 | Active Directory Sites and Services open |
| Image6.png | Ex1 | Task 2 | Site renamed to EdmontonHQ |
| Image7.png | Ex1 | Task 2 | EdmontonHQ Servers — EDM-DC1 and HAL-SVR1 |
| Image8.png | Ex1 | Task 3 | Subnet 192.168.0.0/24 — EdmontonHQ |
| Image9.png | Ex2 | Task 1 | Halifax site created |
| Image10.png | Ex2 | Task 1 | TestSite created |
| Image11.png | Ex2 | Task 2 | Subnet 172.16.30.0/24 — Halifax |
| Image12.png | Ex2 | Task 2 | Subnet 172.16.100.0/24 — TestSite |
| Image13.png | Ex2 | Task 2 | All three subnets verified |
| Image14.png | Ex3 | Task 1 | HAL-TEST site link created |
| Image15.png | Ex3 | Task 1 | HAL-TEST schedule configured |
| Image16.png | Ex3 | Task 1 | DEFAULTIPSITELINK renamed to EDM-HAL |
| Image17.png | Ex3 | Task 1 | EDM-HAL properties — 60 min, TestSite removed |
| Image18.png | Ex3 | Task 2 | HAL-SVR1 moved to Halifax |
| Image19.png | Ex3 | Task 3 | Repadmin /kcc on EDM-DC1 |
| Image20.png | Ex3 | Task 3 | Repadmin /showrepl on EDM-DC1 |
| Image21.png | Ex3 | Task 3 | Repadmin /replsummary on EDM-DC1 |
| Image22.png | Ex3 | Task 3 | DCDiag on EDM-DC1 |
| Image23.png | Ex3 | Task 3 | Repadmin /showrepl on HAL-SVR1 |
| Image24.png | Ex3 | Task 3 | DCDiag on HAL-SVR1 |
| Image25.png | Ex4 | Task 1 | Replicate Now before break |
| Image26.png | Ex4 | Task 1 | Replication timestamp noted |
| Image27.png | Ex4 | Task 1 | Break script executed |
| Image28.png | Ex4 | Task 2 | Replicate Now error after break |
| Image29.png | Ex4 | Task 2 | Replication timestamp not updating |
| Image30.png | Ex4 | Task 2 | Get-ADReplicationSubnet — nothing returned |
| Image31.png | Ex4 | Task 2 | Get-ADReplicationSiteLink — nothing returned |
| Image32.png | Ex4 | Task 3 | ipconfig /all — incorrect DNS |
| Image33.png | Ex4 | Task 3 | Fix script executed |
| Image34.png | Ex4 | Task 3 | ipconfig /all — DNS restored |
| Image35.png | Ex4 | Task 3 | Site links restored |
| Image36.png | Ex4 | Task 3 | Subnets restored |
| Image37.png | Ex4 | Troubleshooting | Repadmin /replsummary — error 1722 |
| Image38.png | Ex4 | Troubleshooting | DNS Manager — stale records |
| Image39.png | Ex4 | Troubleshooting | Final Repadmin /replsummary — 0 failures |

---

## 11. References

- [Microsoft Docs — AD DS Sites and Replication](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/replication/active-directory-replication-concepts)
- [Microsoft Docs — Repadmin Reference](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc770963(v=ws.11))
- [Microsoft Docs — DCDiag Tool](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc731968(v=ws.11))
- [Microsoft Docs — Troubleshooting AD DS Replication](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/troubleshoot/troubleshoot-ad-ds-replication)
- [Microsoft Docs — Configure Site Links](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/creating-a-site-link-design)

---

*This lab is part of a portfolio of IT infrastructure and cybersecurity labs developed during the Cybersecurity Analyst Diploma program at Willis College, Sudbury, Ontario.*
