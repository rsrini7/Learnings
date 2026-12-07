# Post-Quantum TLS `ClientHello` Fragmentation and DPI Middlebox Failures

Daily learning · December 3, 2026
*By Srinivasan Ragothaman ([@rsrini7](https://github.com/rsrini7))*

> **Core idea:** Deploying hybrid post-quantum key exchange (`X25519MLKEM768`, IANA codepoint `0x11EC`) in TLS 1.3 adds 1,184 bytes of ML-KEM-768 encapsulation key material (1,226 bytes for a framed hybrid-only `key_share` extension, or 1,267 bytes when paired with `X25519` fallback and GREASE shares), pushing total `ClientHello` payloads across TCP MSS boundaries. In a firsthand investigation of a Turkish ISP's DPI middlebox, when BoringSSL extension shuffling placed `key_share` first, the 1,388-byte TCP segment cut landed at byte offset `+3` inside the next extension's 4-byte header—triggering an inferred length-parsing flaw that caused the middlebox to fail open. Strict enterprise firewalls may instead fail closed with `TCP RST` drops.

![Post-Quantum TLS ClientHello Segmentation and DPI Failure Modes](assets/TLS-Post-Quantum-ClientHello-Fragmentation-And-DPI-2026.svg)

---

## 1. Foundations: Why Post-Quantum Key Exchange Bloats the Handshake

To defend against **Harvest Now, Decrypt Later (HNDL)** attacks—where adversaries record encrypted TLS sessions today to decrypt them once fault-tolerant quantum computers mature—browsers (Chrome/BoringSSL, Firefox, Edge) and CDNs increasingly negotiate **hybrid post-quantum key exchange** (`X25519MLKEM768`) by default in TLS 1.3.

Unlike classical elliptic-curve Diffie-Hellman (`X25519`), whose public key is just 32 bytes, **ML-KEM-768** (standardized in NIST FIPS 203) transmits a 1,184-byte encapsulation key (`ek`). Because the TLS 1.3 `ClientHello` carries the client's `key_share` extension *before* encryption begins, the initial handshake message triples in size and frequently crosses the negotiated TCP Maximum Segment Size (MSS).

| Term | Technical Meaning |
|---|---|
| **`ClientHello`** | The first TLS 1.3 handshake message sent by the client; contains supported cipher suites and `key_share`. Without Encrypted ClientHello (ECH), the target `server_name` (SNI) is plaintext. ECH encrypts the inner target name, while an outer public-name SNI can remain visible. |
| **`X25519MLKEM768` (`0x11EC`)** | Hybrid TLS 1.3 named group combining classical 32-byte X25519 with 1,184-byte ML-KEM-768 key encapsulation (1,216 bytes of raw public key material). |
| **MTU / TCP MSS** | Maximum Transmission Unit (typically 1,500 bytes on Ethernet) and TCP Maximum Segment Size (1,460 bytes over IPv4 without options). TCP options can reduce the data carried per segment; for example, a 1,400-byte MSS with 12 bytes of options leaves 1,388 bytes of payload. |
| **TLS Extension Shuffling** | BoringSSL / Chrome behavior that randomizes the order of TLS extensions in `ClientHello` to prevent middlebox ossification on fixed extension layouts. |
| **DPI** | Deep Packet Inspection—inline network appliances (e.g., commercial ISP traffic shapers/AppLogic boxes or enterprise NGFWs) that inspect L7 protocol headers inside TCP payloads without terminating TLS. |
| **Fail-Open vs. Fail-Closed** | **Fail-open** forwards traffic when the parser encounters a split or malformed payload; **fail-closed** drops the packet or injects `TCP RST` (`ERR_CONNECTION_RESET`). |

### Intuitive Mental Model: Why a Bigger Key Splits the Handshake

If the byte-level mechanics below feel dense, three simple ideas explain the whole phenomenon:

1. **The first TLS message is an unencrypted "envelope":** Before an HTTPS connection can encrypt anything, the browser sends a `ClientHello` message containing the target hostname (`SNI`) in plaintext so the server knows which TLS certificate to present. Censors read that `SNI` field to decide whether to block the connection.
2. **Post-quantum keys are ~37× larger:** A classical `X25519` public key is only **32 bytes**, so the entire `ClientHello` (~300–500 bytes) fits comfortably inside a single ~1,400-byte TCP packet. A hybrid `ML-KEM-768` key is **1,184 bytes**, which pushes `ClientHello` past one packet's limit and forces the OS to split it across **two TCP packets**.
3. **Shuffling + a mid-header cut confuses the scanner:** Chrome randomizes the order of `ClientHello` extensions so middleboxes cannot rely on fixed offsets. Roughly 1 in 15 times, the huge `key_share` lands first and leaves **3 bytes** at the end of Packet 1 for the *next* extension's 4-byte `[type (2 B) | length (2 B)]` header. Splitting that 2-byte length field across Packet 1 and Packet 2 trips a parser bug in the DPI box, causing it to **fail open** and forward the connection instead of blocking it.

---

## 2. Deep Technical Mechanism: Byte Layout, Segmentation, and Parser Flaws

### Wire-Size Comparison: `X25519` vs. `X25519MLKEM768`

| Component | Classical `X25519` | Hybrid-Only `X25519MLKEM768` | Observed Chrome/BoringSSL `key_share` | Notes |
|---|---|---|---|---|
| **Raw key share payload** | 32 bytes | **1,216 bytes** | **1,249 bytes** | 1,184 B ML-KEM-768 + 32 B X25519 (+ 32 B X25519 fallback + 1 B GREASE in Chrome) |
| **`key_share` extension (`0x0033`)** | ~42 bytes | **1,226 bytes** | **1,267 bytes** | Hybrid-only = 4 B ext header + 2 B list len + 4 B group/len + 1,216 B key; Chrome adds fallback + GREASE entry framing |
| **Typical total `ClientHello`** | ~300–500 bytes | **~1,500+ bytes** | **~1,550–1,800+ bytes** | Can exceed TCP segment payload limits, such as 1,388–1,460 B |
| **TCP segments required** | **1 segment** | **2+ segments** | **2+ segments** | Forces TCP-level segmentation at the client OS |

### The Firsthand Bypass Mechanism: Header-Split Length-Parsing Flaw

Splitting `ClientHello` across two TCP segments is valid TCP/TLS behavior: the origin server's kernel reassembles the TCP byte stream before passing the complete `ClientHello` to the TLS stack.

In a firsthand investigation of a Turkish ISP's DPI middlebox (Superonline, blocking Cloudflare-proxied Discord connections) by [Xetera](https://xetera.dev/article/post-quantum-crypto-is-breaking-gov-censors), the bypass was **not** caused by a naive "first-packet-only" parser missing SNI. In fact, the middlebox **did wait for Segment 2** in other split cases—when another extension was shuffled ahead of `key_share` so the segment cut landed inside `key_share`'s body, or when the cut landed inside `SNI`, `supported_groups`, or `ECH`, the censor still blocked the connection.

Instead, the researcher inferred a **length-parsing flaw** when a segment split landed inside an extension's header/length fields (and also demonstrated manually forced splits at other offsets):

1. **The 1,388-byte TCP payload limit:** On the tested Cloudflare connection, the negotiated TCP MSS was **1,400 bytes**, leaving a **1,388-byte** TCP payload limit after 12 bytes of TCP options.
2. **Exact offset alignment (`118 + 1,267 = 1,385` bytes):** The `ClientHello` header plus BoringSSL's leading GREASE extension occupied **118 bytes**, and the observed `key_share` extension (containing `X25519MLKEM768`, an `X25519` fallback share, and a GREASE share) occupied **1,267 bytes**, totaling **1,385 bytes**.
3. **Splitting inside the next extension's 4-byte header:** When BoringSSL shuffled `key_share` into the **first** shuffled slot ($\frac{1}{15}$ probability), Segment 1 had **3 bytes remaining** (`1,388 - 1,385`). That placed the TCP segment boundary at byte offset `+3` inside the immediately following extension's 4-byte header (2-byte type + 1st byte of the 2-byte length in Segment 1; 2nd byte of the length in Segment 2).
4. **The ~5.24% calculation for that layout:** For **11 of the remaining 14 extensions** (excluding `SNI`, `supported_groups`, and `ECH`, which appeared to use separate/special-cased parsing), splitting at `+3` triggered the inferred length-parsing bug and caused the middlebox to fail open:

$$
\frac{1}{15} \times \frac{11}{14} = \frac{11}{210} \approx 5.24\%
$$

This 5.24% figure is a **calculation for that particular `ClientHello` layout and 1,388-byte TCP payload limit**, consistent with informal user observations of roughly 5–6% connection success without a VPN—not a universal bypass rate across all ISPs or TLS stacks.

```mermaid
sequenceDiagram
    participant C as Client (Chrome / BoringSSL)
    participant D as Inline DPI Middlebox
    participant S as Origin TLS Server

    Note over C,S: Case A - Other extension before key_share (split inside body)
    C->>D: TCP Seg 1 [118 B + Ext + partial key_share]
    C->>D: TCP Seg 2 [rest of key_share + SNI]
    D->>D: Waits for Seg 2 and parses SNI cleanly
    D-->>C: Injects TCP RST (Connection Blocked)

    Note over C,S: Case B - key_share in Slot 1 (1,385 B) + non-special ext next
    C->>D: TCP Seg 1 [118 B + 1,267 B key_share + 3 B of next ext header]
    C->>D: TCP Seg 2 [2nd byte of ext length + SNI + remaining exts]
    D->>D: +3 header split triggers inferred length-parsing flaw
    D->>S: Fails open and forwards both TCP segments
    S->>S: Reassembles TCP stream and parses full ClientHello
    S-->>C: ServerHello (X25519MLKEM768) and TLS 1.3 Session
```

### Potential Counterpart: Fail-Closed Enterprise Middleboxes

While the observed ISP middlebox failed open on header splits, **enterprise next-generation firewalls (NGFWs)** can potentially fail closed when encountering larger post-quantum handshakes:

- **Unknown named group `0x11EC`:** Appliances with hardcoded TLS group tables may flag `X25519MLKEM768` as an unrecognized or malformed extension and inject `TCP RST`.
- **Strict stateful inspection:** Firewalls that enforce single-packet `ClientHello` bounds may drop Segment 2 or stall the handshake when `ClientHello` spans multiple segments.
- **Asymmetric TLS decryption:** Enabling full TLS MITM decryption on an enterprise proxy can mask middlebox parsing issues (because the proxy terminates the client's PQC handshake and re-originates a separate upstream handshake), whereas passive DPI inspection may fail.

---

## 3. Common Claims vs. Technical Realities

| Claim / Assumption | Technical Reality |
|---|---|
| **"ML-KEM encrypts the SNI so censors cannot read it."** | **False.** `X25519MLKEM768` only protects the *key exchange* (confidentiality of session keys against future quantum decryption). Without **Encrypted ClientHello (ECH)**, the target SNI is plaintext. ECH encrypts the inner target name, but an outer public-name SNI can remain visible. |
| **"Post-quantum TLS bypasses censorship in ~5% of connections everywhere."** | **False.** The 5.24% figure was calculated for one specific Chrome/BoringSSL `ClientHello` layout and 1,388-byte TCP payload limit on a Turkish ISP (Superonline); on another tested ISP (Vodafone), TCP segmentation was reassembled cleanly and no bypass occurred. |
| **"DPI middleboxes never reassemble split `ClientHello` packets."** | **False.** In the documented investigation, the middlebox waited for Segment 2 in other split cases; in Chrome's natural layout, the `+3` header split on 11 non-special-cased extensions triggered the inferred length-parsing bug, and the researcher also forced successful splits at other offsets. |
| **"Disabling PQC is the right long-term fix for firewall drops."** | **False.** Downgrading to classical `X25519` removes HNDL protection. The proper fix is updating DPI/NGFW firmware to support `0x11EC` and multi-segment `ClientHello` reassembly. |

---

## 4. Practical Diagnostics & Operational Blueprint

### 1. Capture the Complete Test Flow and Inspect Segmentation

To inspect how `X25519MLKEM768` segments `ClientHello` without missing packets under 1,400 bytes (such as the 1,388-byte Segment 1 in the Cloudflare/Discord case), capture and connect to the exact same resolved target IP:

```bash
# Capture all TCP packets in the test flow for the selected target IP
sudo tshark -i en0 -f "tcp port 443 and host 162.159.135.232" \
  -T fields -e frame.number -e tcp.len -e tcp.flags.str -e tls.handshake.type -e tls.handshake.extensions_length
```

```bash
# Connect to the same target IP with SNI and hybrid X25519MLKEM768
openssl s_client -connect 162.159.135.232:443 -servername cloudflare.com -groups X25519MLKEM768 -tls1_3 </dev/null 2>/dev/null \
  | grep -E "Server Temp Key|Negotiated TLS1.3 group|Protocol"
```

### 2. Middlebox & Firewall Readiness Checklist

1. **Verify multi-segment `ClientHello` reassembly:** Confirm NGFW/DPI appliances reassemble at least 4–8 KB of initial TLS handshake bytes cleanly across arbitrary extension header boundaries.
2. **Allow IANA `0x11EC` (`X25519MLKEM768`):** Audit IPS/IDS signatures so unrecognized TLS `NamedGroup` values do not trigger protocol-anomaly `TCP RST` drops.
3. **Check PMTUD and MSS clamping on VPNs/tunnels:** Ensure `ICMP Fragmentation Needed` (Type 3, Code 4) and `ICMPv6 Packet Too Big` (Type 2) are not filtered, preventing black-holing of ~1,388–1,460-byte TCP segments on lower-MTU GRE/WireGuard/IPsec links.
4. **Separate SNI privacy from key-exchange security:** If SNI confidentiality against passive observers is required, pair `X25519MLKEM768` with **Encrypted ClientHello (ECH)** rather than relying on incidental DPI parser bugs.

---

## 5. Primary Sources & References

1. [Xetera: Post-quantum cryptography is breaking government censors (Nov. 28, 2026)](https://xetera.dev/article/post-quantum-crypto-is-breaking-gov-censors) — Firsthand packet-level investigation documenting the 1,388-byte TCP segment payload limit, the 1,267-byte Chrome `key_share` layout (`118 + 1,267 = 1,385` B), the `+3` extension-header split, the inferred length-parsing flaw, and the 5.24% layout probability calculation.
2. [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final) — Defines ML-KEM-768 encapsulation key size (1,184 bytes) and parameter sets.
3. [IETF RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446.html) — Specifies `ClientHello`, `key_share` (`0x0033`), and extension framing.
4. [IETF `draft-ietf-tls-ecdhe-mlkem`: Hybrid Key Exchange in TLS 1.3](https://datatracker.ietf.org/doc/draft-ietf-tls-ecdhe-mlkem/) — Standardizes `X25519MLKEM768` (`0x11EC`) wire format and key-share concatenation.
5. [Better Stack: Quantum Safe Encryption Is Accidentally Breaking Government Censors](https://www.youtube.com/watch?v=oOzD3WfuN4Y) — Video explainer summarizing Xetera's findings on `X25519MLKEM768` `ClientHello` growth, extension shuffling, and DPI fail-open behavior.

---

**Related:**
- [Anthropic-Lattice-Cryptography-And-RSA-Rumor-Dec-2026](Anthropic-Lattice-Cryptography-And-RSA-Rumor-Dec-2026.md) — Covers the late-2026 lattice cryptography papers, CIRG Statement 1, and why agencies urge accelerating hybrid ML-KEM deployment.
- [Quantum-Threat-to-Bitcoin-And-Elliptic-Curve-Cryptography-2026](../../QuantumComputing/Quantum-Threat-to-Bitcoin-And-Elliptic-Curve-Cryptography-2026.md) — Explains Shor's algorithm and the Harvest-Now-Decrypt-Later motivation behind PQC migration.
- [HTTP-Egress-Credential-Proxies-Vs-MCP-Gateways-Nov-2026](HTTP-Egress-Credential-Proxies-Vs-MCP-Gateways-Nov-2026.md) — Examines TLS/HTTP middlebox inspection patterns and proxy boundaries.
- [EMudhra-Weak-CA-Keys-And-PKI-Trust-Oct-2026](EMudhra-Weak-CA-Keys-And-PKI-Trust-Oct-2026.md) — Contrasts TLS handshake/PKI trust mechanics with key-exchange cryptography.
- [Post-Quantum-Cryptography-Migration-NSA-CISA-Advisory-Dec-2026](Post-Quantum-Cryptography-Migration-NSA-CISA-Advisory-Dec-2026.md) — Covers the Dec 2026 NSA/CISA PQC advisories, CNSA 2.0 roadmap, and OpenSSL 3.5 / NGINX / OpenSSH 10.0 hybrid deployment.
- [P-Equals-BQP-Rumor-Shor-Algorithm-And-Quantum-Advantage-Dec-2026](../../QuantumComputing/P-Equals-BQP-Rumor-Shor-Algorithm-And-Quantum-Advantage-Dec-2026.md) — Debunks the Dec 2026 $\text{P} = \text{BQP}$ rumor, explains Shor's algorithm, and contextualizes the Anthropic/OpenAI cryptography disclosure.
