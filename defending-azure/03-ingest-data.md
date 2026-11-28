# Microsoft Sentinel Ingest Data

Room 3 of 5. To get logs into Sentinel: install a Content hub solution, then connect the data connector it brings.

## Data connectors and the Content hub

### Data connectors

- Pipe log data from a source into Sentinel. Each connector is tied to one source, its data types, and formats, so there are hundreds of them.
- Cover Microsoft and third-party products (e.g. Defender, AWS, Cisco).
- Come two ways: out-of-the-box (OOTB) or packaged inside Content hub solutions.
- Early Sentinel only had standalone connectors; the Content hub came later to group and package them.

### Content hub

- One place to find, install, enable, and manage OOTB content. Usually an admin's first stop after deploying Sentinel.
- Gives in-product search, single-step deployment, and install of OOTB solutions and content.
- Think of it as a SIEM library: content to ingest, monitor, alert, hunt, investigate, and respond.

| Content source | What it is |
| --- | --- |
| Standalone | A single piece of content on its own |
| Solution | A bundle (connectors, workbooks, analytics rules, playbooks) covering a full product, domain, or industry scenario |

Example: in the room, the Microsoft Entra ID solution installs 1 data connector, 63 analytics rules, 11 playbooks, and 2 workbooks. Solutions get updated, so counts grow: version 3.3.20 in my lab had 74 analytics rules and 3 workbooks. No solution installed means no connectors to connect.

## Reading a connector page

Every connector has its own page with its own steps. The parts that matter:

| Section | What it tells you |
| --- | --- |
| Description | What the connector is |
| Data types | Which log tables it fills in the workspace |
| Prerequisites | Permissions you need to connect it |
| Configuration | The setup steps for that connector |

Having a Sentinel role (even Contributor) doesn't guarantee you can connect every connector. Some need extra permissions at other scopes; check Prerequisites and ask your cloud admin if you're short.

## Labs

Both labs use Microsoft Sentinel Contributor + Log Analytics Contributor. Join Lab, then Deploy Lab, then sign in (MFA required).

### Lab 2: Install a Content hub solution

1. Open Microsoft Sentinel and select the workspace.

   ![Sentinel workspace list](images/03-sentinel-workspace.png)

2. Content management > Content hub. Nothing is installed yet: the counters show solutions and standalone content available, 0 installed.

   ![Content hub with 0 installed](images/03-content-hub.png)

3. Search Microsoft Entra ID, select it, and review the right pane to see what the solution bundles. Then click Install.

   ![Microsoft Entra ID solution details](images/03-entra-id-details.png)

4. Once it's installed, click Manage to see every content item it added. Most show "Configuration needed" because installing only deploys the content; it doesn't switch it on.

   ![Entra ID solution installed content](images/03-entra-id-installed.png)

5. Open the Microsoft Entra ID data connector. It's listed but not connected (gray bar; connected ones show green). Installed isn't the same as connected.

   ![Entra ID data connector not connected](images/03-entra-id-connectors.png)

6. Open the connector page and check Prerequisites. Workspace read/write passes, but Diagnostic Settings permissions and a Global or Security Administrator tenant role fail, so the Connect option shows "No permissions". That's why this connector stays disconnected in the lab.

   ![Entra ID connector prerequisites](images/03-entra-id-connector-page.png)

### Lab 3: Connect a data connector (Threat Intelligence)

1. Content hub > search Threat Intelligence. In the current portal the solution is called Threat Intelligence (NEW). Select it and Install.

   ![Threat Intelligence solution in Content hub](images/03-threat-intel-solution.png)

2. Click Manage to see its content: several threat intel data connectors, a parser, and analytics rules.

   ![Threat Intelligence solution installed content](images/03-threat-intel-installed.png)

3. Open the Microsoft Threat Intelligence data connector (the room calls it Microsoft Defender Threat Intelligence, MDTI). Status: Disconnected, with no data yet.

   ![Microsoft Threat Intelligence connector, disconnected](images/03-mdti-connector-list.png)

4. Open the connector page. Prerequisites only need workspace read/write, which the lab account has. Leave Import indicators on All available and click Connect to pull Indicators of Compromise (IOCs) into Sentinel.

   ![Microsoft Threat Intelligence connector page with Connect](images/03-mdti-connect.png)

5. Status changes to Connected, but Last Log Received stays empty until data starts flowing (about 10-15 min).

   ![Connector connected, no data yet](images/03-mdti-connected.png)

6. Once data arrives, Last Log Received updates, the data type turns green, and the Data received graph jumps. In this lab, 341 indicators landed in the ThreatIntelIndicators table.

   ![Indicators received](images/03-mdti-data-received.png)

7. Click Go to log analytics and query the table to see the imported indicators. The room's walkthrough uses the older ThreatIntelligenceIndicator table; with the new connector, query ThreatIntelIndicators.

   ![Querying threat intelligence indicators in Logs](images/03-ti-logs-example.png)

   *Example from a different workspace (April 2024 data), not this lab session.*

## Room questions for review

| Question | Answer |
| --- | --- |
| Is each data connector specific to its data source? | Yes |
| How many ways are data connectors offered? | 2 (out-of-the-box, or packaged in Content hub solutions) |
| What are bundles of connectors, workbooks, analytics rules, and playbooks called? | Solutions |
| A content source is either a solution or what? | Standalone |
| What content source type is Microsoft Entra ID? | Solution |
| What category is Microsoft Entra ID? | Identity, Security - Automation (SOAR) |
| Where do you find all of a connector's details? | Connector page |
| What workspace permissions does the Entra ID connector need? | Read and write |
| What does the MDTI connector import? | Indicators of Compromise (IOCs) |
| Can threat indicators include IP addresses and domains? | Yes |

---

Previous: [Deploy](02-deploy.md) · [Index](README.md) · Next: [Detect](04-detect.md)
