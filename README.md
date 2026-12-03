# NETWORKWALKS-B082-WK4
End-to-end web application penetration testing lab covering reconnaissance, SQL injection login bypass, PDF password cracking, metadata analysis, and database exposure remediation

# Mediroza General Hospital — Web Application Penetration Test (Batch B082 | Week 4)

## Project Overview
This repository documents a structured, four-milestone penetration testing engagement conducted against an authorized target environment (`https://medirozahospital.com`) as part of the **Networkwalks Cybersecurity Internship (Batch B082)**.

The assessment demonstrates how low-severity information disclosures can chain together with critical misconfigurations—leading from initial enumeration to full unauthorized access to patient documents, staff payroll records, and shareholder data.

> **Disclaimer:** This assessment was conducted strictly for educational purposes within an authorized lab environment owned by Networkwalks. Never test or apply these techniques against systems without explicit written permission.

---

## Attack Chain Summary

1. **Reconnaissance:** Discovered hidden directories (`/patient/`, `/staff/`, `/old/`) via `robots.txt`.
2. **Authentication Bypass:** Confirmed a valid `admin` account via verbose login error messages and bypassed authentication using SQL injection (`admin' --`).
3. **Cryptographic Cracking:** Extracted PDF hashes (`$pdf$`) and cracked password-protected patient reports using dictionary attacks (`123456`, `password`, and `!@#$%^&`).
4. **Metadata Forensics:** Decrypted `patient_report_3.pdf` using `qpdf` and extracted hidden IT administrator comments via `exiftool` pointing to `/old/`.
5. **Database Exposure:** Accessed `/old/` via open directory listing, downloaded `mediroza_db_backup_2019.sql`, and extracted plain-text employee salaries and shareholder equity tables.

---

## Methodology & Execution

### Milestone 1: Initial Access
* **Directory Enumeration:** Checked `robots.txt` using `curl` to identify disallowed paths (`/patient/`, `/staff/`, `/old/`):
  ```bash
  curl [https://medirozahospital.com/robots.txt](https://medirozahospital.com/robots.txt)
