# NETWORKWALKS-B082-WK4
End-to-end web application penetration testing lab covering reconnaissance, SQL injection login bypass, PDF password cracking, metadata analysis, and database exposure remediation

# Mediroza General Hospital — Web Application Penetration Test (Batch B082 | Week 4)

## Project Overview
This repository documents a structured, four-milestone penetration testing engagement conducted against an authorized target environment (`https://medirozahospital.com`) as part of the **Networkwalks Cybersecurity Internship (Batch B082)**.

The assessment demonstrates how low-severity information disclosures can chain together with critical misconfigurations—leading from initial enumeration to full unauthorized access to patient documents, staff payroll records, and shareholder data.

> **Disclaimer:** This assessment was conducted strictly for educational purposes within an authorized lab environment owned by Networkwalks. Never test or apply these techniques against systems without explicit written permission.

---


---

## Milestone 1: Recon & SQL Injection Login Bypass
1. **Directory Recon:** Checked `curl https://medirozahospital.com/robots.txt`, revealing hidden paths: `/patient/`, `/staff/`, and `/old/`.
2. **Username Enumeration:** On `/patient/login.php`, testing `bob` returned `Username not found`, while `admin` returned `Incorrect password`—confirming `admin` is a valid account.
3. **SQL Injection & Bypass:** Submitting `admin'` triggered a raw `mysqli_query()` syntax error. Injecting `admin' --` with any password commented out the password check and granted access to three patient PDF reports (`patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`).

---

## Milestone 2: PDF Password Cracking & Decryption
1. **Hash Extraction & Cracking:** Extracted `$pdf$` hashes via the Networkwalks Hash Calculator and cracked them with the Password Cracker:
   * `patient_report_1.pdf` → **`123456`** *(Built-in top-100 wordlist)*
   * `patient_report_2.pdf` → **`password`** *(Built-in top-100 wordlist)*
   * `patient_report_3.pdf` → **`!@#$%^&`** *(Expanded JTR wordlist)*
2. **Decryption:** Unlocked Report 3 to inspect hidden metadata:
   ```bash
   qpdf --password='!@#$%^&' --decrypt patient_report_3.pdf report3_open.pdf


Milestone 3: Metadata Forensics & Database ExposureMetadata Analysis: Running exiftool report3_open.pdf revealed:Author: j.malikComments: DB backup moved to /old before site migration, do not deleteDatabase Dump: Navigated to /old/, where directory listing exposed mediroza_db_backup_2019.sql, and downloaded it via wget.Attack Chain Link: Parsing the SQL backup exposed plaintext staff salaries and shareholders records, tying j.malik directly to Jameel Malik (IT Systems Administrator).

Milestone 4: Findings & Remediation#VulnerabilityLocationRiskRemediation1Username enumeration/patient/login.phpMediumUse generic error messages ("Invalid credentials")2SQL injection login bypass/patient/login.phpCriticalUse parameterized queries / prepared statements3Exposed patient PDFs/patient/reports/HighStore files outside web root behind session auth4Weak PDF passwordspatient_report_*.pdf HighEnforce strong, unique passwords5Sensitive PDF metadatapatient_report_3.pdfMediumStrip metadata (exiftool -all= filename.pdf)6

Directory listing enabled/old/Critical Disable directory indexing (Options -Indexes)7Plaintext DB backup exposed/old/mediroza_db_backup_2019.sqlCriticalRemove legacy backups from public web directories
DisclaimerConducted strictly for educational purposes in an authorized Networkwalks lab environment. Never test systems without explicit written permission.
### Milestone 1: Initial Access
  curl [https://medirozahospital.com/robots.txt](https://medirozahospital.com/robots.txt)
