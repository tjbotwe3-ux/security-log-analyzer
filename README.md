# security-log-analyzer
Python-based tool for authentication log analysis, threat detection, and security reporting.

# Python Security Log Analyzer

A cybersecurity project focused on developing a Python-based tool to analyze authentication logs, detect suspicious login patterns, and automate security reporting.

## Status 

In Development

## Project Objectives

- Develop a lightweight security monitoring tool using Python.
- Identify suspicious authentication activity.
- Understand how security analysts detect potential brute-force attacks.
- Explore security automation and threat detection techniques.

## System Architecture

```text
Authentication Logs
        |
        v
Python Log Parser
        |
        v
Threat Detection Engine
        |
        v
Security Alerts & Reports
```

## Example Detection Scenario

The following simulated authentication logs demonstrate the type of activity the tool is being designed to detect.

| Timestamp | Source IP | Event |
|---|---|---|
| 15:01:02 | 192.0.2.10 | SUCCESS |
| 15:02:11 | 192.0.2.50 | FAILED |
| 15:02:14 | 192.0.2.50 | FAILED |
| 15:02:17 | 192.0.2.50 | FAILED |
| 15:02:20 | 192.0.2.50 | FAILED |
| 15:02:23 | 192.0.2.50 | FAILED |

**Expected Detection Output**

```text
[ALERT] Potential Brute-Force Activity

Source IP: 192.0.2.50
Failed Attempts: 5
Time Span: 12 seconds
```

Repeated authentication failures within a short period may indicate an attempted brute-force attack. Additional investigation is necessary to confirm malicious activity.

## Technologies

- Python
- Visual Studio Code
- Git & GitHub
- Regular Expressions (Regex)
- macOS

## Development Roadmap

- [ ] Development environment setup
- [ ] Simulated authentication log creation
- [ ] Log parsing and data extraction
- [ ] Brute-force detection engine
- [ ] Configurable detection thresholds
- [ ] Automated security reporting
- [ ] Testing and validation
- [ ] Final documentation

## Learning Outcomes

- Security monitoring and event analysis
- Authentication log investigation
- Python scripting and automation
- Threat detection logic
- SOC investigation workflows
- Git version control and technical documentation

## Development Journal

This section will document the development process, technical decisions, challenges, testing results, and lessons learned throughout the project.
