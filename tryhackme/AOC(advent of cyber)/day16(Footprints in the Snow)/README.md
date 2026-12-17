# Day 16 – Footprints in the Snow

## Overview

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Topic:** Log Analysis and SSH Brute-Force Detection
- **Category:** Blue Team / Defensive Security
- **Status:** Completed

## Introduction

In this room, I investigated a compromised Linux server
by analysing SSH authentication logs to identify suspicious
login attempts and detect a successful brute-force attack.

The room helped me understand SSH authentication, password
attacks, and how security analysts investigate incidents
using system logs.

## Topics Covered

- SSH fundamentals
- Remote authentication
- Password-based authentication
- SSH key-based authentication
- Brute-force attacks
- Hydra fundamentals
- Linux authentication logs
- Failed and successful login detection
- Suspicious IP address identification
- Incident detection and investigation

## SSH Authentication

SSH (Secure Shell) is a network protocol used to securely
access and manage remote systems.

Two common authentication methods are:

| Method | Description |
|--------|-------------|
| Password Authentication | Uses a username and password |
| SSH Key Authentication | Uses public and private cryptographic keys |

SSH key authentication provides stronger protection against
password-guessing attacks when properly configured.

## Understanding Brute-Force Attacks

A brute-force attack involves repeatedly attempting different
credentials to gain unauthorized access to an account.

I learned how weak passwords, password reuse, and automated
password-testing tools can increase the risk of account
compromise.

## Tools and Commands

| Tool | Purpose |
|------|---------|
| SSH | Secure remote system access |
| Hydra | Automated password security testing |
| cat | Display log file contents |
| grep | Filter specific log entries |
| id | Display user and group information |

## Linux Authentication Log Analysis

Linux authentication logs record authentication-related
activities, including successful logins, failed login
attempts, and invalid usernames.

Common authentication log locations:

```bash
/var/log/auth.log
/var/log/auth.log.1
```

### Viewing Authentication Logs

```bash
cat /var/log/auth.log
```

### Identifying Failed Login Attempts

```bash
grep "Failed password" /var/log/auth.log
```

### Identifying Successful Logins

```bash
grep "Accepted password" /var/log/auth.log
```

### Identifying Invalid Users

```bash
grep "invalid user" /var/log/auth.log
```

## Understanding Log Entries

| Log Entry | Meaning |
|-----------|---------|
| Failed password | An unsuccessful authentication attempt |
| Accepted password | A successful password-based login |
| Invalid user | An attempted login using an unknown username |

## Detecting Brute-Force Activity

Common indicators of suspicious authentication activity:

- Multiple failed login attempts from the same IP address.
- Repeated authentication attempts against one account.
- Login attempts targeting multiple usernames.
- Numerous failed attempts within a short period.
- A successful login following repeated failed attempts.

## Practical Investigation

During the practical investigation, I:

1. Connected to the provided Linux lab machine.
2. Examined SSH authentication logs.
3. Identified repeated failed login attempts.
4. Identified the suspicious source IP address.
5. Identified the targeted user accounts.
6. Determined which user account existed on the system.
7. Identified the first successful login associated with
   the simulated brute-force attack.

## Prevention and Mitigation

- Use strong and unique passwords.
- Enable SSH key-based authentication.
- Disable password authentication where appropriate.
- Restrict SSH access using firewall rules.
- Implement login rate limiting.
- Use tools such as Fail2Ban.
- Regularly monitor authentication logs.
- Enable multi-factor authentication where supported.

## Key Takeaways

- Understanding how SSH authentication works.
- Recognising brute-force attack patterns.
- Analysing Linux authentication logs.
- Differentiating failed and successful login attempts.
- Correlating authentication events during an investigation.
- Understanding the importance of continuous security monitoring.

## Conclusion

This room improved my understanding of Linux log analysis,
SSH security, brute-force detection, and incident investigation.

It also provided practical exposure to how SOC analysts
identify suspicious authentication activity and investigate
potential account compromises.

## Disclaimer

All practical activities were performed within the authorized
TryHackMe lab environment for educational purposes only.
