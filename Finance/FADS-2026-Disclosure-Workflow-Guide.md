# Foreign Assets of Small Taxpayers Disclosure Scheme, 2026 (FADS 2026): End-to-End Statutory Lifecycle & Portal Troubleshooting Architecture

Daily learning · Dec 4, 2026  
*By Srinivasan Ragothaman ([@rsrini7](https://github.com/rsrini7))*

> **Core Idea:** The Foreign Assets of Small Taxpayers Disclosure Scheme, 2026 (FADS 2026) provides a four-form statutory pathway (`Form 1 → Form 2 → ITNS 289 → Form 3 → Form 4`) to regularize eligible undisclosed foreign assets or foreign-sourced income and obtain immunity from penalty and prosecution under the Black Money Act, 2015. Completing it on the Income Tax e-Filing portal requires navigating statutory eligibility thresholds (Section 133), Section 135 payment deadlines and late-payment interest, corporate vs. non-corporate challan heads (`0020/115` vs. `0021/116`), asynchronous OLTAS / TIN 2.0 settlement, and single-submission Form 3 rules.

* **Statutory Basis:** [Chapter IV of the Finance Act, 2026 (Sections 130–144)](https://egazette.gov.in/WriteReadData/2026/271439.pdf#page=73) & FADS Rules, 2026
* **Payment Instrument:** Challan ITNS 289 — Major/Minor Head `0021` / `116` (Non-Corporate PANs) or `0020` / `115` (Corporate PANs)
* **Portal:** Income Tax e-Filing Portal (`eportal.incometax.gov.in`)

---

## Overview

The **Foreign Assets of Small Taxpayers Disclosure Scheme, 2026 (FADS 2026)** provides a structured, four-form statutory mechanism for eligible taxpayers to declare previously undisclosed foreign assets or foreign-sourced income (such as foreign brokerage holdings or foreign dividends), settle the determined tax, fee, and interest via **Challan ITNS 289**, and obtain formal immunity from penalty and prosecution under the Black Money (Undisclosed Foreign Income and Assets) and Imposition of Tax Act, 2015.

While the legal workflow is linear (**Form 1 → Form 2 → ITNS 289 → Form 3 → Form 4**), executing it on the Income Tax e-Filing portal requires strict attention to statutory deadlines, corporate vs. non-corporate challan heads, late-payment interest rules, and asynchronous **OLTAS / TIN 2.0** challan settlement.

![FADS 2026 Statutory Lifecycle & Troubleshooting Architecture](./assets/FADS-2026-Stages-And-Issues-Architecture.svg)

---

## Eligibility, Thresholds & Amounts Payable (Section 133)

Under [Section 133 of the Finance Act, 2026](https://egazette.gov.in/WriteReadData/2026/271439.pdf#page=73), the scheme (notified for the window **August 16, 2026 – December 31, 2026**) applies to two distinct categories of small-taxpayer declarations with different monetary ceilings and payment formulas:

| Category | Scope of Declaration | Monetary Ceiling | Amount Payable (Sec. 133) |
| :--- | :--- | :--- | :--- |
| **Category A** | **Undisclosed foreign assets** or **undisclosed foreign-sourced income** chargeable to tax in India | Aggregate FMV (as of Mar 31, 2026) + undisclosed income **≤ ₹1 crore** | **30% tax** on asset value / income **+ an additional amount equal to 100% of the tax** (**60% total**) |
| **Category B** | **Previously taxed or non-resident-era foreign assets** acquired from explained/taxed sources but omitted from ITR foreign-asset schedules | Aggregate value of specified assets **≤ ₹5 crore** | **Flat fee of ₹1,00,000 (₹1 lakh)** |

> **Exclusions & Residency Note:** Declarations exceeding the ₹1 crore / ₹5 crore thresholds or falling under statutory exclusions in Chapter IV (Sections 130–144) are ineligible. Verify residency status, asset valuation rules, and statutory exclusions directly against the [Finance Act, 2026](https://egazette.gov.in/WriteReadData/2026/271439.pdf#page=73) before filing Form 1.

---

## Part I — End-to-End Statutory Workflow (`Form 1 → Form 4`)

| Stage | Statutory Form / Instrument | Responsible Actor | Primary Action | Output Artifact |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Form No. 1** *(Declaration)* | Taxpayer | Disclose undisclosed foreign asset / income, valuation, and supporting schedules | Filed Form 1 PDF + ARN Receipt |
| **2** | **Form No. 2** *(Order of Determination)* | Prescribed Authority / CPC | Verify Form 1 eligibility and compute Tax, Fee, and Interest demand | Form 2 Order (`CPC/2026/FADS/...`) |
| **2A** | **Challan ITNS 289** *(e-Pay Tax)* | Taxpayer | Pay determined demand under `0021`/`116` (Non-Corporate PANs) or `0020`/`115` (Corporate PANs) | Challan Receipt (`CIN`, `BSR`, `Sl. No.`) |
| **3** | **Form No. 3** *(Intimation of Payment)* | Taxpayer | Link settled ITNS 289 challan against Form 2 order and e-Verify | Filed Form 3 PDF + ARN + Txn ID |
| **4** | **Form No. 4** *(Certificate of Declaration)* | Prescribed Authority / CPC | Reconcile payment and issue final immunity certificate | Form 4 Immunity Certificate |

---

### Stage 1 — Form No. 1 (*Declaration of Foreign Asset*)

* **Portal Path:** `e-File → Income Tax Forms → File Income Tax Forms → Forms as per other Acts → Form 1 of FADS 2026`
* **Key Actions:**
  1. Declare the undisclosed foreign asset or foreign-sourced income (e.g., foreign dividend income, foreign depository/custodial account) within the notified scheme window under Rule 4 of the FADS Rules, 2026.
  2. Enter jurisdiction/country details, custodian or entity particulars, fair market value / income quantum, and INR conversion figures.
  3. Attach required supporting statements and complete e-Verification (Aadhaar OTP, Bank Account EVC, or NetBanking).
* **Output Artifact:** **Filed Form 1 PDF** and **Acknowledgment Receipt Number (ARN)**.

---

### Stage 2 — Form No. 2 (*Order of Determination*)

* **Channel:** Issued by the Prescribed Authority / Centralized Processing Centre (CPC) via registered email and portal worklist (`CPC/2026/FADS/XXXXXXX`).
* **Key Actions:**
  1. CPC validates Form 1 disclosures against statutory eligibility criteria under Chapter IV of the Finance Act, 2026.
  2. Computes the exact payable components:
     * **Tax** (Section 133, Sl. 1)
     * **Fee** (Section 133, Sl. 2)
     * **Interest** (Section 135)
  3. Specifies the **Initial Due Date** under [Section 135 of the Finance Act, 2026](https://egazette.gov.in/WriteReadData/2026/271439.pdf#page=74): **two months from the end of the month in which Form 2 is received** (for example, if Form 2 is received in December 2026, the initial due date is `28-Feb-2027`).
  4. **Extended Payment Window (Section 135):** If payment is not completed by the initial due date, the declarant may pay within **up to two further months**, subject to simple interest at **1% per month or part of a month** on the unpaid amount. Missing the extended window forfeits scheme eligibility.
* **Output Artifact:** **Form 2 Order of Determination** and **Form 2 Acknowledgment**.

---

### Stage 2A — Challan ITNS 289 (*e-Pay Tax Settlement*)

* **Portal Path:** `e-File → e-Pay Tax → + New Payment → FADS 2026 [Challan ITNS 289]`
* **Tax Head Mapping (per [ITNS 289 FAQ](https://www.incometax.gov.in/iec/foportal/newdownloads/foreign%20assets%20of%20small%20taxpayers?mobile-app=1)):**
  * **Non-Corporate PANs:** **Major Head `0021`** (Income Tax — Other than Companies) / **Minor Head `116`** (FADS 2026)
  * **Corporate PANs:** **Major Head `0020`** (Corporation Tax) / **Minor Head `115`** (FADS 2026)
* **Key Actions:**
  1. Transcribe the exact figures from Form 2 into **(a) Tax**, **(b) Fee**, and **(c) Interest** (plus any applicable **1% per month/part-month** Section 135 interest if paying during the 2-month extended window).
  2. Settle via NetBanking, UPI, or Debit Card. Per the Income Tax Department's **ITNS 289 FAQ**, **payments made under an incorrect minor head cannot be corrected or refunded**—verify PAN category (`0021/116` vs. `0020/115`) and every digit before authorizing payment.
  3. Download the **Challan Receipt** immediately to capture the **CIN**, **BSR Code**, **Date of Deposit**, and **Challan Serial Number**.
* **Output Artifact:** **ITNS 289 Challan Receipt PDF**.

---

### Stage 3 — Form No. 3 (*Intimation of Payment*)

* **Portal Path:** `e-File → Income Tax Forms → File Income Tax Forms → Forms as per other Acts → Form 3 of FADS 2026` (Rule 7 of FADS Rules, 2026)
* **Critical Filing Rule (per [Form 3 User Manual](https://www.incometax.gov.in/iec/foportal/newdownloads/form3-um)):** Form 3 can be **submitted only once** and must be filed **only after full payment** of the determined demand plus any accrued Section 135 interest.
* **Form Sections & Timely vs. Late Payment Behavior:**
  1. **Part-A (*Basic Information*):** Verify pre-filled PAN, name, and address details, then click **Save**.
  2. **Part-B (*Timeline of Payment*) & Part-C (*Intimation of Payment*):**
     * The official **Form 3 User Manual** presents **Part-B** followed by **Part-C** (confirming the settled ITNS 289 challan row with `BSR Code`, `Date of Deposit`, `Sl. No. of Challan`, and `Amount Paid`).
     * **Timely Payment (on or before Initial Due Date):** When full payment is made by the initial due date, Row `2(iv)` (*Amount paid on or before initial due date*) reflects the settled ITNS 289 challan(s), reducing Row `2(v)` (labeled **`Outstanding Amount`** on the live portal) and Row `3` (labeled **`Outstanding Amount / Additional Interest`** on the live portal) to **`₹0.00`**.
     * **Late Payment (within the 2-month extended window):** Per the **Form 3 User Manual**, Row `2(v)` (**`Outstanding Amount`**) displays a **nonzero** initial outstanding amount and Row `3` (**`Outstanding Amount / Additional Interest`**) computes **1% per month or part-month** interest under Section 135 on that unpaid balance. Your ITNS 289 challan(s) in Part-C must cover **both the unpaid demand and that Row 3 interest** before submitting Form 3.
     * *(Practitioner UI note: If Row `2(iv)` still shows `₹0.00` in an active browser session after your challan has synced, see Issue #3 below for saving Part-C before re-opening Part-B.)*
  3. **Declaration:** Verify the linked Form 2 Order DIN (`CPC/2026/FADS/XXXXXXX`), Place, and Date, then click **Save → Preview → Proceed to E-Verify**.
* **Recommended Verification Method:** Select **Through Bank Account (EVC)** using a pre-validated, EVC-enabled bank account.
* **Output Artifact:** **Filed Form 3 PDF**, **ARN**, and **Transaction ID (`ITF...`)**.

---

### Stage 4 — Form No. 4 (*Certificate of Declaration*)

* **Channel:** Issued by the Prescribed Authority / CPC on the e-Filing portal and sent to the registered email address.
* **Statutory Timeline:** Within **1 month from the end of the month** in which Form 3 is furnished.
* **Practical Issuance Note:** For clean, fully reconciled CPC cases with zero balance due, **automated Form 4 issuance can occur within minutes of Form 3 e-Verification** (same-day issuance).
* **Key Actions:**
  1. CPC reconciles the Form 3 intimation against settled OLTAS / TIN 2.0 challan credits and confirms zero balance outstanding against Form 2.
  2. Issues **Form No. 4 (Certificate of Declaration)**, conferring statutory immunity from penalty and prosecution under the Black Money Act, 2015 in respect of the declared asset/income.
* **Output Artifact:** **Form 4 Immunity Certificate PDF**.

---

## Part II — Real-World Portal Issues, Official Guidance & Troubleshooting Possibilities

> **Provenance Note:** Official department guidance for missing challans and Part-B/Part-C handling is governed by the [Form 3 User Manual](https://www.incometax.gov.in/iec/foportal/newdownloads/form3-um) and [ITNS 289 FAQ](https://www.incometax.gov.in/iec/foportal/newdownloads/foreign%20assets%20of%20small%20taxpayers?mobile-app=1). Where Issues #2–#6 below describe UI, OTP, or session behaviors not documented in official manuals, they are presented as **unverified troubleshooting possibilities** rather than confirmed portal internals or dated empirical studies.

### Issue #1 — Opening the Wrong `Form No. 3` (Equalisation Levy)

* **Symptom:** The opened form header reads *Appeal to CIT(A) [Equalisation Levy Rules, 2016] [Form No. 3]* instead of FADS 2026.
* **Root Cause:** Multiple Indian tax statutes share the identifier `Form No. 3` across separate portal categories.
* **Resolution:**
  1. Avoid generic search boxes or appeal/business form tabs.
  2. Navigate strictly via **`e-File → Income Tax Forms → File Income Tax Forms → Forms as per other Acts`**.
  3. Select **`Form 3 of FADS 2026`** (tagged `NEW`) governed by Rule 7 of the FADS Rules, 2026.

---

### Issue #2 — `No Records Added` in Part-C Immediately After Paying ITNS 289

* **Symptom:** Part-C displays *"If payment has already been made, please wait for 30 minutes..."* with no manual **Add** button.
* **Official Guidance vs. Unverified Possibility:** The official [Form 3 User Manual](https://www.incometax.gov.in/iec/foportal/newdownloads/form3-um) instructs taxpayers to **wait 30 minutes** after payment and **contact Income Tax portal support** if a settled payment remains missing. As an unverified troubleshooting possibility, an already-open Form 3 draft may not refresh newly settled OLTAS / TIN 2.0 credits until a fresh form session is opened.
* **Resolution:**
  1. **Never pay a duplicate challan** (ITNS 289 payments cannot be refunded or corrected across minor heads).
  2. Wait **at least 30 minutes** and confirm the challan appears as **`Paid`** under **`e-File → e-Pay Tax → Payment History`**.
  3. **Primary Official Path:** Contact Income Tax portal support per the [Form 3 User Manual](https://www.incometax.gov.in/iec/foportal/newdownloads/form3-um) if the challan remains missing after 30 minutes.
  4. **Unverified Fallback:** Only after confirming `Paid` status in Payment History—and ensuring no unsaved manual entries will be lost—re-opening a fresh Form 3 session (or discarding a stale draft under `In-Progress Forms` and clicking **`File Now`**) may trigger a fresh fetch, though this is not officially documented.

---

### Issue #3 — Red Validation Error on `Outstanding Amount` in Part-B

* **Symptom:** Part-B blocks saving because Row `2(v)` (*Outstanding Amount*) remains greater than `₹0.00`.
* **Likely Cause (Timely vs. Late Payment Distinction):**
  * **If you paid after the Initial Due Date (within the 2-month extended window):** Per the [Form 3 User Manual](https://www.incometax.gov.in/iec/foportal/newdownloads/form3-um), Row `2(v)` is **supposed to be nonzero** and Row `3` computes **1% per month or part-month** interest on that unpaid amount. You must pay the unpaid balance **plus** that Row `3` interest via ITNS 289 before Form 3 can be validly submitted.
  * **If you paid in full on or before the Initial Due Date:** As an unverified UI troubleshooting possibility, Row `2(iv)` (*Amount paid on or before initial due date*) may still evaluate to `₹0.00` in an active session if Part-C has not yet been saved.
* **Resolution:**
  1. Confirm first whether your payment was made **on/before** or **after** the Form 2 Initial Due Date; if after, settle the Row `3` Section 135 interest via ITNS 289 first.
  2. Do not attempt to manually override read-only fields. If paid in full on time and Part-C shows your synced challan, **Save Part-C** and re-open **Part-B** to check whether Row `2(iv)` updates and Row `2(v)` drops to **`₹0.00`**; otherwise contact portal support.

---

### Issue #4 — Aadhaar OTP Rejected with `Error : Please enter valid values.`

* **Symptom:** All 6 digits of the UIDAI SMS OTP are entered, yet the **Validate** button remains disabled with a red validation banner.
* **Unverified Troubleshooting Possibility:** Pasting or using browser/SMS autofill across the 6 individual OTP input boxes may fail to trigger the client-side input change handler (the internal frontend implementation is not publicly documented).
* **Resolution:**
  1. Click the **6th digit box**, press **Backspace**, and **manually type the final digit** on the keyboard.
  2. Verify you are using the latest SMS if UIDAI dispatched two messages close together.
  3. **Recommended Alternative:** Bypass Aadhaar OTP completely and e-Verify via **Through Bank Account (EVC)**.

---

### Issue #5 — Bank NetBanking Redirect Throws `Session has Expired` or `Access Denied!`

* **Symptom:** Clicking **`Login to Income Tax e-Filing`** from Bank NetBanking first lands on an **`Access Denied!`** page (even while the top portal menu bar appears authenticated) and subsequently hits **`Session has Expired`**, discarding any unsubmitted draft.
* **Unverified Troubleshooting Possibility:** Having an older `eportal.incometax.gov.in` tab open in the same browser profile can coincide with an immediate **`Access Denied!`** landing on the bank SSO route followed by premature session invalidation.
* **Resolution:**
  1. Close **all** open `eportal.incometax.gov.in` tabs first.
  2. Log in directly at `eportal.incometax.gov.in` using **PAN + Password** rather than bank-initiated SSO to avoid both `Access Denied!` and premature session expiry.
  3. Trigger **Through Bank Account (EVC)** from inside the direct portal session to receive an EVC code on your registered mobile and email.

---

### Issue #6 — Unsubmitted Draft Availability After Timeout & Audit Trail Archival

* **Symptom:** An unverified Form 3 draft is no longer visible in `In-Progress Forms` after a session timeout.
* **Unverified Troubleshooting Possibility & Safe Recovery:** Unsubmitted Form 3 drafts may not persist across an expired session, whereas settled ITNS 289 challans remain recorded against your PAN on CPC/OLTAS servers.
* **Resolution:**
  1. Click **`File Now`** under `Forms as per other Acts → Form 3 of FADS 2026` to verify your Form 2 metadata and synced ITNS 289 challan populate cleanly.
  2. Maintain a dedicated compliance folder containing all **5 permanent audit PDFs**:
     * `Form 1` (Filed Declaration + ARN)
     * `Form 2` (Order of Determination + Acknowledgment)
     * `ITNS 289` (Challan Receipt with CIN, BSR Code & Serial No.)
     * `Form 3` (Filed Intimation + ARN + Transaction ID)
     * `Form 4` (Certificate of Declaration / Immunity)

---

## Primary Sources & References

1. [Finance Act, 2026 — Chapter IV (Sections 130–144), eGazette](https://egazette.gov.in/WriteReadData/2026/271439.pdf#page=73) — Primary legislation establishing FADS 2026, including [Section 133 eligibility thresholds & amounts payable (`#page=73`)](https://egazette.gov.in/WriteReadData/2026/271439.pdf#page=73) and [Section 135 payment deadlines & 1% monthly interest (`#page=74`)](https://egazette.gov.in/WriteReadData/2026/271439.pdf#page=74).
2. [Income Tax Department — Form 3 User Manual (FADS 2026)](https://www.incometax.gov.in/iec/foportal/newdownloads/form3-um) — Official filing manual detailing single-submission rules, Part-B/Part-C handling for timely vs. late payments, and support escalation for missing challans.
3. [Income Tax Department — ITNS 289 FAQ (FADS 2026)](https://www.incometax.gov.in/iec/foportal/newdownloads/foreign%20assets%20of%20small%20taxpayers?mobile-app=1) — Official challan guidance specifying `0021`/`116` (non-corporate PANs) vs. `0020`/`115` (corporate PANs) and non-refundable/non-correctable minor-head rules.
4. [Income Tax e-Filing Portal (`eportal.incometax.gov.in`)](https://eportal.incometax.gov.in) — Official Government of India portal for submitting Forms 1–4 and executing ITNS 289 payments.
5. **Black Money (Undisclosed Foreign Income and Assets) and Imposition of Tax Act, 2015** — Underlying statute from which Form 4 (Certificate of Declaration) grants penalty and prosecution immunity for regularized assets.

---

**Related:**
- [BESCOM-Ownership-Transfer-Workflow-Guide-2026](BESCOM-Ownership-Transfer-Workflow-Guide-2026.md) — Indian statutory utility portal workflow (`₹100` + `₹1,194` e-Stamp), Aadhaar eKYC/e-Sign execution, and session-drop troubleshooting.
- [Passkeys-WebAuthn-Authentication-And-Security-2026](../References/Passkeys-WebAuthn-Authentication-And-Security-2026.md) — Modern authentication, session boundary, and credential security models relevant to high-assurance portal logins.
- [EMudhra-Weak-CA-Keys-And-PKI-Trust-Oct-2026](../News/Security/EMudhra-Weak-CA-Keys-And-PKI-Trust-Oct-2026.md) — Indian PKI trust anchor and digital signature certificate infrastructure context.
- [AI-Blockchain-and-the-Hidden-Frictions-of-Real-World-Asset-Tokenization](../Blockchain/enterprise/AI-Blockchain-and-the-Hidden-Frictions-of-Real-World-Asset-Tokenization.md) — Cross-border asset reporting, compliance, and settlement friction comparisons.
