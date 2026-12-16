# Apple iOS "hotd0g" Zero-Day: Unchecked Bookmark Resolution and FileProvider Sandbox Escape

**Daily learning · 16 December 2026 · Primary-source PoC & advisory review · Unpatched (0-day as of disclosure)**  
*By Srinivasan Ragothaman ([@rsrini7](https://github.com/rsrini7))*

> **Core idea:** On 11 December 2026, security researcher Simon Münch (`lostfnm`) publicly released **hotd0g**, an unpatched iOS sandbox escape affecting iOS 15.0 through iOS 27.3 Release Candidate (RC), after reporting the flaw to Apple nearly five months earlier on 24 July 2026. The exploit chains a missing authorization check in the `siriactionsd` XPC service (`resolveBookmarkData:completion:`) with unverified `fp:/` FileProvider identifiers, then escalates via either `PhotosFileProvider` relative path traversal or `LocalStorage` inode resolution (`fid=<inode>` paired with `SYS_fsgetpath`) to read and write `/private/var/mobile/Containers`, `/private/var/mobile/Media`, and `/private/var/mobile/Library`—while remaining blocked from Keychain, TCC, and live Health data.

---

## 1. Foundations: The iOS Sandbox, Bookmarks, and `siriactionsd`

Every third-party iOS application runs inside a mandatory kernel-enforced **App Sandbox** (implemented via Apple's TrustedBSD Mandatory Access Control framework). By default, an app can only read and write inside its own isolated container (`/private/var/mobile/Containers/Data/Application/<UUID>`). To share files across boundaries—such as opening a user-selected document or running a Shortcut automation—iOS relies on **security-scoped `NSURL` bookmarks** and **sandbox extension tokens**.

### Key Components

* **`siriactionsd`:** A background daemon running as the `mobile` user that coordinates Apple Shortcuts execution, syncing, and auxiliary tasks. Because Shortcuts must act on user files across apps, `siriactionsd` holds broad sandbox exceptions and exposes the Mach service `com.apple.siri.VoiceShortcuts.xpc` (`VCVoiceShortcutManagerXPCInterface`).
* **`NSURL` Bookmarks & `FPSandboxingURLWrapper`:** An `NSURL` bookmark is a binary table of records describing a file target. When a privileged daemon resolves a bookmark, it wraps the resulting `NSURL` in an `FPSandboxingURLWrapper`, which mints a MAC sandbox extension token (`scope`) that the caller consumes to gain temporary read or write access to that specific path.
* **FileProvider (`fp:/`) Identifiers:** Cloud and local storage providers (iCloud Drive, Photos, LocalStorage) encode file references inside bookmarks as `fp:/<blob>/<provider>/<domain>/<item>`. Under normal operation, `<blob>` is a per-app HMAC-SHA256 integrity tag over the provider, domain, and item fields to prevent callers from forging arbitrary targets.

| Party / Component | Role and Effect in This Disclosure |
|---|---|
| **Simon Münch (`lostfnm`)** | Independent security researcher who discovered the flaw, reported it to Apple on 24 July 2026, and published the `hotd0g` PoC on GitHub on 11 December 2026 after ~140 days without a fix and signs that other parties held the exploit. |
| **Apple (`siriactionsd` / FileProvider)** | Vendor of iOS/iPadOS; omitted an entitlement/access check in `VCVoiceShortcutManagerAccessWrapper` and resolved `fp:/` identifiers without validating the HMAC tag. No official patch or CVE published as of 16 December 2026. |
| **Third-Party iOS Apps (Victims)** | Apps whose private container data (`/private/var/mobile/Containers`), media, and `Library` files are exposed to any locally executing malicious app on affected devices. |
| **Independent Verifiers** | Developers (including Christoph Kolbicz) who tested and confirmed the PoC across multiple iOS generations (iOS 16, 17, 18, and up to 27.3 RC) following public release. |

| Term | Meaning in This Context |
|---|---|
| **XPC (`NSXPCConnection`)** | Apple's inter-process communication framework over Mach ports used by sandboxed apps to request privileged services from system daemons. |
| **`VCAccessSpecifier`** | The access-control helper object in `siriactionsd` whose `allowFileBookmarksAccess` property gates whether a calling process is permitted to resolve file bookmarks. |
| **Sandbox Extension (`scope`)** | A kernel-verified capability token minted by a privileged process and consumed by a sandboxed app via `FPSandboxingURLWrapper` to open an otherwise restricted path. |
| **`SYS_fsgetpath` (Syscall `557`)** | An XNU/macOS/iOS system call that resolves an APFS filesystem ID (`fsid_t`) and object/inode ID (`uint64_t`) back to its full filesystem path—even for paths hidden from `lstat()`. |

---

## 2. Deep Technical Mechanism: Four-Stage Sandbox Escape

`hotd0g` does not rely on memory corruption or kernel exploitation. Instead, it chains **two logic flaws in `siriactionsd`** with **two FileProvider resolution behaviors** to mint valid sandbox extension tokens for arbitrary `mobile`-owned directories.

### Stage 1: Missing Authorization Check in `siriactionsd`

The Mach service `com.apple.siri.VoiceShortcuts.xpc` exports `VCVoiceShortcutManagerXPCInterface` with roughly 70 methods. Inside `VCVoiceShortcutManagerAccessWrapper`, the method `resolveFilePath:workflowID:completion:` properly checks `[self.accessSpecifier allowFileBookmarksAccess]` before looking up a stored bookmark in `WFDatabase`.

However, the sibling method `resolveBookmarkData:completion:` accepts **raw caller-supplied `NSData` bookmark bytes**, omits the `allowFileBookmarksAccess` check entirely, resolves the bookmark via `NSURL`, and returns an `FPSandboxingURLWrapper` containing a live sandbox extension (`scope`).

### Stage 2: Forging `fp:/` Identifiers Without HMAC Verification

A FileProvider bookmark embeds an identifier string structured as:

```text
fp:/<blob>/<provider>/<domain>/<item>
```

For example, a legitimate iCloud Drive bookmark carries a per-app HMAC-SHA256 `<blob>` alongside `com.apple.CloudDocs.iCloudDriveFileProvider`. According to the `hotd0g` disclosure and PoC (`Hotd0gShim.m`), `siriactionsd` resolves the bookmark on a code path that **never validates the `<blob>` HMAC** against the rewritten fields. An attacker can take any valid `fp:/` bookmark carrier, preserve its `<blob>` byte-for-byte, and overwrite `<provider>`, `<domain>`, and `<item>`.

### Stage 3A: `PhotosFileProvider` Relative Path Traversal

To escape beyond cloud containers into local app data, `hotd0g` rewrites `<provider>` to `com.apple.mobileslideshow.PhotosFileProvider` and sets `<item>` to a relative traversal payload such as `../../../../Data/Application`.

Because `PhotosFileProvider` fails to canonicalize or confine the relative traversal before resolution, `siriactionsd` resolves the traversed path and mints a read/write sandbox extension bounded only by `PhotosFileProvider`'s own entitlements—exposing:
* `/private/var/mobile/Containers` (other apps' private data containers)
* `/private/var/mobile/Media` (user photos, downloads, and local media)

### Stage 3B: `LocalStorage` `fid=<inode>` + `SYS_fsgetpath`

A sandboxed app cannot call `lstat()` on restricted directories (such as `/private/var/mobile/Library`), which normally prevents `[NSURL bookmarkDataWithOptions:...]` from constructing a path-based bookmark. `hotd0g` bypasses this constraint using `com.apple.FileProvider.LocalStorage`:

1. **Inode Sweep via `SYS_fsgetpath` (`557`):** Using `statfs("/private/var/mobile", &sfs)` to obtain the volume's `fsid_t`, the PoC sweeps APFS inode numbers with `syscall(SYS_fsgetpath, buf, len, &fsid, objid)`. The kernel returns the real filesystem path for each valid inode, building an in-memory `path -> inode` map even for directories invisible to `lstat()`.
2. **`fid=<inode>` Resolution:** The attacker forges the `fp:/` identifier with `<provider>` set to `com.apple.FileProvider.LocalStorage` and `<item>` set to `fid=<inode>`. `LocalStorage` resolves the inode directly and `siriactionsd` returns a writable sandbox extension for `/private/var/mobile/Library` and its subdirectories.

---

## 3. Architectural Visuals

![hotd0g iOS Sandbox Escape Architecture](assets/Apple-iOS-Hotd0g-Sandbox-Escape-Dec-2026.svg)

The sequence diagram below traces the exact XPC and FileProvider interaction between a locally executing sandboxed app, `siriactionsd`, and the target FileProviders.

```mermaid
sequenceDiagram
    participant App as "Sandboxed App (Attacker)"
    participant XPC as "siriactionsd (VoiceShortcuts XPC)"
    participant FP as "PhotosFileProvider / LocalStorage"
    participant Kernel as "iOS MAC Sandbox"

    App->>App: "Obtain valid fp:/ carrier bookmark (real HMAC blob)"
    App->>App: "Rewrite provider & item (../../../../ or fid=inode)"
    App->>XPC: "resolveBookmarkData:forgedBM completion:"
    Note over XPC: "Missing allowFileBookmarksAccess check"
    Note over XPC: "Skips fp:/ HMAC verification"
    XPC->>FP: "Resolve rewritten fp:/ identifier"
    FP-->>XPC: "Resolved target NSURL (/var/mobile/Containers or Library)"
    XPC->>Kernel: "FPSandboxingURLWrapper mints scope extension"
    XPC-->>App: "Return FPSandboxingURLWrapper (scope token)"
    App->>Kernel: "Consume sandbox extension token"
    Kernel-->>App: "Read/write access to mobile-owned target root"
```

---

## 4. Technical Artifacts & PoC Mechanics

The vulnerability in `VCVoiceShortcutManagerAccessWrapper` becomes immediately clear when comparing the two bookmark-resolution methods documented in `lostfnm/hotd0g`.

### Vulnerable vs. Gated XPC Methods (`siriactionsd`)

```objc
// VULNERABLE: Missing VCAccessSpecifier check and accepts caller bookmarkData
- (void)resolveBookmarkData:(NSData *)bookmarkData
                 completion:(void (^)(FPSandboxingURLWrapper *, NSError *))completion
{
    NSError *error = nil;
    BOOL stale = NO;
    NSURL *url = [NSURL URLByResolvingBookmarkData:bookmarkData
                                           options:0
                                     relativeToURL:nil
                               bookmarkDataIsStale:&stale
                                             error:&error];
    if (!url) { completion(nil, error); return; }

    [url startAccessingSecurityScopedResource];
    NSFileCoordinator *coordinator = [NSFileCoordinator new];
    [coordinator coordinateReadingItemAtURL:url options:0 error:&error byAccessor:^(NSURL *u) {
        BOOL writable = [u wf_fileIsWritable];
        FPSandboxingURLWrapper *wrapper =
            [FPSandboxingURLWrapper wrapperWithURL:u readonly:!writable error:&error];
        completion(wrapper, error);
    }];
}

// PROPERLY GATED SIBLING: Checks allowFileBookmarksAccess and loads from WFDatabase
- (void)resolveFilePath:(NSString *)path
             workflowID:(NSString *)workflowID
             completion:(void (^)(FPSandboxingURLWrapper *, NSError *))completion
{
    if (![self.accessSpecifier allowFileBookmarksAccess]) {
        completion(nil, [NSError vc_voiceShortcutErrorWithCode:1011 reason:@"Access was denied"]);
        return;
    }
    // ... looks up trusted bookmark in WFDatabase by workflowID before resolving
}
```

### Inode Discovery via `SYS_fsgetpath` (`Hotd0gShim.m`)

To target paths under `/private/var/mobile/Library` that a sandboxed app cannot `lstat()`, `Hotd0gShim.m` resolves APFS object IDs to paths using syscall `557` and then passes `fid=<inode>` to `com.apple.FileProvider.LocalStorage`:

```c
#include <sys/syscall.h>
#include <sys/mount.h>

#ifndef SYS_fsgetpath
#define SYS_fsgetpath 557
#endif

static long FsGetPath(char *buf, size_t len, fsid_t fsid, uint64_t objid) {
    return syscall(SYS_fsgetpath, buf, len, &fsid, objid);
}
```

---

## 5. Impact, Threat Model Boundaries, and Misconceptions

`hotd0g` is a **local sandbox escape**, not a remote exploit or kernel jailbreak. Understanding its exact privilege boundary is essential for assessing risk.

### What `hotd0g` Can and Cannot Access

* **Accessible (`mobile`-owned roots):** Read and write access to `/private/var/mobile/Containers`, `/private/var/mobile/Media`, and `/private/var/mobile/Library`. This exposes third-party app documents, SQLite databases, preference plists, cached tokens stored on disk outside Keychain, and user media.
* **Inaccessible (Still Protected):**
  * **iOS Keychain:** Managed by `securityd` with hardware-backed encryption and entitlement-scoped access groups; passwords, passkeys, and Keychain-stored OAuth/refresh tokens cannot be read.
  * **TCC Database & Live Health Data:** Protected by separate daemon entitlements and kernel/SIP-style restrictions.
  * **Root / Kernel Execution:** `siriactionsd` runs as `mobile`, not `root`, and no kernel memory corruption is involved.

### Common Claims vs. Technical Realities

| Common Claim | Technical Reality |
|---|---|
| *"Any website or iMessage can silently hack your iPhone."* | **False.** `hotd0g` is not a remote or zero-click exploit. A malicious app must already be installed and executing locally on the device. |
| *"It gives attackers full root access or a jailbreak."* | **False.** The escape operates strictly within `mobile`-owned FileProvider/sandbox grants; it does not elevate to `root` or bypass kernel code signing. |
| *"All passwords and Apple Health records are exposed."* | **False.** Both the researcher's documentation and independent verification confirm Keychain, TCC privacy databases, and live Health data remain blocked. |
| *"App Store apps are completely immune."* | **Nuanced.** App Store review blocks obvious XPC abuse and private syscall (`SYS_fsgetpath`) usage during static/dynamic review, but sideloaded IPAs, enterprise-signed apps, or heavily obfuscated local binaries can exploit the unpatched daemon directly. |

---

## 6. Defensive Posture & Verification Checklist

Because no official Apple patch is available as of 16 December 2026, mitigation relies on reducing local untrusted code execution and hardening app-level data storage.

### For iOS Users and Enterprise MDM Teams
* **Avoid untrusted sideloading and unknown enterprise profiles:** Because `hotd0g` requires local app execution, restrict installations to trusted App Store developers and audited internal enterprise IPAs.
* **Enable Lockdown Mode (high-risk targets):** While Lockdown Mode primarily hardens remote attack surfaces (WebKit, Messages, USB), minimizing third-party app footprint and disabling untrusted developer/configuration profiles closes the local delivery vector.
* **Monitor Apple Security Releases:** Watch for an upcoming iOS 27.3+ / 27.x security update addressing `siriactionsd` (`VoiceShortcuts`) and `PhotosFileProvider`.

### For iOS App Developers
* **Never store secrets in `Documents/` or `Library/`:** Any API key, session token, or PII written as plaintext to `/private/var/mobile/Containers/Data/Application/...` or `Library/Preferences` is readable if a co-resident app escapes its sandbox.
* **Use iOS Keychain Services:** Store all credentials and cryptographic keys in the Keychain with `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` (or `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`).
* **Encrypt sensitive local databases:** If an app caches sensitive user records in SQLite or Core Data, encrypt the database with a key stored in the Keychain (e.g., SQLCipher) rather than relying solely on iOS filesystem isolation.

---

## 7. Timeline and Disclosure Context

| Date | Milestone |
|---|---|
| **24 July 2026** | Simon Münch (`lostfnm`) discovers the `siriactionsd` / `PhotosFileProvider` sandbox escape (file headers in `Hotd0gShim.h` are dated `7/24/26`) and reports it to Apple. |
| **July – Nov 2026** | Nearly five months (~140 days) pass without a released patch; according to the researcher, a tentative Fall 2026 fix estimate disappeared from the report status. |
| **11 December 2026** | Münch publishes `lostfnm/hotd0g` on GitHub (commit `7419636`), forfeiting Apple Security Bounty eligibility after concluding that at least two other parties already possessed the exploit. |
| **15–16 December 2026** | Disclosure reaches top of Hacker News (`#50906571`, 1,900+ points) and tech press; independent developers verify the exploit across iOS 16–18 and up to iOS 27.3 RC. No Apple patch or CVE assigned yet. |

---

## Primary Sources & References

1. [GitHub: lostfnm/hotd0g](https://github.com/lostfnm/hotd0g) — Official disclosure repository by Simon Münch containing the technical writeup (`README.md`), `Hotd0gShim.h`, and Objective-C PoC (`Hotd0gShim.m`).
2. [Hacker News: Item #50906571](https://news.ycombinator.com/item?id=50906571) — Community discussion ("Researcher releases iOS zero-day after no response from Apple") with engineering commentary on `siriactionsd`, `fsgetpath`, and Apple Security Bounty incentives.
3. [CyberInsider: Unpatched iOS "hotd0g" Zero-Day Enables Cross-App Sandbox Escape](https://cyberinsider.com/) — Technical summary of affected versions (iOS 15.0–27.3 RC), `siriactionsd` / `PhotosFileProvider` mechanics, and Keychain/TCC boundaries.
4. [AppleInsider: Security researcher drops unpatched iOS "hotd0g" zero-day](https://appleinsider.com/) — Coverage of the 24 July 2026 report timeline, independent verification by Christoph Kolbicz, and Apple's lack of public comment as of mid-December 2026.

## Source Context

| Source | Type | Verification Scope |
|---|---|---|
| `lostfnm/hotd0g` (`README.md`, `Hotd0gShim.h`, `Hotd0gShim.m`) | Primary PoC & disclosure | Directly inspected XPC service names, `VCVoiceShortcutManagerXPCInterface` methods, `fp:/` format, `PhotosFileProvider` traversal, and `SYS_fsgetpath` (`557`) implementation. |
| Hacker News `#50906571` & security reporting (Dec 2026) | Secondary reporting & community verification | Corroborated disclosure dates (24 July / 11 December 2026), independent iOS 16–27.3 RC confirmations, and absence of an official Apple patch/CVE as of 16 December 2026. |

---

**Related:**
- [AWS-Firecracker-MicroVM-Escape-Vulnerabilities-Nov-2026](AWS-Firecracker-MicroVM-Escape-Vulnerabilities-Nov-2026.md) — Contrasts guest-to-host sandbox/microVM boundary escapes in cloud hypervisors with local OS sandbox escapes.
- [Local-AI-And-Agent-Security-Threat-Model-Nov-2026](Local-AI-And-Agent-Security-Threat-Model-Nov-2026.md) — Explores local privilege boundaries and why application-layer sandboxing matters when untrusted code runs on-device.
- [Cursor-Claude-Code-Extension-Supply-Chain-Attack-Nov-2026](Cursor-Claude-Code-Extension-Supply-Chain-Attack-Nov-2026.md) — Examines how unsandboxed vs. weakly sandboxed local extension runtimes expose co-resident developer credentials.
- [PHP2Shell-Exploit-Debate-Threat-Models-And-Patch-Status-Oct-2026](PHP2Shell-Exploit-Debate-Threat-Models-And-Patch-Status-Oct-2026.md) — Clarifies threat-model boundaries between local execution prerequisites and remote zero-click exploitation.
