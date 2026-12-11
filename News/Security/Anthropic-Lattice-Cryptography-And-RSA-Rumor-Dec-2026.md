# The November 2026 RSA-2048 Rumor vs. Anthropic's Lattice Cryptography Papers

Daily learning · December 1, 2026 (Updated December 12, 2026)
*By Srinivasan Ragothaman ([@rsrini7](https://github.com/rsrini7))*

> **Core idea:** In late November 2026, viral social media rumors claimed an AI lab had cracked RSA-2048 in classical polynomial time ("Factoring in P"). In reality, RSA-2048 remains unbroken. On November 30, 2026, Anthropic released four Lean 4–formalized papers (`anthropics/formal-math`) presenting a *quantum* quasi-polynomial-time algorithm targeting *structured* module lattices (Ring-LWE and Module-LWE over power-of-two cyclotomic rings)—the mathematical foundation of NIST's post-quantum standards ML-KEM and ML-DSA—whose "galactic" resource cost leaves deployed systems safe today while raising long-term asymptotic questions.

![The Nov 2026 RSA-2048 Rumor vs. Anthropic's Lattice Research](assets/Anthropic-Lattice-Cryptography-And-RSA-Rumor-2026.svg)

---

## 1. Foundations: Rumor vs. Reality and the Parties Involved

Between November 24 and November 30, 2026, a game of internet telephone turned unverified speculation about AI-assisted cryptanalysis into widespread panic that RSA-2048—the asymmetric encryption underpinning web TLS certificates, code signing, and banking—had been broken.

The actual research, disclosed privately to cryptographers on November 16 and published on November 30, 2026, had **nothing to do with RSA or integer factoring**. Instead, it came from an internal research version of Anthropic's Claude model and focused entirely on **lattice-based post-quantum cryptography (PQC)**, accompanied by machine-checked proofs in **Lean 4**.

| Party / Entity | Role in the November 2026 Events |
|---|---|
| **Anthropic** | Frontier AI lab whose internal research Claude model discovered four theoretical results on lattice cryptography, released with Lean 4 formalizations in [`anthropics/formal-math`](https://github.com/anthropics/formal-math). |
| **Scott Aaronson** | Theoretical computer scientist (*Shtetl-Optimized*) who replied to reader comments on [November 24](https://scottaaronson.blog/?p=10362) noting he had heard unverified rumors of "Factoring in P" (while cautioning he did not know how much to credit them), an exchange he later recounted in [his November 30 post](https://scottaaronson.blog/?p=10405) as the RSA rumor spread online. |
| **Leonard Adleman** | RSA co-inventor (2002 Turing Award) and Number Field Sieve pioneer who publicly addressed the late-2026 RSA-2048 rumors, noting that after 50+ years no fast classical factoring algorithm exists while recognizing how AI + Lean 4 is transforming formal mathematics. |
| **Levent Alpöge & Lean FRO** | Mathematician who released a ~17M-line Lean 4 formal proof of the Riemann Hypothesis (with Claude) on November 20, 2026—verified by Lean FRO and Mathlib on November 21—which primed public speculation about prime numbers and RSA despite having no factoring impact. |
| **CIRG (`cirg.org`)** | Cryptography Incident Review Group—an independent collective of 21 cryptographers (including Dan Boneh, Matthew Green, Yael Tauman Kalai, Chris Peikert, and Vinod Vaikuntanathan) that issued [Statement 1](https://cirg.org/statements/1/) on November 30 evaluating Anthropic's findings. |
| **NIST (FIPS 203 / 204)** | U.S. standards body behind **ML-KEM** (key encapsulation) and **ML-DSA** (digital signatures), both built on structured Module-LWE/Module-SIS lattices. |

### Essential Terminology

| Term | Plain-Language Meaning |
|---|---|
| **RSA-2048** | Classic public-key cryptosystem whose security rests on the hardness of factoring 2048-bit semiprime integers. Broken asymptotically by Shor's quantum algorithm, not by classical computers. |
| **Factoring in P** | A hypothetical classical polynomial-time algorithm for integer factorization; no such algorithm is known to exist. |
| **Ring-LWE / Module-LWE** | *Structured* lattice problems over polynomial rings such as $\mathbb{Z}[X]/(X^n + 1)$. They enable compact keys and fast operations in ML-KEM and ML-DSA. |
| **Unstructured Lattices** | General lattice problems (like standard LWE or GapSVP) without ring/module algebraic structure; larger keys, but fewer algebraic attack surfaces. |
| **"Galactic" Algorithm** | An algorithm that improves asymptotic complexity (e.g., as $n \to \infty$) but carries constant factors or exponent degrees so enormous that it is physically infeasible for real-world parameters. |
| **Lean 4 & Comparator** | Formal proof assistant and independent proof-replay tool (`nanoda`) used to machine-check the formalized theorems in Anthropic's release (with statement-to-paper correspondence left for readers to judge). |

```mermaid
flowchart LR
    A["Nov 16: Anthropic shares<br/>lattice results with cryptographers"] --> E["Nov 30: Anthropic publishes<br/>4 papers + Lean 4 proofs"]
    E --> F["Nov 30: CIRG Statement 1<br/>confirms ML-KEM and ML-DSA safe"]
    B["Nov 24: Blog comment mentions<br/>unverified Factoring in P rumors"] --> C["Nov 25-29: Social media panic<br/>claims RSA-2048 is broken"]
    C --> D["Cryptographers clarify the<br/>forthcoming work is not RSA"]
```

---

## 2. Deep Technical Mechanism: What Anthropic's Four Papers Actually Prove

Anthropic's release in [`anthropics/formal-math/lattices/`](https://github.com/anthropics/formal-math/tree/main/lattices) is a single Lean 4 Lake project containing four theoretical papers and their formalizations.

| Paper | Title | Main Statements | Further Statements | Core Contribution |
|---|---|---|---|---|
| **Paper 1** | *Galactic quasi-polynomial quantum algorithms for integral and module lattices* | 81 | 104 | Quantum quasi-polynomial-time algorithm for Ring-LWE, Module-LWE, and integral lattices over power-of-two cyclotomic rings. |
| **Paper 2** | *Approximate search SVP reduces to SIS and SIVP and, quantumly, to LWE and GapSVP* | 24 | 35 | Tightens worst-case to average-case lattice reductions across SIS, SIVP, LWE, and GapSVP. |
| **Paper 3** | *A converse of the dual attack, and a quantum equivalence of SIVP and LWE at small noise rates* | 19 | 35 | Establishes a converse to the dual attack and quantum equivalence between SIVP and LWE at small noise rates. |
| **Paper 4** | *Public-key encryption from GapSVP within $\tilde{O}(n)$, classically: an adaptive reduction to decision LWE in dimension $kn$ with exponential modulus* | 8 | 16 | Constructs classical public-key encryption from GapSVP within $\tilde{O}(n)$ approximation factors. |

### Inside Paper 1: The Quasi-Polynomial Quantum Bound

Paper 1 targets **structured** module lattices over power-of-two cyclotomic rings $\mathbb{Z}[X]/(X^n + 1)$, where $n = 2^a$. In `PaperDefs/P01/Cases.lean`, Anthropic formalizes `ModuleLWETheorem` on a quantum word RAM model:

```lean
def ModuleLWETheorem : Prop :=
  ∃ program : QuantumProgram, ∃ c : ℕ, ∀ rank ≥ (1 : ℕ),
    ∀ᶠ n : ℕ in largePowersOfTwo, ∀ noise ≥ 1, ∀ q ∈ Set.Icc (11 * rank * noise ^ 2 * n) (2 ^ n),
      ForAllButFraction (2 ^ (-(n : ℝ) / (240 * rank))) fun A : Fin rank → Fin rank → Fin n → Fin q =>
        program.SolvesEveryInstance (moduleLWE A noise) (told := [n, rank, rank])
          (time := 2 ^ (c * rank ^ 8 * n.log2 ^ 2))
```

Key mathematical properties and scope limits of this theorem:

1. **Quantum, not classical:** The algorithm requires a fault-tolerant quantum computer (`QuantumProgram`). Anthropic reported **no improvement** in classical attacks on mainstream structured or unstructured lattice cryptosystems (CIRG notes this is separate from recent classical, slightly subexponential-time attacks on structured lattices building on OpenAI's refutation of the Exponential Time Hypothesis).
2. **Asymptotic scaling in ring degree $n$, not rank $k$, for almost all square matrices:** Ignoring polynomial factors in the input length, the runtime is $n^{\text{poly}(k) \log n}$—specifically bounded by $2^{c \cdot k^8 \cdot (\log_2 n)^2}$ steps for fixed module rank $k$, sufficiently large power-of-two degree $n$ (`largePowersOfTwo`), modulus $q \in [11 k \cdot \text{noise}^2 \cdot n, 2^n]$, and **almost all square matrices** $A$ (all but a $2^{-n / (240 k)}$ fraction of $k \times k$ matrices over $\mathbb{Z}_q[X]/(X^n + 1)$, rather than every matrix).
3. **Why `ModuleLWETheorem` does not directly break ML-KEM or ML-DSA:**
   - **Parameter-regime mismatch:** NIST's **ML-KEM** (FIPS 203) and **ML-DSA** (FIPS 204) **fix the ring degree at $n = 256$** and scale security by increasing the module rank $k$ (e.g., $k = 2, 3, 4$ for ML-KEM-512, 768, and 1024). In ML-KEM-512 ($q = 3329$, $k = 2$), even for $\text{noise} = 1$, the theorem's modulus lower bound $11 k \cdot \text{noise}^2 \cdot n = 5632$ exceeds $q = 3329$, and $n = 256$ does not necessarily satisfy the asymptotic `largePowersOfTwo` threshold.
   - **Concrete cost estimate (separate from the asymptotic theorem):** To evaluate real-world parameters, CIRG used AI models to optimize the underlying attack algorithm and estimate its cost. According to [CIRG Statement 1](https://cirg.org/statements/1/), even **$2^{1000}$ quantum operations would be far below the estimated cost for the smallest parameter sets (ML-KEM-512 and ML-DSA-44), even under assumptions favorable to the attacker.**

### Why Papers 2–4 Matter for Unstructured Lattices

While Paper 1 exploits the algebraic structure of power-of-two cyclotomic rings, Papers 2, 3, and 4 analyze **unstructured** lattice problems. By establishing tighter reductions from approximate Shortest Vector Problem (SVP) to SIS, SIVP, and LWE—and constructing classical PKE from $\tilde{O}(n)$-GapSVP—they **strengthen** the theoretical security foundation of unstructured lattice cryptography. CIRG noted this as meaningful evidence supporting the post-quantum resilience of unstructured-lattice designs.

### Formal Verification Architecture in Lean 4

Rather than asking the cryptographic community to manually audit hundreds of pages of AI-generated proofs, Anthropic formalized the entire stack in Lean 4:

- **`CryptoDefs/` & `ConsistencyDefs/`:** Defines a quantum word RAM machine (~1,000 lines) and proves equivalence with standard complexity classes (`P`, `BPP`, `PSPACE`, `BQP`).
- **`PaperDefs/` & `PaperDetails/`:** States 132 main theorems and 190 intermediate/detailed statements corresponding to the printed papers, with documented differences in `docs/departures.md` (such as logarithmic-factor machine-step differences, two unformalized remarks, and one conditional remark). As the repository notes, judging whether the formal statements accurately reflect the printed prose is left to the reader (assisted by AI comparisons).
- **`Challenge/` vs. `Solution/`:** `Challenge/` contains theorem signatures with `sorry`; `Solution/` imports the proofs from `proof/QL/` with no extra axioms.
- **`Comparator` & `nanoda`:** Replays the compiled proofs in Lean's kernel and the independent `nanoda` kernel, verifying that every theorem depends only on Lean's three standard axioms: `propext`, `Classical.choice`, and `Quot.sound`.

### Why Neither the Riemann Hypothesis Nor Lattice Research Breaks RSA-2048

Public panic in late November 2026 conflated three distinct mathematical domains: **prime distribution** (the Riemann Hypothesis), **integer factorization** (RSA-2048), and **structured lattice problems** (ML-KEM / ML-DSA).

1. **Riemann Hypothesis $\neq$ Factoring in P:** The Riemann Hypothesis (and Generalized Riemann Hypothesis) bounds the error term in prime distribution ($\pi(x) = \text{Li}(x) + O(\sqrt{x}\log x)$). While GRH implies conditional bounds for deterministic *primality testing* (Miller, 1976)—a problem already proven to be in $\text{P}$ unconditionally by Agrawal–Kayal–Saxena (AKS) in 2002—knowing how primes are distributed globally does **not** yield a polynomial-time algorithm to factor a specific 2048-bit semiprime $N = p \cdot q$.
2. **Classical factoring remains sub-exponential:** As RSA co-inventor Leonard Adleman emphasized in late 2026, more than 50 years of number theory has produced no classical polynomial-time factoring algorithm. The fastest known classical method—the **General Number Field Sieve (GNFS)**, whose foundations Adleman helped pioneer—runs in sub-exponential $L$-notation complexity:

$$L_N\left[\frac{1}{3}, \sqrt[3]{\frac{64}{9}}\right] = \exp\!\left(\left(\sqrt[3]{\frac{64}{9}} + o(1)\right)(\ln N)^{1/3}(\ln\ln N)^{2/3}\right)$$

3. **Concrete record vs. 2048-bit keys:** The largest public RSA modulus factored to date is **RSA-250** (829 bits / 250 decimal digits), completed in February 2020 by Boudot et al. using CADO-NFS at a cost of ~2,700 CPU core-years. Scaling GNFS to **RSA-2048** (617 decimal digits) still requires roughly $2^{112}$ classical operations—leaving Shor's quantum algorithm, not classical AI or prime-distribution proofs, as the actual existential threat to RSA.

---

## 3. Common Claims vs. Technical Realities

| Viral Claim / Misconception | Technical Reality |
|---|---|
| **"An AI lab broke RSA-2048 in polynomial time."** | **False.** Neither Anthropic nor any other lab published a polynomial-time factoring algorithm. RSA-2048 was not the subject of the research. |
| **"Classical computers can now break post-quantum encryption."** | **False.** Paper 1 is a *quantum* algorithm requiring large-scale fault-tolerant quantum hardware. Anthropic's work found no improvement in classical attacks on mainstream lattice cryptosystems (separate from recent slightly subexponential-time classical attacks on structured lattices linked to OpenAI's ETH refutation). |
| **"ML-KEM and ML-DSA are broken and migration should stop."** | **False.** Under CIRG's AI-assisted cost estimates (even with assumptions favorable to the attacker), $2^{1000}$ quantum operations is far below the attack's cost for ML-KEM-512 and ML-DSA-44. Pausing PQC migration prolongs exposure to Shor's algorithm and Harvest-Now-Decrypt-Later (HNDL) attacks. |
| **"AI solved an open problem with unverified hand-waving."** | **False.** All 132 main theorems and 190 supporting statements are machine-checked in Lean 4 and replayable via `Comparator` and `nanoda` (with documented departures in `docs/departures.md` and prose-to-Lean correspondence left for readers to verify). |
| **"A proof of the Riemann Hypothesis breaks RSA-2048."** | **False.** RH/GRH bounds prime distribution and conditional primality/sieve heuristics, not integer factorization. Classical factoring via GNFS remains sub-exponential ($L_N[1/3, (64/9)^{1/3}]$), with the largest public RSA record at 829 bits (RSA-250). |
| **"Lattice cryptography is uniformly weakened."** | **False.** Paper 1 exploits *structured* cyclotomic ring geometry; Papers 2–4 actually *strengthen* theoretical reductions for *unstructured* lattices. |

---

## 4. Practical Adoption Blueprint & Verification Checklist

### For Security & Infrastructure Teams

1. **Continue PQC migration without delay:** Do not roll back ML-KEM or ML-DSA deployments. RSA and ECC face a much nearer-term threat from Shor's algorithm than ML-KEM faces from an asymptotic galactic bound whose estimated cost for ML-KEM-512 and ML-DSA-44 remains far above $2^{1000}$ quantum operations.
2. **Deploy hybrid key exchange:** Pair classical ECDHE with ML-KEM (e.g., `X25519MLKEM768` in TLS 1.3) so an attacker must break *both* primitives to compromise confidentiality.
3. **Select higher security levels where feasible:** CIRG explicitly recommends choosing the highest NIST security level each application can support (e.g., ML-KEM-1024 over ML-KEM-512) and designing **crypto-agile** protocols capable of swapping primitives if Paper 1's algebraic techniques are later optimized.
4. **Verify hybrid TLS negotiation in production:**

```bash
# Test whether a TLS 1.3 endpoint negotiates hybrid X25519+ML-KEM-768
openssl s_client -connect example.com:443 -groups X25519MLKEM768 -tls1_3 </dev/null 2>/dev/null \
  | grep -E "Server Temp Key|Negotiated TLS1.3 group|Protocol"
```

### For Researchers Verifying the Lean 4 Formalization

To build the Lean 4 proofs and check axioms locally (requires `elan`, 12 GB RAM, 21 GB disk, ~1 hour on 12 cores):

```bash
git clone https://github.com/anthropics/formal-math.git
cd formal-math/lattices

# Fetch prebuilt Mathlib cache and compile the Lean 4 proofs
lake exe cache get
lake build

# Verify that only standard axioms (propext, Classical.choice, Quot.sound) are used
lake env lean scripts/PrintAxioms.lean
```

For the fuller independent verification—comparing `Solution/` against `Challenge/` and replaying proofs in both Lean's kernel and `nanoda`—run the repository's `Comparator` check on Linux:

```bash
bash ../.github/scripts/comparator-check.sh
```

---

## 5. Timeline and Current State

- **November 16, 2026:** Anthropic privately shares its lattice cryptography results with a group of cryptographers for responsible review.
- **November 20–21, 2026:** Mathematician Levent Alpöge releases a ~17-million-line Lean 4 formal proof of the Riemann Hypothesis (and GRH) developed with an internal Claude model; the Lean FRO and Mathlib Initiative verify compilation and axiom soundness on November 21. Though unrelated to factoring, the milestone primes public expectations around AI and prime-number cryptography.
- **November 24, 2026:** In the comment section of his *Shtetl-Optimized* post ([*I've been drinking wine in my kitchen*](https://scottaaronson.blog/?p=10362)), Scott Aaronson replies to a reader by noting unverified rumors of "Factoring in P" while cautioning that details may have been distorted—an exchange he later recounted in [*Now It Can Be Told*](https://scottaaronson.blog/?p=10405) as the RSA-2048 rumor spread on social media.
- **November 25–29, 2026:** Speculation escalates into claims that RSA-2048 is broken, while cryptographers push back to clarify that the forthcoming work does not concern RSA.
- **November 30, 2026:** Anthropic publicly releases the four lattice papers and Lean 4 formalizations in `anthropics/formal-math`. Simultaneously, the 21-member Cryptography Incident Review Group (`cirg.org`) publishes **Statement 1**, confirming that NIST's lattice standards ML-KEM and ML-DSA remain secure in practice.
- **December 2, 2026:** Following responsible disclosures from frontier AI labs, the U.S. National Security Agency (NSA) publishes [its advisory urging immediate transition to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) (PP-26-4956, *Immediate Actions to Push Toward Post-Quantum*), calling on National Security Systems and critical infrastructure to accelerate migration to NIST PQC / CNSA 2.0 standards. Separately, eight major technology companies—**Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle**—issue a [joint statement on post-quantum cryptography](https://openai.com/index/joint-statement-post-quantum-cryptography/) supporting U.S. government guidance and committing to accelerate NIST PQC migration across the internet.
- **December 5, 2026:** Anthropic and OpenAI issue a [joint cryptography statement](https://www.anthropic.com/news/joint-statement-cryptography) disclosing that unreleased models independently found pre-existing weaknesses in certain classical internet cryptography (pulling internal PQC migration forward to H1 2027), while OpenAI researchers and Scott Aaronson debunk a separate viral rumor claiming $\text{P} = \text{BQP}$.
- **Current State (December 2026):** Deployed PQC standards and RSA-2048 remain unbroken classically. Cryptographers are actively studying whether Paper 1's algebraic techniques can be tightened, while governments and major cloud providers are accelerating PQC migration and diversifying post-quantum alternatives beyond structured lattices.

---

## 6. Primary Sources & References

1. [GitHub: `anthropics/formal-math` (`lattices/`)](https://github.com/anthropics/formal-math/tree/main/lattices) — Official repository containing all four PDFs, `PaperDefs/P01/Cases.lean`, the quantum word RAM formalization, and Lean 4 / `Comparator` verification scripts.
2. [CIRG Statement 1: Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/) — November 30, 2026 assessment by 21 cryptographers detailing the $n^{\text{poly}(k) \log n}$ bound, the AI-assisted cost estimate placing ML-KEM-512 and ML-DSA-44 far above $2^{1000}$ quantum operations under attacker-favorable assumptions, and migration recommendations.
3. [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final) — Primary specification defining the $n = 256$ cyclotomic ring parameters and rank-$k$ scaling.
4. [NIST FIPS 204: Module-Lattice-Based Digital Signature Standard (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final) — Primary specification for structured module-lattice signatures.
5. [Shtetl-Optimized: Now It Can Be Told (Nov. 30, 2026)](https://scottaaronson.blog/?p=10405) and [Nov. 24 thread](https://scottaaronson.blog/?p=10362) — Scott Aaronson's primary blog posts documenting his November 24 comment exchange on "Factoring in P" rumors, the ensuing social media reaction, and his November 30 commentary on Anthropic's lattice release.
6. [Better Stack: The RSA Rumor Was Wrong. The Real Paper Is Weirder](https://www.youtube.com/watch?v=tBnrv8sVezc) — Technical explainer contrasting the viral RSA-2048 rumor with Anthropic's structured-lattice release.
7. [Low Level: Did AI Just Crack Encryption?](https://www.youtube.com/watch?v=TRp1TyHHvoI) — Breakdown of the viral RSA-2048 panic, social media amplification, and why deployed internet encryption was not broken.
8. [SavvyNik: The NSA Just Issued an Urgent Warning About Encryption…](https://www.youtube.com/watch?v=lpC1oMiHrYw) — Video summary covering NSA's December 2, 2026 PQC advisory and the eight-company joint statement.
9. [NSA: Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems (Dec. 2, 2026)](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) — Primary NSA press release and advisory (PP-26-4956) urging immediate acceleration toward NIST PQC / CNSA 2.0 standards.
10. [OpenAI et al.: Joint Statement on Post-Quantum Cryptography (Dec. 2, 2026)](https://openai.com/index/joint-statement-post-quantum-cryptography/) — Joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle backing U.S. government PQC migration guidance.
11. [Ted Hesser Podcast: Has AI Cracked RSA? A Conversation with Len Adleman](https://www.youtube.com/watch?v=F_amnD9Hw80) — Interview with RSA co-inventor Leonard Adleman examining the late-2026 RSA-2048 rumors, the lack of any fast classical factoring algorithm after 50+ years, prime numbers, and AI-assisted formal proofs in Lean.
12. [Boudot et al. (2020): Factorization of RSA-250 (CADO-NFS)](https://sympa.inria.fr/sympa/arc/cado-nfs/2020-02/msg00001.html) — Primary announcement of the 829-bit (250-digit) RSA-250 factorization (~2,700 CPU core-years via GNFS), the largest public RSA challenge factored to date.

---

**Related:**
- [Quantum-Threat-to-Bitcoin-And-Elliptic-Curve-Cryptography-2026](../../QuantumComputing/Quantum-Threat-to-Bitcoin-And-Elliptic-Curve-Cryptography-2026.md) — Shor's algorithm, Grover's speedup, and why asymmetric cryptography requires post-quantum migration.
- [Quantum-Computing-Foundations-And-State-Mechanics-2026](../../QuantumComputing/Quantum-Computing-Foundations-And-State-Mechanics-2026.md) — Foundational mechanics of fault-tolerant quantum computation and logical qubit requirements.
- [EMudhra-Weak-CA-Keys-And-PKI-Trust-Oct-2026](EMudhra-Weak-CA-Keys-And-PKI-Trust-Oct-2026.md) — Real-world PKI trust failures vs. mathematical cryptanalysis.
- [OpenAI-948-Linux-Kernel-LPEs-Autonomous-Exploits-Nov-2026](OpenAI-948-Linux-Kernel-LPEs-Autonomous-Exploits-Nov-2026.md) — Another late-2026 frontier AI security milestone and responsible disclosure case study.
- [TLS-Post-Quantum-ClientHello-Fragmentation-And-DPI-Dec-2026](TLS-Post-Quantum-ClientHello-Fragmentation-And-DPI-Dec-2026.md) — Practical networking side effects of deploying `X25519MLKEM768` in TLS 1.3 and why oversized `ClientHello` packets break legacy DPI middleboxes.
- [Post-Quantum-Cryptography-Migration-NSA-CISA-Advisory-Dec-2026](Post-Quantum-Cryptography-Migration-NSA-CISA-Advisory-Dec-2026.md) — Covers the Dec 2026 NSA/CISA PQC advisories, CNSA 2.0 timeline, and OpenSSL 3.5 / NGINX / OpenSSH 10.0 hybrid deployment.
- [P-Equals-BQP-Rumor-Shor-Algorithm-And-Quantum-Advantage-Dec-2026](../../QuantumComputing/P-Equals-BQP-Rumor-Shor-Algorithm-And-Quantum-Advantage-Dec-2026.md) — Debunks the Dec 5 $\text{P} = \text{BQP}$ rumor, explains Shor's period-finding mechanics, and covers the Anthropic/OpenAI cryptography disclosure.
