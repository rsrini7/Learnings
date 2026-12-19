# PHP December 2026 Critical CVEs: mod_php Use-After-Free and Locale Shell Escaping Bypass

Daily learning · December 19, 2026 · Security advisory review  
*By Srinivasan Ragothaman ([@rsrini7](https://github.com/rsrini7))*

> **Core idea:** On December 17, 2026, the PHP project patched 15 vulnerabilities across PHP `8.2.37`, `8.3.38`, `8.4.29`, `8.5.14`, and `8.6.1`, including critical CVSS 9.2 flaws in Apache `mod_php` (`CVE-2026-151113`, `CVE-2026-150630`) and multibyte locale shell escaping (`CVE-2026-128988`). While the `mod_php` bugs echo PHP2Shell's interrupted-lifetime use-after-free pattern, all three require non-default setups—unlike PHP2Shell's default-runtime exposure or deterministic, memory-free code injection like NemesIIS. [PHP 2026 News Archive](https://www.php.net/archive/2026.php), [GHSA-6mvj-rw88-vq2q](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q), [GHSA-q3c8-9r63-7m6r](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r), [GHSA-8w5p-3fr7-83xp](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp).

![PHP Dec 17, 2026 Critical CVEs: mod_php UAFs & Locale Shell Bypass](assets/PHP-ModPHP-UAF-And-Locale-Shell-Bypass-Dec-2026.svg)

---

## 1. Foundations: Why Non-Default Prerequisites Separate This Batch from PHP2Shell

Following the October 2026 [PHP2Shell](PHP2Shell-History-UAF-And-ASLR-Oct-2026.md) disclosures (`CVE-2026-109618` and `CVE-2026-109619`), security researchers audited PHP's request lifecycle, subrequest handling, and C-level string parsers for similar lifetime and state-desynchronization flaws. On December 17, 2026, the PHP Group released patched builds across all active branches (`8.2.37`, `8.3.38`, `8.4.29`, `8.5.14`, and `8.6.1`).

The headline distinction between October's PHP2Shell and December's three flagship CVEs is **attack surface by default**:
- **PHP2Shell (Oct 2026)** resided in core `ZendMM` and session-upload/executor teardown paths enabled in standard, default PHP installations.
- **December 2026's `mod_php` and locale CVEs** carry **CVSS v4.0 9.2 (Critical)** scores because they can yield unauthenticated Remote Code Execution (RCE) when triggered, but they only activate under specific SAPI, Apache configuration, or legacy character-set conditions.

### Essential Terms

| Term | Meaning in this release |
|---|---|
| **`apache2handler` (`mod_php`)** | PHP's in-process Apache HTTP Server SAPI, where PHP runs directly inside Apache worker threads/processes and shares Apache's subrequest lifecycle. |
| **PHP-FPM / PHP-CGI** | Out-of-process FastCGI/CGI SAPIs where the web server proxies requests over a socket; **unaffected** by `CVE-2026-151113` and `CVE-2026-150630`. |
| **Apache Subrequest** | An internal request spawned by Apache within the same worker to serve an `ErrorDocument`, Server-Side Include (SSI), or PHP `virtual()` call. |
| **Use-After-Free (UAF)** | Memory corruption where a parent request continues reading or writing pointers whose backing `ZendMM`/request allocation was already freed by a subrequest. |
| **`LC_CTYPE` / Trail Byte** | The locale category governing multibyte character boundaries. In legacy double-byte encodings (`GBK`, `GB18030`, `Big5`, `Shift_JIS`), the second byte of a character can fall in the ASCII range (`0x40`–`0xFE`), colliding with shell metacharacters or backslashes. |
| **AddressSanitizer (ASan)** | LLVM/GCC runtime memory instrumentation (`-fsanitize=address`) that immediately aborts on UAF or out-of-bounds access, surfacing silent heap corruption during testing. |

### December 17, 2026 Critical CVEs at a Glance

| CVE | GHSA | Component | CVSS v4.0 | Prerequisite / Scope |
|---|---|---|---|---|
| **CVE-2026-151113** | `GHSA-6mvj-rw88-vq2q` | `sapi/apache2handler` | 9.2 | `mod_php` + internal redirect (e.g., PHP-backed `ErrorDocument 400`). PHP-FPM/CGI unaffected. |
| **CVE-2026-150630** | `GHSA-q3c8-9r63-7m6r` | `sapi/apache2handler` | 9.2 | `mod_php` + `virtual()` or SSI include aborted by fatal error, timeout, or client disconnect. |
| **CVE-2026-128988** | `GHSA-8w5p-3fr7-83xp` | `ext/standard` | 9.2 | Legacy double-byte locale (`GBK`, `GB18030`, `Big5`, `Shift_JIS`) + `escapeshellcmd()` / `escapeshellarg()` / `mail()` 5th arg. `C` and `UTF-8` unaffected. |
| **CVE-2026-151070** | — | `ext/mysqlnd` | Critical | `gb18030` charset in `mysqli_real_escape_string()`, `PDO::quote()`, or emulated prepares (SQL injection). |
| **CVE-2026-150691** | — | `ext/opcache` (JIT) | Critical | OPcache JIT enabled; abrupt compilation termination leaves stale shared-memory pointers. |

---

## 2. Deep Technical Mechanism

### A. `CVE-2026-151113`: `mod_php` Internal Redirect Use-After-Free

Under `sapi/apache2handler` (`mod_php`), PHP binds its request globals and memory state to the active Apache `request_rec` inside the worker. When an HTTP client sends a **chunked multipart `POST` request with malformed framing** to any PHP endpoint, PHP begins reading the request body in `read_standard_form_data()` while still inside the parent request's lifecycle.

If Apache rejects the malformed framing and is configured with a **PHP-backed `ErrorDocument 400`** (or another internal redirect such as a PHP-backed `ErrorDocument 500` triggered by the application), Apache spawns an internal subrequest on the **same worker thread** to execute `error.php`. Because `apache2handler` shares per-thread/per-worker PHP request teardown state, shutting down the `error.php` subrequest prematurely frees memory and request structures that the outer parent request still holds pointers to. When control returns to the outer request, it resumes execution against freed memory—triggering a UAF that crashes the worker under ASan (or in production, can be groomed into arbitrary code execution).

```mermaid
sequenceDiagram
    participant C as Attacker Client
    participant A as Apache Worker (mod_php)
    participant P1 as Parent PHP Request
    participant P2 as Subrequest (ErrorDocument 400)

    C->>A: Malformed chunked multipart POST
    A->>P1: Start PHP request and call read_standard_form_data()
    P1-->>A: Framing error triggers Apache 400 redirect
    A->>P2: Spawn internal subrequest to error.php
    P2->>P2: Execute error.php and run PHP request shutdown
    Note over P1,P2: Subrequest shutdown frees shared request state
    P2-->>A: Return control to parent request
    A->>P1: Resume outer request on freed pointers (UAF)
```

### B. `CVE-2026-150630`: `mod_php` `virtual()` and SSI Abort Memory Corruption

PHP's `virtual()` function (available only in `mod_php`) and Apache Server-Side Includes (SSI) allow a parent PHP script (`index.php`) to invoke a secondary URI (`fatal.php`) as an internal Apache subrequest.

If the included subrequest is **aborted mid-execution**—via a PHP fatal error, an exceeded `max_execution_time`, or a client closing the TCP connection (unless `ignore_user_abort` is enabled)—the subrequest's teardown frees shared variables and invalidates the Zend VM stack frame. However, `apache2handler` does not halt the parent script. Control returns to `index.php`, which continues executing opcodes (such as `zval` refcount checks or string operations on variables allocated before `virtual()`) against freed heap allocations or out-of-bounds stack slots. Under ASan, this immediately aborts on a heap UAF; without ASan, an attacker who can control data in `index.php` and trigger an abort in the `virtual()` target can leak process memory or achieve RCE.

### C. `CVE-2026-128988`: Multibyte Locale Shell Escaping Bypass

Unlike the two `mod_php` UAFs, `CVE-2026-128988` is a **pure logic/parser desynchronization bug** with zero memory corruption required:

1. **PHP's assumption:** `escapeshellcmd()`, `escapeshellarg()`, and the 5th parameter of `mail()` (which passes flags to `sendmail` via a shell) consult the current `LC_CTYPE` locale (set via `setlocale()`, inherited from the environment, or active via a Windows double-byte ANSI code page). When PHP encounters a lead byte of a multibyte character, it copies the lead byte and trail byte together as a single opaque character without inspecting the trail byte for shell metacharacters (`|`, `` ` ``, `$()`, `'`, `"`).
2. **The desync:** In legacy charsets such as `GBK`, `GB18030`, `Big5`, or `Shift_JIS`, valid trail bytes overlap with ASCII (`0x40`–`0xFE`). If the underlying `/bin/sh` (e.g., `dash` on Debian/Ubuntu, or a shell running under a mismatched `C`/`UTF-8` locale) parses the command string byte-by-byte as ASCII/UTF-8 rather than the legacy double-byte locale, the unescaped trail byte is interpreted as a live shell operator or closing quote.
3. **The result:** An attacker supplies a two-byte sequence `[0x81..0xFE][shell metacharacter]` to a PHP endpoint that passes user input through `escapeshellarg()` or `escapeshellcmd()`. PHP passes the payload through untouched, and `/bin/sh` executes the injected command directly.

```mermaid
flowchart LR
    A["Attacker Input: 0x81 + '|' + 'id'"] --> B["PHP escapeshellcmd() under LC_CTYPE=zh_CN.GBK"]
    B --> C["Treats 0x81 + '|' as 1 multibyte char; skips escaping"]
    C --> D["/bin/sh (ASCII/UTF-8 or mismatched locale)"]
    D --> E["Parses '|' as pipe operator -> OS Command Injection"]
```

---

## 3. Comparative Risk: PHP2Shell vs. Dec 2026 Batch vs. NemesIIS

Comparing these three waves clarifies why **exploitability** and **default exposure** matter more than raw CVSS scores alone:

| Dimension | PHP2Shell (Oct 2026: `109618` / `109619`) | Dec 17, 2026 `mod_php` UAFs (`151113` / `150630`) | Dec 17, 2026 Locale Bypass (`128988`) | NemesIIS (`CVE-2026-142748`, Dec 2026) |
|---|---|---|---|---|
| **Bug Class** | Temporal UAF (`ZendMM` / `longjmp()` OOM & stale worker state) | Temporal UAF (`apache2handler` subrequest teardown) | Parser / charset desync (OS command injection) | Deterministic code injection (`ASP.NET` `CodeDom`) |
| **Default Config Vulnerable?** | **Yes** (core runtime + persistent workers) | **No** (`mod_php` + `ErrorDocument` or `virtual()`/SSI) | **No** (legacy double-byte `LC_CTYPE` + shell sink) | **Yes** (exposed vulnerable IIS/ASP.NET handler) |
| **Heap Grooming / ASLR Needed?** | **Yes** — depends on SAPI, PHP build, and `libc.so.6` heap layout | **Yes** — depends on Apache MPM, `mod_php`, and `libc.so.6` | **No** — zero memory corruption | **No** — zero memory corruption |
| **Remote Reliability** | Low-to-medium in heterogeneous production | Low without exact target heap fingerprinting | **High** once prerequisites are met | **High** (deterministic execution) |

> **Key engineering takeaway:** Heap-based UAFs in C runtimes (`PHP2Shell`, `CVE-2026-151113`, `CVE-2026-150630`) are sensitive to the exact allocator and binary layout (`nginx` vs. `Apache`, PHP version, and `libc.so.6`). By contrast, logic-level injection flaws like `CVE-2026-128988` (when prerequisites hold) and `NemesIIS` require **zero knowledge of target memory layout** to achieve reliable RCE.

---

## 4. Production Hardening & Safe Code Recipes

### 1. Eliminating `CVE-2026-128988` at the Application Layer (`proc_open` Array Form)

Never rely on `escapeshellcmd()`, `escapeshellarg()`, or `/bin/sh` string concatenation when invoking external binaries. Since PHP 7.4+, `proc_open()` accepts an **array** for `$command` and bypasses `/bin/sh` entirely via `execve()`, making shell-metacharacter and locale-desync injection impossible:

```php
<?php
declare(strict_types=1);

/**
 * Safe subprocess invocation that bypasses /bin/sh (immune to CVE-2026-128988).
 *
 * @param list<string> $argv Executable path followed by raw arguments.
 * @return array{exitCode: int, stdout: string, stderr: string}
 */
function runCommandSafely(array $argv): array
{
    $descriptors = [
        0 => ['pipe', 'r'],
        1 => ['pipe', 'w'],
        2 => ['pipe', 'w'],
    ];

    $process = proc_open($argv, $descriptors, $pipes, null, ['LC_ALL' => 'C.UTF-8']);
    if (!is_resource($process)) {
        throw new RuntimeException('Failed to spawn subprocess');
    }

    fclose($pipes[0]);
    $stdout = stream_get_contents($pipes[1]) ?: '';
    $stderr = stream_get_contents($pipes[2]) ?: '';
    fclose($pipes[1]);
    fclose($pipes[2]);

    $exitCode = proc_close($process);
    return ['exitCode' => $exitCode, 'stdout' => $stdout, 'stderr' => $stderr];
}
```

### 2. Mitigating `mod_php` Exposure (`CVE-2026-151113` / `CVE-2026-150630`)

If upgrading immediately is blocked, eliminate the `apache2handler` subrequest attack surface:
1. **Migrate from `mod_php` to `PHP-FPM`:** `PHP-FPM` isolates PHP in a separate FastCGI process pool and does not share Apache's internal `request_rec` or support `virtual()`.
2. **Serve static error documents:** Replace PHP-backed `ErrorDocument 400` / `500` handlers in Apache config with static HTML files:
   ```apache
   # Vulnerable if pointing to /error.php under mod_php:
   # ErrorDocument 400 /error.php

   # Safe static fallback:
   ErrorDocument 400 /errors/400.html
   ErrorDocument 500 /errors/500.html
   ```
3. **Disable `virtual()`** in `php.ini` if legacy code does not require it:
   ```ini
   disable_functions = virtual
   ```

---

## 5. Common Claims vs. Technical Realities

| Common Claim | Technical Reality |
|---|---|
| *"Every PHP server on the internet is remotely exploitable by the Dec 17 CVEs."* | **False.** `CVE-2026-151113` and `CVE-2026-150630` affect **only `mod_php` (`apache2handler`)**; `PHP-FPM` and `PHP-CGI` are unaffected. `CVE-2026-128988` affects **only legacy double-byte locales** (`GBK`, `GB18030`, `Big5`, `Shift_JIS`), not `C` or `UTF-8`. |
| *"If a PoC doesn't crash a stock PHP build, the UAF isn't real."* | **False.** UAFs frequently corrupt heap metadata or read stale data without immediately segfaulting. Compiling PHP with **AddressSanitizer** (`CFLAGS="-fsanitize=address -g"`) catches the invalid access deterministically on the exact freed `zval`/request pointer. |
| *"PHP2Shell was easier to exploit in the wild than `CVE-2026-128988`."* | **Nuanced.** PHP2Shell had far wider *exposure* (default runtime), but exploiting a UAF remotely requires heap shaping tailored to the target's SAPI and `libc.so.6`. `CVE-2026-128988` has narrow exposure, but when present, it yields direct OS command injection without memory corruption. |

---

## 6. Practical Verification Checklist

Run these checks on production hosts and CI containers to verify exposure and patch status:

```bash
# 1. Verify patched PHP version (>= 8.2.37, 8.3.38, 8.4.29, 8.5.14, or 8.6.1)
php -v

# 2. Check if Apache is running mod_php (php_module) vs. proxy_fcgi (PHP-FPM)
apache2ctl -M 2>/dev/null | grep -E 'php|proxy_fcgi'

# 3. Check system and PHP runtime locales for legacy double-byte charsets
locale
php -r 'echo setlocale(LC_CTYPE, "0"), PHP_EOL;'

# 4. Audit codebase for virtual(), escapeshellcmd(), escapeshellarg(), and 5-arg mail()
rg -n '\b(virtual|escapeshellcmd|escapeshellarg)\s*\(' /var/www/
```

**ASan Verification Note:** When reproducing `mod_php` UAFs locally in a lab, build PHP with `--enable-debug` and `CFLAGS="-fsanitize=address -fno-omit-frame-pointer"`. Remember that ASan adds ~2x–3x runtime overhead and is strictly for staging/fuzzing, never production.

---

## 7. Timeline and Current State

| Date (2026) | Milestone | Significance |
|---|---|---|
| **Oct 21** | PHP2Shell (`CVE-2026-109618`, `109619`) disclosed | Default-runtime `ZendMM` / `longjmp()` OOM and stale worker UAFs spark industry-wide audit of PHP's C runtime. |
| **Nov 19** | PHP `8.5.13`, `8.4.28`, `8.3.37`, `8.2.36` released | Patches 17 follow-up advisories, including PHP-FPM request smuggling (`CVE-2026-129289`). |
| **Dec 17** | PHP `8.6.1`, `8.5.14`, `8.4.29`, `8.3.38`, `8.2.37` released | Patches 15 vulnerabilities, including `CVE-2026-151113`, `CVE-2026-150630`, `CVE-2026-128988`, `CVE-2026-151070`, and `CVE-2026-150691`. |
| **Dec 31** | PHP 8.2 End-of-Life (EOL) | `8.2.37` is scheduled as the final upstream security release for the 8.2 branch. |

---

## 8. Primary Sources & References

1. [PHP: 2026 News Archive (Dec 17 Security Releases)](https://www.php.net/archive/2026.php) — Official release announcement for PHP `8.2.37`, `8.3.38`, `8.4.29`, `8.5.14`, and `8.6.1`.
2. [GitHub Security Advisory: GHSA-6mvj-rw88-vq2q (CVE-2026-151113)](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q) — Upstream `php-src` advisory for `mod_php` internal redirect UAF (`ErrorDocument 400`).
3. [GitHub Security Advisory: GHSA-q3c8-9r63-7m6r (CVE-2026-150630)](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r) — Upstream `php-src` advisory for `mod_php` `virtual()` / SSI abort memory corruption.
4. [GitHub Security Advisory: GHSA-8w5p-3fr7-83xp (CVE-2026-128988)](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) — Upstream `php-src` advisory for legacy multibyte locale shell escaping bypass.
5. [CVE Program JSON Records (CVE-2026-151113, CVE-2026-150630, CVE-2026-128988)](https://cveawg.mitre.org/api/cve/CVE-2026-151113) — Authoritative CNA descriptions, CVSS v4.0 vectors (`9.2`), and researcher credits.

## Source Context

Preliminary context was taken from [Low Level: PHP situation just got worse (sort of)](https://www.youtube.com/watch?v=DlWI9qUow4c) (Dec 18, 2026), which demonstrated ASan reproductions of the `mod_php` UAFs and contrasted their non-default prerequisites with PHP2Shell and NemesIIS. All CVE identifiers, CVSS v4.0 vectors, affected version ranges, and technical root causes were independently verified against the primary `php.net`, `php/php-src` GHSA, and CVE CNA records listed above.

---

**Related:**
- [PHP2Shell: History, UAF and ASLR](PHP2Shell-History-UAF-And-ASLR-Oct-2026.md) — Compare the October 2026 default-runtime `ZendMM` / `longjmp()` UAFs (`CVE-2026-109618`, `CVE-2026-109619`) with December's `mod_php`-scoped bugs.
- [PHP2Shell Exploit Debate: Threat Models and Patch Status](PHP2Shell-Exploit-Debate-Threat-Models-And-Patch-Status-Oct-2026.md) — Understand why ASan crashes in local harnesses must be separated from remote HTTP-reachable threat models.
- [PHP2Shell and the Steal My Bitcoin Challenge](PHP2Shell-Steal-My-Bitcoin-Challenge-Oct-2026.md) — See how `php -S` vs. `PHP-FPM` worker lifecycles determine whether heap corruption can be weaponized.
- [NemesIIS: ASP.NET Dynamic Compilation RCE (CVE-2026-142748)](NemesIIS-ASPNET-Compilation-RCE-CVE-2026-142748-Dec-2026.md) — Contrast heap-dependent UAF exploitation with deterministic, memory-free `CodeDom` code injection.
