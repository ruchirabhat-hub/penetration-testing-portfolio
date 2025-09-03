# Lab 2 – Google Hacking & OSINT

## 🎯 Objective
Leverage **Google Dorking** and the **OSINT Framework** to identify sensitive data exposed online, evaluate institutional vulnerabilities (TAMU case study), and assess personal digital footprints.

---

## 🛠️ Tools & Techniques
- Google Search Operators (Google Dorks)
- OSINT Framework
- HaveIBeenPwned, DeHashed, Quick Check (breach analysis)
- WhatsMyName (username tracking)
- TrueCaller, ReversePhoneCheck (phone OSINT)
- WHOIS & domain lookups

---

## 📌 Tasks Performed
1. **Task 1 – Google Hacking Searches**
   - Used **10+ dorks** (e.g., `filetype:xls intext:"email phone"`, `intitle:"index of" "ssn"`) to locate sensitive files.  
   - Findings included **open directories**, **contact lists in Excel/CSV**, **patient-related PDFs**, and **files with SSN placeholders**.  
   - Analyzed the cybersecurity risks: identity theft, phishing campaigns, credential stuffing, and compliance violations.

2. **Task 2 – TAMU Vulnerability Assessment**
   - Checked `site:tamu.edu` with filetype filters (`pdf`, `xls`, `log`, `docx`).  
   - Results showed only **research files, technical worksheets, and policy documents**.  
   - No sensitive PII or credentials were exposed → TAMU not vulnerable to Google hacking.

3. **Task 3 – Personal Digital Footprint (OSINT)**
   - Checked **university email** → confirmed not in breach databases.  
   - Analyzed **username reuse (`bhatruchira99`)** → linked to HackerRank, SlideShare, Internet Archive.  
   - Phone number → no identifiable public matches.  
   - Full name search revealed LinkedIn, TAMU directory entries, and people search site listings.  
   - Reflected on **risks of traceability** and steps to mitigate (restrict visibility, avoid username reuse, enforce 2FA).

---

## 📚 References & Evidence
- **Lab Question:** [Lab 2 – Google Hacking Assignment (PDF)](../Lab2_GoogleHacking/Lab2-ISTM635-GoogleHacking.pdf)  
- **My Solution:** [Lab 2 – Solution Write-up (DOCX)](../Lab2_GoogleHacking/Lab2-Solution.docx)  

---

## 🧠 Key Learnings
- **Google Dorks are powerful**: misconfigured sites often expose sensitive data (SSNs, emails, patient records).  
- Even prestigious institutions can host **open directories** or unsafe logs if not properly audited.  
- Personal OSINT exercises reveal how easily digital identities can be profiled across platforms.  
- Proactive steps like **2FA, limited username reuse, and visibility controls** reduce attack surface.

---

## 🏷️ Skills Demonstrated
- Reconnaissance & Google Dorking  
- OSINT Techniques for personal & institutional analysis  
- Risk assessment of exposed data  
- Cyber hygiene awareness & mitigation strategies  
