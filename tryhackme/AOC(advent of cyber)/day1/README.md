# 🎄 Advent of Cyber 2026 – Day 01

## Challenge: Security Investigation

**Platform:** TryHackMe  
**Status:** Completed ✅

## Overview

The first challenge of Advent of Cyber involved investigating suspicious login activity in Wareville and identifying an unauthorized account by analysing login records and correlating information from different sources.

## Investigation Process

### Step 1: Understanding the Scenario

I first read the challenge instructions to understand the incident and identify what information was required to solve the investigation.

Wareville had emptied at 18:00 on 30 November, and McSkidy logged in at 08:00 on 1 December. Any login activity during this period required further investigation.

### Step 2: Analysing Login Activity

I examined the login records within the following time range:

- Start: 30 November, 18:00
- End: 1 December, 08:00

I checked the relevant login events and noted the associated account names.

### Step 3: Identifying Suspects

I considered the accounts identified during the initial investigation as potential suspects.

However, suspicious login activity alone was not sufficient to confirm that an account was unauthorized.

### Step 4: Gathering Additional Evidence

I opened the Notice Board and Mail applications available on the virtual desktop.

I examined the available notices and emails to determine whether each suspect had a legitimate reason for being present during the specified period.

### Step 5: Correlating Evidence

I compared the login records with the information obtained from the Notice Board and emails.

Accounts with legitimate explanations were eliminated from the suspect list.

By following this process, I identified the remaining account that had no valid explanation for its activity.

### Step 6: Incident Mitigation

After identifying the unwanted account, I followed the challenge's remediation instructions to prevent further unauthorized access and successfully completed the challenge.

## Tools and Resources Used

- Login activity records
- Notice Board
- Mail application
- TryHackMe virtual environment

## Concepts Learned

- Log analysis
- Suspicious activity identification
- Evidence gathering
- Evidence correlation
- Security investigation
- Incident response and mitigation

## Key Takeaways

This challenge helped me understand how security analysts investigate suspicious activities by collecting and correlating information from multiple sources.

I also learned that suspicious activity does not necessarily indicate malicious behaviour. Additional evidence is required before reaching a conclusion.

## Conclusion

Successfully completed Day 01 of Advent of Cyber 2026 and gained practical exposure to basic security investigation and incident response methodologies.

## Disclaimer

This challenge was completed within an authorized TryHackMe lab environment for educational purposes. Challenge flags are intentionally excluded from this write-up.
