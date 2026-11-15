# TryHackMe: Defending Azure — Microsoft Sentinel

My study notes from the Microsoft Sentinel section of TryHackMe's [Defending Azure](https://tryhackme.com/path/outline/defendingazure) path, written in my own words. I worked through these rooms to reinforce what I first built hands-on in the [honeypot SIEM lab](../README.md).

## Rooms

| # | Room | What it covers | Status |
| --- | --- | --- | --- |
| 1 | [Introduction](01-introduction.md) | SOC roles, SIEM vs SOAR, Sentinel's four pillars, Sentinel vs Defender for Cloud | Complete |
| 2 | [Deploy](02-deploy.md) | Resources vs services, workspace architecture, onboarding Sentinel, roles, data retention | Complete |
| 3 | [Ingest Data](03-ingest-data.md) | Data connectors, Content hub solutions, connecting MDTI threat intel | Complete |
| 4 | [Detect](04-detect.md) | Analytics rules, rule types, the rule wizard, enabling a scheduled rule | Complete |
| 5 | [Investigate](05-investigate.md) | Events vs alerts vs incidents, triage, investigation tools, escalation, closure | In progress (3 lab answers pending) |

## Skills practiced

- Onboarding Microsoft Sentinel to a Log Analytics workspace
- Assigning Sentinel RBAC roles by SOC tier
- Installing Content hub solutions and connecting data connectors
- Creating and tuning scheduled analytics rules from templates, including MITRE ATT&CK mapping
- Building automation rules (SOAR) that tag incidents
- Triaging, investigating, and escalating incidents as a SOC Level 1 analyst

## Screenshots

Lab screenshots live in [`images/`](images/). Each room file has commented-out image placeholders showing where they go.
