# Lab 5 – Email Security & File Encryption

## 🎯 Objective
Implement **PGP-based email encryption** to ensure confidentiality and authenticity in communications, and evaluate USB encryption tools for secure data storage.

---

## 🛠️ Tools & Techniques
- **Portable PGP (PGP 1.0.7)** – for public/private key generation & email encryption  
- **VeraCrypt** – cross-platform open-source encryption software  
- **BitLocker To Go** – Windows-native full disk encryption  
- Cryptographic concepts: **public key encryption, digital signatures, confidentiality vs authenticity**

---

## 📌 Tasks Performed
1. **PGP Email Encryption**
   - **Message 1**: Encrypted with *my own public key* → partner could **not** read it (only my private key could decrypt).  
   - **Message 2**: Encrypted with *partner’s public key* → partner successfully decrypted it using their private key.  
   - **Message 3**: Encrypted with *my private key*, then *partner’s public key* → partner decrypted it (first with their private key, then verified authenticity with my public key).  

   ✅ Demonstrated **confidentiality** (only intended recipient can read) and **authenticity** (recipient can verify sender).

2. **Key Management**
   - Generated public/private key pair.  
   - Shared public key with partner and exchanged encrypted messages.  
   - Verified successful decryption and proper key usage.  

3. **File/USB Encryption**
   - Researched two tools: **VeraCrypt vs BitLocker**.  

   **VeraCrypt**  
   - Open-source, supports AES/Serpent/Twofish (and cascades).  
   - Cross-platform (Windows, macOS, Linux).  
   - Can encrypt entire USB drives, partitions, or virtual volumes.  
   - No known backdoors. Free but slightly complex for beginners.  

   **BitLocker**  
   - Proprietary, built into Windows Professional/Enterprise.  
   - AES-based encryption, integrates with TPM for secure key storage.  
   - User-friendly for Windows users.  
   - Limited to Windows ecosystem, possible backdoor concerns, no selective file encryption.  

   **Conclusion**:  
   - **VeraCrypt** → best for cross-platform, open-source, privacy-focused users.  
   - **BitLocker** → best for Windows-only environments needing ease of use.  

---

## 📚 References & Evidence
- **Lab Question:** [Lab 5 – Email Security Assignment (PDF)](../Lab5_PGP/Lab5-ISTM635-EmailSecurity.pdf)  
- **My Solution:** [Lab 5 – Solution Write-up (DOCX)](../Lab5_PGP/Lab5-Solution.docx)  

---

## 🧠 Key Learnings
- **Public key encryption ensures confidentiality**: only private keys can decrypt.  
- **Digital signatures ensure authenticity**: sender identity can be verified.  
- Multi-layer encryption (private key + public key) combines both principles.  
- Encryption tools must balance **security, usability, and trust**: open-source tools (VeraCrypt) provide transparency, while proprietary ones (BitLocker) trade flexibility for convenience.

---

## 🏷️ Skills Demonstrated
- PGP key generation, encryption, decryption  
- Understanding confidentiality vs authenticity in cryptography  
- Secure communication practices  
- Comparative analysis of encryption tools (VeraCrypt vs BitLocker)  
