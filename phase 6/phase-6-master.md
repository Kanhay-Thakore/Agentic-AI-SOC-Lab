# Phase 6: Wazuh SIEM, DC01 Agent, Audit Hardening and Suricata

> \\\*\\\*Part of:\\\*\\\* Agentic AI SOC Lab (continuation of the Nokia Network Lab)
> \\\*\\\*Status:\\\*\\\* Infrastructure and telemetry complete and verified. The 8 custom detection rules are the next work item.
> \\\*\\\*Dates:\\\*\\\* 2026-12-20 to 2026-12-24 (Claude Code setup: 2026-12-12)

\---

## How to learn from this file

To rebuild Phase 6, start from the end of Phase 5 and follow the SOPs in order (6.1 to 6.17). At each step read the **Idea**, run the commands, compare with the recorded result (yours may differ), then answer the question without looking.

**The whole phase in one breath:** DC01 produces Windows and Sysmon logs, a Wazuh agent forwards them, Suricata watches the network, Wazuh applies rules to both, and alerts appear in one dashboard.

\---

## 0\. Read this first (context for Claude Code)

### Current state

|Host|IP|State|
|-|-|-|
|Ubuntu 26.04 `ktubuntuserver`|`192.168.6.129`|Wazuh 4.14.11 all-in-one + Suricata 8.0.3. 4 vCPU, 5.2 GiB usable RAM, 38 GB root|
|DC01 Windows Server 2022|`192.168.6.131`|Domain `dchc.lab`, Wazuh agent 001, Sysmon, GPO audit policy|
|Kali|`192.168.6.130`|Attacker. Powered on only for tests (RAM budget, 15.3 GB laptop)|

Network: VMware VMnet8 NAT `192.168.6.0/24`, gateway `192.168.6.2`.

### Working rules

* Explain every command: what it does and why.
* Stick to the plan in `README.md`. Free tooling only.
* No passwords, API keys or tokens in the repo or in chat. `.env` files are git-ignored.
* Snapshot before big installs. Back up a config before editing it.
* Verify with output before calling anything done.
* \*\*Agentic development workflow (later stage):\*\* when the lab reaches it, propose a small workflow of plan, approve, change one thing, test, review the diff, then commit. Show the suggested output and the test result, explain why, and wait for my approval before changing files or VMs. Until then, stick to the `README.md` plan.

### Gotchas that will bite again

1. Wazuh vulnerability detection is **off on purpose**. Turning it on filled the disk.
2. Wazuh stores only events that match a rule. An empty search does not prove the log never arrived.
3. Suricata alerts arrive as Wazuh rule `86601`, **level 3**. A "level 7+" filter in the Phase 8 agent would drop all of them.
4. `EXTERNAL\\\_NET` must stay `"any"`, because the attacker is inside `HOME\\\_NET`.
5. On the DC, a setting made with `auditpol` or `reg add` is local only. Put it in the GPO.
6. Sysmon and PowerShell channels are not collected by a default Windows agent.
7. The DC locks accounts after **5** bad passwords for 30 minutes. Brute-force tests will trigger lockouts.
8. Time zones differ: alert JSON is UTC (`+0000`), Kali shows `-0500`. `21:15Z` = `16:15` on Kali.

\---

## Terms and definitions

### SOC and SIEM

|Term|What it is and does|
|-|-|
|**SOC**|Security Operations Center: the people and tools that watch for and respond to attacks.|
|**SIEM**|Collects logs from many machines, applies rules, stores them and lets you search. Ours is Wazuh.|
|**Telemetry**|The data machines send about what they are doing.|
|**Log / event / alert**|A log is the record file, an event is one entry, an alert is an event that matched a rule.|
|**Detection rule**|A condition that says 'this pattern is worth an alert'.|
|**False positive / tuning**|An alert for harmless activity; tuning adjusts rules to cut these without missing attacks.|
|**MITRE ATT\&CK**|A public catalogue of attacker techniques, each with an ID such as T1110 (brute force).|

### Wazuh

|Term|What it is and does|
|-|-|
|**Wazuh**|Open-source security platform that acts as the SIEM here.|
|**Agent**|Small service on a monitored machine that reads its logs and sends them to the manager.|
|**Manager**|Receives logs, decodes them and applies rules.|
|**Decoder**|Splits a raw log line into named fields.|
|**Filebeat**|Ships the manager's alerts to the indexer.|
|**Indexer**|Search database (based on OpenSearch) that stores alerts.|
|**Dashboard**|Web page where you view and search alerts.|
|**Flood-stage watermark**|Disk level (95%) at which the indexer makes indices read-only to protect itself.|
|**CVE / vulnerability detection**|A CVE is a public ID for a known software flaw; the module compares installed software against a CVE list.|

### Windows and Active Directory

|Term|What it is and does|
|-|-|
|**Active Directory**|Microsoft's central directory of users, computers and permissions.|
|**Domain controller (DC)**|Server that runs Active Directory and checks logins.|
|**GPO**|Group Policy Object: settings pushed to computers in the domain.|
|**SYSVOL**|Shared folder on the DC that holds GPO files.|
|**Audit policy**|Which actions Windows writes to the Security log.|
|**Event ID**|Number identifying the event type, e.g. 4625 is a failed logon.|
|**Sysmon**|Microsoft tool that logs detailed activity such as processes and network connections.|
|**Script block logging**|Records the PowerShell code that actually ran (event 4104).|
|**Event channel**|A named Windows log stream, such as Security or Sysmon/Operational.|

### Network and Suricata

|Term|What it is and does|
|-|-|
|**Suricata**|Open-source network security engine. It captures packets, rebuilds connections, understands protocols (HTTP, DNS, TLS, SMB), compares them with signatures and writes results to `eve.json`.|
|**IDS / IPS**|An IDS detects and alerts; an IPS also blocks. Ours is an IDS.|
|**Packet**|A small unit of data sent over a network.|
|**NIC / interface**|A network card; here `ens33`.|
|**Promiscuous mode**|A network card normally keeps only traffic addressed to it (plus broadcasts). In this mode it accepts everything that reaches it, which a sensor needs. It cannot capture traffic the virtual switch never delivers.|
|**Signature / ruleset**|A pattern describing known bad or notable traffic; ET Open is a free set of them.|
|**HOME\_NET / EXTERNAL\_NET**|The network you protect / where attackers are expected to come from.|
|**eve.json**|Suricata's output log, one JSON record per line.|
|**JSON**|A text format of named fields that programs read easily.|
|**SPAN port / TAP**|Ways real networks copy traffic to a sensor.|

### Linux, VM and testing

|Term|What it is and does|
|-|-|
|**Port**|A numbered door for a network service, e.g. 22 is SSH.|
|**SYN (half-open) scan**|Sends the first step of a TCP connection and reads the reply without completing it.|
|**Nmap**|Tool that discovers hosts, open ports and service versions.|
|**LVM**|Linux layer that lets disk volumes be resized flexibly.|
|**Swap**|Disk space used when RAM runs short.|
|**systemd / service**|Linux's service manager / a program it runs in the background.|
|**Snapshot**|Saved state of a VM that you can roll back to.|
|**NAT network**|VM network that reaches outside through the host's address.|
|**Assumed breach**|Testing as if the attacker is already inside the network.|

\---

## 1\. Goal

Phase 5 made DC01 produce good logs. Phase 6 gives them somewhere to go and adds network visibility:

1. Size Ubuntu to carry a SIEM.
2. Install Wazuh and enrol DC01.
3. Prove Security, Sysmon and PowerShell logs arrive.
4. Move audit settings into Group Policy and raise the Security log size.
5. Add Suricata, feed it into Wazuh and test it from Kali.

### Phase 5 baseline this builds on

* `dchc.lab` (NetBIOS `DCHC`), DC01 static IP, DNS pointing to itself with forwarder `192.168.6.2`.
* Sysmon 15.22 with the SwiftOnSecurity config, PowerShell script block logging (4104), advanced audit policy, NTP and Eastern time.
* Department groups are **Global**, so membership changes log `4728/4729`, not `4732/4733`.
* DCSync detection (4662) still needs the domain root audit entries confirmed.

\---

## 2\. Architecture

```
VMware VMnet8 NAT - 192.168.6.0/24
├── Ubuntu  .129  Wazuh manager + indexer + Filebeat + dashboard (https://192.168.6.129)
│                 Suricata 8.0.3 on ens33 -> /var/log/suricata/eve.json -> Wazuh
├── DC01    .131  Wazuh agent 001 -> 192.168.6.129:1514
│                 Application, Security, System, Sysmon, PowerShell
└── Kali    .130  attacker (assumed breach: already inside the subnet)
```

\---

## 3\. Key Decisions

|Decision|Choice|Why|
|-|-|-|
|Wazuh version|4.14.11, not 5.0|5.0 has a different installer and architecture. Stable is safer. Ignore the upgrade banner.|
|Install type|All-in-one|Only one or two agents.|
|OS support|Ubuntu 26.04, not on Wazuh's official list|Unsupported but working. Fallback: a fresh 24.04 VM.|
|VM size|4 vCPU, 6 GB, 38 GB (guide: 4 vCPU, 8 GiB, 50 GB)|The laptop's RAM is shared with DC01.|
|Vulnerability detection|Disabled|Its CVE feed filled the disk. Re-enable only on a larger disk.|
|Audit policy home|Default Domain Controllers Policy|Survives policy refresh.|
|Security log size|256 MB|The 20 MB default overwrites evidence during attack tests.|
|Suricata placement|On Ubuntu|Verified it sees traffic to DC01. A sensor on the attack target could be switched off by an attacker.|
|Kali placement|Same subnet|Simulates an attacker with a foothold. A separate subnet needs a router VM; initial access is out of scope.|
|Admin password|Installer-generated, in a password manager|Rotate only with `wazuh-passwords-tool.sh`, because Filebeat's keystore uses the admin login.|

\---

## 4\. Part A: Preparing Ubuntu

Sizing, LVM growth, RAM and CPU, and the pre-Wazuh snapshot. Result: 4 vCPU, 5.2 GiB usable RAM, 38G root (28G free before the install).

### SOP-6.1: Pre-flight check

> \\\*\\\*Idea:\\\*\\\* A SIEM stores and searches logs, so it needs real RAM, CPU and disk. Check before installing.
>
> \\\*\\\*Watch for:\\\*\\\* Reading `free` instead of `available`.
>
> \\\*\\\*Can you explain this?\\\*\\\* \\\*Why size the host first?\\\*
> An undersized indexer swaps or gets killed, and fixing it after install is harder.

**Purpose:** Verify the release and resources before installing a heavy service.

**Procedure** (on Ubuntu)

```bash
lsb\\\_release -ds; nproc; free -h; df -h /
```

|Command|What it does|
|-|-|
|`lsb\\\_release -ds`|Prints the exact Ubuntu release|
|`nproc`|Number of CPU cores|
|`free -h`|RAM and swap. The *available* column is what matters, because cache counts as used.|
|`df -h /`|Free space on the root filesystem|

**Result observed (before):** Ubuntu 26.04 LTS, 2 CPUs, 3.3 GiB RAM (2.8 GiB available), 3.8 GiB swap, 19G root with 9.8G free.

**Verdict:** RAM, CPU and disk were all below what the all-in-one install needs.

\---

### SOP-6.2: Grow the root volume (LVM)

> \\\*\\\*Idea:\\\*\\\* LVM layers disk as physical volume, volume group, then logical volume. Space can sit unused in the group and be handed to `/` while running.
>
> \\\*\\\*Watch for:\\\*\\\* Enlarging the VM disk when the space is already there.
>
> \\\*\\\*Can you explain this?\\\*\\\* \\\*Why did `df` show 19 GB on a 40 GB disk?\\\*
> The installer gave the logical volume only part of the volume group.

**Purpose:** The VM's disk was 40 GB, but the Ubuntu installer had only allocated 19 GB to `/`. The rest sat unused inside the volume group, so no VMware change was needed.

**Procedure**

```bash
lsblk; sudo vgs
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
df -h /
```

|Command|What it does|
|-|-|
|`lsblk`|Shows the physical disk, partitions and LVM volumes|
|`vgs`|Shows volume group size and free space (`VFree`)|
|`lvextend -r -l +100%FREE ...`|Grows the logical volume by all free extents. `-r` also resizes the filesystem.|
|`df -h /`|Confirms the new size|

**Result observed:** disk `sda` 40G, volume group had 19G free. After `lvextend` the logical volume went from 4863 to 9727 extents and `resize2fs` grew ext4 online. `df` showed 38G total, 28G available.

**Verification:** `df -h /` reports about 38G. No reboot required.

**Rollback:** LVM volumes can be grown online but not casually shrunk. Revert the snapshot instead.

**Notes**

* `lsblk` shows `ubuntu--vg-ubuntu--lv`, but the real path is `/dev/ubuntu-vg/ubuntu-lv`. The device mapper doubles each dash in the volume group name.
* LVM hands out space in fixed units called extents, which is why the output counts extents.

\---

### SOP-6.3: Add RAM and CPU in VMware

**Purpose:** VMware cannot change memory or processors while a VM is running.

**Procedure**

1. On Ubuntu, shut down cleanly:

```bash
   sudo shutdown -h now
   ```

(`-h` halts and powers off. A clean shutdown flushes the filesystem.)

2. VMware, with the VM powered off: **Edit virtual machine settings** > Memory **6144 MB** > Processors **1 processor, 4 cores** > OK.
3. Power on and verify:

```bash
   free -h; nproc
   ```

**Result observed (after):** 5.2 GiB total (4.7 GiB available), 3.8 GiB swap, 4 CPUs.

**Notes**

* 5.2 GiB shown against 6 GB assigned is normal. The kernel reserves some memory at boot.
* **Host budget:** laptop 15.3 GB usable. DC01 4 GB + Ubuntu 6 GB leaves little, so Kali stays off until the attack tests, and Shuffle (Phase 7) will share this same VM, so plan to run only the VMs a test needs.

\---

### SOP-6.4: Snapshot before the install

> \\\*\\\*Idea:\\\*\\\* A snapshot is a restore point for the whole VM.
>
> \\\*\\\*Watch for:\\\*\\\* Treating it as a backup: it lives on the same disk as the VM.
>
> \\\*\\\*Can you explain this?\\\*\\\* \\\*Why snapshot instead of uninstalling?\\\*
> The installer changes many things at once; reverting undoes all of them.

**Purpose:** The installer adds services, certificates and a database. Reverting a snapshot is much cleaner than uninstalling.

**Procedure:** VMware > select the Ubuntu VM > **VM > Snapshot > Take Snapshot** > name `Ubuntu-pre-Wazuh` > description `38G disk, 6 GB RAM, 4 vCPU, before Wazuh install`.

**Verification:** **VM > Snapshot > Snapshot Manager** lists it. **Confirm this before running the installer.**

**Rollback:** **VM > Snapshot > Revert to Snapshot**.

\---

## 5\. Part B: Wazuh, the DC01 Agent and Hardening (SOPs)

**SOP format used below:** Purpose, Procedure, Verification, Rollback, Notes.

### SOP-6.5: Install Wazuh all-in-one

> \\\*\\\*Idea:\\\*\\\* Wazuh has four parts: the agent sends logs, the manager decodes them and applies rules, Filebeat ships the alerts, the indexer stores them. The dashboard displays them.
>
> \\\*\\\*Watch for:\\\*\\\* Losing the generated password file, or committing it.
>
> \\\*\\\*Can you explain this?\\\*\\\* \\\*What happens to a log from DC01?\\\*
> Agent, manager (decode and rules), Filebeat, indexer, dashboard.

**Purpose:** Put the manager, indexer and dashboard on the Ubuntu VM.

**Procedure** (on Ubuntu)

```bash
cd \\\~
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
ls -l wazuh-install.sh
head -n 20 wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

|Command|What it does|
|-|-|
|`curl -sO <url>`|Downloads the script quietly and saves it under its own name. It does not run it.|
|`ls -l` / `head -n 20`|Confirms the file and shows the header (Wazuh copyright, `wazuh\\\_version="4.14.11"`).|
|`sudo bash ./wazuh-install.sh -a`|Runs the installer in all-in-one mode: certificates, indexer, manager, Filebeat, dashboard.|

**Result observed:** script was 216,661 bytes, version 4.14.11. The run went from 04:56:53 to 05:19:46 (about 23 minutes): indexer first, then manager, Filebeat, and the dashboard last (the slowest part). Every service reported started. The summary printed the dashboard URL. The generated credentials are in `wazuh-install-files.tar` in the home folder.

**Verification:** SOP-6.6.

**Rollback:** revert snapshot `Ubuntu-pre-Wazuh`.

**Notes:** download, inspect, then run, instead of piping `curl` into `bash`. The verbose log is `/var/log/wazuh-install.log`. Keep `wazuh-install-files.tar` on the VM only (it holds every key and password).

\---

### SOP-6.6: Verify services and log in

**Procedure**

```bash
sudo systemctl is-active wazuh-indexer wazuh-manager filebeat wazuh-dashboard
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

|Command|What it does|
|-|-|
|`systemctl is-active <four names>`|Prints `active` or `failed` per service.|
|`tar -O -xvf ... <file>`|Prints one file from the archive to the screen (`-O`) without leaving a loose password file on disk.|

**What each service does:** the indexer stores and searches alerts, the manager decodes logs and applies rules, Filebeat ships alerts to the indexer, the dashboard is the web UI.

**Result observed:** four lines of `active`. Login at `https://192.168.6.129` as `admin` (self-signed certificate warning is expected). The password goes in a password manager, never in this repo or a chat.

**Notes:** the first dashboard load showed health-check errors. See SOP-6.7.

\---

### SOP-6.7: Disk-full incident and recovery (Mistakes 1 and 2)

> \\\*\\\*Idea:\\\*\\\* The indexer protects itself when the disk passes 95% by making indices read-only. The dashboard error is the symptom; the full disk is the cause.
>
> \\\*\\\*Watch for:\\\*\\\* Fixing the dashboard instead of the disk.
>
> \\\*\\\*Can you explain this?\\\*\\\* \\\*How did you find the cause?\\\*
> Read the error, then `df`, `lsblk` and `du` to narrow down to the vulnerability-detection folders.

**Purpose:** The dashboard's health check failed with `cluster\\\_block\\\_exception` errors. Diagnose and fix it.

**Symptom:** the errors named the index patterns `wazuh-monitoring-\\\*`, `wazuh-statistics-\\\*` and the alerts pattern, with `index \\\[.kibana\\\_1] blocked by: \\\[TOO\\\_MANY\\\_REQUESTS/12/disk usage exceeded flood-stage watermark, index has read-only-allow-delete block]`.

**How to read it:** the indexer is OpenSearch. When its disk goes past the flood-stage watermark (95%), it makes indices read-only to protect itself, so the dashboard cannot save its own settings.

**Diagnosis**

```bash
df -h /
lsblk
sudo du -xh / --max-depth=2 2>/dev/null | sort -rh | head -15
sudo du -xh /var/ossec --max-depth=2 2>/dev/null | sort -rh | head -10
```

|Command|What it does|
|-|-|
|`df -h /`|Size, used, free and percent of the root filesystem.|
|`lsblk`|Disk, partition and LVM sizes, to rule out a resize problem.|
|`du -xh / --max-depth=2`|Folder sizes two levels deep, staying on the root filesystem (`-x`).|
|`sort -rh \| head`|Largest first, trimmed.|

**Result observed:** `df` showed 38G used, 0 available, 100%. `lsblk` showed disk, partition and LVM all 38G, so the growth had worked. `/var` was 28G, `/var/ossec` 26G, and inside it `queue/vd` 13G plus `queue/vd\\\_updater` 12G. Those belong to Wazuh's **vulnerability detection** module, which downloads a large CVE feed. It is enabled by default.

**Fix**

```bash
sudo systemctl stop wazuh-manager
sudo sed -n '/<vulnerability-detection>/,/<\\\\/vulnerability-detection>/p' /var/ossec/etc/ossec.conf
sudo find /var/ossec/queue/vd /var/ossec/queue/vd\\\_updater -mindepth 1 -delete
df -h /
sudo cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak
sudo sed -i '/<vulnerability-detection>/,/<\\\\/vulnerability-detection>/ s|<enabled>yes</enabled>|<enabled>no</enabled>|' /var/ossec/etc/ossec.conf
sudo systemctl start wazuh-manager
sleep 20; sudo systemctl is-active wazuh-manager; df -h /; sudo du -sh /var/ossec/queue
```

|Command|What it does|
|-|-|
|`systemctl stop wazuh-manager`|Stops the writer before touching its data.|
|`sed -n '/start/,/end/p'`|Prints one XML section out of a big config.|
|`find <dirs> -mindepth 1 -delete`|Deletes everything inside the folders but not the folders. Runs as root, so the lookup is privileged.|
|`cp ... .bak`|Backs up the config.|
|`sed -i '/start/,/end/ s\|yes\|no\|'`|In-place edit scoped to one block, so no other `<enabled>` line can change.|
|`du -sh /var/ossec/queue`|Confirms the cache stayed small.|

**Mistake 2 (assistant's command error):** the first attempt, `sudo rm -rf /var/ossec/queue/vd\\\_updater/\\\* /var/ossec/queue/vd/\\\*`, did nothing. The shell expands `\\\*` as the unprivileged user before `sudo` runs. The folders are root-owned, so the glob matched nothing and `rm -rf` stayed silent. `df` still said 100%, which is how it was caught.

**Verification:** after the `find` delete, `df` showed 20G used, 16G available (56%). After the restart: manager `active`, `queue` 407M, dashboard errors gone. The indexer's read-only block released **by itself** once usage dropped below the watermark, with no manual unblock needed.

**Rollback:** restore `ossec.conf.bak` and restart the manager, but only on a bigger disk. Snapshot `Ubuntu-pre-Wazuh` is the full reset.

**Notes:** the dashboard also offered a "new release" banner (Wazuh 5.0). Ignored on purpose.

\---

### SOP-6.8: Enrol DC01 as an agent

> \\\*\\\*Idea:\\\*\\\* An agent is a small service on the monitored host that forwards logs to the manager (port 1514; enrolment uses 1515).
>
> \\\*\\\*Watch for:\\\*\\\* An agent newer than the manager, or a blocked port.
>
> \\\*\\\*Can you explain this?\\\*\\\* \\\*Why use the manager's IP, not a name?\\\*
> DC01's DNS only knows the domain, not the Ubuntu host.

**Procedure**

1. Dashboard: **Deploy new agent**, choose Windows (MSI 32/64), server address `192.168.6.129` (an IP, because DC01's DNS only knows `dchc.lab`), agent name `DC01`. It generates the command below.
2. On DC01, elevated PowerShell:

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile $env:tmp\\\\wazuh-agent; msiexec.exe /i $env:tmp\\\\wazuh-agent /q WAZUH\\\_MANAGER='192.168.6.129' WAZUH\\\_AGENT\\\_NAME='DC01'
NET START WazuhSvc
Get-Service WazuhSvc
Test-NetConnection 192.168.6.129 -Port 1514
```

|Command|What it does|
|-|-|
|`Invoke-WebRequest ... -OutFile`|Downloads the agent, version-matched to the manager (an agent should not be newer than its manager).|
|`msiexec /i ... /q WAZUH\\\_MANAGER=... WAZUH\\\_AGENT\\\_NAME=...`|Silent install that writes the manager IP and the agent name into the config.|
|`NET START WazuhSvc`|The install does not start the service. This does, and the agent then enrols.|
|`Test-NetConnection ... -Port 1514`|Checks the network path to the manager's event port.|

!\[DC01 agent install, service running, port test started](images/phase6-dc01-agent-install.png)

**Verification:** service `Running`, `TcpTestSucceeded : True`, and the dashboard **Agents** list shows `001 DC01 192.168.6.131`, Windows Server 2022, node `node01`, v4.14.11, **active**.

!\[DC01 active in the Wazuh agent list](images/phase6-wazuh-agent-active.png)

**Rollback:** uninstall the agent from Apps and Features, and remove agent 001 in the dashboard.

\---

### SOP-6.9: Collect the Sysmon and PowerShell channels (Mistake 5)

> \\\*\\\*Idea:\\\*\\\* Windows logs are split into channels. The agent reads only the channels listed in its `ossec.conf`.
>
> \\\*\\\*Watch for:\\\*\\\* Assuming an active agent collects everything.
>
> \\\*\\\*Can you explain this?\\\*\\\* \\\*Why was Sysmon missing from the SIEM?\\\*
> Its channel was not listed. Adding it and restarting the agent fixed it.

**Purpose:** The default Windows agent ships only some event channels. Check which, then add what is missing.

**Procedure** (DC01, elevated PowerShell)

```powershell
Select-String -Path "C:\\\\Program Files (x86)\\\\ossec-agent\\\\ossec.conf" -Pattern '<location>'
```

**Finding:** only `Application`, `Security`, `System` and `active-response\\\\active-responses.log`. Sysmon and PowerShell were **not being collected**, so Phase 5's work was invisible to the SIEM.

```powershell
$f = "C:\\\\Program Files (x86)\\\\ossec-agent\\\\ossec.conf"
Copy-Item $f "$f.bak"
$new = @'


  <localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log\\\_format>eventchannel</log\\\_format>
  </localfile>

  <localfile>
    <location>Microsoft-Windows-PowerShell/Operational</location>
    <log\\\_format>eventchannel</log\\\_format>
  </localfile>
'@
$c = \\\[IO.File]::ReadAllText($f)
$c = $c -replace '(?s)(<localfile>\\\\s\\\*<location>System</location>.\\\*?</localfile>)', ('$1' + $new)
\\\[IO.File]::WriteAllText($f, $c, (New-Object Text.UTF8Encoding $false))
Restart-Service WazuhSvc
Select-String -Path $f -Pattern '<location>'
```

|Command|What it does|
|-|-|
|`Select-String ... '<location>'`|Lists the event channels the agent collects (`grep` for PowerShell).|
|`Copy-Item ... .bak`|Backs up the config.|
|`$new = @'...'@`|Holds two `<localfile>` blocks (channel name plus `eventchannel` format).|
|`-replace '(?s)(<localfile>...System...</localfile>)', '$1' + $new`|Inserts the new blocks right after the System block, inside the right XML section.|
|`WriteAllText ... UTF8Encoding $false`|Saves UTF-8 without a byte-order mark. PowerShell's `Set-Content` can add one and upset config parsers.|
|`Restart-Service WazuhSvc`|The agent reads its config only at start.|

**Verification:** six locations listed, and `ossec.log` shows `Analyzing event log: 'Microsoft-Windows-Sysmon/Operational'` and the same for PowerShell (16:39:24, right after the restart).

```powershell
Select-String -Path "C:\\\\Program Files (x86)\\\\ossec-agent\\\\ossec.log" -Pattern 'Sysmon|PowerShell|ERROR' | Select-Object -Last 8
```

**Rollback:** `Copy-Item "$f.bak" $f -Force; Restart-Service WazuhSvc`

**Notes:** `ossec.log` also held one `ERROR (1216) unable to connect to 192.168.6.129:1514 ... unreachable host` at 16:24, before the restart. It was a transient drop. Later checks passed.

\---

### SOP-6.10: Prove each log source arrives

> \\\*\\\*Idea:\\\*\\\* An event is any log line. An alert is an event that matched a rule. By default Wazuh keeps only alerts.
>
> \\\*\\\*Watch for:\\\*\\\* Concluding a log never arrived because a search is empty.
>
> \\\*\\\*Can you explain this?\\\*\\\* \\\*How do you prove a log source works?\\\*
> Generate a known event, then find it in `alerts.json`. If no rule matches, you need one.

**Purpose:** "The agent is active" does not prove every log source works.

**Procedure**

1. On DC01, generate one harmless event per source:

```powershell
whoami; net user | Out-Null; net use \\\\\\\\DC01\\\\IPC$ /user:DCHC\\\\nosuchuser NotTheRealPass1; Write-Output "wazuh-test-dchc-2"
```

2. On Ubuntu, count alerts in the manager's raw alert file:

```bash
sudo grep -c 'Microsoft-Windows-Sysmon' /var/ossec/logs/alerts/alerts.json
sudo grep -c 'Microsoft-Windows-PowerShell' /var/ossec/logs/alerts/alerts.json
sudo grep -c '"eventID":"4625"' /var/ossec/logs/alerts/alerts.json
```

|Command|What it does|
|-|-|
|`whoami`, `net user`|Common attacker "discovery" tools, so Sysmon process-creation fires.|
|`net use ... nosuchuser`|A deliberate failed logon, so Security 4625/4776 fires.|
|`Write-Output "marker"`|Leaves a marker for PowerShell script block logging (4104).|
|`grep -c ... alerts.json`|Counts alerts. `alerts.json` is one JSON alert per line and is what Filebeat ships to the indexer.|

**Result observed:** Sysmon **5**, PowerShell **0**, event 4625 **1**. The dashboard already showed Security logon and logoff alerts (rules 60106 and 60137).

**Reading the result**

* Security and Sysmon reach the SIEM and alert.
* PowerShell is collected (the agent log proves it), but Wazuh's default rules do not alert on a harmless 4104 event, and Wazuh stores **only events that match a rule**. End-to-end proof for PowerShell comes when custom rule 4 (suspicious encoded PowerShell) fires. Open item.
* The first dashboard searches (`data.win.system.providerName:"Microsoft-Windows-Sysmon"`, the PowerShell channel, `eventID:4625`) all returned nothing because the time window was 15 minutes and only rule-matching events exist. Widen the window, or check `alerts.json` directly.

**Notes:** to see every event regardless of rules, Wazuh has an archive mode (`logall`). It was not enabled, because it grows the disk fast and the disk had just been full.

\---

### SOP-6.11: Move audit policy and script block logging into the GPO (Mistakes 3 and 4)

> \\\*\\\*Idea:\\\*\\\* Group Policy is the durable source of settings on a DC. The GPO also lists which client-side extensions must process it.
>
> \\\*\\\*Watch for:\\\*\\\* Trusting a saved GPO. Check what is in effect with `auditpol /get`.
>
> \\\*\\\*Can you explain this?\\\*\\\* \\\*Why did the audit settings not apply?\\\*
> The audit extension was not registered on the GPO, so DC01 never read `audit.csv`.

**Purpose:** `auditpol` sets local policy, and Group Policy can overwrite it on a DC. The durable home is the Default Domain Controllers Policy.

**Procedure A: audit settings (GUI)** `gpmc.msc` > Domain Controllers > **Default Domain Controllers Policy > Edit**. Under **Computer Configuration > Policies > Windows Settings > Security Settings**:

|Path|Setting|
|-|-|
|Local Policies > Security Options|**Audit: Force audit policy subcategory settings...** = Enabled|
|Advanced Audit Policy > Account Logon|Credential Validation, Kerberos Authentication Service, Kerberos Service Ticket Operations: Success and Failure|
|Advanced Audit Policy > Account Management|User Account Management, Security Group Management: Success and Failure|
|Advanced Audit Policy > DS Access|Directory Service Access, Directory Service Changes: Success|
|Advanced Audit Policy > Policy Change|Audit Policy Change: Success and Failure|
|Advanced Audit Policy > Detailed Tracking|Process Creation: Success|

In each subcategory dialog, tick **Configure the following audit events** first, or Success and Failure do nothing. The editor has no save button: each dialog's OK saves it. Then:

```powershell
gpupdate /force
auditpol /get /category:"Account Logon","DS Access","Detailed Tracking","Policy Change"
wevtutil sl Security /ms:268435456
wevtutil gl Security | Select-String maxSize
```

|Command|What it does|
|-|-|
|`gpupdate /force`|Reapplies all policy now.|
|`auditpol /get ...`|Reads the audit settings actually in effect.|
|`wevtutil sl Security /ms:268435456`|Sets the Security log maximum to 256 MB.|
|`wevtutil gl Security`|Reads the size back (`maxSize: 268435456`).|

**Mistake 3: GPO saved but not applying.** After the GUI work, `auditpol` still said **No Auditing** on everything, even the Phase 5 local settings. Diagnosis, in order:

|Check|Command|Result|
|-|-|-|
|Is the setting file saved?|`Get-Content "C:\\\\Windows\\\\SYSVOL\\\\domain\\\\Policies\\\\{6AC1786C-016F-11D2-945F-00C04fB984F9}\\\\Machine\\\\Microsoft\\\\Windows NT\\\\Audit\\\\audit.csv"`|10 correct lines, so the GUI work was fine.|
|Is "force subcategory" on?|`reg query HKLM\\\\SYSTEM\\\\CurrentControlSet\\\\Control\\\\Lsa /v SCENoApplyLegacyAuditPolicy`|`0x1`, fine.|
|Is the GPO applied?|`gpresult /r /scope computer`|Default Domain Controllers Policy listed.|
|Errors?|`Get-WinEvent` on System for GroupPolicy/SceCli errors|None.|
|What did the audit extension do?|`Get-WinEvent -LogName 'Microsoft-Windows-GroupPolicy/Operational'` filtered on "Audit"|"Starting Audit Policy Configuration Extension Processing... applicable Group Policy objects: None".|
|Is the extension registered on the GPO?|`(Get-ADObject "CN={6AC1786C-016F-11D2-945F-00C04fB984F9},CN=Policies,CN=System,DC=dchc,DC=lab" -Properties gPCMachineExtensionNames).gPCMachineExtensionNames`|The list held only two extension entries. The Audit Policy Configuration extension `{F3CCC681-B74C-4060-9F26-CD84525DCA2A}` was missing.|

**Cause:** a GPO tells computers which client-side extensions to run through its `gPCMachineExtensionNames` attribute. Without the audit extension listed, DC01 never read `audit.csv`. **Fix:**

```powershell
$dn = "CN={6AC1786C-016F-11D2-945F-00C04fB984F9},CN=Policies,CN=System,DC=dchc,DC=lab"
$cur = (Get-ADObject $dn -Properties gPCMachineExtensionNames).gPCMachineExtensionNames
Set-ADObject $dn -Replace @{gPCMachineExtensionNames = $cur + "\\\[{F3CCC681-B74C-4060-9F26-CD84525DCA2A}{0F3F3735-573D-9804-99E4-AB2A69BA5FD4}]"}
gpupdate /force
```

Extensions stay in ascending GUID order, so appending is correct. **Original value (rollback):** `\\\[{35378EAC-683F-11D2-A89A-00C04FBBCFA2}{D02B1F72-3407-48AE-BA88-E8213C6761F1}]\\\[{827D319E-6EAC-11D2-A4EA-00C04F79F83A}{803E14A0-B4FB-11D0-A0D0-00A0C90F574B}]`

**Result:** `auditpol` showed Success and Failure on Credential Validation, Kerberos Authentication Service, Kerberos Service Ticket Operations, Other Account Logon Events and Audit Policy Change, and Success on Process Creation, Directory Service Access and Directory Service Changes.

**Mistake 4: two settings were only local.** Script block logging and "include command line in process creation events" were set in Phase 5 with `reg add`, so they existed on DC01 but not in the GPO. `gpresult /scope computer /v | Select-String "Script Block|Include command line"` returned nothing (run twice). **Fix**, with no GUI:

```powershell
$g = "Default Domain Controllers Policy"
Set-GPRegistryValue -Name $g -Key "HKLM\\\\SOFTWARE\\\\Policies\\\\Microsoft\\\\Windows\\\\PowerShell\\\\ScriptBlockLogging" -ValueName EnableScriptBlockLogging -Type DWord -Value 1
Set-GPRegistryValue -Name $g -Key "HKLM\\\\Software\\\\Microsoft\\\\Windows\\\\CurrentVersion\\\\Policies\\\\System\\\\Audit" -ValueName ProcessCreationIncludeCmdLine\\\_Enabled -Type DWord -Value 1
gpupdate /force
Get-GPRegistryValue -Name $g -Key "HKLM\\\\SOFTWARE\\\\Policies\\\\Microsoft\\\\Windows\\\\PowerShell\\\\ScriptBlockLogging" | Select ValueName, Value
Get-GPRegistryValue -Name $g -Key "HKLM\\\\Software\\\\Microsoft\\\\Windows\\\\CurrentVersion\\\\Policies\\\\System\\\\Audit" | Select ValueName, Value
```

|Command|What it does|
|-|-|
|`Set-GPRegistryValue`|Writes a registry-based policy setting into the GPO (`Registry.pol` in SYSVOL).|
|`Get-GPRegistryValue`|Reads the value back from the GPO.|

**Result:** `EnableScriptBlockLogging 1` and `ProcessCreationIncludeCmdLine\\\_Enabled 1` in the GPO (GPO computer version went 19 then 20).

**Rollback:** `Remove-GPRegistryValue` for the two values, and revert snapshot `AD-Phase5-complete` for the whole DC01 state.

\---

### SOP-6.12: Recovery points

**Procedure:** VMware > select the VM > **VM > Snapshot > Take Snapshot**.

* DC01: `AD-Phase6-gpo-wazuh-agent` (GPO audit policy, Wazuh agent, Sysmon and PowerShell channels)
* Ubuntu: `Ubuntu-Wazuh-working` (Wazuh 4.14.11 all-in-one, vulnerability detection off)

**Verification:** both appear in **Snapshot Manager**. Take a new one before each big change.

\---

### Clean stop when a shutdown is blocked (Ubuntu)

```bash
pgrep -a unattended
ps -eo pid,etime,cmd | grep -E 'apt|dpkg|unattended' | grep -v grep
sudo systemctl stop apt-daily-upgrade.service
sudo dpkg --audit
sudo shutdown -h now
```

`pgrep` and `ps` show what holds the package lock and for how long, `systemctl stop` asks the updater to finish cleanly, and `dpkg --audit` prints nothing when packages are healthy. Do not use `poweroff -i` or VMware's hard power off.

\---

## 6\. Part C: Suricata network detection

Windows logs show what happened on a host. Suricata watches the network (scans, exploit patterns, DNS and TLS metadata). Wazuh already has decoders and rules for its `eve.json`.

### SOP-6.13: Resource check, install, visibility test

> \\\*\\\*Idea:\\\*\\\* An IDS only detects what reaches its network card. Promiscuous mode lets the card accept traffic meant for other hosts.
>
> \\\*\\\*Watch for:\\\*\\\* Installing before proving visibility.
>
> \\\*\\\*Can you explain this?\\\*\\\* \\\*Why not put the sensor on DC01?\\\*
> It would mainly see DC01 traffic, and an attacker who owns DC01 could turn it off.

**Resource check** (Ubuntu, with Wazuh running and DC01 on)

```bash
df -h /
free -h
ip -br a
ps -eo pid,rss,comm --sort=-rss | head -n 6
```

|Command|Why|
|-|-|
|`df -h /`|Rules and `eve.json` need disk. The disk has filled before.|
|`free -h`|Read **available**, not free. Linux uses spare RAM as cache.|
|`ip -br a`|Finds the capture interface name.|
|`ps ... --sort=-rss`|Shows the biggest RAM users (`rss` in KB).|

**Result:** 23 GB free, 2.6 GiB available, swap unused, interface `ens33`, biggest user `java` (about 1.6 GB, likely the indexer). No RAM change needed.

**Install**

```bash
sudo apt update
sudo apt install -y suricata
suricata -V
```

`apt update` refreshes the package list, `install` adds Suricata, `-V` prints the version. **Result:** 8.0.3. The installer printed `Could not execute systemctl`; the install still completed and the service later ran normally.

**Visibility test:** prove the sensor can see traffic between other hosts before relying on it.

```bash
# Ubuntu (start first)
sudo tcpdump -i ens33 -n -c 8 icmp and host 192.168.6.131
```

```powershell
# DC01
ping 192.168.6.2
```

`-i` picks the interface (and enables promiscuous mode while running), `-n` skips name lookups, `-c 8` stops after 8 packets. **Result:** 8 packets `192.168.6.131 <-> 192.168.6.2`, none addressed to Ubuntu.

### SOP-6.14: Configure, load rules, start

> \\\*\\\*Idea:\\\*\\\* Suricata compares traffic with signatures. `HOME\\\_NET` says what you protect; `EXTERNAL\\\_NET` says where attackers come from.
>
> \\\*\\\*Watch for:\\\*\\\* The wrong interface, or rules that ignore an internal attacker.
>
> \\\*\\\*Can you explain this?\\\*\\\* \\\*Why set `EXTERNAL\\\_NET` to `any`?\\\*
> Kali is inside the subnet, so 'outside HOME\\\_NET' would not include it.

```bash
sudo cp /etc/suricata/suricata.yaml /etc/suricata/suricata.yaml.bak
sudo sed -i 's|^\\\\(\\\\s\\\*HOME\\\_NET:\\\\).\\\*|\\\\1 "\\\[192.168.6.0/24]"|' /etc/suricata/suricata.yaml
sudo sed -i '/^af-packet:/,/interface:/ s/interface: .\\\*/interface: ens33/' /etc/suricata/suricata.yaml
sudo sed -i 's|^\\\\(\\\\s\\\*EXTERNAL\\\_NET:\\\\).\\\*|\\\\1 "any"|' /etc/suricata/suricata.yaml
grep -n 'HOME\\\_NET:' /etc/suricata/suricata.yaml
grep -n -A2 '^af-packet:' /etc/suricata/suricata.yaml
grep -n 'EXTERNAL\\\_NET:' /etc/suricata/suricata.yaml

sudo suricata-update
sudo suricata -T -c /etc/suricata/suricata.yaml -v
sudo systemctl daemon-reload
sudo systemctl enable suricata
sudo systemctl restart suricata
sudo systemctl is-active suricata
sudo tail -n 20 /var/log/suricata/suricata.log
```

|Command|Why|
|-|-|
|`cp ... .bak`|Rollback copy.|
|`sed HOME\\\_NET`|Defines the "inside" network. Many rules depend on it.|
|`sed` on `af-packet`|Capture on `ens33` (the default interface name does not exist here). Scoped to that section only.|
|`sed EXTERNAL\\\_NET`|The default is "not HOME\_NET", so rules expecting an outside attacker would ignore Kali. Trade-off: more noise.|
|`grep`|Confirms each edit.|
|`suricata-update`|Downloads the Emerging Threats Open rules.|
|`suricata -T`|Tests config and rules without capturing.|
|`daemon-reload`, `enable`, `restart`|Re-read service files, start at boot, apply the config.|
|`is-active`, `tail`|Health check and startup errors.|

**Result:** 69,785 rules fetched, **53,800 enabled and loaded, 0 failed**, `Engine started`, 4 threads on `ens33`. After start: 2.1 GiB available. The `EXTERNAL\\\_NET` change was made after the first start, then tested and restarted:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml \\\&\\\& sudo systemctl restart suricata
```

`\\\&\\\&` restarts only if the test passes.

**No manual promiscuous step:** `ip link set ens33 promisc on` was skipped. Suricata's capture normally enables it, and that command would not survive a reboot.

### SOP-6.15: Send Suricata to Wazuh

> \\\*\\\*Idea:\\\*\\\* Suricata writes JSON to `eve.json`. Wazuh reads that file like any other log source.
>
> \\\*\\\*Watch for:\\\*\\\* Adding the block twice and duplicating alerts.
>
> \\\*\\\*Can you explain this?\\\*\\\* \\\*Why do these alerts show agent `000`?\\\*
> The manager reads the file itself; no separate agent is involved.

```bash
sudo cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak2
sudo tee -a /var/ossec/etc/ossec.conf > /dev/null <<'XML'

<ossec\\\_config>
  <localfile>
    <log\\\_format>json</log\\\_format>
    <location>/var/log/suricata/eve.json</location>
  </localfile>
</ossec\\\_config>
XML
sudo systemctl restart wazuh-manager
sudo systemctl is-active wazuh-manager
sudo grep 'eve.json' /var/ossec/logs/ossec.log | tail -n 3
```

|Command|Why|
|-|-|
|`tee -a` with a here-document|Appends to a root-owned file. **Run once only**, or alerts may be read twice.|
|`log\\\_format json`|One JSON event per line.|
|`restart`, `is-active`|Wazuh reads config only at start.|
|`grep ossec.log`|Proves the file was opened.|

**Result:** `active`, and `Analyzing file: '/var/log/suricata/eve.json'`.

**Rollback**

```bash
sudo cp /var/ossec/etc/ossec.conf.bak2 /var/ossec/etc/ossec.conf
sudo systemctl restart wazuh-manager
```

### SOP-6.16: Attack test from Kali

> \\\*\\\*Idea:\\\*\\\* Test a detection by doing the attack yourself and comparing what the attacker ran with what the sensor saw.
>
> \\\*\\\*Watch for:\\\*\\\* Expecting every scan to alert. Signatures match known patterns only.
>
> \\\*\\\*Can you explain this?\\\*\\\* \\\*What is the weakness of the Nmap User-Agent alert?\\\*
> An attacker can change the User-Agent, so it should not be the only detection.

```bash
ip -br a
sudo nmap -sS -p 1-1000 192.168.6.131; sudo nmap -sS -p 1-1000 192.168.6.129; sudo nmap -sV -sC 192.168.6.131
```

|Command|Why|
|-|-|
|`ip -br a`|Confirms the source IP (`192.168.6.130`).|
|`-sS -p 1-1000`|Half-open (SYN) scan of the first 1000 ports, DC01 then Ubuntu.|
|`-sV -sC`|Service versions and default scripts. Noisy.|
|`;`|Runs the next command when the previous one finishes.|

**What the attacker saw**

* DC01: 53, 88, 135, 139, 389, 445, 464, 593, 636 open in the first 1000; `-sV -sC` also found 3268, 3269 and 5985. It identified itself as DC01 in `DCHC.lab`, with SMB signing required.
* Ubuntu: 22 and 443.

**What the sensor saw** (Ubuntu)

```bash
sudo grep '"event\\\_type":"alert"' /var/log/suricata/eve.json | grep '192.168.6.130' | grep -o '"signature":"\\\[^"]\\\*"' | sort | uniq -c | sort -rn | head
df -h /
```

The pipeline keeps alerts, filters to Kali, extracts the rule name and counts the top 10.

|Count|Signature (top 10, all three scans combined)|
|-|-|
|36|ET SCAN Possible Nmap User-Agent Observed|
|36|ET SCAN Nmap Scripting Engine User-Agent Detected|
|6|ET INFO LDAPSv3 LDAPS\_START\_TLS Request Outbound|
|5|SURICATA SMB malformed request dialects|
|4|GPL DNS named version attempt|
|4|ET SCAN MS Terminal Server Traffic on Non-standard Port|
|4|ET INFO Outbound MSSQL Connection to Non-Standard Port - Likely Malware|
|4|ET INFO GIOP/IIOP Request Outbound|
|2|ET SCAN Suspicious inbound to mySQL port 3306|
|2|ET SCAN Suspicious inbound to PostgreSQL port 5432|

Disk after: 35%.

**Reading it**

* The Nmap alerts match the scripted scan and are the clearest evidence. They rely on the User-Agent string, which an attacker can change.
* "Likely Malware" is part of a generic rule name, not proof of malware.
* What a plain `-sS` scan triggers on its own was **not isolated**. Check this before writing the port-scan rule.

### SOP-6.17: Verify in the dashboard

**Explore > Discover**, index pattern `wazuh-alerts-\\\*`, search `rule.groups:suricata`. For live view, open the time picker, set **Last 15 minutes**, **Refresh every 10 seconds**, **Start**.

**Result:** 227 hits in the window, from agent `000` (the manager itself).

!\[Suricata alerts in Wazuh Discover](images/phase6-suricata-alerts.png)

The alert shown is `ET INFO Possible Kali Linux hostname in DHCP Request Packet`: the sensor also noticed the Kali machine itself on the network.

**Sample alert, trimmed** (field names to use in rules and the Phase 8 agent)

```json
{
  "agent": {"id": "000", "name": "ktubuntuserver"},
  "rule": {"id": "86601", "level": 3, "groups": \\\["ids", "suricata"],
           "description": "Suricata: Alert - GPL DNS named version attempt"},
  "data": {"event\\\_type": "alert", "in\\\_iface": "ens33", "proto": "TCP",
           "src\\\_ip": "192.168.6.130", "src\\\_port": "33656",
           "dest\\\_ip": "192.168.6.131", "dest\\\_port": "53",
           "alert": {"signature": "GPL DNS named version attempt",
                     "signature\\\_id": "2100257", "severity": "2", "action": "allowed"}},
  "location": "/var/log/suricata/eve.json",
  "timestamp": "2026-12-24T21:15:47.071+0000"
}
```

`action: allowed` means Suricata **detects and does not block** (IDS, not IPS).

A snapshot of Ubuntu was taken after this test.

\---

## 7\. Mistakes and fixes (the ones worth remembering)

|#|What happened|Why|Fix|Lesson|
|-|-|-|-|-|
|1|Dashboard errors, indexer read-only, disk 100%|Vulnerability detection is on by default; about 25 GB of CVE data on a 38 GB disk|Stop manager, clear `queue/vd` and `queue/vd\\\_updater`, disable the module|Read the defaults of heavy modules before first run|
|2|`sudo rm -rf dir/\\\*` silently did nothing (assistant's command)|The shell expands `\\\*` as the normal user before `sudo`; the folders are root-owned|`sudo find <dirs> -mindepth 1 -delete`|Re-check with the command that showed the problem|
|3|GPO audit settings saved, `auditpol` still "No Auditing"|GPO's `gPCMachineExtensionNames` lacked the audit extension|Added it with `Set-ADObject`, `gpupdate /force`|A saved GPO is not an applied GPO|
|4|Script block and command-line logging missing from the GPO|Set in Phase 5 with `reg add`, so local only|`Set-GPRegistryValue`|Local settings are not policy|
|5|Sysmon and PowerShell not reaching the SIEM|Default agent collects only Application, Security, System|Added two `<localfile>` blocks|"Agent active" is not "all logs flowing"|
|6|Dashboard searches returned nothing|Short time window; only rule-matching events are stored|Checked `alerts.json` directly|Verify at the source|
|7|`shutdown -h now` refused|Unattended upgrades were installing packages|Stopped the updater gracefully, `dpkg --audit`, then shut down|Never force a shutdown mid-install|
|8|Caught before testing: scan rules could ignore Kali|`EXTERNAL\\\_NET` defaults to "not HOME\_NET"|Set to `"any"`|Check what a tool assumes about where the attacker is|

### Other lessons

* Check requirements before installing. 3.3 GiB RAM and 9.8 GB free were not enough.
* Disk shown is not disk owned: check `vgs` for unallocated LVM space before resizing in VMware.
* Read process **age** (`ps -eo pid,etime,cmd`), not process count.
* Prove a sensor can see the traffic before configuring it.
* Unsupported is not the same as broken, but record it.

\---

## 8\. Telemetry status

|Source|Collected|Alerts in SIEM|Note|
|-|-|-|-|
|DC01 Security|Yes|Yes (60106, 60137, 4625)|GPO-owned audit policy|
|DC01 Sysmon|Yes|Yes||
|DC01 PowerShell 4104|Yes|Not yet proven|No default rule for a harmless event. Custom rule 4 proves it|
|Suricata|Yes|Yes (86601)|Level 3|
|Ubuntu SSH auth log|Not confirmed|Not confirmed|Needed for rule 1|

\---

## 9\. Claude Code setup (done 2026-12-12, on the Windows laptop)

Run it from the repo folder in a **normal, non-admin** PowerShell. Keys and dev tools stay off DC01 and Kali.

### Git, identity and secrets

```powershell
git clone https://github.com/Kanhay-Thakore/Agentic-AI-SOC-Lab.git
git config --global user.name "<name>"
git config --global user.email "<id>+Kanhay-Thakore@users.noreply.github.com"
Set-Content -Path .gitignore -Value ".env", ".env.\\\*" -Encoding ascii
git check-ignore -v .env
```

The noreply address keeps the personal email off commits. `-Encoding ascii` matters: Windows PowerShell redirection writes UTF-16, which Git cannot read as a `.gitignore`. `check-ignore` proves `.env` is ignored. `.claude/settings.local.json` is also ignored.

### Install and verify

```powershell
irm https://claude.ai/install.ps1 | iex
$u = \\\[Environment]::GetEnvironmentVariable("Path","User")
\\\[Environment]::SetEnvironmentVariable("Path", "$u;$HOME\\\\.local\\\\bin", "User")
claude --version
Get-AuthenticodeSignature "$HOME\\\\.local\\\\bin\\\\claude.exe" | Format-List Status, SignerCertificate
```

Downloads and runs Anthropic's installer, adds it to the user PATH (open a new window), then checks the signature. **Result:** 2.1.346, `Valid`, signed by Anthropic, PBC. A valid signature proves origin and integrity, not safety.

### Permission fence: `.claude/settings.json`

```json
{ "permissions": { "deny": \\\["Read(./.env)", "Read(./.env.\\\*)", "Edit(./.env)", "Edit(./.env.\\\*)"] } }
```

Keep the default permission mode (asks before commands and edits). Deny rules block Claude Code's file tools only; a shell command such as `cat .env` can get around them, so keep real secrets out of the working tree.

### Models and add-ons

* A gateway is set with `ANTHROPIC\\\_BASE\\\_URL` and `ANTHROPIC\\\_AUTH\\\_TOKEN`; `/status` should show the gateway URL. It sees every prompt and key, so vet it first.
* A globally set `ANTHROPIC\\\_API\\\_KEY` gets billed instead of any subscription. Do not export one.
* No add-ons installed. Before adding one: read the source, scan it, pin a version, install with no secrets present.

### Still to check

* Run `/permissions` to confirm the deny rules loaded.
* Configure the sandbox before the Phase 8 API key exists.

\---

## 10\. Next: the 8 detection rules

One XML file each in `src/detection\\\_rules/`, with a MITRE ATT\&CK tag and a test note.

|#|Rule|Source|MITRE|
|-|-|-|-|
|1|SSH brute force: 5+ failures in 60 s, same IP|Ubuntu auth log|T1110|
|2|RDP brute force: 4625 threshold|DC01 Security|T1110|
|3|Port scan|Suricata / network|T1046 (suggested)|
|4|Suspicious encoded PowerShell|4104|T1059.001|
|5|Privilege escalation: 4672|DC01 Security|T1078|
|6|Excessive LDAP queries from a non-DC|DC01 / network|T1018 (README); T1087.002 may fit better|
|7|Account lockout: 4740|DC01 Security|T1110 (suggested)|
|8|New user: 4720|DC01 Security|T1136.002 (suggested)|

**Notes for writing them**

* Live custom rules go under `/var/ossec/etc/rules/`, IDs `100000` to `120000`; restart the manager after changes.
* Test with `/var/ossec/bin/wazuh-logtest`. Windows event channel logs may not reproduce well there, so also confirm with real events in `alerts.json`.
* 4672 fires on many normal admin and system logons. Expect to tune rule 5.
* Attacks still to run from Kali: SSH and RDP brute force, subnet port scan, credential dumping simulation, PowerShell download cradle, LDAP enumeration.

\---

## 11\. Open items

* \[ ] PowerShell 4104 end-to-end proof (rule 4).
* \[ ] Confirm Ubuntu SSH auth logs reach Wazuh.
* \[ ] Investigate the 7,282 medium and 40 low alerts seen in 24 h before any agent was enrolled.
* \[ ] Watch `eve.json` growth and confirm log rotation.
* \[ ] Re-run `suricata-update` periodically (not scheduled).
* \[ ] Add to `README.md` under Phase 6: *Wazuh vulnerability detection is disabled in this lab. It is on by default, and its CVE feed (about 25 GB) filled the 38 GB Ubuntu disk and put the indexer into read-only mode. Re-enable it only with a larger disk.*

\---

*Secrets policy: no passwords, keys or tokens are recorded in this repository.*

