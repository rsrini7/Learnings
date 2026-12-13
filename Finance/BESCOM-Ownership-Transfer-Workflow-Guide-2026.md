# BESCOM Online Ownership & Name Transfer (Bengaluru): End-to-End Statutory Lifecycle, Cost Optimization & Portal Troubleshooting Architecture

Daily learning · Dec 11, 2026  
*By Srinivasan Ragothaman ([@rsrini7](https://github.com/rsrini7))*

> **Core Idea:** Transferring a BESCOM electricity meter from a builder's master account (or previous owner) to a new apartment buyer in Bengaluru can be completed **100% online for ₹1,294** (`₹100` processing fee + `₹1,194` e-Stamp duty), bypassing ₹4,000–₹5,000 middleman fees and preserving the existing 2-month Minimum Monthly Deposit (`2-MMD`). Executing the workflow reliably on BESCOM's *Janasnehi Vidyuth Sevegalu* portal requires navigating two distinct pathways (*With EPID* vs. *Without EPID*), strict upload and character validation rules, `www` vs. non-`www` session cookie drops after UIDAI eKYC and BillDesk redirects, and asynchronous sub-division officer verification.

* **Utility & Portal:** Bangalore Electricity Supply Company Limited — BESCOM Consumer Portal (`https://www.bescom.co.in/`)
* **Service Module:** Janasnehi Vidyuth Sevegalu (Fast Track) → Name Change / Change of Ownership (`NAME-CHG-DEP`)
* **Statutory Instruments:** Power Supply Agreement (Form 13) & Indemnity Bond (executed via Aadhaar OTP e-Sign)
* **Regulatory Context:** KERC Supply Code & Karnataka Apartment (Ownership and Management) Act, 2026 (Karnataka Act No. 45 of 2026)

---

## Overview

When taking possession of a newly registered apartment in Bengaluru, builders initially hold all individual flat meters under a single master profile (often linking hundreds of Account IDs under one GPA/developer entity). Moving the meter into the homeowner's name ensures legal continuity, accurate KYC records, and seamless transfer of the existing **2-MMD (2-Month Minimum Monthly Deposit)** without paying fresh security deposit charges.

While BESCOM offers an automated **With EPID** flow linked to the Greater Bengaluru Authority (GBA) / BBMP e-Khata database, BESCOM periodically disables that route—requiring homeowners to use the **Without EPID** workflow. Both paths follow a two-payment digital execution lifecycle (`₹100` application fee → `₹1,194` e-Stamp duty + Aadhaar OTP e-Sign → Official Memorandum), but differ in document requirements and approval latency.

![BESCOM Ownership Transfer Lifecycle & Portal Troubleshooting Architecture](./assets/BESCOM-Ownership-Transfer-Architecture-2026.svg)

---

## Pathway Comparison: With EPID vs. Without EPID

| *Dimension* | *Path A: Name Change With EPID* | *Path B: Name Change Without EPID* |
| :--- | :--- | :--- |
| *Availability* | Periodically disabled by BESCOM during GBA/e-Khata sync maintenance | Always available fallback for apartments and registered properties |
| *Data Source* | Auto-populates owner details directly from GBA / BBMP e-Khata via EPID | Manual entry of owner details + supporting property & NOC uploads |
| *Documents Required* | UIDAI Aadhaar eKYC + 1 non-Aadhaar ID Proof (PAN / Voter ID / DL) | UIDAI Aadhaar eKYC + Non-Aadhaar ID Proof + Sale Deed/e-Khata + Builder/Owner NOC |
| *Fee Structure* | `₹100` processing fee + `₹1,194` e-Stamp duty (`₹1,294` total) | `₹100` processing fee + `₹1,194` e-Stamp duty (`₹1,294` total) |
| *Approval & Turnaround* | Near-instant; `₹1,194` e-Stamp & Aadhaar e-Sign unlock immediately after `₹100` fee | **7–15 working days**; Sub-Division Officer (AEE) verifies docs before unlocking `₹1,194` e-Sign |

---

## Part I — End-to-End Online Workflow (`Prerequisites → Official Memorandum`)

| *Stage* | *Portal Module / Action* | *Responsible Actor* | *Key Action & Validation Rules* | *Output Artifact* |
| :--- | :--- | :--- | :--- | :--- |
| *0* | *Prerequisites & Zero-Dues Check* | Homeowner | Settle pending bill (`Due Amount = ₹0`), unlock PDFs, compress files `< 4 MB` total | Clean Account Ledger + Ready PDFs |
| *1* | *Portal Login & Account Isolation* | Homeowner | Log in on `www.bescom.co.in` and switch dropdown from builder master ID to flat's 10-digit Account ID | Active Flat Dashboard Session |
| *2* | *UIDAI Aadhaar eKYC & Form Entry* | Homeowner | Complete Aadhaar OTP eKYC, select `2-MMD Transfer = Yes`, enter alphabets-only reason, attach docs | Validated Draft Application |
| *3* | *Initial Fee Payment (`₹100`)* | Homeowner | Pay `₹100` processing fee via BillDesk and record SMS **Request ID** | Request ID (`NAME-CHG-DEP`) + `₹100` Receipt |
| *4* | *Sub-Division Document Verification* | BESCOM AEE / SDO | *(Without EPID only)* Sub-division officer verifies Sale Deed, e-Khata, and Builder NOC | SMS Approval Alert for Agreement e-Sign |
| *5* | *e-Stamp (`₹1,194`) & Aadhaar e-Sign* | Homeowner | Resume via **`My Raised Request`** (logged-in) or **`Track E-sign Service Request`**, pay `₹1,194` e-Stamp duty, e-Sign Form 13 & Indemnity Bond | e-Signed Agreement + Official Memorandum (OM) |

### Stage 0 — Prerequisites & Document Preparation

1. **Clear All Pending Electricity Dues (`Due Amount = ₹0`):**
   - BESCOM blocks ownership transfers if any arrears or current bill amounts remain unpaid.
   - If paying via BBPS (Amazon Pay, GPay, PhonePe, UPI), allow **2–3 working days** for settlement to sync on BESCOM's central ledger. Verify `Due Amount: Rs 0/-` via **Quick Pay / View Bill** on the BESCOM homepage before applying.
2. **Prepare Unencrypted Documents Under 4 MB Combined:**
   - **Identity Proof (Non-Aadhaar):** PAN Card, Voter ID, or Driving Licence. *(Do **not** upload Aadhaar here; Aadhaar is verified digitally via UIDAI eKYC).*
   - **Property Ownership Proof:** Registered Sale Deed or BBMP/GBA e-Khata (plus latest tax-paid receipt if bundled).
   - **No Objection Certificate (NOC):** Builder NOC (for new apartments) or Previous Owner NOC (for resale), required to transfer the existing `2-MMD` security deposit.
   - **Latest Paid BESCOM Bill:** Confirms 10-digit Account ID, RR Number, and Jurisdictional Sub-Division.
   - **Unlock & Compress PDFs:** Remove password protection (e.g., via macOS Preview *Export as PDF* or Windows *Microsoft Print to PDF*). If a multi-page Sale Deed exceeds BESCOM's **4 MB combined upload cap**, compress it locally using Ghostscript at `120 DPI` (preserves stamp/signature legibility while shrinking 30–50 page scans well below 4 MB):
     - **macOS / Linux (`gs`):**
       ```bash
       gs -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/ebook \
          -dDownsampleColorImages=true -dColorImageResolution=120 \
          -dDownsampleGrayImages=true -dGrayImageResolution=120 \
          -dDownsampleMonoImages=true -dMonoImageResolution=120 \
          -dNOPAUSE -dQUIET -dBATCH \
          -sOutputFile=SaleDeed_Final.pdf SaleDeedOriginal.pdf
       ```
     - **Windows (PowerShell / Command Prompt using `gswin64c.exe`):** Install via `winget install ArtifexSoftware.Ghostscript` (or the Ghostscript Windows installer), then run `gswin64c.exe` (use `gswin32c.exe` on 32-bit Windows; if `gswin64c` is not on `PATH`, call `"C:\Program Files\gs\gs<version>\bin\gswin64c.exe"`):
       ```powershell
       gswin64c.exe -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/ebook `
          -dDownsampleColorImages=true -dColorImageResolution=120 `
          -dDownsampleGrayImages=true -dGrayImageResolution=120 `
          -dDownsampleMonoImages=true -dMonoImageResolution=120 `
          -dNOPAUSE -dQUIET -dBATCH `
          -sOutputFile=SaleDeed_Final.pdf SaleDeedOriginal.pdf
       ```
3. **Browser Setup:** Use **Google Chrome on a laptop/desktop** (mobile browsers break e-Sign pop-ups) and **disable pop-up blockers** for both `www.bescom.co.in` and `bescom.co.in`.
4. **Create a Dedicated Google Drive Folder for This Transfer:** Keep all source documents (PAN, compressed Sale Deed / e-Khata, Builder NOC, latest BESCOM bill) and every newly downloaded portal artifact (`₹100` Payment Receipt, Submitted Form, Demand Letter, `₹1,194` e-Stamp Receipt, e-Signed Agreements, and Official Memorandum) in a single organized Google Drive folder (e.g., `Property/BESCOM-Ownership-Transfer-<FlatNo>/`). Having everything in one cloud folder makes it trivial to resume after the 7–15 working day wait, print documents if an AEE sub-division escalation is needed, or produce proof for future resale/tax audits.
5. **Download & Archive Your Meter, Load & Ledger Baseline (3 Billing PDFs):**
   - **Download Bill Statement vs. Itemized Monthly Bill PDF:** Clicking **Download Bill Statement** only exports a 3-month billing history summary without meter or load headers. To capture your full technical baseline, open **View Bill** and download the **Itemized Monthly Bill PDF**, which records **`Sanctioned Load (kW)`**, **`MD Recorded (kW)`** (peak demand), **Meter ID**, **RR Number**, and the `Domestic - LT2A` fixed charge (`₹150/kW/month`).
   - **Archive All 3 Billing PDFs & Audit Load Headroom:** Save the **Itemized Bill PDF**, **Bill History PDF**, and **Payment History PDF** into your Google Drive transfer folder. Verifying that `Sanctioned Load` (typically `4.00 kW–5.00 kW` in new apartments) already exceeds `MD Recorded` prevents paying unnecessary Load Enhancement charges (`₹150/kW/month` recurring fixed fee + incremental `2-MMD` security deposit).

### Stage 1 — Portal Login & Builder Master Account Isolation

1. Navigate to **`https://www.bescom.co.in/`** (keep the `www.` prefix throughout the session).
2. Log in using your registered **User ID** (or email address if mapped during registration).
3. **Critical Builder-Profile Check:** If your email was pre-mapped by the developer, the dashboard header will greet the builder's entity name and list 200–300+ linked meters, defaulting to the builder's master Account ID. **Open the Dashboard Account ID dropdown and switch strictly to your individual flat's 10-digit Account ID** before opening any service form.

### Stage 2 — UIDAI Aadhaar eKYC & Application Submission

1. Open **Janasnehi Vidyuth Sevegalu (Fast Track)** → **Name Change / Change of Ownership without EPID** (or *with EPID* if active).
2. **Select Security Deposit Transfer (`2-MMD`):** Choose **`Yes`** for *"Should existing deposit (2-MMD) be transferred to the name of new consumer"* so your builder/seller deposit transfers to your account.
3. **Execute UIDAI Aadhaar eKYC:**
   - Click **`FOR Ekyc verification`**, enter the primary applicant's Aadhaar number, and submit the 6-digit OTP sent to the Aadhaar-linked mobile number.
   - *(Joint Ownership Note: BESCOM assigns one primary consumer profile per meter. Execute eKYC under the primary applicant whose name matches the Sale Deed / e-Khata and whose Aadhaar-linked mobile is on hand).*
4. **Fill Consumer & Transfer Details:**
   - **New Consumer Name:** Match the exact spelling on your eKYC banner and Sale Deed.
   - **Aadhaar-Linked Mobile No:** Required for final agreement e-Sign OTP.
   - **Reason for Seeking Transfer:** Select **`Premise now owned by me`**.
   - **Specify Reason:** Use **only alphabets, spaces, `.`, `,`, and `'`** (e.g., `Purchased B block flat via registered Sale Deed`). Numbers and hyphens will fail validation.
5. **Attach Documents & Submit:** Upload your non-Aadhaar ID Proof, Property Document, and NOC (keeping total size **≤ 4 MB** and preferring PDFs), tick both undertaking checkboxes, and click **Submit**.

### Stage 3 — Initial Fee Payment (`₹100`) & Downloading the 3 Core Artifacts

1. **Wait Patiently on the Same Tab After Clicking `Submit`:**
   - Do **not** refresh the page, click Back, or open another tab while the submission processes.
   - Sometimes BESCOM displays an on-page `Loading...` overlay, while at other times **the page appears completely static with no visible spinner—the only indicator that work is in progress is the browser tab's reload/stop (`×`) icon spinning**. Wait until the portal finishes redirecting to the BillDesk payment screen (and record the **Request ID** sent via BESCOM SMS).
2. **Pay the `₹100` Application Fee & Wait Again on the Same Tab:**
   - Complete the `₹100` payment via BillDesk. Once BillDesk finishes, **stay on the same tab and watch the browser tab's reload icon** until BESCOM loads the **`₹100` Payment Receipt** screen.
   - Click **Print** (top right) and save the **`₹100` Bill Receipt** as a PDF.
3. **Click `Go Back And E-Sign` to Download the Submitted Form & Demand Letter:**
   - Click **`Go Back And E-Sign`** in the center of the receipt page and let the same tab finish loading the **Name Change Service Request (`CONS`)** summary page.
   - Click both **Print Submitted Form** and **Print Demand Letter** at the bottom of that page and save both as PDFs.
   - You now have all **3 core proof documents** saved locally (upload them to your dedicated Google Drive transfer folder immediately so they are backed up for Stage 4/5):
     1. **`₹100` Payment Receipt** (`Transaction Status: Success`)
     2. **`Submitted Form`** (full application snapshot with Request ID)
     3. **`Demand Letter`** (fee demand and payment confirmation)

### Stage 4 — Sub-Division Verification (*Without EPID* Route)

- For **Without EPID** applications, BESCOM routes the case (`NAME-CHG-DEP`) to the jurisdictional **Assistant Executive Engineer (AEE) / Sub-Division Officer** to verify the uploaded Sale Deed, e-Khata, and Builder NOC.
- **Automated WhatsApp Intake Alerts ≠ Officer Approval:** BESCOM's automated WhatsApp bot often dispatches an intake/routing message shortly after submission (even on weekends). This confirms portal intake only—it is **not** the Sub-Division Officer's document approval.
- **Hidden `₹1,194` Button & Blank `Mobile No*` Quirk:** While verification is pending, the `₹1,194` e-Stamp duty and **Proceed to Pay / e-Sign** button remain hidden. Additionally, on the read-only `Name Change Service Request (CONS)` summary screen (`view-name-change`), the `Mobile No*` field normally displays blank for *Without EPID* applications—your verified mobile number is already stored in the UIDAI eKYC record and will automatically receive the final Aadhaar e-Sign OTP once unlocked.
- Typical turnaround is **7–15 working days**. Once the jurisdictional AEE approves the documents on a working day, BESCOM dispatches an approval SMS prompting you to pay the agreement e-Stamp fee and complete e-Signing.
- *(Escalation fallback: If status remains `Open` beyond 15 working days, visit the jurisdictional BESCOM Sub-Division office with printouts of your Submitted Form, Demand Letter, `₹100` receipt, and property documents so the caseworker can advance the file).*

### Stage 5 — Sub-Division Approval, `₹1,194` e-Stamp Duty & Final Aadhaar e-Sign

1. **Wait for SMS Approval (*Without EPID* Route):**
   - Because *Without EPID* applications undergo manual document verification by the jurisdictional Sub-Division Officer (AEE), the `₹1,194` agreement payment and e-Sign step remains locked until officer approval on a working day (typically **7–15 working days**).
   - Once approved, BESCOM sends an SMS prompting you to complete the agreement fee and e-Sign.
2. **Resume While Logged In (Strongly Preferred):**
   - **Preferred (`My Raised Request`):** Log into `https://www.bescom.co.in/` first, switch the dashboard Account ID dropdown to your flat's 10-digit Account ID, and open **`My Raised Request`** in the left sidebar (`.../consumer-dashboard/track-service-request`) to view your application directly without triggering an unauthenticated OTP pop-up.
   - **Alternative (`Track E-sign Service Request`):** In the *Janasnehi Vidyuth Sevegalu (Fast Track Services)* menu, BESCOM renamed *Track Name Change* to **[Track E-sign Service Request](https://www.bescom.co.in/bescom/main/track-name-change)** (`https://www.bescom.co.in/bescom/main/track-name-change`). Enter your **Request ID** and **10-digit Account ID** (note: if used while logged out, the public tracker may send an OTP to the builder's/previous owner's registered contact—see *Issue #6*).
3. **Pay `₹1,194` e-Stamp Duty & Complete Aadhaar OTP e-Sign:**
   - Preview the auto-generated **Power Supply Agreement (Form 13)** and **Indemnity Bond**, click **Proceed to Pay**, and pay **₹1,194** (non-judicial e-Stamp duty + e-Sign charges) via BillDesk.
   - **Stay on the same tab** (watching the browser reload icon until the callback completes) and finish the **Aadhaar OTP e-Sign** pop-up using the primary applicant's Aadhaar-linked mobile number.
   - Download the **e-Signed Agreements** and **Official Memorandum (OM)** PDF once the page finishes reloading, and save them alongside your `₹1,194` receipt in your Google Drive transfer folder.

### Leveraging GBA *Bhu-Guarantee* WhatsApp e-Khata & ePID Delivery

Under Karnataka's *Bhu-Guarantee ("My Khata – My Right")* initiative, the **Greater Bengaluru Authority (GBA)** and the **5 Bengaluru City Corporations** (`https://gbaeaasthi.karnataka.gov.in`) proactively deliver free **e-Khata PDFs** and **10-digit ePID numbers** via WhatsApp to property owners. When this arrives during or around your meter transfer:

1. **Do Not Confuse Municipal & Utility Alerts:** A WhatsApp message from *GBA & 5-Bengaluru City Corporations* delivers your municipal property Khata/ePID—it is completely separate from BESCOM's electricity ownership transfer workflow.
2. **Verify `FINAL` vs. `Draft` e-Khata:** Inspect the attached PDF for the **`FINAL`** watermark, officer digital signature, and scannable 2D QR code (which resolves to `gbaeaasthi.karnataka.gov.in`). If it says `Draft` or has spelling or area discrepancies, upgrade or submit a correction online using the 10-digit ePID.
3. **Archive & Use as BESCOM Backup:** Export both the e-Khata PDF and the WhatsApp message transcript to your property transfer folder in Google Drive. Having the official 10-digit ePID and latest GBA e-Khata ready serves as authoritative backup if the BESCOM Sub-Division Officer requests updated Khata verification (or if BESCOM re-enables the *With EPID* route).

---

## Part II — How to Save Money & Avoid Unnecessary Charges

| *Cost Component* | *Broker / Middleman Route* | *100% DIY Online Route* | *Net Savings & Mechanism* |
| :--- | :--- | :--- | :--- |
| *BESCOM Application Fee* | ₹100 | ₹100 | Statutory portal processing fee |
| *e-Stamp Duty (Form 13 + Indemnity)* | ₹1,194 (or ₹1,000+ physical bond) | ₹1,194 | Executed digitally via Aadhaar e-Sign (no physical stamp paper/notary runs) |
| *Broker / Agent / "Speed Money" Fee* | ₹2,700 – ₹3,700+ | **₹0** | **Saves ₹2,700 – ₹3,700+** by filing directly online |
| *Notary, Printouts & Multiple SDO Visits* | ₹300 – ₹500 + 2–3 half-days | **₹0** | **Saves ₹300 – ₹500**; digital eKYC + e-Sign replaces notarized hardcopies |
| *Fresh 2-MMD Security Deposit* | ₹3,000 – ₹8,000+ (if NOC skipped) | **₹0** | **Saves ₹3,000 – ₹8,000+** by selecting `2-MMD Transfer = Yes` with Builder/Owner NOC |
| **Total Out-of-Pocket Cost** | **₹4,000 – ₹5,000+ (up to ₹12k+)** | **₹1,294** | **Total Direct Savings: ₹2,700 – ₹3,700+ (plus deposit retention)** |

### Key Money-Saving Tactics

1. **Always Transfer Existing `2-MMD` Deposit (`Yes` + Builder/Owner NOC):**
   - Selecting `No` on security deposit transfer forces BESCOM to raise a fresh **2-Month Minimum Monthly Deposit (`2-MMD`)** demand on your next bill (typically ₹1,500–₹2,000 per kW of sanctioned load). Attaching the Builder/Previous Owner NOC transfers the existing deposit credit to you at zero extra cost.
2. **Avoid Physical Stamp Paper & Notary Costs:**
   - Offline applications often lead to requests for notarized copies and physical ₹500/₹200 non-judicial stamp papers. The online portal bundles both **Form 13** and the **Indemnity Bond** into a single **₹1,194** e-Stamp + Aadhaar e-Sign transaction.
3. **Compress Multi-Page Sale Deeds Locally Instead of Splitting/Re-Scanning:**
   - Use Ghostscript (`-dPDFSETTINGS=/ebook` or `/screen`) to shrink 30–50 page registered Sale Deeds under 4 MB without losing legibility or paying for external scanning services.

---

## Part III — Real-World Portal Glitches & Troubleshooting Architecture

### Issue #1 — `"Already Registered"` & `"Failed to send mail due to internal server error"`

- *Symptom:* Registering your 10-digit Account ID states *"Already Registered"*, while *Forgot User ID / Password* throws an internal server error because BESCOM's automated outbound mailer is down or the meter is mapped to the builder's master profile.
- *Resolution:*
  1. Check `chrome://password-manager/passwords` for saved credentials, or test logging in with your email address if the builder pre-mapped your email to their master profile.
  2. Otherwise, email **`helpline@bescom.co.in`** with Subject `Account Login & User ID Reset Request - Account ID: <10-Digit ID>`, attaching your latest BESCOM bill and e-Khata. BESCOM's IT helpdesk manually maps the Account ID and replies with your User ID and password reset link within a few hours.

### Issue #2 — Silent Browser Wait & Redirect Quirks After Aadhaar eKYC or BillDesk Payment

- *Symptom:*
  1. **After UIDAI Aadhaar OTP:** BESCOM redirects from `www.bescom.co.in` to `bescom.co.in` (dropping `www.`), which lacks your session cookie and shows a blank page with a *Login* button.
  2. **After Form Submit or BillDesk Payment:** The page either shows `Loading...` or **appears completely frozen with no on-page spinner while only the browser tab's reload icon keeps spinning**.
- *Resolution:*
  1. **After eKYC redirect to blank page:** Do **not** re-run eKYC. Switch back to your logged-in `www.bescom.co.in` tab, enter the **last 4 digits of your Aadhaar** in the box labeled *"If you already completed eKYC once..."*, and click **`Fetch Ekyc`** to pull your verified KYC instantly.
  2. **After Submit or BillDesk payment:** **Wait patiently on the same tab** as long as the browser tab's reload icon is spinning—do not refresh or pay twice. Once it settles, download your **`₹100` Payment Receipt**, click **`Go Back And E-Sign`**, and save both the **Submitted Form** and **Demand Letter** PDFs. Use **`My Raised Request`** (logged-in dashboard) or **[Track E-sign Service Request](https://www.bescom.co.in/bescom/main/track-name-change)** only if the tab actually errors out or after receiving the SMS for the later `₹1,194` e-Sign step.

### Issue #3 — Form Validation & Upload Rejections

- *Symptom:* Clicking **Submit** fails silently or rejects attachments despite valid files.
- *Checklist of Hidden Portal Rules:*
  - **Specify Reason field:** Strictly rejects digits (`0–9`) and hyphens (`-`). Write flat/block details in words (e.g., `Purchased B block flat via registered Sale Deed`).
  - **Identity Proof slot:** Rejects Aadhaar uploads (`Do NOT upload Aadhaar Card`). Upload PAN Card, Voter ID, or Driving Licence instead.
  - **Blank `Document Status` column:** When choosing a file, BESCOM's *Document Status* cell stays empty—ignore this; as long as your filename appears next to `Choose file`, it is attached.
  - **PDF-Only E-Sign Rule & 4 MB Total Cap:** Keep all uploaded files combined under **4 MB**, and convert `.jpg`/`.jpeg` scans (PAN/NOC) to PDF if the e-Sign validator flags image formats.

### Issue #4 — `"No Request Found"` on Track Service Request

- *Symptom:* Opening **My Services Tracker** (`.../consumer-dashboard/my-services-tracker`) and searching your Account ID returns *"No Request Found"*.
- *Root Cause:* That dashboard tab tracks power outage and billing complaints (`Track Complaints`), not ownership transfers.
- *Resolution:* Track ownership applications while logged in under **`My Raised Request`** (`.../consumer-dashboard/track-service-request`)—strongly preferred—or via **[Track E-sign Service Request](https://www.bescom.co.in/bescom/main/track-name-change)** in the Fast Track Services menu.

### Issue #5 — Dashboard Header Still Displays Builder Name After Completion

- *Symptom:* Even after receiving the Official Memorandum (OM), logging into the portal still displays `Welcome <Builder Name>` in the top banner.
- *Root Cause:* Frontend profile banner caching until the next monthly billing batch runs.
- *Verification:* Open the BESCOM homepage without logging in, click **Quick Pay / View Bill**, and enter your 10-digit Account ID—the live billing ledger immediately reflects your updated owner name.

### Issue #6 — Unauthenticated Tracker Sends OTP to Builder's Contact (or Fails on Email)

- *Symptom:* Opening **`Track E-sign Service Request`** while logged out and entering a Request ID prompts for an OTP sent to the "registered email or phone," which never arrives on the buyer's phone/email.
- *Root Cause:* On the unauthenticated public tracker, BESCOM sends the lookup OTP to the *existing consumer contact* registered on the Account ID—which is still the **builder's / previous owner's** phone and email until the transfer finishes—and BESCOM's outbound email OTP gateway frequently drops messages.
- *Resolution:* Log into `https://www.bescom.co.in/` first, switch the dashboard Account ID dropdown from the builder's master ID to your flat's 10-digit Account ID, and open **`My Raised Request`** in the left sidebar (`.../consumer-dashboard/track-service-request`) to view your application directly without triggering the public OTP pop-up.

### Issue #7 — Load Enhancement / Meter Services Blocked by "Case of Same Type" Banner

- *Symptom:* Opening **My Services → Load Enhancement** (or *Load Reduction* / *Meter Shift*) shows a red warning banner claiming a *"case of same type"* is already open, even though no load request was ever submitted.
- *Root Cause:* BESCOM locks **all** service modification workflows on an Account ID while an Ownership / Name Transfer (`NAME-CHG-DEP`) application is in `Open` state, reusing a generic *"case of same type"* error banner.
- *Resolution:* Wait until the ownership transfer completes and the **Official Memorandum (OM)** is issued before submitting any Load Enhancement request so all new deposit credits (`2-MMD`) and charges are recorded directly under the new homeowner's name.

---

## Primary Sources & References

1. **BESCOM Consumer Portal (`https://www.bescom.co.in/`)** — *Janasnehi Vidyuth Sevegalu (Fast Track Services)* online Name Change / Ownership Transfer (`With EPID` & `Without EPID`), *My Raised Request*, and *Track E-sign Service Request* modules.
2. **Greater Bengaluru Authority (GBA) & 5 Bengaluru City Corporations (`https://gbaeaasthi.karnataka.gov.in`)** — *Bhu-Guarantee ("My Khata – My Right")* digital e-Khata and 10-digit ePID issuance and QR verification portal.
3. **Karnataka Electricity Regulatory Commission (KERC) — Conditions of Supply of Electricity of Distribution Licensees in the State of Karnataka** — Governing rules for ownership transfer, Power Supply Agreement (Form 13), Indemnity Bond, and `2-MMD` security deposit transfer.
4. **Karnataka Apartment (Ownership and Management) Act, 2026 (Karnataka Act No. 45 of 2026)** — Statutory framework governing apartment ownership transfer and common utility handovers in Karnataka (effective Dec 5, 2026).

---

**Related:**
- [FADS-2026-Disclosure-Workflow-Guide](FADS-2026-Disclosure-Workflow-Guide.md) — Indian statutory portal workflow, asynchronous payment settlement tracking, and portal troubleshooting architecture.
- [EMudhra-Weak-CA-Keys-And-PKI-Trust-Oct-2026](../News/Security/EMudhra-Weak-CA-Keys-And-PKI-Trust-Oct-2026.md) — Indian PKI trust anchor and digital signature / e-Sign certificate infrastructure context.
- [Passkeys-WebAuthn-Authentication-And-Security-2026](../References/Passkeys-WebAuthn-Authentication-And-Security-2026.md) — Origin-bound authentication and `www` vs. non-`www` session cookie / origin boundary mechanics.
- [SAML-vs-OpenID-Connect-Architecture-Nov-2026](../Engineering/Architecture/SAML-vs-OpenID-Connect-Architecture-Nov-2026.md) — Redirect-based federated identity handshakes analogous to UIDAI eKYC and payment gateway callback flows.
