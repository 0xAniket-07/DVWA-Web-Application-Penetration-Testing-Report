# DVWA Web Application Penetration Testing Report

## Overview
This repository/document contains a complete Web Application Penetration Testing 
report performed on Damn Vulnerable Web Application (DVWA) in an isolated lab 
environment, covering Low and Medium security levels.

## Target
- Application: DVWA
- Environment: Isolated virtual lab (Kali Linux + DVWA VM)

## Vulnerabilities Identified
| # | Vulnerability | Security Levels Tested |
|---|---------------|------------------------|
| 1 | SQL Injection | Low, Medium |
| 2 | SQL Injection (Blind) | Low, Medium |
| 3 | Unrestricted File Upload | Low, Medium |
| 4 | Brute Force | Low, Medium |
| 5 | OS Command Injection | Low, Medium |
| 6 | CSRF | Low |
| 7 | Local File Inclusion | Low |
| 8 | Reflected XSS | Low, Medium |
| 9 | Stored XSS | Low, Medium |

## Tools Used
- Burp Suite (Proxy, Repeater, Intruder)
- sqlmap
- Hydra
- Kali Linux

## Methodology
Manual testing supported by automated tools, following a structured approach:
Mapping → Vulnerability Testing → Validation → Evidence Collection → 
Risk Assessment → Reporting.

## Disclaimer
All testing was performed in an authorized, isolated lab environment for 
educational purposes only.

## Author
Aniket Sonawane
