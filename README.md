# 🏥 Networkwalks Cybersecurity Internship — Week 4: Mediroza General Hospital Penetration Test (`W4-MEDIROZA`)

## 📋 Engagement Metadata

| Field | Details | 
| ----- | ----- | 
| **Pentester Name** | Monga Harrison Malisawa (`@HarrisonDebz`) | 
| **Program / Batch** | Cybersecurity Internship Program — Networkwalks (`B084M`) | 
| **Client / Target** | Mediroza General Hospital (`https://medirozahospital.com`) | 
| **Assessment Type** | Black-Box Web Application Penetration Test & Vulnerability Assessment | 
| **Duration** | 5 Days (Week 4 Capstone Project) | 
| **Authorization** | Written permission granted by Networkwalks for controlled educational testing | 
| **Milestones Covered** | `M1` Initial Access & Data Extraction · `M2` File Decryption · `M3` Deep Recon & Server Exposure · `M4` Reporting | 

## Overview & Objectives

This repository documents the end-to-end **Black-Box Penetration Testing engagement** conducted against **Mediroza General Hospital** (`https://medirozahospital.com`) during Week 4 of my Cybersecurity Internship at Networkwalks. Following the project brief (`WK4 Mediroza v1.pdf`), the assessment progressed through four structured milestones:

1. **Milestone 1 (`M1`) — Initial Access & Data Extraction:** Enumerate exposed web paths, bypass/access the Patient Portal, and retrieve three confidential encrypted patient PDF lab reports (`patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`).

2. **Milestone 2 (`M2`) — Cryptographic Analysis & Decryption:** Analyze the encryption protecting the three retrieved patient PDFs and recover their plaintext contents using password cracking and PDF decryption utilities.

3. **Milestone 3 (`M3`) — Metadata Forensics & Critical Server Exposure:** Inspect decrypted file metadata to uncover pivot clues leading to exposed directory indexes containing sensitive hospital staff salaries and shareholder records.

4. **Milestone 4 (`M4`) — Penetration Testing Report:** Compile an executive-ready penetration testing report detailing methodology, proof of exploitation, CVSS/severity risk ratings, and remediation guidance.

## Repository Structure

```
NETWORKWALKS-HARRISON-B084M-WK4-MEDIROZA-PENTEST/
├── README.md                                   # Project documentation & technical walkthrough
├── WK4 Mediroza v1.pdf                         # Official Networkwalks project brief & milestone guidelines
├── InitialAccess-p.png                         # M1: robots.txt reconnaissance revealing disallowed paths
├── PatientLogin-p.png                          # M1: Mediroza Patient Portal authentication interface
├── PatientAccess-p.png                         # M1: Authenticated Patient Portal ("My lab reports") dashboard
├── HashCal-Pword-p.jpg                         # M2: Networkwalks Password Cracker recovering PDF password (123456)
├── PatientReportDecryption-p.png               # M2: CLI decryption of patient_report_3.pdf via qpdf
├── PatientReportDecryptionSuccess-p.jpg        # M2: File explorer verification of decrypted report3_open.pdf
├── DeepRecon-p.png                             # M3: ExifTool metadata analysis of report3_open.pdf
└── DataBaseAccess-p.png                        # M3: Open directory index ("Index of /old/") exposing sensitive records

```

## 🛠️ Tools & Environment

| Tool | Purpose | 
| ----- | ----- | 
| **Linux / WSL (`steezy007@Harrison`)** | Command-line environment for HTTP reconnaissance, file decryption, and metadata forensics | 
| **`curl`** | Inspect `robots.txt` and web server responses to map hidden/disallowed application paths | 
| **Google Chrome** | Interact with the Mediroza Patient Portal, download lab reports, and inspect open web directories | 
| **Networkwalks Hash Calculator & Password Cracker** | Extract `$pdf$` password hashes and perform dictionary attacks against encrypted PDF reports | 
| **`qpdf`** | Decrypt password-protected PDF documents (`qpdf --password=... --decrypt`) into readable plaintext PDFs | 
| **`exiftool`** | Extract embedded PDF metadata fields (`Author`, `Comments`, `Creator`, `Producer`) for pivot intelligence | 

## Technical Walkthrough & Proof of Exploitation

### Milestone 1 (`M1`) — Reconnaissance, Initial Access & Data Extraction

1. **Path Enumeration via `robots.txt`:**
   Querying `https://medirozahospital.com/robots.txt` via `curl` revealed sensitive disallowed directories (`/patient/`, `/staff/`, `/old/`) alongside the XML sitemap (`sitemap.xml`).

   ```
   curl https://medirozahospital.com/robots.txt
   
   ```

2. **Patient Portal Access & Lab Report Retrieval:**
   Navigating to the Mediroza **Patient Portal** and authenticating granted access to the **"My lab reports"** dashboard, from which all three confidential encrypted patient PDF lab reports (`patient_report_1.pdf`, `patient_report_2.pdf`, and `patient_report_3.pdf`) were downloaded.

| `robots.txt` Reconnaissance (`InitialAccess-p.png`) | Patient Portal Dashboard (`PatientAccess-p.png`) | 
| ----- | ----- | 
|  |  | 

*(Patient Portal login interface archived in [`PatientLogin-p.png`](./PatientLogin-p.png).)*

### Milestone 2 (`M2`) — PDF Encryption Cracking & Decryption

Each of the three downloaded lab reports was encrypted and required tailored recovery techniques:

1. **Dictionary Attack on Weak PDF Passwords:**
   Extracting the `$pdf$` hash (`PDF R3 / 128-bit`) and running a dictionary attack in the **Networkwalks Password Cracker** recovered the weak numeric password **`123456`** on the very first wordlist entry (`143 pw/s`).

2. **Command-Line Decryption (`qpdf`):**
   Using `qpdf` in the terminal with the recovered password (`!@#$%^&`) decrypted `patient_report_3.pdf` into an unlocked copy (`report3_open.pdf`):

   ```
   qpdf --password='!@#$%^&' --decrypt patient_report_3.pdf report3_open.pdf
   
   ```

| Password Cracked (`HashCal-Pword-p.jpg`) | `qpdf` Decryption (`PatientReportDecryption-p.png`) | 
| ----- | ----- | 
|  |  | 

*(Unlocked file confirmation archived in [`PatientReportDecryptionSuccess-p.jpg`](./PatientReportDecryptionSuccess-p.jpg).)*

### Milestone 3 (`M3`) — Metadata Forensics & Critical Server Exposure

1. **PDF Metadata Analysis (`ExifTool`):**
   Inspecting the decrypted `report3_open.pdf` with `exiftool` uncovered hidden clues inside the document's `Comments` and metadata fields pointing toward legacy server directories:

   ```
   exiftool report3_open.pdf
   
   ```

2. **Unauthenticated Open Directory Exposure (`/old/`):**
   Pivoting to the legacy `/old/` directory previously flagged in `robots.txt` revealed an unauthenticated Apache/web directory listing (**`Index of /old/`**) exposing sensitive internal hospital files—including staff salary records and shareholder details—directly over HTTP/HTTPS.

| ExifTool Metadata Analysis (`DeepRecon-p.png`) | Open Directory Listing (`DataBaseAccess-p.png`) | 
| ----- | ----- | 
|  |  | 

## Risk Summary & Remediation

| \# | Vulnerability / Finding | Severity | Impact & Remediation | 
| ----- | ----- | ----- | ----- | 
| **1** | **Unauthenticated Directory Listing (`Index of /old/`)** | **Critical** | Exposes confidential hospital staff salaries and shareholder records to anyone visiting `/old/`. **Fix:** Disable directory indexing (`Options -Indexes` in Apache / `autoindex off` in Nginx), enforce role-based authentication, and remove legacy backup archives from web-accessible roots. | 
| **2** | **Broken Access Control / Weak Authentication on Patient Portal** | **High** | Allows unauthorized retrieval of confidential patient lab reports. **Fix:** Enforce strict server-side session validation, object-level authorization checks (IDOR protection), and strong password policies. | 
| **3** | **Weak Encryption Passwords on Patient PDF Reports** | **High** | Sensitive medical reports protected with trivial passwords (`123456`) were cracked in under one second. **Fix:** Use strong, randomly generated per-file passphrases and AES-256 PDF encryption. | 
| **4** | **Sensitive Information Disclosure in `robots.txt` & PDF Metadata** | **Medium** | `robots.txt` advertised `/patient/`, `/staff/`, and `/old/`, while PDF `Comments` leaked internal server paths. **Fix:** Strip document metadata prior to publishing (`exiftool -all=`) and never rely on `robots.txt` to hide restricted endpoints. | 

## Ethical & Legal Disclaimer

This penetration test was conducted strictly within an authorized, controlled educational environment provided by **Networkwalks** with explicit written permission for `https://medirozahospital.com`. Sensitive URLs, patient identifiers, and proprietary records in the accompanying screenshots have been responsibly redacted. Never perform reconnaissance, password cracking, or exploitation against any system without prior written authorization from the asset owner.

## Author

**Monga Harrison Malisawa**

Cybersecurity Intern — Networkwalks (`Batch B084M`)

* **GitHub:** [@HarrisonDebz](https://github.com/HarrisonDebz)