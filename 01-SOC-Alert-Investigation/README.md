# SOC Alert Investigation — Suspicious Login Activity

## Project Overview

This project demonstrates a simulated Security Operations Center (SOC) investigation focused on identifying suspicious authentication activity, detecting a potential brute force attack, and assessing the risk of administrative account compromise.

The investigation was conducted as part of a hands-on cybersecurity learning portfolio.

## Project Objectives

- Analyze authentication logs.
- Identify suspicious login patterns.
- Detect potential brute force activity.
- Assess the potential impact of account compromise.
- Prioritize security alerts based on risk.
- Recommend appropriate incident response actions.
- Document investigation findings professionally.

## Investigation Environment

| Component       | Description                        |
| --------------- | ---------------------------------- |
| Organization    | Nusantara Tech (Fictional Company) |
| Environment     | Simulated Enterprise Environment   |
| Analyst Role    | Junior SOC Analyst                 |
| Alert ID        | SOC-001                            |
| Data Source     | Simulated Authentication Logs      |
| Analysis Method | Manual Log Analysis                |
| Attack Category | Suspected Brute Force              |

## Key Findings

The investigation identified six failed login attempts followed by one successful login targeting the administrative account from the same source IP address.

- Suspicious Source IP: 203.0.113.50
- Target Account: admin
- Failed Login Attempts: 6
- Successful Login Attempts: 1
- Activity Period: 08:10–08:16
- Preliminary Severity: High
- Potential Impact: Administrative Account Compromise

Further investigation is required to confirm whether the successful authentication was unauthorized.

## Skills Demonstrated

- Security Alert Triage
- Authentication Log Analysis
- Threat Identification
- Pattern Recognition
- Risk Assessment
- Alert Prioritization
- Incident Response Fundamentals
- Security Report Writing

## Project Files

- [Authentication Logs](evidence/authentication_logs.csv)
- [Full Investigation Report](reports/incident-report.md)

## Lessons Learned

This project highlights the importance of analyzing authentication patterns, prioritizing potential account compromise, and distinguishing observed evidence from unconfirmed assumptions.

A successful login following multiple authentication failures should be investigated promptly, particularly when a privileged account may be involved.

## Disclaimer

This project was conducted using simulated authentication logs for educational and cybersecurity portfolio purposes. No real systems were attacked or accessed without authorization.
