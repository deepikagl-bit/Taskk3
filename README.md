Task 3 — Basic Vulnerability Scan
Name: deepika Gl
Tool used: Nessus Essentials (free for education)
Target: Local machine (127.0.0.1 / 192.168.x.x)
Date: 25 Sept 2025

Steps Performed
Installed Nessus Essentials from Tenable and registered with activation code.
Accessed Nessus web UI at https://localhost:8834 and created an admin account.
Configured a Basic Network Scan with my local IP as target.
Launched the scan and waited for results.
Exported results in PDF and .nessus format.
Took screenshots of setup, results summary, and one vulnerability detail.
Documented vulnerabilities in vuln_report.md with priority and remediation.
Answered interview questions in answers_interview_questions.md.
Repository Structure
task3-vulnscan/
├─ README.md
├─ reports/
│  ├─ nessus-report.pdf
│  └─ nessus-report.nessus
├─ screenshots/
│  ├─ scan_setup.png
│  ├─ results_summary.png
│  └─ vuln_example.png
├─ vuln_report.md
└─ answers_interview_questions.md
Notes
Only scanned my own machine for ethical and legal reasons.
Results may vary on different systems.
For deeper analysis, a credentialed scan could be used, but credentials are not stored in this # Interview Questions – Task 3 (Vulnerability Scanning)

---

### 1. What is vulnerability scanning?  
Vulnerability scanning is the process of using automated tools to detect security weaknesses, misconfigurations, outdated software, and missing patches in a computer system or network. It helps organizations identify potential risks before attackers can exploit them.

---

### 2. Difference between vulnerability scanning and penetration testing?  
- **Vulnerability Scanning**  
  - Automated process.  
  - Identifies known weaknesses from a database (like CVEs).  
  - Provides a list of potential issues.  

- **Penetration Testing**  
  - Manual + automated.  
  - Simulates real-world attacks.  
  - Exploits vulnerabilities to show the actual impact.  

---

### 3. What are some common vulnerabilities in personal computers?  
- Outdated operating system or applications.  
- Missing security patches.  
- Weak or default passwords.  
- Open/unnecessary network ports.  
- Insecure firewall or antivirus settings.  
- Running outdated protocols like TLS 1.0.  

---

### 4. How do scanners detect vulnerabilities?  
Vulnerability scanners compare the system’s software versions, configurations, and open ports against a **database of known vulnerabilities (CVEs)**. They may also send test requests to identify misconfigurations or outdated protocols.  

---

### 5. What is CVSS?  
**CVSS (Common Vulnerability Scoring System)** is a standardized framework to measure the severity of vulnerabilities.  
- Score ranges from **0.0 to 10.0**.  
- Categories:  
  - Low (0.1–3.9)  
  - Medium (4.0–6.9)  
  - High (7.0–8.9)  
  - Critical (9.0–10.0)  

---

### 6. How often should vulnerability scans be performed?  
- Regularly (at least **monthly or quarterly**).  
- After major updates or new deployments.  
- When new critical vulnerabilities are announced.  

---

### 7. What is a false positive in vulnerability scanning?  
A false positive occurs when a scanner reports a vulnerability that does **not actually exist** in the system.  
Example: Scanner detects an outdated service, but it was already patched or secured in another way.  

---

### 8. How do you prioritize vulnerabilities?  
Vulnerabilities should be prioritized based on:  
1. **Severity (CVSS score)** → Critical > High > Medium > Low.  
2. **Exploitability** → Is there an active exploit available?  
3. **Business Impact** → How important is the affected system?  
4. **Exposure** → Internet-facing vs. internal systems.  

---# 🔐 Cyber Security Internship - Task 3  
## 📌 Basic Vulnerability Scan  

### 👩‍💻 Author: Deepika  

---

## 📖 Objective  
Perform a basic vulnerability scan on a personal computer using free tools such as **OpenVAS Community Edition** or **Nessus Essentials**, analyze the results, and document findings.  

---

## 🛠 Tools Used  
- **Nessus Essentials** (Free vulnerability scanner by Tenable)  
- Scan target: **Localhost (127.0.0.1)**  

---

## 📋 Steps Performed  
1. **Installed Nessus Essentials**  
   - Downloaded from [Tenable](https://www.tenable.com/products/nessus/nessus-essentials).  
   - Registered and activated the product.  

2. **Configured Target**  
   - Set target as the local machine IP (`127.0.0.1`).  

3. **Ran Vulnerability Scan**  
   - Performed a **full system scan**.  
   - Scan duration: ~45 minutes.  

4. **Reviewed & Exported Results**  
   - Exported scan results into a PDF report (`Deepika.pdf`).  
   - Analyzed vulnerabilities by severity (Critical, High, Medium, Low).  

---

## 📝 Findings (From Report)  
- **Critical:** Missing security patches.  
- **High:** Outdated OpenSSL version.  
- **Medium:** Weak SSL configuration (TLS 1.0/1.1 enabled).  
- **Low:** Open Port (SSH, port 22).  

📌 Detailed findings and remediation steps are documented in:  
👉 [Deepika.pdf](./Deepika.pdf)  

---

## 📂 Deliverables  
- `Deepika.pdf` → Vulnerability Scan Report.  
- *(Optional)* `screenshots/` → Screenshots of scan process.  
- `interview_questions.md` → Answers to interview questions.  

---

## 🎯 Outcome  
- Understood how vulnerability scanning works.  
- Learned about **CVSS scoring**, **risk prioritization**, and **remediation techniques**.  
- Gained practical exposure to **cybersecurity tools**.  

---

## 📖 Related Interview Questions  
See [interview_questions.md](./interview_questions.md) for answers to:  
1. What is vulnerability scanning?  
2. Difference between vulnerability scanning and penetration testing?  
3. What are some common vulnerabilities in personal computers?  
4. How do scanners detect vulnerabilities?  
5. What is CVSS?  
6. How often should vulnerability scans be performed?  
7. What is a false positive in vulnerability scanning?  
8. How do you prioritize vulnerabilities?  

---
