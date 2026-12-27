# Week 20 – Day 1: SOC Operations & SIEM Fundamentals

**Lab ID:** SOC-2001  
**Program:** Job Ready IT & Cybersecurity Training  
**Environment:** VMware Workstation Homelab  
**Status:** Completed

## 1. Lab Objectives

The objective of this lab was to understand how a Security Operations Center (SOC) operates and how Security Information and Event Management (SIEM) platforms support security monitoring and incident investigation.

Learning objectives:

- Understand SOC operations and analyst responsibilities.
- Explain Tier 1, Tier 2 and Tier 3 analyst roles.
- Understand SIEM architecture and functionality.
- Identify security events, alerts, incidents and indicators of compromise.
- Inspect Linux system and authentication logs.
- Practice initial security alert triage.

## 2. SOC Analyst Roles

| SOC Level | Responsibilities |
|---|---|
| Tier 1 | Monitor alerts, perform initial triage and escalate suspicious activity. |
| Tier 2 | Conduct deeper investigations and coordinate incident containment. |
| Tier 3 | Perform advanced investigations, threat hunting and complex incident response. |

## 3. SIEM Fundamentals

SIEM stands for **Security Information and Event Management**.

A SIEM platform collects and analyzes security logs from multiple systems, correlates related events and generates alerts when suspicious activity matches detection rules.

Examples of SIEM platforms:

- Wazuh
- Splunk
- Microsoft Sentinel

These platforms were studied conceptually; no SIEM platform installation was performed during this lab.

## 4. Linux Journal Inspection

**System:** CentOS Stream 10  
**User:** dogo

### Journal storage

Command:

```bash
sudo journalctl --disk-usage
```

Observed result:

```text
Archived and active journals take up 8.7M in the file system.
```

**Analysis:** The system journal occupied 8.7 MB of storage at the time of inspection.

### Boot journal records

Command:

```bash
sudo journalctl --list-boots
```

Observed boot information:

- Boot index: 0
- First entry: December 20, 2026, 07:49:48 EST
- Last entry: December 27, 2026, 09:22:03 EST

This confirmed that journal records were available for the current boot session.

### Recent system events

Command:

```bash
sudo journalctl -n 10 --no-pager
```

Observed events included:

- systemd service initialization.
- D-Bus socket activation.
- User manager startup.
- Root session creation.
- PAM session activity.

**SOC observation:** System initialization and session records provide useful information for investigating system activity and constructing event timelines.

## 5. Linux Authentication Log Investigation

Inspected authentication and administrative activity using:

```bash
sudo tail -n 15 /var/log/secure
```

Observed records included:

- User `dogo` executing administrative commands using sudo.
- PAM recording privileged session openings.
- PAM recording privileged session closures.
- Commands executed with root privileges.

Examples of recorded commands:

```text
/bin/journalctl --disk-usage
/bin/journalctl --list-boots
/bin/journalctl -n 10 --no-pager
/bin/tail -n 15 /var/log/secure
```

**SOC observation:** Authentication logs provide valuable evidence of account activity and privilege escalation.

The inspected entries were consistent with the administrative checks performed during the lab.

## 6. Security Alert Triage Exercises

### Scenario 1: Repeated failed logins

A SIEM generated an alert showing:

- 15 failed login attempts.
- An unfamiliar source IP address.
- No successful login recorded.

**Response:**

1. Investigate the failed authentication attempts.
2. Verify with the employee through a trusted communication channel.
3. Monitor for additional attempts from the same source.
4. Check whether other accounts are being targeted.
5. Document and escalate suspicious activity according to company procedures.

### Scenario 2: Unusual geographic login

A SIEM detected:

- Multiple failed login attempts.
- A subsequent successful login.
- A successful login from a different country than the employee's normal location.

**Response:**

1. Verify whether the employee is travelling.
2. Investigate the source IP, authentication history and accessed systems.
3. If compromise is suspected, follow authorized containment procedures.
4. Escalate the incident to Tier 2.
5. Monitor subsequent account activity.

### Scenario 3: Suspicious administrator login

An administrator account logged in at an unusual time from an unfamiliar IP address.

**Assessment:** This alert warrants prompt investigation because privileged accounts may have access to sensitive systems and resources.

Investigation should include login history, source IP, authentication method and activity performed after login.

## 7. Key Skills Demonstrated

- SOC operations fundamentals.
- SIEM concepts and event correlation.
- Linux journal inspection.
- Linux authentication log analysis.
- Privileged session monitoring.
- Security alert triage.
- Suspicious authentication investigation.
- Incident escalation and documentation.

## 8. Final Assessment

**Status: Completed**

The lab demonstrated an understanding of SOC responsibilities, SIEM fundamentals, Linux log sources and initial security alert investigation.

The practical exercises strengthened the ability to distinguish routine administrative activity from potentially suspicious authentication behavior.

No system configurations, firewall rules, user accounts or security settings were modified during this lab.
