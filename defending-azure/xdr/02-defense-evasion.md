# Microsoft XDR: Defense Evasion

Room 2 of 6 in the Microsoft XDR section. How attackers avoid detection once they're inside, and how Microsoft Defender XDR catches them.

## What defense evasion is

Defense evasion (MITRE ATT&CK tactic TA0005) covers everything an attacker does to stay hidden and keep their foothold after getting in. That includes:

- Disabling or uninstalling security tools, including antivirus
- Encrypting or disguising malicious code and scripts
- Editing or wiping event and security logs
- Hiding malware inside trusted processes, including process injection
- Manipulating access tokens to impersonate other users or raise privileges
- Deleting forensic evidence

The goal is simple: get past the defenses, stay longer, and finish the job without setting off alerts.

## Common techniques

| Technique | What the attacker does | MITRE ATT&CK |
| --- | --- | --- |
| **Obfuscated files** | Encrypts or encodes scripts and payloads so security tools can't read them | T1027 |
| **Impair defenses** | Turns off security tools like antivirus, IDS, or IPS | T1562 |
| **Masquerading** | Makes malicious files or activity look like a legitimate user, app, or system process | T1036 |
| **DLL side-loading** | Drops a malicious DLL next to a legitimate program so the program loads it instead of the real one | T1574 (Hijack Execution Flow) |
| **Timestomping** | Changes file and folder timestamps so malicious files blend in with old, normal ones | T1070.006 |
| **Signed binary proxy execution** | Runs malicious code through trusted, signed Windows binaries (often called LOLBins) to slip past controls | T1218 |

## Defending against it

Catching evasion takes more than signatures, because the whole point is to look normal. What helps:

- Endpoint detection and response (EDR) to watch process behavior on devices
- Threat hunting to look for what alerts missed
- Behavior analytics to spot activity that doesn't fit the usual pattern
- Microsoft Defender for Endpoint and Microsoft Sentinel to tie it together

## Impair defenses in depth

Impair defenses (T1562) is how attackers switch off or get around security controls: antivirus, firewalls, host-based detection, or network monitoring. With those gone, they can move around the network without being seen, and the security team loses the visibility it needs to stop them.

### How attackers do it

| Method | What it looks like | Example |
| --- | --- | --- |
| **Disable security tools** | Stop or uninstall antivirus or EDR | Stopping antivirus services from the command prompt |
| **Disable or evade logging** | Turn off, edit, or erase logs so actions aren't recorded | Stopping the Windows Event Log service or wiping log files |
| **Change security policies** | Edit Group Policy or system settings to weaken defenses | Turning off security alerts, or turning on autorun and autoplay |

### Example: turning off Defender Antivirus remotely

This alert comes from a different environment than the lab, so names and layout differ. The lab's own event is used for answers later in the room.

![Alert story: reg.exe tries to turn off Microsoft Defender Antivirus through remote execution](xdr-02-disable-defender-alert.png)

What the alert shows:

- **What happened:** `reg.exe` ran `reg add "HKLM\Software\Policies..."` several times through remote execution, trying to write policy registry keys that switch off Defender Antivirus.
- **Alert:** "Attempt to turn off Microsoft Defender Antivirus protection," severity **High**, status **Detected**.
- **Category:** Defense evasion, mapped to **T1562.001** (Disable or Modify Tools).
- **Detected by:** EDR in Microsoft Defender for Endpoint, using behavior and network detection.

### Why it matters

Once defenses are down, an attacker is much harder to spot. They can raise their privileges, set up persistence, and keep going, while the security team struggles to respond, investigate, or clean up.

### Mitigations

| Mitigation | How it helps |
| --- | --- |
| **Least privilege** | Only authorized people can change or turn off security tools |
| **Monitoring and alerts** | Notifications for unusual behavior, like a security service being disabled or critical files changing |
| **Regular updates** | Patching closes known holes attackers could use to impair defenses |
| **Tamper protection** | Blocks attempts to turn off antivirus and other security controls; keep it on for every machine |

## Masquerading in depth

Masquerading (T1036) disguises malicious files, processes, or activity as something legitimate so it blends into normal system behavior. Attackers change file names, locations, code signatures, metadata, or process names to look familiar. They may also trick users about file types, give scheduled tasks or services normal-sounding names, or drop files into trusted folders.

### Common tricks

| Trick | How it works | Example |
| --- | --- | --- |
| **Fake or double extensions** | Windows decides file type from the extension, so a misleading one fools users and file-type checks | `malware.exe.txt`, `malware.exe.jpg`, `payslip.pdf.exe` |
| **Renamed files or processes** | Malware is named after a real Windows component so it looks safe | A malicious script named `notepad.exe`, `svchost.exe`, or `system.dll` |
| **Fake code signatures** | Malware is signed with a forged certificate to pass signature checks | A "signed" executable from a fake publisher |

### Example: masqueraded scheduled task

This alert comes from a different environment than the lab, so names and layout differ.

![Alert story: PowerShell creates a scheduled task flagged as Masqueraded task or service](xdr-02-masquerading-alert.png)

What the alert shows:

- **Process chain:** `explorer.exe` → `WindowsTerminal.exe` → `powershell.exe`, which ran a script and then `schtasks.exe /Create /SC ONCE /TN ...` to create a one-time scheduled task.
- **Alert:** "Masqueraded task or service," severity **Low**, already **Resolved**.
- **Category:** Defense evasion, mapped to **T1036.004** (Masquerade Task or Service).
- **Detected by:** EDR in Defender for Endpoint, using behavior, machine learning, and network detection.

### Why it works

It plays on confirmation bias: people trust a name they recognize. A malicious file called `svchost.exe` doesn't look out of place, so the attacker can stay hidden and keep access for a long time.

### Mitigations

Because masquerading is built to look normal, defenses have to catch small anomalies and strictly check what's real. Defender XDR helps by correlating threat intelligence and signals across Microsoft products to detect and remediate it.

| Mitigation | How it helps |
| --- | --- |
| **User awareness training** | Teaches people to spot double extensions and misleading file types |
| **EDR** | Watches for unusual or unauthorized processes, file names, and file locations |
| **Signature-validation policies** | Only allow executables and scripts signed by trusted publishers |
| **File integrity monitoring** | Detects unauthorized changes to system or application files, including tampered metadata |

## Lab: investigate antivirus tampering

Case 4 holds two different activities on the same device, shared between the Defense Evasion and Execution rooms. This room covers the attempt to turn off the antivirus. The lab account is read-only.

### Step 1: Open the case

1. Select **Cases** (or **Show navigation → Investigation & response → Incidents & alerts → Incidents**). Use the menu text, not the pin.
2. Set **Last update time** to **6 Months** and keep the default priority filter.
3. Open **Antivirus tampering and suspicious script activity on one endpoint** (Case ID 4). Go by the ID if the name is cut off.

   ![Cases list with Case 4, Antivirus tampering, at priority 100](xdr-02-lab-cases.png)

4. Select **Expand attack graph to full screen**. Click **Next** through any tour, then **Done**. Wait for the graph to load if a count reads zero or an entity shows as Unknown.

### Step 2: Open the alert

1. In the alert list, select **Attempt to turn off Microsoft Defender Antivirus protection**. There are two with this name showing the same change, so either works.
2. Once details load, select **Open alert page** (open the side pane with the arrow at the top right if it's closed).

![Attack graph for Case 4: three alerts, the DisableAntiSpyware node, and the alert mapped to T1562.001 and T1562.006](xdr-02-lab-attack-graph.png)

### Step 3: Find what changed

In the **Process tree**, scroll to the event saying a process **attempted to turn off the Microsoft Defender Antivirus** feature and open it with the arrow on the right.

![Expanded event showing Disabled setting DisableAntiSpyware and the new and original registry values](xdr-02-lab-registry-change.png)

| Field | Meaning |
| --- | --- |
| Disabled setting | The Windows policy value the attacker went after: **DisableAntiSpyware**, stored in the registry (where Windows keeps its settings) |
| Modified value | What the attacker set it to: **1**, which tells Windows to turn Defender Antivirus off |
| New / Original registry value | Where the setting lives, so you can compare before and after |

- The **event title** names the process that made the change.
- The **card at the top of the page** shows the user account.

![Alert page in my lab: device wks-fin-03, user wks-fin-03\svc-backup, and the process tree userinit.exe → explorer.exe → powershell_ise.exe → mshta.exe](xdr-02-lab-process-and-user.png)

In my lab, the device is **wks-fin-03**, the account is **wks-fin-03\svc-backup**, and the process chain is `userinit.exe` → `explorer.exe` → `powershell_ise.exe` (the PowerShell script editor), which made the change. Two things stand out:

- **A service account running an interactive script editor.** Backup service accounts normally run scheduled jobs, not PowerShell ISE. That alone is worth questioning.
- **`mshta.exe` running VBScript** (`vbscript:Execute("CreateObject(""Ws...`). mshta is a trusted, signed Windows binary being used to run code, which is the "Use of living-off-the-land binary" alert in the same case. That's signed binary proxy execution, another defense evasion technique from earlier in this room.
- This is **Impair Defenses**: MITRE lists it as **T1562.001** (Disable or Modify Tools). The attack graph also shows **T1562.006** (Indicator Blocking).

The alert says **attempt**. It proves someone tried to change the setting, not that the antivirus actually stopped working.

### Step 4: Decide on a response

If the activity is confirmed malicious, the device's **...** menu offers:

- Isolate Device
- Run Antivirus Scan
- Collect Investigation Package
- Restrict App Execution
- Initiate Live Response Session

These are greyed out in the lab because the account is view-only.

![Device menu with response actions, greyed out for the read-only account](xdr-02-lab-device-actions.png)

## How Defender XDR fights defense evasion

Defender XDR combines Defender for Endpoint, Identity, Office 365, and Cloud Apps, so signals from devices, accounts, email, cloud apps, and the network are seen together. Automated investigation and response, advanced hunting, and automatic attack disruption then act on them.

Full capability needs the right [licenses](https://learn.microsoft.com/en-us/defender-xdr/prerequisites), so the lab won't show everything. The screenshots in this section are from an earlier version of the portal.

### Detection

- **Onboard every device** to [Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/onboarding). Anything not onboarded is a blind spot.
- **Email notifications for cases:** Setup & configuration → Settings → Microsoft Defender → Email notifications → **Cases**. The lab may show "No case notification rules found"; in a real tenant you might alert the team on high and medium severity cases.
- **Advanced hunting:** Investigation & response → Hunting → Advanced hunting. Switch the Schema menu to **Queries**, open **Community queries → Microsoft 365 Defender → Defense evasion** for ready-made templates.

![Advanced hunting with the Defense evasion query folder open](xdr-02-hunting-defense-evasion.png)

Example: find `svchost.exe` running from anywhere other than `C:\Windows\System32`. It's a real Windows process, so attackers copy or rename it to hide (masquerading).

```kql
DeviceProcessEvents
| where FileName =~ "svchost.exe" and FolderPath !startswith "C:\\Windows\\System32"
```

- **Defender Antivirus settings:** turn them all on, or keep the defaults if unsure. Key features:
  - **Real-time protection** watches for threats constantly and can act automatically
  - **Cloud-delivered protection** uses Microsoft's cloud intelligence to block new threats fast
  - **Behavior monitoring** uses machine learning to spot evasion attempts

  Create a policy at Endpoint security → Configuration management → Endpoint security policies → Create new Policy → choose the platform → template **Microsoft Defender Antivirus**. The lab account can't open this.

![Create a new policy with the Microsoft Defender Antivirus template](xdr-02-av-policy.png)

### Prevention

**Attack Surface Reduction (ASR) rules** in block mode (Windows only):

| ASR rule | What it stops |
| --- | --- |
| Block Office applications from injecting code into other processes | Malicious macros hiding inside trusted processes |
| Block execution of potentially obfuscated scripts | Heavily obfuscated scripts |
| Block untrusted and unsigned processes that run from USB | Malware launched from removable drives |
| Block all Office applications from creating child processes | Word or Excel launching scripts or programs |
| Block executable content from email and webmail | Running malicious phishing attachments |

**Tamper protection** stops attackers from disabling Defender or changing security controls, the core impair defenses move. Find it at Setup & configuration → Settings → **Endpoint security** → **Optional features** (called Advanced features in the screenshot), and make sure it's on.

![Tamper protection turned on in Endpoints advanced features](xdr-02-tamper-protection.png)

### Mitigation and response

**Automated investigation and response (AIR)** prerequisites ([details](https://learn.microsoft.com/en-us/defender-xdr/m365d-autoir)):

- Network: Defender for Identity, Defender for Cloud Apps, and the Defender for Identity integration configured
- Windows devices: Windows 11, or Windows 10 version 1709 or later, with Defender for Endpoint and Defender Antivirus configured
- Email and Office files: Defender for Office 365 configured
- Device groups set to **Full remediation**

**Automatic attack disruption** prerequisites ([details](https://learn.microsoft.com/en-us/defender-xdr/automatic-attack-disruption)):

- All Defender products deployed (Endpoint, Office 365, Identity, Cloud Apps)
- Device groups set to **Full remediation**
- Defender for Endpoint device discovery set to **standard discovery**

Approving or rejecting actions from AIR or attack disruption needs a **Global Administrator** or **Security Administrator** role.

**Live Response** (in Endpoints **Optional features**) gives analysts a remote shell on a compromised device to run commands, collect forensics, or clean up evasion by hand. It's off in the screenshot; nothing needs changing in the lab.

![Live Response switch in Endpoints advanced features, shown off](xdr-02-live-response.png)

## Room questions for review

| Question | Answer |
| --- | --- |
| When a threat actor tries to disable security tools, what is it referred to? | Impair Defense |
| When threat actors modify the timestamps of files and directories to avoid detection, what is it referred to? | Timestomping |
| What should be enabled to prevent attackers from disabling antivirus and security controls? | Tamper protection |
| What should be implemented to detect unauthorized changes to system or application files? | File integrity monitoring |
| Which advanced feature gives security teams direct access to compromised devices to run commands, collect forensics, or remediate by hand? | Live Response |
| What do security teams need to enable to prevent the impair defense technique? | Tamper protection |

### Lab questions

| Question | Answer |
| --- | --- |
| Which process tried to turn off the antivirus protection? | powershell_ise.exe |
| Which user account ran that process? | wks-fin-03\svc-backup |
| What was the modified value of DisableAntiSpyware? | 1 |

---

Previous: [Introduction](01-introduction.md) · [Index](../README.md)
