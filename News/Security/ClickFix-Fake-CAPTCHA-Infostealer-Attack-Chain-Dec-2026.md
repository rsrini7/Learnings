# ClickFix (Fake CAPTCHA): Clipboard-Injected Infostealers and Sandbox Bypass

**Daily learning · 16 December 2026 · Primary-source review**  
*By Srinivasan Ragothaman ([@rsrini7](https://github.com/rsrini7))*

> **Core idea:** **ClickFix** is a social engineering initial-access technique (cataloged by MITRE ATT&CK as **T1204.004: Malicious Copy and Paste**) that replaces traditional malicious file downloads with fake human-verification checks—most commonly cloned **Cloudflare Turnstile** CAPTCHAs or browser error dialogs. When a user clicks "Verify" or "Fix," the webpage silently writes an obfuscated shell command to the system clipboard and instructs the victim to paste and execute it via the Windows Run dialog (`Win + R`) or macOS Terminal. Because the human manually bridges the browser sandbox boundary, the resulting `powershell.exe`, `mshta.exe`, or `zsh` process bypasses email gateways and download scanners, frequently deploying Malware-as-a-Service (MaaS) infostealers such as **Lumma Stealer (LummaC2)** and **Atomic Stealer (AMOS)**.

---

## 1. Foundations: Why Fake CAPTCHAs Bypass Traditional Controls

Traditional malware delivery relies on convincing a user to download and open an executable (`.exe`, `.msi`, `.dmg`) or macro-enabled document. Over the past decade, defenders hardened that boundary: email gateways strip risky attachments, browsers run untrusted JavaScript inside isolated sandboxes, and operating systems attach Mark-of-the-Web (MotW) / Gatekeeper quarantine attributes to downloaded files.

ClickFix sidesteps these controls entirely by **outsourcing execution to the user**.

### Legitimate Verification vs. ClickFix Lures
* **Legitimate CAPTCHAs (e.g., Cloudflare Turnstile, Google reCAPTCHA):** Run entirely within the browser's JavaScript sandbox. They evaluate behavioral signals, TLS/browser fingerprints, or interactive challenges inside the DOM and return a cryptographic token to the origin server. A legitimate CAPTCHA **never** asks a visitor to open an operating system shell or run-dialog prompt.
* **ClickFix Lures:** Render pixel-accurate clones of Cloudflare Turnstile, reCAPTCHA, Google Meet errors, or browser update prompts. After the user clicks a checkbox, the page claims verification failed or requires a "manual security check," presenting step-by-step keyboard instructions (`Win + R` -> `Ctrl + V` -> `Enter` on Windows, or Terminal paste on macOS).

| Component / Actor | Role in the ClickFix Ecosystem |
|---|---|
| **Traffic Distribution & Lure Frameworks** | Automated kits (such as **IClickFix** and **ErrTraffic**) injected into compromised WordPress/CMS sites, malvertising networks, or SEO-poisoned search results to serve fake CAPTCHA overlays. |
| **Victim / Endpoint User** | Acts as the unwitting execution bridge, manually copying the poisoned clipboard payload out of the browser sandbox into a native OS command interpreter. |
| **Living-off-the-Land Binaries (LOLBins)** | Signed, native OS utilities (`powershell.exe`, `mshta.exe`, `cmd.exe`, `winget.exe`, `osascript`) abused to fetch and unpack second-stage payloads without dropping an initial `.exe` to disk. |
| **Infostealer Payloads (MaaS)** | Commodity credential-harvesting families—predominantly **Lumma Stealer (LummaC2)**, **StealC**, **Vidar**, **Rhadamanthys**, and **Atomic Stealer (AMOS)**—that exfiltrate browser cookies, saved passwords, and crypto wallets. |
| **Legitimate Cloud Infrastructure** | Services such as Microsoft OneDrive, GitHub, or major CDNs abused to host second-stage archives or DLLs, blending payload retrieval into normal enterprise egress traffic. |

| Term | Meaning in This Attack Pattern |
|---|---|
| **MITRE ATT&CK T1204.004** | *User Execution: Malicious Copy and Paste* — sub-technique tracking attacks where adversaries trick users into pasting and running malicious commands directly in a CLI or run dialog. |
| **Clipboard API (`navigator.clipboard`)** | Standard browser Web API that allows a page (on user gesture such as a button click) to write arbitrary text directly to the OS clipboard. |
| **`RunMRU` Registry Key** | Windows registry key (`HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU`) recording commands executed via the `Win + R` Run dialog. |
| **Process Hollowing** | Defense evasion technique (`T1055.012`) where malware spawns a legitimate signed process (e.g., `RegSvcs.exe`) in a suspended state, unmaps its memory, and writes malicious code into it. |
| **DLL Sideloading (`T1574.002`)** | Persistence/evasion technique placing a malicious DLL alongside a legitimate signed executable (e.g., `OneDrive.exe`) so the OS loader executes the attacker's DLL inside a trusted process. |
| **App-Bound Encryption (ABE)** | Security mechanism introduced in Chrome 127 (July 2024) that binds cookie/credential decryption to an elevated Windows service verifying the caller's application identity. |

---

## 2. Deep Technical Mechanism: The Five-Stage ClickFix Kill Chain

ClickFix campaigns operate as modular, multi-stage pipelines designed to evade automated web crawlers, endpoint antivirus heuristics, and browser credential protections.

```mermaid
flowchart LR
    A["1. Compromised Site / Malvertising"] -->|"Fingerprinting Gate Pass"| B["2. Fake Cloudflare Turnstile UI"]
    B -->|"User Click: navigator.clipboard.writeText()"| C["3. Padded Shell Payload in Clipboard"]
    C -->|"Win+R / Ctrl+V / Enter (T1204.004)"| D["4. explorer.exe -> powershell / mshta"]
    D -->|"Fetch Stage 2 from OneDrive / CDN"| E["5. Process Hollowing & DLL Sideloading"]
    E -->|"ABE Bypass / DPAPI / Keychain"| F["6. Exfiltrate Cookies, Passwords & Wallets"]
```

### Stage 1: Traffic Acquisition & Cloaked Fingerprinting Gates
Victims reach ClickFix pages via compromised legitimate websites (Sekoia documented **IClickFix** injecting JavaScript into thousands of WordPress sites), search engine optimization (SEO) poisoning, or malvertising.
* **Anti-Analysis Cloaking:** Modern ClickFix backends use server-side browser fingerprinting gates before serving the malicious lure. They inspect `User-Agent`, WebGL renderer strings, timezone offsets, and headless-browser artifacts. If a security scanner or sandbox crawler visits the URL, the server returns benign decoy HTML; only genuine residential desktop browsers receive the fake CAPTCHA overlay.

### Stage 2: Clipboard Poisoning & Visual Padding Obfuscation
When the victim clicks "I am not a robot" or "Verify," an event handler invokes `navigator.clipboard.writeText(...)` to overwrite the OS clipboard.
* **Why the User Doesn't Notice:** The Windows Run dialog (`Win + R`) is a narrow, single-line input box. Attackers pad the beginning of the command with dozens of spaces or append a trailing comment containing a fake verification string (e.g., `# Cloudflare Ray ID: 8f3a91c2 — Human Verification`). When pasted into `Win + R`, the malicious `powershell -w hidden -c ...` or `mshta https://...` prefix scrolls out of view or blends into what appears to be a harmless verification token.

### Stage 3: User-Assisted Execution (`T1204.004`) Across Windows and macOS
Because the user executes the command manually:
* **Windows Path:** Pressing `Win + R` delegates execution to `explorer.exe`. `explorer.exe` logs the command in `RunMRU` and spawns `powershell.exe`, `cmd.exe`, or `mshta.exe` (Signed Binary Proxy Execution, `T1218.005`) with hidden-window flags (`-WindowStyle Hidden` / `-w hidden`). The command typically runs an `Invoke-RestMethod` (`irm`) or `Invoke-WebRequest` (`iwr`) download cradle piped to `Invoke-Expression` (`iex`).
* **macOS Path:** macOS-targeted ClickFix lures instruct users to open `Terminal.app` (`Cmd + Space` -> `Terminal`) or abuse custom `applescript://` URL schemes to launch Script Editor. The pasted `curl -sL ... | zsh` or `osascript` one-liner fetches Mach-O binaries or AppleScript droppers for **Atomic Stealer (AMOS)** or **MacSync**, bypassing browser download quarantine prompts.

### Stage 4: Staged Payload Retrieval, Process Hollowing & DLL Sideloading
To avoid perimeter URL blocks and static file signatures:
1. **Trusted Cloud Staging:** The first-stage script retrieves encrypted payloads, ZIP archives, or MSI installers from legitimate services such as Microsoft OneDrive, GitHub releases, or Cloudflare Workers.
2. **Process Hollowing (`T1055.012`):** Loaders frequently spawn a legitimate .NET or system binary (such as `RegSvcs.exe`, `RegAsm.exe`, or `explorer.exe`) in a `CREATE_SUSPENDED` state, unmap the legitimate image (`NtUnmapViewOfSection`), allocate memory (`VirtualAllocEx`), inject the unpacked Lumma Stealer PE payload, update the thread context (`SetThreadContext`), and resume execution (`ResumeThread`).
3. **DLL Sideloading & Persistence (`T1574.002`):** To survive reboots without triggering unsigned-binary alerts, campaigns drop a legitimate, digitally signed application (such as a renamed `OneDrive.exe`, `Update.exe`, or third-party vendor utility) into a user-writable directory (`%LOCALAPPDATA%` or `%APPDATA%`) alongside a maliciously crafted DLL (e.g., `version.dll` or `profapi.dll`) that the signed binary loads via Windows DLL search order. Persistence is anchored via Scheduled Tasks (`schtasks`) or `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.

### Stage 5: Credential Harvesting & Chrome App-Bound Encryption (ABE) Bypass
Historically, Windows infostealers decrypted Chromium cookies and passwords by calling the user-context Windows Data Protection API (`CryptUnprotectData` via DPAPI) against Chrome's `Local State` master key.
* **The Defense (Chrome 127 ABE):** In July 2024, Google introduced **App-Bound Encryption (ABE)**, binding the `os_crypt.app_bound_encrypted_key` to a privileged Windows elevation service (`GoogleChromeElevationService`) that verifies the calling executable's path and signature before returning the decryption key.
* **How Modern Stealers Bypass ABE:** Threat intelligence from Zscaler ThreatLabz and Elastic Security Labs documents that MaaS stealers like LummaC2 adapted rapidly by:
  * **Remote Debugging Abuse:** Spawning an off-screen or headless Chromium instance pointing to the victim's profile directory with `--remote-debugging-port=<port>` and `--window-position=-32000,-32000` to read decrypted session cookies directly via the Chrome DevTools Protocol (CDP).
  * **Process Injection / COM Elevation:** Injecting code into an already-running browser process or abusing authorized COM/RPC interfaces to request decryption from the elevation service under a trusted process identity.
* **Why Session Cookies Matter:** Exfiltrating active `HttpOnly` session cookies allows attackers to replay authenticated sessions for corporate SSO, cloud consoles, email, and crypto exchanges—**completely bypassing password and MFA prompts**.

---

## 3. Architectural Visuals

![ClickFix Fake CAPTCHA Attack Chain Architecture](assets/ClickFix-Fake-CAPTCHA-Attack-Chain-Dec-2026.svg)

---

## 4. Defensive Detection & Hardening Implementations

Because ClickFix relies on native OS tools rather than software exploits, defense requires breaking the chain at **execution policy**, **parent-child process telemetry**, and **forensic triage**.

### 1. Disable `Win + R` (Run Dialog) & Enable PowerShell Script Block Logging
For non-administrative enterprise endpoints, restricting the `Win + R` dialog eliminates the primary Windows ClickFix execution path without impacting normal browser or Office workflows.

```powershell
# Run as Administrator to harden a workstation or deploy equivalent via GPO / Intune
# 1. Disable Windows Run dialog (Win + R) for the current user / policy scope
$ExplorerPolicyPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer"
if (-not (Test-Path $ExplorerPolicyPath)) {
    New-Item -Path $ExplorerPolicyPath -Force | Out-Null
}
New-ItemProperty -Path $ExplorerPolicyPath -Name "NoRun" -Value 1 -PropertyType DWord -Force | Out-Null

# 2. Enable PowerShell Script Block Logging (Event ID 4104) to capture deobfuscated commands
$PsLoggingPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging"
if (-not (Test-Path $PsLoggingPath)) {
    New-Item -Path $PsLoggingPath -Force | Out-Null
}
New-ItemProperty -Path $PsLoggingPath -Name "EnableScriptBlockLogging" -Value 1 -PropertyType DWord -Force | Out-Null
```

### 2. Microsoft Defender KQL Detection Query (`DeviceProcessEvents`)
This hunting query detects the two highest-signal ClickFix behaviors: (a) `explorer.exe` spawning a shell/LOLBin with obfuscated or download-cradle arguments, and (b) Chromium browsers launched with remote-debugging flags indicative of ABE cookie-theft bypasses.

```kql
// Hunt 1: ClickFix User Execution via Run Dialog (explorer.exe -> LOLBin)
let ClickFixExecution = DeviceProcessEvents
| where Timestamp > ago(7d)
| where InitiatingProcessFileName =~ "explorer.exe"
| where FileName in~ ("powershell.exe", "pwsh.exe", "cmd.exe", "mshta.exe", "wscript.exe", "cscript.exe")
| where ProcessCommandLine has_any (
    "-w hidden", "-windowstyle hidden", "-enc", "-encodedcommand",
    "iwr ", "irm ", "invoke-webrequest", "invoke-restmethod",
    "http://", "https://", "curl ", "bitsadmin"
)
| project Timestamp, DeviceName, AccountName, InitiatingProcessFileName, FileName, ProcessCommandLine, DetectionType = "ClickFix_Run_Execution";

// Hunt 2: Chromium Remote Debugging Abuse (App-Bound Encryption Bypass)
let ABEBypass = DeviceProcessEvents
| where Timestamp > ago(7d)
| where FileName in~ ("chrome.exe", "msedge.exe", "brave.exe")
| where ProcessCommandLine has "--remote-debugging-port"
| where ProcessCommandLine has_any ("--headless", "--window-position", "--user-data-dir")
| project Timestamp, DeviceName, AccountName, InitiatingProcessFileName, FileName, ProcessCommandLine, DetectionType = "Chromium_ABE_Bypass";

union ClickFixExecution, ABEBypass
| sort by Timestamp desc
```

### 3. Endpoint Forensic Triage Script (Windows)
If an analyst suspects a user interacted with a fake CAPTCHA, inspect `RunMRU` history, user-writable sideloading paths, and persistence keys before wiping or isolating the host.

```powershell
# Inspect RunMRU for pasted ClickFix commands
Write-Host "=== RunMRU History ===" -ForegroundColor Cyan
$RunMRU = Get-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU" -ErrorAction SilentlyContinue
if ($RunMRU) {
    $RunMRU.PSObject.Properties |
        Where-Object { $_.Name -notin @("MRUList", "PSPath", "PSParentPath", "PSChildName", "PSDrive", "PSProvider") } |
        ForEach-Object { [PSCustomObject]@{ Key = $_.Name; Command = $_.Value } } |
        Format-Table -AutoSize
}

# Check for unsigned DLLs in common sideloading directories (%LOCALAPPDATA% & %APPDATA%)
Write-Host "=== Unsigned DLLs in User AppData (Potential Sideloading) ===" -ForegroundColor Yellow
$SearchPaths = @("$env:LOCALAPPDATA", "$env:APPDATA")
Get-ChildItem -Path $SearchPaths -Filter "*.dll" -Recurse -Depth 3 -ErrorAction SilentlyContinue |
    ForEach-Object {
        $sig = Get-AuthenticodeSignature -FilePath $_.FullName
        if ($sig.Status -ne "Valid") {
            [PSCustomObject]@{
                Path = $_.FullName
                SignatureStatus = $sig.Status
                LastWriteTime = $_.LastWriteTime
            }
        }
    } | Format-Table -AutoSize
```

---

## 5. Impact, Real-World Edge Cases & Common Misconceptions

Telemetry published across 2025–2026 shows ClickFix scaling into a primary initial-access vector: Microsoft Threat Intelligence reported over 1.1 million unique devices running ClickFix-style pasted commands in a multi-month early-2026 window (an eightfold surge over prior baselines), while ReliaQuest attributed roughly 28% of observed defense-evasion activity in mid-2026 to ClickFix-driven chains.

### Common Claims vs. Technical Realities

| Common Claim | Technical Reality |
|---|---|
| **"Cloudflare Turnstile was hacked."** | **False.** ClickFix clones the *visual CSS and HTML* of Cloudflare Turnstile on compromised third-party sites or malvertising domains. Cloudflare's verification infrastructure is not compromised. |
| **"Browser sandboxes prevent websites from running OS commands."** | **Partially true, but bypassed by design.** JavaScript cannot directly spawn `powershell.exe`. Instead, ClickFix uses `navigator.clipboard.writeText()` and social engineering so the *user* manually executes the command outside the sandbox. |
| **"Chrome App-Bound Encryption stops cookie theft."** | **Incomplete.** ABE blocks naive `CryptUnprotectData` calls from external scripts, but modern infostealers like LummaC2 bypass it via `--remote-debugging-port` headless spawns or in-process injection. |
| **"ClickFix only affects Windows users."** | **False.** While `Win + R` is the most common lure, macOS variants target `Terminal.app` and `applescript://` to deliver Atomic Stealer (AMOS) and MacSync. |
| **"Changing the user's password is sufficient after infection."** | **Dangerous misconception.** Infostealers exfiltrate active session cookies and OAuth refresh tokens. Attackers can hijack accounts *after* a password reset unless all active sessions and tokens are revoked. |

### Notable Edge Cases & Variants
* **CrashFix & TerminalFix:** Microsoft documented variants that intentionally trigger browser tab freezes or crashes (`CrashFix`) before displaying a fake recovery prompt, or abuse `finger.exe` and multi-line PowerShell scripts (`TerminalFix`) to stage Python RATs and reverse tunnels.
* **Alternative Runtimes (`winget.exe` + Deno):** Sophos Counter Threat Unit observed ClickFix chains invoking `winget.exe` to install the legitimate **Deno** JavaScript runtime, executing remote payloads inside a signed runtime rather than PowerShell.
* **EtherHiding Staging:** Sekoia's analysis of **ErrTraffic** documented attackers storing second-stage payload URLs inside blockchain smart contracts (EtherHiding) so takedowns of traditional C2 domains do not break the lure.

---

## 6. Practical Adoption Blueprint & Verification Checklist

Organizations can neutralize ClickFix risk without breaking developer or knowledge-worker productivity by applying layered controls:

1. **Restrict `Win + R` (`NoRun`) for Standard Users:** Deploy via Intune/GPO to all non-IT/non-developer workstations.
2. **Enforce Application Control (WDAC / AppLocker):** Block `mshta.exe` execution for standard users and enforce Constrained Language Mode (`__PSLockdownPolicy`) for PowerShell.
3. **Browser & DNS Hardening:**
   * Block `applescript://` and untrusted custom URI handlers on managed macOS endpoints.
   * Enable DNS/proxy filtering for newly registered domains (NRDs) and restrict unapproved personal cloud storage (e.g., unauthorized OneDrive/Google Drive tenants) where policy permits.
4. **Incident Response Protocol (When a User Pastes a Command):**
   * **Isolate the host immediately** via EDR; do not rely on a quick antivirus scan because process-hollowed payloads run in memory.
   * **Revoke all active sessions** (Entra ID / Okta / Google Workspace `Revoke Sign-in Sessions`, GitHub/AWS/API tokens) *before* resetting passwords.
   * **Inspect `RunMRU` and PowerShell Event ID 4104** to identify the exact Stage 2 URL and payload family.
   * **Reimage the endpoint** if an infostealer ran, as persistence via DLL sideloading or secondary RATs (e.g., NetSupport RAT, PySoxy) is common.

### Verification Checklist
- [ ] `NoRun` GPO verified on standard user profiles (`Win + R` shows restriction dialog).
- [ ] PowerShell Script Block Logging (`Event ID 4104`) forwarding to SIEM.
- [ ] EDR rule active for `explorer.exe` spawning `powershell.exe` / `mshta.exe` / `cmd.exe` with hidden or network flags.
- [ ] EDR rule active for Chromium `--remote-debugging-port` with `--headless` or negative `--window-position`.
- [ ] Security awareness training updated with fake CAPTCHA / "never paste commands into Run/Terminal" drills.

---

## 7. Timeline & Evolution (2024–2026)

| Period | Milestone |
|---|---|
| **Early–Mid 2024** | **Emergence of ClickFix / ClearFake:** Proofpoint tracks initial access brokers (e.g., TA571) and ClearFake clusters shifting from macro attachments to fake Chrome/Word error dialogs instructing users to copy-paste PowerShell commands. |
| **July 2024** | **Chrome 127 App-Bound Encryption (ABE):** Google ships ABE on Windows to block user-level DPAPI cookie theft, prompting MaaS infostealers to adopt headless remote-debugging and injection bypasses. |
| **2025** | **Fake Turnstile & Framework Commoditization:** Campaigns pivot heavily to cloned Cloudflare Turnstile CAPTCHAs; Sekoia documents **IClickFix** (compromised WordPress TDS) and **ErrTraffic** (EtherHiding), while macOS variants expand to distribute AMOS. |
| **Mid–Late 2025** | **MITRE ATT&CK Formalization & Microsoft Analysis:** MITRE formalizes **T1204.004 (Malicious Copy and Paste)**; Microsoft Threat Intelligence publishes its deep analysis (*"Think before you Click(Fix)"*) as infostealers like LummaC2 become the dominant payload. |
| **2026** | **Scale Surge & Variant Diversification:** Microsoft reports >1.1M devices executing ClickFix commands in an early-2026 window; ReliaQuest attributes ~28% of mid-2026 defense-evasion activity to ClickFix; variants expand into `CrashFix`, `TerminalFix`, and `winget` + Deno runtimes. |

---

## 8. Primary Sources & References

1. [MITRE ATT&CK: T1204.004 — User Execution: Malicious Copy and Paste](https://attack.mitre.org/techniques/T1204/004/) — Canonical adversary tactic definition, platform scope (Windows, macOS, Linux), and detection/mitigation guidance.
2. [Sekoia TDR: Meet IClickFix — A Widespread WordPress-Targeting Framework Using the ClickFix Tactic](https://www.sekoia.com/blog/meet-iclickfix-a-widespread-wordpress-targeting-framework-using-the-clickfix-tactic) — Technical breakdown of WordPress JavaScript injection, traffic distribution systems, and fake Turnstile lures.
3. [Sekoia TDR: Unveiling ErrTraffic — Inside a Growing ClickFix Malware Distribution Framework](https://www.sekoia.com/blog/unveiling-errtraffic-inside-a-growing-clickfix-malware-distribution-framework) — Analysis of MaaS ClickFix distribution, EtherHiding staging, and multi-OS infostealer delivery.
4. [Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/) — Primary threat intelligence hub for Microsoft's ClickFix research (*"Think before you Click(Fix)"*, `CrashFix`, `TerminalFix`, and macOS infostealer telemetry). *(Note: Direct article URLs returned HTTP 403 to automated `curl` checks; figures cited reflect Microsoft Threat Intelligence reporting summarized in search indexing.)*

### Source Context & Verification Notes

| Source | Type | Verification Status & Limits |
|---|---|---|
| **MITRE ATT&CK (`T1204.004`)** | Primary Framework Specification | Verified HTTP 200 directly; confirms technique ID, platforms, and ClickFix mapping. |
| **Sekoia TDR (`IClickFix`, `ErrTraffic`)** | Primary Threat Research | Verified HTTP 200 directly via `www.sekoia.com/blog/...`; provides campaign mechanics and IOCs. |
| **Microsoft, Zscaler, Elastic, Sophos, ReliaQuest, Proofpoint** | Vendor Threat Intelligence | Summarized from indexed threat research; specific Microsoft blog URL returned HTTP 403 to automated HTTP client checks, so exact paragraph-level verification of Microsoft's page was limited. |

---

**Related:**
- [Local-AI-And-Agent-Security-Threat-Model-Nov-2026](Local-AI-And-Agent-Security-Threat-Model-Nov-2026.md) — Covers Rust-compiled infostealers bypassing AMSI/ETW to harvest browser cookies, crypto wallets, and SSH keys.
- [Polymarket-DebugBear-Supply-Chain-Attack-Oct-2026](Polymarket-DebugBear-Supply-Chain-Attack-Oct-2026.md) — Contrasts client-side supply-chain session hijacking inside the browser with ClickFix's user-assisted sandbox escape.
- [OpenCode-Console-API-Key-Breach-And-Distillation-Oct-2026](OpenCode-Console-API-Key-Breach-And-Distillation-Oct-2026.md) — Examines downstream impact when stolen developer API keys and session tokens are replayed at scale.
- [WhatsApp-Contact-Enumeration-And-Data-Leak-2026](WhatsApp-Contact-Enumeration-And-Data-Leak-2026.md) — Explores how missing CAPTCHA/rate-limiting gates enable automated abuse, complementing how fake CAPTCHAs exploit user trust.
