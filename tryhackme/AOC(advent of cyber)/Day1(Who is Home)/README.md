# Day 01 – Home Alone | Who's Home?

## Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 01
- **Topic:** User Accounts and Security Investigation
- **Difficulty:** Beginner
- **Status:** Completed (100%)

## Overview

The first challenge of Advent of Cyber 2026 focuses on operating systems, user account management, Windows security logs, and identifying unauthorized access.

In this scenario, McSkidy detects suspicious activity on the Wareville Workstation after the residents have left the town. The objective is to investigate user accounts, examine login records, identify the unauthorized user, and disable the malicious account.

## Learning Objectives

- Understand the role of operating systems.
- Understand user accounts and access permissions.
- Differentiate between standard users and administrators.
- Investigate local users and group memberships.
- Analyze Windows security event logs.
- Identify suspicious login activity.
- Perform basic incident investigation and containment.

## Tools Used

| Tool | Purpose |
|---|---|
| Computer Management | Manage and investigate system accounts |
| Local Users and Groups | Examine users, permissions, and group memberships |
| Event Viewer | Analyze system and security events |
| Notice Board | Verify legitimate user activity |
| Mail | Gather supporting evidence during the investigation |

## Concepts Learned

### 1. Operating Systems

An operating system manages computer hardware, software, files, user accounts, and system resources.

It also handles authentication and controls what resources users are permitted to access.

Examples include Windows, Linux, and macOS.

### 2. User Accounts

User accounts provide individuals with access to a computer system. Each account has its own identity, permissions, files, and settings.

Windows has two main types of users:

- **Standard Users:** Can use applications and manage their own files but have limited system privileges.
- **Administrators:** Can install software, modify system settings, manage permissions, and create or disable user accounts.

Providing unnecessary administrative privileges increases security risks.

### 3. Built-in Accounts

Windows includes built-in accounts such as:

- **Administrator:** Used for administrative tasks, system configuration, and recovery.
- **Guest:** Intended for temporary or limited access.

Unexpected activity involving unused or inactive accounts may indicate a security issue.

### 4. Windows Event Viewer

Event Viewer is a Windows utility used to examine recorded system, application, and security events.

Security logs can help investigators identify login activity and investigate suspicious behavior.

| Event ID | Description |
|---|---|
| 4624 | Successful account logon |

A successful login event does not necessarily indicate malicious activity. Additional evidence is required to determine whether the activity was authorized.

## Practical Walkthrough

### Step 1: Accessing the Workstation

I launched the interactive Wareville Workstation provided by TryHackMe.

The workstation runs ElfOS, a simulated operating system that resembles Windows and uses Windows-style security event IDs.

### Step 2: Investigating User Accounts

I accessed Local Users and Groups through Computer Management.

Navigation:

`Computer Management → System Tools → Local Users and Groups → Users`

I examined the available user accounts, account properties, and group memberships to identify accounts that required further investigation.

### Step 3: Checking Administrative Privileges

I examined account group memberships to understand which users had elevated privileges.

Accounts belonging to the Administrators group have extensive control over the workstation.

Identifying unexpected privileged accounts is an important part of security investigations.

### Step 4: Analyzing Security Logs

I opened Event Viewer and examined the security logs.

Navigation:

`Event Viewer → Windows Logs → Security`

I focused on Event ID 4624, which represents successful account logons.

I investigated login timestamps and account names to identify users who had accessed the workstation during the suspicious period.

### Step 5: Correlating Evidence

I examined the Notice Board and Mail applications to determine whether the suspicious accounts had legitimate reasons for accessing the workstation.

The investigation involved:

- Reviewing employee information.
- Checking legitimate account activity.
- Identifying valid explanations for suspicious logins.
- Eliminating accounts with legitimate reasons.
- Identifying the account with unexplained activity.

This demonstrated the importance of correlating multiple sources of evidence rather than relying on a single security event.

### Step 6: Disabling the Malicious Account

After identifying the unauthorized account, I returned to Local Users and Groups.

I opened the suspicious account's properties and performed the following actions:

1. Selected the General tab.
2. Enabled the Account is disabled option.
3. Clicked Apply.

Successfully disabling the correct account revealed the challenge flag.

The flag has been intentionally omitted from this write-up.

## Investigation Workflow

`User Account Enumeration`

↓

`Privilege Investigation`

↓

`Security Log Analysis`

↓

`Evidence Correlation`

↓

`Suspicious Account Identification`

↓

`Account Disabling`

## Security Takeaways

- Inactive accounts can become potential security risks.
- Administrative privileges should only be granted when necessary.
- Security logs provide valuable evidence during investigations.
- Successful authentication does not guarantee legitimate activity.
- Multiple sources of evidence should be examined before taking action.
- Disabling a compromised account can help prevent further logins.
- The principle of least privilege helps reduce security risks.

## Conclusion

This challenge provided hands-on experience with basic security investigations, Windows-style user account management, event log analysis, and incident containment.

It helped me understand how security analysts investigate suspicious login activity, correlate evidence, identify unauthorized users, and take appropriate action to protect a system.

## Disclaimer

This write-up is intended for educational and documentation purposes only. All activities were performed within the authorized TryHackMe lab environment.

Actual challenge flags have been intentionally excluded.
