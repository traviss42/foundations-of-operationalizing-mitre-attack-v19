**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

## **Foundations of Operationalizing MITRE ATT&CK v19** 

# **Workbook** 

This is your working document. Fill in each section before opening the simulator. Type directly in the shaded cells. When the course is done, keep this workbook — the Northbridge scenario is the training case. Your real environment goes in its place. 

###### **How to use this workbook:** 

1.   Open in Microsoft Word or Google Docs (both work fully). 

2.   Click any shaded blue-gray cell and type your answer. The placeholder text disappears when you start typing. 

3.   To copy your work into the simulator: click the first cell of the section you want, hold Shift and click the last cell, then Ctrl+C (or ⌘C on Mac). In Google Docs you can also right-click any table and choose Select all. 

4.   Save with Ctrl+S (⌘S) to keep your work between sessions. 

###### **`YOUR COACHES AT NORTHBRIDGE CAPITAL`** 

|**`Coach`**|**`Role`**|**`Reviews`**|
|---|---|---|
|Priya Shah|CTI Lead|Triage briefs, CTI pivots, group-page<br>work|
|Jordan Reyes|Detection Engineering Lead|Behavior mapping, prioritization,<br>detection, coverage state|
|Renee Vasquez|CISO|Vendor claims, platform priorities,<br>capstone|
|Diane Kim|Security Architect|Matrix selection, mitigation vs.<br>detection|
|Alex Torres|SOC Manager|Maintenance habits, validation method<br>choice|
|Marcus Chen|CFO, Northbridge Capital|Executive brief|


##### **Course Scenario: Monday Morning Invoice Break-In** 

This chain runs through every module. Refer back to it whenever an activity calls for it. By Module 8 the artifact you build across these activities is the kind of operationalization plan you could take into a sprint review. 

|`User opens the invoice attachment`|_(the attacker gets in)_|
|---|---|
|`WinWord spawns PowerShell, encoded command`|_(code runs on the endpoint)_|
|`PowerShell reaches an unfamiliar external host`|_(the implant calls out)_|
|`A second stage loads`|_(more tooling arrives)_|
|`Short bursts of discovery commands run`|_(the attacker looks around)_|
|`A tool attempts to read the LSASS process`|_(credential theft)_|
|`Lateral movement via remote services`|_(the attacker spreads)_|
|`Data is staged locally`|_(collection)_|
|`Outbound transfer over HTTPS`|_(exfiltration)_|



_Activities 4.1, 5.1, and 6.1 pull in outside artifacts (a CTI narrative, the T1059.001 page, and the M1041 page). They reconnect to the running scenario in their reflection prompts._ 

#### **Module 1: Ecosystem and Early Triage** 

##### **Activity 1.1: Monday Morning Triage Brief** 

```
Coach: Priya Shah, CTI Lead
```

_What you build: A five-section triage brief on the Monday Morning Invoice Break-In_ 

`1. What we know — observed facts (things you could point to in a log or alert; no interpretations)` _Observed facts only — things visible in a log or alert…_ 

- A user opened an invoice attachment.
- WinWord spawned a PowerShell child process that executed an encoded command.
- Discovery commands were run on the host system.
- The tool read the LSASS process.
- Outbound data transfer occurred over HTTPS.

`2. What we think — working hypotheses (each labeled as a hypothesis with a basis line)` 

_Hypothesis: …  |  Basis: …  |  Not yet confirmed: … Hypothesis: …  |  Basis: …  |  Not yet confirmed: …_ 

- Hypothesis: Initial access was via a malicious file (spearphising attachment), the invoice attachment, which contained malicious code such as an embedded macro.
  - Basis: The user opened the attachment, which was immediately followed by WinWord opening and spawning PowerShell and running an encoded command.
  - Not yet confirmed: The email of the sender, the specific decoded command run by the malicious code, the mechanism used by the file, the attached file name/hash.
- Hypothesis: The code that ran in PowerShell established a command and contol system and downloaded additional malware from the endpoint.
  - Basis: PowerShell connected to an unknown external endpoint, which was followed by loading of a second stage.
  - Not yet confirmed: Whether the external endpoint is part of knowledge malicious infrastructure. What the capablities of the second stage are.
- Hypothesis: The malicious actor was able to identify and exfiltrate some desired data from our systems.
  - Basis: The outbound transfer over HTTPS indicates they returned a payload to their external systems.
  - Not known yet: What data was included in the exflitrated payload. Where was the outbound data sent, and is it part of a known network, and is it the same endpoint as the C2 endpoint?

`3. Open questions to close next` 

_Questions to confirm or rule out before the next call…_ 

- What was the encoded command?
- Was it determined that there was lateral movement? Were there logs, process creations on other hosts, SMB connections, etc.?
- What is the splash damage of the attack, the overall blast radius? How extensive was their access to our systems, which systems are affected? Related to this, what credentials did they obtain and what access does that provide?
- What data did they access and exflitrate? How much of it did they exflitrate?

`4. Where ATT&CK helps right now (name the ATT&CK level and at least one ID)` 

_ATT&CK level, ID, and what it lets the next team do…_

- Tactic: Initial Access ID - TA0001
  - Technique: Phishing ID - T1566
  - Sub-Technique: Spearphishing Attachment ID - T1566.001
- Tactic: Execution ID - TA0002
  - Technique: Command and Scripting Interpreter ID - T1059
  - Sub-Technique: PowerShell ID - T1059.001
- Tactic: Credential Access ID TA0006
  - Technique: OS Credential Dumping ID T1003
  - Sub-Technique: LSASS Memory ID T1003.001
- Tactic: Exfiltration ID TA0010
  - Technique: Exfiltration Over C2 Channel ID T1041

`5. Immediate next actions (two actions executable in under 15 minutes)` _1.  … 2.  …_ 

1. Decode the PowerShell command and isolate the affected host.
2. Block the external endpoints used for the initial access and exfiltration.

###### **`REFLECT`** 

**Feedback From Priya **

>**Dominant Pattern:**
>Your first draft embedded a hypothesis — lateral movement — into Section 1 as if it were an observable fact. When pressed to ground it in logs, you discovered the logs didn't exist. Rather than defend the ungrounded claim, you surfaced the gap explicitly: "The problem here is that the original triage says nothing about how this was determined." That recognition triggered the correction: facts separated from assumptions, hypotheses moved to their proper section, and gaps named as investigation tasks instead of hidden in the brief.
>The most consequential miss was earlier: I should have asked the upstream question on the first pass — "On what logs or alerts is this conclusion based?" — instead of focusing on vague language. That would have surfaced the missing evidentiary foundation immediately, rather than cycling through three revisions.

```
Of the five sections, which one is the part of your job you do least well today, and what would change at
work if that section got tighter?
```

The part of the job I did most poorly today was gaining the essential details from the initial triage investigator, and then made assumptions without the evidence to back it up. I should have realized that and either not initially put it into the report, or found out the details before submitting it. It affected multiple parts, but part 1 would have been better, and that would have improved the other sections by adding more detail to them, if I had ensured the lateral movement claim was denfensible, backup up my logs. This would have allowed me to include it in part 2 and 4 as well.


##### **Activity 1.2: Read an ATT&CK Evaluations Result Like a Decision Maker** 

```
Coach: Renee Vasquez, CISO
```

_What you build: A three-part response to the Stratosphere XDR vendor pitch_ 

_Vendor pitch: “Stratosphere XDR: Proven Against APT29. In the most recent ATT&CK Evaluations round, Stratosphere XDR achieved 100% technique-level visibility against the APT29 emulation. With analytic coverage spanning all four kill-chain phases and zero missed detections in the Initial Access category, Stratosphere XDR is the validated choice for financial services organizations prioritizing nationstate defense.”_ 

`1. What the result supports` 

_What this evaluation outcome legitimately tells you…_ 

In an ATT&CK evaluation the system is tested against MITRE ATT&CK tactics and techniques, and in this case it was done using those identified for APT29. This outcome tells us that Stratosphere XDR, in a controlled test environment, was able to detect the specific techniques associated with APT29 at the time of the evaluation. It says that the XDR detection logic has a baseline ablity to detect and identify those techniques in this test environment.

`2. What the result does not support (name each overclaim specifically, one claim per bullet)` 

_Specific claims that go beyond what the evaluation can prove…_ 

- **"validated choice for financial services organizations"** This claim has not been established. There is no indication that it complies with any financial regulations, any specific banking environments, guidelines, or even what platforms and hardware it was used on, such as cloud-based infrastructure or mainframes. It gives no indications that it adheres to regulatory practices and mandates such as FMI Oversight in Canada, or OSFI Guidelines. Additionally, MITRE ATT&CK Evaluations do not imply any sort of rank for the tool compared to others.
- **"prioritizing nationstate defense"** The evaluatiuon only says they were able to detect the techniques used for APT29 at the time of testing, in their specific test environment. It does not prove that it will work against APT29, since they are adaptable, let alone other nationstate actors.
- **"four kill-chain phases"** MITRE ATT&CK uses far more than 4 kill chain stages, even older frameworks like the Cyber Kill Chain originated at Lockheed Martin use 7 or 8 stages.
- **"zero missed detections in the Initial Access category"** It may have been able to do this in their test environment, but that does not prove that it has no blind spots even in the Initial Access tactic of ATT&CK. Zero-days cannot be predicted, it can't stop all phishing attempts, or supply-chain attacks. It also does not prove that it can stop them with any financial system architecture or our specific environment.


`3. Follow-up questions (three questions specific to Northbridge’s environment)` 

1. What was the false positive rate in your test environment? During debt closings, and quarterly investor distributions our team and external parties general large, high-urgency spikes in traffic, including wire exchanges, financial transfers, and mailbox activity. How do you distinguish legitimate volumes and urgency patterns from unauthorized changes, subtle session hijacking, distinguish between internal document collection from unauthorized collection for staging exfiltration, without resulting in high volumes of false positives that would interrupt transactions and business during highly sensitive and active phases?
2. Northbridge operates an asset management team overseeing commercial real estate and institutional investments across Canada, the US, and elsewhere, and we rely heavily on third-party property managers, external portals, M365/cloud tools. how does your XDR correlate identity anomalies across external portals and our internal M365/cloud stack? Will this be possible to manage without a full-time SIEM engineering team to maintain, build, and test custom connectors to our external partners?
3. As a Canadian investment management company that handles sensitive information, with clients both in Canada, the US, and internationally, we need to adhere to strict data-residency assurances. Would you be able to deploy your default, out-of-the-box policies into a Northbridge Capital test tenant that mirrors our M365, IAM provider, and file-sharing workflows so that our advisors can run a blind, live simulation against our systems?


#### **Module 2: TTPs Before Matrices** 

##### **Activity 2: Label the Behavior Chain and Pick Reuse-First Priorities** 

```
Coach: Jordan Reyes, Detection Engineering Lead
```

_What you build: Six-row behavior mapping + top-three priority list with deferred paragraph_ 

_Save your mapping when done. You use it again in Modules 4, 7, and 8._ 

###### **`PART 1: BEHAVIOR MAPPING`** 

For each observation, capture the tactic, level (tactic / technique / sub-technique / procedure), ATT&CK ID, and a one-line justification. 

|**`Observation`**|**`Tactic`**|**`Level`**|**`ATT&CK ID`**|**`Justification`**|
|---|---|---|---|---|
|WinWord spawned<br>powershell.exe with<br>-EncodedCommand|Execution|Sub-Technique|T1059.001 PowerShell|The adversary used PowerShell to run an encoded command.|
|PowerShell made<br>outbound HTTPS<br>connection to non-<br>allowlisted IP|Command and Control|Sub-Technique|T1071.001 Web Protocols|The adversary used standard web traffic through an encrypted HTTP connection, blending in with normal web traffic to communicate with their servers|
|cmd.exe ran<br>discovery commands<br>(whoami, ipconfig /all)|Discovery|Technique|T1033 System Owner/User Discovery, T1016 System Network Configuration Discovery|Each of the discovery commands is associated with a different technique. whoami is an attempt to identify the currently logged in user. ipconfig /all is getting information about network configurations, including IP and MAC address, but it does not meet the criteria for any ofthe sub-techniques, internation connection and wifi discovery.|
|cmd.exe ran<br>discovery commands<br>(net group)|Discovery|Sub-Technique|T1069.002 Domain Groups|net group looks at local and domain groups, and there is no indication that they used net users, so it appears they did not attempt T1087.001 Local Account sub-technique.|
|Tool attempted to<br>read LSASS process|Credential Access|Sub-Technique|T1003.001 LSASS Memory|The adversary attempted to dump any credentials that were in LSASS process memory.|
|Lateral movement<br>via remote services<br>(SMB to file share)|Laterial Movement|Sub-Technique|T1021.002 SMB/Windows Admin Shares|The adversary used SMB remote services to access a remote file share and move across the network.|
|Data staged locally|Collection|Sub-Technique|T1074.001 Local Data Staging|The data was collected on the local system prior to exfiltration.|
|Data is transferred<br>outbound over<br>HTTPS|Exfiltration|Technique|T1041 Exfiltration Over C2 Channel|The C2 channel is used to move data out over HTTPs.|


###### **`PART 2: TOP THREE TECHNIQUE-LEVEL PRIORITIES FOR NORTHBRIDGE`** 

Once Jordan signals the mapping is clean, complete these. For each: why is it reusable, why does it fit Northbridge specifically, what variant tooling would not break it. 

```
Priority 1: ATT&CK ID and name
```
T1003.001 LSASS Memory


```
   Why reusable
```

This sub-technique is resilient and reusable because it involves core OS functionality. LSASS holds active user credentials and authentication tokens, so it is a key area that people will want to attack. Regardless of what tools they use to access the LSASS process memory, they are going to have to make specific Windows OS API calls, like `OpenProcess`, `PROCESS_VM_READ`, etc.


```
   Why fit for Northbridge
```

Normally there would be strict segregation between general analysis, and senior staff like fund administrators or directors. This is a huge concern since compromising LSASS would allow them to identify cached privilege tokens from a workstation. So it is key that we have ways to detect this, and it needs to be highly robust detection that is invariant to different tooling.

###### `Variant resilience` 

Regardless of the tooling they used to access the process memory, the same memory access behaviours will be seen. If they called `prodump.exe` it will call these. If they do it using ising `MiniDump` via `comsvcs.dll` it will be found because it needs to call things like `OpenProcess` and `Process_VM_READ`.

###### `Priority 2: ATT&CK ID and name` 

T1021.002 SMB/Windows Admin Shares

###### `Why reusable` 

There are many ways to use SMB, using `net use`, but also tools like PsExec, or the laterial momvement modules provided in mailcious software like Cobalt Strike. In the end, they also rely on a predictable telemertry that indicates that SMB is being used to move laterally.

```
   Why fit for Northbridge
```

Northbridge relies heavily on file servers, shared files, containing info related to current clients, property portfolios, property data, underwriting models, etc. so being able to monitor abnormal communication, especially workstation to workstation that are not normally used, is essential.


###### `Variant resilience` 

PsExec, Impacket, both of these would still be invariant if we focus on these sub-techniques.

###### `Priority 3: ATT&CK ID and name` 

T1041 Exfiltration Over C2 Channel 

```
   Why reusable
```

Regardless of the tools used, this technique still requires the adversary to compile their files into a location and exfiltrate them. There will still be a spike in network volumne when there is exfiltration. Regardless of the method, persistent connections are needed that can signal this type of technique. Non-browser processes using persistent HTTPS connections are suspicious and occur regardless of the method used to transfer data.


```
   Why fit for Northbridge
```

Northbridge deals with a lot of personal data, intellectional property, highly sensitive data from investors, that is all very confidential. Therefore, Northbridge is a large target for malicious actors, such as users of ransomware, so being table to identify this final stage of data exfiltration in a generic and resilient way is very important. 

###### `Variant resilience` 

C2 frameworks like Cobalt Strike, Mythic, etc. even custom HTTPS software all show the same behaviour. Likewise, regardless of the tool used to create the connection, be it `Invoke-WebRequest` in PowerShell, or curl, the pattern of creating the HTTPS connection to an unauthorized IP with a spike in outbound data is invariant.


```
What you are deferring and why (name at least one specific technique and the return condition)
```

T1074.001 Local Data Staging

Analysts and other employees at Northbridge regularly need to compress and centralize various property and investment portfolios, and to send these to other recipients, such as clients, or parties involved in sales. Focusing on that behaviour would create many false positives. So standalone file creation rules are not really sufficient. If we log these file gather and archive creation data and correlate it with egress logs, we can understand and determine non-standard paths and storage locations, like ProgramData. If we can create and test a rule to ensure it has a low false positive rate, say 2 false positive tickets per week, we can try to implement a full review of this technique. Also, if we see concrete indicators like logs that use tools rarely used by finance staff, 7z.exe for example, rather than the built in capablities in Windows, that would trigger immediate responses.


#### **Module 3: Matrices and Platforms** 

##### **Activity 3.1: Pick the Matrix (and Defend It)** 

_What you build: Matrix selections and most-relevant tactics for three scenarios, prepared for the quiz_ 

_Open the ATT&CK matrices before you start: attack.mitre.org/matrices/enterprise/  |  /mobile/  |  /ics/_ 

###### **Scenarios:** 

Scenario A: A bank employee's personal-but-corporate-managed iPhone receives an SMS with a malicious link. After tapping the link, the device sends battery and location telemetry to an unknown host. 

Scenario B: At a regional electric utility's substation, an engineering workstation runs unauthorized commands that change setpoints on a PLC. Safety interlocks are disabled. 

Scenario C: A finance company's identity provider records a sudden burst of legacy authentication attempts using passwords against high-privilege service accounts. 

|**`#`**|**`Primary matrix`**|**`Secondary (if`**<br>**`hybrid)`**|**`Most relevant`**<br>**`tactic`**|**`Two-sentence`**<br>**`rationale`**|
|---|---|---|---|---|
|A|Mobile|None|TA0035 Collection|After performing an SMS phishing attack to gain initial access, the adversary is now gathering data that they are interested in. This is on being done on a mobile device, so it is a mobile attack. Potentially exfiltration, but since this is ongoing and not a one time transfer, I believe it is more aptly described as collection.|
|B|ICS|Enterprise|ICS: TA0106 Impair Project Control|The adversary is attacking the process controls at the substation and directly impacting its safety systems. This is happening on the operational technology side of the operations, dealing with the PLC that controls other systems. Since the engineering terminal that they compromised is on the enterprise side, Enterprise tactics are of interest, such Initial Access since this was used to gain access to the PLC, and therefore the Enterprise matrix should be considered.|
|C|Enterprise|None|TA0006 Credential Access|The attackers are focusing on enterprise systems, specifically identity services, attempts to access accounts using usernames and passwords previously used by accounts that have high-privileges. If they are able to access these accounts, using techniques T1110 (Brute Force) or T1110.003 (Password Spraying), they will have significant access to other resources.|


##### **Activity 3.2: From Behaviors to Platform Scope** 

```
Coach: Renee Vasquez, CISO
```

_What you build: Behavior-to-platform table for ten techniques + quarterly scope statement_ 

_Northbridge environment: heavy Windows, Office 365 / Azure AD, small AWS, business SaaS, some macOS laptops, minimal Linux. No containers, no ESXi, no Google Workspace, no network-device workstream._ 

|**`#`**|**`ATT&CK ID`**|**`ATT&CK platforms (v19)—`**<br>**`look up on`**<br>**`attack.mitre.org`**|**`Northbridge has?`**|
|---|---|---|---|
|1|T1566.001 Phishing: Spearphishing Attachment|Linux, Windows, macOS|Northbridge uses all three platforms, mainly Windows, but some degree of exposure to all.|
|2|T1059.001 Command and Scripting Interpreter: PowerShell|Linux, Windows, macOS|Yes, Windows, Linux, macOS, all of the Windows endpoints and Windows servers are vulnerable by default, others may be if PowerShell is installed|
|3|T1071.001 Application Layer Protocol: Web Protocols|ESXi, Linux, Network Devices, Windows, macOS|Linux, Windows, macOS, dominated by Windows exposure. Some network devices with limited egress.|
|4|T1033 System Owner/User Discovery|Linux, Network Devices, Windows, macOS|Some exposure to all (Windows, Linux, macOS), especially Windows. Some exposure due to some limited network devices with egress.|
|5|T1069.002 Permission Groups Discovery: Domain Groups|Linux, Windows, macOS|Exposure to Linux, Windows, and macOS. Especially Windows, and attempts to access Azue AD identity provider|
|6|T1016 System Network Configuration Discovery|ESXi, Linux, Network Devices, Windows, macOS|ESXi not a concern, but network devices, Windows, Linux, and macOS are present in our environment.|
|7|T1003.001 OS Credential Dumping: LSASS Memory|Windows|Local Security Authority Subsystem Service (LSASS) is used to manage credentials and authentication tokens on Windows only, only our Windows systems affected.|
|8|T1021.002 Remote Services: SMB/Windows Admin Shares|Windows|Windows only, can be used to access network files shares through Windows devices.|
|9|T1041 Exfiltration Over C2 Channel|ESXi, Linux, Windows, macOS|Mostly Windows, though Linux and macOS are some concern.|
|10|T1078.004 Valid Accounts: Cloud Accounts|IaaS, Identity Provider, Office Suite, SaaS|Office365, Aue AD, AWS cloud workloads, SaaS apps (HRIS, ticketing, file sharing)|



```
Scope statement — In scope for the quarter
```

For each platform, name the row numbers that justify it and what about Northbridge makes it relevant. 

Windows endpoints and servers (1, 2, 3, 4, 5, 6, 7, 8, 9): Every endpoint, and most of our servers run Windows. Windows is also a platform that can be targetted through 9 of 10 techniques in this behaviour-to-platform table.
Office 365 (10): Office 365 is explicitly targetted in 10, but 1 also affects Office 365 since it includes the mail client, and that is one of the main vectors for phishing, leading to access to cloud accounts and endpoints/servers through malicious emails.
Azure AD (10): While ATT&CK only directly mentions Identity Providers in 10, it is a significant dependency for techniques 5 and 8, since both of these are used to identify admin users and attempt to access their credentials. Windows/Linux/macOS are all direct targets of 5 and 8, but since the platforms affected in those authenticate through Azure AD, Azure AD is also at risk. Furthermore, a cloud attack, as in 10, on Azure AD is one of the most serious incidents possible since it can enable access to all system reliant on AD authentication, such as our extensive Windows endpoint and server infrastructure.
Cloud workloads in AWS (IaaS) (10): Row 10 directly targets IaaS, and while it is a small component of our overall infrastructure, it is vulnerable if credentials elsewhere are compromised, which is a major concern.
SaaS apps (10): SaaS apps are not directly involved in most techniques, aside from 10, but because they rely on Azure AD and utilize our shared identity provider infrastructure, it is still a major concern, and attacks on these platforms can affect other systems.


`Scope statement — Out of scope for the quarter` For each excluded platform, say why (not present, or no row targets it). 

macOS laptops (1, 2, 3, 4, 5, 6, 9): All of the relevant techniques are already covered by Windows efforts, there are no uniquely macOS related ones. Since it is such a small part of our infrastructure, it can be deferred.
Minimal Linux footprint (a few servers) (1, 2, 3, 4, 5, 6, 9): Similar to macOS, there are no Linux specific techniques in our list of behaviours. We have few servers using Linux, this is not a priorty this quarter.
ESXi: We do not use this, it is not a concern.
Google Workspace: We use Office 365, also not a concern for us.
Network devices (3, 4, 6): Egress is handled by existing proxy controls, we have very modest network egress. Unless this changes, this is not a concern that needs to be handled this quarter.
Containers - None used, can be ignored this quarter unless we begin utilizing them.


#### **Module 4: ATT&CK Objects and CTI** 

##### **Activity 4: CTI Narrative to Group Page Triage** 

```
Coach: Priya Shah, CTI Lead
```

_What you build: Behavior-first pivot path + three-technique group-page triage with actor-label refusal paragraph_ 

_Open the APT28 group page before you start: attack.mitre.org/groups/G0007/  —  Vendor brief with NightForge / Storm-1812 / APT28 overlap is in your lab guide, Activity 4._ 

###### **`PART 1: PIVOT PATH`** 

Draft your steps before you open the simulator. First step is technique extraction, not actor lookup. 

```
Step 1
```

_Pivot step 1…_ 

###### `Step 2` 

_Pivot step 2…_ 

###### `Step 3` 

_Pivot step 3…_ 

###### `Step 4` 

_Pivot step 4…_ 

###### `Step 5` 

_Pivot step 5…_ 

```
Naming ambiguity note (commit to ATT&CK IDs; call out which vendor labels are aliases)
```

_Which names are vendor aliases vs. ATT&CK-aligned labels…_ 

###### **`PART 2: GROUP PAGE TRIAGE`** 

Once Priya signals the pivot is sound, complete your three picks. For each: why this technique given Northbridge’s environment, what evidence on the group page corroborates relevance, what you will not do with the actor label. `Technique 1: ATT&CK ID and name` 

```
12
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

_Triage pick 1 — technique ID and name…_ 

```
   Why (environment fit)
```

_Why this fits Northbridge’s environment…_ 

```
   Evidence (procedure detail or software reference on the group page)
```

_Evidence from the group page…_ 

```
   What we refuse to do with the actor label
```

_One specific thing we will not do because of the actor label…_ 

###### `Technique 2: ATT&CK ID and name` 

_Triage pick 2 — technique ID and name…_ 

```
   Why (environment fit)
```

_Why this fits Northbridge’s environment…_ 

```
   Evidence (procedure detail or software reference on the group page)
```

_Evidence from the group page…_ 

```
   What we refuse to do with the actor label
```

_One specific thing we will not do because of the actor label…_ 

```
Technique 3: ATT&CK ID and name
```

_Triage pick 3 — technique ID and name…_ 

```
   Why (environment fit)
```

_Why this fits Northbridge’s environment…_ 

```
   Evidence (procedure detail or software reference on the group page)
```

```
13
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

_Evidence from the group page…_ 

```
   What we refuse to do with the actor label
```

_One specific thing we will not do because of the actor label…_ 

```
What you refuse to do with the APT28 label (name at least one specific failure mode)
```

_A position you could state in a planning meeting — name the failure mode specifically…_ 

###### **`REFLECT`** 

```
In the last CTI brief you read at work, what did you open first: a technique page, a group page, or a
vendor blog? What would have changed if you had started somewhere else?
```

_Your reflection here…_ 

```
The refusal paragraph is the hardest part of the triage. Why?
```

_Your reflection here…_ 

###### **`DEFINITION OF DONE`** 

- ☐  Pivot path lists steps in order, first step is technique extraction 

- ☐  At least three technique IDs named in the pivot path 

- ☐  Naming ambiguity note distinguishes vendor labels from ATT&CK-aligned labels 

- ☐  Three triage picks each defended with environment-fit rationale 

- ☐  Refusal paragraph names at least one specific failure mode 

- ☐  No pick is justified by software name alone 

- ☐  Priya accepted both pieces, OR manual alternative completed 

- ☐  Both reflect prompts answered 

```
14
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

#### **Module 5: Detection** 

##### **Activity 5.1: Detection Approach from a Technique Page** 

```
Coach: Jordan Reyes, Detection Engineering Lead
```

_What you build: Three-part read of T1059.001’s detection content, related to Northbridge_ 

_Open before starting:  T1059.001 — attack.mitre.org/techniques/T1059/001/  —  DET0455 — attack.mitre.org/detectionstrategies/DET0455/ Northbridge telemetry: CrowdStrike Falcon EDR (process creation, parent-child lineage, command line, module loads), Windows Security 4688 (strong on workstations, patchy on servers), PowerShell Script Block logging 4103-4106 (workstations, not all servers), no Sysmon fleet-wide, outsourced managed SIEM._ 

```
What the page’s analytic anchors on
```

Name the behavioral chain in your own words. Then name one durable and one evadable mutable element, one line each saying why. 

```
   Behavioral chain the analytic anchors on
```

_The behavioral chain in your own words…_ 

```
   Most durable element (and why it survives tool and flag changes)
```

_Durable element and why…_ 

```
   Most evadable element (and why it goes blind when the attacker adjusts)
```

_Evadable element and why…_ 

```
Required data components and where the telemetry comes from at Northbridge
```

|**`Data component (from the page)`**|**`Northbridge source`**|**`Coverage notes (gaps, thin spots)`**|
|---|---|---|
|_…_|_…_|_…_|
|_…_|_…_|_…_|
|_…_<br>_…_|_…_<br>_…_|_…_<br>_…_|



```
Which mutable element Northbridge hinges on
```

Name the element. Explain why something specific about Northbridge makes it the decisive dial. Setting its value is the rule-writer’s job. 

```
   Element
```

```
15
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

_The mutable element…_ 

```
   Why it is decisive at Northbridge (environment-specific reason, not generic)
```

_Environment-specific reason…_ 

###### `Tradeoff` 

```
   What this anchor catches well
```

_What it catches…_ 

```
   What it misses (include at least one behavior missed because of a Northbridge data-source gap)
```

_What it misses, including a specific data-source gap…_ 

###### **`REFLECT`** 

```
Reading the T1059.001 page, what surprised you about the modern detection content (Detection Strategies,
Analytics, Data Components) compared to the old format?
```

_Your reflection here…_ 

```
Pick a real detection in your environment. Is it behavior-anchored or keyword-anchored? What would change
if you rewrote it from the technique page?
```

_Your reflection here…_ 

###### **`DEFINITION OF DONE`** 

- ☐  Each data component mapped to a Northbridge source, with at least one gap flagged 

- ☐  Mutable element named from the page and justified with an environment-specific reason 

- ☐  You explained why parent-child is the durable dial and the encoded-command match is evadable 

- ☐  Tradeoff names what the approach does not catch, including a data-source gap 

- ☐  Setting the dial’s value was left to the rule-writer 

- ☐  Jordan accepted your read, OR manual alternative completed 

- ☐  Both reflect prompts answered 

##### **Activity 5.2: Diagnose the Validation Result** 

```
Coach: Jordan Reyes, Detection Engineering Lead
```

```
16
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

_What you build: A diagnosis of why the validation run failed + prioritized corrective action_ 

Complete this pre-sim prep before entering the simulator. Jordan has partial information and will answer only what you ask. _Case brief: Jordan’s team built a T1059.001 detection from your Activity 5.1 brief and deployed it. A validation run executed using an internal test rig. The analytic did not fire. Related events are visible in the SIEM._ 

###### **`PRE-SIM PREP: DIAGNOSTIC CANDIDATES`** 

For each candidate, write the evidence that would point to it: 

|**`Candidate`**|**`Evidence that would point to it`**|
|---|---|
|Telemetry absence|_…_|
|Pipeline issue|_…_|
|Analytic mismatch|_…_|
|Tuning|_…_|



```
Diagnostic questions, ordered by which rules out the most candidates first
```

```
   Question 1
```

_Diagnostic question 1…_ 

```
   Question 2
```

_Diagnostic question 2…_ 

```
   Question 3
```

_Diagnostic question 3…_ 

```
   Question 4
```

_Diagnostic question 4…_ 

###### **`AFTER THE SIMULATOR SESSION`** 

```
Diagnosis (name the specific cause among the four candidates — no hedging)
```

_Telemetry absence / Pipeline issue / Analytic mismatch / Tuning — state which one and why…_ 

```
Corrective action (sequenced, addressed to the right owner)
```

```
17
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

_2.  … 3.  …_ 

```
Evidence of success (specific observables that would confirm the action worked)
```

_Observable evidence of success — not aspirational…_ 

###### **`REFLECT`** 

```
Pick a real validation failure you have seen. Did the team default to “the rule is bad,” or did they
diagnose? What would the diagnostic question order have been?
```

_Your reflection here…_ 

```
The four-candidate frame prevents premature commit. What other diagnostic frames in your work could benefit
from a similar structure?
```

_Your reflection here…_ 

###### **`DEFINITION OF DONE`** 

- ☐  At least two diagnostic questions asked before committing to a diagnosis 

- ☐  Diagnosis names the specific cause among the four candidates 

- ☐  Corrective action is sequenced and addressed to the right owner 

- ☐  Evidence of success is observable, not aspirational 

- ☐  Jordan’s reveal aligned with your diagnosis, OR manual alternative completed 

- ☐  Both reflect prompts answered 

```
18
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

#### **Module 6: Mitigations and D3FEND** 

##### **Activity 6.1: Read M1041 for Decisions, Not Description** 

_What you build: A four-part read of the M1041 page for the Module 6 quiz_ 

_Open before starting:  M1041 — attack.mitre.org/mitigations/M1041/  —  D3FEND — d3fend.mitre.org_ 

Bar for “decision-relevant”: “If I made this concrete, the security architecture would change.” Reference detail is not decision content. `Decision-relevant item 1` 

```
   Excerpt or paraphrase from the M1041 page
```

_What the page says…_ 

```
   Decision at Northbridge
```

_The concrete decision this forces at Northbridge…_ 

```
Decision-relevant item 2
```

```
   Excerpt or paraphrase from the M1041 page
```

_What the page says…_ 

```
   Decision at Northbridge
```

_The concrete decision this forces at Northbridge…_ 

```
Risk mechanism (M1041 does not “prevent” most things — name whether it changes likelihood, impact, or
attacker cost, and why)
```

_Likelihood of compromise / impact of compromise / attacker cost to succeed — which one and why…_ 

```
D3FEND clarification (one D3FEND technique that sharpens an implementation choice from the page; not used
as ranking)
```

_D3FEND technique + what it adds that the ATT&CK page alone does not…_ 

```
Sufficiency — one technique on the M1041 list where M1041 alone is sufficient
```

_Technique where M1041 alone is sufficient…_ 

```
19
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

```
Sufficiency — one technique where M1041 is necessary but not sufficient (name what would complete the
defense)
```

_Technique where M1041 is necessary but not sufficient + what would complete it…_ 

###### **`REFLECT`** 

```
M1041 is one of the older mitigations and many programs treat it as a checkbox. Where in your own program
is M1041 listed as “implemented” but actually working against the wrong risk dimension?
```

_Your reflection here…_ 

```
D3FEND is vocabulary, not ranking. Pick one D3FEND term and explain what it adds that “control” or
“mitigation” does not.
```

_Your reflection here…_ 

###### **`DEFINITION OF DONE`** 

- Two decision-relevant items identified with specific Northbridge decisions 

- ☐ 

- ☐  Risk mechanism named at the likelihood / impact / attacker-cost level 

- D3FEND used as vocabulary for one specific implementation choice, not as ranking 

- ☐ 

- Sufficiency section names one technique each for sufficient and necessary-but-not-sufficient 

- ☐ 

- ☐  Module 6 quiz completed 

- ☐  Both reflect prompts answered 

##### **Activity 6.2: Look Up Mitigations and Detections on ATT&CK (Instructor Demo)** 

_What you build: Instructor-led walkthrough — no simulator, no submission required_ 

Follow along on your own screen. The instructor walks through T1003.001 on attack.mitre.org: mitigations (Credential Access Protection M1043, Privileged Account Management M1026) and detection data sources. The same path works for any technique. 

###### **Optional: try it yourself (5 minutes)** 

Pick any technique from the running scenario. Open its ATT&CK page. 

```
Technique I chose
```

_Technique name and ID…_ 

```
One mitigation ATT&CK lists for it
```

_Mitigation name and ID…_ 

```
One data component needed to detect it
```

```
20
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

_Data component name…_ 

```
21
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

#### **Module 7: Tools and Maintenance** 

##### **Activity 7.1: Coverage Reality Check: Unknown, Claimed, Validated** 

```
Coach: Jordan Reyes, Detection Engineering Lead
```

_What you build: Five-row coverage state assessment with two next actions — for the Module 7 quiz_ 

_State definitions — Unknown: no evidence either way.  Claimed: we believe we have coverage (tool or vendor claim) but untested within 90 days.  Validated: controlled test in our environment, expected outcome observed, artifacts captured, within 90 days._ 

###### **`PRE-SIM PREP: QUESTIONS TO ASK JORDAN`** 

You do not start with the facts. Jordan does. For each technique, write the question you will ask. 

|**`Technique`**|**`Question you will ask Jordan`**|
|---|---|
|T1566.001 Spearphishing Attachment|_…_|
|T1059.001 PowerShell|_…_|
|T1003.001 LSASS Memory|_…_|
|T1021.002 SMB Lateral Movement|_…_|
|T1041 Exfiltration over C2|_…_|



###### **`COVERAGE STATE ASSESSMENT (FILL IN AFTER ELICITING FACTS FROM JORDAN)`** 

|**`Technique`**|**`State`**|**`Evidence justification (one`**<br>**`sentence, grounded in what Jordan`**<br>**`told you)`**|
|---|---|---|
|T1566.001 Spearphishing Attachment|_…_|_…_|
|T1059.001 PowerShell|_…_|_…_|
|T1003.001 LSASS Memory|_…_|_…_|
|T1021.002 SMB Lateral Movement|_…_|_…_|
|T1041 Exfiltration over C2|_…_|_…_|



###### **`TWO NEXT ACTIONS TO MOVE COVERAGE TOWARD VALIDATED`** 

Justify the sequence: which first and why. 

```
22
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

###### `Action 1` 

_Next action 1…_ 

```
   Why first (sequencing rationale)
```

_Why action 1 goes first…_ 

###### `Action 2` 

_Next action 2…_ 

```
   Why second (sequencing rationale)
```

_Why action 2 goes second…_ 

###### **`REFLECT`** 

```
In your own coverage report, what proportion of techniques are Validated by evidence versus Claimed by tool
capability? Be honest.
```

_Your reflection here…_ 

```
The Unknown state is the most useful one. Why?
```

_Your reflection here…_ 

###### **`DEFINITION OF DONE`** 

- ☐  Facts elicited from Jordan (or read from the manual-alternative facts brief) 

- ☐  All five techniques have a state and a one-sentence evidence justification 

- ☐  No Validated state rests on a deployed tool or vendor claim alone 

- ☐  No Unknown row inflated to Claimed on telemetry alone 

- ☐  Two next actions named with sequencing rationale, and both move state 

- ☐  Module 7 quiz completed 

- ☐  Both reflect prompts answered 

##### **Activity 7.2: Tool Fit and Maintenance Habit** 

```
Coach: Alex Torres, SOC Manager
```

_What you build: A sustainable ATT&CK update habit for a two-person team_ 

```
23
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

_Northbridge setup: two-person team (you and Sam). Artifacts kept: prioritized-technique Navigator layer + detection coverage-notes doc. Tools on hand: ATT&CK Sync and Navigator. Current state: no one owns version drift, last two ATT&CK releases skipped._ 

_Draft your update habit here before sending it to Alex:_ 

```
Owner — a person or role who owns ATT&CK version drift
```

_Owner of version drift…_ 

```
Artifacts kept current — name them specifically, not “we review coverage”
```

_Named artifacts kept current…_ 

```
What happens on each ATT&CK release (and the tool you use to see what changed)
```

_Release routine and tool…_ 

```
Why this is sustainable for a two-person team
```

_Why it is sustainable…_ 

```
Revision after Alex’s pushback (if needed)
```

_Revised habit after Alex’s pushback…_ 

###### **`REFLECT`** 

```
Maintenance habits are where ATT&CK programs die quietly. What is one habit in your work that is currently
heroic and would break the first time someone took a sabbatical?
```

_Your reflection here…_ 

```
Who owns version drift in your real program right now? If the answer is “no one,” what is the smallest
habit that would change that?
```

_Your reflection here…_ 

###### **`DEFINITION OF DONE`** 

- ☐  Habit names an owner, a small named set of artifacts, and a release-driven routine using Sync 

☐  Habit is sustainable for a two-person team (no heroic weekly all-hands or monthly full re-maps) 

```
24
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

- ☐  Alex locked your habit in, OR self-checked against the worked example and rubric 

- ☐  Module 7 quiz completed 

- ☐  Both reflect prompts answered 

```
25
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

#### **Module 8: Capstone** 

##### **Activity 8.1: Capstone Behavior Map and Validation Priorities** 

```
Coach: Renee Vasquez, CISO
```

_What you build: Full behavior map of the running scenario + five prioritized techniques to validate_ 

_Current coverage picture: T1566.001 Claimed (entry point, untested), T1059.001 Validated (tested 2026-04-15), T1071.001 Claimed (C2, untested), Discovery cluster Unknown (low validation value), T1003.001 Unknown (choke point: credential access), T1021.002 Unknown (spreads access), T1041 Claimed (DLP/proxy, untested), T1078.004 Unknown (choke point: cloud identity reuse)._ 

###### **`BEHAVIOR MAP — EXTEND YOUR ACTIVITY 2 MAPPING`** 

Every observation in the running scenario gets a row. Tactic, level, ATT&CK ID, one-line justification. 

|**`Observation`**|**`Tactic`**|**`Level`**|**`ATT&CK ID`**|**`Justification`**|
|---|---|---|---|---|
|User opens invoice<br>attachment,<br>WinWord spawned|_…_|_…_|_…_|_…_|
|WinWord spawned<br>PowerShell with<br>-EncodedCommand|_…_|_…_|_…_|_…_|
|PowerShell reached<br>external host over<br>HTTPS|_…_|_…_|_…_|_…_|
|Second stage loaded|_…_|_…_|_…_|_…_|
|Discovery commands<br>(whoami, net group,<br>ipconfig /all)|_…_|_…_|_…_|_…_|
|Tool attempted to<br>read LSASS process|_…_|_…_|_…_|_…_|
|Lateral movement<br>via SMB to file share|_…_|_…_|_…_|_…_|
|Data staged locally|_…_|_…_|_…_|_…_|
|Data transferred<br>outbound over<br>HTTPS|_…_|_…_|_…_|_…_|



###### **`TOP FIVE VALIDATION PRIORITIES FOR NEXT QUARTER`** 

Reason from impact, choke points, and coverage state. Unknown and Claimed choke points go first. Already-Validated techniques and low-value discovery techniques belong in the deferred set. 

|**`Rank`**<br>**`ATT&CK ID and name`**|**`Coverage state`**|**`Why it ranks here`**<br>**`(impact / choke point +`**<br>**`coverage state)`**|
|---|---|---|



```
26
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

|1|_…_|_…_<br>_…_|
|---|---|---|
|2|_…_|_…_<br>_…_|
|3|_…_|_…_<br>_…_|
|4|_…_|_…_<br>_…_|
|5|_…_|_…_<br>_…_|





<!-- Start of picture text -->
…<br><!-- End of picture text -->

```
Deferred — what you are keeping off the top-five list and why (be specific)
```

_Deferred techniques and rationale…_ 

###### **`REFLECT`** 

```
In your own program, what most often sets validation order: impact, habit, or whatever is loudest that
week? Should it be the choke points that are still unproven?
```

_Your reflection here…_ 

```
The capstone forces synthesis. Which earlier module’s skill was hardest to integrate here?
```

_Your reflection here…_ 

###### **`DEFINITION OF DONE`** 

- ☐  Behavior map is complete with a row for every observation in the running scenario 

- ☐  No procedure detail appears as the technique label in any row 

- ☐  Five validation priorities listed, each reasoned from impact/choke points and coverage state 

- ☐  Deferred set names what is deferred and why 

- ☐  Renee accepted both deliverables, OR manual alternative completed 

- ☐  Both reflect prompts answered 

```
27
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

##### **Activity 8.2: Brief the Executive** 

```
Coach: Marcus Chen, CFO, Northbridge Capital
```

_What you build: Plain-language executive brief answering three questions Marcus can act on_ 

Draft your answers before you open the simulator. If an answer requires knowing what a technique ID means to understand, rewrite it. Marcus has ten minutes and three questions. 

`Gap: What is the most important gap, and what happens if it stays open?` Name a specific gap and a concrete consequence. No framework jargon. 

_Specific gap + concrete consequence — no jargon…_ 

`Resource priority: Where should the first resource go, and why that one over everything else?` One clear recommendation with a reason tied to impact and coverage state. Not a list. 

_Single recommendation + reason tied to impact and coverage state…_ 

`Progress milestone: How will Marcus know in six months that the program is working?` Time-bounded. Names a specific deliverable. Verifiable by someone without ATT&CK knowledge. 

_Specific, time-bounded, verifiable milestone…_ 

```
Revision after Marcus’s pushback (he will challenge your weakest answer)
```

_Revised answer after Marcus’s pushback…_ 

###### **`REFLECT`** 

```
Which of Marcus’s three questions was hardest to answer without jargon?
```

_Your reflection here…_ 

```
If your own manager asked these three questions tomorrow, how close is your current answer to something you
would actually use?
```

```
28
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

_Your reflection here…_ 

###### **`DEFINITION OF DONE`** 

- ☐  Marcus accepted your gap explanation and priority recommendation 

- ☐  You revised your weakest answer in response to Marcus’s pushback 

- ☐  Progress answer names a specific, verifiable milestone 

- ☐  Both reflect prompts answered 

```
29
```

**AttackIQ Academy** `|    Foundations of Operationalizing MITRE ATT&CK v19  —  Workbook` 

### **After the Course** 

The invoice scenario is the training case. Your real work starts here. Swap the Northbridge setup for your own organization. `Your environment (platforms, tools, team size)` 

_Real environment description…_ 

```
The behaviors you care about (your threat model, not a theoretical one)
```

_Real threat model behaviors…_ 

```
Your current coverage state (Unknown, Claimed, or Validated for each priority technique)
```

_Current coverage state…_ 

`Your choke points (which behaviors multiply attacker options most in your environment)` _Real choke points…_ 

`Your maintenance habit (who owns version drift, what artifacts, what release cadence)` _Real maintenance habit…_ 

_The frameworks from this course are the same. The scenario changes. The discipline does not._ 

```
Foundations of Operationalizing MITRE ATT&CK v19  —  AttackIQ Academy
```

```
30
```

