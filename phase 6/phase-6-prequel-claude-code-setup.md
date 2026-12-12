# Phase 6 Prequel: Claude Code Setup and Security Checks

> **Part of:** Agentic AI SOC Lab (continuation of the Nokia Network Lab)
> **Status:** Complete for the laptop side. Claude Code is installed, verified and fenced, then parked until Phase 8.
> **Date:** 2026-12-12 | **Machine:** Windows laptop (the VMware host), not any lab VM

---

## 1. Goal

Phase 6 (detection engineering) and Phase 8 (the AI triage agent) involve a lot of code and rule files. Claude Code is an AI coding agent that runs in a terminal and can read files, edit them and run commands. That is useful, and it is also a tool with real access to a machine. This prequel does three things before any lab work depends on it:

1. Set up Git and GitHub on the laptop so lab work is versioned and secrets stay out of the repo.
2. Install Claude Code and verify what was installed.
3. Limit what it can do, and record the confidentiality risks of the free-model add-ons that were considered.

**Deliberately not done here:** no Wazuh, no lab VM changes, no gateway or API key configured, no add-ons installed. Claude Code is not required for Phase 6 or 7 (Wazuh, Shuffle and the Kali attacks are terminal and browser work). It starts to pay off in Phase 8.

---

## 2. Key Decisions

| Decision | Choice | Why |
|---|---|---|
| Where Claude Code runs | The laptop, inside the repo folder, in a normal (non-admin) PowerShell | DC01 is the attack target and Kali is the attacker box, so neither should hold dev tooling or keys. The Phase 8 agent will run on Ubuntu, but that is the agent, not Claude Code. |
| Repo location | `C:\Users\<user>\Agentic-AI-SOC-Lab`, cloned straight from GitHub | No need to relay through Ubuntu. Ubuntu pulls from GitHub later when the agent is deployed. |
| Commit identity | GitHub's private "noreply" address | Commits show a public email address. The noreply address keeps the personal one off them. |
| Models behind Claude Code | Undecided. Free-model gateway to be chosen in Phase 8 (FreeLLMAPI or OpenRouter) | Anthropic models through Claude Code need a paid plan or API billing. Free models need a gateway, and the choice carries confidentiality tradeoffs (section 7). |
| Add-ons (claude-mem, OmniRoute, others) | Not installed | No benefit until Claude Code is actually in use, and each adds code that runs with the user's privileges. |
| Permission mode | Default (asks before running commands or editing files) | Anthropic says the mode that skips approvals is only for isolated containers or VMs. |

---

## 3. Part A: Git and GitHub Setup

### SOP-6P.1: Clone the repo, set identity, protect secrets

**Purpose:** A versioned home for all lab work that cannot leak API keys or tokens by accident.

**Procedure**
```powershell
cd $HOME
git clone https://github.com/Kanhay-Thakore/Agentic-AI-SOC-Lab.git
cd Agentic-AI-SOC-Lab
git config --global user.name "Kanhay Thakore"
git config --global user.email "<id>+Kanhay-Thakore@users.noreply.github.com"
Set-Content -Path .gitignore -Value ".env", ".env.*" -Encoding ascii
git add .gitignore
git commit -m "Add .gitignore to keep secrets out of the repo"
git push
```

| Command | What it does |
|---|---|
| `git clone` | Copies the GitHub repo to the laptop. Run it from the parent folder, never inside another repo. |
| `git config --global user.name / user.email` | Sets the identity stamped on every commit on this laptop. Use the noreply address from GitHub Settings > Emails. |
| `Set-Content ... -Encoding ascii` | Creates `.gitignore` with two patterns. `-Encoding ascii` matters: plain redirection in Windows PowerShell writes UTF-16, which Git cannot read as a `.gitignore`. |
| `.env`, `.env.*` | Git will never track these files. They are where API keys and tokens will live in later phases. |
| `git add` / `git commit` | Stage the file, then save a snapshot with a message. Local only until pushed. |
| `git push` | Uploads the commit to GitHub. |

**Verification**
```powershell
git log -1 --format="%h %ae %s"     # author email should be the noreply address
git check-ignore -v .env            # should point at .gitignore
```
**Result observed:** push succeeded (`main -> main`), and the new commit carried the noreply address.

**Notes**
- **Git Credential Manager (GCM)** comes with Git for Windows. On the first push it opens a browser so GitHub can authorize it (OAuth), then stores a token in Windows Credential Manager so later pushes are silent. The screen asks for three permissions: repositories (the one a push needs, and it covers all repos), gists and workflows (both part of GCM's standard set). Authorize only when you started the push yourself. Revoke any time under GitHub Settings > Applications > Authorized OAuth Apps.
- Optional safeguard: GitHub Settings > Emails > "Block command line pushes that expose my email".

---

## 4. Part B: Claude Code (SOPs)

**SOP format used below:** Purpose, Procedure, Verification, Rollback, Notes.

### SOP-6P.2: Install Claude Code

**Purpose:** Get the Claude Code program onto the laptop.

**Procedure** (official command from Anthropic's install page)
```powershell
irm https://claude.ai/install.ps1 | iex
```
Then add its folder to the user PATH and open a **new** PowerShell:
```powershell
$u = [Environment]::GetEnvironmentVariable("Path","User")
[Environment]::SetEnvironmentVariable("Path", "$u;$HOME\.local\bin", "User")
```

| Command | What it does |
|---|---|
| `irm ... \| iex` | Downloads a script from the internet and runs it immediately, with no chance to read it first. Same trust question as `curl \| bash` on Linux. It was Anthropic's own domain and the documented command. |
| `GetEnvironmentVariable / SetEnvironmentVariable` | Appends the install folder to the **user** PATH only (not the machine PATH). PATH is the list of folders Windows searches when a command name is typed. |

**Verification**
```powershell
claude --version
```
**Result observed:** `2.1.346 (Claude Code)`, installed to `%USERPROFILE%\.local\bin\claude.exe`.

**Rollback:** delete `claude.exe` and remove the PATH entry. Check Anthropic's docs for any other files before assuming a clean removal.

**Notes**
- Anthropic's docs say Administrator is not required. The install was run from an admin window by habit and still landed in the user profile. Do not use admin for this.
- Native installs update themselves in the background, so trust in the publisher continues after the first install.
- Docs: https://code.claude.com/docs/en/install

### SOP-6P.3: Verify the installed program

**Purpose:** Confirm the file is genuinely from Anthropic and has not been altered.

**Procedure**
```powershell
Get-AuthenticodeSignature "$HOME\.local\bin\claude.exe" | Format-List Status, SignerCertificate
```
**What it does:** Reads the program's digital signature. `Valid` means the file is unchanged since it was signed and the signature chains to a trusted authority.

**Result observed**
- `Status: Valid`
- Signer: `Anthropic, PBC` (Delaware private organization, San Francisco)
- Issuer: DigiCert Trusted G4 Code Signing RSA4096 SHA384 2021 CA1
- Certificate valid 2026-10-07 to 2027-10-28
- Thumbprint: `60C2D9C51F09822FFF4F194DE9EEDB67451292D1`

**Limits of this check:** it proves origin and integrity, not that the software is harmless. A checksum comparison against a published value was not performed because no official checksum procedure was confirmed.

### SOP-6P.4: Fence Claude Code with permission rules

**Purpose:** Limit what an AI agent with shell access can touch.

**Procedure**
1. Always launch it from the repo folder in a normal PowerShell, never from `C:\Windows\System32` or an admin window. It works in whatever folder it is started from, and admin rights would pass to any command it runs.
2. Create project settings that deny reads and edits of secret files:
```powershell
cd $HOME\Agentic-AI-SOC-Lab
mkdir .claude
@'
{
  "permissions": {
    "deny": ["Read(./.env)", "Read(./.env.*)", "Edit(./.env)", "Edit(./.env.*)"]
  }
}
'@ | Set-Content .claude\settings.json -Encoding ascii
```
3. Keep the default permission mode.

| Piece | What it does |
|---|---|
| `.claude\settings.json` | Project-level settings file that Claude Code reads on startup. |
| `permissions.deny` | Rules that always win over approvals. Claude Code itself enforces them, not the AI model, so a prompt or CLAUDE.md cannot override them. |
| Here-string `@' ... '@` | PowerShell's way to write a multi-line block to a file exactly as typed. |

**Verification:** the file exists (`dir .claude`, 109 bytes). **Pending:** run `/permissions` inside Claude Code to confirm the rules loaded.

**Known limit:** deny rules on Read and Edit block only Claude Code's built-in file tools. A shell command such as `cat .env` can bypass them. The real protections are (a) no real secrets near the working folder, and (b) Claude Code's sandbox for OS-level enforcement, to be revisited before the Phase 8 API key exists.

**Notes**
- When Claude Code shows a proposed edit, red lines (`-`) are removed and green lines (`+`) are added. Read them before approving. That prompt is the main safety control.
- Approvals saved with "don't ask again" go to `.claude/settings.local.json`. Do not commit that file; add it to `.gitignore`.
- Docs: https://code.claude.com/docs/en/permissions

### SOP-6P.5: First run and the login menu

**Procedure:** run `claude` from the repo folder, pick a theme (cosmetic, changeable with `/theme`), then the login menu appears:

1. Claude account with subscription (Individual, Team or Enterprise)
2. Anthropic Console account (API usage billing)
3. 3rd-party platform (Amazon Bedrock, Microsoft Foundry, Google Vertex AI)

**Decision:** none selected, exited with Ctrl+C. A free-model gateway is not on this menu. It works through two environment variables instead, `ANTHROPIC_BASE_URL` (gateway address) and `ANTHROPIC_AUTH_TOKEN` (gateway key). After setting them, `/status` should show the gateway URL and a token line instead of a saved Claude login.
Docs: https://code.claude.com/docs/en/llm-gateway-connect

---

## 5. Cost and Limits Model

| Question | Answer (per Anthropic docs, Dec 2026) |
|---|---|
| Is the install free? | Yes. No plan was needed to install. |
| What costs money? | Using Anthropic's models through it: a Pro, Max or Ultra plan, or pay-per-token API billing. A free Claude account was not listed as including Claude Code. |
| Limits | Plans have a five-hour session limit plus a weekly limit, shared between claude.ai chat and Claude Code when Claude Code is logged in with that account. |
| Trap | If an `ANTHROPIC_API_KEY` environment variable is set, Claude Code bills that API key instead of the subscription. Do not export an API key globally on this laptop. |
| Effect of a gateway | A gateway setup does not use the Claude login, so it does not touch chat limits. |
| Phase 8 | The agent calls the Claude API, which is pay-per-token with no free tier known. Either use a small amount of credit, or write the agent so the model provider can be swapped and say honestly which one was used. |

---

## 6. Free-Model Gateways and Add-ons: Review

A gateway sits between Claude Code and the model, so it sees every prompt and every key sent through it. "Free" means free tiers of other providers, with their own limits and terms, and the models are not Claude.

| Tool | What it is | Review | Decision |
|---|---|---|---|
| OmniRoute | Self-hosted gateway aggregating many providers' free tiers | README read. Bring-your-own provider accounts, not a token grant. Flags some providers as risky under their terms. Advertises traffic-handling features, so it belongs in isolation. | Not installed |
| FreeLLMAPI | Similar gateway | Not audited | Candidate for Phase 8 |
| OpenRouter | Hosted router with some free models | Not audited. Claude Code setup and free limits to be checked before use | Candidate for Phase 8 |
| claude-mem | Records Claude Code activity, summarises it with an AI "observer", reloads it next session | README read (below) | Not installed |
| Ponytail, Agent Reach, NVIDIA SkillSpector | Token saver, social-platform access, skill scanner | Not audited. Agent Reach reaches X, Reddit, LinkedIn "without API fees", which is likely scraping and a risk to a LinkedIn account | Not installed |

**claude-mem, confidentiality points**
- It records everything the agent reads and runs, which can include secrets in files. Text in `<private>` tags is excluded.
- Notes are stored locally in `~/.claude-mem`. The observer needs a model: an Anthropic plan (which would draw on the same limits as chat), the user's own OpenRouter or Gemini key, or its hosted service (30-day trial, checkout asks for a payment method).
- Anonymous telemetry is on by default (`npx claude-mem telemetry disable`). Cloud sync is opt-in.
- `npx claude-mem install` downloads and runs code and adds hooks that run on every action. The README also promotes a third-party crypto token and a paid service. Not a red flag alone, but a reason to read the installer first.
- It only helps inside Claude Code. It does not give a claude.ai chat memory. Continuity across chats comes from the repo docs and project files.

**Rule for any future add-on:** read the source, scan it (SkillSpector or similar), pin a version, install with no secrets present, and keep it away from the lab VMs.

---

## 7. Troubleshooting Log

| Problem | Cause | Fix |
|---|---|---|
| `Author identity unknown` on first commit | Git had no name or email set | `git config --global user.name` and `user.email` |
| A personal email was typed into `user.email` by mistake | Wrong value entered | Re-run `git config --global user.email` with the noreply address. It only affects future commits. Never rewrite pushed commits to fix it. |
| `claude` not recognised after install | Install folder not on PATH | Added to user PATH, opened a new window (running windows keep the old PATH) |
| Commands run from `C:\Windows\System32` in an admin window | Habit | Use a normal PowerShell and work from the repo folder |
| `.gitignore` could be unreadable by Git | Windows PowerShell redirection writes UTF-16 | `Set-Content ... -Encoding ascii` |
| Login menu has no gateway option | Gateways use environment variables, not the menu | Set `ANTHROPIC_BASE_URL` and `ANTHROPIC_AUTH_TOKEN` before launching |

---

## 8. Lessons Learned

- **Least privilege applies to your own tools.** Where and as whom an agent is launched decides what it can damage.
- **Signed does not mean safe.** A valid signature proves publisher and integrity, nothing more.
- **Rules beat instructions.** Permission rules are enforced by the program. Instructions in a prompt or CLAUDE.md are only requests.
- **Every control has a bypass.** Deny rules do not stop shell commands, so the stronger control is not having secrets within reach.
- **Free has a price.** A free gateway trades money for exposure of prompts, keys and terms-of-service risk.
- **Check the docs, not the video.** Several claims in a "free tokens" summary did not survive reading the project's own README.

---

## 9. Interview Talking Points

- **"How do you use AI coding agents safely?"** Run it in the project folder as a normal user, keep the approval prompts on, deny reads of secret files with rules the program enforces, and keep real secrets out of the working tree. I also know deny rules do not stop shell commands, so I treat them as one layer.
- **"How did you verify what you installed?"** The documented installer ran a remote script, so I checked the binary's Authenticode signature: valid, signed by Anthropic, PBC, issued by DigiCert, thumbprint recorded. That proves origin and integrity, not intent.
- **"Why not use a free LLM gateway?"** A gateway sees every prompt and key, free tiers come with other providers' terms, and the models are not the one the agent is built for. I defer it to the phase that needs it and will vet it first.
- **"What stops secrets reaching GitHub?"** A `.gitignore` for `.env` files from the first commit, a noreply commit identity, and OAuth authorization scoped to my own account that I can revoke.

---

## 10. Gaps and Handoff to Phase 6

**Not done:**
- `/permissions` check inside Claude Code (confirms the deny rules loaded).
- Sandbox configuration (OS-level secret protection), due before the Phase 8 API key exists.
- Gateway choice: FreeLLMAPI or OpenRouter, to be decided and vetted in Phase 8.
- Add `.claude/settings.local.json` to `.gitignore`.
- Optional: GitHub setting to block pushes that expose a private email.
- Main README still says the domain is `soc.lab`; the domain is `dchc.lab`.

**Phase 6 starting state:** DC01 snapshot `AD-Phase5-complete`; Ubuntu `192.168.6.129` has no SIEM yet; Kali `192.168.6.130`. Check that Wazuh supports the Ubuntu release in use and that the VM has enough RAM and disk (`free -h`, `df -h /`) before installing.

**Suggested Phase 6 order:** install Wazuh on Ubuntu, enroll DC01 with the Wazuh agent, confirm Sysmon, Security and PowerShell logs arrive, then write each rule in `src/detection_rules/` with its MITRE tag, test it with `wazuh-logtest`, run the attack from Kali, and tune.

---

*Secrets policy: no passwords, API keys, tokens or personal email addresses are recorded in this repository.*
