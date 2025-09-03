# Lab 1 – Virtual Lab Setup for Penetration Testing

## 🎯 Objective
Set up a safe, isolated penetration testing environment using **Kali Linux** (attacker machine) and **Metasploitable2** (target machine) to practice ethical hacking techniques.

---

## 🛠️ Tools & Technologies
- VirtualBox (hypervisor)
- Kali Linux VM (Penetration Testing Distribution)
- Metasploitable2 VM (Vulnerable Target Machine)
- Rufus / Etcher (for Live USB exploration)

---

## 📌 Tasks Performed
1. **Environment Setup**
   - Installed VirtualBox on Windows.
   - Created Kali Linux VM and Metasploitable2 VM.
   - Configured **host-only networking** for isolation.
   - Verified connectivity with `ping`.

2. **Live USB Research**
   - Investigated creating a **Kali Live USB**.
   - Tools used: Rufus (Windows), balenaEtcher, `dd` (Linux/macOS).
   - Confirmed that minimal technical skills are required to create one.

3. **Security Analysis**
   - **Risks of Kali Linux**  
     - Misuse can enable unauthorized scanning, password cracking, and system exploitation.  
     - Even untrained users can cause damage if used irresponsibly.  
   - **Benefits of Kali Linux**  
     - Preloaded with 600+ security tools.  
     - Supported by an active community, updated regularly.  
     - Valuable for penetration testing, digital forensics, and vulnerability analysis.  

4. **Comparison with Other Distros**
   - Compared **Kali Linux** with **Parrot Security OS**:
     - Parrot OS emphasizes **privacy & secure communications** (includes Anonsurf, encrypted document tools).  
     - Kali is more **streamlined for penetration testing** and red-teaming exercises.  
     - Parrot runs lighter on system resources, better for lower-end hardware.

---

## 📚 References & Evidence
- **Lab Question:** [Lab 1 – Setup Instructions (PDF)](../Lab1_VirtualLab/Lab1-ISTM635-Setup.pdf)  
- **My Solution:** [Lab 1 – Solution Write-up (DOCX)](../Lab1_VirtualLab/Lab1-Solution.docx)  

---

## 🧠 Key Learnings
- Setting up a virtualized lab allows penetration testing in a **controlled and legal environment**.  
- Even non-programmers can create a Kali Live USB — highlighting the dual-use risks of powerful security tools.  
- Different Linux distributions serve different purposes: **Kali** for offensive security, **Parrot** for privacy & forensics.

---

## 🏷️ Skills Demonstrated
- Virtualization & Lab Setup (VirtualBox, Kali Linux, Metasploitable2)  
- Networking Configuration (host-only, connectivity testing)  
- Cybersecurity Risk Analysis  
- Comparative OSINT on Linux security distributions  
