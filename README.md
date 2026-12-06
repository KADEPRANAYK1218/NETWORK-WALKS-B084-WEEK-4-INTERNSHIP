# 🔐 Penetration Testing Report: Mediroza General Hospital Web Infrastructure

**W4-FINAL | CYBERSECURITY | NETWORKWALKS**

![Risk](https://img.shields.io/badge/Overall%20Risk-CRITICAL-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Remediation%20Pending-orange?style=for-the-badge)
![Type](https://img.shields.io/badge/Engagement-Black--Box-blueviolet?style=for-the-badge)
![Authorized](https://img.shields.io/badge/Authorization-Verified-brightgreen?style=for-the-badge)
![Findings](https://img.shields.io/badge/Findings-5%20(2%20Critical%2C%201%20High%2C%202%20Medium)-yellow?style=for-the-badge)

| | |
|---|---|
| **Pentester Name (Cybersecurity Professional)** | K. Pranay Kumar |
| **Program/Batch** | B084-Networkwalks |
| **Assessment Window** | Week 4 Project — 27 November 2026 |
| **Report Issued** | 6 December 2026 |
| **Engagement Type** | Black-Box Penetration Test |
| **Client/Target** | Mediroza General Hospital — medirozahospital.com (secured written authorization) |
| **Permission secured from client?** | Yes — written authorization verified |
| **Rules of Engagement** | Target domain only; no DoS testing |
| **Phases covered** | 🟣 **Phase 1:** Reconnaissance & Access Control Bypass<br>🔵 **Phase 2:** Cryptographic Attack<br>🟢 **Phase 3:** Sensitive Data Enumeration<br>🟡 **Phase 4:** Reporting & Remediation |
| **Overall Risk Rating** | 🔴 **CRITICAL** |

<div align="center">

### 🚦 Severity Breakdown
![Critical](https://img.shields.io/badge/CRITICAL-2-critical?style=flat-square&color=d73a49)
![High](https://img.shields.io/badge/HIGH-1-orange?style=flat-square&color=e8730f)
![Medium](https://img.shields.io/badge/MEDIUM-2-yellow?style=flat-square&color=dbab09)

</div>

## 📑 Table of Contents
1. [Liability Disclaimer](#1-liability-disclaimer)
2. [Executive Summary](#2-executive-summary)
3. [Scope & Tools Used](#3-scope--tools-used)
4. [Activities Performed / Findings](#4-activities-performed--findings)
5. [Risk Rating Summary](#5-risk-rating-summary)
6. [Recommendations](#6-recommendations)
7. [Conclusion](#7-conclusion)
8. [Evidences Collected](#8-evidences-collected)

---

## 1. Liability Disclaimer

I have performed these activities only on the systems & devices where I had secured written permission. This engagement was authorized in writing by Mediroza General Hospital prior to any testing, and all activity stayed within the agreed scope (the public web application at medirozahospital.com only — no social engineering, no Denial-of-Service techniques). All of this material is for education and research purposes as part of the Network Walks Internship Program. Do not use anything from here to break the law. The instructor, the authors and Networkwalks are not responsible for what you do with this knowledge. Every action you take is your own responsibility. Misuse can lead to criminal charges, heavy fines, loss of your job and a permanent record. In most countries unauthorised access is a crime even when nothing is damaged.

## 2. Executive Summary

This report covers the Week 4 project of my Cybersecurity internship at Networkwalks: a black-box penetration test against Mediroza General Hospital's public web infrastructure, carried out under written authorization. The engagement followed four phases — reconnaissance, authentication-layer exploitation, cryptographic attack, and sensitive-data enumeration — and achieved all four planned milestones (M1–M4).

Five findings were confirmed — two Critical, one High, and two Medium — ending in a full unauthenticated bypass of the Patient Portal, decryption of three confidential pathology lab reports, and discovery of an exposed internal database backup containing staff salary records and shareholder data.

The root cause chain was straightforward: an unsanitized login query let authentication be bypassed outright; the lab reports it protected were secured only with weak, crackable passwords; and the PDFs the lab system generated carried metadata pointing directly at an unprotected database backup. Each weakness compounded the next, so the recommendations in [Section 6](#6-recommendations) are meant to be treated as one coordinated remediation plan rather than independent fixes.

## 3. Scope & Tools Used

**Scope:** `https://medirozahospital.com` — public web application, endpoints, and hosted directories only. Full black-box test, no prior credentials, source code, or internal documentation. Social engineering and DoS techniques were explicitly out of scope, and no live brute-force traffic was sent to the login endpoint — all password cracking was done offline against locally extracted hashes.

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![SQLi](https://img.shields.io/badge/SQL_Injection-black?style=flat-square&logo=mysql&logoColor=white)
![PDF Cracking](https://img.shields.io/badge/PDF_Hash_Cracking-informational?style=flat-square&color=6f42c1)
![qpdf](https://img.shields.io/badge/qpdf-decryption-blue?style=flat-square)
![exiftool](https://img.shields.io/badge/exiftool-metadata_analysis-green?style=flat-square)

| Tool | What it does |
|---|---|
| 🐉 Kali Linux + browser dev tools + curl | Reconnaissance, request inspection, and SQL injection testing. |
| 🧮 NetworkWalks Hash Calculator | Extracts crackable `$pdf$` hashes (pdf2john/hashcat-compatible) from protected PDFs. |
| 🔓 NetworkWalks Password Cracker | Offline dictionary attacks against the extracted PDF hashes. |
| 🗝️ qpdf | Decrypts the retrieved reports once their passwords were recovered. |
| 🔍 exiftool | Inspects document metadata embedded in the decrypted PDFs. |

## 4. Activities Performed / Findings

### 4.1 Reconnaissance & Authentication Bypass — Milestone 1
![CRITICAL](https://img.shields.io/badge/SEVERITY-CRITICAL-d73a49?style=flat-square)

A request to `robots.txt` disclosed three directories explicitly excluded from search indexing — `/patient/`, `/staff/` and `/old/` — effectively a signpost to the application's most sensitive areas.

The Patient Portal login page at `/patient/login.php` returned clean, expected error states for ordinary invalid credentials ("Username not found", "Incorrect password"), suggesting normal backend validation. Submitting a single quote into the username field broke the underlying query and returned a verbose MySQL error, confirming the input was concatenated directly into a SQL statement with no sanitization or parameterization.

A boolean tautology payload (`' OR '1'='1`) bypassed authentication entirely and returned a fully authenticated Patient Portal session, from which three confidential, password-protected pathology reports (LR-2024-1187, LR-2024-1192, LR-2024-1205) were downloaded.

### 4.2 Cryptographic Hash Extraction & Password Cracking — Milestone 2
![HIGH](https://img.shields.io/badge/SEVERITY-HIGH-e8730f?style=flat-square)

All three downloaded reports used legacy PDF encryption (Revision 3, Version 2, 128-bit RC4 with MD5 key derivation) — a scheme with no meaningful resistance to offline password recovery. A crackable `$pdf$` hash was extracted from each file.

| Retrieved File | Lab Reference | Encryption | Cracked Password |
|---|---|---|---|
| patient_report_1.pdf | LR-2024-1187 | PDF R3 / V2, 128-bit RC4+MD5 | `123456` |
| patient_report_2.pdf | LR-2024-1192 | PDF R3 / V2, 128-bit RC4+MD5 | `password` |
| patient_report_3.pdf | LR-2024-1205 | PDF R3 / V2, 128-bit RC4+MD5 | `!@#$%^&` (100-word list failed; cracked with an extended ~3,500-word list) |

Each recovered password was used with `qpdf` to decrypt its file, confirming full patient pathology data was exposed — exactly the data the encryption was meant to protect.

### 4.3 Metadata Review — Sensitive Information Disclosure
![MEDIUM](https://img.shields.io/badge/SEVERITY-MEDIUM-dbab09?style=flat-square)

Inspecting the decrypted files' embedded metadata with `exiftool` surfaced more than ordinary authorship fields. One file's Author field named an internal staff account, and its Comments field read verbatim: *"DB backup moved to /old before site migration, do not delete"* — an internal operational note that should never have shipped inside a patient-facing document, and one that pointed directly at the next finding.

### 4.4 Exposed Internal Database Backup — Milestone 3
![CRITICAL](https://img.shields.io/badge/SEVERITY-CRITICAL-d73a49?style=flat-square)

Acting on the metadata lead and the `/old/` disallow entry from `robots.txt`, requesting the backup path directly returned a complete, unencrypted MySQL dump with no authentication required — the hospital's internal HR database, including the full staff roster with job titles, departments, national ID numbers and monthly salaries, plus a separate table of hospital shareholder holdings. All of it was retrievable by anyone with the URL, with no login, token, or IP restriction of any kind.

### 4.5 Reporting & Remediation — Milestone 4

Evidence was consolidated, each finding assigned a severity rating, and remediation guidance was drafted for every finding (see [Section 6](#6-recommendations)).

## 5. Risk Rating Summary

| ID | Finding | Severity | Impact Summary |
|---|---|---|---|
| `VULN-01` | SQL injection authentication bypass (`/patient/login.php`) | ![CRITICAL](https://img.shields.io/badge/-CRITICAL-d73a49?style=flat-square) | Unauthenticated attacker gains full access to any patient's lab-report account via a boolean-tautology payload. |
| `VULN-02` | Publicly accessible legacy SQL database backup (`/old/mediroza_db_backup_2019.sql`) | ![CRITICAL](https://img.shields.io/badge/-CRITICAL-d73a49?style=flat-square) | Unauthenticated download exposes staff PII, national ID numbers, salaries, and shareholder records — POPIA/GDPR exposure. |
| `VULN-03` | Weak PDF encryption and dictionary-crackable passwords on lab reports | ![HIGH](https://img.shields.io/badge/-HIGH-e8730f?style=flat-square) | Legacy 128-bit RC4/MD5 PDF encryption and weak passwords (e.g. "123456") allow offline decryption of pathology results. |
| `VULN-04` | Sensitive document metadata disclosure in generated PDFs | ![MEDIUM](https://img.shields.io/badge/-MEDIUM-dbab09?style=flat-square) | PDF Author/Comment fields leaked an internal engineer's name and a direct reference to the backup path later exploited in VULN-02. |
| `VULN-05` | Directory listing enabled and sensitive paths disclosed via `robots.txt` | ![MEDIUM](https://img.shields.io/badge/-MEDIUM-dbab09?style=flat-square) | `robots.txt` and open directory indexing reveal `/patient/`, `/staff/` and `/old/`, exposing internal script names and a large error log. |

**Risk level key:** 🔴 Critical &nbsp; 🟠 High &nbsp; 🟡 Medium &nbsp; 🟢 Low

## 6. Recommendations

![Immediate](https://img.shields.io/badge/PRIORITY-IMMEDIATE-d73a49?style=flat-square) ![High](https://img.shields.io/badge/PRIORITY-HIGH-e8730f?style=flat-square) ![Medium](https://img.shields.io/badge/PRIORITY-MEDIUM-dbab09?style=flat-square)

Items 1 and 2 are immediate: both are trivially exploitable today by any unauthenticated external party. No single fix closes this chain — these should be treated as a coordinated remediation plan, with 6.1 and 6.2 addressed before any other production change.

1. 🔴 **Eliminate the SQL injection (VULN-01) — Immediate.** Rebuild `login.php` and every database-driven script to use parameterized queries (mysqli prepared statements or PDO); disable verbose error output in production (`display_errors = Off`, `log_errors = On`); restrict the application's DB account to the minimum privileges it needs.
2. 🔴 **Remove the exposed database backup (VULN-02) — Immediate.** Delete `/old/mediroza_db_backup_2019.sql` immediately and sweep the web root for any other `.sql`/`.bak`/`.dump`/`.zip` files; move backups to encrypted, non-web-accessible storage; audit server logs for prior downloads and notify affected staff/shareholders; rotate any exposed credentials or identifiers.
3. 🟠 **Upgrade PDF protection (VULN-03) — High Priority.** Replace legacy PDF R3/128-bit RC4 encryption with PDF 2.0/AES-256 in the lab report pipeline; stop using static/predictable passwords — generate a unique, high-entropy password per report and deliver it out-of-band, never alongside the file.
4. 🟡 **Strip sensitive metadata from generated documents (VULN-04) — Medium Priority.** Configure the report-generation pipeline to omit or sanitize Author, Comments and Producer fields before a PDF is delivered externally; never embed internal operational notes (file paths, migration status, staff usernames) in patient-facing documents.
5. 🟡 **Harden server configuration and `robots.txt` (VULN-05) — Medium Priority.** Disable directory listing (`Options -Indexes` or equivalent) across all web-accessible directories; block external access to `error_log` and other diagnostic files via server rewrite rules; remove sensitive paths from `robots.txt` and enforce access control server-side instead (a disallow entry only hints to search engines, it does not restrict access).

## 7. Conclusion

This engagement met all four planned milestones and demonstrated a realistic, end-to-end attack path against Mediroza General Hospital's patient-facing infrastructure — from an unauthenticated SQL injection, through weak cryptographic controls on clinical documents, to a fully exposed internal database backup reached via a trail left in document metadata.

Each stage on its own might have been contained; chained together, they produced full compromise of patient records, staff PII, and shareholder data with no credentials required at any step. This is the core lesson of the engagement: small, individually "medium" weaknesses (metadata leakage, verbose errors, a disallow entry in `robots.txt`) can combine into a critical compromise when a single foundational flaw — the unsanitized login query — is present. Remediation must therefore be coordinated across the whole chain, not applied finding-by-finding.

## 8. Evidences Collected

The full report (`Mediroza_Penetration_Testing_Report.pdf`) contains 22 figures documenting each step below with screenshots (patient-identifying and credential values blurred where applicable):

| Figure | Description |
|---|---|
| 1 | `robots.txt` disclosing `/patient/`, `/staff/` and `/old/`     <img width="1919" height="237" alt="image" src="https://github.com/user-attachments/assets/7cd7d6bd-eff8-4d4b-8d8f-eb3f43dae834" />|
| 2 | Patient Portal login page     <img width="1919" height="859" alt="image" src="https://github.com/user-attachments/assets/88669c2e-8924-4a29-935f-3dcd3e1923d4" />|
| 3–4 | Standard validation responses for invalid username / incorrect password    <img width="1919" height="874" alt="image" src="https://github.com/user-attachments/assets/dfc8abbd-97d9-4dd7-b327-7651aa925f03" />  <img width="1919" height="676" alt="image" src="https://github.com/user-attachments/assets/aeca16e6-46a9-4c7e-9dde-2ea5e76aa8c5" /> |
| 5 | Unhandled `mysqli_query()` syntax error confirming SQL injection |
| 6 | Authenticated Patient Portal reached via SQL injection bypass  <img width="1919" height="855" alt="image" src="https://github.com/user-attachments/assets/e6aec186-1567-4c5a-a41c-a0592c06bc90" /> |
| 7–9 | `$pdf$` hashes extracted from reports 1–3 <img width="1917" height="962" alt="image" src="https://github.com/user-attachments/assets/f7898241-6f98-4c99-900a-84c20ea386d3" />    <img width="1917" height="962" alt="image" src="https://github.com/user-attachments/assets/8c9c965b-b074-4eab-8302-f77b8c61cc6c" />  <img width="1911" height="968" alt="image" src="https://github.com/user-attachments/assets/bbbe7b20-9784-4897-8df1-79d275f621c8" />|
| 10 | Initial 100-word dictionary attack against report 3 fails   <img width="1902" height="973" alt="image" src="https://github.com/user-attachments/assets/5911403e-45d0-47da-ad7c-6e49bc070dfb" />|
| 11–13 | Passwords recovered for reports 3, 1 and 2 (values blurred) |
| 14 | `qpdf` decryption of all three reports   <img width="1696" height="578" alt="image" src="https://github.com/user-attachments/assets/dfacad3e-00a7-40e9-b461-6be127488593" />|
| 15 | Decrypted reports alongside original encrypted downloads  <img width="1543" height="613" alt="image" src="https://github.com/user-attachments/assets/a5d59241-5e1c-4258-a4a2-8c7ebfb31d80" />|
| 16–18 | Decrypted pathology reports, Lab Refs LR-2024-1187 / 1192 / 1205 (patient details blurred)  
<img width="1241" height="1754" alt="image" src="https://github.com/user-attachments/assets/3d1799ac-229a-42b0-b596-a3e1a78fb7d7" />
<img width="1241" height="1754" alt="image" src="https://github.com/user-attachments/assets/2b27fa7f-e0c3-40ae-b4a7-14f36d3bd10b" />
<img width="1241" height="1754" alt="image" src="https://github.com/user-attachments/assets/3ea29bc7-d4d0-4124-8d60-c51b37e41a1e" />|
| 19 | `exiftool` output revealing internal author and the database backup note    <img width="1053" height="754" alt="image" src="https://github.com/user-attachments/assets/ed64db1a-a36e-4a01-9137-fa6087941db6" />|
| 20–21 | Exposed staff salary table (names/salaries blurred) <img width="1754" height="1241" alt="image" src="https://github.com/user-attachments/assets/5ef57a15-4d3a-448e-9843-cd902332cb64" /> <img width="1754" height="1241" alt="image" src="https://github.com/user-attachments/assets/9a1fe549-f758-441e-8667-5709b26d743f" />|
| 22 | Exposed hospital shareholder register (names/holdings blurred)  <img width="1754" height="1241" alt="image" src="https://github.com/user-attachments/assets/d2e05245-3a09-43eb-9979-269783274b78" /> |

---

<div align="center">

*-End-*

### 🧑‍💻 Author
🛡️ **K. Pranay Kumar**
Cybersecurity Professional B084

![Program](https://img.shields.io/badge/Program-Networkwalks-6f42c1?style=for-the-badge)
![Week](https://img.shields.io/badge/Week-04-blue?style=for-the-badge)
![Client](https://img.shields.io/badge/Client-Mediroza%20General%20Hospital-20c997?style=for-the-badge)

</div>
