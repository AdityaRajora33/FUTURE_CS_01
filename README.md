# Vulnerability Assessment Report: HackThisSite.org

## 📋 Project Overview

This repository contains a comprehensive vulnerability assessment conducted on **www.hackthissite.org** as part of the **Future Interns Cybersecurity Internship (Task 1, 2026)**.

The assessment was performed ethically using passive scanning techniques only, with no active exploitation or intrusive testing.

## 🎯 Objective

To identify and document security vulnerabilities in the target website using industry-standard tools, and provide actionable remediation recommendations.

## 🔍 Scope

- **Target URL:** https://www.hackthissite.org
- **IP Address:** 137.74.187.104
- **Assessment Date:** June 10, 2026
- **Assessment Type:** Passive / Read-Only Scanning
- **Pages Analyzed:** Public-facing pages only

### What Was Allowed
- Passive scanning of public-facing pages
- HTTP response header inspection
- Port and service enumeration
- Configuration analysis

### What Was NOT Allowed
- Login bypass or authentication exploitation
- Active exploitation of vulnerabilities
- Brute force attacks
- Denial-of-Service (DoS) testing
- Any activity that could harm or disrupt the website

## 🛠️ Tools Used

| Tool | Version | Purpose |
|------|---------|---------|
| **OWASP ZAP** | 2.17.0 | Automated passive vulnerability scanning |
| **Nmap / Zenmap** | 7.99 | Port scanning and service enumeration |
| **Chrome DevTools** | Latest | Manual HTTP response header inspection |

## 📊 Key Findings

The assessment identified **25 security vulnerabilities** categorized as follows:

| Risk Level | Count | Key Issues |
|------------|-------|------------|
| **🔴 High** | 2 | XSS vulnerabilities, Missing CSRF tokens |
| **🟠 Medium** | 13 | Security header misconfigurations, Version disclosure |
| **🟡 Low** | 10 | Cookie security flags, Configuration issues |

### Critical Findings Summary

1. **Cross-Site Scripting (XSS)** (18 instances via HTML elements, 5 via JS events)
2. **Missing Anti-CSRF Tokens** on forms
3. **Missing X-Frame-Options Header** (Clickjacking risk)
4. **CORS Misconfiguration** (Wildcard Access-Control-Allow-Origin)
5. **Software Version Disclosure** (HAProxy 1.3.1-1.9.0, ISC BIND 9.18.44)
6. **Content Security Policy Weaknesses** (unsafe-inline directives)
7. **Missing Security Headers** (X-Content-Type-Options, Permissions-Policy)
8. **Cookie Security Issues** (Missing HttpOnly, Secure, SameSite flags)

## 📁 Repository Contents

```
├── README.md                           # This file
├── Vulnerability_Assessment_Report.pdf # Complete assessment report (10 pages)
├── main (2).pdf                        # Report copy
├── main (2).tex                        # LaTeX source file
├── zap_alerts.png                      # OWASP ZAP scan results screenshot
├── nmap_ports.png                      # Nmap port scan results screenshot
└── devtools_headers.png                # HTTP headers analysis screenshot
```

## 🔒 Ethical Considerations

This assessment was conducted:
- ✅ With ethical intent for educational purposes only
- ✅ Using only passive, non-intrusive scanning methods
- ✅ Without attempting to exploit any discovered vulnerabilities
- ✅ Without accessing unauthorized areas or bypassing authentication
- ✅ In compliance with responsible disclosure principles

**Note:** All findings are documented for educational purposes. No vulnerabilities were actively exploited during this assessment.

## 💡 Recommendations

### Immediate Actions (High Priority)
1. Sanitize all user inputs to prevent XSS attacks
2. Implement CSRF tokens on all state-changing forms
3. Add X-Frame-Options header to prevent clickjacking

### Short-term Actions (Medium Priority)
1. Replace CORS wildcard with specific trusted domains
2. Remove unsafe-inline from Content Security Policy
3. Add missing security headers (X-Content-Type-Options, Permissions-Policy)
4. Suppress software version information in server responses
5. Update outdated software (HAProxy)

### Long-term Actions (Low Priority)
1. Add security flags to all cookies (HttpOnly, Secure, SameSite)
2. Remove sensitive information from source code comments
3. Implement consistent cache-control policies

## 📈 Skills Demonstrated

- Vulnerability identification and classification
- Security assessment using industry-standard tools (OWASP ZAP, Nmap)
- Professional technical report writing
- Risk assessment and prioritization
- Ethical hacking principles and responsible disclosure
- HTTP security headers analysis
- Network security fundamentals

## 🎓 Learning Outcomes

Through this project, I gained hands-on experience in:
- Conducting passive vulnerability assessments
- Using OWASP ZAP for web application security testing
- Performing network reconnaissance with Nmap
- Analyzing HTTP security headers
- Documenting findings in a professional format
- Understanding OWASP Top 10 vulnerabilities
- Applying ethical hacking methodologies

## 📜 Report Structure

The complete assessment report includes:
1. Executive Summary
2. Scope and Methodology
3. Tools Used
4. Detailed Findings (25 vulnerabilities)
5. Port Scan Results
6. HTTP Header Analysis
7. Evidence and Screenshots
8. Recommendations (Immediate, Short-term, Long-term)
9. Conclusion

## 🙏 Acknowledgments

- **Future Interns** for providing this valuable learning opportunity
- **HackThisSite.org** for maintaining a platform that allows ethical security testing

## 📧 Contact

**Aditya Rajora**
- LinkedIn: [Your LinkedIn Profile]
- Email: [Your Email]
- GitHub: [Your GitHub Profile]

## ⚖️ Legal Disclaimer

This vulnerability assessment was conducted solely for educational purposes as part of the Future Interns Cybersecurity Internship program. All testing was performed within the permitted scope using only passive, non-intrusive methods. This report is intended for educational use only and should not be used to exploit or harm any systems.

---

**Project Type:** Cybersecurity Internship Task  
**Organization:** Future Interns  
**Assessment Date:** June 10, 2026  
**Classification:** Educational / Non-Exploitative
