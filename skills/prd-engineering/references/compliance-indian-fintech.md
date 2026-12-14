# Indian Fintech Regulatory & Compliance Baseline Reference

> [!IMPORTANT]
> Starting point for discussion with qualified legal and compliance counsel, not legal advice.

* **Last verified:** 2026-12-14
* Regulations change; re-verify each item against the linked primary source before relying on it.

This reference document outlines regulatory baselines across major Indian financial and digital regulatory authorities (RBI, NPCI, SEBI, IRDAI, MeitY, UIDAI, CERT-In). Use it when building products targeting the Indian market or operating under Indian regulatory jurisdiction.

---

## 1. Reserve Bank of India (RBI) Regulations

### A. Reserve Bank of India (Digital Lending) Directions, 2025 (8 May 2025)
* **Direct Fund Flow (para 9):** Disbursal of loans must flow directly into the borrower's bank account without pass-through via Lending Service Providers (LSPs) or third-party pooling accounts.
* **Standard Key Fact Statement — KFS (para 8):** Must be issued to the borrower prior to execution of the loan contract, displaying Annual Percentage Rate (APR), recovery charges, fee breakdown, and grievance redressal contacts.
* **Cooling-Off / Look-Up Period (para 10):** Explicit look-up period set by the RE's Board as laid down in its loan policy, **"not being less than one day"** (with no tenor dependence), enabling borrower exit without prepayment penalty by paying back principal and proportionate APR.
* **Data Privacy & Storage in Lending:** LSPs cannot store borrower biometric data. App permissions must be strictly one-time for camera/microphone (for KYC only); no access to mobile phone resources (contacts, storage, call logs).
* **Source:** [Reserve Bank of India (Digital Lending) Directions, 2025](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?Id=12848)

### B. Reserve Bank of India (Regulation of Payment Aggregators) Directions, 2025 (15 Sep 2025; Master Direction updated 11 Nov 2025)
* **Categorisation (para 4):** Scope categorises Payment Aggregators into PA-Online (PA-O), PA-Physical (PA-P), and PA-Cross Border (PA-CB).
* **Escrow Account Operations:** Strict settlement discipline, automated reconciliation, and restriction of non-permissible debits/credits in escrow accounts.
* **Merchant Onboarding & Due Diligence:** Mandatory merchant KYC/CDD, periodic risk profiling, and continuous transaction monitoring for suspicious activity.
* **Source:** [Master Direction on Regulation of Payment Aggregator (PA)](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?Id=12896)

### C. Data Localisation & Storage of Payment System Data (RBI Circular, 6 Apr 2018)
* All payment system providers must ensure that complete end-to-end transaction data is stored in systems located **only within India**.
* For cross-border transactions, if processing is done abroad, the data must be deleted from the systems abroad and **"brought back to India not later than one business day or 24 hours from payment processing, whichever is earlier."**
* **Source:** [RBI Circular on Storage of Payment System Data (6 Apr 2018)](https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=11244) and [RBI FAQ (FAQ 5)](https://rbi.org.in/Scripts/FAQView.aspx?Id=130)

### D. Card-on-File Tokenisation (CoFT)
* Storage of raw 16-digit Primary Account Number (PAN), CVV/CVC, and card expiry date is prohibited for merchants, aggregators, and acquiring entities.
* Only tokenised credentials issued through authorised card networks/issuers may be stored.
* **Display masking:** Only last 4 digits visible to user and in system logs.
* **Source:** [RBI Circular permitting CoFT Services (7 Sep 2021)](https://rbi.org.in/Scripts/NotificationUser.aspx?Id=12159) and [CoFT through Card Issuing Banks (20 Dec 2023)](https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=12573)

### E. RBI Account Aggregator Directions, 2025 (28 Nov 2025)
* **Identification:** *Reserve Bank of India (Non-Banking Financial Companies - Account Aggregator) Directions, 2025*, `RBI/DoR/2025-26/368`, dated 28 Nov 2025.
* **Questions for the PM to answer:**
  * Is the product acting as an FIU (Financial Information User), FIP (Financial Information Provider), or AA (Account Aggregator)?
  * How are consent artefacts captured, displayed, revoked, and expired?
  * What FI types are fetched and for what stated purpose?
* **Source:** [RBI (NBFC - Account Aggregator) Directions, 2025](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?Id=12936)

### F. RBI IT Governance Master Direction (7 Nov 2023; effective 1 Apr 2024)
* **Identification:** *Master Direction on Information Technology Governance, Risk, Controls and Assurance Practices*, `RBI/2023-24/107`, dated 7 Nov 2023, effective 1 Apr 2024.
* **Questions for the PM to answer:**
  * Which critical IT systems, APIs, and third-party services require board-approved IT governance, change management, and BCP/DR controls?
  * What audit trails, risk-assessment sign-offs, and assurance evidence must the feature retain?
* **Source:** [RBI Master Direction on IT Governance, Risk, Controls and Assurance Practices](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?Id=12562)

### G. RBI FREE-AI Committee Report (13 Aug 2025)
* **Identification:** *Framework for Responsible and Ethical Enablement of AI (FREE-AI) Committee Report*, dated 13 Aug 2025. **Note: this is a committee report, not a binding regulatory direction.**
* **Questions for the PM to answer (for AI/ML features):**
  * How is model explainability communicated to customers?
  * What bias testing is performed before launch and on ongoing outputs?
  * How do human override paths and AI incident reporting operate?
* **Source:** [RBI FREE-AI Committee Report (13 Aug 2025)](https://www.rbi.org.in/Scripts/PublicationReportDetails.aspx?Id=1306)

---

## 2. National Payments Corporation of India (NPCI) / UPI

### A. Unified Payments Interface (UPI) & UPI AutoPay
* **Idempotency & Replay Prevention:** All payment requests must maintain unique transaction IDs, customer reference numbers (RRN), and strict idempotency handling to prevent double-debit / double-credit.
* **Third-Party Application Providers (TPAP) Compliance:** Adherence to UI guidelines, security controls, and market-share risk monitoring frameworks.
* **UPI AutoPay Pre-Debit Notification (clause 14.8):** Explicit user consent for recurring mandate registration, seamless mandate revocation workflows, and mandatory pre-debit notification at least **24 hours prior** to debit containing at least merchant name, amount, debit date and time, Unique Mandate Number (UMN), and reason for debit.
* **Pre-Debit Notification Exemptions (clause 14.10):** Auto-replenishment mandates for **NETC FASTag**, **UPI LITE auto top-up**, and **NCMC** are exempt from the 24-hour pre-debit notification requirement.
* **Source:** [NPCI UPI Consolidated Circular](https://www.npci.org.in/uploads/UPI_Consolidated_Circular_f9c023a0ef.pdf)

---

## 3. Digital Personal Data Protection (DPDP Act, 2023 & DPDP Rules, 2025 — notified 14 Nov 2025)

* **Effective Dates:** Phased over 18 months; confirm commencement in Rule 1. Consent manager registration starts after 12 months and most Data Fiduciary obligations after 18 months. **PRD authors must state which DPDP obligations are in force on the feature's launch date.**
* **Notice & Consent Architecture:** Consent requests must be accompanied by an itemised notice available in English and the 22 languages specified in the Eighth Schedule to the Indian Constitution.
* **Purpose Limitation & Data Minimization:** Collect only data strictly required for specified purpose. Once purpose is fulfilled, data must be erased unless statutory retention (e.g., PMLA, RBI KYC) mandates otherwise.
* **Consent Manager Integration:** System must support interoperable consent capture, verification, and revocation through registered Consent Managers.
* **Children's Data Protection:** Explicit prohibition on tracking, behavioural monitoring, or targeted advertising directed at children (<18 years); verifiable parental consent required.
* **Data Breach Reporting:** Mandated reporting of personal data breaches to the Data Protection Board of India (DPBI) and to **inform affected Data Principals without delay**.
* **Source:** [PIB Explainer on DPDP Rules, 2025](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf) and [MeitY DPDP Rules, 2025](https://www.meity.gov.in/documents/act-and-policies/digital-personal-data-protection-rules-2025-gDOxUjMtQWa?pageTitle=Digital-Personal-Data-Protection-Rules-2025.pdf)

---

## 4. CERT-In Directions, under Section 70B(6), 28 April 2022 (in force 27 June 2022)

* **6-Hour Incident Notification:** Mandatory reporting of specified cybersecurity incidents (ransomware, unauthorised database access, API abuse, data breaches) to CERT-In within 6 hours of discovery.
* **NTP Clock Synchronization:** All ICT system logs, infrastructure clocks, and server instances must synchronise with National Informatics Centre (NIC) or National Physical Laboratory (NPL) NTP servers.
* **180-Day System Log Retention:** Logs must be maintained **"for a rolling period of 180 days ... within the Indian jurisdiction"**.
* **Source:** [CERT-In Directions under Section 70B(6) (28 April 2022)](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf)

---

## 5. UIDAI & Aadhaar Data Vault (ADV) — UIDAI Circular No. 14 of 2025 (4 Nov 2025)

*(Supersedes UIDAI Circular No. 8 of 2025.)*

* **Zero Storage of Raw Aadhaar:** Storing plaintext 12-digit Aadhaar numbers in general databases or application caches is prohibited.
* **Centralised Aadhaar Data Vault & HSM:** Isolated, restricted database zone using Hardware Security Modules (HSMs) conforming to **"FIPS 140-2 Level 3 or higher"**.
* **UID Tokens & Reference Keys:** Internal application systems must use randomised reference keys/UID tokens generated by UIDAI-compliant tokenisation algorithms.
* **Hosting & Audit Rules:** ADV and HSM may be hosted on-premises or on a **"MeitY-empanelled Government Community Cloud (GCC)"**, or ADV can be used as-a-service. For GCC or ADV-as-a-service, an **"annual SOC 2 Type II audit"** by a CERT-In-empanelled auditor is required.
* **Source:** [UIDAI Circular No. 14 of 2025 (4 Nov 2025)](https://uidai.gov.in/images/Circulars/Circular_no_14_of_2025.pdf) and [UIDAI ADV FAQ (3 Nov 2025)](https://www.uidai.gov.in/images/FAQs/Aadhar_Data_Vault_03112025_v10.pdf)

---

## 6. Capital Markets & Insurance (SEBI & IRDAI)

### A. SEBI Cybersecurity and Cyber Resilience Framework (CSCRF, 20 Aug 2024)
* **Circular:** `SEBI/HO/ITD-1/ITD_CSC_EXT/P/CIR/2024/113` dated 20 Aug 2024. Later clarifications and extensions apply; check SEBI's circular list.
* Tier-based resilience goals: Anticipate, Withstand, Contain, Recover, Evolve.
* API security standards, real-time SOC monitoring, and business continuity / disaster recovery drills for Market Infrastructure Institutions (MIIs) and Qualified REs.
* **Source:** [SEBI CSCRF Circular (20 Aug 2024)](https://www.sebi.gov.in/legal/circulars/aug-2024/cybersecurity-and-cyber-resilience-framework-cscrf-for-sebi-regulated-entities-res-_85964.html)

### B. IRDAI (Regulatory Sandbox & Digital Guidelines, 2024–2025) *(source to be added; verify before use)*
* Principle-based compliance for digital distribution, algorithmic policy issuance, and telematics/IoT data safeguards.
* Prohibition of dark patterns in customer journey and pre-selected policy add-ons.

---

## 7. Audit Trail & Statutory Retention Timelines

| Regulatory Mandate | Minimum Retention | Scope | Primary Source |
| :--- | :--- | :--- | :--- |
| **PMLA / Prevention of Money Laundering Act** | 5 years | Identity records, transaction ledgers, CDD records after business relationship termination | Referenced in [RBI KYC Directions, 2025](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?Id=13141) |
| **Reserve Bank of India (Commercial Banks – Know Your Customer) Directions, 2025 (28 Nov 2025)** | At least 5 years (para 50) | Transaction records and customer identification/verification files *(Note: this Direction covers commercial banks; other RE types have their own 2025 KYC Directions, so check the one for your entity)* | [RBI Commercial Banks KYC Directions, 2025](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?Id=13141) |
| **CERT-In Directions (28 Apr 2022)** | 180 days | ICT logs, access logs, network flow logs, admin access trails within Indian jurisdiction | [CERT-In Directions PDF](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf) |
| **Companies Act / Tax Records** | 8 years | Financial ledgers, invoice logs, tax settlement ledgers *(verify applicable assessment-year provisions with tax counsel)* | *(statutory tax/company law — verify with counsel)* |
