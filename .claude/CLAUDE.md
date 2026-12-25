# Agentic AI SOC Lab: project master

Coding style and behaviour rules live in the user-level CLAUDE.md. This file is only the project context. Keep it short.

## Mission

Build a working SOC in a home lab: Wazuh SIEM, Shuffle SOAR, and a Python agent that triages Wazuh alerts with an LLM, against a real Active Directory domain attacked from Kali. Every phase is documented for interviews (RBC SOC JD; Sentry detection engineering; Finastra SOC Analyst). Keep to the plan in README.md and map the JDs in the docs.

## Lab

* VMware VMnet8 NAT 192.168.6.0/24
* Ubuntu 26.04, 192.168.6.129: Wazuh, later Shuffle and the Python agent. Headless.
* Kali, 192.168.6.130: attacker
* DC01, Windows Server 2022, 192.168.6.131: domain dchc.lab (NetBIOS DCHC), Sysmon, audit policy, PowerShell logging
* Wazuh dashboard: https://192.168.6.129 (opened from the laptop or Kali browser)
* Claude Code runs on the Windows laptop only, in this repo folder.

## Status (update at the end of every phase)

* Phase 5 done: AD, audit policy, script block logging, Sysmon, time sync. DC01 snapshot: AD-Phase5-complete.
* Phase 6 in progress: installing Wazuh on Ubuntu, then the DC01 agent, then 8 detection rules.
* Phases 7 to 10 not started (see README.md for scope).
* Phase 8 model provider is undecided. Write the agent so the provider can be swapped.

## Where things are

* phase 5/ and phase 6/ : one markdown doc per phase,  
* src/detection\_rules/ : Wazuh rule XML
* README.md : public story and JD mapping. Long, so read it only when the task needs it.

## Conventions

* Detection rules: one XML file per rule. MITRE ATT\&CK ID in the rule's mitre block. A test note at the top as an XML comment: how it was tested (wazuh-logtest or a Kali attack) and the result.
* Phase docs: goal, key decisions, SOPs (purpose, procedure, verification, rollback), troubleshooting, handoff. Every command gets a short "what it does" explanation.
* One step at a time. Explain what and why. Wait for output before the next step.

## Safety

* Never read or write .env files. No passwords, API keys or tokens in the repo or in docs.
* Do not SSH to DC01 or Kali. Ubuntu only, with a dedicated key, and only when asked.
* Ask before commands that change the VMs. Snapshot before risky changes.
* Do not install gateways, add-ons or MCP servers unless asked.

## Working rules for Claude Code

* Read only what the task needs: this file, the current phase doc, and the files being edited. Do not scan the repo or read README.md unless asked.
* For Phase 6 state and working rules, read "phase 6/phase-6-master.md".
* Wazuh rule syntax: check the Wazuh docs or test with wazuh-logtest. Never say a rule works until it has been tested.
* A phase is done when: the phase doc is written in SOP format, a VM snapshot is taken, the Status section above is updated, and rules are tested and committed.
* In each phase doc add a short "Skills shown" section: RBC (SOC triage, SOAR, MITRE), Sentry (detection as code, Python, log ingestion), Finastra (SIEM monitoring, incident docs, playbooks).
* Keep replies short. Ask before any step that changes a VM.
* MD files should be in Learnable format should be able to put terms \& definitions and explain things as the md file progresses. not a typical glossary format but definitions cyber security terms should be explained for Eg:- if SOAR is used in md file when it's implemented, explain what is SOAR, why and how we use SOAR use cases and all explain terms like that as the MD file advances into the phases and projects itself. 

