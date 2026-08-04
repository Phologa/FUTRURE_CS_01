# FUTURE_CS_01

## Official Repository for Future Interns Cyber Security Program

**Intern:** Phologa Mojapelo  
**Program:** Future Interns Cyber Security  

**Date:** July-August 2026

---

## 📁 Tasks Overview

| Task | Title | Status |
|------|-------|--------|
| ✅ Task 1 | Vulnerability Assessment Report | COMPLETED |
| ✅ Task 2 | Phishing Email Detection & Awareness System | COMPLETED |
| ✅ Task 3 | API Security Risk Analysis | COMPLETED |

---

## 📋 Task 1: Vulnerability Assessment Report

**Target:** A+ Academy LMS (a-plus-lms.onrender.com)

**Summary:**
- Conducted read-only vulnerability assessment on a live South African smart tutoring platform
- Identified open ports (80, 443, 8080, 8443)
- Analyzed SSL/TLS configuration - A+ rating achieved on ALL servers
- Classified risks (Low/Medium/High) with business impact analysis
- Provided clear remediation steps

**Key Findings:**

| Finding | Risk Level |
|---------|------------|
| SSL/TLS A+ Rating | POSITIVE |
| Open Ports (8080, 8443) | MEDIUM |
| Cloudflare Protection | POSITIVE |
| Port 113 Properly Closed | POSITIVE |

**Overall Risk Rating:** MEDIUM

**Tools Used:** Nmap · Qualys SSL Labs · Browser DevTools · Canva

**Files:**
- [Vulnerability Assessment Report](Task%201/Vulnerability_Assessment_Report.pdf)
- [Screenshots](Task%201/screenshots/)

---

## 📋 Task 2: Phishing Email Detection & Awareness System

**Target:** Real-world phishing email targeting Bradesco Bank customers

**Summary:**
- Analyzed real phishing email using header analysis tools
- Identified 7 phishing indicators
- Verified SPF, DKIM, DMARC authentication failures
- Created employee security awareness training materials
- Developed 8 Do's and 8 Don'ts for employees

**Key Findings:**

| Finding | Status |
|---------|--------|
| Suspicious Sender Domain (@atendimento.com.br) | ❌ FAKE |
| SPF | ❌ FAILED (temperror) |
| DKIM | ❌ FAILED (none) |
| DMARC | ❌ FAILED (temperror) |
| Suspicious IP (137.184.34.4) | ❌ UNTRUSTED |
| Urgency Language | ❌ SOCIAL ENGINEERING |

**Overall Risk Rating:** 🔴 HIGH (PHISHING CONFIRMED)

**Tools Used:** MXToolbox · Google Admin Toolbox · Browser Tools · Google Docs

**Files:**
- [Phishing Detection & Awareness Report](Task%202/Phishing_Detection_Awareness_Report.pdf)
- [Screenshots](Task%202/screenshots/)

---

## 📋 Task 3: API Security Risk Analysis

**Target:** JSONPlaceholder API (https://jsonplaceholder.typicode.com)

**Summary:**
- Performed read-only API security analysis using Postman
- Tested /users endpoint (GET request, 200 OK)
- Identified authentication, data exposure, and security control risks
- Provided remediation recommendations

**Key Findings:**

| Risk | Severity |
|------|----------|
| No Authentication Required | MEDIUM |
| Excessive Data Exposure | MEDIUM |
| Rate Limiting Implemented | LOW (POSITIVE) |
| Security Headers Present | LOW (POSITIVE) |

**Overall Risk Rating:** MEDIUM

**Tools Used:** Postman · Browser DevTools · Google Docs

**Files:**
- [API Security Risk Analysis Report](Task%203/API_Security_Risk_Analysis_Report.pdf)
- [Screenshots](Task%203/screenshots/)

---

## 🛠️ Tools & Technologies Used

### Security Assessment
| Tool | Purpose |
|------|---------|
| Nmap | Port scanning & service detection |
| Qualys SSL Labs | SSL/TLS configuration analysis |
| OWASP ZAP | Passive vulnerability scanning |
| MXToolbox | Email header analysis |
| Google Admin Toolbox | Email header analysis |
| Postman | API testing & inspection |

### Documentation & Reporting
| Tool | Purpose |
|------|---------|
| Canva | Professional report design |
| Google Docs | Documentation |
| GitHub | Version control & portfolio |
| Browser DevTools | Request/response inspection |


---

## 🎯 Skills Gained

### Technical Skills
- ✅ Vulnerability Assessment & Security Auditing
- ✅ Phishing Email Detection & Analysis
- ✅ API Security Risk Analysis
- ✅ Email Header Analysis (SPF, DKIM, DMARC)
- ✅ Port Scanning & Service Detection
- ✅ SSL/TLS Configuration Analysis
- ✅ Risk Classification (Low/Medium/High)
- ✅ Security Reporting & Documentation

### Tools Proficiency
- ✅ Nmap
- ✅ Postman
- ✅ Qualys SSL Labs
- ✅ MXToolbox
- ✅ Google Admin Toolbox
- ✅ OWASP ZAP
- ✅ Browser DevTools
- ✅ Canva
- ✅ GitHub

### Soft Skills
- ✅ Risk Communication
- ✅ Technical Documentation
- ✅ Client-Ready Deliverables
- ✅ Analytical Thinking
- ✅ Problem Solving
- ✅ Professional Ethics

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙌 Acknowledgments

- **Future Interns** - For providing this hands-on cybersecurity internship program
- **IIE Rosebank College** - For academic support and guidance
- **OWASP Foundation** - For API security best practices

---

## 🔗 Quick Links

- [Future Interns LinkedIn](https://www.linkedin.com/company/future-interns)
- [My LinkedIn Profile](https://www.linkedin.com/in/your-profile)
- [JSONPlaceholder API](https://jsonplaceholder.typicode.com)

---

**Prepared by:** Phologa Mojapelo  
**Date:** August 2026  
**For:** Future Interns Cyber Security Program

---

*"This repository demonstrates practical cybersecurity skills including vulnerability assessment, phishing detection, and API security analysis - all performed using ethical, read-only methodologies."*
---

## 📂 Repository Structure
