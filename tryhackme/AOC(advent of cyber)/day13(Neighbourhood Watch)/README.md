# Day 13 – SOC Fundamentals

## Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 13
- **Topic:** SOC Fundamentals
- **Category:** Blue Team / Defensive Security
- **Difficulty:** Beginner
- **Status:** Completed

## Overview

This room focuses on understanding how a Security Operations Centre (SOC) monitors network activity, collects logs, investigates security alerts, and identifies suspicious behaviour.

The practical challenge involved investigating a blackout in Wareville using Wareville Watch, a simulated security monitoring platform. The objective was to analyse network records, distinguish normal activity from suspicious activity, and escalate findings based on available evidence.

## Learning Objectives

- Understand the responsibilities of a SOC.
- Understand how SIEM systems work.
- Identify host and network log sources.
- Differentiate between events, logs, alerts, and incidents.
- Analyse network connection records.
- Perform basic security alert triage.
- Investigate suspicious network activity.
- Document and escalate security findings.

## Investigation

### Step 1 – Monitoring Network Activity

I started the investigation using Wareville Watch and examined a normal network connection.

| Field | Value |
|---|---|
| Time | 08:02 |
| Source | SCHOOL-LAPTOP-03 |
| Destination | school.wareville.local |
| Action | Allowed |

The firewall permitted the connection based on its configured rules.

Understanding normal network behaviour helps analysts identify unusual activity during an investigation.

### Step 2 – Understanding SIEM

A Security Information and Event Management (SIEM) system collects and centralises logs from different devices and applies detection rules to identify activity that requires investigation.

The SIEM workflow consists of:

1. Log collection
2. Log normalisation and storage
3. Detection rule evaluation
4. Alert generation
5. Analyst investigation

Two main categories of log sources were examined:

**Host Sources**

- Laptops
- Workstations
- Servers
- Grid controllers

**Network Sources**

- Firewalls
- DNS servers
- Proxies

Host logs provide information about activity occurring within individual devices, while network logs provide visibility into communications between devices.

### Step 3 – Understanding Events, Logs, Alerts and Incidents

| Term | Description |
|---|---|
| Event | An individual activity occurring on a system or network. |
| Log | A stored record of one or more events. |
| Alert | A notification generated when activity matches a detection rule. |
| Incident | A security problem confirmed through investigation. |

An alert does not automatically confirm that a security incident has occurred. Analysts must examine supporting evidence before reaching a conclusion.

### Step 4 – Investigating the Generator Alert

The first security alert involved access to a generator controller.

| Field | Value |
|---|---|
| Time | 08:05 |
| Source | MCSKIDY-SOC |
| Destination | HOUSE-GENERATOR |
| Alert | Generator controller accessed |

I compared the alert with the maintenance schedule and identified that a daily generator status check was scheduled for 08:05.

The activity matched the expected maintenance operation.

**Decision:** Expected activity.

The alert was closed because the available context supported a legitimate explanation.

### Step 5 – Investigating the Blackout

The next investigation focused on the grid controller, GRID-TRAIN-01.

I examined the network activity timeline to identify suspicious connections and related events.

| Time | Source | Destination | Activity |
|---|---|---|---|
| 08:11 | GRID-TRAIN-01 | updates.wareville.local | Approved update connection |
| 08:12 | TBFC-LAPTOP-07 | GRID-TRAIN-01 | Test account sign-in |
| 08:13 | GRID-TRAIN-01 | 10.10.24.19 | Three allowed connections |
| 08:14 | GRID-TRAIN-01 | soc.wareville.local | Controller heartbeat stopped |

The approved destinations for the grid controller were:

- updates.wareville.local
- soc.wareville.local

The IP address 10.10.24.19 was not associated with either approved destination in the available records.

The controller contacted this unapproved destination three times before its heartbeat stopped one minute later.

### Step 6 – Analysing the Evidence

The following observations were identified:

- The grid controller contacted an unapproved destination.
- Three connections were recorded.
- The controller stopped sending its heartbeat shortly afterwards.
- A test account sign-in occurred before the suspicious connections.

However, the available evidence did not establish:

- Who initiated the connections.
- How the controller was accessed.
- What data was transferred.
- Whether other systems were affected.
- Whether the connections caused the blackout.

The suspicious activity was therefore treated as an investigation lead rather than a confirmed attack.

### Step 7 – Escalating the Alert

Based on the available evidence, I selected **Escalate for investigation**.

Closing the alert would have ignored potentially significant activity, while declaring a confirmed attack would have exceeded what the evidence supported.

Escalation allowed the suspicious activity to be investigated further without making unsupported assumptions.

### Step 8 – Preparing the SOC Hand-off

The final task involved documenting the findings for the next SOC analyst.

**Affected Asset:** GRID-TRAIN-01

**Observation:** The grid controller contacted an unapproved destination three times before its heartbeat stopped.

**Recommended Action:** Escalate for further investigation.

The hand-off separated verified observations from unconfirmed conclusions, allowing the next analyst to continue the investigation without repeating previous work.

## Tools and Technologies

- TryHackMe
- Wareville Watch
- Simulated SIEM platform
- Network logs
- Host logs
- Firewall records
- Detection rules

## Skills Developed

- Security monitoring
- Log analysis
- SIEM fundamentals
- Alert triage
- Network activity analysis
- Timeline analysis
- Evidence correlation
- Incident escalation
- Security investigation documentation
- SOC hand-off procedures

## Key Takeaways

- Not every security alert represents an attack.
- Context is essential when investigating suspicious activity.
- SIEM systems provide centralised visibility across networks.
- An allowed firewall connection is not necessarily a safe connection.
- Correlation between events does not automatically establish causation.
- Security investigations must rely on evidence rather than assumptions.
- Proper documentation helps maintain continuity between SOC analysts.

## Conclusion

This room provided practical exposure to fundamental SOC operations, including security monitoring, SIEM workflows, log analysis, alert triage, evidence correlation, and incident escalation.

It also highlighted the importance of distinguishing legitimate activity from suspicious behaviour and making evidence-based decisions during cybersecurity investigations.

## Disclaimer

This write-up is for educational purposes only. All activities were performed within an authorised TryHackMe lab environment.
