# KQL: Advanced Queries

Room 3 of 3 in the KQL section. Operators for combining tables and going deeper into logs: join, union, project, extend, parse, and saved parser functions, plus a lab hunting for unapproved software and missing updates.

## join: combine two tables

`join` builds a new table by pairing rows from two tables wherever a chosen column matches. It works like a SQL join. The flavor (`kind=`) decides which rows make it into the output.

```kql
LeftTable
| join kind=<flavor> (RightTable) on <column>
```

### Join flavors

| Flavor | What you get back |
| --- | --- |
| `kind=innerunique` (also the default when `kind` is left out) | Matching rows, keeping only unique combinations from the left |
| `kind=inner` | One row for every combination of matching rows from both tables |
| `kind=leftouter` | Every row from the left, plus matches from the right |
| `kind=rightouter` | Every row from the right, plus matches from the left |
| `kind=fullouter` | Every row from both tables; empty cells where there's no match |
| `kind=leftsemi` | Rows from the left that have a match on the right (left columns only) |
| `kind=rightsemi` | Rows from the right that have a match on the left (right columns only) |
| `kind=leftanti` / `leftantisemi` | Rows from the left with **no** match on the right |
| `kind=rightanti` / `rightantisemi` | Rows from the right with **no** match on the left |

A quick way to remember: **outer** keeps everything from one side, **semi** keeps only the matches, **anti** keeps only the non-matches.

### inner: only computers in both tables

Count security events per computer, then match against the `Update_CL` table to add each computer's environment. Only computers found in both tables come back.

```kql
SecurityEvent
| summarize SecurityEvents = count() by Computer
| join kind=inner (
    Update_CL
    | distinct Computer, ComputerEnvironment_s
) on Computer
| project Computer, SecurityEvents, ComputerEnvironment_s
```

![Inner join: JBOX00 and JBOX10 with event counts and environment](kql-03-join-inner.png)

### rightanti: computers missing from the left table

List the computers in `Update_CL` that have no events at all in `SecurityEvent`. Useful for spotting machines that aren't sending security logs.

```kql
SecurityEvent
| join kind=rightanti (
    Update_CL
    | distinct Computer
) on Computer
| project Computer
```

![Rightanti join: 17 computers with no security events](kql-03-join-rightanti.png)

### rightouter: keep every row from the right table

Keep every JBOX machine from `ConfigurationData_CL` and add its security event count. Machines with no events still show up, with `SecurityEvents` left empty. Both tables have a `Computer` column, so KQL renames the right table's copy to `Computer1`.

```kql
SecurityEvent
| summarize SecurityEvents = count() by Computer
| join kind=rightouter (
    ConfigurationData_CL
    | where Computer startswith "JBOX"
    | summarize InstalledSoftware = count() by Computer
) on Computer
| project Computer1, InstalledSoftware, SecurityEvents
```

![Rightouter join: six JBOX machines, four with no security events](kql-03-join-rightouter.png)

## union: stack tables into one result

`union` puts the rows of two or more tables into a single output, so you don't have to run separate queries. Where `join` lines rows up side by side on a matching column, `union` just stacks them on top of each other. It works like SQL's `UNION`, and it accepts wildcards to pull in every table whose name starts the same way.

```kql
Table1
| union Table2, Table3
```

Things you can do with it:

- Get every row from table A and every row from table B
- Count all rows across both tables
- Get every row from table A plus a single row from table B
- Get rows from every table whose name starts with a given value

### Two whole tables

Every row from `SecurityEvent` followed by every row from `Update_CL`. Columns that exist in only one table are left empty for the other table's rows. The results search bar helps narrow this down to one machine.

```kql
SecurityEvent
| union Update_CL
```

![Union of SecurityEvent and Update_CL: 991 rows](kql-03-union-two-tables.png)

### One summary from each table

Security events counted per computer, stacked with sign-ins counted per location from `SigninLogs_CL`, all sorted by count from highest to lowest. Both summaries produce a `count_` column, so they sort together. Rows from the sign-in table have a `Location_s` and no `Computer`; rows from the security table are the opposite.

```kql
SecurityEvent
| summarize count() by Computer
| union (
    SigninLogs_CL
    | summarize count() by Location_s
)
| order by count_ desc
```

![Union of two summaries: sign-ins by location mixed with events by computer](kql-03-union-single-columns.png)

### Several columns for one machine

Installed software for `CH1-UBNTVM` from `ConfigurationData_CL`, stacked with its updates from `Update_CL`, then with any update marked "NotNeeded" dropped. The filters after `union` run on the combined result, which is why the computer filter is repeated.

```kql
ConfigurationData_CL
| where Computer == "CH1-UBNTVM"
| union Update_CL
| where Computer == "CH1-UBNTVM"
| where UpdateState_s != "NotNeeded"
```

![Union for CH1-UBNTVM: software and updates, 117 rows](kql-03-union-multiple-columns.png)

## project: choose the columns you see

The `project` family controls which columns appear in the output: which to keep, drop, rename, reorder, or add as new calculated columns. Trimming the output to what matters makes results easier to read, especially in long investigation queries.

```kql
Table
| project Column1, Column2, Column3
```

| Operator | What it does |
| --- | --- |
| `project` | Picks the columns to show; can also rename them or add new calculated ones |
| `project-away` | Drops the columns you name and keeps the rest |
| `project-keep` | Keeps only the columns that match a name pattern |
| `project-rename` | Renames columns |
| `project-reorder` | Changes the column order |

### Sign-ins from outside the US

Sign-ins from the last 5 days that came from anywhere other than the US, showing only the app, location, device, user, and result. A quick way to look for impossible travel: the same user signing in from places too far apart to be real.

```kql
SigninLogs_CL
| where TimeGenerated >= ago(5d)
| where Location_s != "US"
| project AppDisplayName_s, Location_s, DeviceDetail_s, UserDisplayName_s, ResultDescription
```

![Non-US sign-ins showing only the five chosen columns](kql-03-project-outside-us.png)

### project-keep: failed MFA challenges per user

Result type `50074` means the sign-in failed because strong authentication (MFA) was required. The query keeps only the user, identity, app, and resource columns, then counts each user's failures and how many different resources they failed on (`dcount` counts distinct values; `any` grabs one sample value).

Imported `_CL` tables add a type suffix to most column names, like `_s` for text and `_g` for a GUID. `ResultType` is stored as text here, so the number goes in quotes.

```kql
SigninLogs_CL
| where ResultType == "50074"
| project-keep UserDisplayName_s, Identity_s, UserPrincipalName_s, ResultDescription, AppDisplayName_s, AppId_g, ResourceDisplayName_s
| summarize FailureCount = count(), FailedResources = dcount(ResourceDisplayName_s), ResultDescription = any(ResultDescription) by UserDisplayName_s
```

![Failed MFA challenges per user, with failure and resource counts](kql-03-project-keep.png)

### project-away: drop the columns you don't need

Machine-account security events from the last 5 days, with nine noisy columns removed. Everything else stays.

```kql
SecurityEvent
| where TimeGenerated >= ago(5d)
| where AccountType == "Machine"
| project-away AdditionalInfo, AdditionalInfo2, CallerProcessId, CallerProcessName, ElevatedToken, KeyLength, RestrictedAdminMode, AccessList, AccessMask
```

![Machine events with the listed columns removed](kql-03-project-away.png)

## extend: add calculated columns

`extend` adds new columns built from a calculation. Unlike `project`, it keeps every existing column and just adds the new ones on the end. Pair it with `project` afterward if you only want to see a few columns.

```kql
Table
| extend NewColumn = Expression
```

### How long ago did each event happen?

For each JBOX10 event, subtract its timestamp from the current UTC time. `extend` saves the result as `TimeSinceEvent`, a duration in hours:minutes:seconds.

```kql
SecurityEvent
| where Computer == "JBOX10"
| extend TimeSinceEvent = now() - TimeGenerated
| project Computer, TimeGenerated, TimeSinceEvent
```

![JBOX10 events with a TimeSinceEvent duration](kql-03-extend-time-since.png)

### Label events with case()

`case()` checks conditions in order and returns the label for the first one that's true; the last value is the fallback. Here, 4624 becomes "Logon", 4634 becomes "Logoff", and everything else becomes "Other".

```kql
SecurityEvent
| extend EventCategory = case(EventID == 4624, "Logon", EventID == 4634, "Logoff", "Other")
| project TimeGenerated, AccountType, EventID, EventCategory, Computer
```

![Events labeled Logon, Logoff, or Other in a new EventCategory column](kql-03-extend-case.png)

### How long has an update been missing?

For Windows machines with updates still needed, count the days since each update was published. The publish date is stored as text with a comma in it, so `replace_string()` removes the comma, `todatetime()` turns the text into a date, and `datetime_diff('day', ...)` counts the days between then and now.

```kql
Update_CL
| where OSType_s != "Linux" and UpdateState_s == "Needed"
| extend DaysSincePublished = datetime_diff('day', now(), todatetime(replace_string(PublishedDate_UTC__s, ",", "")))
| project Computer, Title_s, PublishedDate_UTC__s, DaysSincePublished
```

![Needed updates with days since each was published](kql-03-extend-days-since.png)

From a vulnerability-management view, this is a patch-age report: updates published hundreds of days ago and still missing are the ones to chase first.

## parse: pull values out of a text field

`parse` reads a text column and splits pieces of it into new columns. If a row doesn't match the pattern, the new columns are left empty (null) for that row. It's how you get useful fields out of a long blob like `EventData`.

Two related operators:

| Operator | What it does |
| --- | --- |
| `parse-kv` | Pulls out `key=value` style pairs into columns |
| `parse-where` | Same as `parse`, but drops rows that don't match instead of leaving them empty |

```kql
Table
| parse [kind=simple|regex|relaxed] Expression with * "text before" NewColumn "text after" *
```

| Part | Meaning |
| --- | --- |
| `kind=simple` | Default. Plain text pattern with a strict match |
| `kind=regex` | Uses regular expressions; `flags=` can add options like `i` (ignore case), `m` (multi-line), `s` (`.` matches newlines), `U` (ungreedy) |
| `kind=relaxed` | Like simple, but a column can partly match its type instead of failing |
| `Expression` | The text column to read |
| `*` | "Skip anything here" |
| `NewColumn[: type]` | Where the captured value goes, with an optional type (usually string) |

### Example: Kerberos service ticket requests

Event ID 4769 is logged when a Kerberos service ticket is requested. The details live inside the XML in `EventData`, so `parse` pulls out the client IP, port, and requested service.

**Step 1: Filter to 4769 events from the last 60 days.**

```kql
SecurityEvent
| where EventID == 4769
| where TimeGenerated >= ago(60d)
```

![4769 events with the full EventData column](kql-03-parse-filter.png)

**Step 2: Parse EventData.** Each line reads: skip everything up to `IpAddress">`, capture what follows into `IpAddress`, stop at `</Data`, skip the rest.

```kql
| parse EventData with * 'IpAddress">' IpAddress '</Data' *
| parse EventData with * 'IpPort">' IpPort '</Data' *
| parse EventData with * 'ServiceName">' ServiceName '</Data' *
```

![EventData alongside the parsed IpAddress, IpPort, and ServiceName](kql-03-parse-eventdata.png)

**Step 3: Show only the useful columns.**

```kql
| project TimeGenerated, Computer, IpAddress, IpPort, ServiceName, Activity
```

The full query:

```kql
SecurityEvent
| where EventID == 4769
| where TimeGenerated >= ago(60d)
| parse EventData with * 'IpAddress">' IpAddress '</Data' *
| parse EventData with * 'IpPort">' IpPort '</Data' *
| parse EventData with * 'ServiceName">' ServiceName '</Data' *
| project TimeGenerated, Computer, IpAddress, IpPort, ServiceName, Activity
```

![Final output: six columns of Kerberos ticket requests](kql-03-parse-full.png)

In these results, `::1` is the IPv6 loopback address (the request came from the domain controller itself), and `krbtgt` is the Kerberos ticket-granting service account. In a real hunt, a burst of 4769 requests for many different service accounts from one user can point to Kerberoasting.

## Parsers: save a query as a reusable function

A parser is a saved function that acts like a virtual table: you write the query once, save it, and call it by name later instead of retyping it. They're usually used to keep parsing logic in one place, so messy text fields come back already split into clean columns.

**Lab setup:** in the Azure portal, search **Log Analytics workspaces**, open the available workspace, click **Logs** on the left, and close the pop-up to reach the query editor. This example queries a custom log (`SecurityEvent_CL`).

### Save a function

1. Type the query in the editor.
2. Click **Save** and choose **Save as function** from the dropdown.

   ![Save dropdown with Save as function, on the DC query](kql-03-parser-save-menu.png)
3. Enter a function name, set the category to **Legacy**, and click **Save**.

Use **Save as function**, not **Save as query**. The lab account can save functions in the workspace but can't create query packs, so Save as query throws a permission error.

### Run a saved function

Click the **Functions** tab on the left, open **Workspace functions**, and select your function. You may also see built-in functions like `imDns` there; those came with the workspace and can be ignored.

### Example

Security logs from the last 30 days for any computer whose name contains "DC" (case-sensitive), saved as a function to reuse later:

```kql
SecurityEvent_CL
| where Computer contains_cs "DC"
| where TimeGenerated >= ago(30d)
```

This example only filters rows, but the same steps work for a query with `parse` lines in it. That's where parsers earn their name: the parsing happens inside the function, so anyone who calls it gets the clean columns.

## Lab: unapproved software and missing updates

Goal: find machines running TeamViewer (remote-access software that shouldn't be on these hosts), find Windows machines missing required updates, export both lists, and hand them to the right teams.

**Setup:** in the Azure portal, search **Log Analytics workspaces**, open the workspace, click **Logs**, and close the pop-up.

![Azure portal home, searching for the workspace](kql-03-lab-portal-home.png)

### Step 1: See what software is recorded

Installed software lives in the `ConfigurationData_CL` table.

```kql
ConfigurationData_CL
```

![ConfigurationData_CL showing software per computer](kql-03-lab-software-all.png)

### Step 2: Find machines with TeamViewer

Keep software rows from the TeamViewer publisher in the last 10 days. `arg_max(TimeGenerated, *)` keeps only the newest row for each software-and-computer pair, so each machine shows up once. `project-away` hides the `Type_s` column.

```kql
ConfigurationData_CL
| where ConfigDataType_s == "Software"
| where Publisher_s == "TeamViewer"
| where TimeGenerated >= ago(10d)
| summarize arg_max(TimeGenerated, *) by SoftwareName_s, Computer
| project-away Type_s
```

The software name is misspelled "Teamveiwer" in the source logs. Filtering on `Publisher_s` instead of the name avoids missing it, which is a good habit in general: names get typos, publishers are steadier.

![Machines with TeamViewer installed (first rows shown; 13 in total)](kql-03-lab-teamviewer.png)

### Step 3: Find Windows machines missing required updates

Non-Linux machines with updates marked Needed and not optional, newest first.

```kql
Update_CL
| where OSType_s != "Linux" and UpdateState_s == "Needed" and Optional_s == "FALSE"
| where TimeGenerated >= ago(10d)
| project TimeGenerated, Computer, Title_s, KBID_s, Classification_s, MSRCSeverity_s, PublishedDate_UTC__s
| sort by TimeGenerated desc
```

![Required updates still needed on Windows machines](kql-03-lab-needed-updates.png)

### Step 4: Export the results

Open the **Share** menu above the query and choose an **Export to CSV** option (all columns, or only the ones shown).

![Share menu with the Export to CSV options](kql-03-lab-export-csv.png)

### Recommendations

- Remove TeamViewer from the affected machines. If another team handles devices, send them the exported CSV so they can uninstall it.
- Send the updates CSV to the patching team and ask them to patch the servers as soon as possible.
- Use the `Update_CL` table to check every machine with pending updates, not just these.
- Save both queries as functions so they can be rerun any time.

The same skills carry over to hunting for unusual network traffic, access to sensitive files, suspicious PowerShell, and lateral movement.

### Queries for the lab questions

Set the time range wide enough to include the lab data if a query returns nothing.

```kql
// Critical-severity update rows for JBOX00, installed or not
Update_CL
| where Computer == "JBOX00" and MSRCSeverity_s == "Critical"
| count
```

![Count of Critical update rows for JBOX00: 6](kql-03-lab-q-jbox00-critical.png)

```kql
// Unique Linux machines in Update_CL
Update_CL
| where OSType_s == "Linux"
| distinct Computer
| count
```

![Count of unique Linux machines: 4](kql-03-lab-q-linux.png)

```kql
// Machines with Google Chrome installed
ConfigurationData_CL
| where ConfigDataType_s == "Software"
| where SoftwareName_s contains "Chrome"
| distinct Computer
| count
```

![Count of machines with Chrome: 2](kql-03-lab-q-chrome.png)

## Room questions for review

| Question | Answer |
| --- | --- |
| Which join flavor returns all records from the left table and only matching values from the right? | kind=leftouter |
| Which join flavor returns a row for every combination of matching rows from both tables? | kind=inner |
| In the "multiple columns from different tables" union query, which update state is excluded from Update_CL? | NotNeeded |
| Which project operator sets the column order in the output? | project-reorder |
| What new column is created in the "how long an update has been missing" query? | DaysSincePublished |
| What is the event category for event ID 4624? | Logon |
| What column was parsed in the example? | EventData |
| In the full example query, how many columns are projected? | 6 |
| Under which dropdown can you find your saved function? | Workspace functions |

### Lab questions

| Question | Answer |
| --- | --- |
| What table is queried to search for installed software? | ConfigurationData_CL |
| How many machines have TeamViewer installed? | 13 |
| How many Update_CL rows for JBOX00 have Critical severity, installed or not? | 6 |
| How many unique Linux machines are in the Update_CL table? | 4 |
| How many machines have Google Chrome installed? | 2 |

---

Previous: [Basic Queries](02-basic-queries.md) · [Index](../README.md)
