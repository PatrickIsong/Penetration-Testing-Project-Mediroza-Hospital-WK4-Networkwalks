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

<img width="596" height="263" alt="image" src="https://github.com/user-attachments/assets/6e0e84c7-19e5-4073-9418-fc1924d2f45b" />
