# KQL: Basic Queries

Room 2 of 3 in the KQL section. The core operators for filtering, sorting, and searching logs, the let statement, time functions, summarize, render, a timadmin investigation lab, plus a SQL-to-KQL cheat sheet.

## Why operators matter

Operators are how you filter, reshape, and analyze large volumes of logs quickly. Some compare values to pinpoint specific events; others aggregate events into summaries. This room walks through them one at a time.

## where: filter rows

`where` keeps only the rows that meet a condition. Conditions can use comparison operators (equals, not equals, greater than, less than), logical operators (`and`, `or`), and functions like `startswith()` and `contains()`.

**All security events from the last 3 hours:**

```kql
SecurityEvent
| where TimeGenerated > ago(3h)
```

![Security events from the last 3 hours](kql-02-where-last-3h.png)

**All security events for one computer.** With no time set in the query, it uses the editor's time range (last 24 hours by default):

```kql
SecurityEvent
| where Computer == "DC11.na.contosohotels.com"
```

![Security events for DC11](kql-02-where-computer-dc11.png)

**All VM connections from one country:**

```kql
VMConnection
| where RemoteCountry == "Ireland"
```

![VM connections from Ireland](kql-02-where-ireland.png)

## sort and order by: arrange rows

`sort by` orders the output by one or more columns, ascending (`asc`) or descending (`desc`). `order by` is an alias: it does the same thing.

**Failed logons (Event ID 4625), sorted by account A to Z:**

```kql
SecurityEvent
| where EventID == 4625
| sort by Account asc
```

![Failed logons sorted by account](kql-02-sort-4625.png)

**Machines with possible malware in the last hour, sorted by computer Z to A.** The first `where` limits the time; the second drops rows that say "No threats detected":

```kql
ProtectionStatus
| where TimeGenerated > ago(1h)
| where ThreatStatus != "No threats detected"
| sort by Computer desc
```

![Machines with possible malware, sorted by computer](kql-02-sort-protectionstatus.png)

**One computer's connections to France, sorted by process name A to Z, using `order by`:**

```kql
VMConnection
| where Computer == "DC11.na.contosohotels.com"
| where RemoteCountry == "France"
| order by ProcessName asc
```

![DC11 connections to France, ordered by process name](kql-02-orderby-france.png)

For the room's questions, set a custom start time of January 30, 2025 in the time range.

## search: find a value anywhere

`search` looks for a value across many tables or columns at once. It's slower than `where`, but useful when you don't know which table or column holds what you're looking for.

**"error" in three tables:**

```kql
search in (SecurityEvent, SecurityDetection, SecurityAlert) "error"
```

![Search for "error" across three tables](kql-02-search-error.png)

**"threat" across every table**, handy for a broad sweep for malicious activity:

```kql
search "threat"
```

![Search for "threat" across all tables](kql-02-search-threat.png)

**One IP address in one table:**

```kql
AzureNetworkAnalyticsIPDetails_CL
| search "13.89.179.10"
```

![Events for 13.89.179.10 in the IP details table](kql-02-search-ip.png)

Tables ending in `_CL` are custom logs: data imported from outside the built-in sources. The suffix keeps them apart from built-in tables with similar names.

![Custom log tables (_CL) in the Tables pane](kql-02-custom-logs-tables.png)

## let: declare variables

`let` stores the result of an expression in a named variable you can reuse later in the query. It's a way to break a complex query into smaller, readable parts.

```kql
let VariableName = Expression;
```

| Part | Meaning |
| --- | --- |
| `let` | Starts the statement |
| `VariableName` | The name you give the variable |
| `Expression` | What the variable holds |

**A threshold.** Performance counters above 1000, lowest first:

```kql
let threshold = 1000;
Perf
| where CounterValue > threshold
| order by CounterValue asc
```

![Performance counters above the threshold](kql-02-let-threshold.png)

**Several variables.** Security events from the last 14 days (7 days × 2), leaving out Event ID 4688:

```kql
let timeOffset = 7d;
let discardEventID = 4688;
SecurityEvent
| where TimeGenerated > ago(timeOffset * 2) and EventID != discardEventID
```

![Security events with multiple variables](kql-02-let-multiple.png)

**A list of values.** `dynamic()` builds an array, and `in` keeps rows matching any value in it. Here: successful (4624) and failed (4625) logons, sorted by time:

```kql
let eventIDs = dynamic([4624, 4625]);
SecurityEvent
| where EventID in (eventIDs)
| sort by TimeGenerated
```

![Logons filtered with a dynamic list](kql-02-let-dynamic.png)

## Time functions

Time functions narrow logs to a specific window. They're paired with other operators to filter, summarize, or reshape data by time, and they're common in custom analytics rules and investigations.

| Function | Returns | Example |
| --- | --- | --- |
| `now()` | The current UTC date and time when the query runs | `now()` |
| `ago()` | A time offset back from now | `ago(1d)` |
| `startofday()` | Midnight (00:00:00) of the given day | `startofday(ago(1d))` is the start of yesterday |
| `endofday()` | The last moment before midnight of the given day | `endofday(now())` |
| `datetime()` | A specific point in time | `datetime(2020-12-31 23:59:59)` |
| `startofmonth()` | Midnight on the first day of the given month | `startofmonth(datetime("2023-11-15T12:00:00"))` is November 1, 2023 |

**Yesterday only.** Firewall events from the start of yesterday up to the start of today:

```kql
WindowsFirewall
| where TimeGenerated >= startofday(ago(1d)) and TimeGenerated < startofday(now())
```

![Firewall events from yesterday](kql-02-time-startofday.png)

**A window inside the query.** Up to 100 operations with status "Warning" from the last 14 days:

```kql
Operation
| where TimeGenerated > ago(14d)
| where OperationStatus == "Warning"
| take 100
```

![Operation warnings limited to 100 rows](kql-02-time-take.png)

**Hours of the day.** Failed logons (4625) outside 17:00 to 22:00. `hourofday()` pulls the hour from a timestamp, and `!between` excludes that range. With no time set, it covers the editor's default last 24 hours:

```kql
SecurityEvent
| where EventID == 4625
| where hourofday(TimeGenerated) !between (17 .. 22)
```

![Failed logons outside 17:00 to 22:00](kql-02-time-hourofday.png)

## summarize: aggregate rows

`summarize` groups rows that share values in the columns you name, then calculates something for each group, like a count. It turns raw events into patterns, trends, and outliers, and it's often paired with filtering, sorting, or charts.

**Events per Event ID:**

```kql
SecurityEvent
| summarize EventCount = count() by EventID
```

![Event counts per Event ID](kql-02-summarize-eventid.png)

**Events per activity type:**

```kql
SecurityEvent
| summarize count() by Activity
```

![Event counts per activity](kql-02-summarize-activity.png)

**Counts across several columns.** Event ID 4648 ("a login was attempted using explicit credentials") from the last 3 days, counted per Process, Computer, and AccountType:

```kql
SecurityEvent
| where TimeGenerated > ago(3days)
| where EventID == 4648
| summarize count() by Process, Computer, AccountType
```

![Event 4648 counts per process, computer, and account type](kql-02-summarize-columns.png)

## render: draw a chart

`render` turns query results into a chart. It doesn't change the data, only how it's shown.

- It must be the **last** operator in the query.
- The results must be a single table.
- Chart types include bar, column, pie, area, scatter, and time charts.

**Events per computer as a pie chart:**

```kql
SecurityEvent
| summarize count() by Computer
| render piechart
```

![Pie chart of events per computer](kql-02-render-piechart.png)

**Average disk reads per hour as a bar chart.** `bin(TimeGenerated, 1h)` groups the timestamps into 1-hour buckets:

```kql
Perf
| where CounterName == "Disk Read Bytes/sec"
| summarize AvgValue = avg(CounterValue) by bin(TimeGenerated, 1h)
| render barchart
```

![Average disk reads per hour as a bar chart](kql-02-render-barchart.png)

## SQL to KQL cheat sheet

KQL reads top to bottom, starting from the table and piping into each step, where SQL starts with `SELECT`.

| Task | SQL | KQL |
| --- | --- | --- |
| Select all rows | `SELECT * FROM table_name` | `table_name` |
| Select some columns | `SELECT column1, column2 FROM table_name` | `table_name \| project column1, column2` |
| Distinct values | `SELECT DISTINCT column FROM table_name` | `table_name \| summarize by column` |
| Average and sum | `SELECT AVG(column1), SUM(column2) FROM table_name` | `table_name \| summarize AvgColumn1=avg(column1), SumColumn2=sum(column2)` |
| Group with a filter on the count | `SELECT COUNT(*) FROM table_name GROUP BY name HAVING COUNT(*) > 3` | `table_name \| summarize Count = count() by name \| where Count > 3` |
| First 10 rows | `SELECT TOP 10 * FROM table_name` | `table_name \| take 10` |
| Filter rows | `SELECT * FROM table_name WHERE condition` | `table_name \| where condition` |
| Sort | `SELECT * FROM table_name ORDER BY column` | `table_name \| order by column asc` |
| Top 10 by a column | `SELECT TOP 10 * FROM table_name ORDER BY column DESC` | `table_name \| top 10 by column` |
| Inner join | `SELECT * FROM table1 INNER JOIN table2 ON table1.column = table2.column` | `table1 \| join kind=inner table2 on $left.column == $right.column` |
| Subquery | `SELECT column1 FROM (SELECT * FROM table_name) AS subquery` | `let subquery = table_name; subquery \| project column1` |
| Last day only | `SELECT * FROM table_name WHERE timestamp > GETDATE()-1` | `table_name \| where TimeGenerated > ago(1d)` |

KQL is built for fast exploration of log and time-series data in Azure Data Explorer, Microsoft Defender, and Microsoft Sentinel. This sheet covers the basics; KQL has many more functions.

## Lab: investigate a suspicious account

Scenario: an alert flagged unauthorized access attempts from the account `timadmin`. The team suspects it's compromised. Your job: find the account's activity, review its sign-ins, and recommend fixes. Roles: Log Analytics Contributor + Microsoft Sentinel Reader. Join Lab, Deploy Lab, sign in with MFA. Logs can take about 10 minutes to become queryable (check Resource groups > your group > Settings > Deployments).

Screenshots in this lab are from the TryHackMe room environment.

### Step 1: Find the account's events

1. Search **Log Analytics workspaces** in the portal and open the available workspace.

   ![Azure portal home with Log Analytics workspaces](kql-02-lab-azure-home.png)
2. Click **Logs**, close the pop-up, and switch to KQL mode if the option is there.

   ![Logs page with the mode dropdown](kql-02-lab-kql-mode.png)
3. Run:

   ```kql
   SecurityEvent_CL
   | where Account_s contains_cs "timadmin"
   ```

   `contains_cs` is the case-sensitive version of `contains`. The `_CL` table and `_s` columns mean this is a custom log.

4. Scroll to the `Activity_s` column and look for anything suspicious on the account.

   ![Results for the timadmin account](kql-02-lab-step1-results.png)

### Step 2: Review sign-in events

1. Narrow to logons and logoffs:

   ```kql
   SecurityEvent_CL
   | where Account_s contains_cs "timadmin"
   | where Activity_s contains "logged on" or Activity_s contains_cs "logged off"
   ```

   ![Logon and logoff query in the editor](kql-02-lab-step2-query.png)

2. Widen the Time range if needed, and expand any event for full details.

   ![Logon and logoff results for timadmin](kql-02-lab-step2-results.png)
3. Count logons and logoffs per machine to see which one may be compromised:

   ```kql
   SecurityEvent_CL
   | where Account_s contains_cs "timadmin"
   | where Activity_s contains_cs "logged on" or Activity_s contains_cs "logged off"
   | summarize count() by Computer
   | order by Computer
   ```

### Step 3: Recommend remediation

Check whether these are machines Tim should be using, and whether the activity fits his normal work. Then recommend:

- Reset Tim's admin credentials with a strong, complex password.
- Review his access to critical workloads.
- Scan those workloads for malware.
- If in doubt, disable the account until it's cleared.

## Room questions for review

| Question | Answer |
| --- | --- |
| What default time range is used if a query sets no duration? | Last 24 hours |
| In the "order by" example, which column is the output sorted by? | ProcessName |
| What is the purpose of `table_name \| where condition`? | Filtering data |
| Which operator can you use if you're unsure which table or column to filter? | search |
| What suffix do custom logs have? | _CL |
| Which operator can you use to declare variables? | let |
| In the "specific time range" query, which event ID are we looking for? | 4625 |
| Which time function returns the current UTC date and time when the query runs? | now() |
| Does the render operator have to be the last operator in a query? | Yes |
| In the "count of different columns" query, which columns are summarized? | Process, Computer, AccountType |

### Lab questions

| Question | Answer |
| --- | --- |
| What is the event ID for the logged off event? | 4634 |
| What event in timadmin's security log relates to special privileges? | 4672 - Special privileges assigned to new logon |
| How many log on and log off events did timadmin have on DC10 in the last 7 days? | 21 |
| What authentication package did timadmin's successful login use? | Kerberos |

---

Previous: [Introduction](01-introduction.md) · [Index](../README.md) · Next: [Advanced Queries](03-advanced-queries.md)
