
# 🛡️ Mediroza Hospital – Black-Box Penetration Testing

![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Penetration%20Testing-blue)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-red)
![Batch](https://img.shields.io/badge/Batch-B083-purple)
![Week](https://img.shields.io/badge/Week-04-orange)
![Status](https://img.shields.io/badge/Project-Completed-green)

## 📌 Project Overview

This project represents the final week of my Cybersecurity
and Ethical Hacking Internship at Networkwalks.

During this project, I applied the practical penetration
testing skills I acquired throughout my internship to
conduct an authorized black-box web application
penetration test.

The objective was to identify security vulnerabilities,
demonstrate their impact, analyze the associated risks,
and document appropriate remediation recommendations.

## 📋 Project Information

| Item | Details |
|---|---|
| Author | Isaac Afolabi |
| Program | Cybersecurity and Ethical Hacking |
| Organization | Networkwalks |
| Batch | B083 |
| Week | 04 – Final Project |
| Assessment | Black-box Penetration Testing |
| Client | Mediroza General Hospital |
| Authorization | Written permission provided, as stated in the project brief |
| Status | Completed |

## 🎯 Project Objectives

- Perform reconnaissance and information gathering.
- Identify exposed directories and security weaknesses.
- Assess web application authentication security.
- Evaluate encrypted document protection.
- Identify confidential database exposure.
- Analyze vulnerability risks and business impact.
- Produce a professional penetration testing report.

## ⚖️ Scope and Rules of Engagement

- Testing was limited to the authorized target.
- No social engineering.
- No denial-of-service attacks.
- No testing outside the agreed scope.
- Confidential information must be handled securely.

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| WHOIS | Domain registration information |
| WhatWeb | Web technology fingerprinting |
| nslookup | DNS resolution |
| curl | Web resource enumeration |
| ExifTool | PDF metadata analysis |
| qpdf | PDF decryption |
| Networkwalks Hash Calculator | PDF hash extraction |
| Networkwalks Password Cracker | Password strength assessment |
| JTR Wordlist | Dictionary-based password assessment |
| wget | File retrieval |
| Text Editor | SQL database analysis |

## 🔍 Penetration Testing Methodology

1. Reconnaissance and footprinting
2. Scanning and enumeration
3. Vulnerability identification
4. Gaining access
5. Data extraction and analysis
6. Risk assessment
7. Reporting and remediation

Persistent access was not established or demonstrated.

## 🚩 Project Milestones

### Milestone 1 – Initial Access

I performed reconnaissance, directory enumeration,
and authentication security testing.

An authentication weakness was identified, resulting
in access to three confidential patient PDF reports.

Status: Completed

### Milestone 2 – Data Extraction

I assessed the password protection of the three
encrypted PDF documents.

All three document passwords were recovered,
demonstrating insufficient password strength.

Status: Completed

### Milestone 3 – Database Exposure

I performed additional reconnaissance and PDF
metadata analysis.

The assessment revealed an exposed database backup
containing confidential staff and shareholder records.

The database contained:

- 30 staff records
- 10 shareholder records
- Employee salary information
- Shareholder ownership information

Status: Completed

### Milestone 4 – Penetration Testing Report

I documented the identified vulnerabilities,
supporting evidence, risk classifications,
business impact and remediation recommendations
in a professional penetration testing report.

Status: Completed

## ⚠️ Key Security Findings

| ID | Finding | Risk Level |
|---|---|---|
| F-01 | SQL Injection / Authentication Bypass | Critical |
| F-02 | Public Database Backup Exposure | Critical |
| F-03 | Directory Listing Exposure | High |
| F-04 | Weak PDF Password Protection | High |
| F-05 | Username Enumeration | Medium |
| F-06 | Sensitive PDF Metadata Disclosure | Medium |

Risk ratings are qualitative assessments based
on the reported findings and demonstrated impact.

## 📊 Assessment Results

| Metric | Result |
|---|---|
| Project milestones completed | 4/4 |
| Patient reports recovered | 3 |
| PDF passwords recovered | 3 |
| Staff records identified | 30 |
| Shareholder records identified | 10 |
| Overall assessed risk | Critical |

## 🔐 Recommendations

- Implement parameterized SQL queries.
- Strengthen authentication and access controls.
- Disable unnecessary directory listing.
- Remove confidential backups from public directories.
- Enforce strong document encryption passwords.
- Remove sensitive document metadata.
- Implement generic authentication error messages.
- Conduct regular security assessments.
- Monitor suspicious activity and unauthorized access.

## 📂 Project Evidence

Only sanitized evidence approved for public disclosure
should be included in this repository.

Original patient reports, employee personal information,
database backups, recovered passwords and sensitive
technical evidence have been redacted.

## 📄 Penetration Testing Report

The professional report documents the assessment
methodology, findings, risk analysis and recommendations.

A sanitized version may be published after receiving
permission from the client.

## 🎓 Skills Demonstrated

- Ethical Hacking
- Web Application Penetration Testing
- OSINT and Reconnaissance
- Vulnerability Assessment
- SQL Injection Identification
- Authentication Security Testing
- Password Security Assessment
- Metadata Analysis
- Database Security Assessment
- Risk Analysis
- Technical Report Writing

## 📝 Conclusion

This final project allowed me to apply the practical
cybersecurity knowledge and penetration testing skills
I acquired throughout my internship at Networkwalks.

The assessment demonstrated how multiple security
weaknesses can contribute to the exposure of
confidential organizational information.

It also reinforced the importance of secure application
development, access controls, responsible disclosure
and professional security reporting.

## ⚖️ Disclaimer

This project was conducted for authorized educational
and security assessment purposes.

The information provided is intended for cybersecurity
education and responsible security research.

Unauthorized access to computer systems is prohibited.

## 👤 Author

**Isaac Afolabi**

Cybersecurity Professional

LinkedIn:
https://www.linkedin.com/in/isaac-afolabi-oluwapelumi/

## 🙏 Acknowledgements

Networkwalks – Cybersecurity and Ethical Hacking
Internship Program.

Batch B083 | Week 04 | Final Project

---
