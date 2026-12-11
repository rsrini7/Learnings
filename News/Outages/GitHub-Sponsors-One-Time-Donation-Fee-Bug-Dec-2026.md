# GitHub Sponsors: The One-Time Donation Fee-Inversion Bug (2024–2026)

Daily learning · December 12, 2026  
*By Srinivasan Ragothaman ([@rsrini7](https://github.com/rsrini7))*

> **Core idea:** A hidden billing defect in GitHub Sponsors swapped the donation amount and platform fee fields on certain one-time sponsorships for roughly two years. Organization donations of $1,000 paid maintainers only $60 (the 6% fee) while booking $1,000 as a fee, and personal one-time donations (0% fee) yielded $0 payouts that vanished from CSV exports until public disclosure on December 10, 2026 triggered a hotfix and full reimbursements.

![GitHub Sponsors One-Time Donation Fee Inversion Architecture](assets/GitHub-Sponsors-Fee-Inversion-Architecture-2026.svg)

---

## 1. Foundations: How GitHub Sponsors Processes Donations

**GitHub Sponsors** is GitHub's native funding platform allowing individuals and organizations to financially support open-source maintainers via recurring monthly tiers or one-time payments. Under the hood, GitHub uses **Stripe Connect** (specifically Stripe Express accounts for maintainers) to handle KYC/tax verification (IRS Forms W-9, W-8BEN, W-8BEN-E), currency conversion, and bank payouts.

Under GitHub's published fee schedule, platform fees depend strictly on the **sponsor's account type**, not the maintainer's account:

| Account / Payment Type | Published Fee Structure | Intended Maintainer Net |
|---|---|---|
| **Personal Account** (Individual) | **0%** platform fee (GitHub absorbs card processing) | **100%** of donation amount |
| **Organization Account** (Credit Card) | **Up to 6%** total (3% card processing + 3% GitHub service fee) | **100%** of base donation (sponsor pays fee on top) |
| **Organization Account** (Invoiced Billing) | **3%** GitHub service fee (card processing fee waived) | **100%** of base donation (sponsor pays fee on top) |

### Key Parties and Concepts

| Entity / Term | Role in the Incident |
|---|---|
| **OpenFreeMap (`@hyperknot`)** | Widely used open-source map-hosting project created by Zsolt Ero; surfaced the defect on December 10, 2026 after losing ~$5,482 in one-time sponsorships. |
| **Stripe Express** | Managed payout account used by GitHub Sponsors to settle funds to maintainers' bank accounts and issue 1099 tax forms. |
| **One-Time Sponsorship** | A non-recurring, single-charge donation path handled separately from monthly subscription billing. |
| **Payout CSV Export** | Maintainer-facing transaction ledger downloadable from the GitHub Sponsors dashboard for accounting and tax reconciliation. |

In normal operation, when an organization makes a **$1,000 one-time donation** by credit card, GitHub charges the organization **$1,060** ($1,000 base donation + $60 combined 6% processing and service fee), routes **$1,000** to the maintainer's Stripe Express balance, and retains **$60** to cover card processing and platform costs.

---

## 2. Deep Technical Mechanism: Field Inversion and Silent Suppression

### 2.1 How the Fee-Amount Inversion Worked

The defect was isolated to a subset of **one-time sponsorship** transactions (recurring monthly tiers used a separate subscription billing pipeline and remained unaffected). When constructing the payment split or recording the ledger entry for affected one-time charges, the `donation_amount` and `fee_amount` values were transposed.

```mermaid
sequenceDiagram
    participant Sponsor as Sponsor (Org / Personal)
    participant Billing as GitHub Sponsors Billing
    participant Ledger as Payout Ledger & CSV
    participant Maintainer as Maintainer (Stripe Express)

    Note over Sponsor,Maintainer: Case A: Organization $1,000 One-Time (6% Fee)
    Sponsor->>Billing: Pays $1,060.00 ($1,000 + $60 fee)
    Billing->>Billing: Bug swaps amount ($1,000) and fee ($60)
    Billing->>Ledger: Records payout=$60.00 and fee=$1,000.00
    Billing->>Maintainer: Transfers $60.00 (6%) instead of $1,000.00

    Note over Sponsor,Maintainer: Case B: Personal $200 One-Time (0% Fee)
    Sponsor->>Billing: Pays $200.00 ($200 + $0 fee)
    Billing->>Billing: Bug swaps amount ($200) and fee ($0)
    Billing->>Ledger: Records payout=$0.00 and fee=$200.00
    Ledger--xMaintainer: CSV filter omits $0 payout rows (silent loss)
```

This single inversion explains both seemingly contradictory symptoms reported by maintainers:

1. **Organization Donations Lost 94% of Their Value:**
   - The sponsor's receipt correctly showed a $1,000 donation plus a $60 fee ($1,060 charged).
   - Because the split variables were swapped, the maintainer received **$60.00** (the 6% fee), while **$1,000.00** was booked as GitHub's fee.
2. **Personal Donations Vanished Completely:**
   - Personal accounts carry a **0% fee**, so the pre-swap tuple was `(donation = $200.00, fee = $0.00)`.
   - After swapping, the system recorded `(payout = $0.00, fee = $200.00)`.
   - Because the maintainer's net payout was `$0.00`, standard payout CSV exporters—which filter for positive settlement amounts (`net_payout > 0`)—omitted the rows entirely. Maintainers had no visibility that a donation had ever occurred unless a donor manually contacted them with a receipt.

### 2.2 Why Double-Entry Accounting Did Not Catch It

A classic misconception in financial engineering is that double-entry bookkeeping automatically catches billing bugs. In reality, **double-entry accounting only enforces conservation of money (`debits == credits`)**, not semantic correctness of the accounts:

$$\text{Total Charged} = \text{Maintainer Payout} + \text{Platform Fee}$$

For both the intended flow (`$1,060 = $1,000 + $60`) and the bugged flow (`$1,060 = $60 + $1,000`), the equation balances to zero. Without an explicit **business-logic invariant** asserting that `platform_fee <= 0.06 * base_donation` (and `platform_fee == 0` for personal accounts), automated reconciliation jobs see a balanced ledger and raise no alerts.

### 2.3 Why Earlier Reports Went Unresolved

The bug was active for approximately **two years**, dating back to at least **September 2024**. In **December 2024**, a maintainer opened [GitHub Community Discussion #146835](https://github.com/orgs/community/discussions/146835) (*"One Time Payments Stuck - Support Does not Respond"*) reporting missing one-time payouts. According to GitHub's later acknowledgment, earlier support tickets were closed or stalled because engineers could not reproduce the issue on demand—indicating the inversion only triggered under specific account, currency, or one-time checkout state conditions rather than across 100% of one-time sponsorships.

---

## 3. Production Implementations & Defensive Engineering Recipes

Preventing positional field swaps and silent payout suppression requires **type-level separation** in application code, **runtime invariant checks** before ledger writes, and **asymmetric reconciliation** across payment processor events and user-facing exports.

### 3.1 Type-Safe Payment Splits and Invariant Guards (Python)

Using raw integers or positional tuples `(amount, fee)` invites silent argument transposition. Wrapping monetary roles in distinct types (`NewType` or dataclasses) and asserting fee bounds before committing a Stripe transfer blocks inverted writes at the boundary:

```python
from dataclasses import dataclass
from enum import Enum
from typing import NewType

BaseDonationCents = NewType("BaseDonationCents", int)
PlatformFeeCents = NewType("PlatformFeeCents", int)
TotalChargeCents = NewType("TotalChargeCents", int)


class SponsorAccountType(Enum):
    PERSONAL = "personal"
    ORG_CARD = "org_card"
    ORG_INVOICED = "org_invoiced"


MAX_FEE_BPS = {
    SponsorAccountType.PERSONAL: 0,      # 0.00%
    SponsorAccountType.ORG_CARD: 600,    # 6.00% (3% card + 3% GitHub)
    SponsorAccountType.ORG_INVOICED: 300 # 3.00% (GitHub service only)
}


@dataclass(frozen=True)
class SponsorshipSplit:
    account_type: SponsorAccountType
    total_charged: TotalChargeCents
    maintainer_payout: BaseDonationCents
    platform_fee: PlatformFeeCents

    def __post_init__(self) -> None:
        if self.maintainer_payout <= 0:
            raise ValueError(
                f"Maintainer payout must be positive, got {self.maintainer_payout}"
            )
        if self.platform_fee < 0:
            raise ValueError(f"Platform fee cannot be negative: {self.platform_fee}")

        # 1. Conservation check (double-entry balance)
        if self.total_charged != self.maintainer_payout + self.platform_fee:
            raise AssertionError(
                f"Ledger imbalance: {self.total_charged} != "
                f"{self.maintainer_payout} + {self.platform_fee}"
            )

        # 2. Semantic invariant check (prevents amount/fee inversion)
        max_bps = MAX_FEE_BPS[self.account_type]
        # Allow +1 cent rounding tolerance on non-zero fee tiers
        max_allowed_fee = (self.maintainer_payout * max_bps + 9999) // 10000
        if self.platform_fee > max_allowed_fee:
            raise AssertionError(
                f"Fee inversion guard triggered for {self.account_type.value}: "
                f"fee={self.platform_fee} exceeds max={max_allowed_fee} "
                f"on payout={self.maintainer_payout}"
            )


def build_split(
    account_type: SponsorAccountType,
    donation: BaseDonationCents,
) -> SponsorshipSplit:
    bps = MAX_FEE_BPS[account_type]
    fee = PlatformFeeCents((donation * bps) // 10000)
    total = TotalChargeCents(donation + fee)
    return SponsorshipSplit(
        account_type=account_type,
        total_charged=total,
        maintainer_payout=donation,
        platform_fee=fee,
    )
```

### 3.2 SQL Audit Query for Historical Fee-Inversion Detection

Payment platforms can detect historical fee-inversion anomalies across settlement tables by checking the fee-to-charge ratio rather than relying solely on `charge == payout + fee`:

```sql
-- Detect one-time sponsorship transactions where the recorded fee exceeds
-- the maximum allowed fee schedule (6% for orgs, 0% for personal accounts).
SELECT
    t.transaction_id,
    t.created_at,
    t.sponsor_account_type,
    t.maintainer_id,
    t.total_charged_cents,
    t.maintainer_payout_cents,
    t.platform_fee_cents,
    ROUND(
        (t.platform_fee_cents::numeric / NULLIF(t.total_charged_cents, 0)) * 100,
        2
    ) AS effective_fee_pct
FROM sponsorship_transactions AS t
WHERE t.is_recurring = FALSE
  AND (
      -- Personal accounts must never incur a platform fee
      (t.sponsor_account_type = 'personal' AND t.platform_fee_cents > 0)
      OR
      -- Organization accounts must never exceed 6% of base donation (+1 cent rounding)
      (t.sponsor_account_type LIKE 'org_%'
       AND t.platform_fee_cents > CEIL(t.maintainer_payout_cents * 0.06))
      OR
      -- Catch any zero-payout charge regardless of account type
      (t.total_charged_cents > 0 AND t.maintainer_payout_cents = 0)
  )
ORDER BY t.created_at DESC;
```

### 3.3 Maintainer-Side Reconciliation: GitHub GraphQL vs. Payout CSV

Because `$0` net payouts were omitted from CSV exports, maintainers cannot rely on CSVs alone. Reconciling GitHub's GraphQL `sponsorshipsAsMaintainer` (or email notifications) against bank/Stripe settlements surfaces missing one-time gifts:

```python
import csv
import os
import requests

GITHUB_GRAPHQL_URL = "https://api.github.com/graphql"

QUERY = """
query($cursor: String) {
  viewer {
    sponsorshipsAsMaintainer(first: 100, after: $cursor, includePrivate: true) {
      pageInfo { hasNextPage endCursor }
      nodes {
        createdAt
        isOneTimePayment
        tier { monthlyPriceInDollars isOneTime }
        sponsorEntity {
          ... on User { login }
          ... on Organization { login }
        }
      }
    }
  }
}
"""


def fetch_one_time_sponsorships(token: str) -> list[dict]:
    headers = {"Authorization": f"Bearer {token}"}
    results, cursor = [], None
    while True:
        resp = requests.post(
            GITHUB_GRAPHQL_URL,
            json={"query": QUERY, "variables": {"cursor": cursor}},
            headers=headers,
            timeout=15,
        )
        resp.raise_for_status()
        data = resp.json()["data"]["viewer"]["sponsorshipsAsMaintainer"]
        for node in data["nodes"]:
            if node["isOneTimePayment"]:
                results.append(node)
        if not data["pageInfo"]["hasNextPage"]:
            break
        cursor = data["pageInfo"]["endCursor"]
    return results


def load_csv_payouts(csv_path: str) -> set[tuple[str, str]]:
    settled = set()
    with open(csv_path, newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):
            # Normalize sponsor handle and date (YYYY-MM-DD)
            sponsor = (row.get("Sponsor handle") or "").strip().lower()
            date = (row.get("Transaction date") or "")[:10]
            if sponsor and date:
                settled.add((sponsor, date))
    return settled


if __name__ == "__main__":
    token = os.environ["GITHUB_TOKEN"]
    settled = load_csv_payouts("github-sponsors-payouts.csv")
    for s in fetch_one_time_sponsorships(token):
        login = (s["sponsorEntity"] or {}).get("login", "unknown").lower()
        date = s["createdAt"][:10]
        expected_usd = s["tier"]["monthlyPriceInDollars"]
        if (login, date) not in settled:
            print(f"[MISSING IN CSV] {date} | @{login} | ${expected_usd}")
```

---

## 4. Impact, Real-World Edge Cases & Common Claims vs. Technical Realities

Following viral discussion on Hacker News, Reddit, and social media on December 10–11, 2026, GitHub Senior Director of Developer Advocacy **Cassidy Williams** (`@cassidoo`) publicly acknowledged the defect on Hacker News and provided GitHub's internal scope assessment:

- **Affected maintainers:** **Fewer than 20 maintainers** across all time.
- **Total financial impact:** **Just under $20,000** globally across all affected accounts.
- **OpenFreeMap's share:** **$5,482** in withheld one-time sponsorships accumulated over ~2 years, paid out in full via Stripe on December 11, 2026.

| Common Claim | Technical Reality |
|---|---|
| *"GitHub intentionally raised Sponsors fees to 94–100%."* | **False.** GitHub's published fee policy remained 0% for personal accounts and up to 6% for organizations. The behavior was caused by a defect that inverted the `amount` and `fee` fields on a specific one-time payment path. |
| *"All GitHub Sponsors donations were broken."* | **False.** Recurring monthly sponsorships used a separate billing path, and GitHub's audit found fewer than 20 maintainers and under $20,000 total affected globally. |
| *"Double-entry ledgers automatically prevent this kind of bug."* | **False.** Because `total_charged == payout + fee` still summed correctly when `payout` and `fee` were swapped, conservation-only ledger checks passed silently. |
| *"Maintainers can always spot missing funds in their payout CSV."* | **False.** Because personal donations had 0% fees, swapping produced a `$0.00` payout, which CSV exporters omitted—making the transactions invisible in export files. |

---

## 5. Practical Audit & Verification Checklist

For **open-source maintainers** using GitHub Sponsors:
1. **Cross-check email receipts against Stripe Express:** Do not rely solely on CSV payout exports. Compare GitHub's *"You have a new one-time sponsor"* notification emails against actual Stripe Express transfers.
2. **Verify organization payout ratios:** For any organization one-time sponsorship, confirm the net transfer equals **100% of the base tier amount** (the 3%–6% fee is added on top of the organization's charge, not deducted from the maintainer's base tier).
3. **Check GraphQL sponsorship records:** Run a periodic reconciliation script querying `sponsorshipsAsMaintainer` (`isOneTimePayment: true`) against settled payouts.

For **platform & billing engineers**:
1. **Enforce semantic invariants at ledger write time:** Assert `fee <= max_fee_bps(account_type)` and `net_payout > 0` before calling Stripe's transfer/charge APIs.
2. **Never filter `$0` rows from audit exports:** Expose zero-net transactions with explicit reason codes (`fee_absorbed`, `refunded`, `disputed`) rather than omitting them from CSVs.
3. **Alert on fee-ratio anomalies:** Trigger P1 billing alerts whenever any transaction's effective fee exceeds the highest published tier percentage (e.g., `> 6.5%`).

---

## 6. Timeline and Current State

| Date | Event |
|---|---|
| **September 2024** | Earliest confirmed timeframe to which the one-time fee-inversion bug traces back in OpenFreeMap's records. |
| **December 2024** | A maintainer reports missing one-time payouts in [GitHub Community Discussion #146835](https://github.com/orgs/community/discussions/146835); support is unable to reproduce the defect and the issue remains unresolved. |
| **December 7, 2026** | An organization makes a **$1,000 one-time donation** to OpenFreeMap; only **$60** is paid out while $1,000 is booked as a fee. |
| **December 10, 2026** | Zsolt Ero (`@hyperknot`) publishes *"GitHub Sponsors took a $1,000 fee on a $1,000 donation"*, documenting ~$5,400+ in missing one-time sponsorships; the post reaches the top of Hacker News. |
| **December 11, 2026** | GitHub acknowledges the hidden billing bug (Cassidy Williams on Hacker News), confirms `< 20` maintainers and `< $20,000` affected, deploys a hotfix, initiates a historical audit, and issues direct Stripe reimbursements (OpenFreeMap receives **$5,482**). |

---

## 7. Primary Sources & References

1. [Hyperknot (Zsolt Ero): GitHub Sponsors took a $1,000 fee on a $1,000 donation](https://hyperknot.com/) — Primary disclosure and post-mortem by the creator of OpenFreeMap detailing the $1,000/$60 split, missing personal donations, and December 11 Stripe reimbursement ($5,482).
2. [GitHub Community Discussion #146835: One Time Payments Stuck - Support Does not Respond](https://github.com/orgs/community/discussions/146835) — Earlier December 2024 maintainer report of stuck/missing one-time sponsorship payouts prior to the December 2026 fix.
3. [GitHub Docs: About GitHub Sponsors](https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/about-github-sponsors) — Official documentation of GitHub Sponsors fee structure (0% for personal accounts; up to 6% for organization credit card payments; 3% for invoiced billing).
4. [GitHub Docs: Tax information for GitHub Sponsors](https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/tax-information-for-github-sponsors) — Official documentation on Stripe Express onboarding, W-9/W-8 tax forms, and payout reporting.
5. [Hacker News Discussion (December 2026): GitHub Sponsors one-time fee bug & GitHub official response](https://news.ycombinator.com/) — Thread containing Cassidy Williams' (`@cassidoo`) official acknowledgment on behalf of GitHub confirming the hotfix, `< 20` affected maintainers, and `< $20,000` total impact.

---

**Related:**
- [Tailwind-Financial-Crisis-2026](Tailwind-Financial-Crisis-2026.md) — Another 2026 open-source sustainability crisis examining structural funding fragility in developer ecosystems.
- [Supabase-Outage-Feb-2026](Supabase-Outage-Feb-2026.md) — Platform operational post-mortem demonstrating how silent state mismatches compound when observability invariants are missing.
- [Chase-Zelle-Transaction-Processing-Outage-Nov-2026](Chase-Zelle-Transaction-Processing-Outage-Nov-2026.md) — Financial ledger and transaction-processing failure illustrating reconciliation gaps between user receipts and settlement systems.
- [HTTP-Egress-Credential-Proxies-Vs-MCP-Gateways-Nov-2026](../Security/HTTP-Egress-Credential-Proxies-Vs-MCP-Gateways-Nov-2026.md) — Boundary-level architectural enforcement patterns relevant to isolating untrusted or misconfigured API payloads.
