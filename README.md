# NETWORKWALKS-B082-WK4
End-to-end web application penetration testing lab covering reconnaissance, SQL injection login bypass, PDF password cracking, metadata analysis, and database exposure remediation

# Mediroza General Hospital — Web Application Penetration Test (Batch B082 | Week 4)
---
Mediroza General Hospital — Web Application Penetration Testing Report
Batch: B082 | Week: 4 | Target: https://medirozahospital.com (Authorized Networkwalks Lab)

**PROJECT OVERVIEW**
A black-box security assessment of the Mediroza General Hospital web portal uncovered seven chained vulnerabilities. What started as simple reconnaissance on a public robots.txt file escalated into username enumeration, an SQL injection login bypass, weak PDF encryption cracking, metadata forensics, and the discovery of a publicly accessible 2019 SQL database backup containing confidential staff salaries and shareholder records.

**MILESTONE 1: 
INITIAL ACCESS, RECON & SQL INJECTION**
1. Reconnaissance (robots.txt): Every pentest starts with recon. Checking curl https://medirozahospital.com/robots.txt revealed three disallowed folders that the site owner did not want search engines indexing: /patient/, /staff/, and /old/.
2. Locating the Entry Point: Opening https://medirozahospital.com/patient/login.php in the browser exposed the patient portal login page.
3. Username Enumeration: A secure login page should show the exact same error regardless of which field is wrong. Testing a fake username (bob) returned "Username not found", while testing admin returned "Incorrect password". This difference confirmed that admin is a real account on the system.
4. Testing for SQL Injection: Entering a single quote (admin') into the username field broke the backend SQL query syntax and returned a raw error: "Warning: mysqli_query(): You have an error in your SQL syntax...". This confirmed user input was going directly into the database query without sanitization.
5. Authentication Bypass: Submitting username admin' -- with any password closed the query string early and used -- to comment out the password check entirely. This bypassed authentication and loaded the patient portal containing three downloadable reports: patient_report_1.pdf, patient_report_2.pdf, and patient_report_3.pdf.

**MILESTONE 2: 
PDF PASSWORD CRACKING & DECRYPTION**
1. Hash Extraction: Because PDFs use password-based encryption, each file was uploaded to the Networkwalks Hash Calculator to extract its mathematical fingerprint (a hash starting with $pdf$).
2. Cracking Reports 1 & 2 (Basic Wordlist): Pasting the hashes into the Networkwalks Password Cracker using the built-in top-100 common passwords wordlist cracked the first two files:
- patient_report_1.pdf -> 123456
- patient_report_2.pdf -> password
3. Cracking Report 3 (Expanded JTR Wordlist): Report 3 exhausted the basic 100-word list with an "ACCESS DENIED" result. Switching to the larger JTR wordlist provided for the lab cracked the password:
- patient_report_3.pdf -> !@#$%^&
Lesson learned: When a small wordlist fails, pivoting to a broader wordlist is essential for uncovering symbol-based passwords.
4. Decrypting Report 3: Encrypted PDFs hide their internal properties behind encryption. Used qpdf to save an unlocked copy for metadata inspection:
qpdf --password='!@#$%^&' --decrypt patient_report_3.pdf report3_open.pdf

**MILESTONE 3**: 
**DEEP RECONNAISSANCE & METADATA FORENSICS**
1. Reading File Metadata: Ran exiftool report3_open.pdf on the unlocked file to inspect hidden properties such as author, creation date, and comments. Two key fields stood out:
- Author: j.malik
- Comments: "DB backup moved to /old before site migration, do not delete"
2. Correlating with Earlier Recon: The metadata comment pointed directly back to the /old/ folder spotted in robots.txt during Milestone 1—showing how clues from different phases connect together.
3. Exploiting Directory Listing: Visiting https://medirozahospital.com/old/ revealed that directory listing was enabled on the web server, publicly displaying the contents of the folder like a file browser. Downloaded the exposed database dump using wget https://medirozahospital.com/old/mediroza_db_backup_2019.sql.
4. Parsing the SQL Backup & Closing the Trail: Extracted the INSERT INTO statements for the staff and shareholders tables, converting them into readable records of employee names, job titles, departments, monthly salaries, and shareholder ownership percentages. Finding Jameel Malik (email: j.malik, IT Systems Administrator) in the staff table matched the PDF Author field and completed the entire attack chain.

**MILESTONE 4: 
FINDINGS SUMMARY & REMEDIATION**
1. Username enumeration on login page (/patient/login.php) — Risk: Medium. Remediation: Return one generic error message (e.g., "Invalid username or password") regardless of which field is incorrect.
2. SQL injection login bypass (/patient/login.php) — Risk: Critical. Remediation: Use parameterized queries or prepared statements instead of building SQL queries with raw user input.
3. Encrypted PDFs accessible after login bypass (/patient/reports/) — Risk: High. Remediation: Store sensitive PDFs outside the public web root behind strict session-based access controls.
4. Weak PDF passwords crackable with a wordlist (patient_report_*.pdf) — Risk: High. Remediation: Enforce strong, unique, high-entropy passwords per file.
5. Sensitive metadata left in patient PDF files (patient_report_3.pdf) — Risk: Medium. Remediation: Strip all metadata from files before distribution using exiftool -all= filename.pdf.
6. Forgotten backup folder with directory listing enabled (/old/) — Risk: Critical. Remediation: Disable directory listing across all web server folders (e.g., Options -Indexes) and remove legacy folders.
7. Confidential staff salaries and shareholder data in plain text (/old/mediroza_db_backup_2019.sql) — Risk: Critical. Remediation: Delete old backup files from production servers and avoid storing database dumps in public web directories.

**TOOLS USED**
- curl & wget: HTTP reconnaissance and downloading exposed files
- Networkwalks Hash Calculator & Password Cracker: Extracting $pdf$ hashes and running wordlist attacks
- qpdf: Decrypting password-protected PDF files
- exiftool: Inspecting and sanitizing document metadata

DISCLAIMER
This document was produced strictly for educational purposes within an authorized Networkwalks training environment. Do not test or apply these techniques against any system without explicit written permission from the owner.
