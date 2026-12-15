# Mobile Application Penetration Testing Portfolio

> Comprehensive security assessments and vulnerability research on Android applications using industry-standard tools and methodologies.

## 📋 Overview

This repository contains detailed penetration testing reports and security assessments conducted on various Android applications. The work demonstrates end-to-end vulnerability discovery, exploitation techniques, and remediation guidance aligned with OWASP standards.

**Key Focus Areas:**
- Mobile Application Security Testing (MAST)
- Vulnerability Assessment & Penetration Testing (VAPT)
- Dynamic & Static Analysis
- OWASP MASVS Compliance Mapping
- Real-world exploitation techniques

---

## 📁 Projects

### 1. **AndroGoat Security Assessment** (Physical Device - Moto G40)
Android penetration testing on physical hardware with rooted access.

**Highlights:**
- 6 confirmed vulnerabilities (2 High, 3 Medium, 1 Low)
- Certificate pinning bypass via Frida
- SQL injection exploitation
- Dynamic instrumentation & code hooking
- CVSS scoring & OWASP mapping

**Tools Used:** Burp Suite, Frida, ADB, Magisk, JADX, Kali Linux

**Report:** [`AndroGoat_Pentest_with_MotoG40.pdf`](./AndroGoat_Pentest_with_MotoG40.pdf)

---

### 2. **AndroGoat Security Assessment** (Emulated Environment - Genymotion)
Comprehensive security analysis using Genymotion emulator and advanced instrumentation.

**Highlights:**
- 15 distinct vulnerabilities identified (7 Critical, 7 High, 5 Medium)
- SQL injection, hardcoded credentials, insecure network transmission
- WebView exploitation & certificate validation bypass
- Detailed root cause analysis with code examples
- Strategic remediation roadmap

**Tools Used:** MobSF, Frida, Objection, JADX, ApkTool, BurpSuite, OWASP ZAP, ADB

**Report:** [`AndroGoat_Pentest_with_Genemotion.pdf`](./AndroGoat_Pentest_with_Genemotion.pdf)

---

### 3. **Marian College Canteen Mobile App** (Android v1.3.6)
Real-world application security assessment for educational institution.

**Highlights:**
- 2 HIGH-severity findings (CVSS 9.1 & 6.8)
- Cleartext traffic interception (OAuth tokens compromised)
- Debug flag in production build
- 9 additional MEDIUM-severity issues (Janus vulnerability, weak crypto, external storage exposure)
- MobSF score: 44/100 (Grade B, MEDIUM risk)
- Prioritized remediation roadmap for compliance

**Tools Used:** MobSF 4.4.3, Burp Suite, Frida, JADX, ADB, Google Pixel

**Report:** [`Marian-College-Canteen-Pentest-Report.pdf`](./Marian-College-Canteen-Pentest-Report.pdf)

---

## 🔧 Methodologies & Standards

- **OWASP MASVS v2** - Mobile security verification standard
- **OWASP MSTG** - Mobile security testing guide
- **CWE/CVSS v3.1** - Vulnerability scoring & classification
- **PTES Mobile Guide** - Penetration testing execution framework

---

## 🛠️ Tools & Technologies

| Category | Tools |
|----------|-------|
| **Dynamic Analysis** | Frida, Objection, ADB, BurpSuite |
| **Static Analysis** | MobSF, JADX, ApkTool, APKiD |
| **Root Access** | Magisk, Superuser |
| **Network Testing** | BurpSuite Community, OWASP ZAP |
| **Reverse Engineering** | JADX-GUI, Radare2 |
| **Environment** | Kali Linux, Genymotion, Physical Devices |

---

## 📊 Key Findings Summary

| Report | Total Findings | Critical | High | Medium | Low |
|--------|----------------|----------|------|--------|-----|
| AndroGoat (Physical) | 6 | — | 2 | 3 | 1 |
| AndroGoat (Emulated) | 15 | 7 | 7 | 5 | — |
| Marian Canteen | 11 | — | 2 | 9 | — |

---

## 💡 Key Exploited Vulnerabilities

- **SQL Injection** - Bypassed authentication & extracted database records
- **Certificate Pinning Bypass** - Runtime instrumentation via Frida
- **Hardcoded Credentials** - API keys exposed in decompiled code
- **Cleartext Traffic** - HTTP traffic intercepted, tokens stolen
- **Insecure Storage** - SharedPreferences & external storage exposure
- **WebView Exploitation** - Arbitrary JavaScript execution
- **Weak Cryptography** - MD5, DES, predictable random numbers

---

## 📖 Report Contents

Each report includes:

✓ **Executive Summary** - High-level overview & risk assessment  
✓ **Scope & Methodology** - Testing environment & approach  
✓ **Detailed Findings** - Vulnerability analysis with PoC  
✓ **Technical Evidence** - Screenshots, CLI output, intercepted traffic  
✓ **Remediation Guidance** - Code fixes & best practices  
✓ **Compliance Mapping** - OWASP MASVS alignment  
✓ **Appendices** - Tools, logs, payloads, configuration  

---

## 🚀 Getting Started

### Prerequisites

```bash
# Android development tools
sudo apt install adb android-tools-adb

# Penetration testing tools
sudo apt install burpsuite frida-tools python3-pip

# Reverse engineering
pip3 install frida objection

# MobSF (Docker recommended)
docker pull opensecurity/mobile-security-framework-docker
```

### Quick Reference: Running Exploits

**SSL Pinning Bypass with Frida:**
```bash
frida -U -f owasp.sat.agoat -l ssl-bypass.js
```

**SQL Injection Testing:**
```bash
adb shell
su
sqlite3 /data/data/app.package/databases/app.db
SELECT * FROM users WHERE username = '' OR '1'='1';
```

**Certificate Installation (Magisk):**
```bash
mkdir -p /data/adb/modules/burp_cert/system/etc/security/cacerts
cp burp-cert.0 /data/adb/modules/burp_cert/system/etc/security/cacerts/
chmod 644 /data/adb/modules/burp_cert/system/etc/security/cacerts/burp-cert.0
reboot
```

---

## 📚 Learning Resources

- [OWASP Mobile Security](https://owasp.org/www-project-mobile-security/)
- [Android Security & Privacy Year in Review](https://developer.android.com/about/versions/security)
- [Frida Documentation](https://frida.re/docs/)
- [Burp Suite Community Edition](https://portswigger.net/burp/community)
- [MobSF Official Guide](https://mobsf.github.io/docs/)

---

## 📝 License

These reports are provided for **educational and authorized security testing purposes only**. All testing was conducted with proper authorization and documentation. Unauthorized access to computer systems is illegal.

---

## 👤 About

This portfolio demonstrates expertise in:

- ✅ Mobile application security assessment
- ✅ Vulnerability identification & exploitation
- ✅ Professional reporting & documentation
- ✅ OWASP standards & compliance
- ✅ Dynamic & static analysis techniques
- ✅ Runtime instrumentation & code manipulation

**Conducted under:** Unified Mentor - Cybersecurity Internship  
**Standards:** OWASP MASVS v2, MSTG, PTES Mobile  
**Testing Period:** November 2025

---

## 📬 Contact

For inquiries regarding security assessments or penetration testing:

- **GitHub:** https://github.com/aswinsuresh487
- **Email:** aswinsuresh487@gmail.com
- **LinkedIn:** https://linkedin.com/in/aswin-suresh487

---

## ⚖️ Disclaimer

This repository is for **authorized security testing only**. Unauthorized access to computer systems is illegal. All testing was conducted with explicit permission from system owners. The author assumes no liability for misuse or unauthorized access.

---

<p align="center">
<strong>Turning vulnerabilities into security improvements</strong>
</p>
