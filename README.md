# Azure SOC Lab

Hands-on Microsoft Sentinel work in two parts:

1. **[SIEM Simulation with Microsoft Azure + Honeypot](#part-1-siem-simulation-with-microsoft-azure--honeypot)**: a live lab where I exposed a Windows 10 honeypot and watched real attack traffic flow into Sentinel.
2. **[Defending Azure](#part-2-defending-azure)**: structured study through TryHackMe's Defending Azure path to deepen what I built in Part 1.

---

## Part 1: SIEM Simulation with Microsoft Azure + Honeypot

### ✍️ Objective

In this lab, I created a SIEM Simulation using Microsoft Azure Services to view a live attack of incoming traffic targeting the honeypot (Windows 10 VM). The Windows 10 VM is open to any ports making it easy for attackers to enter the vulnerable machine.

![SOC Lab Resources](images/soc_lab_res.png)
Created a list of Resources for the SOC Lab involving a Resource group to store Azure services such as Windows 10 VM, Virtual network, Log Analytics workspace, and Microsoft Sentinel.

![Network Security Group](images/net_sec_group.png)
After creating the list of resources, I then configured the Network security group to allow any ports in to see the amass of incoming traffic.

![Firewall Settings](images/firewall_settings.png)
In the Windows 10 VM I created, (connection via RDP) I have configured the firewall settings to be set OFF.

![Data Connectors](images/data_connectors.png)
I went to the Microsoft Sentinel services page, created a workspace, installed two Data connectors (Security Events via Legacy Agent and Windows Security Events via AMA), and created a data collection rule for my virtual machine to forward logs to the Log Analytics workspace.

> **Update:** Microsoft retired the legacy Log Analytics agent in August 2024. Windows Security Events via AMA, also used in this lab, is the current connector.

![KQL Logging](images/kql_logging.png)
Querying the Log Analytics workspace using KQL to view Security Events with certain filters to view logs within a time period.

![GeoIP Data](images/geoip_data.png)
Utilized GeoIP data to construct a Live Attack Map viewing live-traffic (24-hour period).

![Live Attack Map](images/live_attack_map.png)
After I viewed the 24-hour period of the Live Attack Map, I waited till 48-hours to see more incoming traffic populating.

### Source

Josh Madakor, Youtuber in the cybersecurity/information technology field.

---

## Part 2: Defending Azure

After building the honeypot lab, I worked through TryHackMe's [Defending Azure](https://tryhackme.com/path/outline/defendingazure) path to understand each piece in more depth. The notes are written in my own words. Full index: **[defending-azure/](defending-azure/README.md)**.

### Section 1: Microsoft Sentinel

| # | Room | Where it shows up in the honeypot lab | Status |
| --- | --- | --- | --- |
| 1 | [Introduction](defending-azure/01-introduction.md) | Sentinel as SIEM + SOAR: the platform the whole lab runs on | Complete |
| 2 | [Deploy](defending-azure/02-deploy.md) | Creating the Log Analytics workspace and enabling Sentinel on it | Complete |
| 3 | [Ingest Data](defending-azure/03-ingest-data.md) | Installing data connectors and a data collection rule for the VM | Complete |
| 4 | [Detect](defending-azure/04-detect.md) | Next step: analytics rules that turn honeypot traffic into alerts | Complete |
| 5 | [Investigate](defending-azure/05-investigate.md) | Next step: triaging the incidents those rules create | Complete |

### Section 2: KQL

| # | Room | Where it shows up in the honeypot lab | Status |
| --- | --- | --- | --- |
| 1 | [Introduction](defending-azure/kql/01-introduction.md) | The query language behind the lab's log searches | Complete |
| 2 | [Basic Queries](defending-azure/kql/02-basic-queries.md) | Filtering, counting, and charting SecurityEvent logs, like the honeypot's sign-in attempts | Complete |
| 3 | [Advanced Queries](defending-azure/kql/03-advanced-queries.md) | Joining and reshaping tables, parsing EventData, and hunting unapproved software and missing patches | Complete |

### Section 3: Microsoft XDR

| # | Room | Where it shows up in the honeypot lab | Status |
| --- | --- | --- | --- |
| 1 | [Introduction](defending-azure/xdr/01-introduction.md) | Sentinel only saw the VM's logs; Defender XDR would tie those to identity, email, and cloud signals in one place | Complete |
| 2 | [Defense Evasion](defending-azure/xdr/02-defense-evasion.md) | I turned the VM's firewall off on purpose; attackers make the same "impair defenses" move, and tamper protection is built to stop it | Complete |
| 3 | Privilege Escalation | What an attacker would try after getting into the VM: going from a normal account to admin | Not started |
| 4 | Lateral Movement | How an attacker could hop from the exposed VM to other machines on the same virtual network | Not started |
| 5 | Execution | Running malicious scripts or programs on the VM once inside | Not started |
| 6 | Credential Access | The failed RDP sign-ins flooding the honeypot are brute-force attempts, a credential access technique | Not started |

### Section 4: Azure Security Challenges

Red- and blue-team challenges: finding and exploiting attack paths in Azure, the attacker's side of the environment I defended in Part 1.

| # | Room | Status |
| --- | --- | --- |
| 1 | MS Sentinel: Just Looking | Not started |
| 2 | Azure: DevSecOps | Not started |
| 3 | Azure: Eyes Wide Shut | Not started |
| 4 | Azure: Hoppity Hop | Not started |
| 5 | Azure: Tapper | Not started |

## Skills practiced

- Onboarding Microsoft Sentinel to a Log Analytics workspace
- Assigning Sentinel RBAC roles by SOC tier
- Installing Content hub solutions and connecting data connectors
- Creating and tuning scheduled analytics rules from templates, including MITRE ATT&CK mapping
- Building automation rules (SOAR) that tag incidents
- Triaging, investigating, and escalating incidents as a SOC Level 1 analyst
- Writing KQL queries to filter, join, parse, summarize, and chart security logs
- Investigating Defender XDR cases: reading process trees, mapping alerts to MITRE ATT&CK, and spotting tampering
- Reviewing Unified RBAC roles, permission groups, and assignments for least privilege

## Screenshots

Sentinel screenshots live in [`images/`](images/). KQL and XDR screenshots sit next to their notes in [`kql/`](kql/) and [`xdr/`](xdr/).

