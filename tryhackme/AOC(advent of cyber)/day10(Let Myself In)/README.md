# Advent of Cyber 2026 – Day 10: Let Myself In

## Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 10
- **Room:** Let Myself In
- **Category:** Web Application Security
- **Topic:** SQL Injection and Authentication Bypass
- **Difficulty:** Beginner
- **Status:** Completed (100%)

## Overview

This room focuses on understanding and exploiting SQL Injection (SQLi), a web application vulnerability that occurs when untrusted user input is incorporated into SQL queries without properly separating data from executable SQL code.

The practical challenge involved bypassing the authentication mechanism of the Bank of Wareville's admin portal by manipulating the SQL query responsible for validating login credentials.

The room also demonstrated how parameterized queries prevent SQL Injection.

## Scenario

McSkidy identified suspicious activity targeting the Bank of Wareville Admin Portal while investigating the GET Bandits.

The attackers had bypassed the application's authentication mechanism without valid credentials and stored their operation files inside the admin dashboard.

The objective was to reproduce the authentication bypass within the authorized lab environment, access the dashboard, and recover the information left behind by the attackers.

## Learning Objectives

- Understand authentication bypass and its security implications.
- Understand SQL Injection and its root cause.
- Analyze SQL queries used in authentication.
- Understand SQL logical operators and tautologies.
- Perform a basic SQL Injection authentication bypass.
- Understand how SQL comments affect query execution.
- Learn how parameterized queries prevent SQL Injection.
- Understand secure authentication practices.

## Tools Used

| Tool | Purpose |
|---|---|
| Web Browser | Accessing and interacting with the vulnerable application |
| TryHackMe Static Lab | Practicing SQL Injection in an authorized environment |
| Query Preview Panel | Observing how user input affects SQL queries |
| SQL | Understanding and manipulating query logic |

The challenge was entirely browser-based. No AttackBox, virtual machine, or automated exploitation tool was required.

## Methodology and Practical Walkthrough

### Step 1: Accessing the Admin Portal

I opened the Bank of Wareville Admin Portal using the
