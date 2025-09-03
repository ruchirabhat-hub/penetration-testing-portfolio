# Lab 4 – Vulnerability Scanning

## 🎯 Objective
Use **vulnerability scanners** to identify host- and web application-level weaknesses on **Metasploitable2** and demo applications, and assess their cybersecurity risks.

---

## 🛠️ Tools & Techniques
- **Nmap 7.95 + NSE vuln scripts** – network/service enumeration & CVE scanning  
- **Nikto 2.5.0** – web server vulnerability scanning  
- **OWASP ZAP 2.16.1** – web application analysis (XSS, CSRF, headers)  
- Vulnerability references (NVD CVEs, Apache/Tomcat advisories)

---

## 📌 Tasks Performed
1. **Tool Identification**
   - Selected **Nmap NSE**, **Nikto**, and **OWASP ZAP** as the scanning tools.  
   - Nmap provides both mapping & vulnerability probing.  
   - Nikto focuses on HTTP/S server weaknesses.  
   - OWASP ZAP analyzes full web applications (SQLi, XSS, CSRF).

2. **Documentation Review**
   - Referenced official docs:  
     - [Nmap Docs](https://nmap.org/docs.html)  
     - [Nikto Docs](https://cirt.net/nikto2-docs/)  
     - [OWASP ZAP Docs](https://www.zaproxy.org/docs/)  

3. **Scanning Metasploitable2**
   - **Nmap + NSE vuln** revealed:  
     - FTP vsftpd 2.3.4 → backdoor vulnerability (CVE-2011-2523).  
     - OpenSSH 4.7p1 → multiple CVEs including SCP filename injection.  
     - PostgreSQL 8.3 → multiple privilege escalation flaws.  
     - Apache Tomcat → XSS, CSRF issues.  

   - **Nikto** findings:  
     - Apache/2.2.8 (Ubuntu) with DAV/2.  
     - Missing headers (X-Frame-Options, X-Content-Type-Options).  
     - Open **phpMyAdmin** and **phpinfo.php** pages.  
     - TRACE method enabled → vulnerable to Cross-Site Tracing (XST).  

4. **Web Application Assessment (`demo.testfire.net`)**
   - **OWASP ZAP** revealed:  
     - **High risk**: DOM-based XSS (CWE-79).  
     - **Medium risk**: Missing CSP, CSRF tokens, mixed-content issues.  
     - **Low risk**: No HSTS, verbose server responses, version leakage.  
   - Conclusion: Demo app is highly vulnerable → XSS + weak headers allow session hijacking & phishing.

5. **Risk Assessment of Metasploitable2**
   - Multiple **unauthenticated remote exploits** possible:
     - vsftpd backdoor → instant root shell.  
     - UnrealIRCd → remote shell without credentials.  
     - Apache Tomcat (Ghostcat CVE-2020-1938) → file inclusion/RCE.  
     - Java RMI Registry → arbitrary Java class loading.  
   - Weak crypto (SSLv3 fallback, weak DH keys).  
   - Verdict: **Critical risk** – system trivially compromised within minutes if exposed.

---

## 📚 References & Evidence
- **Lab Question:** [Lab 4 – Vulnerability Scanning Assignment (PDF)](../Lab4_VulnScanning/Lab4-ISTM635-VulnScanning.pdf)  
- **My Solution:** [Lab 4 – Solution Write-up (DOCX)](../Lab4_VulnScanning/Lab4-Solution.docx)  

---

## 🧠 Key Learnings
- Combining **multiple scanners** gives a holistic picture: Nmap (network), Nikto (server), ZAP (application).  
- Outdated services like **vsftpd 2.3.4** and **Apache 2.2.8** remain critical risks in legacy systems.  
- Web app misconfigurations (missing CSP, CSRF tokens, headers) are as dangerous as software vulnerabilities.  
- **Metasploitable2 is intentionally insecure**, but similar flaws persist in real-world production servers if left unpatched.

---

## 🏷️ Skills Demonstrated
- Vulnerability scanning with Nmap NSE, Nikto, and OWASP ZAP  
- Exploitability assessment using CVEs  
- Risk classification (High/Medium/Low) for web apps  
- Security best practices: patching, header hardening, crypto enforcement  
