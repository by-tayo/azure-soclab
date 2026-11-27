# Microsoft Sentinel Deploy

Room 2 of 5. Sentinel can't run on its own: you first create a Log Analytics workspace, then switch Sentinel on for it.

## Azure resource vs Azure service

Sentinel is a service, not a resource: it rides on top of a Log Analytics workspace, which is the resource.

| | Azure resource | Azure service |
| --- | --- | --- |
| Do you create it? | Yes, it's an instance you spin up | No, Azure already provides it |
| What it uses | Compute, networking, or storage | Nothing on its own; it's added to or enabled on a resource to give it extra features |
| Examples | Lab machine, Azure Storage, Log Analytics workspace | Microsoft Sentinel, Azure Policy, Entra ID |

Memory hook: the workspace is the cupcake, Sentinel is the frosting. You need both for the full experience.

## Architecture options

How many workspaces you run, and how you arrange them, decides your Sentinel architecture. The Log Analytics workspace (LAW) is the core piece: it's where the logs live.

| Option | How it works | Upside | Downside |
| --- | --- | --- | --- |
| Single tenant, one workspace | Every resource sends logs to one central workspace | One view of everything; all logs in one place | Logs cross Azure regions, which adds bandwidth cost and can break data residency rules |
| Single tenant, regional workspaces | A separate workspace in each region | Fixes the cross-region cost and residency problems | No single view; access control and retention have to be managed workspace by workspace |
| Multi-tenant | Workspaces sit in tenants other than your home tenant | Lets one security org watch other orgs' Sentinel deployments | (not covered in the room) |

A typical multi-tenant case is a cloud service provider monitoring its customers.

### What shapes the design

- Tenancy
- Compliance
- Region
- Access

## What a Log Analytics workspace does

The workspace is the foundation Sentinel stands on: it gathers, stores, and lets you analyze log data so Sentinel can turn it into detections.

| Job | What it means |
| --- | --- |
| Collect | A central repository for logs from devices, servers, apps, and cloud services. Azure sources include Defender for Cloud, Entra ID, and Azure Monitor; non-Azure sources come in through agents or connectors |
| Store | Keeps logs in a structured format (the Log Analytics data model) built for fast queries over large volumes. How long data stays depends on your retention settings, which matters for historical analysis and compliance |
| Query | You analyze the data with KQL to find patterns, anomalies, and possible threats |
| Visualize | Built-in charts and dashboards show query results, trends, and areas that need attention |
| Feed Sentinel | Sentinel uses the stored data for detection, hunting, and investigation, adding machine learning, behavior analytics, and threat intel |

### Sentinel workspace vs Log Analytics workspace

Same thing. A "Microsoft Sentinel workspace" is just a Log Analytics workspace that has Sentinel turned on. In cupcake terms, the frosting is on.

## Deploying Sentinel

You need the Microsoft Sentinel Contributor role on the resource group that holds the workspace. A workspace must exist before Sentinel can be added to it.

### Part 1: Create the workspace

1. In the Azure portal, search "Sentinel" and open Microsoft Sentinel.
2. With no Sentinel-enabled workspace yet, choose Create Microsoft Sentinel.
3. Choose Create a new workspace.
4. Fill in the fields below, then Review + Create, then Create.

| Field | What to enter |
| --- | --- |
| Subscription | Pick from the dropdown |
| Resource group | Pick from the dropdown |
| Name | Your name for the workspace |
| Region | Where the ingested logs will physically live. Choose carefully: it can't be changed after creation, and data residency rules may dictate it |

### Part 2: Add Sentinel

1. Select the new workspace and choose Add.
2. Wait a moment; Sentinel is then ready to use.

## Sentinel roles

The first three roles stack: each one can do everything the role above it can, plus more. SOC members get one or a mix of these, but never the last one.

| Role | Can do | Typical holder |
| --- | --- | --- |
| Microsoft Sentinel Reader | See data, incidents, workbooks, and other Sentinel resources | Stakeholders, SOC managers |
| Microsoft Sentinel Responder | Reader access, plus manage incidents (for example, assign or dismiss them) | Security analysts and incident responders, usually SOC Level 1 |
| Microsoft Sentinel Contributor | Responder access, plus install or update Content hub solutions and create or edit workbooks, analytics rules, and other resources | Security engineers and Fusion Analytics team, usually SOC Level 2 |
| Microsoft Sentinel Playbook Operator | List, view, and manually run playbooks | Automation team, usually SOC Level 1 |
| Microsoft Sentinel Automation Contributor | Lets Sentinel itself attach playbooks to automation rules | Not for user accounts |

Best practice: assign these roles on the resource group that holds the Sentinel workspace, since other resources there may support Sentinel too.

## Settings and data retention

Because Sentinel sits on a workspace, you manage two sets of settings: Sentinel's own and the workspace's. Some Sentinel changes are really made in the workspace settings.

### Data retention

- Default retention is 31 days. Policy or governance rules may require keeping data longer.
- Sentinel bills by the volume of data ingested for analysis, so keeping more data costs more.
- The trade-off: more retained data means more context for accurate threat analysis.
- Logs can grow fast as you add data connectors, so check usage regularly.

### Where to find it

1. Microsoft Sentinel > pick the workspace > Configuration > Settings.
2. Open Workspace settings (retention lives in the underlying workspace).
3. Under Settings, open Usage and estimated costs to change retention.

## Lab recap

Scenario: as a new Security Engineer associate on a SOC team, onboard Sentinel because policy requires a SIEM. The lab account has Log Analytics Contributor and Microsoft Sentinel Contributor.

1. Sign in to the Azure portal with the lab credentials (set up MFA when prompted; lab access lasts 1 hour).
2. Search "Sentinel", open Microsoft Sentinel, choose Create Microsoft Sentinel. With no workspace yet, the page shows "No workspaces found", so choose Create a new workspace.

   ![Add Microsoft Sentinel to a workspace, no workspaces found](images/02-create-workspace.png)

3. Create the workspace with the lab's subscription, resource group, name, and region (East US in the walkthrough), then Review + Create. The deployment page confirms it's complete and shows the subscription and resource group it landed in.

   ![Log Analytics workspace deployment complete](images/02-workspace-deployed.png)

4. Go back to the Add Microsoft Sentinel to a workspace page and refresh. The new workspace is listed with its location, resource group, and subscription.

   ![New workspace listed and ready for Sentinel](images/02-workspace-listed.png)

5. Select it and choose Add; accept the free trial message (Sentinel offers a 31-day free trial).
6. Look over News & guides > Get started. Its first suggestion is to install a Content hub solution, which is the next room.

   ![Sentinel Get started page](images/02-get-started.png)

7. Open General > Overview. Expect no data connectors or incidents yet, since the deployment is brand new.

   ![Sentinel Overview showing 0 incidents](images/02-overview-no-incidents.png)

> **Portal change:** the Add Microsoft Sentinel page now shows a banner saying new Sentinel workspaces created by authorized users are automatically onboarded and redirected to the Microsoft Defender portal. That's why later labs sometimes prompt you toward Defender; refresh to stay in the Azure portal.

## Room questions for review

| Question | Answer |
| --- | --- |
| Is Sentinel a resource or a service? | Service |
| What cost comes from logs crossing Azure regions? | Bandwidth costs |
| A workspace that pools logs from many sources acts as a what? | Centralized repository |
| What do you call a workspace once Sentinel is turned on? | Microsoft Sentinel workspace |
| Which permission lets you enable Sentinel? | Microsoft Sentinel Contributor |
| Must a workspace exist before you onboard Sentinel? | Yes |
| Which workspace setting decides where log data lives? | Region |
| Is every Log Analytics workspace a Sentinel workspace? | No |
| What do you create before onboarding Sentinel? | Log Analytics workspace |
| Which role lets an incident responder assign and dismiss incidents? | Microsoft Sentinel Responder |
| Which role lets a security engineer enable Content hub solutions? | Microsoft Sentinel Contributor |
| Which role gives a CISO visibility without managing anything? | Microsoft Sentinel Reader |
| How many sets of settings does Sentinel involve? | 2 |
| Can you reach retention settings from the Sentinel workspace settings? | Yes |
| Which settings area holds data retention? | Usage and estimated costs |

---

Previous: [Introduction](01-introduction.md) · [Index](README.md) · Next: [Ingest Data](03-ingest-data.md)
