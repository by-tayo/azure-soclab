# Microsoft Sentinel Introduction

Room 1 of 5 in the Microsoft Sentinel section of TryHackMe's Defending Azure path.

## The SOC and the SOC Analyst

A SOC is the central team in charge of defending an organization from threats. SOC analysts are its first line of defense: they watch for security events, dig into them, and act on them. A Microsoft-focused SOC analyst does the same job, but works inside Microsoft's security tools.

### Mission: reduce organizational risk

- Shut down attacks that are happening right now
- Recommend ways to strengthen threat protection
- Escalate policy violations to the people who own them

### Responsibilities by tier

| Tier | Responsibilities |
| --- | --- |
| SOC Level 1 | Monitoring, triage |
| SOC Level 2 | Incident response, threat hunting |
| SOC Level 3 | Advanced threat hunting, threat intelligence (TI) analysis, vulnerability management |

### Prerequisites for the Microsoft SOC Analyst role

- Microsoft 365 basics
- Core knowledge of Microsoft's security, compliance, and identity products
- Comfort with Windows at an intermediate level
- Working knowledge of key Azure services: SQL Database, Storage, VMs, and virtual networks
- Basic scripting concepts

### Tools used to investigate, respond, and hunt

- Microsoft Sentinel
- Microsoft Defender for Cloud
- Microsoft 365 Defender (since renamed Microsoft Defender XDR)
- Third-party security products

## SIEM, SOAR, and Microsoft Sentinel

Sentinel is Microsoft's cloud-hosted platform that handles both jobs at once: SIEM and SOAR.

| Concept | Stands for | Plain-English job | How Sentinel does it |
| --- | --- | --- | --- |
| SIEM | Security Information and Event Management | Merges information management (SIM) and event management (SEM): pulls logs from across the environment and analyzes them in one place | Ingests and queries logs, correlates them or flags anomalies, raises alerts and incidents |
| SOAR | Security Orchestration, Automation, and Response | Ties tools together and automates the response so incidents get handled faster | Playbooks that run responses automatically |

It also layers on analytics and threat intel, so one console covers spotting attacks, seeing threats, hunting, and responding.

## Sentinel's four pillars

Without ingested logs there is no correlation, alerting, threat intelligence, or automated response, so follow the logs through each phase.

```mermaid
flowchart LR
    A["Collect<br/>Data connectors<br/>Log Analytics workspace (KQL)"] --> B["Detect<br/>Workbooks<br/>Analytics rules<br/>Threat hunting (200+ queries)"]
    B --> C["Investigate<br/>Incidents: status, owner, entities<br/>Timeline, investigation maps, comments"]
    C --> D["Respond<br/>Playbooks automate incident management,<br/>enrichment, investigation, remediation"]
```

The room ties alert and incident creation to SIEM and the Respond phase to SOAR. Alert fatigue (too many alerts to investigate real threats well) is why playbook automation is a must.

## When to use Sentinel vs Defender for Cloud

Use Sentinel to monitor and run security operations on event data; use Defender for Cloud (formerly Security Center) to assess posture, compliance, and misconfigurations. They work best together: ingest Defender for Cloud alerts into Sentinel.

| | Microsoft Sentinel | Microsoft Defender for Cloud |
| --- | --- | --- |
| Core job | Watch the environment and run SOC work on its event data | Show how secure the setup is |
| Pick it when you need | Events from many sources (including other clouds) in one place, suspicious activity flagged, SOC tooling without much admin work | Policy compliance checks and misconfiguration findings |

### Security operations Sentinel supports

- Turn logs into visuals
- Spot unusual behavior
- Hunt for threats
- Work security incidents
- Respond to alerts and incidents automatically

### Sentinel's additional features

- Runs in the cloud, so there are no servers to stand up and it scales on its own
- Plugs into Azure services and offers many connectors
- One place to monitor everything
- Automated incident response
- Real-time detection of advanced threats
- Backed by Microsoft's research and machine learning
- Covers hybrid and on-prem environments too

## Key terms

| Term | Meaning |
| --- | --- |
| Alert fatigue | So many alerts pile up that analysts can no longer give real threats proper attention |
| Analytics rules | Detection logic that flags suspicious activity and produces alerts and incidents |
| Data connectors | The intake point for getting data into Sentinel; there are 100+ of them |
| KQL | Kusto Query Language; used to query stored logs and build custom workbooks |
| Log Analytics workspace | The storage where Sentinel keeps ingested logs for analysis |
| Playbooks | Automated workflows that respond to events (the SOAR side) |
| SIEM | Security Information and Event Management |
| SOAR | Security Orchestration, Automation, and Response |
| SOC | Security Operations Center |
| Workbooks | Sentinel's dashboards; use built-in ones or write your own with KQL |

## Room questions for review

| Question | Answer |
| --- | --- |
| Which team is the organization's central defense against threats? | Security Operations Center |
| Which analyst tier usually handles incident response? | SOC Level 2 |
| Other than monitoring, what takes up most of a Level 1 analyst's day? | Triage |
| Sentinel is SIEM plus what? | SOAR |
| Raising alerts and incidents falls under which concept? | SIEM |
| How many pillars does Sentinel's workflow have? | 4 |
| What brings data into Sentinel? | Data connectors |
| Where do ingested logs live? | Log Analytics workspace |
| Workbooks are a type of what? | Dashboards |
| What's the term for analysts being overwhelmed by alerts? | Alert fatigue |
| What are Sentinel's automated workflows called? | Playbooks |
| Analytics rules produce alerts and what else? | Incidents |
| What is the main reason organizations adopt Sentinel for their cloud? | To monitor it |
| Sentinel needs no servers, which makes it what? | Cloud-native |

---

[Index](README.md) · Next: [Deploy](02-deploy.md)
