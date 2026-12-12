# 🎄 Advent of Cyber 2026 – Days 02, 03 & 04

## Overview

This write-up documents my approach to completing Days 2, 3 and 4 of TryHackMe's Advent of Cyber 2026, covering password security, phishing analysis and Linux fundamentals. It includes my methodology, practical experience and key concepts learned throughout each challenge.

---

## Day 02 – Password Security

### Challenge Overview

The objective of this challenge was to understand how attackers exploit weak passwords and how users can protect their accounts against unauthorized access.

### How I Solved the Challenge

I used the interactive PassSec platform to complete three practical challenges.

**The Break-In**

- Identified weak and predictable passwords.
- Examined common password patterns and predictable character substitutions.
- Explored how attackers take advantage of poor password security.

**The Stalker's Notebook**

- Examined how publicly available personal information can help attackers predict passwords.
- Identified the risks of using names, birthdays and personal interests in passwords.

**The Spare Key**

- Explored the importance of Multi-Factor Authentication (MFA).
- Understood how additional authentication factors can protect accounts even when passwords are compromised.

### What I Learned

- How brute-force and dictionary attacks work.
- Why keyboard walk patterns such as `qwerty` are insecure.
- The importance of password length, randomness and uniqueness.
- How attackers use publicly available information to predict passwords.
- The risks associated with password reuse.
- How password managers help securely manage passwords.
- How MFA provides an additional layer of security.

**Status:** ✅ Completed

---

## Day 03 – Phishing Analysis

### Challenge Overview

The objective of this challenge was to investigate suspicious emails and distinguish legitimate messages from phishing attempts.

### How I Solved the Challenge

I accessed the simulated Wareville inbox and investigated each email using the following approach:

1. Examined the actual sender's email address instead of trusting the display name.
2. Inspected links to identify suspicious destinations and mismatched domains.
3. Analyzed the email content for urgency, unrealistic offers and suspicious requests.
4. Identified social engineering techniques used to manipulate recipients.
5. Classified each email as legitimate or phishing based on the available evidence.

By applying these verification techniques, I successfully cleared the required assessment threshold.

### What I Learned

- How phishing attacks work.
- How social engineering exploits human trust and behavior.
- How attackers use urgency, authority and attractive offers to manipulate victims.
- How to identify suspicious sender addresses and lookalike domains.
- How to inspect URLs before clicking.
- Why a professionally written email is not necessarily legitimate.
- Why suspicious requests should be verified through a separate trusted communication channel.
- The importance of human awareness in preventing phishing attacks.

**Status:** ✅ Completed

---

## Day 04 – /home Alone | Linux Fundamentals

### Challenge Overview

The objective of this challenge was to investigate a forgotten Linux test machine discovered in the Wareville Data Centre using basic Linux command-line utilities.

### How I Solved the Challenge

I accessed the Linux machine and performed basic system enumeration to gather information about the environment.

**Step 1: Identify the current working directory**

```bash
pwd
```

Used to identify my current location within the Linux filesystem.

**Step 2: Explore directory contents**

```bash
ls
```

While examining the directory, I identified a file named `notes.txt`.

**Step 3: Identify the current user**

```bash
whoami
```

Used to identify the currently logged-in user.

**Step 4: Identify the host machine**

```bash
hostname
```

Used to identify the hostname of the Linux machine.

**Step 5: Check system uptime**

```bash
uptime -p
```

The output shown in the room revealed that the machine had been running for more than 397 days.

**Step 6: Investigate the discovered file**

```bash
cat notes.txt
```

I examined the contents of the file to gather information about previous development activities on the machine.

### What I Learned

- How to navigate the Linux filesystem.
- How to list files and directories, including hidden files.
- How to identify the current user and hostname.
- How to check system uptime.
- How to read files directly from the terminal.
- The importance of basic Linux system enumeration.
- The security risks associated with forgotten and unmanaged systems.
- The importance of asset inventory in cybersecurity.

### Commands Covered

| Command | Purpose |
|---|---|
| `pwd` | Display current working directory |
| `ls` | List files and directories |
| `ls -l` | Display detailed file information |
| `ls -a` | Display hidden files |
| `cd` | Navigate between directories |
| `whoami` | Identify the current user |
| `hostname` | Identify the host machine |
| `uptime -p` | Check system uptime |
| `cat` | Read file contents |
| `less` | Read and scroll through files |

**Status:** ✅ Completed

---

## Conclusion

Completing these three challenges strengthened my understanding of password security, phishing detection, social engineering and Linux system investigation.

These practical exercises helped me understand both attacker techniques and defensive security measures while improving my cybersecurity fundamentals and investigation skills.

## Disclaimer

All activities were performed within authorized TryHackMe lab environments for educational purposes.

## Platform

[TryHackMe](https://tryhackme.com/)
