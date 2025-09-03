# Lab 3 – Reconnaissance: Port Scanning & Fingerprinting

## 🎯 Objective
Perform **network reconnaissance** using port scanning and fingerprinting tools to identify open ports, detect services, uncover vulnerabilities, and assess risks in both controlled lab and public-facing systems.

---

## 🛠️ Tools & Techniques
- **Nmap** – service detection, OS fingerprinting  
- **Masscan** – high-speed port scanning  
- **nslookup / WHOIS** – IP & domain lookup  
- Vulnerability databases (NVD, CVEs)  
- Reconnaissance websites (Whois.com, etc.)

---

## 📌 Tasks Performed
1. **Task 1 – Scan `scanme.nmap.org`**
   - **Nmap** found 5 open ports: SSH (22), DNS (53), HTTP (80), Nping-echo (9929), Elite (31337).  
   - **Masscan** confirmed same results, but much faster.  
   - **Conclusion**: Nmap more detailed & beginner-friendly; Masscan better for high-speed, large-scale scans.

2. **Task 2 – Scan Metasploitable VM**
   - Nmap identified multiple open ports: FTP (21), SSH (22), Telnet (23), SMTP (25), DNS (53), HTTP (80), SMB (445), MySQL (3306), PostgreSQL (5432), VNC (5900), Tomcat (8180), and more.  
   - Detected OS: Linux (Ubuntu-based, Samba services) inside a virtualized environment.  
   - Masscan verified results with faster execution.

3. **Task 3 – Vulnerability Research**
   - Investigated **3 services**:  
     - **vsftpd 2.3.4 (FTP)** – CVE-2011-2523: Backdoor vulnerability → root shell access.  
     - **OpenSSH 4.7p1** – CVE-2020-15778: SCP filename injection → file overwrite/system compromise.  
     - **Apache 2.2.8** – CVE-2017-15715: File handling flaw → bypass & potential RCE.  
   - Provided mitigation strategies (upgrades, stricter configs, patching).

4. **Task 4 – Domain Recon (`lkouniv.ac.in`)**
   - Used **Whois.com** to find:  
     - IP: `103.241.145.232`  
     - Admin Contact: Rajini Reddy, Hyderabad, India (+91 4040230645, ipadmin@iduppal.com).  
   - Risks: phishing, social engineering, targeted network attacks.

5. **Task 5 – Scan `dvwa.co.uk`**
   - Found open ports **80 (HTTP)** and **8080 (Tomcat)**.  
   - OS: Likely Linux running Apache Tomcat.  
   - Risks: exposed services, Tomcat-specific vulnerabilities.

6. **Task 6 – Vulnerability in DVWA**
   - Identified **Apache Tomcat (Coyote JSP engine 1.1)** as vulnerable.  
   - Risks include **directory traversal, RCE, authentication bypass** (CVE-2020-1938 "Ghostcat").  
   - Mitigation: patch Tomcat, disable unused AJP connector, restrict access.

---

## 📚 References & Evidence
- **Lab Question:** [Lab 3 – Reconnaissance Assignment (PDF)](../Lab3_Recon/Lab3-ISTM635-Recon.pdf)  
- **My Solution:** [Lab 3 – Solution Write-up (DOCX)](../Lab3_Recon/Lab3-Solution.docx)  

---

## 🧠 Key Learnings
- Reconnaissance is critical in the attack chain — open ports & weak services are easy entry points.  
- **Nmap** provides detailed insights; **Masscan** excels at speed and scale.  
- Outdated services (e.g., vsftpd, Apache 2.2.8) are still widely exploitable in real-world systems.  
- WHOIS and admin contact info can be leveraged by attackers for social engineering.  

---

## 🏷️ Skills Demonstrated
- Port scanning & service enumeration (Nmap, Masscan)  
- OS fingerprinting & reconnaissance  
- Vulnerability analysis using CVEs & mitigation strategies  
- Domain reconnaissance & WHOIS lookups  
