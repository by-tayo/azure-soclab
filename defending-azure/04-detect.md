# Microsoft Sentinel Detect

Room 4 of 5. Turning ingested logs into detections with analytics rules.

## Analytics rules

Nobody can comb raw logs by hand, so Sentinel uses analytics rules: when a rule's conditions are met, it flags a threat that analysts see as an incident.

You rarely write rules from scratch (that takes deep Sentinel and KQL experience). Microsoft provides rule templates built on known threats, common attack vectors, and suspicious activity chains. You configure a template for your environment to make it an active rule.

### How it flows

1. Pick a rule template and configure it for your environment.
2. Once enabled, the rule checks the environment on a schedule.
3. When it triggers, it records alerts. AI-assisted correlation groups related alerts into incidents.
4. SOC Tier 1 analysts (mostly) triage the incidents.

### What a well-tuned rule can reveal

- Where the attack came from
- Which resources were compromised
- What data may have been lost
- The incident timeline

### Use cases

- Spotting compromised accounts
- User behavior analysis for suspicious patterns
- Network traffic analysis for attack trends
- Catching data exfiltration
- Catching insider threats
- Incident investigation and management
- Threat hunting

## Analytics page and rule types

Sentinel > Analytics has three tabs:

| Tab | What's there |
| --- | --- |
| Active rules | Rules enabled and running in your environment |
| Rule templates | Starting points; run one through the wizard to enable it |
| Anomalies | Unusual entity behavior over time |

Filter rules by rule type, data source, and MITRE tactics and techniques. Selecting a rule shows its description and data sources.

![Analytics page: tabs and rule list (1), rule attributes (2), selected rule details (3)](images/04-analytics-page.png)

1. **Tabs and rule list:** Active rules, Rule templates, Anomalies, with severity and name for each rule.
2. **Attributes:** rule type, data sources, MITRE tactics and techniques, and source name.
3. **Details pane:** the selected rule's severity, content source, rule type, description, data sources, and MITRE mapping.

Rule types you can filter by:

![Rule type filter](images/04-rule-type-filter.png)

| Rule type | How it works |
| --- | --- |
| Scheduled | Most common. Runs on a schedule you set (every X minutes, hours, or days). Query logic is visible and editable, which is why the room focuses on it |
| NRT (Near-Real-Time) | Very responsive; runs every minute |
| Fusion | ML correlation engine that combines many low-fidelity alerts and events into high-fidelity incidents for multistage attacks. On by default |
| ML Behavior Analytics | Microsoft's proprietary ML; logic hidden. Only one rule per template |
| Threat Intelligence (MDTI) | Not customizable. Matches CEF, Syslog, and Windows DNS logs against Microsoft's domain, IP, and URL indicators. Very high-fidelity alerts |
| Microsoft Security | Listed as a filter option; not detailed in the room |

## Analytics rule wizard

Path: Sentinel > Analytics > Rule templates > pick a template > Create rule. The wizard is how you customize a template. Most defaults can stay; tweak what fits your environment.

![Selecting a template and clicking Create rule](images/04-create-rule-from-template.png)

| Tab | What you set |
| --- | --- |
| General | Rule details and description; MITRE ATT&CK tactic and technique mapping |
| Set rule logic | The KQL query (beginners usually leave it alone) and Query scheduling: how often it runs and how far back it looks |
| Incident settings | Turn incident creation on or off; group alerts to cut noise |
| Automated response | The SOAR side: automation that runs when the rule fires |

Rules create alerts, not incidents. Incident settings decides whether those alerts become incidents for Tier 1 to work.

### Wizard tabs, example: User Assigned New Privileged Role

**General:** name, description, severity, MITRE tactics and techniques, and status.

![Wizard General tab](images/04-wizard-general.png)

**Set rule logic:** the KQL rule query, plus Query scheduling (how often it runs and how far back it looks).

![Wizard Set rule logic tab](images/04-wizard-rule-logic.png)

**Incident settings:** turn on incident creation from this rule's alerts, and optionally group related alerts into one incident.

![Wizard Incident settings tab](images/04-wizard-incident-settings.png)

**Automated response:** add automation rules that run when the rule fires.

![Wizard Automated response tab](images/04-wizard-automated-response.png)

### Automated response

- Triggers: incident created or updated, alert created

  ![Automation rule triggers](images/04-automation-triggers.png)

- Actions: run a playbook, change status or severity, assign an owner, add tags, add a task

  ![Automation rule actions](images/04-automation-actions.png)

## Lab: enable an analytics rule

Scenario: a data connector is connected; enable a rule to start detecting threats. Roles: Microsoft Sentinel Contributor + workspace read/write. Join Lab, Deploy Lab, sign in with MFA.

### Step 1: Create the rule from a template

1. Open the Sentinel workspace (refresh if prompted toward Defender).
2. Content management > Content hub > install Azure Activity.
3. Configuration > Analytics > Rule templates.

   ![Rule templates tab](images/04-lab-rule-templates-tab.png)

   Search "rare subscription-level operations", select it, and click Create rule.

   ![Searching for the rare subscription-level operations template](images/04-lab-search-template.png)

4. General: read the description and expand MITRE ATT&CK to see the tactic and technique mapping.

   ![Rule General tab](images/04-lab-general.png)

   ![MITRE tactics with Persistence and Credential Access selected](images/04-lab-mitre-tactics.png)

5. Set rule logic: read the query and note the SensitiveOperationList array. Editing those values is the easy way to customize the rule.

   ![Rule query with SensitiveOperationList](images/04-lab-rule-logic.png)

   Test with current data simulates how the rule would have fired.

   ![Results simulation](images/04-lab-results-simulation.png)

6. Query scheduling: run every 1 hour, look back 7 days.

   ![Query scheduling set to 1 hour and 7 days](images/04-lab-query-scheduling.png)

7. Incident settings: keep defaults so alerts create incidents (alert grouping is available here).

   ![Incident creation enabled](images/04-lab-incident-settings.png)

8. Skip Automated response for now (it may error). Review + create; validation passes.

   ![Review + create, validation passed](images/04-lab-review-create.png)

9. Active rules > find the new rule > Edit.

   ![Active rule selected with Edit](images/04-lab-active-rule-edit.png)

   Go to Automated response > Add new:
   - Name: Tag Rule
   - Trigger: When incident is created
   - Action: Add tags, tag "subscription"
   - Expiration: default. Apply, then Review + create.

   ![Tag Rule automation rule](images/04-lab-tag-rule.png)

### Step 2: Review the rule

1. Analytics > Active rules > select Rare subscription-level operations in Azure.
2. In the right pane, check rule frequency and period.
   - Screen: low severity, source Content hub, status Enabled.
3. Click Compare with template to see your changes against the template side by side in YAML (frequency, period, entity mappings).

<!-- Screenshot: ![Compare with template](images/04-compare-template.png) -->

## Room questions for review

| Question | Answer |
| --- | --- |
| Must rule templates be configured and enabled before they detect threats? | Yes |
| What do active rules generate when triggered? | Alerts |
| The correlation engine groups related alerts into what? | Incidents |
| Are active rules the ones currently running and generating alerts? | Yes |
| How often do NRT rules run? | Every minute |
| Which rule type runs at set intervals? | Scheduled |
| What do you use to customize a rule template? | Analytics rule wizard |
| Where in the wizard do you set how often a rule runs? | Query scheduling |
| Which wizard tab is Sentinel's SOAR side? | Automated response |

---

Previous: [Ingest Data](03-ingest-data.md) · [Index](README.md) · Next: [Investigate](05-investigate.md)
