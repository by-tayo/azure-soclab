# Microsoft Sentinel Investigate

Room 5 of 5. How to triage, investigate, hand off, escalate, and close incidents in Sentinel. Builds on the earlier rooms: deployment, Content hub solutions, data connectors, and analytics rules (Detect).

## Events, alerts, incidents

| Term | Meaning | House camera analogy |
| --- | --- | --- |
| Event | Any observable change in a system (log entries, status updates). Routine, neither good nor bad | Family coming and going during the day |
| Alert | A notification fired when events cross a threshold; needs a look | A delivery person leaving a package: unusual, could be good or bad |
| Incident | A harmful event that disrupts operations and needs intervention; made of correlated alerts | A masked stranger at night, seen repeatedly, setting off lights, leaving with garage tools |

In Sentinel, the thresholds that turn events into alerts are set in analytics rules (Detect room).

## Managing incidents

### Incidents page

- Counts of open, new, and active incidents
- Incident list, filtered (e.g. last 30 days)
- Right pane for the selected incident: owner, status, severity, evidence (events and alerts), and mapped MITRE tactics and techniques
- View full details opens the full investigation page
- Sentinel isn't the only alert source. Most incidents usually come from connected products like the Microsoft Defender suite.

| Field | Values | Notes |
| --- | --- | --- |
| Owner | Unassigned or a person/group | The owner runs the incident end to end; ownership can be handed off any time |
| Status | New, Active, Closed | Triage starts by assigning yourself and moving New to Active |
| Severity | Informational, Low, Medium, High | Set by the rule or source that fired it; change it only if it's wrong |

From the right pane you can also add tags and Investigate, Run playbook, Create automation rule, or Create team.

### Incident details page

Top of the page: Logs (opens a Log Analytics query), Tasks (assigned work), Activity log (every action taken).

### Incident tasks

Predefined checklists for triage, investigation, and remediation. They standardize the process so every analyst on every shift handles incidents the same way and meets SLAs. Senior analysts or SOC management write them, drawing on frameworks like NIST, past incidents, or vendor guidance.

## Investigation tools

| Tool | What it's for |
| --- | --- |
| Incident timeline | Shows the attacker's activity in order; filter alerts by severity or tactic |
| Link to LA | Opens the Log Analytics query for one alert without leaving the incident page |
| Entities | Data items Sentinel recognizes in alerts: account, host, IP address, URL, malware, process. Enrichment playbooks can add context, like IP geolocation via an API such as IP-API |
| Investigate (graph) | A visual map of alerts, entities, and how they connect. Hover an entity for exploration queries that dig further |

What these tools turn up shapes how you remediate and close the incident.

## Closing incidents

Status flow: New (auto-set when created) → Active (while you investigate) → Closed (resolved). Closing asks for a classification:

| Classification | Use it when | Examples |
| --- | --- | --- |
| True Positive: suspicious activity | The root cause was a real threat | |
| Benign Positive: suspicious but expected | Real activity, not malicious | Pen tests, red team, elevating privileges to push updates |
| False Positive: inaccurate data | The incident's data is wrong; the rule may need tuning | Wrong account or IP |
| False Positive: incorrect alert logic | The rule flagged normal activity | Service principals with odd-looking routines; scans from known IPs; internal IPs slipping through a private-IP exclusion |
| Undetermined | Not enough info to find the cause | Use rarely; aim for a definite root cause |

### Getting rid of false positives

- Automation rules: add exceptions without touching the analytics rule.
- Edit the scheduled analytics rule: for detailed, permanent exceptions.

## Lab: triage, investigate, escalate

Scenario: as SOC Level 1, enabled analytics rules are now raising incidents. Take one, investigate it, and escalate to Level 2. Roles: Microsoft Sentinel Contributor + Log Analytics Contributor. Join Lab, Deploy Lab, sign in with MFA. Deployment and log ingestion can take up to 15 min (check Resource groups > your group > Settings > Deployments).

### Step 1: Take ownership

1. Sentinel workspace > Threat management > Incidents. If a prompt points you to Defender, refresh to stay in the Azure portal.
2. Expect 3 new incidents (they may take a while to show up). Read each description in the right pane.
3. Pick the Solorigate incident, assign it to your lab user, and change status New → Active.
   - Screen: Solorigate Network Beacon, incident 3, starts Unassigned, New, High severity.

Solorigate (SolarWinds) is very complex; the lab uses it only to practice Sentinel's incident features.

<!-- Screenshot: ![Solorigate incident assigned and Active](images/05-solorigate-owner.png) -->

### Step 2: Review the details

1. View full details. The Activity log tab shows your ownership changes.
2. In the Incident timeline, select an alert to see its details in the flyout. That's one alert feeding the incident.
3. Click Link to LA to see the raw events behind the alert in a Logs pane on the same page.
4. Note the IP address in the logs. Close the Logs pane, open Entities, and select the IP to see its geolocation.
5. That's enough evidence to escalate.

<!-- Screenshot: ![IP entity geolocation](images/05-ip-entity.png) -->

### Step 3: Escalate to Level 2

1. Add an incident task for Level 2 threat hunting and Save.
2. Reassign the incident to the SOC Tier-2 Analysts group.

## Room questions for review

| Question | Answer |
| --- | --- |
| A normal, point-in-time activity, neither good nor bad, is called? | Event |
| A harmful event that disrupts operations and needs investigation is called? | Incident |
| Is Sentinel the only product feeding incidents? | No |
| What keeps SecOps running smoothly and efficiently? | Process standardization |
| What helps make sure every incident gets the same treatment? | Incident tasks |
| Which link shows an alert's logs without leaving the incident details page? | Link to LA |
| Which queries deepen a graphical investigation? | Exploration queries |
| An incident turns out to be red team activity. Closure classification? | Benign Positive |
| How do you remove a false positive without editing the analytics rule? | Automation rule |
| What do you classify a real threat as? | True Positive |

### Lab questions

| Question | Answer |
| --- | --- |
| MITRE tactic for the Solorigate incident? | Command and Control |
| In "Sign-ins from IPs that attempt sign-ins to disabled accounts", which IP entity is involved? | 175.45.176.99 |
| Which country is that IP geolocated to? | TBD |
| From the alert logs, which disabled account was targeted? | TBD |
| How many login attempts hit that disabled account? | TBD |

---

Previous: [Detect](04-detect.md) · [Index](README.md)
