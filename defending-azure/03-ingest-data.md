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

Example: the Microsoft Entra ID solution installs 1 data connector, 63 analytics rules, 11 playbooks, and 2 workbooks. No solution installed means no connectors to connect.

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

1. Sentinel > open the workspace > Content management > Content hub.
   - Screen: counters show solutions and standalone content available, 0 installed.
2. Search Microsoft Entra ID, select it, Install. Status goes from In progress to Installed.
3. Select the solution and review the right pane: 63 analytics rules, 1 data connector, 11 playbooks, 2 workbooks.
4. Click Manage, then the Microsoft Entra ID content item.
   - Screen: Data connectors shows 1 available, 0 connected. Installed isn't the same as connected.

<!-- Screenshot: ![Entra ID solution installed](images/03-entra-id-installed.png) -->

### Lab 3: Connect a data connector (Threat Intelligence)

1. Content hub > search Threat Intelligence > Install.
2. Click Manage, open the Microsoft Defender Threat Intelligence (MDTI) connector page.
3. Check Prerequisites: this one only needs workspace read/write, which you have.
4. Click Connect to pull Indicators of Compromise (IOCs) from MDTI into Sentinel.
5. Confirm status shows Connected.
   - Screen: Last Log Received stays empty until data flows (about 10-15 min; no need to wait).
6. Once data arrives, the data type icon turns green and a Data received graph appears.
7. Click the table name to open ThreatIntelligenceIndicator in the workspace and see the imported indicators.

<!-- Screenshot: ![MDTI connector connected](images/03-mdti-connected.png) -->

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
