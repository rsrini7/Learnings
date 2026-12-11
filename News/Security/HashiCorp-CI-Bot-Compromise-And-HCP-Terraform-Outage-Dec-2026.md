# HashiCorp: CI Bot Compromise, Signing Credential Exposure, and HCP Terraform Suspension

**Daily learning · 12 December 2026 · Primary-source & vendor-investigation review · HCSEC-2026-64 ongoing**  
*By Srinivasan Ragothaman ([@rsrini7](https://github.com/rsrini7))*

> **Core idea:** On 5 December 2026, attackers used two compromised HashiCorp GitHub machine-user bot accounts (`hc-github-team-secure-vault-core` and `hashibot-web`) to push 34 commits across 12 public HashiCorp repositories—including Vault, Consul, Packer, and the AWS, Azure, and Google Cloud Terraform providers—exfiltrating CI secrets such as `HC_RELEASES_KEY_PROD`, `SIGNORE_CLIENT_ID`, and `SIGNORE_CLIENT_SECRET`. HashiCorp confirmed the incident in [HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844), reported no evidence that the root `Signore1` signing key or published releases were compromised, and on 9 December suspended hosted **HCP Terraform** services after identifying unauthorized access within the SaaS environment.

---

## 1. Foundations: Why Bot Accounts and CI Secrets Matter

Modern infrastructure-as-code (IaC) and secrets-management ecosystems rely on automated continuous integration (CI) pipelines to build, test, and cryptographically sign binaries and Terraform providers.

### Key Systems and Organizations
* **HashiCorp (an IBM company):** Creator of Terraform, Vault, Consul, Packer, Nomad, and Boundary. HashiCorp distributes open-source and enterprise binaries via `releases.hashicorp.com`, IBM Passport Advantage, and the Terraform Registry.
* **HCP Terraform:** HashiCorp's hosted SaaS control plane (formerly Terraform Cloud) that manages remote state, workspace variables, cloud provider credentials, and automated `plan`/`apply` runs.
* **Signore:** HashiCorp's internal cryptographic signing service. CI pipelines authenticate to Signore using client credentials (`SIGNORE_CLIENT_ID` and `SIGNORE_CLIENT_SECRET`) to request signatures backed by root signing keys such as `Signore1`.
* **GitHub Machine-User Bot Accounts:** Long-lived GitHub user accounts (`hc-github-team-secure-vault-core`, created April 2021; and `hashibot-web`, created March 2020) used with personal access tokens (PATs) to sync commits, merge updates, and publish plugin releases—distinct from short-lived, permission-scoped GitHub Apps.

| Party | Role and effect in this incident |
|---|---|
| **HashiCorp** | Detected malicious CI activity on 5 December 2026; published bulletin `HCSEC-2026-64` on 7 December; restricted new releases; verified `Signore1` and published release integrity; suspended HCP Terraform on 9 December after detecting unauthorized SaaS access and notified a small subset of affected customers. |
| **Compromised Bot Accounts** | `hc-github-team-secure-vault-core` and `hashibot-web` pushed malicious branches and workflow/test payloads across 12 repositories; legitimate syncs to `vault` `main` had stopped after 4 December 23:01 UTC. |
| **Aikido Security** | Disclosed on 7 December 2026 that CI secrets—including release keys, Signore client credentials, Artifactory/Registry sync tokens, and a Vercel token—had left HashiCorp's CI environment across at least six repositories. |
| **StepSecurity** | Reconstructed the 80-minute attack timeline from GitHub public events, commit objects, and workflow-run metadata, identifying 30 attacker files across 34 commits and 100+ workflow runs. |
| **Terraform & Vault Users** | Self-managed/on-premises users were declared out of scope and unaffected; HCP Terraform SaaS users faced service suspension and were advised to audit logs and prepare credential rotations. |

| Term | Meaning in this incident |
|---|---|
| **Machine User** | A standard GitHub user account operated by automation via PATs rather than a scoped GitHub App installation. |
| **Go `init()` Hook** | A package-level initialization function in Go that executes automatically before `Test*` functions whenever `go test` runs a package. |
| **Secret Masking Bypass** | Encoding sensitive environment variables (e.g., Base64 or hex) before printing to CI logs so GitHub Actions' literal-string redaction filter fails to mask them. |
| **OIDC Workload Identity** | Short-lived cloud tokens minted dynamically by GitHub Actions (`id-token: write`) for AWS, Azure, or GCP without static cloud keys. |
| **`secrets: inherit`** | A GitHub Actions directive passing all repository and organization secrets from a caller workflow into a reusable workflow (`uses:`). |
| **`.terraform.lock.hcl`** | Terraform's dependency lock file pinning exact provider versions and cryptographic checksums (`h1:` / `zh:`) to prevent supply-chain drift. |

---

## 2. Deep Technical Mechanism: Adaptive CI Exploitation and Escalation

Unlike a single-shot malicious commit, the 5 December 2026 CI intrusion demonstrated rapid, interactive attacker adaptation when platform controls and workflow security checks pushed back.

### Step 1: Machine-User Compromise & Anomalous Commit Metadata
The attackers operated two long-lived machine accounts (`hc-github-team-secure-vault-core` and `hashibot-web`) concurrently—creating branches and pushing payloads within 13 seconds of each other.
* **Excessive Standing Privileges:** Public event history showed `hc-github-team-secure-vault-core` normally pushed sync commits directly to `hashicorp/vault` `main` and `release/2.2.x` branches and published releases for `vault-plugin-auth-jwt` and `vault-plugin-auth-kubernetes`.
* **Untapped Direct-Push Access:** Rather than modifying `main` or `release/*` directly (which would trigger immediate diff review), the attacker created short-lived `probe-*` branches to harvest CI secrets.
* **Author Email Anomaly:** StepSecurity noted that attacker commits from the Vault bot carried an `@ibm.com` author email that appears on zero default-branch commits across GitHub, whereas the legitimate bot's `@hashicorp.com` address appeared on ~17,000 commits.

### Step 2: Seven Payloads in 80 Minutes (Dec 5, 13:59–15:21 UTC)
StepSecurity's reconstruction from GitHub's Events API and commit objects shows six technique pivots in roughly 80 minutes:

1. **Wave 1 — Named Secrets to Ephemeral Tunnel (`probe-6223`, 13:59 UTC):**
   * Created branch `probe-6223-vault-31` in `hashicorp/vault` and ran a disguised `docs-check` workflow for 7 seconds.
   * Read eight named secrets (AWS CI keys, three Artifactory credentials, `ELEVATED_GITHUB_TOKEN`, Consul license) and attempted to `POST` them to a `localhost.run` tunnel (`196135808be492.app.lhr[.]life`) with `|| true` to mask network failures, deleting the branch two minutes later.
2. **Wave 2 — Full Environment Dump, OIDC Minting, and Go `init()` Bypass (`probe-6404`, 14:07–14:26 UTC):**
   * In `terraform-provider-azurerm` (and shortly after in `aws`, `google`, and `google-beta`), the attacker's workflow dumped `toJSON(secrets)`, `github.token`, and the environment to `http://32.197.127[.]15:8443`, while requesting GitHub OIDC tokens for AWS, Azure, and HashiCorp's GCP workload identity pool.
   * When push-triggered workflow jobs failed to start, the attacker opened **PR #34090** and added a Go test file (`zz_probe_6404_test.go`) containing an `init()` function.
   * **Audit-Check Disconnect:** HashiCorp's `workflow-zizmor` check inside *"Workflow Security Audit"* flagged and failed the PR's workflow changes, **but did not block the sibling *"Provider Tests"* job**. Because `go test` executes `init()` automatically on package startup, *"Provider Tests"* ran the attacker's Go code three times—exfiltrating `ARM_*`, `AZURE_*`, `AWS_*`, `GOOGLE*`, and `/home/runner/work/_temp/` token files and printing a Base64 copy prefixed with `PROBE6404B:`.
3. **Wave 3 — Self-Hosted Runners & Private Reusable Workflow (`probe-6518`, 14:21 UTC+):**
   * Both bots targeted `vault` and `consul` within 13 seconds of each other, probing self-hosted runners and HashiCorp's internal CI Vault.
   * One payload referenced a branch inside the private `hashicorp/vault-enterprise` repository as a reusable workflow using `secrets: inherit`.
4. **Canary & Network-Free Pivot:**
   * After GitHub held three provider runs (`action_required` for manual approval at 14:16 UTC and a fourth at 15:15 UTC), the attacker executed a harmless `"echo hello"` canary workflow to verify unapproved execution before pivoting to **network-free exfiltration** (encoding secrets in Base64/hex into workflow logs and artifacts).
   * Later that evening (16:46–16:49 UTC+ and Wave 7), the attacker resumed outbound exfiltration via a `dev-portal` workflow and Vercel preview builds.

### Step 3: Signing Client Credentials vs. `Signore1` Root Key
Aikido Security's inspection of run logs confirmed that secrets exited CI across at least six repositories (`vault`, `packer`, `dev-portal`, `terraform-provider-aws`, `terraform-provider-google`, and `terraform-provider-azurerm`), including:
* `HC_RELEASES_KEY_PROD` and `HC_RELEASES_KEY_STAGING`
* `SIGNORE_CLIENT_ID` and `SIGNORE_CLIENT_SECRET`
* Terraform Registry sync tokens, Artifactory tokens, GitHub tokens, and a Vercel API token

Crucially, HashiCorp's 8 December forensic update distinguished **client authentication credentials** from the **root signing key**: HashiCorp reported that its investigation into `Signore1` was complete with **no evidence that `Signore1` was compromised or exfiltrated**, and no unauthorized successful release-signing activity occurred between 4 and 8 December.

### Step 4: Escalation to HCP Terraform (Dec 9–11)
On 9 December 2026 (16:13 UTC), HashiCorp disclosed that unauthorized access had been identified inside the hosted **HCP Terraform** environment (and HCP Waypoint). HashiCorp immediately suspended HCP Terraform APIs, UI, and remote runs for security hardening. By 11 December (18:25 UTC), HashiCorp confirmed a small subset of customers had been directly impacted and notified, while services remained offline pending restoration.

---

## 3. Architectural Visuals (SVGs & Mermaid)

The architecture diagram below maps the end-to-end attack path from machine-user compromise through the 80-minute CI pivot, credential exposure, HCP Terraform suspension, and defender controls:

![HashiCorp CI Bot Compromise and HCP Terraform Incident](assets/HashiCorp-CI-Bot-Compromise-And-HCP-Terraform-Outage-Dec-2026.svg)

*Figure 1: End-to-end overview of the December 2026 HashiCorp CI bot compromise (`HCSEC-2026-64`), adaptive payload progression, credential exposure vs. `Signore1` status, and HCP Terraform containment.*

### Adaptive CI Attack and Containment Flow

```mermaid
sequenceDiagram
    autonumber
    participant Attacker as Attacker (Compromised Bots)
    participant GH as GitHub Actions & PR Checks
    participant Runner as CI Runner / Go Test Env
    participant HCP as HCP Terraform SaaS

    Attacker->>GH: Push probe-6223 to vault (named secrets to app.lhr.life)
    GH->>Runner: Execute docs-check workflow (7s)
    Attacker->>GH: Open PR #34090 with workflow + zz_probe_6404_test.go
    GH-->>Attacker: workflow-zizmor fails audit check
    GH->>Runner: Provider Tests still runs Go init() and dumps OIDC/env
    GH-->>Attacker: Hold subsequent provider runs (action_required)
    Attacker->>GH: Run "echo hello" canary and pivot to Base64 logs/artifacts
    Note over GH,HCP: Dec 7-9: HCSEC-2026-64 issued, releases paused, HCP Terraform suspended
    Attacker->>HCP: Unauthorized access detected in hosted HCP Terraform
    HCP-->>Attacker: Full SaaS suspension and customer notification
```

---

## 4. Production Implementations & Hardening Recipes

### 1. Enforcing Immutable Terraform Lockfiles in CI
Prevent unverified or post-compromise provider upgrades by locking hashes for all target platforms and enforcing `-lockfile=readonly` in CI pipelines:

```bash
# Generate or update .terraform.lock.hcl for local + CI architectures
terraform providers lock \
  -platform=linux_amd64 \
  -platform=linux_arm64 \
  -platform=darwin_arm64

# In CI/CD: fail immediately if any provider checksum or version drifts
terraform init -lockfile=readonly -input=false
```

### 2. Hardening GitHub Actions Against Egress & Mutable Tags
Pin every action—including HashiCorp's own actions—to an immutable 40-character commit SHA, and enforce outbound network allowlisting with `step-security/harden-runner`:

```yaml
name: hardened-terraform-plan
on:
  pull_request:
    branches: [main]

permissions:
  contents: read
  id-token: write

jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
      - name: Harden Runner Egress
        uses: step-security/harden-runner@f086349557272971341763512437269253054710 # v2.10.2
        with:
          egress-policy: block
          allowed-endpoints: >
            github.com:443
            objects.githubusercontent.com:443
            registry.terraform.io:443
            releases.hashicorp.com:443

      - name: Checkout
        uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2

      - name: Setup Terraform (SHA-pinned)
        uses: hashicorp/setup-terraform@b9cd54a3c349d3f38e8881555d616cedced69876 # v3.1.2
        with:
          terraform_version: "1.9.8"

      - name: Terraform Init (Read-Only Lockfile)
        run: terraform init -lockfile=readonly -input=false
```

### 3. Detecting Go `init()` Hooks and Anomalous Commit Authors in CI
Block PRs that introduce unexpected `init()` functions in `*_test.go` files or commits whose author email domain deviates from expected organization/bot identities:

```bash
#!/usr/bin/env bash
set -euo pipefail

BASE_REF="${1:-origin/main}"

# 1. Flag new Go init() functions in test files on the PR diff
if git diff "${BASE_REF}...HEAD" -- '*_test.go' | grep -E '^\+\s*func init\('; then
  echo "ERROR: New func init() detected in Go test file; requires security review." >&2
  exit 1
fi

# 2. Verify commit author emails match approved domains
while IFS= read -r email; do
  if [[ ! "${email}" =~ @(hashicorp\.com|users\.noreply\.github\.com)$ ]]; then
    echo "WARNING: Anomalous commit author email detected: ${email}" >&2
  fi
done < <(git log "${BASE_REF}..HEAD" --format='%ae')
```

---

## 5. Impact, Real-World Edge Cases & Gotchas

* **Audit Check Failures Without Job Gating:** In `terraform-provider-azurerm` PR `#34090`, `workflow-zizmor` correctly failed the *"Workflow Security Audit"* check, yet GitHub branch rules allowed the sibling *"Provider Tests"* job to execute in parallel—giving the attacker's `init()` code access to runner secrets. Security linters must be **mandatory prerequisite gates** (`needs: [security-audit]`), not parallel advisory checks.
* **Literal Secret Masking Is Not Exfiltration Prevention:** GitHub Actions masks exact secret strings in logs, but encoding secrets with `base64` or `xxd` defeats literal matching. Without egress filtering and artifact/log access controls, attackers do not even need outbound internet access to steal secrets.
* **Machine Users vs. GitHub Apps:** Long-lived PATs tied to machine-user accounts survive across years without automatic token rotation or granular repository-level installation boundaries.

| Common Claim | Technical Reality |
|---|---|
| **"HashiCorp's `Signore1` root signing key was stolen."** | Client credentials (`SIGNORE_CLIENT_ID`, `SIGNORE_CLIENT_SECRET`) and `HC_RELEASES_KEY_PROD`/`STAGING` leaked from CI logs; HashiCorp's 8 Dec forensic review found no evidence `Signore1` itself was compromised or exfiltrated. |
| **"Published Terraform providers and Vault binaries are trojanized."** | HashiCorp verified official `releases.hashicorp.com`, IBM Passport Advantage, and Terraform Registry releases (including AWS, Azure, GCP providers and Vault binaries) and found no evidence of tampering. |
| **"Self-hosted Vault and Terraform deployments are breached."** | Self-managed/on-premises Vault, Terraform, Packer, Boundary, Consul, and Nomad are out of scope and unaffected; the 9 Dec unauthorized access occurred in hosted **HCP Terraform**. |
| **"GitHub secret masking blocks workflow log theft."** | Masking only redacts raw secret strings; Base64/hex encoding (e.g. `PROBE6404B:`) bypasses redaction completely. |

---

## 6. Practical Adoption Blueprint & Verification Checklist

1. **Pin Dependencies to Pre-5 December 2026 Versions:**
   * Verify your `.terraform.lock.hcl` and CI toolchains against known pre-incident releases noted by StepSecurity:
     * `terraform-provider-aws` `v6.75.0` (3 Dec)
     * `terraform-provider-azurerm` `v5.16.0` (3 Dec)
     * `terraform-provider-google` / `google-beta` `v8.12.0` (17 Nov)
     * `terraform-provider-hcp` `v0.115.0` (22 Oct)
     * `Consul` `v2.1.1` (1 Dec), `Vault` `v2.2.2` (12 Nov)
   * Pause Dependabot/Renovate auto-merges for HashiCorp dependencies until HashiCorp lifts release restrictions and confirms full credential rotation.
2. **Hunt `HCSEC-2026-64` Indicators of Compromise (IOCs):**
   * Search DNS, proxy, and firewall logs for:
     * `154.192.25[.]245`
     * `32.197.127[.]15`
     * `84.75.40[.]249`
     * `euploading[.]com`
     * `app.lhr[.]life` (specifically `196135808be492.app.lhr[.]life`)
3. **Rotate HCP Terraform & Cloud Integration Credentials:**
   * If you use HCP Terraform, audit AWS CloudTrail, Azure Activity Logs, and GCP Cloud Audit Logs for anomalous OIDC/service-principal usage, and rotate workspace API tokens and static cloud keys.
4. **Eliminate Standing Machine-User PATs:**
   * Migrate bot automation to GitHub Apps with short-lived installation tokens and strict repository/branch scoping.

---

## 7. Timeline and Current State

| Date (2026) | Event |
|---|---|
| **4 Dec (23:01 UTC)** | Last legitimate sync commit from `hc-github-team-secure-vault-core` to `hashicorp/vault` `main`. |
| **5 Dec (13:59–15:21 UTC)** | Attackers push 7 payload variants across 12 HashiCorp repos in ~80 minutes, followed by evening `dev-portal`/Vercel exfiltration. |
| **7 Dec (18:51 UTC)** | HashiCorp publishes `HCSEC-2026-64`, restricts new releases, and publishes 5 IOCs; Aikido Security and StepSecurity publish technical analyses. |
| **8 Dec (03:12–03:14 UTC)** | HashiCorp deletes attacker branches across `consul`, `enos`, `packer`, `terraform-provider-google`, `vault`, and `dev-portal`. |
| **8 Dec (21:49 UTC)** | HashiCorp updates `HCSEC-2026-64`: no evidence `Signore1` was exfiltrated, no unauthorized signing Dec 4–8, Vault binaries verified intact. |
| **9 Dec (16:13 UTC)** | HashiCorp identifies unauthorized access in **HCP Terraform** and suspends HCP Terraform SaaS services; self-managed products confirmed unaffected. |
| **11 Dec (18:25 UTC)** | HashiCorp confirms a small subset of HCP Terraform customers were impacted and notified directly; HCP Terraform remains suspended for hardening. |

---

## 8. Primary Sources & References

1. [HashiCorp Security Bulletin HCSEC-2026-64: Security Update Regarding HashiCorp CI Systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) — Official HashiCorp advisory covering the 5 December CI compromise, `Signore1` forensic findings, IOCs, and the 9 December HCP Terraform suspension.
2. [StepSecurity: Seven Payloads in 80 Minutes: How the HashiCorp CI Attacker Adapted When Their Workflows Were Held](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline) — Detailed forensic reconstruction from GitHub public events, commit objects, and workflow metadata.
3. [Aikido Security: Stolen HashiCorp release keys put Terraform and Vault users at risk](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk) — Independent disclosure and analysis of exfiltrated CI secrets (`HC_RELEASES_KEY_PROD`, `SIGNORE_CLIENT_ID`/`SECRET`, Artifactory, Registry, and Vercel tokens).

### Source Context

| Source | Date | Scope & Provenance |
|---|---|---|
| `HCSEC-2026-64` (HashiCorp Discuss) | 7–11 Dec 2026 | Primary vendor advisory; official scope, IOCs, release integrity, and SaaS suspension status. |
| StepSecurity Threat Intel Blog | 7–9 Dec 2026 | Independent metadata & commit-object forensics (no private run logs downloaded). |
| Aikido Security Blog | 7–10 Dec 2026 | Independent CI run-log analysis of exfiltrated secrets and affected repositories. |

---

**Related:**
- [LiteLLM-1.107.0-Supply-Chain-Compromise-Oct-2026](LiteLLM-1.107.0-Supply-Chain-Compromise-Oct-2026.md) — CI/CD credential harvesting and downstream package supply-chain compromise mechanics.
- [Cursor-Claude-Code-Extension-Supply-Chain-Attack-Nov-2026](Cursor-Claude-Code-Extension-Supply-Chain-Attack-Nov-2026.md) — Supply-chain abuse of trusted developer tooling and automated credential exfiltration.
- [Polymarket-DebugBear-Supply-Chain-Attack-Oct-2026](Polymarket-DebugBear-Supply-Chain-Attack-Oct-2026.md) — Upstream vendor compromise and rapid containment lessons in production environments.
- [GitLab-Regex-Compiler-RCE-Oct-2026](GitLab-Regex-Compiler-RCE-Oct-2026.md) — Source-control and CI platform security boundaries and vulnerability impact.
