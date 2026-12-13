# Agentic AI SOC Lab

**Continuation of Nokia Network Lab | Same VMs, New Mission**  
*Ubuntu 192.168.6.129 | Kali 192.168.6.130 | New: Windows Server 192.168.6.131*

---

## What This Project Is

The Nokia lab proved you understand how networks work at the packet level. This lab proves you can defend them.

You are building a working SOC that mirrors what CrowdStrike calls an "Agentic SOC" and what Bell Cyber calls an "Autonomous SOC" — except you're building it from scratch in a home lab using open-source tools and the Claude API as your AI brain. Every phase maps directly to what RBC's JD calls out under Must Have and Nice to Have. By the end you will have closed every gap in your resume, including the SOAR one, and you will have something genuinely impressive to walk an RBC panel through.

---

## The One Thing You Need to Understand Before Starting

### The Industry Problem You Are Solving

CrowdStrike's summit material says adversaries now move laterally in 27 seconds and attacks from AI-enabled adversaries increased 89% in 2025. Bell Cyber says traditional SOC analysts take 30–40 minutes per alert triage. The math does not work — you cannot have humans manually triaging in 40 minutes when attackers pivot in 27 seconds.

The solution both companies landed on is the same: an **agentic AI layer** that sits between your security tools and your human analysts. The AI ingests the raw alert, investigates it automatically, scores the risk and confidence, executes safe automated responses, and only hands off to a human when the situation needs judgment. Humans stop triaging low-confidence noise and start doing what only humans can do — threat hunting, strategy, and high-stakes decisions.

That is exactly what you are going to build. Not a simulation of it — a working version of it, running on real infrastructure, detecting real attacks from Kali against a real Active Directory domain.

---

## Resume Gap You Are Fixing Right Now

**The resume line that is currently a bluff:**  
*"Conducted memory forensics using Volatility and integrated a SOAR product with playbook-driven solutions to automate routine security tasks and accelerate incident response."*

The Volatility part is real. The SOAR integration is not — yet. Phase 7 of this lab builds exactly that using Shuffle, an open-source SOAR platform. After Phase 7 is done that line becomes 100% accurate and you can walk a panel through every playbook in detail. This is not optional — if RBC calls you in with a referral, SOAR is guaranteed to come up because it is on the JD under Must Have.

---

## Lab Architecture

### Current (Nokia Lab)

```
VMware VMnet8 NAT — 192.168.6.0/24
├── Ubuntu Server 26.04    192.168.6.129    HTTP/DNS servers, Python scripts, tcpdump
└── Kali Linux 2025.2      192.168.6.130    Traffic generation, Wireshark, attacks
```

### Target Architecture (SOC Lab — Full)

```
VMware VMnet8 NAT — 192.168.6.0/24
├── Ubuntu Server 26.04    192.168.6.129    Wazuh SIEM, Shuffle SOAR, Python AI Agent
├── Kali Linux 2025.2      192.168.6.130    Red team attacks, Wireshark, OSINT tools
└── Windows Server 2022    192.168.6.131    Active Directory DC, Sysmon, Wazuh Agent
```

One new VM. That is all you need to add. Everything else gets installed on the two VMs you already have.

**Windows Server 2022 Evaluation** — Microsoft gives this away free for 180 days. No licence needed. Download from microsoft.com/en-us/evalcenter. It is a full production OS, nothing is disabled, it just prompts you to activate after 180 days.

---

## How This Maps to Industry

### CrowdStrike Agentic SOC Blueprint (Their 3 Steps)

CrowdStrike describes their Agentic SOC as three steps: unify data, activate AI agents, orchestrate governed detection and response.

| CrowdStrike Step | What You Build | Which Phase |
|---|---|---|
| Unify data | Wazuh SIEM ingesting logs from all 3 VMs | Phase 5 + 6 |
| Activate AI agents | Claude-powered Python agent doing autonomous triage | Phase 8 |
| Orchestrate governed detection and response | Shuffle SOAR playbooks executing actions with human oversight guardrails | Phase 7 + 8 |

### Bell Cyber ASOC (Their 5 AI Capabilities)

Bell says their ASOC AI layer does five things: correlates signals, investigates automatically, calculates risk and confidence scores, executes containment when safe, escalates complex incidents to humans.

| Bell ASOC Capability | What You Build | Which Phase |
|---|---|---|
| Correlate signals across security tools | Wazuh rules correlating Windows + network events | Phase 6 |
| Investigate alerts automatically | Claude API triage engine with context enrichment | Phase 8 |
| Calculate risk and confidence scores | Python scoring model in AI agent | Phase 8 |
| Execute containment when safe | Shuffle playbook: auto-block IP via iptables | Phase 7 |
| Escalate complex incidents to humans | Claude generates structured incident report for analyst | Phase 8 |

Bell's stated target is threat containment under 5 minutes. Your lab will hit that target.

---

## RBC JD Alignment — Every Must Have and Nice to Have

### Must Have

| RBC Requirement | How Your Lab Covers It | Phase |
|---|---|---|
| Investigation and triage activities of security events | Full triage workflow: alert → AI investigation → human escalation | Phase 6, 7, 8 |
| Security Operations Center experience | Working SOC with SIEM, SOAR, AI triage, and real AD attacks | All phases |
| Microsoft Windows and Unix/Linux OS | Windows Server AD domain + Ubuntu SIEM + Kali attacker | Phase 5 onwards |
| Scripting — bash, Python, regex, PowerShell | Python AI agent + PowerShell AD scripts + bash automation | Phase 5, 7, 8 |
| SIEM technology (IDS/IPS, WAF, NDR/EDR) | Wazuh SIEM + Snort IDS already from Nokia + Suricata NDR added | Phase 6 |
| **SOAR product experience** | **Shuffle SOAR with 3 working playbooks — fixes resume gap** | **Phase 7** |
| Cybersecurity frameworks (Kill Chain, NIST, MITRE ATT&CK) | Every detection rule tagged to MITRE ATT&CK TTP | Phase 6, 9 |
| Rotating pager duty / after-hours response | AI agent designed for autonomous after-hours operation | Phase 8 |

### Nice to Have

| RBC Requirement | How Your Lab Covers It | Phase |
|---|---|---|
| Malware analysis experience | Already on resume (Volatility + memory forensics) | Existing |
| Strong networking — TCP/IP packet level | Entire Nokia lab is this | Existing |
| Bachelor's in Computer Science | Already on resume | Existing |
| Industry certifications (SANS, ISC2, ISACA) | Security+ already earned, CySA+ in progress | Existing |

---

## The Six Phases

---

## Phase 5 — Windows Server and Active Directory

**Theme: Build the target enterprise environment that the SOC actually defends**

Every real SOC is defending Active Directory. AD is Microsoft's identity and access management system — it controls who can log in where, what they can access, and how the network is organized. It is also the number one target for attackers. Pass-the-Hash, Kerberoasting, Golden Ticket, DCSync — every major Active Directory attack is a direct attack on AD. If you are going into a SOC and you have never touched AD, that is a gap. Phase 5 closes it.

**What you install:**
- Windows Server 2022 Evaluation on a new VMware VM
- Active Directory Domain Services (AD DS)
- DNS Server role (AD requires its own DNS)
- Sysmon — Microsoft's free advanced logging agent (SwiftOnSecurity configuration — the industry standard)

**What you configure:**
- Domain name: `dchc.lab`
- Domain Controller: `dc01.dchc.lab` at 192.168.6.131
- Organisational Units: one `DCHC` OU containing Staff (Clinical, Counselling, Front Desk, Community Programs, IT), Computers, Groups and Disabled Users (simulates real enterprise)
- User accounts: 10 fake employees across the department OUs, each in a department security group
- Security settings on DC01: domain password and lockout policy (PowerShell), local audit policy (auditpol), and PowerShell script block logging (registry)
- Moving the audit and logging settings into the Default Domain Controllers Policy GPO is a Phase 6 task

**What you verify:**
- Sysmon logs appearing in Windows Event Viewer
- Audit and PowerShell script block logging events (for example 4104) appearing locally in Event Viewer

**Why this matters for RBC:** RBC runs a massive Active Directory environment across every branch and subsidiary including City National Bank. The JD mentions responding to incidents against "RBC's global environment." That environment is AD. Knowing how AD works, what logs it generates, and what attack activity looks like in those logs is foundational.

**Resume line this produces:**  
"Deployed Windows Server 2022 Active Directory domain controller instrumented with advanced audit policy, PowerShell script block logging and Sysmon, establishing Windows endpoint telemetry for SOC detection engineering."

**Estimated time to complete: 1–2 days**

---

## Phase 6 — Detection Engineering

**Theme: Build the rules that generate alerts — this is what "triage analyst" actually means**

A triage analyst's job is to look at alerts and decide what is real and what is noise. But before you can triage alerts you need alerts. Detection engineering is the craft of writing the rules that produce those alerts. Every alert in a real SOC is the output of a rule that someone wrote. Phase 6 teaches you to write those rules.

**What you install:**
- Wazuh on Ubuntu (manager, indexer and dashboard). The dashboard is a web page you open from your laptop or Kali at `https://192.168.6.129`, so Ubuntu stays headless
- Wazuh agent on DC01 — forwards Windows event logs (Security, Sysmon, PowerShell) into your SIEM

**Carried over from Phase 5:**
- Move the audit policy and script block logging into the Default Domain Controllers Policy GPO, then re-verify with `auditpol /get`
- Raise the Security event log size before the attack tests
- Decide where network detection (Suricata) sits, since an IDS only sees traffic that passes it

**What you attack (from Kali):**
- Brute force SSH against Ubuntu
- Brute force RDP against Windows Server
- Port scan against the whole subnet
- Mimikatz credential dumping simulation against Windows
- PowerShell download cradle (the most common malware delivery technique)
- LDAP enumeration against Active Directory

**What you detect (Wazuh custom rules):**
- Rule 1: SSH brute force — 5+ failed logins in 60 seconds from same IP
- Rule 2: RDP brute force — Windows Event ID 4625 threshold
- Rule 3: Port scan detection — rapid connection attempts across many ports
- Rule 4: PowerShell script block logging — suspicious encoded commands
- Rule 5: Privilege escalation — Event ID 4672 (special privileges assigned at login)
- Rule 6: AD enumeration — excessive LDAP queries from non-DC host
- Rule 7: Account lockout — Event ID 4740
- Rule 8: New user created — Event ID 4720 (lateral movement indicator)

**What you verify:**
- Wazuh agent checking in on the Ubuntu Wazuh dashboard
- Sysmon, Security and PowerShell logs from DC01 arriving in the SIEM
- Windows security events (logins, policy changes) visible in the SIEM in real time

**Every rule gets tagged to MITRE ATT&CK:**  
- Brute force → T1110  
- PowerShell → T1059.001  
- LDAP enumeration → T1018 (Remote System Discovery)  
- Privilege escalation → T1078 (Valid Accounts)

**What you tune:**  
After each attack you review the alerts — were there false positives? Were there missed detections? You adjust thresholds and retest. This is the "tuning of monitoring rules" that RBC specifically calls out in the JD.

**Why this matters for RBC:** The JD says "Collaborate with partner groups for tuning of monitoring rules and automation of security tasks." That is exactly this phase. You are not just using a pre-built SIEM — you are writing detection logic, testing it against real attacks, and tuning it.

**Resume line this produces:**  
"Engineered 8 custom Wazuh detection rules mapped to MITRE ATT&CK TTPs, validated against live red team attacks including AD enumeration, PowerShell execution, and brute force campaigns."

**Estimated time to complete: 2–3 days**

---

## Phase 7 — SOAR: Shuffle Playbooks

**Theme: Automate the mechanical response tasks so analysts focus on judgment — and fix the resume gap**

SOAR stands for Security Orchestration Automation and Response. It is the automation layer that sits between your SIEM and your response actions. When Wazuh generates an alert, instead of an analyst having to manually look up the IP's reputation, check if the user account is still active, block the IP, and send a notification — SOAR does all of that automatically.

Shuffle is an open-source SOAR platform. It runs in Docker on your Ubuntu VM. It has a visual drag-and-drop playbook builder and supports webhook integrations with Wazuh.

**What you install:**
- Docker on Ubuntu (if not already installed)
- Shuffle SOAR via Docker Compose
- VirusTotal API key (free tier — 4 lookups/minute)

**Playbook 1: Brute Force Auto-Response**  
Trigger: Wazuh alert fires for SSH brute force  
Actions:  
1. Extract the attacker's source IP from the alert  
2. Query VirusTotal API — is this IP known malicious?  
3. If malicious: auto-block via iptables on Ubuntu, log the action, create an incident note  
4. If unknown: send Slack/email notification to analyst with full context for manual review  
This is what Bell ASOC means by "execute containment actions when safe."

**Playbook 2: Privilege Escalation Investigation**  
Trigger: Wazuh alert fires for Event ID 4672 (special privileges at login)  
Actions:  
1. Extract the username from the alert  
2. Query Active Directory — is this account in the expected privileged group?  
3. Pull the last 10 login events for that user from Wazuh  
4. Calculate risk score: business hours login = lower risk, off-hours login = higher risk  
5. Generate an enriched incident note with all context  
6. Escalate to analyst if risk score exceeds threshold

**Playbook 3: Malware Alert Containment**  
Trigger: Wazuh alert fires for suspicious PowerShell execution  
Actions:  
1. Record the full command that was executed  
2. Hash extraction and VirusTotal lookup  
3. Identify the affected host  
4. Send isolation recommendation to analyst (in a real enterprise this would auto-isolate via EDR API — your lab documents this as the design pattern)  
5. Create a structured incident ticket with the IOC, host, user, time, and recommended response

**Why this matters for RBC:**  
The JD explicitly lists "Experience with SOAR product" under Must Have. This phase gives you real hands-on SOAR experience you can describe in detail. The referral gets you in the door — this phase gets you through the technical interview.

**Resume line this produces:**  
"Implemented Shuffle SOAR with Wazuh webhook integration, building three automated playbooks covering brute force IP blocking via VirusTotal enrichment, privilege escalation investigation with AD context querying, and malware alert containment workflows."

**Estimated time to complete: 2–3 days**

---

## Phase 8 — Agentic AI SOC

**Theme: Build the CrowdStrike/Bell ASOC equivalent — autonomous triage under 5 minutes**

This is the phase that makes your lab unique. Every candidate applying for that RBC role will have a SIEM and maybe a SOAR. Nobody else is walking in with a working Agentic AI SOC that they built themselves using the Claude API.

**The concept:**  
You write a Python agent — a background process running on Ubuntu — that polls the Wazuh API every 30 seconds. When it finds a new alert it sends the full alert context to Claude using the Anthropic API. Claude is instructed to act as a Tier 1 SOC analyst. It analyzes the alert, determines severity, identifies the likely MITRE ATT&CK TTP, calculates a confidence score (0–100), writes a structured triage summary, and recommends one of three actions: auto-contain (low severity, high confidence), escalate (high severity or low confidence), or monitor (low severity, low confidence). The agent executes auto-contain decisions immediately via Shuffle. Escalations get formatted as a full incident report and sent to a dashboard. Everything is logged with timestamps.

Bell's target is under 5 minutes from alert to containment decision. Your agent runs this loop every 30 seconds.

**What you build:**

**Component 1: Wazuh Alert Poller**  
Python script that calls the Wazuh REST API, retrieves new alerts since the last check, and queues them for processing. Runs as a Linux systemd service — always on, survives reboots.

**Component 2: Claude Triage Engine**  
Python function that constructs a structured prompt containing the alert data, sends it to Claude API (claude-sonnet-4-6), and parses the structured JSON response. The prompt includes: current alert, last 5 alerts from the same source IP, MITRE ATT&CK context for the detected TTP, and a template for the output format.

**Component 3: Risk Scoring Model**  
Python logic that combines Claude's confidence score with contextual factors: time of day (off-hours = higher risk), user account type (admin account = higher risk), frequency (same IP seen 3x this hour = higher risk), asset criticality (DC event = highest risk). Produces a final risk score 0–100 and maps to LOW / MEDIUM / HIGH / CRITICAL.

**Component 4: Automated Response Dispatcher**  
Python function that calls the Shuffle API to trigger the correct playbook based on risk score and alert type. LOW confidence or CRITICAL severity → human escalation only. HIGH confidence + LOW/MEDIUM severity → auto-trigger containment playbook.

**Component 5: Incident Report Generator**  
For every ESCALATE decision, Claude generates a structured report: Executive Summary (2 sentences), Technical Details (what happened, IOCs, affected assets), MITRE ATT&CK mapping, Recommended Actions (prioritized), and Confidence Assessment. This is what a Tier 2 analyst actually receives.

**Component 6: SOC Dashboard**  
A Python Flask web app (runs on Ubuntu, accessible at 192.168.6.129:5000 from your Windows or host machine) that shows: live triage queue with status badges, risk score timeline chart, top attacker IPs, MITRE ATT&CK heatmap of detected TTPs, and AI-generated incident reports for escalated events. This is your portfolio centrepiece — you can screen-share this in an interview.

**Sample Claude triage output:**

```
TRIAGE RESULT
Alert: Failed SSH authentication — 47 attempts in 60 seconds
Source IP: 185.220.101.x (Tor exit node)
Affected Asset: Ubuntu 192.168.6.129

MITRE ATT&CK: T1110.001 — Brute Force: Password Guessing
Confidence Score: 94/100
Risk Level: HIGH

Triage Summary:
Confirmed brute force attack from a known Tor exit node against SSH port 22
on the Ubuntu server. The attack volume (47 attempts/60s) significantly
exceeds the noise threshold. Source IP has 89% malicious reputation on
VirusTotal with 34 vendor detections. No successful authentication observed
in the window.

Recommended Action: AUTO-CONTAIN
Rationale: High confidence, clear attack signature, no signs of successful
breach. Immediate IP block via iptables is safe and low-risk.

Escalation Note: If authentication succeeds before containment executes,
immediately escalate to Tier 2 for full incident response.
```

**Why this matters for RBC:**  
The JD says "Proactive searching activities to look for unknown threats." It says "automation of security tasks." It says "accurate and timely reporting." The agentic AI layer does all three simultaneously. More importantly, it demonstrates you understand the next evolution of SOC operations — not just how today's SOC works, but where it is going. That is the kind of thinking that stands out in a referral-backed application.

**Resume line this produces:**  
"Architected a Claude API-powered agentic SOC triage engine in Python achieving sub-5-minute alert-to-decision cycles, implementing autonomous risk scoring, MITRE ATT&CK contextualisation, automated Shuffle SOAR dispatch, and structured AI-generated incident reports for Tier 2 escalation."

**Estimated time to complete: 4–5 days**

---

## Phase 9 — Threat Hunting and Red Team Simulation

**Theme: Stop waiting for alerts — go looking for what the alerts missed**

Threat hunting is the practice of proactively searching your environment for evidence of compromise that your detection rules did not catch. This is different from reactive triage — you are not responding to an alert, you are forming a hypothesis about attacker behaviour and then going to look for it in your logs.

**Active Directory attacks you simulate from Kali:**

- **Kerberoasting** (T1558.003): Request Kerberos service tickets for service accounts, extract and crack them offline. Generates distinctive Event ID 4769 with encryption type 0x17 (RC4) — exactly what threat hunters look for.

- **Pass-the-Hash** (T1550.002): Use Mimikatz to extract NTLM hashes from memory and authenticate without knowing the plain-text password. Generates anomalous login patterns — same account from two IPs simultaneously.

- **LDAP Enumeration** (T1087.002): Use BloodHound from Kali to map the entire AD domain — every user, group, and trust relationship. Generates a flood of LDAP queries that hunters look for as a pre-attack reconnaissance indicator.

- **Living-off-the-Land** (T1218): Use legitimate Windows tools (certutil, mshta, regsvr32) in malicious ways. No custom malware — these are signed Microsoft binaries. Tests whether your detection rules catch abuse of trusted tools, not just malware signatures.

**Threat hunting playbooks you write:**

For each attack you write a hunting query (Wazuh saved search + explanation), a hypothesis statement ("I believe there is a Kerberoasting attack in progress because..."), a list of what evidence you found and what it means, and a detection rule improvement if your existing rules missed it.

This directly maps to RBC's JD requirement: "Proactive searching activities to look for unknown threats and suspicious behavior within the environment."

**Why this matters for RBC:**  
Most triage analysts are reactive — they wait for alerts. The JD specifically calls out proactive hunting as a separate capability. Having documented hunting playbooks that you ran against real AD attacks is a significant differentiator.

**Resume line this produces:**  
"Conducted proactive threat hunting across Active Directory environment, executing Kerberoasting, Pass-the-Hash, and LDAP enumeration simulations and authoring corresponding hunting playbooks with Wazuh queries and MITRE ATT&CK mapping."

**Estimated time to complete: 2–3 days**

---

## Phase 10 — Portfolio, Documentation, and the RBC Story

**Theme: Connect everything into a narrative that answers every RBC JD requirement**

The Nokia lab worked because the documentation told a coherent story — here is the problem, here is what I built, here is every command, here is the result, here is why it matters. Phase 10 does the same for the SOC lab.

**What you produce:**

A new GitHub repository: `Agentic-AI-SOC-Lab`

```
Agentic-AI-SOC-Lab/
├── README.md                          ← The main story — architecture, phases, RBC JD coverage table
├── phase5_active_directory.md         ← Full Windows Server + AD setup guide
├── phase6_detection_engineering.md   ← All 8 rules, attack commands, Wazuh config
├── phase7_soar_playbooks.md           ← Shuffle setup, all 3 playbooks documented
├── phase8_agentic_ai_soc.md           ← Full AI agent architecture and code walkthrough  
├── phase9_threat_hunting.md           ← All 4 simulations + hunting playbooks
├── src/
│   ├── ai_agent/                      ← Python AI triage agent (all components)
│   ├── shuffle_playbooks/             ← Exported Shuffle workflow JSON files
│   └── detection_rules/              ← Wazuh custom rules XML
├── results/                           ← Screenshots of dashboard, detections, AI triage output
└── rbc_jd_coverage.md                 ← Explicit mapping: every JD requirement → where you covered it
```

**The `rbc_jd_coverage.md` document** is the one that matters most. It is a single document where every line of the RBC JD appears on the left and exactly which phase/script/screenshot covers it appears on the right. If you get an interview you email this to your referral contact before the panel. It shows you read the JD carefully and built deliberately toward it.

**Estimated time to complete: 1–2 days**

---

## Full Timeline Estimate

| Phase | What You Build | Time |
|---|---|---|
| Phase 5 | Windows Server + Active Directory | 1–2 days |
| Phase 6 | Detection Engineering — 8 custom rules | 2–3 days |
| Phase 7 | SOAR — 3 Shuffle playbooks | 2–3 days |
| Phase 8 | Agentic AI SOC — Python + Claude API | 4–5 days |
| Phase 9 | Threat Hunting — 4 AD attack simulations | 2–3 days |
| Phase 10 | Documentation + Portfolio | 1–2 days |
| **Total** | | **12–18 days** |

This is aggressive but realistic if you dedicate 3–4 hours per day. Phase 8 is the heavy one — budget extra time there.

---

## What Your Portfolio Looks Like When This Is Done

You will have two repositories on GitHub:

**Nokia-Network-Lab** — proves you understand how networks work (packets, protocols, Python automation, DDoS detection)

**Agentic-AI-SOC-Lab** — proves you can defend networks (Active Directory, SIEM, SOAR, Agentic AI triage, threat hunting)

Together they cover every single requirement on the RBC JD from both directions — networking foundations from Nokia, detection and response from this lab. No other candidate applying for that role has built both.

The Agentic AI SOC component specifically mirrors the language RBC's industry partners (CrowdStrike and Bell) are using right now. When an RBC security leader asks "have you seen the CrowdStrike Agentic SOC work?" your answer is "yes, I built a home lab version of that architecture."

---

## Starting Phase 5 — What You Need Before the First Command

1. **Download Windows Server 2022 Evaluation ISO** — microsoft.com/en-us/evalcenter/evaluate-windows-server-2022 — choose 64-bit ISO, ~5GB download

2. **VMware RAM budget** — Windows Server needs minimum 4GB RAM assigned in VMware, 8GB recommended. Check your host machine has enough headroom with Ubuntu + Kali already running.

3. **Disk space** — Allocate 60–80GB for the Windows Server VM. NTFS. Dynamic allocation is fine.

4. **VMnet8 network** — Same network as your existing VMs. The Windows Server will get DHCP from VMware, then you set a static IP of 192.168.6.131 in the NIC settings.

Say the word and Phase 5 starts — every command, every setting, every reason why, nothing skipped.

---

*Lab: Ubuntu 192.168.6.129 | Kali 192.168.6.130 | Windows Server 192.168.6.131 | VMnet8 NAT*  
*Nokia Network Lab → Agentic AI SOC Lab | April – May 2026 → Ongoing*





