# FUTURE_CS_01
# Web Application Vulnerability Assessment – OWASP Juice Shop

![Security](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![Assessment](https://img.shields.io/badge/Assessment-Read--Only-green)
![Target](https://img.shields.io/badge/Target-OWASP%20Juice%20Shop-orange)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

## 1. Project Overview

This project focuses on conducting a structured web application vulnerability assessment of **OWASP Juice Shop**, an intentionally vulnerable web application developed for security training and educational purposes.
The assessment is designed around a read-only security review to identify potential weaknesses in publicly accessible application pages, HTTP security configurations, exposed services and information disclosure.
The objective is to identify security observations, evaluate their potential business impact, classify associated risks and recommend practical remediation measures.
This project is being documented as part of **Future Interns – Cyber Security Internship, Task 1**.
## 2. Assessment Objectives

- Identify potential web application security weaknesses.
- Review HTTP security headers and application configurations.
- Examine publicly accessible information and exposed services.
- Observe potential information disclosure issues.
- Classify risks as Low, Medium or High.
- Document technical observations and supporting evidence.
- Recommend practical security improvements.
## 3. Target Application

| Parameter | Details |
|---|---|
| Application | OWASP Juice Shop |
| Version | 20.1.1 |
| Environment | Local Docker deployment |
| Target URL | http://localhost:3001 |
| Assessment Type | Read-only Vulnerability Assessment |
| Project Category | Web Application Security |

OWASP Juice Shop is an intentionally insecure application used as a controlled demonstration environment for learning and practising web application security assessment.

## 4. Scope and Rules of Engagement

### In Scope
- Public-facing application pages.
- HTTP response header inspection.
- Passive vulnerability observations.
- Browser-based security configuration analysis.
- Low-impact service exposure review within the local lab.
- Publicly accessible application metadata.

### Out of Scope
- Authentication bypass.
- SQL injection exploitation.
- Brute-force attacks.
- Denial-of-Service testing.
- Data modification.
- Privilege escalation.
- Destructive or intrusive security testing.

**Ethical Considerations:** All activities for this task are restricted to read-only analysis of the locally deployed demonstration application. No unauthorised third-party systems are targeted.

## 5. Tools and Technologies

| Tool | Purpose |
|---|---|
| Nmap | Basic service and port exposure analysis |
| OWASP ZAP | Passive security scanning |
| Browser Developer Tools | HTTP headers, cookies and client-side inspection |
| Docker | Local deployment of OWASP Juice Shop |
| Canva | Professional vulnerability assessment report |

Only tools and activities actually used during the assessment are included in the final assessment record.

## 6. Assessment Methodology

The assessment follows a structured process:

1. **Target Identification:** Deploy and identify the OWASP Juice Shop demonstration application.
2. **Scope Definition:** Establish permitted testing activities and exclusions.
3. **Information Gathering:** Review publicly accessible pages and application responses.
4. **Configuration Review:** Inspect HTTP security headers and visible configuration details.
5. **Passive Analysis:** Review observations generated through OWASP ZAP Passive Scan.
6. **Risk Assessment:** Evaluate potential business impact and assign provisional severity.
7. **Documentation:** Record findings, evidence references and remediation recommendations.
8. **Reporting:** Prepare a structured vulnerability assessment report.

## 7. Potential Security Observations

The following observations were carried forward from an earlier educational lab assessment and require fresh passive verification for this project.

| Finding ID | Security Observation | Provisional Risk |
|---|---|---|
| OBS-01 | Missing recommended HTTP security headers | Medium |
| OBS-02 | Wildcard CORS response policy | Medium |
| OBS-03 | Publicly reachable application metrics | Medium |
| OBS-04 | Public API documentation | Low |
| OBS-05 | Application version information exposure | Low |
| OBS-06 | Sensitive path disclosed in robots.txt | Low |
| OBS-07 | Potential directory listing / file exposure | High |
| OBS-08 | Public application metadata exposure | Low |

**Important:** These are candidate observations, not confirmed findings from the current read-only assessment. Severity ratings are provisional and must be reassessed using fresh evidence. Unverified items will be removed or marked as not observed where appropriate.

## 8. Repository Structure

```text
juice-shop-vulnerability-assessment/
│
├── README.md
│
├── Report/
│   └── Vulnerability_Assessment_Report.pdf
│
├── Evidence/
│   ├── OWASP_ZAP/
│   ├── Nmap/
│   ├── Browser_DevTools/
│   └── Security_Headers/
│
├── Tool_Outputs/
│   ├── zap_passive_scan/
│   └── nmap_results/
│
└── Documentation/
    ├── Scope.md
    ├── Methodology.md
    └── Remediation.md
```

## 9. Evidence and Documentation

Evidence collected during the assessment will be organised by tool and finding ID.

Each evidence item should include:
- Evidence identification number.
- Associated finding ID.
- Screenshot or relevant tool output.
- Assessment timestamp.
- Brief explanation of the observation.

Sensitive information, authentication tokens and unrelated personal information must not be published.

## 10. Remediation Approach

The assessment emphasises practical security improvements, including:

- Implementing appropriate HTTP security headers.
- Restricting cross-origin resource sharing to trusted origins.
- Protecting monitoring and diagnostic endpoints.
- Restricting access to internal API documentation.
- Limiting unnecessary application version disclosure.
- Disabling directory indexing.
- Applying server-side access controls.
- Minimising unnecessary public metadata exposure.

Recommendations are subject to validation against the actual application configuration and business requirements.

## 11. Deliverables

- Vulnerability Assessment Report (PDF).
- Supporting screenshots and evidence.
- Relevant passive scanning and service discovery outputs.
- Risk classification and remediation recommendations.
- Technical documentation of the assessment methodology.

## 12. Disclaimer

OWASP Juice Shop is an intentionally vulnerable application designed for educational and security training purposes.

This project is conducted for learning, demonstration and cybersecurity skill development. The observations documented here should not be interpreted as an assessment of a real production website.

All assessment activities are restricted to the defined local demonstration environment and permitted read-only scope.

## 13. Author

**Dhani Gupta**

Cybersecurity Student | Aspiring Security Analyst

GitHub: [Add your GitHub profile URL]

---

*This project is part of the Future Interns Cyber Security Internship – Task 1.*
