# Mediroza General Hospital — Week 4 Penetration Test

**NetworkWalks · Batch B084 · Week 4 · Black-box penetration test**

This repository documents an authorised, five-day black-box penetration testing exercise against the public-facing Mediroza General Hospital web application. The assessment followed the Week 4 project milestones: initial access, recovery of three encrypted PDF reports, analysis of recovered document metadata, discovery of an exposed database backup, and documentation of the resulting security findings.

> **Authorisation and responsible-use notice**  
> This work was completed in a controlled educational environment under the written authorisation described in the NetworkWalks project brief. Testing was limited to the stated target and agreed rules of engagement. Do not apply these techniques to systems outside an explicitly authorised scope.

**Assessment target:** `https://medirozahospital.com`  
**Engagement:** Black-box penetration test  
**Batch / week:** B084 / Week 4  
**Duration:** 5 days  
**Tester platform:** Kali Linux 2026.3 running in VirtualBox  
**Report date:** 4 December 2026

**Full report:** [Mediroza_Pentest_Report_B084.docx](Mediroza_Pentest_Report_B084.docx)  
The report file should be placed in the repository root with the filename shown above.

---

## Contents

- [Project objectives](#project-objectives)
- [Scope and rules of engagement](#scope-and-rules-of-engagement)
- [Methodology and attack path](#methodology-and-attack-path)
- [Tools used](#tools-used)
- [Findings summary](#findings-summary)
- [Technical findings and screenshot evidence](#technical-findings-and-screenshot-evidence)
- [Remediation overview](#remediation-overview)
- [Assessment limitations](#assessment-limitations)
- [Repository structure](#repository-structure)
- [Disclaimer](#disclaimer)

## Project objectives

The exercise was designed to assess the externally accessible web application and document the practical impact of weaknesses discovered during testing. The main objectives were to identify exposed entry points, assess authentication behaviour and user-input handling, retrieve the three protected patient PDF reports through the permitted test workflow, evaluate the strength of their password protection, inspect recovered files for useful metadata, and investigate the server-side exposure indicated by the evidence.

The final milestone was to produce a professional penetration testing report supported by screenshots and actionable remediation recommendations.

## Scope and rules of engagement

| Item | Description |
|---|---|
| Client | Mediroza General Hospital |
| Target | `https://medirozahospital.com` |
| Assessment type | Full black-box penetration test |
| Duration | 5 days |
| Authorisation | Written authorisation was granted for the exercise |
| In scope | The stated target domain and web application paths discovered during the assessment |
| Out of scope | Internal network testing, physical access, social engineering, denial-of-service testing, and systems outside the agreed target |

Testing was performed independently and manually from the Kali Linux virtual machine. No automated vulnerability scanner was used. The findings below are based on the behaviours and files observed during the assessment, rather than scanner-generated results.

## Methodology and attack path

The investigation followed the evidence from one milestone into the next. A detail discovered during reconnaissance later became the route to the exposed backup.

```text
robots.txt reconnaissance
        |
        v
Patient portal discovery
        |
        v
Username enumeration
        |
        v
SQL injection in login input
        |
        v
Unauthorised access to the patient portal
        |
        v
Download of three encrypted PDF reports
        |
        v
PDF hash extraction and password recovery
        |
        v
PDF metadata inspection
        |
        v
Discovery of the /old/ directory
        |
        v
Publicly listed SQL backup
        |
        v
Analysis of staff and shareholder records
```

### Assessment stages

**1. Reconnaissance:** The target's `robots.txt` file was reviewed. Its disallowed paths included `/patient/`, `/staff/` and `/old/`. The patient path led to the portal login page; the old directory was retained as a lead for later investigation.

**2. Authentication testing:** The login page was tested for account enumeration and input-handling weaknesses. Different responses were returned for a non-existent username and the `admin` account. A single quote in the username input produced a database syntax error, and a crafted input subsequently bypassed the login check.

**3. Document access:** The portal listed three password-protected pathology PDF reports. All three files were downloaded for the authorised exercise and retained for offline analysis.

**4. PDF password assessment:** Hashes were extracted from the PDFs using `pdf2john` and tested offline with John the Ripper and the `rockyou.txt` wordlist. All three passwords were recovered. `qpdf` was then used to create unlocked copies for further inspection.

**5. Metadata analysis:** ExifTool was used to inspect the recovered PDFs. The third report contained an Author value of `j.malik` and a Comments field pointing to `/old/` with a note about a database backup.

**6. Backup discovery:** The `/old/` directory was revisited. Directory listing was enabled and exposed `mediroza_db_backup_2019.sql`, which could be downloaded without authentication.

**7. Data analysis:** The SQL backup was examined as a static file. It contained a `staff` table with 30 employee records and a `shareholders` table with 10 records. The metadata username was correlated with the IT Systems Administrator record in the staff table.

## Tools used

| Tool | Purpose |
|---|---|
| Kali Linux 2026.3 (VirtualBox) | Testing environment |
| Chromium | Manual reconnaissance, login-form interaction, and directory-listing review |
| Burp Suite Community | HTTP request inspection and replay, as documented in the assessment report |
| `pdf2john.pl` | Extraction of password-cracking hashes from encrypted PDF files |
| John the Ripper | Offline wordlist-based password assessment |
| `rockyou.txt` | Wordlist used during the PDF password assessment |
| `qpdf` | Creation of decrypted PDF copies after password recovery |
| ExifTool | Inspection of PDF metadata fields |
| `wget` | Retrieval of the exposed SQL backup over HTTPS |
| Thunar | Local file verification and review |

## Findings summary

Seven findings were documented. The severity distribution is **3 Critical, 2 High and 2 Medium**.

| # | Vulnerability | Location | Risk |
|---:|---|---|---|
| 1 | Username enumeration on login page | `patient/login.php` | Medium |
| 2 | SQL injection login bypass | `patient/login.php` (username parameter) | Critical |
| 3 | Encrypted PDFs accessible after login bypass | `patient/portal.php` (reports listing) | High |
| 4 | Weak PDF passwords crackable with a wordlist | `patient_report_*.pdf` | High |
| 5 | Sensitive metadata left in patient PDF files | `patient_report_3.pdf` | Medium |
| 6 | Forgotten backup folder with directory listing enabled | `/old/` | Critical |
| 7 | Confidential staff salary, personal/contact and shareholder data in plain text | `/old/mediroza_db_backup_2019.sql` | Critical |

### Risk-rating context

The ratings consider both exploitability and demonstrated impact. Username enumeration and metadata leakage were rated Medium because they disclose useful information but do not independently provide the same level of access as the other findings. The login SQL injection was rated Critical because it bypassed authentication. The exposed PDFs and weak PDF passwords were rated High individually, while their combination materially increased the impact on patient confidentiality. The publicly accessible backup directory and the confidential records contained in the SQL file were rated Critical because they exposed sensitive organisational data without authentication.

## Technical findings and screenshot evidence

The following evidence images are stored in [`screenshots/`](screenshots/). Expand each section to view the corresponding screenshots. The filenames are retained in a consistent numbered format to make it easier to reference them from the report.

### Reconnaissance

The `robots.txt` file disclosed the patient, staff and old paths. The patient path led to the login page used for the subsequent tests.

<details>
<summary>View reconnaissance evidence (2 screenshots)</summary>

**Screenshot — `01_robots_txt.png`: robots.txt paths**

![robots.txt showing disallowed paths](screenshots/01_robots_txt.png)

**Screenshot — `02_patient_login.png`: patient portal login page**

![Patient portal login page](screenshots/02_patient_login.png)

</details>

### Finding 1 — Username enumeration

**Location:** `patient/login.php`  
**Risk:** Medium

The login page returned different messages for a fabricated username and the valid `admin` username. This response difference allowed the existence of an account to be determined without successful authentication.

**Impact:** An unauthenticated user could confirm valid usernames and use that information to make subsequent account-focused attacks more efficient.

<details>
<summary>View username-enumeration evidence (2 screenshots)</summary>

**Screenshot — `03a_username_not_found.png`: non-existent username response**

![Invalid username response](screenshots/03a_username_not_found.png)

**Screenshot — `03b_admin_valid_user.png`: valid username response**

![Admin username response](screenshots/03b_admin_valid_user.png)

</details>

### Finding 2 — SQL injection authentication bypass

**Location:** `patient/login.php` (username parameter)  
**Risk:** Critical

Submitting a single quote in the username field produced a raw MySQLi syntax error, indicating that user input affected the database query. A crafted input then bypassed the authentication check and allowed access to the patient portal without valid credentials.

**Impact:** The flaw provided unauthorised access to a restricted application area and formed the entry point for the subsequent document exposure.

<details>
<summary>View SQL injection evidence (2 screenshots)</summary>

**Screenshot — `04_sql_injection_error.png`: database syntax error**

![SQL syntax error from the login input](screenshots/04_sql_injection_error.png)

**Screenshot — `05_sql_injection_bypass.png`: authentication-bypass input**

![SQL injection authentication bypass evidence](screenshots/05_sql_injection_bypass.png)

</details>

### Finding 3 — Encrypted PDFs accessible after login bypass

**Location:** `patient/portal.php` (reports listing)  
**Risk:** High

After the authentication bypass, the patient portal displayed three password-protected pathology reports. The files were downloadable despite the absence of valid login credentials. Their PDF encryption is assessed separately in Finding 4.

**Impact:** The authentication flaw exposed patient reports to an unauthorised user. Password protection added a further barrier, but did not prevent the files from being obtained for offline analysis.

<details>
<summary>View patient-report access evidence (2 screenshots)</summary>

**Screenshot — `06_patient_reports_portal.png`: reports listed in the patient portal**

![Three reports listed in the portal](screenshots/06_patient_reports_portal.png)

**Screenshot — `07_downloaded_pdfs.png`: downloaded PDF files**

![Three PDF files downloaded for analysis](screenshots/07_downloaded_pdfs.png)

</details>

### Finding 4 — Weak PDF passwords

**Location:** `patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`  
**Risk:** High

Password hashes were extracted from all three reports with `pdf2john` and tested offline using John the Ripper and the `rockyou.txt` wordlist. All three passwords were recovered. The recovered passwords were then used with `qpdf` to produce unlocked copies for metadata inspection.

**Impact:** The password protection did not provide effective confidentiality against a wordlist-based offline attack. This increased the practical impact of the document exposure identified in Finding 3.

<details>
<summary>View PDF hash, cracking and decryption evidence (7 screenshots)</summary>

**Screenshot — `08_pdf_hashes.png`: extracted PDF hashes**

![PDF hashes extracted using pdf2john](screenshots/08_pdf_hashes.png)

**Screenshot — `09_pdf1_password_cracked.png`: password recovery for report 1**

![First PDF password recovery](screenshots/09_pdf1_password_cracked.png)

**Screenshot — `10_pdf2_password_cracked.png`: password recovery for report 2**

![Second PDF password recovery](screenshots/10_pdf2_password_cracked.png)

**Screenshot — `11_pdf3_password_cracked.png`: password recovery for report 3**

![Third PDF password recovery](screenshots/11_pdf3_password_cracked.png)

**Screenshot — `12_pdf_opened.png`: PDF opened after recovery**

![Recovered PDF opened](screenshots/12_pdf_opened.png)

**Screenshot — `13_pdf_unlocked.png`: decrypted copies created with qpdf**

![Unlocked PDF copies](screenshots/13_pdf_unlocked.png)

**Screenshot — `14_unlocked_pdf.png`: all three unlocked reports**

![Three unlocked PDF reports](screenshots/14_unlocked_pdf.png)

</details>

### Finding 5 — Sensitive metadata left in patient PDF files

**Location:** `patient_report_3.pdf`  
**Risk:** Medium

ExifTool was used to inspect the metadata of the recovered reports. The third report contained the Author value `j.malik` and a Comments field referring to a database backup moved to `/old/`. This information provided a lead to a directory already observed during reconnaissance.

**Impact:** The document exposed an internal username and an operational note that revealed a potentially sensitive server path. The information was useful in discovering the exposed backup documented in Finding 6.

<details>
<summary>View PDF metadata evidence (3 screenshots)</summary>

**Screenshot — `15a_pdf1_metadata.png`: metadata from report 1**

![First PDF metadata](screenshots/15a_pdf1_metadata.png)

**Screenshot — `15b_pdf2_metadata.png`: metadata from report 2**

![Second PDF metadata](screenshots/15b_pdf2_metadata.png)

**Screenshot — `15c_pdf3_metadata.png`: metadata from report 3**

![Third PDF metadata with internal note](screenshots/15c_pdf3_metadata.png)

</details>

### Finding 6 — Forgotten backup folder with directory listing enabled

**Location:** `/old/`  
**Risk:** Critical

The `/old/` path was identified in `robots.txt` and later referenced in the third PDF's metadata. Accessing the directory showed a publicly viewable file listing containing `mediroza_db_backup_2019.sql`. The backup could be downloaded without authentication.

**Impact:** Directory listing exposed a database backup that should not have been stored in a publicly accessible web directory. The contents of the backup are detailed in Finding 7.

<details>
<summary>View backup-directory evidence (2 screenshots)</summary>

**Screenshot — `16_old_directory_listing.png`: public directory listing**

![Old directory listing](screenshots/16_old_directory_listing.png)

**Screenshot — `17_database_backup_download.png`: database backup download**

![SQL backup downloaded](screenshots/17_database_backup_download.png)

</details>

### Finding 7 — Confidential staff and shareholder data in plain text

**Location:** `/old/mediroza_db_backup_2019.sql`  
**Risk:** Critical

The downloaded SQL backup contained two relevant tables. The `staff` table held 30 employee records, including names, job titles, departments, email addresses, phone numbers, national identification numbers and monthly salaries. The `shareholders` table held 10 records, including shareholder names, ownership percentages, number of shares held and share classes.

For this repository summary, the exposed information is described by category rather than reproducing individual contact details or national identification numbers. The full assessment report contains the report's selected, limited staff and shareholder summaries.

The `j.malik` value found in the third PDF's metadata was correlated with the staff-table record for Jameel Malik, whose listed job title was IT Systems Administrator. This is a correlation between the metadata value and the staff record; it does not independently establish who moved the backup or authored the note.

**Impact:** The backup disclosed confidential employee and corporate-ownership information to unauthenticated users. The exposure creates potential privacy, identity, financial and reputational risks.

<details>
<summary>View database-exposure evidence (3 screenshots)</summary>

**Screenshot — `18_staff_salary_data.png`: staff salary data**

![Staff salary data from the SQL backup](screenshots/18_staff_salary_data.png)

**Screenshot — `19_shareholder_data.png`: shareholder data**

![Shareholder data from the SQL backup](screenshots/19_shareholder_data.png)

**Screenshot — `20_metadata_database_correlation.png`: metadata and staff-record correlation**

![Correlation between j.malik metadata and the staff record](screenshots/20_metadata_database_correlation.png)

</details>

## Remediation overview

| Finding | Recommended remediation |
|---|---|
| Username enumeration | Return the same generic authentication error for unknown usernames and incorrect passwords. Avoid response-timing differences that could reveal account validity. |
| SQL injection | Use parameterised queries or prepared statements for all database operations. Disable verbose database errors in production and log details server-side. Apply least-privilege permissions to the application database account. |
| PDF access control | Store patient reports outside the public web root and enforce authenticated, per-user authorisation before download. Do not rely on a shared PDF password as the primary access control. |
| Weak PDF passwords | Use strong, randomly generated and unique passwords where document encryption is retained as defence in depth. Avoid common words and predictable patterns. |
| PDF metadata | Remove unnecessary metadata before distribution and prevent internal usernames, server paths and operational comments from being embedded in generated reports. |
| Directory listing and backup exposure | Disable directory listing, remove the `/old/` directory from public access, and store backups in a dedicated access-controlled location with encryption and a retention policy. |
| Staff and shareholder data | Restrict access to HR and corporate-governance exports, minimise the data included in backups, and assess the incident under the organisation's privacy and incident-response procedures. |

General hardening should also include secure-coding training, appropriate web-application protections as a supporting layer (not a substitute for fixing vulnerable code), and periodic independent security assessments.

## Assessment limitations

- Testing was restricted to the stated public web application and target domain.
- No internal network assessment, physical testing, social engineering or denial-of-service testing was performed.
- No automated vulnerability scanner was used; the assessment was performed manually.
- Finding 7 is based on static analysis of the recovered SQL backup, not a live connection to the hospital's current database. The SQL file identifies itself as a backup generated on **27 August 2019**; therefore, the records should not be interpreted as a verified representation of current staff or shareholder data.
- The assessment demonstrates the identified access paths and exposures. Potential follow-on consequences are described as risks, not as actions confirmed to have been performed.

## Repository structure

The repository is intended to keep the report and its supporting screenshot evidence together:

```text
.
├── README.md
├── Mediroza_Pentest_Report_B084.docx
└── screenshots/
    ├── 01_robots_txt.png
    ├── 02_patient_login.png
    ├── 03a_username_not_found.png
    ├── 03b_admin_valid_user.png
    ├── 04_sql_injection_error.png
    ├── 05_sql_injection_bypass.png
    ├── 06_patient_reports_portal.png
    ├── 07_downloaded_pdfs.png
    ├── 08_pdf_hashes.png
    ├── 09_pdf1_password_cracked.png
    ├── 10_pdf2_password_cracked.png
    ├── 11_pdf3_password_cracked.png
    ├── 12_pdf_opened.png
    ├── 13_pdf_unlocked.png
    ├── 14_unlocked_pdf.png
    ├── 15a_pdf1_metadata.png
    ├── 15b_pdf2_metadata.png
    ├── 15c_pdf3_metadata.png
    ├── 16_old_directory_listing.png
    ├── 17_database_backup_download.png
    ├── 18_staff_salary_data.png
    ├── 19_shareholder_data.png
    └── 20_metadata_database_correlation.png
```

## Disclaimer

This repository is a record of an authorised educational penetration testing exercise. The material is provided for learning and defensive security purposes. Do not use the techniques described here against any system unless you have explicit written permission and a clearly defined scope. Follow the programme's disclosure rules before publishing assessment evidence.
