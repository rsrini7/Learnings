# Foreign Assets of Small Taxpayers Disclosure Scheme, 2026 (FADS 2026): End-to-End Statutory Lifecycle & Portal Troubleshooting Architecture

Daily learning · Dec 4, 2026  
*By Srinivasan Ragothaman ([@rsrini7](https://github.com/rsrini7))*

> **Core Idea:** The Foreign Assets of Small Taxpayers Disclosure Scheme, 2026 (FADS 2026) provides a four-form statutory pathway (`Form 1 → Form 2 → ITNS 289 → Form 3 → Form 4`) to regularize undisclosed foreign assets or foreign-sourced income and obtain immunity from penalty and prosecution under the Black Money Act, 2015. Successfully completing it on the Income Tax e-Filing portal requires navigating asynchronous OLTAS / TIN 2.0 challan settlement, strict Form 3 section save ordering (`Part-C` before `Part-B`), and Angular session/OTP edge cases.

**Statutory Basis:** Chapter IV of the Finance Act, 2026 & Foreign Assets of Small Taxpayers Disclosure Scheme Rules, 2026  
**Payment Instrument:** Challan ITNS 289 — Major Head `0021` (Income Tax) / Minor Head `116` (FADS 2026)  
**Portal:** Income Tax e-Filing Portal (`eportal.incometax.gov.in`)

---

## Overview

The **Foreign Assets of Small Taxpayers Disclosure Scheme, 2026 (FADS 2026)** provides a structured, four-form statutory mechanism for eligible taxpayers to declare previously undisclosed foreign assets or foreign-sourced income (such as foreign brokerage holdings or foreign dividends), settle the determined tax, fee, and interest via **Challan ITNS 289**, and obtain formal immunity from penalty and prosecution under the Black Money (Undisclosed Foreign Income and Assets) and Imposition of Tax Act, 2015.

While the legal workflow is linear (**Form 1 → Form 2 → ITNS 289 → Form 3 → Form 4**), executing it on the Income Tax e-Filing portal involves asynchronous **OLTAS / TIN 2.0** challan settlement, strict intra-form save dependencies between **Part-C** and **Part-B** of Form 3, and Angular session/OTP edge cases.

![FADS 2026 Statutory Lifecycle & Troubleshooting Architecture](./assets/FADS-2026-Stages-And-Issues-Architecture.svg)

---

## Part I — End-to-End Statutory Workflow (`Form 1 → Form 4`)

| Stage | Statutory Form / Instrument | Responsible Actor | Primary Action | Output Artifact |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Form No. 1** *(Declaration)* | Taxpayer | Disclose undisclosed foreign asset / income, valuation, and supporting schedules | Filed Form 1 PDF + ARN Receipt |
| **2** | **Form No. 2** *(Order of Determination)* | Prescribed Authority / CPC | Verify Form 1 eligibility and compute Tax, Fee, and Interest demand | Form 2 Order (`CPC/2026/FADS/...`) |
| **2A** | **Challan ITNS 289** *(e-Pay Tax)* | Taxpayer | Pay determined demand under Major Head `0021` / Minor Head `116` | Challan Receipt (`CIN`, `BSR`, `Sl. No.`) |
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
  3. Specifies the **Initial Due Date** (e.g., `28-Feb-2027`) on or before which payment can be made without incurring additional interest.
* **Output Artifact:** **Form 2 Order of Determination** and **Form 2 Acknowledgment**.

---

### Stage 2A — Challan ITNS 289 (*e-Pay Tax Settlement*)

* **Portal Path:** `e-File → e-Pay Tax → + New Payment → FADS 2026 [Challan ITNS 289]`
* **Tax Head Mapping:**
  * **Major Head:** `0021` — Income Tax (Other than Companies)
  * **Minor Head:** `116` — Foreign Assets of Small Taxpayers Disclosure Scheme, 2026
* **Key Actions:**
  1. Transcribe the exact figures from Form 2 into **(a) Tax**, **(b) Fee**, and **(c) Interest**.
  2. Settle via NetBanking, UPI, or Debit Card. **Payments made under ITNS 289 are non-refundable**—verify every digit before authorizing payment.
  3. Download the **Challan Receipt** immediately to capture the **CIN**, **BSR Code**, **Date of Deposit**, and **Challan Serial Number**.
* **Output Artifact:** **ITNS 289 Challan Receipt PDF**.

---

### Stage 3 — Form No. 3 (*Intimation of Payment*)

* **Portal Path:** `e-File → Income Tax Forms → File Income Tax Forms → Forms as per other Acts → Form 3 of FADS 2026` (Rule 7 of FADS Rules, 2026)
* **Mandatory Section Save Order:**
  1. **Part-A (*Basic Information*):** Verify pre-filled PAN, name, and address details, then click **Save**.
  2. **Part-C (*Intimation of Payment*):** Confirm the synced ITNS 289 challan row (`BSR Code`, `Date of Deposit`, `Sl. No. of Challan`, `Amount Paid`) appears in the payment table, then click **Save**.
  3. **Part-B (*Timeline of Payment*):** Open Part-B after saving Part-C. Row `2(iv)` (*Amount paid on or before initial due date*) auto-populates from Part-C, reducing Row `2(v)` (*Outstanding Amount*) and Row `3` (*Additional Interest*) to **`₹0.00`**. Click **Save**.
  4. **Declaration:** Verify the linked Form 2 Order DIN (`CPC/2026/FADS/XXXXXXX`), Place, and Date, then click **Save → Preview → Proceed to E-Verify**.
* **Recommended Verification Method:** Select **Through Bank Account (EVC)** using a pre-validated, EVC-enabled bank account.
* **Output Artifact:** **Filed Form 3 PDF**, **ARN**, and **Transaction ID (`ITF...`)**.

---

### Stage 4 — Form No. 4 (*Certificate of Declaration*)

* **Channel:** Issued by the Prescribed Authority / CPC on the e-Filing portal and sent to the registered email address.
* **Statutory Timeline:** Within **1 month from the end of the month** in which Form 3 is furnished.
* **Key Actions:**
  1. CPC reconciles the Form 3 intimation against settled OLTAS / TIN 2.0 challan credits and confirms zero balance outstanding against Form 2.
  2. Issues **Form No. 4 (Certificate of Declaration)**, conferring statutory immunity from penalty and prosecution under the Black Money Act, 2015 in respect of the declared asset/income.
* **Output Artifact:** **Form 4 Immunity Certificate PDF**.

---

## Part II — Real-World Portal Issues, Root Causes & Proven Resolutions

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
* **Root Cause:** Part-C queries OLTAS / TIN 2.0 **only when a Form 3 draft is initialized**; an already-open draft does not live-poll or refresh challan credits from the server.
* **Resolution:**
  1. **Never pay a duplicate challan** (ITNS 289 payments cannot be refunded).
  2. Wait ~30 minutes and confirm the challan appears as **`Paid`** under **`e-File → e-Pay Tax → Payment History`**.
  3. Under **`File Income Tax Forms → In-Progress Forms`**, **Discard** the stale Form 3 draft created prior to challan settlement, then click **`File Now`** fresh to trigger a live CPC fetch.

---

### Issue #3 — Red Validation Error on `Outstanding Amount` in Part-B

* **Symptom:** Part-B blocks saving because Row `2(v)` (*Outstanding Amount*) remains greater than `₹0.00` while Row `3` (*Additional Interest*) is `₹0.00`.
* **Root Cause:** Row `2(iv)` (*Amount paid on or before initial due date*) is read-only and derives its value strictly from **Part-C**. Until Part-C is populated and saved, Row `2(iv)` evaluates to `₹0.00`.
* **Resolution:**
  1. Do not attempt to manually override Row `2(iv)` or enter figures into Row `3`.
  2. Complete and **Save Part-C** first once the ITNS 289 challan syncs.
  3. Re-open **Part-B**—Row `2(iv)` updates automatically and Row `2(v)` drops to **`₹0.00`**.

---

### Issue #4 — Aadhaar OTP Rejected with `Error : Please enter valid values.`

* **Symptom:** All 6 digits of the UIDAI SMS OTP are entered, yet the **Validate** button remains disabled with a red validation banner.
* **Root Cause:** Pasting or using browser/SMS autofill across the 6 individual Angular input boxes bypasses the `keyup`/`change` DOM listeners that toggle form validity.
* **Resolution:**
  1. Click the **6th digit box**, press **Backspace**, and **manually type the final digit** on the keyboard.
  2. Verify you are using the latest SMS if UIDAI dispatched two messages close together.
  3. **Best Alternative:** Bypass Aadhaar OTP completely and e-Verify via **Through Bank Account (EVC)**.

---

### Issue #5 — Bank NetBanking Redirect Throws `Session has Expired` or `Access Denied!`

* **Symptom:** Jumping from Bank NetBanking SSO into the Income Tax portal lands on `Access Denied!` or terminates the session within minutes.
* **Root Cause:** Having an older `eportal.incometax.gov.in` tab open in the same browser profile causes token/cookie collisions that invalidate the newly minted SSO session.
* **Resolution:**
  1. Close **all** open `eportal.incometax.gov.in` tabs first.
  2. Log in directly at `eportal.incometax.gov.in` using **PAN + Password** rather than bank-initiated SSO.
  3. Trigger **Through Bank Account (EVC)** from inside the direct portal session to receive an instant EVC code on your registered mobile and email.

---

### Issue #6 — Unsubmitted Draft Purged on Timeout & Audit Trail Archival

* **Symptom:** An unverified Form 3 draft disappears from `In-Progress Forms` after a session timeout.
* **Root Cause:** The portal automatically discards unverified Form 3 drafts upon session invalidation; however, settled ITNS 289 challans remain permanently linked to your PAN on CPC servers.
* **Resolution:**
  1. Click **`File Now`** under `Forms as per other Acts → Form 3 of FADS 2026`—your Form 2 metadata and synced ITNS 289 challan will auto-populate cleanly.
  2. Maintain a dedicated compliance folder containing all **5 permanent audit PDFs**:
     * `Form 1` (Filed Declaration + ARN)
     * `Form 2` (Order of Determination + Acknowledgment)
     * `ITNS 289` (Challan Receipt with CIN, BSR Code & Serial No.)
     * `Form 3` (Filed Intimation + ARN + Transaction ID)
     * `Form 4` (Certificate of Declaration / Immunity)

---

## Primary Sources & References

1. [Income Tax e-Filing Portal (eportal.incometax.gov.in)](https://eportal.incometax.gov.in) — Official Government of India portal for FADS 2026 Forms 1–4, e-Pay Tax (Challan ITNS 289), and e-Verification workflows.
2. **Finance Act, 2026 (Chapter IV) & FADS Rules, 2026** — Statutory basis governing small-taxpayer foreign asset disclosures, Form 2 determination (Sections 133 and 135), Rule 4 filing windows, and Rule 7 Form 3 payment intimations.
3. **Black Money (Undisclosed Foreign Income and Assets) and Imposition of Tax Act, 2015** — Underlying statute from which Form 4 (Certificate of Declaration) grants penalty and prosecution immunity for regularized assets.

---

**Related:**
- [Passkeys-WebAuthn-Authentication-And-Security-2026](../References/Passkeys-WebAuthn-Authentication-And-Security-2026.md) — Modern authentication, session boundary, and credential security models relevant to high-assurance portal logins.
- [EMudhra-Weak-CA-Keys-And-PKI-Trust-Oct-2026](../News/Security/EMudhra-Weak-CA-Keys-And-PKI-Trust-Oct-2026.md) — Indian PKI trust anchor and digital signature certificate infrastructure context.
- [AI-Blockchain-and-the-Hidden-Frictions-of-Real-World-Asset-Tokenization](../Blockchain/enterprise/AI-Blockchain-and-the-Hidden-Frictions-of-Real-World-Asset-Tokenization.md) — Cross-border asset reporting, compliance, and settlement friction comparisons.
