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

![Incidents page: counts (1), incident list (2), owner/status/severity (3), evidence (4)](images/05-incidents-page.png)

1. **Counts:** open, new, and active incidents.
2. **Incident list:** filtered by time range (e.g. last 30 days).
3. **Incident management:** owner, status, and severity for the selected incident.
4. **Evidence:** the events and alerts behind the incident.

The right pane also shows the mapped MITRE tactics and techniques. View full details opens the full investigation page.

![Tactics and View full details](images/05-incident-tactics.png)

Sentinel isn't the only alert source. Most incidents usually come from connected products like the Microsoft Defender suite.

![Alert product name filter](images/05-alert-product-filter.png)

| Field | Values | Notes |
| --- | --- | --- |
| Owner | Unassigned or a person/group | The owner runs the incident end to end; ownership can be handed off any time |
| Status | New, Active, Closed | Triage starts by assigning yourself and moving New to Active |
| Severity | Informational, Low, Medium, High | Set by the rule or source that fired it; change it only if it's wrong |

![Assign to me](images/05-assign-to-me.png)

![Status dropdown](images/05-status-dropdown.png)

From the right pane you can also add tags and Investigate, Run playbook, Create automation rule, or Create team.

![Tags and Actions menu](images/05-tags-actions.png)

### Incident details page

Top of the page: Logs (opens a Log Analytics query), Tasks (assigned work), Activity log (every action taken). The middle shows the incident timeline and entities.

![Incident details page](images/05-incident-details-page.png)

### Incident tasks

Predefined checklists for triage, investigation, and remediation. They standardize the process so every analyst on every shift handles incidents the same way and meets SLAs. Senior analysts or SOC management write them, drawing on frameworks like NIST, past incidents, or vendor guidance.

![Incident tasks](images/05-incident-tasks.png)

## Investigation tools

| Tool | What it's for |
| --- | --- |
| Incident timeline | Shows the attacker's activity in order; filter alerts by severity or tactic |
| Link to LA | Opens the Log Analytics query for one alert without leaving the incident page |
| Entities | Data items Sentinel recognizes in alerts: account, host, IP address, URL, malware, process. Enrichment playbooks can add context, like IP geolocation via an API such as IP-API |
| Investigate (graph) | A visual map of alerts, entities, and how they connect. Hover an entity for exploration queries that dig further |

**Incident timeline:** select an alert to see its details in a flyout.

![Timeline alert flyout](images/05-timeline-alert.png)

**Link to LA:** opens the events behind an alert in a Logs pane on the same page.

![Link to LA](images/05-link-to-la.png)

![Logs pane with the alert's events](images/05-logs-disabled-accounts.png)

This example is the disabled-account sign-in incident: IP 175.45.176.99 made 4 login attempts against one disabled account, johns@m365x816222.onmicrosoft.com.

**Entities:** select an entity, like an IP, to see details such as geolocation. Here, 175.45.176.99 from the same incident resolves to Pyongyang, Korea (north).

![175.45.176.99 geolocated to Korea (north)](images/05-ip-entity-geolocation.png)

**Investigate (graph):** click Investigate to open the graph, then hover an entity for exploration queries.

![Investigate button](images/05-investigate-button.png)

![Investigation graph](images/05-investigation-graph.png)

![Exploration queries](images/05-exploration-queries.png)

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

   ![Three new incidents](images/05-my-lab-incidents.png)

3. Pick the Solorigate Network Beacon incident and assign it to yourself.

   ![Assigning the Solorigate incident to me](images/05-lab-assign-to-me.png)

4. Change status from New to Active.

   ![Setting status to Active](images/05-lab-status-active.png)

Solorigate (SolarWinds) is very complex; the lab uses it only to practice Sentinel's incident features.

### Step 2: Review the details

1. View full details. The incident is now Active with you as owner, mapped to Command and Control.

   ![Solorigate incident details](images/05-lab-incident-details.png)

   The Activity log tab shows your ownership and status changes.

   ![Activity log](images/05-lab-activity-log.png)

2. In the Incident timeline, select an alert to see its details in the flyout. That's one alert feeding the incident.

   ![Solorigate alert flyout](images/05-lab-timeline-alert.png)

3. Click Link to LA to see the raw events behind the alert in a Logs pane on the same page.

   ![Link to LA on the Solorigate alert](images/05-lab-link-to-la.png)

   ![Logs pane showing the DNS lookup to avsvmcloud.com](images/05-lab-logs.png)

4. Note the IP address in the logs. Close the Logs pane, open Entities, and select the IP to see its geolocation.

   ![Incident entities: an IP and a domain](images/05-lab-entities.png)

   The Solorigate IP, 17.81.146.1, resolves to Dongguan, China. This is a different IP from the disabled-account incident.

   ![17.81.146.1 geolocated to China](images/05-lab-ip-geolocation.png)

5. That's enough evidence to escalate.

### Step 3: Escalate to Level 2

1. Open Tasks > Add task. Create a Level 2 threat hunting task and Save.

   ![Incident tasks, Add task](images/05-lab-tasks.png)

   ![Threat Hunting task](images/05-lab-add-task.png)

2. Reassign the incident to the SOC Level 2 analysts group.

   ![Reassigning to SOC LVL 2 Analyst](images/05-lab-escalate.png)

### My lab session

My own run of the lab (workspace `eastus-sentinel-11304100`). The three incidents arrived as New (Step 1 screenshot). After triage, all three were Active, and the disabled-account sign-in incident was assigned to me with 175.45.176.99 as its entity:

![My lab: all three incidents Active](images/05-my-lab-all-active.png)

The same incidents also show up in the Microsoft Defender portal, where they're called cases:

![The incidents as active cases in Microsoft Defender](images/05-my-lab-defender-cases.png)

Opening the Solorigate case in Defender shows it assigned to me, with its 5 alerts and an attack graph linking the IP 17.81.146.1 and the domain avsvmcloud.com:

![Solorigate case and attack graph in Microsoft Defender](images/05-my-lab-defender-attack-graph.png)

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
| Which country is that IP geolocated to? | Korea (north), as shown on the entity page |
| From the alert logs, which disabled account was targeted? | johns@m365x816222.onmicrosoft.com |
| How many login attempts hit that disabled account? | 4 |

---

Previous: [Detect](04-detect.md) · [Index](README.md)
