# The P = BQP Rumor, Shor's Algorithm, and Why Quantum Advantage Still Holds

Daily learning · December 7, 2026  
*By Srinivasan Ragothaman ([@rsrini7](https://github.com/rsrini7))*

> **Core idea:** In early December 2026, viral social media claims alleged that OpenAI had proven $\text{P} = \text{BQP}$—a result that would allow classical computers to simulate all quantum algorithms in polynomial time, simultaneously breaking RSA/ECC classically and rendering quantum speedups obsolete. OpenAI researchers and complexity theorist Scott Aaronson explicitly debunked the rumor. In reality, Anthropic and OpenAI disclosed on December 5 that unreleased frontier models had independently uncovered pre-existing mathematical weaknesses in certain classical internet cryptography, prompting both labs to pull forward their internal migration to NIST Post-Quantum Cryptography (PQC) standards to H1 2027 while leaving $\text{P} \neq \text{BQP}$ and Shor's quantum advantage intact.

![The P = BQP Rumor vs. Shor's Algorithm and Cryptographic Reality](assets/P-Equals-BQP-Complexity-And-Shor-Period-Finding-2026.svg)

---

## 1. Foundations: Rumor vs. Reality and the Parties Involved

Between December 2 and December 5, 2026, a rapid sequence of government advisories, frontier AI lab disclosures, and social media speculation converged on a single question: **are quantum computers "dead," and is internet encryption already broken?**

The confusion stemmed from conflating two fundamentally different events:
1. **The actual disclosure (Dec 2–5, 2026):** The U.S. government (NSA, CISA, ONCD) and a nine-company tech coalition urged immediate acceleration toward NIST Post-Quantum Cryptography (PQC) standards, followed by a joint statement from Anthropic and OpenAI confirming that unreleased models had independently found pre-existing mathematical weaknesses in some classical internet cryptography.
2. **The viral rumor (Dec 5, 2026):** Social media posts (notably amplified by Martin Shkreli) claimed OpenAI had proven $\text{P} = \text{BQP}$ and shared it with U.S. intelligence agencies—triggering brief market panic in crypto and quantum computing equities before OpenAI researcher Dan Roberts and Chief Research Officer Mark Chen explicitly denied the claim.

| Party / Entity | Role in the December 2026 Events |
|---|---|
| **OpenAI & Anthropic** | Issued a [December 5 joint statement](https://www.anthropic.com/news/joint-statement-cryptography) disclosing that unreleased models independently found pre-existing mathematical weaknesses in some classical internet cryptography, and accelerated internal PQC migration to H1 2027. |
| **Dan Roberts & Mark Chen (OpenAI)** | Publicly refuted the $\text{P} = \text{BQP}$ rumor—Roberts on Dec 4 (~23:33 UTC), stating *"Can confirm we do not have this result,"* and Chen on Dec 5. |
| **Scott Aaronson** | Theoretical computer scientist (*Shtetl-Optimized*) who published ["BQP lives another day!"](https://scottaaronson.blog/?p=10454) on December 5, explaining why the $\text{P} = \text{BQP}$ narrative was a distorted game of telephone. |
| **NSA / CISA / ONCD** | Released coordinated [December 2 advisories](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) urging immediate transition to NIST PQC and **CNSA 2.0** due to advancing AI mathematical capabilities and "Harvest Now, Decrypt Later" (HNDL) threats. |
| **Big Tech PQC Coalition** | Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle backed the [December 2 joint statement](https://openai.com/index/joint-statement-post-quantum-cryptography/) supporting rapid PQC rollout. |

### Essential Terminology

| Term | Plain-Language Meaning |
|---|---|
| **P (Polynomial Time)** | Decision problems solvable efficiently on a deterministic classical computer in $O(n^k)$ steps for some constant $k$. |
| **BPP (Bounded-Error Probabilistic Polynomial Time)** | Classical randomized algorithms that succeed with probability $\ge 2/3$ in polynomial time (widely believed to equal $\text{P}$). |
| **BQP (Bounded-Error Quantum Polynomial Time)** | Decision problems solvable in polynomial time on a quantum computer with error probability $\le 1/3$. |
| **NP (Nondeterministic Polynomial Time)** | Problems whose proposed solutions can be *verified* classically in polynomial time (e.g., factoring a number once given its factors). |
| **Shor's Algorithm** | A $\text{BQP}$ quantum algorithm (1994) that factors $n$-bit integers and computes discrete logarithms in $O(n^3)$ time by reducing both to period-finding. |
| **Post-Quantum Cryptography (PQC)** | Classical cryptographic algorithms (e.g., NIST's `ML-KEM`, `ML-DSA`, `SLH-DSA`) built on lattice or hash-based problems believed hard for both classical and quantum computers. |

---

## 2. Deep Technical Mechanism

### A. Why $\text{P} = \text{BQP}$ Would Collapse Quantum Advantage—and Why It Is False

In computational complexity theory, the central promise of quantum computing is that $\text{BQP}$ strictly contains problems outside $\text{P}$ ($\text{P} \subsetneq \text{BQP}$). Proving $\text{P} = \text{BQP}$ would establish that **every problem a quantum computer can solve efficiently can also be solved efficiently on a classical CPU**.

That hypothetical collapse would have two immediate consequences:
1. **Quantum computing would lose exponential speedups for decision problems:** Hardware efforts to build fault-tolerant quantum computers would still matter for simulating quantum physics (quantum chemistry, materials), but the complexity-theoretic separation justifying universal quantum speedups over classical algorithms would vanish.
2. **Legacy public-key cryptography would break classically:** Because integer factorization and discrete logarithms lie in $\text{BQP}$ (via Shor's algorithm), $\text{P} = \text{BQP}$ would automatically imply a classical polynomial-time algorithm for breaking RSA, Diffie-Hellman, and Elliptic Curve Cryptography (ECC) without ever needing a physical quantum computer.

| Problem / Cryptosystem | Best Known Classical Complexity | Quantum Complexity (Shor / Grover) | Status if $\text{P} = \text{BQP}$ | Status in Reality (Dec 2026) |
|---|---|---|---|---|
| **RSA-2048 (Integer Factoring)** | Sub-exponential: $L_N[1/3, \sqrt[3]{64/9}]$ via GNFS | Polynomial: $O((\log N)^3)$ via Shor | Broken classically in poly-time | Safe from classical poly-time; vulnerable to future CRQC |
| **ECDSA / X25519 (Discrete Log)** | Exponential: $O(\sqrt{p}) = O(2^{128})$ via Pollard's rho | Polynomial: $O((\log p)^3)$ via Shor | Broken classically in poly-time | Safe from classical poly-time; vulnerable to future CRQC |
| **AES-256 / SHA-256** | Exponential: $O(2^{256})$ key / preimage search | Quadratic speedup: $O(2^{128})$ via Grover | Still exponential (Grover is not poly-time) | Quantum-resistant at 256-bit security |
| **ML-KEM / ML-DSA (Module-LWE)** | Exponential in lattice dimension | Exponential (no known Shor-style period shortcut) | No known $\text{BQP}$ algorithm; $\text{P} = \text{BQP}$ alone would not imply a classical break | Safe; target standard for H1 2027 / CNSA 2.0 migration |

Why do complexity theorists reject $\text{P} = \text{BQP}$? Beyond the absence of any classical polynomial-time factoring algorithm after decades of number-theoretic research, **oracle separations** (such as Bernstein-Vazirani, Simon's problem, and the Raz-Tal 2018 proof that $\text{BQP} \not\subset \text{PH}$) demonstrate that relative to black-box oracles, quantum computers are exponentially more powerful than classical computers—and even stronger than the entire classical Polynomial Hierarchy.

### B. How Shor's Algorithm Works: Euler's Theorem to the QFT

Shor's algorithm does not "try all factors in parallel" and magically read out the answer. Quantum measurement collapses a superposition to a single outcome, so a naive parallel search yields nothing useful. Instead, Shor's algorithm exploits **constructive interference** via the Quantum Fourier Transform (QFT) to extract a hidden **period**.

#### Step 1: Classical Reduction via Euler's Theorem
To factor a composite odd integer $N = p \cdot q$:
1. Pick a random integer $1 < a < N$. Compute $\gcd(a, N)$ classically via Euclid's algorithm. If $\gcd(a, N) > 1$, we already found a factor.
2. Otherwise, $a$ is coprime to $N$. By **Euler's theorem**, $a^{\phi(N)} \equiv 1 \pmod N$, where $\phi(N) = (p-1)(q-1)$ is Euler's totient function. Therefore, the modular exponentiation sequence:

$$
f(x) = a^x \bmod N
$$

is strictly periodic with some smallest positive period (the multiplicative order) $r \le \phi(N)$ such that $a^r \equiv 1 \pmod N$.
3. If $r$ is **even** and $a^{r/2} \not\equiv -1 \pmod N$, we can rewrite $a^r - 1 \equiv 0 \pmod N$ as a difference of squares:

$$
\left(a^{r/2} - 1\right)\left(a^{r/2} + 1\right) \equiv 0 \pmod N
$$

Since $N$ divides the product but neither factor individually (by minimality of $r$ and $a^{r/2} \not\equiv -1 \pmod N$), $\gcd(a^{r/2} - 1, N)$ and $\gcd(a^{r/2} + 1, N)$ are guaranteed to yield non-trivial factors of $N$.

#### Step 2: Quantum Superposition and Period Finding
Finding $r$ classically requires $O(\sqrt{r})$ or sub-exponential steps because $f(x) = a^x \bmod N$ looks pseudorandom. A quantum computer finds $r$ in polynomial time:

```mermaid
flowchart LR
    A["1. Classical Prep<br/>Pick random a, check gcd(a,N)"] --> B["2. Superposition<br/>Apply Hadamards to n-qubit register"]
    B --> C["3. Modular Exp<br/>Compute |x>|a^x mod N>"]
    C --> D["4. Inverse QFT<br/>Interfere states at multiples of Q/r"]
    D --> E["5. Measure &amp; CF<br/>Continued fractions recover r"]
    E -->|"r odd or trivial"| A
    E -->|"r even, valid"| F["6. Classical GCD<br/>gcd(a^(r/2) +/- 1, N)"]
```

1. **Superposition:** Initialize an input register of $t$ qubits (where $Q = 2^t \ge N^2$) and apply Hadamard gates to form an equal superposition of all integers $x \in [0, Q - 1]$:

$$
|\psi_1\rangle = \frac{1}{\sqrt{Q}} \sum_{x=0}^{Q-1} |x\rangle |0\rangle
$$

2. **Modular Exponentiation:** Evaluate $f(x) = a^x \bmod N$ coherently into the second register using $O((\log N)^3)$ quantum gates:

$$
|\psi_2\rangle = \frac{1}{\sqrt{Q}} \sum_{x=0}^{Q-1} |x\rangle |a^x \bmod N\rangle
$$

3. **Quantum Fourier Transform (QFT):** Measuring (or discarding) the second register collapses the first register into a periodic comb of states $|x_0 + k r\rangle$ spaced by $r$. Applying the inverse QFT maps this periodic comb into sharp probability peaks centered near integer multiples of $Q / r$:

$$
s \approx \frac{k \cdot Q}{r} \quad \text{for } k \in \{0, 1, \dots, r-1\}
$$

4. **Classical Post-Processing:** Measuring $s$ gives a rational approximation $s/Q \approx k/r$. Because $Q \ge N^2$, the **continued fractions algorithm** recovers $r$ in polynomial time.

### C. Physical vs. Logical Qubits: The 2026 Hardware Gap

A common misconception is that a 1,000-qubit quantum processor can run Shor's algorithm on RSA-2048. In reality, physical qubits suffer from decoherence and gate errors (~0.1%–1% per operation), requiring **Quantum Error Correction (QEC)**—such as surface codes—to encode a single fault-tolerant **logical qubit** across hundreds or thousands of physical qubits.

- **Logical qubits required for RSA-2048:** Roughly **4,096+ logical qubits** (two $2048$-bit registers plus ancilla/workspace qubits for modular arithmetic).
- **Physical qubit estimates (Gidney & Ekerå 2019/2021):** Factoring RSA-2048 in ~8 hours required **~20 million noisy physical qubits** using standard 2D surface codes and magic state distillation.
- **Physical qubit estimates (Gidney 2025):** By combining approximate residue arithmetic, yoked surface codes, and **magic state cultivation**, Craig Gidney reduced the estimated footprint by ~20x to **under 1 million noisy physical qubits** (trading space for a runtime of under a week, assuming 0.1% gate error and 1 µs surface-code cycle times).
- **2026 hardware reality:** Current superconducting, trapped-ion, and neutral-atom processors operate in the **100 to ~1,000 physical qubit** regime—roughly three orders of magnitude below a Cryptographically Relevant Quantum Computer (CRQC).

### D. What the December 5 Anthropic & OpenAI Statement Actually Disclosed

If $\text{P} \neq \text{BQP}$ and CRQCs remain years away, why did Anthropic, OpenAI, and the NSA move so aggressively in December 2026?

In their [December 5 joint statement](https://www.anthropic.com/news/joint-statement-cryptography), Anthropic and OpenAI stated:
- **AI-discovered classical weaknesses:** While testing unreleased frontier models, researchers at *both* labs independently discovered pre-existing mathematical weaknesses in some cryptography protecting the internet.
- **Unrelated to November's lattice papers:** The statement explicitly clarified these findings are unrelated to [Anthropic's November 30 Lean 4 papers on structured lattice cryptography](https://github.com/anthropics/formal-math/tree/main/lattices).
- **NIST PQC is unaffected:** Both companies and the U.S. government ([CISA/NSA/ONCD](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)) confirmed that NIST's standardized PQC algorithms (`ML-KEM`, `ML-DSA`, `SLH-DSA`) rely on different mathematical foundations and are unaffected.
- **Operational urgency:** Even without an immediate public exploit, AI-assisted cryptanalysis is compressing classical security margins alongside the quantum **Harvest Now, Decrypt Later (HNDL)** threat—leading Anthropic and OpenAI to pull their internal PQC migrations forward to **H1 2027**.

---

## 3. Production Implementations & Code Recipes

### Recipe 1: Shor's Classical Reduction & Continued Fractions (Python)

While a classical CPU cannot execute the QFT period-finding step in polynomial time, the classical reduction and post-processing pipeline—Euler's order-finding split and continued fractions with $Q \ge N^2$—runs identically on classical hardware:

```python
from fractions import Fraction
from typing import Optional, Tuple
import math


def shor_classical_postprocess(
    N: int, a: int, measured_s: int, Q: int
) -> Optional[Tuple[int, int]]:
    """
    Recover non-trivial factors of odd composite N from a QFT measurement s/Q.
    Requires Q >= N^2 so continued fractions uniquely identify k/r.
    """
    if Q < N * N:
        raise ValueError(f"Register size Q={Q} must satisfy Q >= N^2 ({N * N})")

    # Step 1: Trivial GCD check before running quantum circuit
    g = math.gcd(a, N)
    if 1 < g < N:
        return g, N // g

    # Step 2: Continued fraction expansion of s/Q bounded by denominator <= N
    phase = Fraction(measured_s, Q)
    r = phase.limit_denominator(N).denominator

    # Validate candidate period r
    if r == 0 or r % 2 != 0 or pow(a, r, N) != 1:
        return None

    # Step 3: Euler split: (a^(r/2) - 1)(a^(r/2) + 1) ≡ 0 (mod N)
    half_pow = pow(a, r // 2, N)
    if half_pow == N - 1:  # Trivial root: a^(r/2) ≡ -1 (mod N)
        return None

    p = math.gcd(half_pow - 1, N)
    q = math.gcd(half_pow + 1, N)
    if 1 < p < N and 1 < q < N:
        return p, q
    return None


if __name__ == "__main__":
    # N = 15, a = 7 (true period r = 4); Q = 256 (>= 225), QFT peaks at s = 64 -> 64/256 = 1/4
    print("N=15:", shor_classical_postprocess(15, 7, measured_s=64, Q=256))
    # N = 21, a = 2 (true period r = 6); Q = 512 (>= 441), QFT peaks near s = 85 -> 85/512 ≈ 1/6
    print("N=21:", shor_classical_postprocess(21, 2, measured_s=85, Q=512))
```

### Recipe 2: Hybrid Post-Quantum TLS 1.3 (`X25519MLKEM768`) in Nginx / OpenSSL 3.5+

To defend against both HNDL and AI-accelerated classical cryptanalysis without breaking legacy clients, production edge proxies should negotiate **hybrid key exchange** (`X25519MLKEM768`), which combines classical `X25519` with NIST FIPS 203 `ML-KEM-768`:

```nginx
# /etc/nginx/conf.d/pqc-tls.conf (Requires OpenSSL 3.5+ / BoringSSL with ML-KEM)
server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;

    ssl_certificate     /etc/ssl/certs/api.example.com.fullchain.pem;
    ssl_certificate_key /etc/ssl/private/api.example.com.key;

    # Enforce TLS 1.3 so hybrid PQ key shares are negotiated in ClientHello/ServerHello
    ssl_protocols TLSv1.3;

    # Prefer hybrid X25519+ML-KEM-768, falling back to classical X25519/P-256
    ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1;
    ssl_prefer_server_ciphers off;
}
```

---

## 4. Impact, Edge Cases & Common Claims vs. Realities

| Common Claim | Technical Reality |
|---|---|
| **"OpenAI proved $\text{P} = \text{BQP}$, so quantum computers are dead."** | **False.** OpenAI researchers (Dan Roberts, Mark Chen) explicitly denied having any $\text{P} = \text{BQP}$ proof. Complexity theorists maintain $\text{P} \neq \text{BQP}$. |
| **"RSA-2048 and Bitcoin are broken right now."** | **False.** No polynomial-time classical factoring or ECDLP break has been published. Both Anthropic/OpenAI and CISA/NSA stated there is no immediate widespread threat to the public. |
| **"Anthropic's lattice papers broke NIST's ML-KEM and ML-DSA."** | **False.** CIRG confirmed Anthropic's Nov 30 quantum quasi-polynomial lattice algorithm carries "galactic" resource costs, and the Dec 5 disclosure explicitly stated it is *unrelated* to those lattice papers and leaves NIST PQC unaffected. |
| **"We can wait until 2035 to think about PQC."** | **False.** Adversaries performing **Harvest Now, Decrypt Later** capture encrypted TLS/VPN traffic today, and AI-assisted cryptanalysis is shrinking classical margins—driving NSA/CISA and Big Tech to target 2027 transitions. |

### Real-World Edge Cases to Watch
- **TLS `ClientHello` Fragmentation & Middleboxes:** Hybrid `X25519MLKEM768` public keys add ~1,184 bytes to `ClientHello`, pushing the handshake across the 1,500-byte Ethernet MTU boundary. Legacy Deep Packet Inspection (DPI) firewalls that drop multi-packet `ClientHello` messages can cause silent TLS timeouts.
- **Long-Lived Hardware & Firmware Roots of Trust:** Even if TLS endpoints upgrade to PQC in 2027, embedded IoT devices, HSMs, and BIOS/UEFI secure-boot keys with 10–20 year lifecycles cannot be easily rotated post-deployment without crypto-agile bootloaders.

---

## 5. Practical Adoption Blueprint & Verification Checklist

1. **Verify Hybrid PQC Support on Public Endpoints (OpenSSL 3.5+):**
   ```bash
   openssl s_client -connect api.example.com:443 -tls1_3 -groups X25519MLKEM768 </dev/null 2>/dev/null | grep -E "Server Temp Key|Negotiated TLS1.3 group"
   ```
   *Expected:* Output confirms `X25519MLKEM768` key agreement rather than falling back to `X25519`.
2. **Verify OpenSSH Post-Quantum Key Exchange:**
   ```bash
   ssh -Q kex | grep -E "mlkem768x25519|sntrup761"
   ```
   *Expected:* OpenSSH 9.9+/10.0+ lists `mlkem768x25519-sha256` (default in OpenSSH 10.0).
3. **Inventory Cryptographic Dependencies:** Audit internal TLS terminators, JWT signing keys (`RS256`/`ES256`), SSH bastion hosts, and PKI hierarchies for CNSA 2.0 readiness (`ML-KEM-1024`, `ML-DSA-87`, `AES-256`, `SHA-384/512`).
4. **Test MTU / DPI Compatibility:** Monitor TLS handshake failure rates when enabling `X25519MLKEM768` across enterprise VPNs and mobile networks to catch middlebox fragmentation issues early.

---

## 6. Timeline and Current State

| Date | Event / Milestone |
|---|---|
| **Nov 30, 2026** | Anthropic publishes 4 Lean 4–formalized papers on structured lattice cryptography (`anthropics/formal-math`); CIRG confirms NIST `ML-KEM` and `ML-DSA` remain safe. |
| **Dec 2, 2026** | NSA, CISA, and ONCD issue urgent PQC transition advisories; 9-company coalition (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, Oracle) backs immediate NIST PQC migration. |
| **Dec 3, 2026** | Cloudflare launches *Project Quantum Leap*, pulling its full PQC product target forward from 2029 to 2027. |
| **Dec 5, 2026** | Anthropic and OpenAI publish joint statement disclosing AI-discovered mathematical weaknesses in some classical cryptography and accelerating internal PQC migration to H1 2027. |
| **Dec 4–5, 2026** | Viral $\text{P} = \text{BQP}$ rumors circulate on social media; OpenAI's Dan Roberts (Dec 4 ~23:33 UTC) and Mark Chen (Dec 5) deny the claim, and Scott Aaronson publishes *"BQP lives another day!"* (Dec 5). |
| **H1 2027 (Target)** | Anthropic and OpenAI target completion of internal PQC migration across primary systems. |

---

## 7. Primary Sources & References

1. [Anthropic & OpenAI: Joint statement on recent advances in cryptography (Dec 5, 2026)](https://www.anthropic.com/news/joint-statement-cryptography) — Primary disclosure detailing AI-discovered mathematical weaknesses in classical cryptography, unaffected NIST PQC standards, and H1 2027 migration timelines.
2. [OpenAI: Joint statement on transition to post-quantum cryptography (Dec 2, 2026)](https://openai.com/index/joint-statement-post-quantum-cryptography/) — Nine-company industry statement endorsing U.S. government PQC migration guidance.
3. [CISA / NSA / ONCD: Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities (Dec 2, 2026)](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) — U.S. government assessment of frontier AI cryptographic capabilities and PQC urgency.
4. [NSA: Immediate Transition to Post-Quantum Cryptography (Dec 2, 2026)](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) — CNSA 2.0 guidance for National Security Systems and critical infrastructure.
5. [Scott Aaronson: "BQP lives another day!" (Shtetl-Optimized, Dec 5, 2026)](https://scottaaronson.blog/?p=10454) — Complexity-theoretic analysis debunking the $\text{P} = \text{BQP}$ rumor and distinguishing it from cryptanalytic disclosures.
6. [Craig Gidney: How to factor 2048 bit RSA integers with less than a million noisy qubits (arXiv, 2025)](https://arxiv.org/abs/2505.15917) — Fault-tolerant quantum resource estimate reducing RSA-2048 physical qubit requirements below 1 million via magic state cultivation and yoked surface codes.

### Source Context & Observational Limits

| Aspect | Verification Status & Limits |
|---|---|
| **$\text{P} = \text{BQP}$ Rumor Denial** | Directly verified via OpenAI researcher Dan Roberts' public statement and Scott Aaronson's December 5 blog post. |
| **Dec 5 Cryptography Weaknesses** | Exact algorithms and mathematical methods are intentionally withheld by Anthropic, OpenAI, and the U.S. government to prevent misuse; scope is limited to their joint statements. |
| **NIST PQC Safety** | Confirmed unaffected by Anthropic, OpenAI, and CISA/NSA statements as of December 2026. |

---

**Related:**
- [Anthropic-Lattice-Cryptography-And-RSA-Rumor-Dec-2026](../News/Security/Anthropic-Lattice-Cryptography-And-RSA-Rumor-Dec-2026.md) — covers the Nov 2026 "Factoring in P" rumor and Anthropic's four Lean 4 lattice papers.
- [Post-Quantum-Cryptography-Migration-NSA-CISA-Advisory-Dec-2026](../News/Security/Post-Quantum-Cryptography-Migration-NSA-CISA-Advisory-Dec-2026.md) — details the Dec 2 NSA/CISA/ONCD advisories, CNSA 2.0, and hybrid PQC deployment.
- [TLS-Post-Quantum-ClientHello-Fragmentation-And-DPI-Dec-2026](../News/Security/TLS-Post-Quantum-ClientHello-Fragmentation-And-DPI-Dec-2026.md) — explains MTU and middlebox fragmentation challenges when deploying `X25519MLKEM768`.
- [Quantum-Threat-to-Bitcoin-And-Elliptic-Curve-Cryptography-2026](Quantum-Threat-to-Bitcoin-And-Elliptic-Curve-Cryptography-2026.md) — analyzes Shor's algorithm against ECDSA `secp256k1` and Grover's algorithm against SHA-256.
- [Quantum-Computing-Foundations-And-State-Mechanics-2026](Quantum-Computing-Foundations-And-State-Mechanics-2026.md) — covers qubit state vectors, superposition, and unitary gates underlying quantum circuits.
