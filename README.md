# Penetration-Testing-Project-Mediroza-Hospital-WK4-Networkwalks
Mediroza General Hospital has served the Johannesburg community since 2003. What began as a small day clinic has grown into a 250 bed general hospital with more than 40 specialists across cardiology, emergency care, pediatrics, radiology and pathology.

Scope Full black-box penetration test. Identify vulnerabilities, exploit them to demonstrate real impact, and document all findings in a professional report.

Rules Testing limited to the target domain only. No social engineering. No denial of service. No testing outside agreed scope.

Authorization The client has provided written authorisation to conduct security testing on their web infrastructure.

Project Milestone One
<img width="598" height="310" alt="image" src="https://github.com/user-attachments/assets/b452a7b2-6483-4ba6-b640-fc3dad4c854c" />

Attack the website and find the 3 confidential PDF lab reports of patients

Step 1. Recon
Reconnaissance is the first phase of a pentest.

<img width="472" height="129" alt="image" src="https://github.com/user-attachments/assets/af7bb563-bdab-4921-a354-e055526a2f9d" />

The /patient folder is the target for this milestone.

Step 2. Find the login page

The robots file told us a /patient folder exists. Opening it in the browser reveals a login page, which is a common entry point to test.

<img width="478" height="462" alt="image" src="https://github.com/user-attachments/assets/a2510970-a4e8-43f9-81d3-75863fc8f843" />

Step 3. Username enumeration

Username enumeration means the application reveals whether a username exists or not through its error messages. A secure login
should always show the same message regardless of which field is wrong.
Try a fake username with any password.

<img width="208" height="206" alt="image" src="https://github.com/user-attachments/assets/436fe5a4-cec2-45a2-91ec-675a0edb0769" />

<img width="202" height="233" alt="image" src="https://github.com/user-attachments/assets/c5659b47-220a-4d0b-8566-8f083da136b8" />

Now we will try admin as the username

<img width="202" height="148" alt="image" src="https://github.com/user-attachments/assets/72542f1d-4cf9-443a-b4a3-9ff573827213" />

<img width="199" height="230" alt="image" src="https://github.com/user-attachments/assets/6b7486e4-730f-4ff9-a824-ac54e9c02c68" />

The site gave two different messages. This confirms admin is a real account. This difference alone is a
vulnerability.

Step 4. Test for SQL injection

SQL injection is a vulnerability where the application places user input directly inside a database query. A single quote breaks the query syntax and causes the database to throw an error, which tells us the field is injectable.

<img width="200" height="146" alt="image" src="https://github.com/user-attachments/assets/07e2603f-41df-44b2-bd1c-b909e3aa1a18" />

<img width="323" height="253" alt="image" src="https://github.com/user-attachments/assets/037197b9-2c34-47e0-8f54-cdd1f5795b0b" />

The database error confirms the login is vulnerable to SQL injection.

Step 5. Bypass the login

<img width="419" height="150" alt="image" src="https://github.com/user-attachments/assets/e46cb155-a09f-46af-b25c-1b984e8adef5" />

<img width="478" height="441" alt="image" src="https://github.com/user-attachments/assets/82e7dfc2-fd4d-406e-b6f5-f99be7752aa8" />

Logged in. Portal page loads with 3 reports listed.

The payload admin' -- works by breaking out of the query string with a quote, then using -- to comment out everything after it, including the password check. The database then matches admin with no password condition.

Step 6. Download the 3 reports
Download all 3 files from the portal.

<img width="936" height="381" alt="image" src="https://github.com/user-attachments/assets/7a294f89-8e64-427c-b8fb-4a501a8067d4" />

Milestone 2 — Crack the Encryption
<img width="596" height="311" alt="image" src="https://github.com/user-attachments/assets/166f3406-96b8-4968-af6d-80bb2a9e9389" />

Step 1. Get the hash of each PDF

PDF files use password-based encryption. To crack the password we first extract a hash, which is a mathematical fingerprint of the encrypted file. The cracking tool then tries passwords from a wordlist and checks each one against the hash.

https://networkwalks.com/hash-calculator/

<img width="473" height="439" alt="image" src="https://github.com/user-attachments/assets/104a61e3-c403-423b-9fb0-622137ea3820" />

<img width="455" height="161" alt="image" src="https://github.com/user-attachments/assets/43a8275b-d2ef-4083-8057-961841970ede" />

Copy the hash it gives you. It starts with $pdf$.

Step 2. Crack reports 1 and 2
Using the Networkwalks Password Cracker, paste the hash and press Start Cracking with the built-in list.
https://networkwalks.com/password-cracker/

<img width="475" height="359" alt="image" src="https://github.com/user-attachments/assets/a8c74b2f-3bf5-4758-9a2a-8bdbb743bded" />

<img width="443" height="290" alt="image" src="https://github.com/user-attachments/assets/c0b05ee9-9d37-42a2-8d8c-310c0647a062" />
pdf2
<img width="443" height="271" alt="image" src="https://github.com/user-attachments/assets/037847f2-8d8c-420b-b840-aea24147de81" />

<img width="453" height="196" alt="image" src="https://github.com/user-attachments/assets/ae654aa1-01fd-47b3-a808-ce779358a807" />

Step 3. Crack report 3

<img width="445" height="214" alt="image" src="https://github.com/user-attachments/assets/3834b8c8-e41c-4cf0-9139-fa4f7088d8d6" />

Access denied, so we will try a different tool using JTR_default_password wordlist

<img width="451" height="91" alt="image" src="https://github.com/user-attachments/assets/8ea9646a-4899-4edb-8d51-337243a4f754" />

<img width="398" height="53" alt="image" src="https://github.com/user-attachments/assets/e551ebde-eea2-4b20-bcee-6faa58d3a489" />

That means John the Ripper successfully loaded the PDF hash, tested the wordlist, and recovered the correct password.

<img width="299" height="49" alt="image" src="https://github.com/user-attachments/assets/e6dfa27c-1876-49e2-aa8c-69b908e0ae48" />

Keep an unlocked copy of report 3

<img width="814" height="273" alt="image" src="https://github.com/user-attachments/assets/9f87c96b-09e7-4ed0-ab90-c765cb7f532c" />

Milestone 3 — Deep Reconnaissance

<img width="599" height="311" alt="image" src="https://github.com/user-attachments/assets/b7fedb72-2cb6-4925-b100-99c33657729e" />

<img width="458" height="191" alt="image" src="https://github.com/user-attachments/assets/cb151461-0976-4e61-a6fb-9ec896f0d4a5" />

Someone from IT left a note inside the PDF pointing to a forgotten backup folder on the server.

Step 2. Confirm from robots.txt

i already found /old in the robots file during recon in Step 1. This is why thorough recon matters. A clue found later in the
assessment can connect back to something you spotted earlier.
Both the metadata clue and the robots file point to /old. Either path leads to the same place.

Step 3. Open the old folder

 Directory listing is a misconfiguration where a web server shows the contents of a folder like a file browser when no index page exists. This exposes files that should not be publicly visible.
 
https://medirozahospital.com/old/

Directory listing is enabled. The backup file is visible.

<img width="475" height="179" alt="image" src="https://github.com/user-attachments/assets/6aa4f554-e8dc-4727-a27a-b088f4facb64" />

<img width="604" height="308" alt="image" src="https://github.com/user-attachments/assets/1d7a8980-1eda-406e-b756-703f49e3389f" />

<img width="614" height="301" alt="image" src="https://github.com/user-attachments/assets/400796aa-7a02-4973-89b1-062748973d7e" />

<img width="611" height="314" alt="image" src="https://github.com/user-attachments/assets/c11503d8-7aad-424d-b954-b6df1a6fcc9d" />

Summary
- Total staff records: 30
- Highest monthly salary: R160,000 (Medical Director)
- Lowest monthly salary: R19,000 (Receptionist)

<img width="545" height="306" alt="image" src="https://github.com/user-attachments/assets/404f7cdc-2d6b-42e9-9c75-13718e92cc78" />

Summary
- Total shareholders: 10
- Combined shareholding: 100%
- Ordinary shareholders: 8
- Preferential shareholders: 2

<img width="374" height="263" alt="image" src="https://github.com/user-attachments/assets/ad07b0ea-d5d8-4e9c-a12a-c7f1e4961823" />

Jameel Malik in the staff table. His email is j.malik, the same name that appeared as the Author field in
the PDF metadata. He is the IT Systems Administrator who moved the backup and left the note inside the file.
Milestone 4

# PENETRATION TESTING REPORT
## MEDIROZA GENERAL HOSPITAL
 Web Application Security Assessment

**Prepared by:** Patrick  
**Training Provider:** Networkwalks  
**Project:** Cybersecurity Penetration Testing  
**Assessment:** Milestones 1–4  
**Target Domain:** `medirozahospital.com`  
**Assessment Type:** Full Black-Box Penetration Test  
**Report Classification:** Confidential  
**Date:** 21st December 2026

---

# 1. EXECUTIVE SUMMARY

## 1.1 Overview

This report documents the results of an authorized black-box penetration-testing assessment conducted against the web infrastructure of Mediroza General Hospital.

Mediroza General Hospital is described as a 250-bed healthcare facility serving the Johannesburg community, with more than 40 specialists across several medical departments.

The purpose of the assessment was to identify security vulnerabilities, demonstrate their potential impact through controlled exploitation, and provide actionable recommendations to improve the organization's security posture.

The assessment identified multiple weaknesses affecting the confidentiality and security of the hospital's web application and stored information.

The major findings included:

- Username enumeration through inconsistent login error messages.
- SQL injection in the patient portal login functionality.
- Authentication bypass and unauthorized access to the patient portal.
- Retrieval of three password-protected patient PDF reports.
- Weak PDF password protection that permitted password recovery.
- Exposure of sensitive information through PDF metadata.
- Directory listing enabled on the `/old/` directory.
- Public exposure of an internal SQL database backup containing staff and shareholder information.

The findings demonstrate how individual security weaknesses can be combined to expose confidential information.

## 1.2 Overall Security Assessment

The most serious risks identified were the SQL injection vulnerability, which enabled authentication bypass, and the publicly accessible database backup containing sensitive personal and corporate information.

The combination of these weaknesses presents a significant confidentiality risk, particularly because the environment contains healthcare-related information and employee records.

**Overall assessment: Critical risk**, based on the demonstrated authentication bypass and exposure of sensitive information.

---

# 2. SCOPE AND METHODOLOGY

## 2.1 Scope

The assessment was conducted against the authorized target domain:

`https://medirozahospital.com`

The primary areas examined included:

- Website reconnaissance.
- The `/patient/` directory and login portal.
- Login authentication functionality.
- PDF patient reports.
- PDF password protection.
- PDF metadata.
- The `/old/` directory.
- The exposed SQL database backup.

Testing was restricted to the target domain and the resources provided within the authorized training environment.

## 2.2 Rules of Engagement

The assessment followed the client's stated authorization and restrictions.

- Testing was limited to the target domain.
- No social engineering was performed.
- No denial-of-service testing was conducted.
- No testing outside the agreed scope was performed.
- Exploitation was limited to demonstrating the identified vulnerabilities within the training environment.

## 2.3 Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration-testing environment |
| Web Browser | Website reconnaissance and portal inspection |
| robots.txt | Identification of interesting website directories |
| Networkwalks Password Cracker | Password recovery for PDF reports 1 and 2 |
| John the Ripper | Password recovery testing for PDF report 3 |
| JTR_default_password.txt | Password candidate wordlist |
| PDF hash extraction tool | Extraction of PDF password hashes |
| QPDF | Decryption of the third PDF report |
| PDF metadata inspection tool | Examination of document metadata |
| SQL text inspection | Analysis of the exposed database backup |

## 2.4 Methodology

The assessment followed a structured penetration-testing approach:

1. Reconnaissance and discovery of accessible website directories.
2. Identification and testing of the patient portal login page.
3. Username enumeration and SQL injection testing.
4. Authentication bypass and controlled retrieval of patient reports.
5. PDF password recovery and decryption.
6. Metadata examination and correlation with earlier reconnaissance.
7. Inspection of the exposed backup directory.
8. Examination of the SQL database backup.
9. Risk assessment and remediation recommendations.

## 2.5 Limitations

- The assessment was limited to the authorized target domain.
- No denial-of-service or social-engineering activities were performed.
- No production database modifications were attempted.
- The database backup was examined as a supplied or accessible SQL file; its current production status was not independently established.
- The assessment did not include a complete audit of the hospital's internal network or infrastructure.

---

# 3. FINDINGS AND PROOF OF EXPLOITATION

## FINDING 1: USERNAME ENUMERATION

**Affected area:** Patient portal login  
**Risk rating:** Medium

### Description

During the examination of the patient portal, different error messages were returned depending on whether the supplied username existed.

A fake username produced a different response from the username `admin`.

This behavior confirmed that the application disclosed the validity of usernames through its authentication error messages.

### Security Impact

An attacker could use this behavior to identify valid accounts and build a list of usernames for further attacks, including password guessing and targeted phishing.

### Evidence

- Screenshot 1: Patient portal login page.

  <img width="478" height="462" alt="Screenshot 2026-12-05 065454" src="https://github.com/user-attachments/assets/40ac4f14-3d29-41cd-8175-ed28718d922c" />

- Screenshot 2: Login response for a fake username.

  <img width="208" height="206" alt="Screenshot 2026-12-05 065750" src="https://github.com/user-attachments/assets/1359da2e-ee45-4686-9532-eb523a629bcb" />
<img width="202" height="233" alt="Screenshot 2026-12-05 065829" src="https://github.com/user-attachments/assets/3c2711a9-36e2-4c55-9f29-92fd79d8b00e" />

- Screenshot 3: Login response for `admin`.
<img width="419" height="150" alt="Screenshot 2026-12-05 070830" src="https://github.com/user-attachments/assets/ec6c1361-a373-4f2c-93ec-020e51eec4a1" />
<img width="478" height="441" alt="Screenshot 2026-12-05 071025" src="https://github.com/user-attachments/assets/c43aee52-0f41-4740-bf81-fba9bd36da76" />

### Recommendation

- Use identical authentication error messages for invalid usernames and passwords.
- Avoid revealing whether an account exists.
- Implement account monitoring and appropriate login rate limiting.
- Apply multi-factor authentication to privileged accounts.

---

## FINDING 2: SQL INJECTION IN THE LOGIN FUNCTIONALITY

**Affected area:** Patient portal authentication  
**Risk rating:** Critical

### Description

Testing of the patient portal login form revealed SQL injection.

A single quotation mark in the username field caused a database error, indicating that user input was being handled unsafely within a database query.

The vulnerability was further demonstrated through an authentication bypass.

### Proof of Exploitation

The following input was used in the authorized lab:

`admin' --`

The input altered the SQL query structure and caused the remaining part of the query, including the password condition, to be treated as a comment.

The application subsequently accepted the login and displayed the patient portal.

### Security Impact

SQL injection can allow attackers to bypass authentication and potentially access or manipulate database information, depending on the application's database permissions and query implementation.

In this assessment, it enabled access to a patient portal containing three confidential PDF reports.

### Evidence

- Screenshot 4: Database error following the quotation-mark test.

   <img width="200" height="146" alt="Screenshot 2026-12-05 070452" src="https://github.com/user-attachments/assets/4909f10d-94cd-4d0e-998f-eb7e4ff97df3" />
<img width="323" height="253" alt="Screenshot 2026-12-05 070601" src="https://github.com/user-attachments/assets/40645f21-5a18-44f4-97f1-e53bae876ef2" />

- Screenshot 5: Login bypass demonstration.

  
 <img width="419" height="150" alt="Screenshot 2026-12-05 070830" src="https://github.com/user-attachments/assets/a05be0a8-2da4-4773-a901-2eebb0a7623d" />

- Screenshot 6: Patient portal displaying the three reports.
  
<img width="478" height="441" alt="Screenshot 2026-12-05 071025" src="https://github.com/user-attachments/assets/79900083-aa1a-4241-a4d9-8b175401211c" />

### Recommendation

- Use parameterized SQL queries and prepared statements.
- Never construct SQL queries by directly concatenating user input.
- Validate and safely handle all user-supplied data.
- Apply least-privilege permissions to database accounts.
- Implement secure authentication controls.
- Conduct regular source-code security reviews and SQL injection testing.

---

## FINDING 3: UNAUTHORIZED ACCESS TO CONFIDENTIAL PATIENT REPORTS

**Affected area:** Patient portal  
**Risk rating:** Critical

### Description

Following successful authentication bypass, the patient portal became accessible.

The portal displayed three password-protected PDF reports that were available for download.

The reports were retrieved during the authorized assessment.

### Security Impact

Unauthorized access to patient reports can expose confidential healthcare information and violate patient privacy.

In a real healthcare environment, this could result in serious privacy, regulatory, legal, and reputational consequences.

### Evidence

- Screenshot 7: Patient portal after successful login.
  
 <img width="478" height="441" alt="Screenshot 2026-12-05 071025" src="https://github.com/user-attachments/assets/1f6b3f90-060e-4a57-b343-73e0a9eb5fd3" />

- Screenshot 8: Three PDF reports displayed in the portal.
  
  <img width="478" height="441" alt="Screenshot 2026-12-05 071025" src="https://github.com/user-attachments/assets/919a722e-aafa-4b53-bffb-5de671acfaf9" />

- Screenshot 9: Downloaded report files.

  
<img width="468" height="191" alt="Screenshot 2026-12-05 071352" src="https://github.com/user-attachments/assets/fad74963-8acf-4cd8-8933-89548ac32b33" />

### Recommendation

- Correct the SQL injection vulnerability.
- Enforce server-side authentication and authorization.
- Ensure that every patient document is accessible only to its authorized owner or permitted personnel.
- Store confidential reports outside publicly accessible web directories.
- Implement secure session management and access monitoring.

---

## FINDING 4: WEAK PASSWORD PROTECTION ON PDF REPORTS

**Affected area:** Patient PDF reports  
**Risk rating:** High

### Description

The three downloaded PDF reports were protected by passwords.

Password recovery testing was conducted using the tools provided by the training environment.

Reports 1 and 2 were tested using the Networkwalks Password Cracker and its built-in wordlist.

Report 3 initially resisted that approach. A separate password-recovery attempt was then performed using John the Ripper and the instructor-provided `JTR_default_password.txt` wordlist.

The password hash was extracted and tested successfully.

### Proof of Exploitation

The hash extraction command for Report 3 was:

```bash
perl /usr/share/john/pdf2john.pl patient_report_3.pdf > patient_report_3.hash
```

John the Ripper was then executed:

```bash
john --wordlist=JTR_default_password.txt patient_report_3.hash
```

John the Ripper reported that one password hash was loaded and one password was successfully recovered.

QPDF was subsequently used to decrypt the document:

```bash
qpdf --password='[REDACTED]' --decrypt patient_report_3.pdf report3_open.pdf
```

The unlocked copy, `report3_open.pdf`, was successfully created.

### Security Impact

Weak or predictable PDF passwords can allow unauthorized individuals to recover document passwords and access confidential information.

Password protection should not be treated as the only security control for sensitive patient documents.

### Evidence

- Screenshot 10: Password recovery for Reports 1 and 2.


  <img width="451" height="160" alt="Screenshot 2026-12-05 072150" src="https://github.com/user-attachments/assets/54a393e6-6679-4f06-a2b7-850d87b31959" />

  <img width="443" height="271" alt="Screenshot 2026-12-05 074054" src="https://github.com/user-attachments/assets/1b298a2a-58b8-4fb2-abda-93079e4dadb0" />


- Screenshot 11: PDF hash extraction for Report 3.

  <img width="473" height="91" alt="Screenshot 2026-12-05 081921" src="https://github.com/user-attachments/assets/18f8b255-9616-4409-88a2-cc8aca311cfd" />

- Screenshot 12: John the Ripper successful password recovery.

  <img width="451" height="91" alt="Screenshot 2026-12-21 045657" src="https://github.com/user-attachments/assets/dfc2468a-f77a-44cf-ab8b-9bc92ec80158" />


<img width="398" height="53" alt="Screenshot 2026-12-21 050103" src="https://github.com/user-attachments/assets/5505cf6d-352e-49c4-9f99-f7af7bdefa46" />


<img width="299" height="49" alt="Screenshot 2026-12-21 050813" src="https://github.com/user-attachments/assets/d85ffe02-b6de-415e-878a-0b1be7aadcbd" />


- Screenshot 13: QPDF decryption and creation of `report3_open.pdf`.


  <img width="407" height="31" alt="Screenshot 2026-12-21 051436" src="https://github.com/user-attachments/assets/ec53d717-1d90-4c22-8be8-d40b20880f13" />


### Recommendation

- Use strong, unique passwords and appropriate encryption for confidential documents.
- Avoid predictable passwords and commonly used password patterns.
- Enforce secure document distribution and access controls.
- Store sensitive documents in protected systems rather than relying exclusively on PDF passwords.
- Review document encryption practices regularly.

---

## FINDING 5: SENSITIVE INFORMATION DISCLOSED THROUGH PDF METADATA

**Affected area:** PDF document metadata  
**Risk rating:** Medium

### Description

Further examination of the decrypted PDF revealed a note left by an individual associated with the hospital's IT department.

The document metadata contained the author identifier:

`j.malik`

The accompanying note referenced a forgotten database backup directory on the server.

This information provided a clue for further reconnaissance.

### Security Impact

Document metadata can unintentionally disclose usernames, internal comments, system information, and operational details.

Such information may assist attackers in identifying internal resources and planning further attacks.

### Evidence

- Screenshot 14: PDF metadata showing the author field.
- Screenshot 15: Internal note referencing the old backup directory.

### Recommendation

- Remove unnecessary metadata and internal comments before publishing documents.
- Establish document sanitization procedures.
- Review PDF properties before distributing sensitive files.
- Educate employees about information disclosure through document metadata.

---

## FINDING 6: DIRECTORY LISTING ENABLED ON THE OLD DIRECTORY

**Affected area:** `/old/`  
**Risk rating:** High

### Description

During the initial reconnaissance phase, the website's `robots.txt` file revealed the existence of an `/old/` directory.

This observation was later connected to the note found in the PDF metadata.

The directory was accessed through:

`https://medirozahospital.com/old/`

The server displayed a directory listing, allowing the contents of the directory to be viewed.

An internal database backup file was visible in the listing.

### Security Impact

Directory listing can expose files that were not intended to be publicly accessible.

Attackers may discover backup files, configuration files, archived documents, and other sensitive resources.

### Evidence
- Screenshot 17: Browser displaying the `/old/` directory.

  <img width="475" height="179" alt="Screenshot 2026-12-21 053113" src="https://github.com/user-attachments/assets/70450e81-6211-4683-81d4-c7742415f7c1" />

### Recommendation

- Disable directory listing on the web server.
- Remove obsolete directories and files from the website.
- Restrict access to sensitive directories.
- Store backups outside the publicly accessible web root.
- Review web server configurations regularly.

---

## FINDING 7: EXPOSURE OF INTERNAL DATABASE BACKUP

**Affected area:** `mediroza_db_backup_2019.sql`  
**Risk rating:** Critical

### Description

The exposed database backup was identified as:

`mediroza_db_backup_2019.sql`

The SQL file identified the database as `mediroza_hr` and indicated that it was generated by Mediroza CMS 1.4.2.

Examination of the backup revealed two tables:

**Staff table**

The staff table contained 30 records and included:

- Employee names.
- Job titles.
- Departments.
- Email addresses.
- Telephone numbers.
- National identification numbers.
- Monthly salary information.
- Employment dates.

**Shareholders table**

The shareholders table contained 10 records and included:

- Shareholder names.
- Shareholding percentages.
- Number of shares held.
- Share classes.

The analysis also identified Jameel Malik in the staff table as an IT Systems Administrator.

His email identifier, `j.malik`, matched the author identifier found in the PDF metadata.

This correlation provided additional context linking the document metadata to the database backup.

### Security Impact

Exposure of the database backup could result in unauthorized disclosure of employee and corporate information.

Potential consequences include:

- Identity theft and fraud.
- Targeted phishing and social engineering.
- Exposure of employee compensation information.
- Unauthorized disclosure of shareholder information.
- Reputational and regulatory consequences.

### Evidence

- Screenshot 21: Redacted staff information table.

<img width="604" height="308" alt="Screenshot 2026-12-21 053930" src="https://github.com/user-attachments/assets/76d71749-5796-4cfb-bbea-41791de5d076" />

- Screenshot 22: Redacted shareholders information table.

 <img width="545" height="306" alt="Screenshot 2026-12-21 054144" src="https://github.com/user-attachments/assets/be1c022c-9bb6-4336-a482-5132247bbba0" />

### Recommendation

- Remove database backups from publicly accessible directories.
- Store backup files outside the website document root.
- Encrypt backups at rest and during transfer.
- Enforce strict file permissions and access controls.
- Disable directory listing.
- Establish a secure backup retention and deletion policy.
- Review historical backups for accidental exposure.
- Monitor access logs for requests to sensitive backup files.

---

# 4. RISK RATING

The following ratings reflect the potential impact and demonstrated results of the identified vulnerabilities within the assessment environment.

| No. | Finding | Risk rating |
|---|---|---|
| 1 | Username enumeration | Medium |
| 2 | SQL injection and authentication bypass | Critical |
| 3 | Unauthorized access to patient reports | Critical |
| 4 | Weak PDF password protection | High |
| 5 | Sensitive PDF metadata disclosure | Medium |
| 6 | Directory listing enabled | High |
| 7 | Internal database backup exposure | Critical |

## 4.1 Overall Risk

**Overall Risk Level: CRITICAL**

The assessment demonstrated that weaknesses in the patient portal and backup-storage configuration could expose confidential information.

The SQL injection vulnerability enabled authentication bypass and access to patient reports. The exposed backup directory provided access to a database file containing staff and shareholder information.

The combination of these findings represents a serious confidentiality risk and requires prompt remediation.

---

# 5. RECOMMENDATIONS AND REMEDIATION

The following remediation actions are recommended, prioritized according to their security impact.

## 5.1 Immediate Actions

1. Remove the exposed SQL database backup from the public web directory.
2. Restrict access to the `/old/` directory and disable directory listing.
3. Fix the SQL injection vulnerability in the patient portal.
4. Review and secure access to all patient reports.
5. Investigate whether unauthorized individuals accessed the exposed information.
6. Preserve relevant logs and evidence for incident investigation.

## 5.2 Short-Term Improvements

1. Implement parameterized queries throughout the application.
2. Standardize authentication error messages to prevent username enumeration.
3. Apply multi-factor authentication to privileged accounts.
4. Strengthen document encryption and password policies.
5. Remove unnecessary PDF metadata and internal comments.
6. Review historical backups and remove obsolete publicly accessible files.

## 5.3 Long-Term Security Improvements

1. Conduct regular penetration tests and vulnerability assessments.
2. Implement secure software development practices.
3. Establish a formal backup management policy.
4. Apply least-privilege access controls.
5. Monitor web server and application logs.
6. Provide security awareness training for IT personnel.
7. Establish periodic security configuration reviews.

---

# 6. CONCLUSION

The penetration-testing assessment of Mediroza General Hospital identified several security weaknesses affecting the confidentiality of the organization's web application and stored information.

The assessment demonstrated that username enumeration and SQL injection could be used to bypass patient portal authentication and access confidential PDF reports.

Further investigation revealed that PDF password protection could be defeated through password recovery, while document metadata provided clues leading to an old backup directory.

The enabled directory listing exposed an internal SQL database backup containing staff and shareholder information.

These findings demonstrate the importance of secure authentication, proper input validation, strong document encryption, metadata sanitization, and secure backup management.

The organization should prioritize remediation of the critical findings, particularly SQL injection and publicly accessible database backups.

A follow-up security assessment should be conducted after remediation to confirm that the identified vulnerabilities have been resolved.

**END OF REPORT**

**Prepared for:** Networkwalks Cybersecurity Training  
**Assessment:** Mediroza General Hospital – Milestones 1–4  
**Report:** Final Penetration Testing Report
