# Security Incident Investigation Report

## 1. Incident Information

| Field                | Details                                  |
| -------------------- | ---------------------------------------- |
| Incident ID          | SOC-001                                  |
| Incident Title       | Suspicious Administrative Login Activity |
| Analyst              | Akmal Rivaldi                            |
| Analyst Role         | Junior SOC Analyst (Simulation)          |
| Organization         | Nusantara Tech (Fictional)               |
| Report Date          | 11-28-2026                               |
| Incident Category    | Suspected Brute Force Attack             |
| Preliminary Severity | High                                     |
| Incident Status      | Pending Further Investigation            |
| Environment          | Simulated Enterprise Environment         |

## 2. Executive Summary

Suspicious authentication activity was identified during the analysis of simulated enterprise security logs.

The investigation revealed six consecutive failed login attempts targeting an administrative account from the source IP address 203.0.113.50, followed by one successful authentication event.

This activity is consistent with a suspected brute force attack and indicates a potential administrative account compromise.

Due to the potential privileges associated with the affected account, the alert requires prompt investigation and escalation.

## 3. Investigation Objectives

The objectives of this investigation are to:

- Identify the source of suspicious authentication activity.
- Determine the targeted user account.
- Analyze failed and successful login patterns.
- Identify the suspected attack technique.
- Assess potential security impacts.
- Recommend appropriate response actions.

## 4. Investigation Scope and Methodology

The investigation was limited to the provided simulated authentication logs.

The following manual analysis techniques were performed:

1. Reviewed authentication log entries.
2. Identified source IP addresses.
3. Grouped authentication events by username and source IP.
4. Compared failed and successful login attempts.
5. Reconstructed the suspicious activity timeline.
6. Assessed potential security risks.
7. Determined investigation priority.

No active network scanning, exploitation, or external system access was performed.

## 5. Evidence Summary

| Metric                       | Result |
| ---------------------------- | ------ |
| Total Authentication Events  | 10     |
| Total Failed Logins          | 7      |
| Total Successful Logins      | 3      |
| Unique Source IP Addresses   | 3      |
| Unique User Accounts         | 3      |
| Suspicious Failed Logins     | 6      |
| Suspicious Successful Logins | 1      |

### Authentication Activity by Source

| Source IP    | Account | Failed | Success |
| ------------ | ------- | ------ | ------- |
| 192.168.1.10 | andi    | 0      | 1       |
| 192.168.1.15 | budi    | 1      | 1       |
| 203.0.113.50 | admin   | 6      | 1       |

The source IP address 203.0.113.50 was identified as the primary subject of investigation.

## 6. Incident Timeline

| Time  | Source IP    | Account | Event            |
| ----- | ------------ | ------- | ---------------- |
| 08:10 | 203.0.113.50 | admin   | Failed Login     |
| 08:11 | 203.0.113.50 | admin   | Failed Login     |
| 08:12 | 203.0.113.50 | admin   | Failed Login     |
| 08:13 | 203.0.113.50 | admin   | Failed Login     |
| 08:14 | 203.0.113.50 | admin   | Failed Login     |
| 08:15 | 203.0.113.50 | admin   | Failed Login     |
| 08:16 | 203.0.113.50 | admin   | Successful Login |

The successful authentication occurred six minutes after the first observed failed login.

## 7. Technical Analysis

### Finding 1: Repeated Authentication Failures

Six failed login attempts were observed from the same source IP address against the same user account within a short period.

This pattern may indicate an attempt to guess valid authentication credentials.

### Finding 2: Administrative Account Targeting

The suspicious activity targeted the username admin.

If this account possesses administrative privileges, unauthorized access could result in significant security consequences.

The actual account permissions have not been verified.

### Finding 3: Successful Authentication

A successful login was recorded at 08:16 following six consecutive failed attempts.

This event raises concern about a potential account compromise. However, successful authentication alone does not confirm unauthorized access.

### Finding 4: Comparison with Other Authentication Events

Other observed accounts displayed significantly fewer authentication failures.

The budi account recorded one failed login followed by one successful login, which may represent a legitimate password entry error.

Additional context would be required to confirm that this activity was legitimate.

## 8. Observed Indicators

| Indicator                      | Value                               |
| ------------------------------ | ----------------------------------- |
| Suspicious Source IP           | 203.0.113.50                        |
| Target Username                | admin                               |
| First Observed Activity        | 08:10                               |
| Last Observed Activity         | 08:16                               |
| Suspicious Behavior            | Repeated authentication failures    |
| Potential Compromise Indicator | Successful login following failures |

These indicators are derived from simulated evidence and are not verified real-world indicators of compromise.

## 9. Suspected Attack Classification

**Attack Type:** Brute Force

**MITRE ATT&CK Tactic:** Credential Access (TA0006)

**MITRE ATT&CK Technique:** Brute Force (T1110)

**Confidence Level:** Moderate

The authentication pattern is consistent with a potential brute force technique. Additional evidence is required to confirm the attack method and determine whether account compromise occurred.

## 10. CIA Triad Impact Assessment

| Security Principle | Potential Impact                                           |
| ------------------ | ---------------------------------------------------------- |
| Confidentiality    | Unauthorized access to sensitive information               |
| Integrity          | Unauthorized modification of data or system configurations |
| Availability       | Possible disruption or deletion of critical resources      |

No actual confidentiality, integrity, or availability impact has been confirmed in the available evidence.

## 11. Risk and Severity Assessment

| Risk Factor               | Assessment                                        |
| ------------------------- | ------------------------------------------------- |
| Attack Likelihood         | High — Preliminary                                |
| Potential Business Impact | High — If administrative privileges are confirmed |
| Account Compromise        | Suspected, Not Confirmed                          |
| Preliminary Severity      | High                                              |
| Investigation Priority    | Immediate                                         |

The preliminary severity is classified as High due to repeated authentication failures followed by a successful login targeting a potentially privileged account.

The severity should be reassessed when additional evidence becomes available.

## 12. Recommended Incident Response Actions

### Phase 1: Investigation

- Preserve relevant authentication logs.
- Verify the account owner's legitimate activity.
- Confirm the privileges associated with the admin account.
- Review login device information and authentication context.
- Review activity performed after the successful login.

### Phase 2: Escalation

- Notify the responsible security team.
- Escalate the alert according to the incident response procedure.
- Provide supporting evidence and preliminary findings.

### Phase 3: Containment

Subject to authorization and investigation findings:

- Restrict suspicious access.
- Temporarily disable the affected account if necessary.
- Revoke suspicious active sessions.
- Restrict the suspicious source through appropriate security controls.

### Phase 4: Remediation

- Reset affected credentials if compromise is suspected or confirmed.
- Enforce multi-factor authentication.
- Review password security policies.
- Implement appropriate authentication rate limiting.
- Improve authentication monitoring and alerting.

### Phase 5: Recovery and Monitoring

- Restore legitimate account access when deemed safe.
- Monitor subsequent authentication activity.
- Investigate possible unauthorized system changes.
- Document all response actions.

These actions are recommendations. No actual containment or remediation actions were performed during this simulation.

## 13. Investigation Limitations

The provided dataset contains only basic authentication information.

The following information was unavailable:

- Full event dates and time zones.
- Device and endpoint information.
- Account privilege details.
- Authentication method.
- User confirmation.
- Post-login activity.
- Endpoint security logs.

These limitations prevent a definitive conclusion regarding account compromise.

## 14. Conclusion

The investigation identified suspicious authentication activity involving six failed login attempts followed by one successful authentication event against the admin account.

The observed behavior is consistent with a suspected brute force attack and potential administrative account compromise.

Based on the available evidence, the incident requires prompt investigation and escalation. However, unauthorized access has not been confirmed.

The final incident classification should be determined after reviewing additional authentication and endpoint evidence.

## 15. Lessons Learned

- Multiple failed login attempts can indicate suspicious authentication activity.
- A successful login following repeated failures increases investigation priority.
- Potentially privileged accounts require greater attention.
- Observed evidence must be separated from assumptions.
- Incident response actions must follow organizational procedures and authorization requirements.
- Effective security investigations require clear documentation.

## 16. References

- MITRE ATT&CK — Brute Force (T1110): https://attack.mitre.org/techniques/T1110/
- Evidence File: ../evidence/authentication_logs.csv

## 17. Disclaimer

This report is part of an educational cybersecurity portfolio. All authentication events and organizational details are simulated.

The IP address 203.0.113.50 is a documentation-only example address.

No real-world attacks, unauthorized access, or production incident response activities were conducted.
