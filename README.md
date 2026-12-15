# TryHackMe: Defending Azure

My study notes from TryHackMe's [Defending Azure](https://tryhackme.com/path/outline/defendingazure) path, written in my own words. I worked through these rooms to reinforce what I first built hands-on in the [honeypot SIEM lab](../README.md).

## Section 1: Microsoft Sentinel

| # | Room | What it covers | Status |
| --- | --- | --- | --- |
| 1 | [Introduction](defending-azure/01-introduction.md) | SOC roles, SIEM vs SOAR, Sentinel's four pillars, Sentinel vs Defender for Cloud | Complete |
| 2 | [Deploy](02-deploy.md) | Resources vs services, workspace architecture, onboarding Sentinel, roles, data retention | Complete |
| 3 | [Ingest Data](03-ingest-data.md) | Data connectors, Content hub solutions, connecting MDTI threat intel | Complete |
| 4 | [Detect](04-detect.md) | Analytics rules, rule types, the rule wizard, enabling a scheduled rule | Complete |
| 5 | [Investigate](05-investigate.md) | Events vs alerts vs incidents, triage, investigation tools, escalation, closure | Complete |

## Section 2: KQL

| # | Room | What it covers | Status |
| --- | --- | --- | --- |
| 1 | [Introduction](defending-azure/kql/01-introduction.md) | Sentinel integrations, what KQL is, the Logs query editor, a first example query | Complete |
| 2 | [Basic Queries](defending-azure/kql/02-basic-queries.md) | where, sort, search, let, time functions, summarize, render, SQL to KQL cheat sheet, timadmin lab | Complete |
| 3 | [Advanced Queries](kql/03-advanced-queries.md) | | Not started |

## Skills practiced

- Onboarding Microsoft Sentinel to a Log Analytics workspace
- Assigning Sentinel RBAC roles by SOC tier
- Installing Content hub solutions and connecting data connectors
- Creating and tuning scheduled analytics rules from templates, including MITRE ATT&CK mapping
- Building automation rules (SOAR) that tag incidents
- Triaging, investigating, and escalating incidents as a SOC Level 1 analyst

## Screenshots

Sentinel screenshots live in [`images/`](images/), and KQL screenshots in [`kql/images/`](kql/images/).
