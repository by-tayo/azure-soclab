# Microsoft XDR: Introduction

Room 1 of 6 in the Microsoft XDR section. What XDR is, how it compares to EDR, how Microsoft Defender XDR fits together, access control with Unified RBAC, and a hands-on tour of the Defender portal.

## What XDR is

Extended Detection and Response (XDR) pulls security data from across an organization into one platform: endpoints, network, email, identities, and cloud. Instead of separate tools that each see one piece, XDR correlates everything so detection, investigation, and response happen in one place.

What that gets you:

- Better visibility into threats that cross more than one system
- Faster incident response
- Deeper forensics and threat hunting from a single console

## EDR vs XDR

EDR (Endpoint Detection and Response) watches devices. XDR takes the same idea and stretches it across every layer.

| | EDR | XDR |
| --- | --- | --- |
| **Scope** | Endpoints only (laptops, desktops, servers) | Endpoints plus email, identities, network, cloud workloads, and more |
| **Data** | Collected from endpoints | Collected and correlated across many security layers |
| **Visibility** | Activity on each individual endpoint | End-to-end view of the whole environment |
| **Detection** | Endpoint behavior and signatures | Analytics and behavior patterns across domains |
| **Response** | Endpoint actions, like isolating a device or killing a process | Coordinated, often automated actions across layers, like blocking an email, isolating a device, and revoking access together |
| **Use cases** | Malware, ransomware, insider threats on a device | Advanced threats, phishing, cloud and identity attack chains, supply chain risk |
| **Management** | Dedicated endpoint tools and consoles | One console for every domain |

The difference in practice: EDR sees a suspicious process on one laptop. XDR can connect that process to the phishing email that started it and the account it then used, and respond to all three.

## Microsoft Defender XDR

Microsoft Defender XDR is Microsoft's XDR, built to cover both before and after a breach. It combines prevention, detection, investigation, and response across endpoints, identities, email, and apps.

It's cloud-based and uses AI and automation to stop some attacks on its own and restore affected assets. It also works out an attack's full picture: where it got in, what it touched, and what it's still affecting.

It draws signals from these products (and more):

- Microsoft Defender for Endpoint
- Microsoft Defender for Office 365
- Microsoft Defender for Identity
- Microsoft Defender for Cloud Apps
- Microsoft Defender Vulnerability Management
- Microsoft Defender for Cloud
- Microsoft Entra ID Protection

### Architecture: where the signals come from

![Microsoft Defender XDR architecture: each Defender product feeding shared signals into one platform (diagram from the TryHackMe room)](xdr-01-architecture.png)

Each product feeds its signals into Defender XDR, which turns them into one incident queue, automated response, self-healing for devices, identities, and mailboxes, cross-product hunting, and threat analytics.

| Component | Watches | Feeds Defender XDR with |
| --- | --- | --- |
| **Defender for Office 365** | Email, links (URLs), and collaboration tools; Exchange Online Protection (EOP) screens incoming mail and attachments first | Email threat signals |
| **Defender for Identity** | On-premises AD DS domain controllers, AD FS, AD CS, and Entra Connect servers | Signals that catch compromised accounts moving laterally across on-prem devices |
| **Defender for Endpoint** | Organization devices; provides EDR, antivirus, and vulnerability management | Device signals |
| **Defender for Cloud Apps** | Sanctioned and unsanctioned cloud app usage | Cloud app signals, plus protection for data moving between the network and those apps |
| **Entra ID Protection** | Sign-in attempts, scored for risk | Risk data; Conditional Access uses it to allow or block sign-ins |

Entra ID Protection isn't part of the Defender suite. It runs separately but still shares its signals with Defender XDR.

### How Defender XDR works

1. **Collect and correlate.** Data from endpoints, identities, email, and cloud apps is gathered, enriched, and correlated in real time so analysts can prioritize what matters.
2. **Detect.** Analytics, machine learning, and Microsoft's global threat intelligence look for known and new threats, indicators of compromise (IOCs), and unusual behavior, early enough to see the full chain of a multi-stage attack.
3. **Respond automatically.** Automated Investigation and Remediation (AIR) handles supported endpoints and mailboxes. Automatic Attack Disruption stops lateral movement or ransomware while it's happening. Containment actions include isolating machines, revoking tokens, disabling compromised accounts, and blocking malicious apps.
4. **Hunt.** Advanced hunting runs KQL queries across every connected Defender product from one interface.
5. **Orchestrate.** It connects to Microsoft Sentinel for wider incident management, with auto-tagging, alert prioritization, and role-based access control (RBAC) to keep triage efficient.

### Following one attack through the products

![Attack chain from phishing email to data theft, with the Defender product covering each stage (diagram from the TryHackMe room)](xdr-01-attack-chain.png)

A phishing email lands in an employee's inbox. They open the attachment, malware installs on their device, the attacker takes over their identity, moves laterally, and finally steals data. Each Defender product covers a different stage, and some stages are covered by more than one.

| Stage | Product | How it helps |
| --- | --- | --- |
| Phishing email arrives | Defender for Office 365 (Exchange Online Protection) | Spots phishing and uses mail flow (transport) rules to keep it out of the inbox |
| User opens the attachment | Defender for Office 365 | Safe Attachments and Safe Links check files and URLs, then block or defuse anything harmful |
| Malware installs | Defender for Endpoint | Finds and fixes device and network vulnerabilities before they can be exploited |
| Attacker takes the identity and moves laterally | Defender for Identity | Flags sudden changes to on-prem accounts, like unauthorized privilege escalation or risky lateral movement, and points out weak spots such as unconstrained Kerberos delegation |
| Data is stolen | Defender for Cloud Apps | Detects impossible travel, credential theft, unusual downloads or sharing, and suspicious email forwarding, then alerts the team |

### Defender XDR settings

Each product has its own settings, but Defender XDR's own settings live under **Setup & configuration → Settings → Microsoft Defender**. What you can see depends on your permissions.

![Microsoft Defender XDR settings page, from an earlier version of the portal](xdr-01-settings.png)

| Setting | What it controls |
| --- | --- |
| Email notifications | Emails for incidents, response actions, and threat analytics reports |
| Permissions and roles | One place to manage access across Microsoft security products (covered in the next room) |
| Streaming API | Sends event data to Azure Event Hubs or Azure Storage, for dashboards, data processing, a third-party SIEM, or long-term retention |
| Asset rule management | Rules that decide which actions apply to which assets |
| Alert tuning | Tunes or suppresses alerts ahead of time (formerly called alert suppression) |
| Critical asset management | Sets how critical each asset is, using built-in or custom classifications |
| Identity automated response | Excludes users from automated response actions; only shows up when Defender for Identity is set up, so it's not in the lab |

### Access control

Who can see and change Defender's security controls matters: least privilege keeps a compromised or careless account from doing damage. There are three ways to manage access, from broadest to most precise.

**1. Microsoft Entra global roles (default).** These roles get access to Defender XDR settings, features, and security controls as a group:

- Global Administrator
- Security Administrator
- Security Operator
- Global Reader
- Security Reader

**2. Custom roles per product.** For finer control, admins can build a role for one Defender product. For example, a Defender for Endpoint role can limit what someone may change on endpoint devices, and a Defender for Office 365 role can limit which email and collaboration settings they can touch.

To look at them: **Setup & configuration → Permissions**, then **Roles** under the product. Use the entry under Microsoft Defender XDR; the Endpoints entry opens a separate product area. The lab is look-only, so leave every role as it is.

![Permissions page listing Roles under Microsoft Defender XDR and Endpoints](xdr-01-permissions-roles.png)

The idea is to give each role only what it needs. In this example, an "Endpoint Analyst" role can view security operations and vulnerability data, but every remediation and settings permission is left unchecked:

![Add role form for an Endpoint Analyst with view-only permissions](xdr-01-add-role.png)

**3. Microsoft Defender XDR Unified RBAC.** The recommended option when you want one central console for permissions across every Defender product.

### Unified RBAC

Unified RBAC is one permissions system for the whole Defender ecosystem: endpoints, identities, email, cloud apps, and data. Admins manage who can do what from a single interface, based on each person's role.

It only applies to workloads (Defender products) where it's been **activated**. Which workloads appear depends on the tenant's licenses and setup. Activating it is a big switch: any custom roles built in the old per-product model stop granting access to those services.

There are **two navigation routes** to check which workloads are active. The lab is read-only, so leave every switch alone.

**Route 1: from the Permissions and roles page**

1. In the Defender portal, open **Setup & configuration → Permissions** (select **Show navigation** first if the menu is collapsed).
2. Select **Roles** under Microsoft Defender XDR.
3. Click **Activate workloads** on the banner, read each workload's status, and close the pane. If the banner was dismissed, the gear beside **Learn more** opens the same pane.

![Permissions and roles banner with Activate workloads, and the gear beside Learn more](xdr-01-activate-workloads-banner.png)

![Activate unified role-based access control pane, with every workload Not active](xdr-01-activate-urbac.png)

The gear in the upper right of the page, labeled **Workload settings**, is a second control on the same route and opens the same activation settings.

**Route 2: from Defender XDR settings**

1. Open **Setup & configuration → Settings → Microsoft Defender**.
2. Select **Permissions and roles**.
3. Review the workloads. In the lab they all show **Not active**, and the switches are greyed out.

Microsoft's [Unified RBAC permission details](https://learn.microsoft.com/en-us/defender-xdr/custom-permissions-details) page lists every permission that can be assigned.

### The Defender portal

Analysts work in the Microsoft Defender portal. The main areas:

- **Cases** (under Investigation & response): related alerts grouped together for investigation
- **Advanced hunting**: KQL queries across event data
- **Actions & submissions**: approved response actions and reviews (some are disabled in the read-only lab)
- **Threat intelligence**: current threats and how they affect the environment

The navigation menu can be expanded with **Show navigation** or collapsed with **Hide navigation**. Shortcuts vary by account. This lab doesn't need a workspace connection.

![Microsoft Defender portal navigation menu](xdr-01-defender-navigation.png)

### Microsoft Defender XDR vs generic XDR

Generic XDR products connect to more third-party tools, but they usually need extra setup and tuning before their detections work well. Microsoft Defender XDR is built for organizations already on Microsoft products, so the integration, automation, and single console work out of the box in that ecosystem.

## Lab: exploring the Defender portal

The lab account is read-only, so everything here is look, don't touch.

### Step 1: Get around the portal

1. Sign in to the [Microsoft Defender portal](https://security.microsoft.com/) with the lab credentials.
2. Select **Show navigation** to open the full menu (it switches to **Hide navigation** while open). Use the menu text, not the pin icons; pins only change your favorites.
3. **Setup & configuration** at the bottom holds Permissions and Settings. Other Defender products, like Exposure management, Endpoint security, and Email & collaboration security, each have their own section.

![Defender portal home with the full navigation menu open](xdr-01-portal-home.png)

### Step 2: Investigate an incident

An incident (shown as a **case**) groups related alerts so an analyst can decide whether a compromise really happened. Review the evidence before classifying it.

1. Select **Cases**. If that shortcut is missing, go to **Investigation & response → Incidents & alerts → Incidents**. The same heading also has **Alerts**.
2. Set **Last update time** to **6 Months** so the lab case appears (or use the calendar icon by the search box). Keep the default priority filter.

   ![Last update time set to 6 Months](xdr-01-last-update-time.png)

3. Open **Hands-on keyboard attack was launched from a compromised account (attack disruption)**, Case ID 3. Dates and order can vary, so go by the Case ID if the name is cut off.
4. Find each area on the case page once the counts finish loading:

![Case page for Case ID 3, with the seven areas numbered](xdr-01-case-page.png)

| # | Area | What it's for |
| --- | --- | --- |
| 1 | Assignee | Who owns the case |
| 2 | Case menu | Overview, Activities, Similar cases, Comments & Attachments, and Artifacts (Alerts, Assets, Evidence) |
| 3 | Grey pencil (beside refresh) | Opens the form to change case details; read-only in the lab |
| 4 | "..." menu | More actions, like Export case as PDF |
| 5 | Detection & Categories | Active alerts, categories, first and last activity, creation time |
| 6 | Incident graph (in Attack graph) | Links the URLs, accounts, devices, and processes involved |
| 7 | Priority assessment | The priority score; Disruption actions taken below it shows any automated response |

What stands out in this case: a priority score of 100, attack disruption already isolated a device, and the MITRE techniques listed are Account Manipulation (T1098), Remote Services (T1021), and Lateral Movement (TA0008). The triage tasks point to a human-operated attack and Mimikatz, a credential-dumping tool.

### Step 3: Hunt

1. Select **Advanced hunting**. Dismiss any pop-up with **Not now** or **Close**.
2. Open the **Schema** dropdown above the left pane and switch to **Queries** (select **Hide navigation** if names are cut off).
3. Under **Shared queries → Suggested**, double-click **PowerShell downloads**, then **Run query** and check the **Results** tab. It can come back empty, since the query only looks at the last 7 days.

   ![Suggested shared queries, including PowerShell downloads](xdr-01-hunting-queries.png)

4. Below the editor, **Results** shows matching events and **Query history** lists past searches. The time selector may say **Set in query**, because this query sets its own time range.

   ![Time selector reading Set in query](xdr-01-hunting-time.png)

5. **Community queries** has more examples to explore.

### Step 4: Review an existing custom role

This only looks at a role that already exists; nothing gets created or changed.

1. Go to **Setup & configuration → Permissions**, then **Roles** under Microsoft Defender XDR.
2. Open **SOC Analyst T1 (triage)**. Your own lab account is read-only, but the role's checkboxes show what it grants its members. Grey controls just mean you can't edit them.

   ![Custom roles: SOC Responder T2, SOC Analyst T1 (triage), SOC Analyst T1 (read only)](xdr-01-custom-roles-list.png)

3. The role shows **four top-level permission groups**. Use **Edit** beside each group to read its description, hover the info icons for single permissions, and **Cancel** to go back.

| Permission group | Who it's for |
| --- | --- |
| Security operations | Day-to-day operations: responding to incidents and advisories |
| Security posture | The organization's security posture, including Defender Vulnerability Management |
| Authorization and settings | Security and system settings, plus creating and assigning roles |
| Data operations | Operations on data |

![SOC Analyst T1 (triage) role: Security operations custom selected, the other three groups none selected](xdr-01-role-permission-groups.png)

The triage role only has **Security operations** selected, which fits a Tier 1 analyst whose job is reading security data and managing alerts.

The split matters: responding to an alert (Security operations) is a different job from changing settings or handing out access (Authorization and settings), and a T1 triage analyst shouldn't need the second.

4. Scroll to **Assignments**. The assignment is named **Security audit – read only**; check the group count under **Users & groups**.

   ![Assignments section showing Security audit – read only](xdr-01-role-assignment.png)

5. Open the row's **...** menu, choose **Edit assignment**, and read the products under **Data and scope → Data sources**. Then **Cancel**.

   ![Data and scope section listing the assignment's data sources](xdr-01-assignment-data-sources.png)

One role can hold several assignments with the same permissions but different scopes. For example, one assignment could cover every data source, and another could limit a team to Endpoint alerts from Defender for Endpoint only. That keeps the number of roles per admin small.

## Room questions for review

| Question | Answer |
| --- | --- |
| What is EDR (Endpoint Detection and Response) visibility limited to? | Endpoints |
| Which Defender XDR signal focuses on email security? | Microsoft Defender for Office 365 |
| Which query language does Microsoft Defender XDR use for threat hunting? | KQL (Kusto Query Language) |
| Monitoring risky lateral movement is a feature of which Microsoft Defender product? | Defender for Identity |
| Where can security admins exclude users from automated response actions? | Identity automated response |
| From which tab can security admins create custom roles for specific Microsoft Defender products? | Permissions |
| How many navigation routes does this task show for reviewing workload activation? | 2 |
| On the Permissions and roles page, which other option opens the same settings as Activate workloads? | Workload settings |

### Lab questions

| Question | Answer |
| --- | --- |
| Besides Incidents, what other tab is under Incidents & alerts? | Alerts |
| Which option do you click to modify the case details? | Manage case |
| How many permission groups are available? | 4 |
| Which permission group is for security admins in charge of configuring security controls? | Authorization and settings |

---

[Index](../README.md) · Next: [Defense Evasion](02-defense-evasion.md)
