# Phase 5: Active Directory Domain and Security Telemetry

> **Part of:** Agentic AI SOC Lab (continuation of the Nokia Network Lab, same VMs, new mission)
> **Status:** Complete. Snapshot taken at the end of the phase.
> **Domain:** `dchc.lab` (NetBIOS `DCHC`) | **Domain controller:** `DC01` at `192.168.6.131`

---

## 1. Goal

The AI triage engine in this lab needs two things before it can do anything useful:

1. **An environment worth defending:** a real Windows domain with users, groups, policies and a domain controller that attacks can be run against.
2. **Telemetry worth analysing:** logs rich enough to detect real Active Directory attacks (password spraying, Kerberoasting, DCSync, credential dumping, log tampering).

Phase 5 delivers both. It builds the domain on Windows Server 2022, then turns DC01 into a **high-quality log source** using Windows audit policy, PowerShell script block logging, Sysmon and correct time sync.

**What this phase deliberately does not do:** install a SIEM or ship logs anywhere. DC01 only has to *produce* good logs. Collection (Wazuh agent or any other SIEM) is the next phase.

---

## 2. Final Architecture

```
VMware VMnet8 NAT - 192.168.6.0/24 (gateway 192.168.6.2)
├── Ubuntu Server   192.168.6.129   Planned: SIEM, SOAR, Python AI agent
├── Kali Linux      192.168.6.130   Attacker (red team, traffic generation)
└── DC01 (Windows Server 2022)  192.168.6.131
        ├── Active Directory Domain Services + DNS  (dchc.lab)
        ├── Advanced audit policy  (account, Kerberos, DS access, process creation)
        ├── PowerShell script block logging  (Event 4104)
        ├── Sysmon 15.22 + SwiftOnSecurity config
        └── NTP-synced clock, Eastern time zone
```

| Component | Value |
|---|---|
| OS | Windows Server 2022 Standard Evaluation (Desktop Experience), 180-day eval |
| VM | 4 GB RAM, 2 vCPU, 60 GB disk, NAT network adapter, UEFI firmware |
| Hostname | `DC01` |
| Domain / forest | `dchc.lab` (new forest) |
| NetBIOS name | `DCHC` |
| IP | `192.168.6.131/24`, gateway `192.168.6.2`, DNS = itself (`192.168.6.131`) |
| DNS forwarder | `192.168.6.2` (VMware NAT router) |

---

## 3. Key Decisions

| Decision | Choice | Why |
|---|---|---|
| Domain name | `dchc.lab`, not `soc.lab` | The lab began as a health-centre IT support practice environment. A forest rename means demoting and rebuilding the DC, so the name was settled before promotion. Wazuh/Sysmon/detections do not depend on the domain name. **The main README still says `soc.lab` and needs updating.** |
| DC address | Static IP | A DC cannot change address. VMware DHCP leases are 30 minutes. |
| DNS on the DC | Points to itself, with a forwarder | AD clients locate the DC through DNS SRV records. |
| Audit approach | Targeted, not "audit everything" | Volume overwrites evidence, buries signal and costs SIEM ingest. Each audit setting maps to a specific detection (section 6). |
| Sysmon config | SwiftOnSecurity | Community-vetted baseline that keeps useful events and filters most noise. |
| SIEM / agent | Deferred to next phase | No SIEM is installed yet, and the SIEM choice is still open. |

---

## 4. Part A: Building the Domain

### A1. Download the ISO
**Purpose:** Get a free, fully functional Windows Server image.
1. Go to the Microsoft Evaluation Center and choose **Windows Server 2022 > ISO**.
2. Select **English (United States)**, **64-bit**.
3. Save as `SERVER_EVAL_x64FRE_en-us.iso` (about 5 GB).

### A2. Create the VM in VMware
**Purpose:** An empty VM that boots from the ISO.
1. **File > New Virtual Machine > Typical**.
2. Choose **I will install the operating system later** (avoids Easy Install problems with the evaluation ISO).
3. Guest OS: **Microsoft Windows > Windows Server 2022**.
4. Name: `DC01`. Disk: **60 GB**.
5. **Customize Hardware:** Memory 4096 MB, Processors 2, Network Adapter **NAT**, CD/DVD **Use ISO image file** > the downloaded ISO.
6. Finish. Do not power on yet.

### A3. Install Windows Server
**Purpose:** Install the OS (Active Directory is a role added afterwards, not a separate OS).
1. Power on and click inside the VM. At **"Press any key to boot from CD or DVD"**, press a key immediately.
2. Choose **Windows Server 2022 Standard Evaluation (Desktop Experience)**. Do not pick the entry without Desktop Experience (that is Server Core, no GUI).
3. Choose **Custom: Install Microsoft Server Operating System only**.
4. Select the 60 GB unallocated drive and click Next. The VM reboots on its own.
5. **On the reboots, do not press a key at the "Press any key" prompt**, or it re-enters the installer.
6. Set the built-in Administrator password. Complexity is enforced by default (see section 8).
7. Log in (`Ctrl+Alt+Insert` sends Ctrl+Alt+Del to the VM).

Optional: install **VMware Tools** (VM > Install VMware Tools) for clipboard sharing, drag and drop and better display.

### A4. Read the current network settings
```powershell
ipconfig /all
```
**What it does:** Shows the adapter configuration. It revealed `DHCP Enabled: Yes`, a 30-minute lease from VMware's DHCP server (`192.168.6.254`), gateway `192.168.6.2`. A DC must not depend on a lease.

### A5. Set a static IP
**Purpose:** Fixed address for the DC.
1. `Win + R` > `ncpa.cpl` > right-click **Ethernet0 > Properties > IPv4 > Properties**.
2. **Use the following IP address:** `192.168.6.131`, mask `255.255.255.0`, gateway `192.168.6.2`.
3. **Preferred DNS:** `192.168.6.2` (temporary, changed to itself after promotion).
4. Click **OK** on both windows (closing with the X discards the change).

**Verify:** `ipconfig /all` shows `DHCP Enabled: No` and no lease lines.

### A6. Rename the server
```powershell
Rename-Computer -NewName DC01 -Restart
```
**What it does:** Replaces the random hostname with `DC01` and reboots. **Verify:** `hostname` prints `DC01`.

### A7. Install the AD DS role
**Purpose:** Add the Active Directory Domain Services role (promotion to DC is a separate step).
1. **Server Manager > Manage > Add Roles and Features**.
2. **Role-based or feature-based installation**, select `DC01`.
3. Tick **Active Directory Domain Services**, accept the management tools, **Install**.
4. Do not promote yet.

### A8. Promote DC01 to a domain controller
**Purpose:** Create the new forest `dchc.lab`. This installs DNS and makes DC01 the first DC and Global Catalog.
1. Server Manager notification flag > **Promote this server to a domain controller**.
2. **Add a new forest**, root domain `dchc.lab`.
3. Default functional levels. **DNS server** and **Global Catalog** ticked.
4. Set a **DSRM password** (directory recovery password). Store it outside the repo.
5. The "cannot create a delegation for this DNS server" warning is normal in a lab. Continue.
6. NetBIOS name `DCHC`. Default paths.
7. Prerequisites check passes (yellow warnings are acceptable) > **Install**. The server restarts.
8. Log in as `DCHC\Administrator`.

### A9. Point DNS at itself and add a forwarder
**Purpose:** AD relies on DNS SRV records to locate the DC. VMware's router knows nothing about `dchc.lab`.
1. `ncpa.cpl` > IPv4 properties > **Preferred DNS server** `192.168.6.131`. OK on both windows.
2. Test:
   ```powershell
   nslookup dchc.lab
   ```
   **Expected:** `192.168.6.131`.
3. **Server Manager > Tools > DNS** > right-click `DC01` > **Properties > Forwarders > Edit** > add `192.168.6.2`. The "Unable to resolve" message beside the IP is only a missing reverse (PTR) record on VMware's router and does not affect forwarding.
4. Test outside resolution:
   ```powershell
   nslookup google.com
   ```
   **Expected:** a "Non-authoritative answer" with IPs.

### A10. Domain structure (summary)
Built with Active Directory Users and Computers and PowerShell. Detailed help-desk procedures are out of scope for this document.

```
dchc.lab
└── OU=DCHC
    ├── Staff
    │   ├── Clinical
    │   ├── Counselling
    │   ├── Front Desk
    │   ├── Community Programs
    │   └── IT
    ├── Computers
    ├── Groups        (8 Global security groups: department + printer/share access)
    └── Disabled Users
```

- 10 test users spread across the department OUs, each in their department group.
- Domain password and lockout policy, set for realistic lockout behaviour:
  ```powershell
  Set-ADDefaultDomainPasswordPolicy -Identity dchc.lab -LockoutThreshold 5 `
    -LockoutDuration 00:30:00 -LockoutObservationWindow 00:30:00 `
    -MinPasswordLength 8 -ComplexityEnabled $true
  ```
  **What it does:** Locks an account after 5 bad passwords for 30 minutes and requires 8+ characters with complexity. The lockout events (4740) later feed password-spray detections.
- Tier 1 help-desk drills (lockout, password reset, group access, offboarding) were practised and verified. They are not documented here.

---

## 5. Part B: Security Telemetry (SOPs)

**SOP format used below:** Purpose, Prerequisites, Procedure, Verification, Rollback, Notes.

---

### SOP-5.1: Enable targeted audit policy

**Purpose:** Windows only writes security events for categories being audited. Close the gaps needed to detect AD attacks.

**Prerequisites:** Local Administrator on DC01, elevated PowerShell.

**Procedure**

1. Check the current state (read-only):
   ```powershell
   auditpol /get /category:"Account Management","Account Logon","Logon/Logoff"
   ```
   **Baseline found:** Logon = Success and Failure; Account Lockout, User Account Management, Security Group Management, Kerberos events and Credential Validation = **Success only**; Directory Service categories and Process Creation not set (Process Creation was *No Auditing* by default).

2. Enable the missing categories:
   ```powershell
   auditpol /set /subcategory:"Kerberos Authentication Service" /success:enable /failure:enable
   auditpol /set /subcategory:"Kerberos Service Ticket Operations" /success:enable /failure:enable
   auditpol /set /subcategory:"Credential Validation" /success:enable /failure:enable
   auditpol /set /subcategory:"User Account Management" /success:enable /failure:enable
   auditpol /set /subcategory:"Security Group Management" /success:enable /failure:enable
   auditpol /set /subcategory:"Directory Service Access" /success:enable
   auditpol /set /subcategory:"Directory Service Changes" /success:enable
   auditpol /set /subcategory:"Audit Policy Change" /success:enable /failure:enable
   auditpol /set /subcategory:"Process Creation" /success:enable
   ```
   **What each does:**

   | Subcategory | Adds | Why |
   |---|---|---|
   | Kerberos Authentication Service (S+F) | 4768, 4771 | Failed pre-authentication = spraying; AS-REP roasting |
   | Kerberos Service Ticket Operations (S+F) | 4769 | Kerberoasting (RC4 service tickets) |
   | Credential Validation (S+F) | 4776 | NTLM failures = brute force |
   | User Account Management | 4720, 4724, 4725, 4738 | Account created, password reset, disabled, changed |
   | Security Group Management | 4728/4729, 4732/4733, 4756 | Privilege group changes |
   | Directory Service Access | 4662 | DCSync (replication rights) |
   | Directory Service Changes | 5136 | Tampering with AD objects |
   | Audit Policy Change (S+F) | 4719 | Attacker disabling logging |
   | Process Creation | 4688 | What ran on the host |

3. Include the command line in process creation events:
   ```powershell
   reg add "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System\Audit" /v ProcessCreationIncludeCmdLine_Enabled /t REG_DWORD /d 1 /f
   ```
   **What it does:** Without this, 4688 shows the program but not its arguments.

**Verification**
```powershell
auditpol /get /category:"Account Logon","DS Access","Detailed Tracking","Policy Change"
```
Expect Success and Failure on the Kerberos lines, Credential Validation and Audit Policy Change; Success on Directory Service Access, Directory Service Changes and Process Creation.

**Rollback:** `auditpol /set /subcategory:"<name>" /success:disable /failure:disable`, or revert the VM snapshot.

**Notes**
- `auditpol` sets **local** policy. On a DC, Group Policy can overwrite it. The production route is **Default Domain Controllers Policy > Advanced Audit Policy Configuration** (and "Include command line in process creation events" under Administrative Templates > System > Audit Process Creation).
- Do not audit everything: the Security log defaults to about 20 MB and overwrites old events. High-volume categories (for example Filtering Platform) can roll the log in minutes and erase the evidence you need.

---

### SOP-5.2: Enable PowerShell script block logging

**Purpose:** Attackers use PowerShell heavily and obfuscate it. Script block logging records the *decoded* code as it executes (Event 4104).

**Prerequisites:** Elevated PowerShell.

**Procedure**
```powershell
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" /v EnableScriptBlockLogging /t REG_DWORD /d 1 /f
```
**What it does:** Sets the policy value that turns on script block logging machine-wide.

**Verification**
1. **Close PowerShell and open a new elevated window.** The setting is read when a session starts, so testing in the old window proves nothing.
2. Run a marker command, then search for it:
   ```powershell
   Write-Output "sbl-test-dchc2"
   Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-PowerShell/Operational'; Id=4104} -MaxEvents 50 |
     Where-Object { $_.Message -like '*sbl-test-dchc2*' } | Select-Object TimeCreated,Id | Format-Table -AutoSize
   ```
   **Expected:** at least one Event 4104 row.

**Rollback:** `reg delete "HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" /v EnableScriptBlockLogging /f`

**Notes**
- Dumping unfiltered 4104 events prints large Microsoft diagnostic scripts. Always filter by text or time. This is the same signal-versus-noise problem detections face.
- PowerShell auto-logs some suspicious-looking blocks even with the policy off, so a 4104 for the `reg add` command itself is not proof. Use a marker command in a fresh session.

---

### SOP-5.3: Install Sysmon with the SwiftOnSecurity configuration

**Purpose:** Windows logs say *that* something happened. Sysmon records what the machine actually *did*: process creation with full command line and parent, network connections, file creation, and process access to LSASS. Most AD attack detections rely on it.

**Prerequisites:** Internet access from DC01 (provided by the DNS forwarder), elevated PowerShell.

**Procedure**
```powershell
mkdir C:\Tools\Sysmon
cd C:\Tools\Sysmon
Invoke-WebRequest -Uri https://download.sysinternals.com/files/Sysmon.zip -OutFile Sysmon.zip -UseBasicParsing
Expand-Archive Sysmon.zip -DestinationPath . -Force
Invoke-WebRequest -Uri https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml -OutFile sysmonconfig.xml -UseBasicParsing
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

| Command | What it does |
|---|---|
| `mkdir` / `cd` | Create and enter a tools folder |
| `Invoke-WebRequest` (Sysmon.zip) | Download Sysmon from Microsoft Sysinternals |
| `Expand-Archive` | Unzip it |
| `Invoke-WebRequest` (sysmonconfig.xml) | Download the SwiftOnSecurity rule file that decides what is logged |
| `Sysmon64.exe -accepteula -i sysmonconfig.xml` | Install the Sysmon service and kernel driver with that config |

**Result observed:** Sysmon v15.22, config schema 4.50, driver `SysmonDrv` and service `Sysmon64` started.

**Verification**
1. Service state:
   ```powershell
   Get-Service Sysmon64
   ```
   **Expected:** `Running`.
2. Generate and find a real event (Event ID 1, process created):
   ```powershell
   whoami
   $e = Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'; Id=1} -MaxEvents 50 | Where-Object { $_.Message -like '*whoami.exe*' } | Select-Object -First 1
   $e.Message -split "`n" | Select-String 'Image:|CommandLine:|User:'
   ```
   **Observed:** `Image: C:\Windows\System32\whoami.exe`, the full command line, `User: DCHC\Administrator`, and `ParentImage` = `powershell.exe`.

**Rollback / maintenance**
- Update the config: `.\Sysmon64.exe -c sysmonconfig.xml`
- Show the active config: `.\Sysmon64.exe -c`
- Uninstall: `.\Sysmon64.exe -u`

**Notes**
- **Sysmon has no GUI.** It is a sensor (service plus driver) that writes into the Windows Event Log. To browse manually: **Event Viewer > Applications and Services Logs > Microsoft > Windows > Sysmon > Operational**. In practice analysts view these logs in the SIEM.
- Sysmon events used most: **1** process created, **3** network connection, **10** process access (LSASS credential dumping), **11** file created, **7** image loaded, **13** registry value set.

---

### SOP-5.4: Fix time zone and time synchronisation

**Purpose:** Kerberos rejects tickets when clocks differ by more than 5 minutes, and SIEM timelines break when hosts disagree on time. In a domain, the DC is the time source, so it must be correct.

**Procedure**
```powershell
Set-TimeZone -Id "Eastern Standard Time"
w32tm /config /manualpeerlist:"pool.ntp.org" /syncfromflags:manual /reliable:yes /update
Restart-Service w32time
w32tm /resync
w32tm /query /status
```

| Command | What it does |
|---|---|
| `Set-TimeZone` | Sets the correct zone |
| `w32tm /config ...` | Points the Windows Time service at an external NTP pool and marks DC01 a reliable source |
| `Restart-Service w32time` | Applies the new configuration |
| `w32tm /resync` | Forces an immediate sync |
| `w32tm /query /status` | Shows the source and last sync |

**Verification:** `Get-Date` matches a trusted clock within seconds; `/query /status` lists the NTP source.

**Rollback:** Revert the snapshot or reconfigure the peer list.

---

### SOP-5.5: Recovery point (VMware snapshot)

**Purpose:** Freeze a known-good state so attack tests and later phases can be undone in minutes.

**Procedure:** Select `DC01` > **VM > Snapshot > Take Snapshot** > name `AD-Phase5-complete` > description `AD built + audit policy + PS logging + Sysmon + time sync` > **Take Snapshot** (VM can stay running).

**Recovery:** **VM > Snapshot > Revert to Snapshot** (or Snapshot Manager).

---

## 6. Detection Coverage Map

Which telemetry from this phase supports which detection (to be built and tested in the detection engineering phase).

| Attack / behaviour | Primary evidence | Source configured here |
|---|---|---|
| Password spraying / brute force | 4625 (failed logon), 4771 (Kerberos pre-auth failed), 4776 (NTLM validation failed), 4740 (lockout) | Audit policy |
| Kerberoasting | 4769 with RC4 ticket encryption (0x17) for service accounts | Kerberos Service Ticket Operations |
| AS-REP roasting | 4768 with pre-authentication type 0 | Kerberos Authentication Service |
| DCSync | 4662 with replication rights (Replicating Directory Changes / All) by a non-DC account | Directory Service Access (see gaps) |
| Credential dumping (LSASS) | Sysmon 10, target `lsass.exe`, suspicious access masks | Sysmon |
| Malicious PowerShell | 4104 script content; Sysmon 1 / 4688 with `-enc` style arguments | Script block logging, Sysmon, process creation |
| Audit log tampering | 4719 (policy change), 1102 (log cleared) | Audit Policy Change |
| Account / privilege abuse | 4720, 4724, 4725, 4728/4732/4756 | User Account and Security Group Management |
| Suspicious process execution | Sysmon 1, 4688 with command line | Sysmon, process creation |

---

## 7. Event ID Quick Reference

| ID | Meaning |
|---|---|
| 4624 / 4625 | Successful / failed logon |
| 4662 | Operation performed on an AD object (DCSync indicator) |
| 4688 | Process created |
| 4719 | Audit policy changed |
| 4720 | User account created |
| 4724 | Password reset attempt |
| 4725 | User account disabled |
| 4728 / 4729 | Member added / removed, **global** security group |
| 4732 / 4733 | Member added / removed, **local / domain local** group |
| 4738 | User account changed |
| 4740 | Account locked out |
| 4768 / 4769 / 4771 | Kerberos TGT request / service ticket request / pre-auth failed |
| 4776 | NTLM credential validation |
| 5136 | Directory object modified |
| 4104 | PowerShell script block logged |
| Sysmon 1 / 3 / 7 / 10 / 11 / 13 | Process create / network connection / image load / process access / file create / registry set |

---

## 8. Troubleshooting Log

| Problem | Cause | Fix |
|---|---|---|
| VM showed `EFI Network ... Time out` | Missed the "Press any key to boot from CD or DVD" prompt, fell through to network boot | Restart and press a key right away, or use **Power On to Firmware > Boot Manager > EFI VMware Virtual SATA CDROM Drive** |
| Boot Manager menu appeared mid-install | Reboot during setup could not choose a boot device | Choose **Boot normally**, or the NVMe disk entry |
| Installer reappeared with partitions and about 3 GB used | A keypress at a reboot's "Press any key" prompt sent it back into setup | Delete the partitions, reinstall, and do not press a key on reboots |
| Administrator password rejected on a brand-new machine | Password complexity is on by default on Windows Server | 8+ characters, 3 of 4 character classes, not containing the username |
| Static IP "did not apply" | Dialogs closed without clicking OK | Re-enter and OK both windows; verify `DHCP Enabled: No` |
| DNS Manager showed "Unable to resolve" for the forwarder | No reverse (PTR) record on VMware's router | Harmless. Verify with `nslookup google.com` |
| Pasted 4104 query returned a huge script | Unfiltered 4104 includes Microsoft's own diagnostic scripts | Filter by `Message -like` or time window |
| Script block logging test inconclusive | Setting is read at session start; the command itself can be auto-logged | Test with a marker command in a **new** session |
| Sysmon "has no GUI" | It is a sensor, not a viewer | Event Viewer path above, or PowerShell, or the SIEM |
| Dates from DC01 looked wrong | Clock and time zone unsynchronised | SOP-5.4 |
| Standard user could not log on at the DC console | Expected: only privileged accounts may log on locally to a DC (event 4625, status `0xC000015B`) | Not a fault. A good example of a benign, explainable 4625 |

---

## 9. Lessons Learned

- **Active Directory is a role, not an OS.** Install the AD DS role, then promote the server.
- **DNS is the foundation of AD.** Clients find the DC through SRV records. A wrong DNS server is the classic cause of "cannot log in to the domain".
- **Sensors versus viewers.** Windows auditing and Sysmon generate events. The Event Viewer or a SIEM is where you read them.
- **Collect with intent.** Every audit setting should map to a detection. Over-collecting causes log rollover, alert fatigue and SIEM cost.
- **Verify in a fresh context.** Settings such as script block logging are read at session start, and a convincing-looking log line can be misleading.
- **Group scope decides the event ID.** The department groups are Global, so membership changes log **4728/4729**, not 4732/4733. Detections must account for group scope.
- **Group membership and OU placement are separate.** Removing groups does not move the account.
- **Local audit policy can be overwritten by GPO** on a DC. Use the Default Domain Controllers Policy for a durable configuration.

---

## 10. Interview Talking Points

- **"What did you build?"** A Windows Server 2022 domain controller for `dchc.lab`, then instrumented it as a security log source: advanced audit policy, PowerShell script block logging, Sysmon with the SwiftOnSecurity config, and correct time sync. It is the attack surface and telemetry the AI triage engine works against.
- **"Why not enable all auditing?"** The Security log wraps quickly, noise buries real signal, and SIEMs charge or slow down by volume. I enable categories that map to specific detections, such as 4771 for spraying, 4769 for Kerberoasting and 4662 for DCSync.
- **"What does Sysmon add over Windows logs?"** Process creation with full command line and parent, network connections, file and registry activity, and LSASS access (Event 10). Windows logs show an account did something; Sysmon shows what the host ran.
- **"How would you detect Kerberoasting?"** Alert on 4769 service ticket requests using RC4 encryption (0x17) for user service accounts, especially one account requesting many service tickets in a short window.
- **"Why does time sync matter on a DC?"** Kerberos tolerates 5 minutes of skew by default, and mismatched clocks break SIEM correlation across hosts.
- **"What is script block logging?"** Event 4104 records the deobfuscated PowerShell that actually executed, which defeats most encoding tricks.
- **"What would you do next?"** Ship these logs to a SIEM, write and test detections with attacks from Kali, then let the AI agent triage the alerts.

---

## 11. Gaps and Handoff to Phase 6

**Not done in Phase 5 (deliberately or pending):**
- **No SIEM or log shipping yet.** The SIEM choice is still open. The Wazuh agent (or equivalent) is installed once the SIEM exists.
- **DCSync detection needs validation.** 4662 only fires if the domain root has the right audit entries (SACL) for replication rights. Confirm during the DCSync test.
- **Optional audit categories still off:** Directory Service Replication, Group Membership, Other Logon/Logoff Events, Account Lockout *failure*.
- **Security log size** is still the default (about 20 MB). Raise it before attack tests, for example:
  ```powershell
  wevtutil sl Security /ms:268435456
  ```
- **Windows Firewall logging and network IDS (Suricata)** are not configured. An IDS on the Ubuntu VM only sees traffic that passes it, so the virtual network design needs a decision.
- **Move audit settings into GPO** (Default Domain Controllers Policy) for durability.
- **README update:** domain is `dchc.lab`, not `soc.lab`.

**Phase 6 starting state:** DC01 snapshot `AD-Phase5-complete`; Ubuntu `192.168.6.129` (SIEM/SOAR/agent not yet installed); Kali `192.168.6.130`.

**Suggested Phase 6 order:** choose and install the SIEM on Ubuntu, enroll DC01, confirm Sysmon/Security/PowerShell logs arrive, then build and test detections with Kali attacks (spraying, Kerberoasting, DCSync, LSASS access), then connect SOAR and the AI triage engine.

---

*Secrets policy: passwords (Administrator, DSRM, test accounts) are intentionally not recorded in this repository.*
