# 🛡️ Mediroza Hospital — Black-Box Penetration Testing

![Batch](https://img.shields.io/badge/Batch-B083-purple) ![Week](https://img.shields.io/badge/Week-04-orange) ![Status](https://img.shields.io/badge/Project-Completed-green)

## Project Overview

This project represents the final week of my Cybersecurity and Ethical Hacking Internship at Networkwalks. I applied the penetration testing skills acquired throughout my internship to conduct an authorized black-box web application security assessment, demonstrate vulnerability impact and produce a professional report.

## Project Information

| Item | Details |
|---|---|
| Author | Isaac Afolabi |
| Organization | Networkwalks |
| Batch | B083 |
| Week | 04 — Final Project |
| Client | Mediroza General Hospital |
| Assessment | Black-box penetration testing |
| Authorization | Written permission provided, as stated in the project brief |

## Scope and Rules of Engagement

- Testing limited to the authorized target domain.
- No social engineering or denial-of-service testing.
- No testing outside the agreed scope.
- Confidential information handled securely.

## Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Testing environment |
| WHOIS | Domain registration information |
| WhatWeb | Web technology fingerprinting |
| nslookup | DNS resolution |
| curl | Web resource enumeration |
| ExifTool | PDF metadata analysis |
| qpdf | PDF decryption |
| Networkwalks Hash Calculator | PDF hash extraction |
| Networkwalks Password Cracker | Password security assessment |
| JTR wordlist | Dictionary-based password assessment |
| wget | File retrieval |
| Text editor | SQL backup analysis |

## Project Milestones

Evidence below is sanitized for portfolio use; some images contain withholding notices rather than original sensitive details.

### Milestone 1 — Initial Access

I performed reconnaissance, directory enumeration and authentication security testing. An authentication weakness resulted in access to three confidential patient PDF reports.

#### Redacted evidence

**Figure 1: Robots Response**

![Figure 1](evidence/01-reconnaissance/01-robots-response.jpg)

**Figure 2: Directory Listing**

![Figure 2](evidence/01-reconnaissance/02-directory-listing.jpg)

### Milestone 2 — Data Extraction

I assessed the password protection of the three encrypted documents. All three passwords were recovered, demonstrating insufficient password strength.

#### Redacted evidence

**Figure 3: Patient Report 1**

![Figure 3](evidence/02-initial-access/03-patient-report-1.jpg)

**Figure 4: Patient Report 2**

![Figure 4](evidence/02-initial-access/04-patient-report-2.jpg)

**Figure 5: Patient Report 3**

![Figure 5](evidence/02-initial-access/05-patient-report-3.jpg)

**Figure 6: Password Recovery 2**

![Figure 6](evidence/03-data-extraction/06-password-recovery-2.jpg)

**Figure 7: Password Recovery 3**

![Figure 7](evidence/03-data-extraction/07-password-recovery-3.jpg)

### Milestone 3 — Database Exposure

Additional reconnaissance and metadata analysis revealed an exposed database backup containing 30 staff records and 10 shareholder records, including salary and ownership information.

#### Redacted evidence

**Figure 8: Pdf Metadata**

![Figure 8](evidence/04-database-exposure/08-pdf-metadata.jpg)

**Figure 9: Database Summary**

![Figure 9](evidence/04-database-exposure/09-database-summary.jpg)

**Figure 10: Staff Summary 1**

![Figure 10](evidence/04-database-exposure/10-staff-summary-1.jpg)

**Figure 11: Staff Summary 2**

![Figure 11](evidence/04-database-exposure/11-staff-summary-2.jpg)

**Figure 12: Shareholder Summary**

![Figure 12](evidence/04-database-exposure/12-shareholder-summary.jpg)

**Figure 13: Staff Schema**

![Figure 13](evidence/04-database-exposure/13-staff-schema.jpg)

**Figure 14: Shareholder Schema**

![Figure 14](evidence/04-database-exposure/14-shareholder-schema.jpg)

**Figure 15: Staff Insert Evidence**

![Figure 15](evidence/04-database-exposure/15-staff-insert-evidence.jpg)

### Milestone 4 — Penetration Testing Report

I documented the findings, evidence, risk classifications, business impact and remediation recommendations in a professional report.

Persistent access was not established or demonstrated.

## Key Security Findings

| ID | Finding | Qualitative risk |
|---|---|---|
| F-01 | SQL injection / authentication bypass | Critical |
| F-02 | Public database backup exposure | Critical |
| F-03 | Directory listing exposure | High |
| F-04 | Weak PDF password protection | High |
| F-05 | Username enumeration | Medium |
| F-06 | Sensitive PDF metadata disclosure | Medium |

## Assessment Results

| Metric | Result |
|---|---|
| Milestones completed | 4/4 |
| Patient reports recovered | 3 |
| PDF passwords recovered | 3 |
| Staff records identified | 30 |
| Shareholder records identified | 10 |
| Overall assessed risk | Critical |

## Recommendations

- Implement parameterized SQL queries and strengthen authentication.
- Disable unnecessary directory listing and remove sensitive backups from public directories.
- Enforce strong document encryption and access controls.
- Remove sensitive PDF metadata.
- Use generic authentication error messages.
- Monitor suspicious activity and conduct regular security assessments.

## Report and Evidence

Only sanitized, publication-approved evidence should be included in this repository. Original patient reports, personal identifiers, individual salaries, recovered passwords, raw database backups and actionable details of unremediated vulnerabilities are excluded.

## Skills Demonstrated

Reconnaissance, OSINT, web application penetration testing, vulnerability assessment, authentication security testing, password security assessment, metadata analysis, database security assessment, risk analysis and technical report writing.

## Conclusion

This final project demonstrated how multiple security weaknesses can contribute to confidential information exposure. It reinforced the importance of secure application development, access controls, responsible disclosure and professional reporting.

## Disclaimer

This project was conducted for authorized educational and security assessment purposes. Unauthorized access to computer systems is prohibited.

## Author

**Isaac Afolabi** — Cybersecurity Professional

[LinkedIn](https://www.linkedin.com/in/isaac-afolabi-oluwapelumi/)

## Acknowledgements

Networkwalks — Cybersecurity and Ethical Hacking Internship Program.

Batch B083 | Week 04 | Final Project
