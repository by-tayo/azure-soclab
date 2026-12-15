# KQL: Introduction

Room 1 of 3 in the KQL section. Why Sentinel matters, how it connects to other services, what KQL is, and how a query is built.

## Microsoft Sentinel recap

Sentinel is Microsoft's cloud-native SIEM, built on Azure. It gives security teams one place to collect logs and to detect, investigate, and respond to threats across the whole environment. It's also a SOAR, so it can automate the response.

Sentinel stores everything it ingests in a Log Analytics workspace: Microsoft logs (Office 365, Defender, Azure activity) and third-party logs (firewalls, network devices, SaaS apps).

## Integrations

### Microsoft services

Built-in connectors plug in with little setup.

| Service | What it adds to Sentinel |
| --- | --- |
| Microsoft Entra ID | Identity data: monitor user activity, filter audit logs, spot suspicious sign-ins, and apply conditional access policies (if configured) |
| Microsoft Defender | Threat protection for Azure resources like VMs, databases, and containers. For example, pull endpoint logs to find and isolate infected devices or start an automated response |
| Azure Logic Apps | Automated response and remediation workflows that coordinate actions across services |
| Azure Monitor | Metrics and logs from many Microsoft services, for wider security analytics |

Agent-based collection also brings in logs from servers on-premises or in the cloud.

### Third-party services

Built-in connectors handle the data format and transport for products like Palo Alto Networks, CrowdStrike, Fortinet, McAfee, Splunk, and AWS.

| Method | When to use it |
| --- | --- |
| Syslog | Devices, servers, and apps that send logs in the standard Syslog format |
| REST API | Products with no built-in connector. Usually needs a custom script or app to send data to Sentinel |

## What KQL is

Kusto Query Language (KQL) is Microsoft's language for querying large amounts of structured, semi-structured, and unstructured data. It started in Azure Data Explorer and is now used across Azure Monitor, Sentinel, Microsoft 365 Defender, and more. In Sentinel, queries run against the Log Analytics workspace where the logs are stored.

In short, KQL is:

1. **A security analysis language** for filtering, searching, and analyzing logs and events.
2. **Flexible**, handling both simple lookups and complex investigations.
3. **Built for scale**, fast across huge volumes of logs.
4. **Built into Sentinel** for data exploration and threat hunting.
5. **Used across Microsoft tools**, including Azure Data Explorer, Log Analytics, and Azure Monitor.

## The query editor

Sentinel > Logs opens the editor. It has three areas:

| Area | What's there |
| --- | --- |
| Left | The tables available in the environment |
| Top middle | The query editor, where you write and run KQL |
| Bottom | The query results |

![Logs editor layout: tables, query editor, results](images/kql-01-editor-layout.png)

The newer Logs view has the same idea with a cleaner layout: Run, Time range, and Limit across the top, and a mode switch (KQL mode).

![New Logs editor in KQL mode](images/kql-01-new-editor.png)

### Example query

```kql
Heartbeat
| summarize AggregatedHeartbeatCount = count() by Computer
| order by AggregatedHeartbeatCount desc
| take 10
```

| Line | What it does |
| --- | --- |
| `Heartbeat` | Reads the Heartbeat table, which tracks the health and status of connected machines |
| `summarize ... count() by Computer` | Counts heartbeats for each computer |
| `order by ... desc` | Sorts from the most heartbeats to the fewest |
| `take 10` | Keeps only the top 10 computers |

## Building blocks

### Tables

The workspace sorts logs into tables, usually one per data source: `SecurityEvent` (security events), `AzureActivity` (Azure activity), `WindowsFirewall`, `NetworkMonitoring`, and any custom sources. Every query starts from a table. Custom log tables end in `_CL`.

Running just a table name returns all its rows for the selected time range (last 24 hours by default):

```kql
SecurityEvent
```

### Functions and operators

Keywords or symbols that act on the data: filter it, aggregate it, transform it, or analyze it. Examples: `count()`, `sum()`, `avg()`, `where`, `parse`, `summarize`, `render`, and comparison symbols like `==` (equal), `!=` (not equal), and `<` (less than). The pipe `|` passes the output of one step into the next.

### Expressions

A mix of values, functions, operators, and table names that works out to one result. Expressions set conditions, calculations, and transformations.

```kql
SecurityEvent
| where TimeGenerated >= ago(3h) and TargetUserName == "JBOX00$"
| project TimeGenerated, Account, Activity, Computer
| sort by TimeGenerated desc
```

| Line | What it does |
| --- | --- |
| `SecurityEvent` | The table to query |
| `where ... ago(3h) and TargetUserName == "JBOX00$"` | Keeps events from the last 3 hours for the account JBOX00$ |
| `project ...` | Shows only these four columns |
| `sort by TimeGenerated desc` | Newest first |

### Common operators and functions

| Name | What it does | Example |
| --- | --- | --- |
| `search` | Finds a value or pattern across a table | `search "failed"` |
| `where` | Filters rows by a condition | `SecurityEvent \| where EventID == 4624` |
| `take` | Returns a set number of rows | `SigninLogs \| take 5` |
| `sort` | Orders rows ascending or descending by a column | `SigninLogs \| sort by TimeGenerated desc \| take 5` |
| `ago` | A time offset back from when the query runs | `ago(1h)` |
| `print` | Outputs one row of scalar values | `print bin(4.5, 1)` |
| `project` | Picks which columns to show | `Perf \| project ObjectName, CounterValue, CounterName` |
| `extend` | Adds a calculated column | `Perf \| extend AlertThreshold = 80` |
| `count` | Counts rows | `SecurityAlert \| count` |
| `join` | Combines tables on a shared column | `LeftTable \| join kind=inner (RightTable) on CommonColumn` |
| `union` | Stacks rows from two or more tables | `OfficeActivity \| union SecurityEvent` |
| `range` | Generates a series of values, such as dates | `range LastWeek from ago(7d) to now() step 1d` |
| `summarize` | Aggregates rows by one or more columns | `Perf \| summarize count() by CounterName` |
| `top` | Returns the first N rows by a column | `SigninLogs \| top 5 by TimeGenerated desc` |
| `parse` | Pulls values out of a string into new columns; structures unstructured text | `parse kind=regex Col with * var1:string var2:long` |
| `render` | Draws results as a chart | `SecurityEvent \| render timechart` |
| `distinct` | Returns unique combinations of the given columns | `SecurityEvent \| distinct Account, Activity` |
| `bin` | Rounds values into buckets, such as days | `bin(StartTime, 1d)` |
| `let` | Names a value or expression to reuse | `let aWeekAgo = ago(7d); SigninLogs \| where TimeGenerated >= aWeekAgo` |

The official KQL quick reference lists many more.

## Query structure

A KQL statement starts with a data source, then chains operators with `|`.

```kql
SecurityEvent
| where TimeGenerated > ago(1d)
| summarize EventCount = count() by Computer
| order by EventCount desc
| limit 10
```

| Part | Line | What it does |
| --- | --- | --- |
| Data source | `SecurityEvent` | The table to read |
| Conditions | `where TimeGenerated > ago(1d)` | Keeps only the last 24 hours |
| Conditions | `summarize EventCount = count() by Computer` | Counts events per computer |
| Output | `order by EventCount desc` | Most events first |
| Output | `limit 10` | Top 10 computers only |

You can run it in the Demo Log Analytics workspace (switch the editor to KQL mode).

## Real-life example: failed logins

Goal: find failed login attempts for admin accounts. Each step narrows the results.

1. All failed logins (Event ID 4625 is a failed Windows logon):

   ```kql
   SecurityEvent
   | where EventID == 4625
   ```

2. Only accounts with "admin" in the name. `contains` matches a range of accounts, not one exact name:

   ```kql
   SecurityEvent
   | where EventID == 4625 and TargetUserName contains "admin"
   ```

3. Only the last hour:

   ```kql
   SecurityEvent
   | where EventID == 4625 and TargetUserName contains "admin"
   | where TimeGenerated > ago(1h)
   ```

In the room's demo, the last query returned nothing for the past hour.

## KQL use cases in Sentinel

| Use case | How KQL helps |
| --- | --- |
| Investigating incidents | Analyze alerts, find root causes, and rebuild attack timelines |
| Hunting malware | Spot malicious downloads, odd registry changes, or network tampering |
| Detecting lateral movement | Flag logins from unusual devices or locations |
| Monitoring users | Review logins, access patterns, and privileged activity for misuse |
| Automating operations | Feed query results into workflows that alert or remediate |
| Alerting | Turn a query into a custom alert or analytics rule |
| Reporting | Build reports on posture, usage, compliance, and threat trends |

## Room questions for review

| Question | Answer |
| --- | --- |
| Besides a SIEM, what else is Microsoft Sentinel? (abbreviation) | SOAR |
| How does Sentinel support security solutions not covered by built-in connectors? | REST API integration |
| What service was KQL first created for? | Azure Data Explorer |
| How many computers does the Heartbeat example query return? | 10 |
| Which table does the Heartbeat example query read from? | Heartbeat |
| Which operator outputs results as a chart? | render |
| Which operator filters a table by conditions? | where |
| Which user account name was queried in the second example? | JBOX00$ |
| Which table does the query structure example read from? | SecurityEvent |
| What does the query structure example aggregate per computer? | EventCount |
| What is the first failed-login query searching for in SecurityEvent? | Failed login attempts (Event ID 4625) |
| Which operator narrows the second query to a range of user accounts? | contains |

---

[Index](../README.md) · Next: [Basic Queries](02-basic-queries.md)
