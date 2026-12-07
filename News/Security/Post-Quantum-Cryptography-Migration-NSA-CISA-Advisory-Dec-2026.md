# Post-Quantum Cryptography Migration: NSA/CISA Advisories, CNSA 2.0, and Hybrid Deployment

Daily learning · December 5, 2026 (Updated December 7, 2026)
*By Srinivasan Ragothaman ([@rsrini7](https://github.com/rsrini7))*

> **Core idea:** On December 2, 2026, the NSA, CISA, and ONCD urged operators to accelerate their transition to Post-Quantum Cryptography (PQC)—followed by a joint industry statement, Cloudflare pulling its full PQC target forward from 2029 to 2027, an OpenAI/Anthropic December 5 cryptography disclosure pulling internal migration to H1 2027, and Google Chrome announcing it will distrust ECDSA P-256 CA keys starting March 15, 2027 (Chrome 164+). While recent AI-assisted cryptanalysis poses no immediate operational break of deployed encryption, the **Harvest Now, Decrypt Later (HNDL)** threat makes immediate deployment of hybrid key exchanges (`X25519MLKEM768` in TLS 1.3 and `mlkem768x25519-sha256` in OpenSSH) and CA chain audits essential.

![Post-Quantum Cryptography Migration Architecture and CNSA 2.0 Roadmap](assets/Post-Quantum-Cryptography-Migration-CNSA-2026.svg)

---

## 1. Foundations: Why the December 2026 PQC Push Happened

In late November 2026, Anthropic published four theoretical mathematics papers demonstrating how frontier AI models could discover new asymptotic quantum algorithms for structured lattices. Although independent cryptographers (such as CIRG) confirmed those results carry "galactic" resource costs and leave deployed NIST PQC standards secure today, the announcement underscored a broader strategic reality: **AI-accelerated cryptanalysis is shrinking security margins faster than historical timelines assumed**.

In response, U.S. government agencies and major technology providers issued coordinated guidance in early December 2026:

| Party / Entity | Role in the December 2026 PQC Acceleration |
|---|---|
| **NSA / CISA / ONCD** | Issued a December 2, 2026 joint statement and advisory urging National Security System (NSS) operators and critical infrastructure owners to accelerate migration to PQC and **CNSA 2.0** rather than treating it as a post-2030 task. |
| **Big Tech Joint Coalition** | Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle issued a unified statement backing U.S. government guidance and committing to rapid, crypto-agile rollout of NIST PQC standards. |
| **Cloudflare** | Launched *Project Quantum Leap* on December 3, 2026, pulling its target for full post-quantum support across all products forward by two years—from 2029 to **2027**—noting that ~73% of browser-generated traffic on its edge already uses PQ key exchange. |
| **OpenAI & Anthropic** | Issued a December 5, 2026 joint statement disclosing that unreleased frontier models had independently uncovered pre-existing mathematical weaknesses in certain classical internet cryptography (leaving NIST PQC standards unaffected) and pulling internal PQC migration forward to **H1 2027**. |
| **Google Chrome** | Announced that starting **March 15, 2027** (00:00:00 UTC, targeting **Chrome 164+**), Chrome will stop trusting TLS server certificate chains if any Certificate Authority (CA) certificate in the chain uses an **ECDSA P-256 (`secp256r1`)** key. |
| **NIST** | Standards body behind **FIPS 203** (`ML-KEM`), **FIPS 204** (`ML-DSA`), and **FIPS 205** (`SLH-DSA`), which remain the foundational targets for commercial and government migration. |

### Essential Terminology

| Term | Plain-Language Meaning |
|---|---|
| **Harvest Now, Decrypt Later (HNDL)** | An active interception strategy where adversaries record and store encrypted network traffic today with the expectation that a future Cryptographically Relevant Quantum Computer (CRQC) will retroactively decrypt it. |
| **CRQC** | Cryptographically Relevant Quantum Computer—a fault-tolerant quantum computer large enough to run Shor's algorithm against RSA-2048 or ECC (P-256 / X25519). |
| **CNSA 2.0** | Commercial National Security Algorithm Suite 2.0—the NSA's mandatory PQC algorithm profile (`ML-KEM-1024`, `ML-DSA-87`, `AES-256`, `SHA-384/512`, `LMS`/`XMSS`) for National Security Systems, targeting full compliance by 2035. |
| **Hybrid Key Exchange** | Combining a classical key exchange (e.g., `X25519`) with a post-quantum KEM (e.g., `ML-KEM-768`) via a key derivation function (KDF) so an attacker must break **both** algorithms to recover the session key. |
| **Crypto-Agility** | Designing systems, certificates, and protocols so cryptographic algorithms and key sizes can be rotated via configuration or automated policy without rewriting application logic. |

---

## 2. Deep Technical Mechanism: HNDL, NIST Standards, and Hybrid Key Exchange

### Why HNDL Breaks Classical Forward Secrecy

Perfect Forward Secrecy (PFS) in TLS 1.3 and SSH uses ephemeral Diffie-Hellman key exchange (`ECDHE` over `X25519` or `P-256`) so that compromising a server's long-term private key later does not reveal past session keys. However, PFS **only protects against classical key compromise**.

If an adversary passively captures a TLS 1.3 handshake (`ClientHello` + `ServerHello`) and the encrypted application records today, the ephemeral public keys $g^a$ and $g^b$ (or scalar-multiplied curve points $aG$ and $bG$) are transmitted in plaintext. Once a future CRQC runs Shor's algorithm on $aG$ to recover the ephemeral private scalar $a$, it computes the shared secret $abG$, derives the HKDF traffic keys, and decrypts the archived ciphertext.

Therefore, **key establishment** (confidentiality) is the most urgent migration target, because data with a 10–30 year confidentiality shelf-life (healthcare records, defense blueprints, financial M&amp;A, source code) is already exposed to HNDL today. **Digital signatures** (authentication) are less vulnerable to HNDL—you cannot retroactively forge a past handshake—though long-lived root CAs and firmware-signing keys still require early migration.

### NIST PQC Standards vs. NSA CNSA 2.0

| Purpose | NIST Standard | Commercial Web Default | NSA CNSA 2.0 Requirement |
|---|---|---|---|
| **Key Establishment** | **FIPS 203** (`ML-KEM`) | `X25519MLKEM768` (hybrid: X25519 + ML-KEM-768) | **`ML-KEM-1024`** (256-bit quantum security level) |
| **General Digital Signatures** | **FIPS 204** (`ML-DSA`) | `ML-DSA-65` (emerging PKI / Merkle Tree Certs) | **`ML-DSA-87`** (Category 5 security level) |
| **Stateless Hash Signatures** | **FIPS 205** (`SLH-DSA`) | Conservative fallback for root CAs | `LMS` / `XMSS` (stateful hash-based for firmware/SW) |
| **Symmetric / Hashing** | `AES-256`, `SHA-384/512` | `AES-128/256-GCM`, `ChaCha20-Poly1305` | **`AES-256`**, `SHA-384` or `SHA-512` |

### How Hybrid Key Exchange Works Under the Hood

In a hybrid key exchange such as TLS 1.3 `X25519MLKEM768` (IANA codepoint `0x11EC`) or OpenSSH `mlkem768x25519-sha256`, the client and server execute both a classical ECDHE exchange and a post-quantum ML-KEM encapsulation in a single round-trip:

```mermaid
sequenceDiagram
    participant C as Client (Browser / OpenSSH)
    participant S as Server (NGINX / sshd)

    C->>C: Generate X25519 keypair (pk_c, sk_c) and ML-KEM-768 keypair (ek, dk)
    C->>S: ClientHello / KEX_INIT [pk_c (32 B) + ek (1,184 B)]
    S->>S: Compute X25519 shared secret k_ecc = ECDH(sk_s, pk_c)
    S->>S: Encapsulate ML-KEM secret (ct, k_pq) = ML-KEM.Encaps(ek)
    S->>C: ServerHello / KEX_REPLY [pk_s (32 B) + ct (1,088 B)]
    C->>C: Compute k_ecc = ECDH(sk_c, pk_s) and k_pq = ML-KEM.Decaps(dk, ct)
    C->>C: Derive session_key = KDF(k_pq || k_ecc || transcript)
    S->>S: Derive session_key = KDF(k_pq || k_ecc || transcript)
    Note over C,S: Encrypted Traffic (Confidential even if either X25519 or ML-KEM fails)
```

Notice two critical wire-level properties:
1. **Key sizes:** `X25519` public keys are 32 bytes; `ML-KEM-768` encapsulation keys (`ek`) are **1,184 bytes**, and ciphertexts (`ct`) are **1,088 bytes**.
2. **Combiner security:** Concatenating `k_pq || k_ecc` inside a collision-resistant hash/HKDF ensures that even if a future mathematical breakthrough weakens `ML-KEM`, the session remains at least as strong as `X25519` classically—and vice versa against a quantum computer.

---

## 3. Production Implementations & Configuration Recipes

Modern LTS cryptographic toolchains natively support hybrid PQC without experimental forks or external `oqsprovider` plugins.

### 3.1 OpenSSL 3.5+ (LTS) Native PQC

Released in April 2025, **OpenSSL 3.5 LTS** integrates FIPS 203 (`ML-KEM-512/768/1024`), FIPS 204 (`ML-DSA`), and FIPS 205 (`SLH-DSA`) directly into `libcrypto` and `libssl`, and advertises `X25519MLKEM768` alongside `X25519` by default in TLS 1.3.

```bash
# 1. Verify OpenSSL 3.5+ is installed
openssl version

# 2. List supported TLS key exchange groups (confirm X25519MLKEM768 is present)
openssl list -tls-groups | grep -i mlkem

# 3. Test a live TLS 1.3 endpoint for hybrid PQC negotiation
openssl s_client -connect cloudflare.com:443 -tls1_3 -groups X25519MLKEM768:X25519 </dev/null 2>/dev/null \
  | grep -E "Protocol|Cipher|Server Temp Key|Negotiated TLS1.3 group"
```

### 3.2 NGINX with `X25519MLKEM768`

When NGINX is compiled against OpenSSL 3.5+, hybrid PQC works out of the box—**unless** an existing configuration overrides `ssl_ecdh_curve` with a legacy classical-only list (e.g., `ssl_ecdh_curve X25519:prime256v1;`), which silently disables post-quantum key exchange.

```nginx
server {
    listen 443 ssl http2;
    server_name api.example.com;

    # Enforce TLS 1.3 (hybrid ML-KEM requires TLS 1.3)
    ssl_protocols TLSv1.3;

    # Explicitly prioritize X25519MLKEM768 with classical fallbacks
    # Requires NGINX built against OpenSSL 3.5+ (or BoringSSL)
    ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1:secp384r1;

    # CNSA 2.0 aligned symmetric cipher preference for TLS 1.3
    ssl_ciphers TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256;
    ssl_prefer_server_ciphers on;

    ssl_certificate     /etc/ssl/certs/api.example.com.fullchain.pem;
    ssl_certificate_key /etc/ssl/private/api.example.com.key;
}
```

### 3.3 OpenSSH 10.0+ (`mlkem768x25519-sha256`)

**OpenSSH 9.9** introduced `mlkem768x25519-sha256`, and **OpenSSH 10.0** (released April 2025) made it the default key exchange algorithm, removed legacy DSA entirely, and isolated pre-authentication into `sshd-auth`. Modern OpenSSH clients also emit a warning whenever a session falls back to classical-only KEX (`WARNING: connection is not using a post-quantum key exchange algorithm`).

```sshconfig
# /etc/ssh/sshd_config (Server-side hardening for hybrid PQC)
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com,curve25519-sha256
Ciphers aes256-gcm@openssh.com,chacha20-poly1305@openssh.com,aes128-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
HostKeyAlgorithms ssh-ed25519,rsa-sha2-512,rsa-sha2-256
```

### 3.4 Automated PQC Endpoint Readiness Probe (Python)

Organizations building a cryptographic inventory can use a lightweight probe script to audit internal TLS and SSH endpoints for hybrid PQC support without third-party dependencies:

```python
#!/usr/bin/env python3
"""Audit TLS 1.3 and SSH endpoints for hybrid PQC support using local OpenSSL/OpenSSH."""
import subprocess
import sys


def check_tls_pqc(host: str, port: int = 443) -> str:
    cmd = [
        "openssl", "s_client",
        "-connect", f"{host}:{port}",
        "-tls1_3",
        "-groups", "X25519MLKEM768",
    ]
    res = subprocess.run(cmd, input=b"", capture_output=True, timeout=8)
    out = res.stdout.decode("utf-8", errors="replace")
    for line in out.splitlines():
        if "Server Temp Key" in line or "Negotiated TLS1.3 group" in line:
            return line.strip()
    return "TLS 1.3 PQC group not negotiated (check OpenSSL >= 3.5 or server support)"


def check_ssh_pqc() -> list[str]:
    res = subprocess.run(["ssh", "-Q", "kex"], capture_output=True, text=True, timeout=5)
    return [k for k in res.stdout.splitlines() if "mlkem" in k or "sntrup" in k]


if __name__ == "__main__":
    target = sys.argv[1] if len(sys.argv) > 1 else "cloudflare.com"
    print(f"[TLS] {target}: {check_tls_pqc(target)}")
    print(f"[SSH] Local client PQC KEX support: {check_ssh_pqc()}")
```

### 3.5 Auditing Certificate Chains for Chrome's March 2027 ECDSA P-256 CA Distrust

Starting **March 15, 2027** (00:00:00 UTC, targeting **Chrome 164+**), Google Chrome will stop trusting TLS server authentication certificates chaining to the Chrome Root Store if **any Certificate Authority (CA) certificate in the chain**—root, intermediate, or cross-certificate—uses an **ECDSA P-256 (`secp256r1` / `prime256v1`)** key. Affected sites will display a full-page security warning (interstitial) to visitors. Leaf server certificates may continue using P-256 as long as every upstream CA in the chain uses stronger keys (such as **ECDSA P-384** or **RSA-3072+**, aligned with CNSA 1.0).

Operators can inspect the entire presented certificate chain for P-256 CA keys using `openssl`:

```bash
# Inspect Subject, Issuer, and Public Key Algorithm/Curve for every cert in a live chain
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null 2>/dev/null \
  | awk '/BEGIN CERTIFICATE/,/END CERTIFICATE/{ if(/BEGIN CERTIFICATE/){a++}; out="/tmp/cert_"a".pem"; print >out }' \
  && for f in /tmp/cert_*.pem; do
       echo "=== $f ==="
       openssl x509 -in "$f" -noout -subject -issuer -text | grep -E "Subject:|Issuer:|Public Key Algorithm:|ASN1 OID:|NIST CURVE:"
     done \
  && rm -f /tmp/cert_*.pem
```

If any intermediate or root CA certificate (`cert_2.pem`, `cert_3.pem`, etc.) reports `ASN1 OID: prime256v1` / `NIST CURVE: P-256`, request a re-issued certificate from your CA or CDN provider that chains exclusively through P-384 or RSA-3072+ CA keys before **March 15, 2027**.

---

## 4. Impact, Real-World Edge Cases & Gotchas

1. **`ClientHello` TCP Fragmentation & Middlebox Drops:** Because `X25519MLKEM768` adds ~1,216+ bytes of key share data, TLS 1.3 `ClientHello` messages routinely exceed the ~1,388–1,460 byte TCP MSS boundary and split across two TCP segments. Legacy enterprise firewalls and Deep Packet Inspection (DPI) appliances that assume single-packet `ClientHello` headers may drop connections (`TCP RST`) or exhibit parsing bugs.
2. **Silent Regression via Explicit Curve Lists:** Hardcoded `ssl_ecdh_curve` directives in NGINX, HAProxy, or Envoy templates written prior to 2025 will override OpenSSL 3.5+ defaults and strip `X25519MLKEM768`.
3. **Signature & Certificate Chain Bloat:** While key exchange (`ML-KEM-768`) adds ~1.2 KB once per handshake, post-quantum signatures (`ML-DSA-65` / `ML-DSA-87`) are ~2.4–4.6 KB per signature. A traditional 3-cert X.509 chain using `ML-DSA` balloons to 15–20+ KB, motivating new designs like **Merkle Tree Certificates (MTCs)** to keep certificate verification compact.
4. **CA Chain P-256 Distrust vs. Leaf Certificate Keys:** Chrome's March 15, 2027 policy targets **CA keys** (roots, intermediates, and cross-certificates), not leaf certificates. Teams that only audit their leaf certificate's key type can miss an upstream P-256 intermediate CA and still hit full-page browser interstitials in Chrome 164+.
5. **Commercial Hybrid vs. CNSA 2.0 Pure PQC:** Commercial web infrastructure favors `X25519MLKEM768` (NIST Category 3, hybrid), whereas NSA CNSA 2.0 mandates `ML-KEM-1024` (Category 5). Vendors targeting federal/NSS contracts must support `ML-KEM-1024` alongside `X25519MLKEM768`.
6. **Market Volatility vs. Cryptographic Reality:** During the early-December 2026 disclosure cycle, viral rumors and accelerated government warnings triggered a brief crypto market sell-off (with Bitcoin falling from above $61,000 to roughly $40,700–$41,000 before partially recovering), even though neither RSA-2048 nor Bitcoin's `secp256k1` curve suffered a practical classical break.

### Common Claims vs. Technical Realities

| Common Claim | Technical Reality |
|---|---|
| *"Anthropic's lattice papers broke ML-KEM and RSA."* | **False.** RSA-2048 was untouched, and Anthropic's `ModuleLWETheorem` requires a fault-tolerant quantum computer with "galactic" runtime costs far exceeding $2^{1000}$ operations on ML-KEM-512 parameters. |
| *"We can wait until 2030+ to care about PQC."* | **False for confidential data.** Adversaries can harvest classical TLS/SSH traffic today and decrypt it later once CRQCs arrive. Key exchange migration must happen now. |
| *"Enabling PQC requires replacing all X.509 certificates immediately."* | **Partially false.** Hybrid key exchange (`X25519MLKEM768`) protects session confidentiality immediately while still using existing ECDSA/RSA certificates for authentication. |
| *"Pure ML-KEM is always better than hybrid X25519+ML-KEM."* | **Nuanced.** Hybrid mode protects against *both* quantum breaks of X25519 and unforeseen classical/algebraic breaks of ML-KEM, which is why browsers and OpenSSH default to hybrid. |

---

## 5. Practical Adoption Blueprint & Verification Checklist

1. **Build a Cryptographic Bill of Materials (CBOM):** Inventory all TLS terminators, VPNs, SSH bastions, hardware security modules (HSMs), and embedded firmware-signing pipelines. Identify systems handling data with >5–10 year confidentiality requirements first.
2. **Upgrade Core Runtimes:** Standardize base container images and OS packages on **OpenSSL 3.5 LTS+** and **OpenSSH 10.0+** (or BoringSSL/Go `crypto/mlkem` in Go 1.24+).
3. **Audit Middleboxes & Firewalls Before Rollout:** Test `X25519MLKEM768` traffic through corporate NGFWs, load balancers, and IDS/IPS appliances to confirm multi-segment `ClientHello` reassembly does not trigger `TCP RST` drops.
4. **Enforce Crypto-Agility in CI/CD:** Remove hardcoded cipher/curve lists from reverse-proxy configs unless they explicitly include `X25519MLKEM768`, and add automated `openssl s_client` / `ssh -Q kex` checks to deployment pipelines.
5. **Audit TLS CA Chains Before March 15, 2027:** Verify that no root, intermediate, or cross-certificate in your public TLS chains uses an ECDSA P-256 (`prime256v1`) key, and migrate affected chains to CNSA 1.0–compliant CA keys (e.g., P-384 or RSA-3072+) ahead of Chrome 164.

---

## 6. Timeline and Current State

| Date | Milestone |
|---|---|
| **August 2024** | NIST finalizes **FIPS 203** (`ML-KEM`), **FIPS 204** (`ML-DSA`), and **FIPS 205** (`SLH-DSA`). |
| **April 2025** | **OpenSSL 3.5 LTS** (Apr 8) and **OpenSSH 10.0** (Apr 9) ship native hybrid PQC (`X25519MLKEM768` and `mlkem768x25519-sha256`) enabled by default. |
| **November 30, 2026** | Anthropic publishes four Lean 4–formalized lattice papers; CIRG Statement 1 confirms deployed ML-KEM and ML-DSA remain secure. |
| **December 2, 2026** | NSA, CISA, and ONCD issue joint advisory urging accelerated PQC migration; major tech firms (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, Oracle) release joint supporting statement. |
| **December 3, 2026** | Cloudflare launches *Project Quantum Leap*, accelerating its full-stack PQC target from 2029 to **2027**. |
| **December 5, 2026** | OpenAI and Anthropic issue a joint cryptography statement disclosing AI-discovered mathematical weaknesses in some classical internet cryptography and pulling internal PQC migration to **H1 2027**. |
| **March 15, 2027** | Google Chrome (Chrome 164+) stops trusting TLS server certificate chains that include any **ECDSA P-256** CA key (root, intermediate, or cross-certificate). |
| **2027 – 2035** | NSA **CNSA 2.0** phased enforcement: 2027 NSS acquisition cutoff, 2030 exclusive PQC for networking/signing, 2033 for OS/web/cloud, and 2035 full NSM-10 compliance. |

---

## Primary Sources & References

1. [NSA: Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems (Dec. 2, 2026)](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) — Primary NSA press release and advisory (PP-26-4956) urging immediate acceleration toward NIST PQC / CNSA 2.0 standards.
2. [OpenAI et al.: Joint Statement on Post-Quantum Cryptography (Dec. 2, 2026)](https://openai.com/index/joint-statement-post-quantum-cryptography/) — Joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle backing U.S. government PQC migration guidance.
3. [Anthropic & OpenAI: Joint Statement on Recent Advances in Cryptography (Dec. 5, 2026)](https://www.anthropic.com/news/joint-statement-cryptography) — Primary disclosure detailing AI-discovered mathematical weaknesses in classical cryptography, unaffected NIST PQC standards, and H1 2027 internal migration timelines.
4. [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final) — Official specification for `ML-KEM-512`, `ML-KEM-768`, and `ML-KEM-1024`.
5. [NIST FIPS 204: Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final) — Official specification for `ML-DSA` digital signatures.
6. [NIST FIPS 205: Stateless Hash-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/205/final) — Official specification for `SLH-DSA` hash-based signatures.
7. [CIRG Statement 1: Evaluation of Anthropic's November 2026 Lattice Cryptography Papers](https://cirg.org/statements/1/) — Independent cryptographic assessment confirming deployed ML-KEM and ML-DSA parameters remain secure.
8. [OpenSSL 3.5 ML-KEM Design Documentation (GitHub)](https://github.com/openssl/openssl/blob/master/doc/designs/ML-KEM.md) — Architectural reference for native ML-KEM and `X25519MLKEM768` support in OpenSSL 3.5 LTS.
9. [OpenSSH 10.0 Release Notes](https://www.openssh.com/txt/release-10.0) — Details the transition to `mlkem768x25519-sha256` as the default KEX, DSA removal, and `sshd-auth` isolation.
10. Google Chrome Security Team (Dec. 2026) — Policy announcement establishing the **March 15, 2027** (00:00:00 UTC, Chrome 164+) distrust of TLS server certificate chains containing ECDSA P-256 CA keys.

---

**Related:**
- [Anthropic-Lattice-Cryptography-And-RSA-Rumor-Dec-2026](Anthropic-Lattice-Cryptography-And-RSA-Rumor-Dec-2026.md) — Detailed breakdown of Anthropic's four Lean 4–formalized lattice papers and why the Nov 2026 RSA-2048 rumor was false.
- [TLS-Post-Quantum-ClientHello-Fragmentation-And-DPI-Dec-2026](TLS-Post-Quantum-ClientHello-Fragmentation-And-DPI-Dec-2026.md) — Wire-level analysis of how `X25519MLKEM768` expands TLS 1.3 `ClientHello` across TCP MSS boundaries and triggers DPI middlebox failures.
- [Quantum-Threat-to-Bitcoin-And-Elliptic-Curve-Cryptography-2026](../../QuantumComputing/Quantum-Threat-to-Bitcoin-And-Elliptic-Curve-Cryptography-2026.md) — Analysis of Shor's algorithm against elliptic curve cryptography and Bitcoin's post-quantum migration challenges.
- [EMudhra-Weak-CA-Keys-And-PKI-Trust-Oct-2026](EMudhra-Weak-CA-Keys-And-PKI-Trust-Oct-2026.md) — Examination of PKI trust anchors, certificate authority key hygiene, and why crypto-agility matters in certificate lifecycles.
- [P-Equals-BQP-Rumor-Shor-Algorithm-And-Quantum-Advantage-Dec-2026](../../QuantumComputing/P-Equals-BQP-Rumor-Shor-Algorithm-And-Quantum-Advantage-Dec-2026.md) — Examines the Dec 5 $\text{P} = \text{BQP}$ rumor, Shor's algorithm period-finding, and the Anthropic/OpenAI H1 2027 PQC acceleration.
